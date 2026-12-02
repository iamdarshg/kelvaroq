# Findings: two layer defects, and how to measure this runtime

Notes from bringing up a retail Xbox Series console title on this layer on a
Windows x64 host. Everything here is about **the runtime**, not about any game:
no game files, no game code, no keys, no download links, and nothing that helps
anyone obtain a game.

**You need your own copy of the game.** This fork runs a title you already own
and installed from your own lawful copy. Requests for game files, keys, dumps
or download links are refused. Nothing here decrypts, downloads, unlocks or
bypasses copy protection.

Two patches in `native/patches/` carry the real fixes. Both were found by
bringing the title up and reading the layer's own diagnostics, both have a
failing case pinned in this repository's test suite, and both are short.

---

## `0066-warmup-replay.patch` — the pipeline warm-up cache demoted itself every run

**Symptom.** Even with the warm-up cache present and `VICTORY_PIPELINE_WARMUP=1`,
a run still compiled pipelines one at a time *inside* frames. Measured on a
4.5-minute run: **1,176 `first bind` compilations and 1,208 ms of compilation**,
the largest single one 757 ms as a mid-frame stall.

**Cause.** `crates/victory-gpu/src/pipeline/library.rs`, `start_warmup()`:

```rust
for (key, count) in rows {
    if count == 0 {
        break;      // <-- 'rank last' turned into 'never replay again'
    }
```

Zero is written deliberately by `save_entries` for an entry unseen this run, and
`rank` already sorts those behind every observed recipe. It is a **rank**, not a
tombstone — the comment one function up says exactly that, and the existing test
`warm_save_replays_the_last_runs_frequent_inputs_first` pins `[(cold, 5), (hot, 0)]`.
But the replay loop *stopped* at the first zero instead of continuing, so every
run that did not reach some part of the world permanently demoted that part's
recipes. While the intro still aborted, that was **every** run.

**Fix.** Iterate the rank list; let `rank` do the ordering it already does.

**Effect.** `restored` went from **12 recipes to 2,158**, and mid-frame
`first bind` compilations fell from **1,176 to single digits**.

A note on how this was found, because it cost more than the fix: my first
attempt changed `save_entries` to write `1` instead of `0`, on the theory that
zero was the bug. The existing test failed immediately and told me that zero is
the intended rank. **The write side was correct; the read side was wrong.**
Reading the neighbouring test before editing would have found it in one step.

---

## `0067-mount-containment.patch` — a title path could climb out of its own virtual drive

**Symptom.** `translate()` in `crates/victory-hle/src/modules/files.rs` has two
branches. The long-path branch resolves `.` and `..` (`fn verbatim`, with the
comment "`.` and `..` are resolved here (`..` stops at the root)"). The
short-path branch concatenated `prefix + root + tail` **raw**.

So a title path of `T:\..\escaped.txt` became `{mount}\..\escaped.txt`, and the
Windows file APIs then normalised that up into the mount's **parent**. A title
path could reach outside its own package. On the console `T:\..\x` is `T:\x`,
because the volume root absorbs the step.

**Fix.** Rewrite only tails that actually contain a `..` component:

```rust
let climbs = !verbatim && tail.split(|c| SEPARATORS.contains(c))
    .any(|p| p == [dot, dot]);
```

resolve the parts (drop `.`, pop on `..`, let the root absorb the remainder),
and return. Every other path keeps the title's own text and its choice of
separator, exactly as before.

**Why so narrow.** My first attempt rewrote *all* short paths through the
dot-resolving path. Two existing tests caught it: one pins that a title path on
`G:` keeps "the separator the title used", the other pins that `G:/a/b.txt` maps
to `{root}/a/b.txt` — forward slashes survive. Being narrow was not a
preference; it was what the suite required.

---

## Measuring this runtime

### The profiler

`crates/victory-gpu/src/profile.rs`, behind the `diagnostics` feature. Samples
1000/s by default, suspends threads, walks each image's unwind data, and writes
both a report and a `.folded` flame graph.

```
VICTORY_PROFILE=1
VICTORY_PROFILE_OUT=<dir or file>
VICTORY_PROFILE_EVERY=30      # seconds
VICTORY_PROFILE_HZ=200        # 1..4000; lower is cheaper when frames are long
VICTORY_PROFILE_INLINE=1
```

It needs a PDB next to the executable or every engine frame is `module+offset`.
Two gotchas that cost real time:

- **The report groups digits Indian-style** (`4,77,18,98,060`), so a plain
  `[int]` cast on a count silently fails. Strip the commas.
- A profile taken while the title sits on a menu is dominated by vsync waits and
  will tell you "everything is waiting" — which is true and useless. Sample the
  regime you actually care about.

### What the profile said

In a 37 ms menu frame, **total on-CPU across all 24 threads was about 30 ms**.
Every role was 84–99 % waiting. Waiting on GPU sync: **0.1 %**. Reads: **0.6 %**.
The one real cost was `victory_gpu::pipeline` at **38.99 %** of weighted samples
— synchronous on-demand shader compilation, leading to the warm-up fix above.

This is worth stating plainly because it redirects effort: on this host the GPU
was not the bottleneck and neither was disk I/O. The frame was made of
*compiling shaders late* plus waiting.

### Crash signatures

Two things that look like memory corruption and are not:

- `0xc0000005 write 0x0` at a `mov dword ptr [0], <magic>` behind a
  `cmp`/`jne` is the title reporting its **own** assertion failure.
- `0x80000003` (`STATUS_BREAKPOINT`) is the same class.

Check the breakpad context the layer writes alongside the crash before chasing a
memory bug: it carries the current mission/state, frame, streaming request count,
pool usage and camera. In our case every crash sat in one intro state at wildly
different frames (1,097 to 72,187) and time-to-crash (2m41s to 50m59s) — no
shared resource threshold, which is what a real leak would have shown.

Also: `0x887A0005` (`DEVICE_REMOVED`) with **no TDR and no bugcheck event** is
not a Windows driver reset. Enable `VICTORY_D3D12_DRED` — it calls
`ID3D12DeviceRemovedExtendedData1::GetPageFaultAllocationOutput1` and names the
faulting virtual address.

### Card contention changes the budget, silently

The layer asks DXGI for a video-memory budget and refuses buffer copies past a
percentage of it (`shadow.rs`: `used + size > budget / 100 * hundredths`). When
another process holds the card, the budget shrinks — in our case **7,188 MB fell
to 5,566 MB** while an unrelated CUDA job held 3.8 GB — and the layer then
refuses the world buffer, falls back to refreshing it on the host, and host
memory runs out. Same engine, same flags, same title state, completely different
outcome.

So: **check `nvidia-smi` before believing a performance or crash result.** A
launcher that refuses to start with a contended card is worth the four lines.

### The cheap memory-mode switch

`VICTORY_LAZY_TEXTURES=0` is a *regression* switch, not a fix. It makes every
host copy at texture-creation time instead of on first use:

| | `VICTORY_LAZY_TEXTURES=0` | lazy (default) |
|---|---|---|
| host textures | 8,011 / 6,530 MB | 1,605 / 1,095 MB |
| card in use | 7,261 MB of 7,004 (**over**) | 1,707 MB of 7,188 (24 %) |
| refused buffer copies | 79 | 0 |
| copy cascade | 7.5 GB/frame | 1.30 MB/frame |
| fps | 30 → 0.3 | 30 steady |

Recovering ~5.4 GB of card memory that way is the single largest effect measured
here. Similarly `VICTORY_LAZY_PRELUDE=0` builds list objects eagerly — twice the
host objects per command list.

---

## Host-side hazards worth knowing

**A screensaver steals the input desktop, and the layer then looks broken.**
When the input desktop switches to `Screen-saver`, `GetForegroundWindow()`
returns 0, every key is dropped, and presents are refused as occluded
(`pacing.rs`: "An occluded swap chain returns a positive status; only S_OK
counts"). Killing the screensaver does **not** switch back; `SwitchDesktop`
returns false with error 0 even from a fresh thread. Disable it
(`ScreenSaveActive=0`) and hold `SetThreadExecutionState` while testing.

**Keyboard input is focus-gated.** The stand-in pad is built from
`GetAsyncKeyState` behind `GetWindowThreadProcessId(GetForegroundWindow()) ==
GetCurrentProcessId()`. Losing foreground therefore kills *movement*, not just
keystrokes — which reads as "the game ignores my controller".

**A long run on a 23 GB host can starve the shell.** We lost `explorer.exe`
(taskbar, Win+Tab) to a run that pushed host memory to the wall. Check the shell
is alive after killing a heavy run.

**Build hermeticity.** A detached shell does not inherit the interactive PATH;
prepend the cargo bin dir and the MSVC bin dir and invoke by absolute path. The
binary package is `victory` (`apps/victory`) — there is no package named after
the shipped executable. And `apps/victory`'s `diagnostics` feature does **not**
include `victory-gpu`, whose own `diagnostics` feature is empty, so the
profiler/DRED/GPU-timing surface needs `--features diagnostics,victory-gpu/diagnostics`.

---

## Testing without relaunching the title

The root `Cargo.toml` is a **virtual manifest**, so a file at
`tests/host-verify/*.rs` can never compile as an integration test. Test modules
have to live in-crate (`crates/<crate>/src/host_verify_tests.rs` plus one
`#[cfg(test)] mod host_verify_tests;` line).

**Run with `-- --test-threads=1`.** Two tests in `victory-gpu` are flaky only
under parallelism (`frame::tests::waits_end_on_ticks_and_count_frames` on
`flips.windows(2).all(...)`, and `watch::ahead::tests::a_managed_page_can_be_staged_until_a_store_or_remap`);
both pass 3/3 serialised. A red run under the default thread count is not
evidence of a defect.
---

## Host memory is the wall, not the title's checks

Measured across three consecutive runs of the same build, changing one thing
at a time. Every run reached the same fixed checkpoint (identical camera
`<1846.999878, 147.269882, 5.390000>`, `Camera Front: <-0.000000, 1.000000, 0.000000>`,
`Current SRL State: Prestream`, `INSTANCE_LIST` around 18,500 of 45,000), so
the checkpoint is fixed content, not a resource level.

| run | image patch | UMA pool commit | highest frame | ended by |
|---|---|---|---|---|
| 02:15 | yes (file) | 6144 MB | **9,019** | host memory |
| 03:08 | yes (durable) | 6144 MB | 5,970 | the title's own assert |
| 03:27 | yes (durable) | 3000 MB | 6,528 | host memory |

What the three say together:

1. **The image patch works and is not the thing that fails.** With it, the
   `GPU Loc Sig` check never fires again (`0x23cf683` count 0 in every run
   after it). Without it, runs die there at frame ~2,530.
2. **There is a second assertion reporter** at `0x2215c35`, and it is the same
   shape: `mov rax,[rip+…]; test rax,rax; je <null write>; call rax`. It is
   the title reporting an assertion, not a memory fault. Patching the first
   reporter does not make the title's complaint go away, it moves which
   recorder is reached first.
3. **The actual ceiling is host memory.** The engine reached 11,469 MB private
   with `the PC has 113 MB free and 325 MB left to commit`, then died on
   `memory allocation of 3507784 bytes failed` (exit `0xc0000409`). The
   failing allocation is a few MB: it is the last straw, not the load.

Where the host memory goes, at death (`victory_gpu::copystat`):
`host textures: 7540 alive 2828 MB`, `8756 placed in title memory`,
`texture slots: 90569 placed`, and `textures picked by index: 9752 uploaded
(2994 MB), 14505 waiting` — the texture queue is still 14,500 behind when the
process runs out of address-space commitment to work in.

### Where the 12 GB actually sits — the memory map, and a trap in the counters

The per-feature counters (`copystat`) do not add up to the process's private
bytes, and chasing the difference is wasted effort: the sum of the counters is
about 8,350 MB of a 12,337 MB process. Two of the counter lines look additive
but are not — `host textures: 6856 alive 2798 MB` is the **total**, and
`host copies the title fills … 2200 MB` plus `host copies the host renders to or
writes … 598 MB` are its **breakdown** (2200 + 598 = 2798). Summing all three
triple-counts host textures and invents a phantom 2,798 MB.

The counter that does close the account is `memory map`, which walks
`VirtualQuery` over the whole address space and buckets every region by kind.
One sample, mid-run, at 12,337 MB private:

| kind | reserved | resident |
|---|---|---|
| the title's heaps (private, console addresses) | 4,628 MB | 1,414 MB |
| **views of the title's pages (mapped, console addresses)** | **11,928 MB** | 1,631 MB |
| process heap segments (private, 15.8 MB each) | 813 MB | 751 MB |
| windows of title memory and other 4 MiB allocations | 23 MB | 17 MB |
| write-combined (buffers shared with the card) | 3,693 MB | 463 MB |
| other private allocations of 1 MB and more | 2,303 MB | 1,653 MB |
| other private allocations under 1 MB | 0 MB | 0 MB |
| files and other mappings at host addresses | 5,312 MB | 3,458 MB |
| programs and libraries | 483 MB | 211 MB |
| **total** | **29,183 MB** | **9,598 MB** |

Two things follow. First, the process holds **29 GB of address space for 9.6 GB
resident**, and the private-byte figure sits between them — it is commitment,
not residency, that runs out. Second, the single largest reserved kind is
**views of the title's pages at 11,928 MB**, four times the 2,971 MB the UMA
pool reports as committed.

**The obvious reading of that 4× is wrong, and it is worth recording why.**
`xmem`'s `physical_section` makes a section `SEC_COMMIT` only when
`PoolCommit::reserve` succeeds within `VICTORY_UMA_POOL_COMMIT_MB`; otherwise it
retries the same section as `SEC_RESERVE` (`crates/victory-hle/src/modules/xmem.rs`,
`allocate_physical`, `let mut committed = on_wine() || charge.is_some();` then the
`.or_else(|| { drop(charge.take()?); committed = false; physical_section(bytes, false) })`
fallback). The 6.5 GB request that committed 2.18 GB is the case where the cap
bit: the rest is **reserved address space, not pagefile charge**. So the 11,928 MB
is mostly reservation, and `memory map`'s two columns say so — 11,928 reserved
against 1,631 resident.

The practical consequence is the useful part: `VICTORY_UMA_POOL_COMMIT_MB` is a
real cap on committed section bytes, it is honoured per slab, and lowering it is
what moved `pool_charge_mib` from 6143 to 2971. What it does *not* do is shrink
the address space the pool reserves; that stays at the requested size.

`memory map` costs 2,291 ms for 107,378 regions, which is why it is one line
every 30 s and off with `VICTORY_MEMORY_MAP=0`.

### The growth is streaming, not a leak — measured both ways

Private bytes over the run that died, sampled every ~15 s: 7,050 → 7,421 →
8,818 → 9,114 → 9,552 → 9,856 → 9,909 → 10,461 → 10,913 → 11,620 → **12,142 MB**
in 3m 22s, i.e. about 24 MB/s, monotone. Which counter tracks it:

| counter | first | last | change |
|---|---|---|---|
| our own allocations | 721 MB | 1,280 MB | +559 MB |
| host textures | 183 MB | 2,798 MB | +2,615 MB |
| title textures with no host copy yet | 95 MB | 7,859 MB | +7,764 MB |
| UMA pool committed | 2,971 MB | 2,971 MB | **+0 MB** |
| host lists alive | 0 | 0 | +0 |

So the pool is flat and the two growing items are the host copies of textures
and the title's own texture storage as it streams in. **A slower streaming rate
therefore also looks like a slower leak**, which is why the counter table alone
cannot tell the two apart.

**The distinguishing test, now run.** Idle on the account picker for 130 s with
no keys pressed, so nothing streams:

```
private   9,459 -> 9,744 MB   (+285 MB in 130 s = 2.2 MB/s)
working   7,737 -> 5,620 MB
commit    9,468 -> 9,746 MB
fps       30.0 / 33.3 ms, 13 draws/frame, no crash
```

Versus **24 MB/s** in the streaming run — a factor of eleven. Then the same
process was driven into the world and grew **3,015 MB in 78 s ≈ 38 MB/s** before
dying. The rate tracks the streaming rate 1:1 and collapses to noise when
nothing streams, so **the growth is streaming, not a leak**, and the earlier
"it is a leak" reading of this section was wrong.

The operational consequence is the one that matters: **nothing in the layer can
be tuned to make the peak smaller, because the peak is the working set the
title asks for.** What can be done is bound what the layer *adds* on top of it
(see the commit gate below) and give the run enough commit to finish.

### Watching the two figures side by side

`watch-memory.ps1` samples the engine process and the machine every few seconds
and writes a CSV, then prints a verdict. It exists because the crash is a
**commit** failure (`memory allocation of N bytes failed`, `0xc0000409`) while
every counter in the layer's log reports **private bytes**, and those are not
the same number. Reading one and reasoning about the other is how a wrong
conclusion gets made, and it already happened once in this file.

```
pwsh -File D:\kelvaroq\watch-memory.ps1 -Seconds 900
```

It records `engine_priv_mb`, `engine_ws_mb`, `engine_commit_mb`
(`Win32_Process.PageFileUsage`), the host's commit limit and free commit, and
the machine-wide used commit. The verdict separates three cases that otherwise
look identical from a log:

- private growing while commit is flat → the wall is address space, and the
  layer's `copystat` counters are the instrument to trust;
- commit tracking private → the wall is commit, and the OS figure is the
  instrument;
- host commit falling while the engine holds steady → something outside the
  engine took the machine, and no layer change should be blamed until the run
  is repeated with nothing else open.

It never starts, stops or reconfigures the engine, so it is safe to leave
running beside a launch.

### The knobs that bound it

- `VICTORY_TEXTURE_BUDGET_MB` caps the indexed upload budget directly
  (`crates/victory-gpu/src/resource.rs`, `texture_headroom`), overriding the
  adapter-derived figure. `VICTORY_TEXTURE_ROOM_PERCENT` (default 90, clamp
  50–97) shifts how much of that budget is left spare.
- `VICTORY_UMA_POOL_COMMIT_MB` bounds the pool's committed charge. Measured
  `pool_charge_mib` fell 6143 → 2971 when it was set to 3000, and frames
  reached went **up** (5,970 → 6,528), so the pool was competing with the
  texture queue for the same host memory. The recommended pairing is
  `VICTORY_UMA_POOL_OPEN_MB=4096` with `VICTORY_UMA_POOL_COMMIT_MB=3000`, not
  6144; a launcher that still says 6144 contradicts this table.
- `VICTORY_LAZY_TEXTURES=0` must stay off. It is the eager-copy regression
  switch: it took host textures from 1,605 alive / 1,095 MB to 8,011 alive /
  6,530 MB and produced 79 `no card copy` refusals per run.
- `VICTORY_WINDOW_KB=64` cuts the mirror grid for memory outside any buffer
  object (the title's own allocator — interface vertices, streamed decoration)
  from the 4 MiB default. Measured on one run: the `windows outside buffers`
  line went 3,440 MB (10,973 windows) → 2,308 MB (10,962 windows), **about
  1.1 GB returned**. Asks without a length keep the 4 MiB grid whatever is set,
  so root views and mesh streams are unaffected. Honest caveat, taken from the
  source's own doc: the same title memory asked for with *different* ranges can
  end up in more than one window on a finer grid, so the direction is not
  guaranteed by construction — it was measured, not proven. Values are powers
  of two from 64 to 4096 KiB.

### The two host gates in the launcher

The launcher script refuses to launch on either, because both were measured
to produce a fake crash that costs minutes to reproduce:

- card memory free below `-VramMinMb` (default 6600). The engine's budget
  comes from DXGI, so another process on the card shrinks it silently and the
  world buffer falls back to host memory.
- host RAM free below **14,000 MB** or commit left below **14,000 MB**. Raised
  from 3,500 / 2,500 after measurement: a run that reached frame 5,767 was at
  12,337 MB private with 802 MB of the PC free and 583 MB left to commit, and
  died one sample later on `memory allocation of 3507784 bytes failed`. The
  engine grows into whatever the host leaves it and stops at no budget of its
  own, so the gate has to reserve the whole measured peak plus a margin. The
  old figure let runs start that could only ever end the same way, which cost
  three and a half minutes each time. This gate exists for a second reason
  too: a 23.2 GB host running this title has driven `explorer.exe` to zero
  processes once.

Neither gate is a fix. They stop runs that cannot succeed from being mistaken
for a regression in the last change.

### The gate that was missing from the layer itself

Both launcher gates above are *admission* tests: they run before the engine
starts and refuse the launch. The layer had no equivalent inside itself, and
that gap is a bug in its own right.

`crates/victory-gpu/src/resource.rs` `room()` decides whether the indexed
texture queue may take another host copy. It read:

```rust
pub(crate) fn room() -> bool {
    texture_headroom(false) != 0
}
```

`texture_headroom` is a **card** test — how much VRAM the budget has left. So
the queue stopped when the card was full and never when the *host* was. The
file also already contained `available_physical_ram()` in
`crates/victory-gpu/src/host.rs`, reading `ullAvailPhys`; a grep for callers
returned none. The gate was written and then never wired.

The measured consequence: a run grew the indexed queue to 17,291 entries
waiting for host memory while the machine had 583 MB of commit left, and died
on an allocation of 3.5 MB. The layer was making copies it could not back.

The fix is the conjunction, and it consults **commit, not physical RAM**,
because RAM plus the pagefiles is the real limit and a reservation backed by a
pagefile still counts:

```rust
pub(crate) fn room() -> bool {
    texture_headroom(false) != 0 && host_commit_ok()
}
```

`host_commit_ok()` compares `ullAvailPageFile` (new
`available_commit()` in `host.rs`) against `VICTORY_HOST_COMMIT_FLOOR_MB`,
default 1536. A host that will not report its commitment is treated as having
room, so the gate can never wedge a platform that does not expose the figure.
Setting the variable to `0` disables it.

This is also the answer to "why not just lower every budget until it fits": the
queue was not over its own budget, it was over the machine's, and no
layer-side MB figure can see that. The gate has to ask the OS at the moment of
the copy.

### The second reason the commit gate matters: it arms reclamation

The commit gate is not only a refusal. Following `room()` through the one caller
that matters shows it is also the only thing that can start reclamation on a
machine whose **card** is fine:

```
draw.rs:2397   if !room {                       // room() is now card AND commit
draw.rs:2401       refused += 1;
draw.rs:2502   resource::uploads_waiting(refused, 1);   // PRESSURE.fetch_max(1)
resource.rs:1774   if frames == 0 || PRESSURE == 0 { return }   // now passes
resource.rs:1785   if needed <= 1 { room() }    // false, the reason we are here
resource.rs:1791   if has_room() { return }     // not taken
resource.rs:1797   cold.reclaim(...)            // runs
```

Before the change, `room()` was the card test alone, so `PRESSURE` could only be
set by card pressure. On this machine the card has 5–7 GB free while the host
runs out of commit, so `refused` stayed 0, `PRESSURE` stayed 0, and
`reclaim_for_uploads` returned at its first line forever — the age knob
(`VICTORY_TEXTURE_EVICT_FRAMES`) could not take effect at all, whatever it was
set to. That is the mechanism behind the "setting it to 120 changed nothing"
observation, and it is why both changes belong together rather than as two
independent tunings.

The measured trace that documents *what the counters mean* — because one of them
is easy to misread, and I misread it once:

```
... 1019 waiting for their memory ... cold_evictions=0 uploads_waiting_for_vram=0
```

`waiting for their memory` is `draw::HEAP_TEXTURES_AWAY`, the slots the pass
skipped because their **title** memory is not mapped. It is not card pressure
and not host pressure. The pressure figures are the ones on the same line after
it: `uploads_waiting_for_vram` (`descriptor::uploads_waiting_for_room`) and
`uploads_waited_for_vram` (`resource::WAITING_UPLOADS`). Reading the first as
"something is waiting, so reclaim should have fired" is wrong, and with
`uploads_waiting_for_vram=0` in that run the correct behaviour was for reclaim
to do nothing.

### The day the patch was built and never applied

`VICTORY_IMAGE_PATCH` was implemented, tested, committed and installed, and then
**not set by any launcher** — so every run after the build still died at
`0x23cf683` with the fix present in the binary and inert. The engine logged
nothing about it, because a variable that is absent is not an error: the patch
list is simply empty and the run is a normal run.

It was caught by asking the log a question with a definite answer rather than by
reading the code again:

```
Select-String $log -Pattern 'image patch applied'   -> no line
Select-String $log -Pattern '0x23cf683'             -> 4 hits
Select-String launcher -Pattern 'VICTORY_IMAGE_PATCH' -> no line
```

Three greps, and the contradiction is visible. The general form is worth keeping:
**when a fix does not change behaviour, prove the switch is reaching the process
before investigating the fix.** The build already had a habit of being verified
by ASCII-scanning the binary for its new string; that proves the code is *in*
there and says nothing about whether it ever runs.

The launcher now sets it, and its settings block prints the value, with the
failure mode spelled out (`NONE - runs will die at 0x23cf683`) so an absent
patch is visible before the run rather than after it.

```
$env:VICTORY_IMAGE_PATCH = '0x23cf670:7511:eb1c,0x2215bdc:732e:9090'
```

### The second reporter is a frame-time watchdog, and its threshold is readable

The `0x2215c35` reporter is not the same check as the GPU locator one. It is a
timeout, and unlike most of the title's control flow its threshold is a plain
constant in `.rdata`, so it can be read rather than guessed:

```
0x2215ada  vmovss   xmm6, [rip + 0x3f440f2]   -> 0x6159bd4   float 2.0
0x2215ae2  vmovss   xmm7, [rip + 0x3f44336]   -> 0x6159e20   float 300.0
0x2215bc2  vmulss   xmm8, xmm0, [rip + 0x7c399f6]   elapsed x a scale
0x2215bd8  vucomiss xmm8, xmm7
0x2215bdc  73 2e    jae 0x2215c0c                    <- over budget: report
0x2215bde  ...                                        advance and continue
```

`jae 0x2215c0c` is reached only from there — the preceding `jmp 0x2215af6` at
`0x2215c07` jumps away — so disabling that one branch removes the reporting path
and nothing else. What the scale constant at `0x9e4f5c0` holds cannot be read
statically: the address lies past `.data`'s raw size, so it is zero-initialised
and written at run time. Do not retry a static read of it.

What is measured instead, and is enough to design against: every run that
reached this reporter logged stalls of **1,411 / 1,445 / 1,463 / 1,949 ms**
immediately before the abort, and **every one of those stalls ended on a
`first bind pipeline=` line**. So the complaint is real — frames far longer than
they should be — and its cause is a shader-compile inside the frame, which is
the same defect the warm-up cache work addresses.

The patch `73 2e -> 90 90` is a **diagnostic, not a fix**. It hides the long
frames; it does not shorten them. It is in place to answer the one question
repeated retries could not: with the reporter out of the way, does the title get
past the intro prestream, or does something else stop it next? A run that
survives that point proves the reporter was the blocker. It does not prove the
stalls are gone, and it must not be reported as though it did.

**It was measured, and it is not enough on its own.** With `0x2215bdc` NOPped
the next launch still died at `0x2215c35`, because the reporter has three ways in
and two of them combine: `0x2215bdc jae 0x2215c0c` is the timeout branch, but
`0x2215c16` (the call site) is *also* reached from `0x2215c78 jmp`, and both arms
of the handler load at `0x2215c2e` fall through to the same null store. There is
exactly one store and every path passes through it:

```
0x2215c27  48 8b 05 ...   mov rax, [rip+0x4fa071a]   the abort handler
0x2215c2e  48 85 c0      test rax, rax
0x2215c31  74 02         je 0x2215c35                 (it already ran, if non-null)
0x2215c33  ff d0         call rax
0x2215c35  c7 04 25 ...  mov dword [0], 0            <- the crash
0x2215c40  cc            int3
0x2215c41  4c 89 f8      mov rax, r15                 <- normal continuation
```

So the convergent patch is the store, not the branch: `0x2215c35`, 12 bytes
(`c704250000000000000000cc`) to 12 NOPs. Length is preserved, execution lands on
the continuation at `0x2215c41`, and every entry into the reporter is covered by
one change.

With both in place, the death moved: the run no longer ends at the watchdog but
at a different fault, a `-1` sentinel dereference at `0x52ec9f5`. That is the
useful part of the result — the reporter was one blocker of at least two, and
removing it exposed the next one rather than ending the run.

### A pool counter is occupancy, not progress — I misread it as a stall

Fourteen crash contexts across a full day all report `BUILDING` between 7,319 and
7,444 of 22,500 and `INSTANCE_LIST` between 18,400 and 18,620 of 45,000. Read as
progress counters that looks like the world build is pinned and cannot advance.

It is not. The run that reached frame 10,193 over 7m 38s — nearly twice as far as
the others — reports `BUILDING 7398/22500`, the same figure. Those numbers are
**pool occupancy**: how many objects are alive in each pool at that camera
position, and the same camera position therefore gives the same number however
long the title has been running. The checkpoint is fixed *content*, which this
file already established, and the pool figures are a second sighting of the same
fact rather than evidence of a stall.

What is genuinely fixed across all fourteen is the location: `Game Time: (3:0)`,
camera `<1846.999878, 147.269882, 5.390000>`, `Current SRL State: Prestream`.
### A loop that retrying cannot escape

The recipe list is what tells a run which pipelines to precompile. It was
written from two places: the compile worker's loop and `drained()`, both gated to
one save every 20 s, and on a clean exit.

A run that reached frame 6,098 compiled 602 pipelines and saved none of them. The
compile worker was inside a multi-second compile for the whole final 150 s, so
neither periodic call fired; the process then died on a null write, so the
clean-exit save never ran either.

That makes the failure self-sustaining, which is the part worth remembering:

1. No recipes saved, so the next run compiles the same 602 pipelines again.
2. Those compiles produce a 6,649 ms frame.
3. The title's own watchdog times out on that frame and aborts the process.
4. An abort is not a clean exit, so step 1 repeats.

Measured across the run: `pipeline warm-up recipes queued restored=2177`, then
602 `first bind` compilations, `order.txt` unchanged at 2,177 lines, last save
150 s before the fault, and the crash inside a reporter reached from a timeout
comparison.

The fix separates two things that were sharing one interval because they were
written in the same function. Publishing the compiled library is hundreds of
megabytes and deserves the 20 s gate. The recipe list is a few hundred kilobytes
of hashes and now has its own background writer at
`VICTORY_PIPELINE_RECIPE_SAVE_MS` (default 2000).

The general lesson: when a run cannot get far enough to save the state that would
make it fast, progress is not slow, it is impossible, and every retry is a
reproduction of the same experiment.
## The guard that checks for null but not for "no"

The title reads a 64-bit field, tests it, and then dereferences it:

```
0x052ec9ed  48 8b 47 30    mov   rax, [rdi + 0x30]
0x052ec9f1  48 85 c0       test  rax, rax
0x052ec9f4  74 2b          je    0x52eca21
0x052ec9f6  0f b7 48 08    movzx ecx, word [rax + 8]     <- fault on rax = -1
```

`test rax, rax` rejects zero and nothing else. A caller that stores all-ones —
the ordinary C idiom for "no such object" — passes the test and the very next
instruction reads through it. The fault is reported as
`read 0xffffffffffffffff: outside the address space`.

Two things follow, and they are worth separating, because only the first is
ours to fix.

**What the title does is a bug in the title.** A sentinel is not a pointer, and
checking one is the caller's job. But it is not our call to make on their
behalf, and their check is not wrong in isolation — it is wrong given a value
that some other part of their code wrote.

**What matters for the layer is whether we can produce that value.** We have a
sentinel of our own, and it is deliberately all-ones:

```rust
pub const CODE: usize = usize::MAX;      // crates/victory-gpu/src/resource.rs:39
pub const MEMORY: usize = usize::MAX - 1; // crates/victory-gpu/src/resource.rs:47
```

These tag a *view*: a resource handle the shader translator emits means "read
this from console code" or "read this from title memory by address" rather than
"read this descriptor". They live inside translated shader constants, not in
the title's own structures — so they are not, on the evidence gathered so far,
what lands at `[rdi + 0x30]`.

The honest position: the sentinel read is now the first thing that stops a run,
because the watchdog reporter in front of it was bypassed, and **the source of
the all-ones value is not yet identified.** Recording it as an open defect is
more useful than patching the reader, because patching the reader would hide a
value that some producer is still writing.

### Why there is no page patch for this one

An earlier reporter did get a page patch, and the difference is instructive.
`0x023cf683` was reached only through one comparison, so NOPping that branch was
a complete answer. `0x052ec9f6` sits on the normal path — it is the title reading
a field it expects to be a pointer, thousands of times a frame. There is no
branch to redirect and no store to skip: skipping the read would leave `ecx`
holding whatever the previous instruction left there and hand a garbage count to
whatever uses it next.

So this one is left alone deliberately. A patch that makes a wrong value look
acceptable is worse than the fault, because the fault is at least located.

## A pagefile that cannot grow as fast as the layer asks it to

One run ended in a Rust abort, `0xc0000409`, with 22 warnings inside a 0.26 s
window, and the counts for these patterns are **zero in every earlier run**:

```
16 x victory_hle::modules::xmem: mapping physical pages failed (not a placeholder?)
       address=0x766c10000 len=65536
       error=The paging file is too small for this operation to complete.
 5 x victory_hle::modules::dstorage: request failed: reading the source ...
 1 x victory_gpu::queue: a page mapping failed pool=0xe1c800000
   -> memory allocation of ... failed
```

The error is worth reading exactly. `ERROR_COMMITMENT_LIMIT` is documented as
"the paging file is too small for this operation to complete" and it is returned
when *committing* fails, not when the system is merely short of free RAM. What
made it surprising here is that the machine had room on paper: commit limit
49,216 MB with 6,469 MB free at the time of checking, and D: carrying a pagefile
allowed to reach 32,768 MB while holding 21,356 MB.

The likely reason is the initial size. Both pagefiles are configured
`initial 16 MB, max 32768 MB` — growth is on demand, in a burst, and the layer
was asking for 64 KiB mappings at tens of megabytes a second. A pagefile that
must extend itself first can lose that race even with the capacity available,
and `ERROR_COMMITMENT_LIMIT` is what losing it looks like.

This is not something the layer can fix, and it is not something an
unelevated process can change. It is recorded here so the next person to see
`0xc0000409` next to a burst of `mapping physical pages failed` does not spend a
day looking for a leak: check the pagefile's *initial* size, not only its
maximum.

## Three patches, three new fault sites: the readers were never the owner

This is the most important negative result in this document, because it is the
one that would have wasted the most effort.

The fault shape repeats exactly. Each of these is a `test` that rejects zero,
followed by a dereference:

```
0x023cf670  7511           jne   0x23cf683        (GPU Loc Sig check)
0x02215c35  c70425...      mov   [0], 0           (frame-time watchdog)
0x052ec9f1  4885c0 742b    test rax,rax / je       ... 0f b7 48 08   <- read -1
0x0008f919  4885c0 743f    test rax,rax / je       ... 0f b7 50 18   <- read -1
```

Bypassing the first two moved the death rather than ending it, and the runs
that followed produced **three different faulting RVAs in three runs**:

```
20261130-162416  0x4e335b4, 0x52ecfeb, 0x8f92a
20261130-111616  0x52ec9f5
20261130-110213  0x1d75ac, 0x51d096d, 0x52ec9f5
20261130-104440  0x2215c35
20261130-101403  0x2215c35
```

All of them read `0xffffffffffffffff`. So this is not one bad pointer: it is
**one bad value reaching many readers**, each of which checks for null and none
of which checks for "no".

### The patch-shape lesson

The tempting fix is the one I kept reaching for — NOP the dereference, or
redirect the branch, at each new site. That is a consumer patch, and the
evidence says so: when fixing a reader produces a *new* reader at the same
shape, the reader was never the owner. The owner is whatever leaves the title's
field holding all-ones.

It is worth being precise about why the reader patch cannot work. These are not
error paths. `0x0008f92a` runs on the hot path, thousands of times a frame; the
value it reads is meant to be a live object. Skipping the read leaves the
destination register holding whatever the previous instruction left there, and
hands a garbage count to the next consumer. A patch like that converts a
located fault into an unlocated one.

### What the owner evidence points at

Two concrete refusal sites in the layer, both of which leave the title without
an object it asked for:

```
WARN victory_gpu::pipeline::host: host mesh pipeline refused with the launch
  stage: made without error=The parameter is incorrect. (0x80070057)
  shaders=[mesh f5e50eb2108c425b, pixel ce3f0432a08f1d35]

WARN victory_gpu::device: a pipeline creation method that is not implemented:
  the title goes without this pipeline slot="0x1c8" calls=8
```

`0x1c8` is a stub returning `E_NOTIMPL` (`crates/victory-gpu/src/device.rs`), and
it fires 16 times a run. The mesh refusal is a genuine `CreateGraphicsPipelineState`
rejection. Either could be the producer of the value that later reads back as
all-ones — a title that stores a sentinel when creation fails is ordinary C.

### The instrument that settles it, and was sitting unused

`crates/victory-gpu/src/host.rs:6428` already can name the exact invalid field:

```rust
pub(crate) fn log_messages(&self) -> Option<String>   // first ERROR severity message
```

and `fail()` at `host.rs:533` uses it, appending `; debug layer: {first}`. But it
only has anything to report when the D3D12 debug layer is on, which in a
diagnostics build means `VICTORY_D3D12_DEBUG=1` (`host.rs:578`, `host.rs:581-582`).
**Every run so far has been without it**, so `0x80070057` has been reported with
no explanation attached, repeatedly, across dozens of attempts.

That is the next thing to run, and it needs no code change: one launch with
`VICTORY_D3D12_DEBUG=1` should turn "the parameter is incorrect" into the name
of the parameter.

## The producer, found: a refused page mapping, and the size it asked for

With the boundary line in place, the first run that reached the wall said it in
one line, immediately after the cause underneath:

```
WARN victory_hle::modules::xmem: XMemMapPhysicalPages refused: the title is
  given null and will carry a sentinel address=0xe1c800000 pages=99776

VIctory: Windows commit limit reached while committing 67108864 bytes of
  physical pages: The paging file is too small for this operation to complete.
  (os error 1455)
System commit: 54753 MiB of 54780 MiB in use.
Close other applications or increase the Windows paging file size, then retry.
```

So the chain is closed end to end:

1. The title asks for **99,776 pages in one `XMemMapPhysicalPages` call** at
   `0xe1c800000` — the UMA pool's base, the same address an earlier run
   reported as `victory_gpu::queue: a page mapping failed pool=0xe1c800000`.
   That is 99,776 x 4,096 = **389.8 MB, not 6.4 GB**: an earlier revision of
   this document said 6.4 GB and was wrong by a factor of 16.
2. The mapping is already split into 64 MiB pool slabs
   (`crates/victory-hle/src/modules/xmem.rs:561`, `let slab = if pool { 64 * MIB
   / PAGE } else { n };`), so the charge that failed was **one 64 MiB slab**
   (`committing 67108864 bytes`), not the whole range.
3. The failure came at the very end: `System commit: 54753 MiB of 54780 MiB in
   use` leaves **27 MB**. A 64 MiB slab cannot fit in 27 MB, so
   `ERROR_COMMITMENT_LIMIT`.
4. `XMemMapPhysicalPages` returns null; the title stores a sentinel.
5. Readers that test for zero dereference `0xffffffffffffffff`.

The reader sites were symptoms three levels removed from the cause. This is why
patching them produced new sites each time.

### What is and is not a layer defect here

Not a layer defect: the title legitimately maps a 6.4 GB range in one call, and
`MEM_COMMIT` charging the whole range up front is Windows semantics. A console
with 13.5 GB reserved for the title has no such charge against a shared limit.

A layer defect, and worth stating: the section already tracks a per-page
committed bitmap (`Section::is_committed`, `Section::note_committed`), so the
machinery for committing a run incrementally exists — but `Section::commit`
calls `commit(at, n * PAGE)` for the whole run, so the peak charge is the whole
run. Committing in blocks would not conjure the memory, but it would turn one
all-or-nothing 6.4 GB charge into a progressive one that fails at a named block
rather than failing the entire mapping.

The pagefiles cannot be raised from this session: it is not elevated, and the
configured `initial 16 MB` on all three is why allocation lags a burst. That is
a user-side action.

### Measured host state at the moment of failure, and later

At failure: `System commit: 54753 MiB of 54780 MiB in use`. Measured separately
with the engine dead: limit 53,748 MB, in use 36,194 MB, free 17,554 MB; RAM
23,764 MB with 8,012 MB free. The largest commit holders were all outside the
engine: node 2,581 MB, python 2,255, python 1,951, python 1,707, node 1,406,
python 1,173, floorp 866, floorp 837.

`XMemGetWorkingSetStatistics` was called **zero** times, so the title never asks
its budget and no console flag can change what it budgets from.

## A gate you can override is not a gate

The commit gate refused correctly for hours and was then overridden, by hand,
into a run that could not start. The evidence is small and complete:

```
card           7810 MB free of 8188 MB (147 MB in use)     <- the card was fine
REFUSING TO LAUNCH ... (not reached: the host override was passed)
```

The launcher was called as `-CommitMinMb 3000`. The engine mapped its pool into
**27 MB** of remaining commit, failed on a 64 MiB slab, and died:

```
VIctory: Windows commit limit reached while committing 67108864 bytes
System commit: 54753 MiB of 54780 MiB in use
```
131 log lines, **zero fps lines** — it never presented a frame. The measured
peak on this host is 12,337 MB private, so a run admitted with 3,000 MB of
commit free is doomed before the window opens, and the only thing the admission
produced was a 4-minute wait and a misleading log.

The launcher now has a floor of 12,000 MB that a per-call override cannot go
below unless a separate `-AllowUndersized` switch is passed, and when it fires
it says what the floor is, what was asked for, and why the difference matters.
The override still exists, because a deliberately short diagnostic run is a real
need — but "admit this one anyway" is now a second, visible decision instead of a
silent consequence of reusing a tuning parameter.

Worth stating plainly because it cost the most time of anything in this session:
**a diagnostic run that dies during startup produces evidence that looks exactly
like evidence about the failure you were chasing.** The startup death here was
read as a new crash class for several minutes before the log length gave it
away — 131 lines is not a run.

### A cheap check that catches this in one line

```
(Select-String -Path $log -Pattern 'fps,' -AllMatches | Measure-Object).Count
```

Zero means the run never rendered. Check it before drawing any conclusion from a
log, because every other number in a startup death is noise.

## A refusal that discards the whole mapping

The layer's page allocator served a pool mapping in 64 MiB slabs and treated
the mapping as all or nothing: one slab the host would not commit and the whole
request returned zero pages. The title is then given null for the entire range,
stores a sentinel, and a reader that tests only for zero dereferences
`0xffffffffffffffff`.

Measured case, from the boundary warning added for exactly this
(`XMemMapPhysicalPages refused: the title is given null and will carry a
sentinel address=0xe1c800000 pages=99776`):

```
Victory: Windows commit limit reached while committing 67108864 bytes of physical pages:
  The paging file is too small for this operation to complete. (os error 1455).
System commit: 54753 MiB of 54780 MiB in use.
```

99,776 pages is 389.8 MB, asked for as seven 64 MiB slabs. `System commit` left
27 MB free. Every slab was refused, so the mapping failed, so the title carried
a sentinel for all 389.8 MB — although **1 MiB pieces would all have fitted**.

The fix offers each slab largest first and halves it down to 1 MiB before
giving up: seven attempts for 64 MiB, one attempt for a slab already at the
floor. The same pages served in finer pieces are the same pages; only the
batching differs. The fallback logs the wanted and given page counts and the
commit free at the time, because the figure that matters is how much room was
actually left.

This is worth separating from the crash it was found next to. The commit wall
is a *real* resource limit and the allocator was making it worse than it had to
be. It is not the same thing as the intro abort.

## Bypassing a reporter moves the fault, it does not remove it

Three byte patches bypass the title's own abort reporters:

| rva | what it bypasses |
|---|---|
| `0x23cf670` | the GPU locator signature check |
| `0x2215bdc` | one branch into the watchdog reporter |
| `0x2215c35` | the reporter's null store itself |

All three are confirmed applied in the log:

```
image patch applied rva=0x23cf670 was="7511" now="eb1c"
image patch applied rva=0x2215bdc was="732e" now="9090"
image patch applied rva=0x2215c35 was="c704250000000000000000cc" now="909090909090909090909090"
```

The run that carried all three then died at **`0x1e6c29f` with `0x80000003`** —
an address that had never been a fault site before. So the reporters were
symptoms, and silencing them relocates the death to the next place the title
notices something is wrong.

The lesson, recorded because it cost several rounds: **do not chase the fault
address.** The fault address is where the title chose to complain. The producer
is elsewhere, and the only reliable way to find it is to make the layer speak
where it currently stays silent.

## Why a pagefile with a 32 GB maximum still says "the paging file is too small"

Both pagefiles on this host are configured `initial 16 MB`:

```
c:\pagefile.sys  initial 16 MB  max 4096 MB    allocated 4095 MB
d:\pagefile.sys  initial 16 MB  max 32768 MB   allocated 25887 MB
```

`Win32_PageFileSetting` reports the configuration, `Win32_PageFileUsage` reports
what the system has actually grown to. The gap between them is the whole
problem: the pagefile grows on demand, and a growth step can fail when the
demand arrives as one large request rather than as a slow climb.

That is the shape of this failure exactly. The system commit limit was 53,746 MB
with 43,301 MB charged, leaving 10,445 MB — plenty in principle. But the layer
asked for **64 MiB in a single `CreateFileMappingW` with `SEC_COMMIT`**, the
file could not grow by that step, and the call returned `os error 1455`
("The paging file is too small for this operation to complete"). The message
names the pagefile; the cause is the request's granularity.

Two consequences worth keeping:

1. **A commit total is not a commit budget.** `10,445 MB free` was true and
   useless. What matters is whether the next single allocation fits.
2. **Smaller requests are the fix, not a bigger pagefile.** Serving the pool in
   1 MiB pieces instead of 64 MiB pieces needs no administrator rights and no
   reboot. Raising `initial` would help too, but this session is not elevated,
   so that is the user's call and not something the layer can rely on.

The `initial 16 MB` on `E:` is also worth knowing about: `e:\pagefile.sys` is
configured for up to 128 GB on the 33 MB/s USB drive and does not exist on disk.
It is dormant, but if it ever activates it would be catastrophic for this
workload. Leave it alone deliberately rather than by accident.

## The allocation size is the diagnosis

Three runs in a row died on a Rust allocation failure, and the sizes tell the
whole story without any other instrument:

| run | what failed to allocate |
|---|---|
| 2026-12-01 03:24 | `12582912` bytes (12.5 MB) |
| 2026-12-01 04:31 | `2691861` bytes (2.7 MB) |
| 2026-12-01 05:23 | `204816` bytes (204 KB) |

A logic bug does not shrink. A process that runs out of commit does: each run
got further into the world, each had less left, and each therefore died on a
smaller request. **Read the size before reading anything else** - a 200 KB
allocation failure is not a code path, it is a wall, and no amount of looking
at the caller will move it.

`RUST_BACKTRACE=1` was set for the last two of those runs and printed
`skipping backtrace printing to avoid potential recursion`, because the
backtrace itself needs memory to format. That is a useful confirmation rather
than a disappointment: **a backtrace that cannot be printed is itself evidence
of exhaustion.** Do not set out to symbolise a failure that refuses to
symbolise; read the size instead.

The other number that goes with it, from the last run's own accounting:

```
memory: 10642 MB private (9074 MB of it in memory;
        the PC has 531 MB free and 1195 MB left to commit)
memory map (139966 regions, 1533 ms):
  the title's heaps                    4629 MB (1546 MB in memory)
  views of the title's pages          13691 MB (3025 MB in memory)
  process heap segments                 828 MB  (691 MB in memory)
  write-combined                       2752 MB  (393 MB in memory)
  other private allocations >= 1 MB    2204 MB (1699 MB in memory)
  files and other mappings             9089 MB (2682 MB in memory)
  programs and libraries                488 MB  (136 MB in memory)
```

`views of the title's pages` is the growth: 6,427 MB reserved at the first
sample, 13,691 MB at the last. Those are `MapViewOfFile3` views of the
pagefile-backed sections the physical page table owns, and each one charges
commit as it is touched. This is why texture eviction, however well it works
(it does now - 48 evictions in one run), cannot relieve this wall: the copies
it releases are a different 1.5 GB.

## A quiet switch is indistinguishable from a missing one

`VICTORY_KEYS` (scripted input, so the account picker can be driven without
focus and without a controller) had been used for several runs and had never
logged anything. That was read as "the keys did not fire", and it was reported
as a blocker.

It was wrong. `scripted()` reported nothing because it had no reporting. Adding
two lines - one when the list parses, one when each key is first held - settled
the question in one run:

```
scripted keys parsed count=5 list=100:Enter,160:Enter,220:Enter,280:Enter,340:Enter
scripted key held at=100.0 vk=13
```

The keys were arriving the whole time. The lesson generalises: **when a
diagnostic switch produces no output, that is not evidence about the feature,
it is evidence about the diagnostic.** Either it reports, or its silence means
nothing. Every switch added to this layer should say something the first time
it is consulted, and this one now does.

One refinement worth keeping, because the first version cost a run: the press
report was written on every poll, and the poll runs every frame, so 42 lines of
`scripted key held` appeared for four presses. It now marks each offset once.
Report once per event, not once per observation.

## A title that never frees and a layer that never releases look the same

`XMemFreePhysicalPages` removed page numbers from the physical table and did
nothing else. That is correct as far as it goes - the comment above it says
pages still mapped stay readable through their views until unmapped - but it
left one question unanswerable: **does the title return memory at all?**

Three different worlds all produce the same log:

1. the title never frees, so the table grows because the workload grows;
2. the title frees, but the layer keeps the section alive, so the table shrinks
   while commit does not;
3. neither, and the apparent growth is something else entirely.

The counters now separate them. `pages_held` and `sections_held` come from the
table itself, `views_mapped` from the view map, and `pages_freed` accumulates
what the title handed back. Printed every 256 calls, so a run that never frees
still says so once, cheaply.

The distinction matters because the two failure modes need opposite responses.
If the title never frees, nothing in the layer can help and the wall is the
workload. If the title frees and commit stays high, the layer is holding
sections open and that is ours to fix - `title_memory_section_closed` exists
to release the GPU side's charge for exactly this reason, and it only runs
when the last `Arc<Section>` drops.

This is the same lesson as the scripted-input switch, one layer down: **a
subsystem that reports nothing is not evidence that it does nothing.** Both
were silent, and both silences were read as answers.

## Reserved flat can mean two opposite things

`memory map` reports `reserved` and `resident` per kind of mapping. Between the
first and last sample of a run, `reserved` for the title's pages rose 6,427 to
13,691 MB while `resident` rose far less. That figure alone cannot answer the
question that matters:

1. the title never gives address space back, so it grows with the workload;
2. the title gives it back and the host keeps the reservation, so it grows
   because of us.

Both leave `reserved` climbing, because a reservation we failed to release still
counts exactly like one the title never released. `XMemVirtualAlloc` was the
place that could tell them apart and it said nothing: its only log line is
guarded by `base.is_null()`, so every `MEM_RELEASE` - the calls that give memory
back - produced no output at all. The switch was not broken, it was silent, and
a silent switch reads as an absent one. That is the same defect twice in one
session, in `VICTORY_KEYS` and here.

Releases are now counted with the bytes returned and the ones the host refused,
printed every 256 calls so a run that never releases still says so once.

The general rule this session keeps re-learning: **before blaming a subsystem
for doing nothing, make it say something.** Every time a diagnostic was added
to a quiet path, the answer arrived in one run - the refused pipeline field, the
refused page mapping, the wave-64 program, the scripted keys. Every time the
answer stayed missing, the path had no voice.

## When the fault pointer is 154 GB, it is a freed allocation and not a wall

The failures this session fell into two shapes, and they need opposite
responses:

1. `read 0xffffffffffffffff` - the title dereferenced its own `-1` sentinel,
   which it stored because a mapping was refused. A resource wall.
2. `read 0x2400230008` - a pointer that is neither zero nor a sentinel but an
   address far above every range in use. 0x2400230000 is about 154 GB. The
   other live pointers in the same register dump (`0xe14d7f100`,
   `0x6838303d0`, `0xd36944270`) are ordinary host addresses; this one is not
   mapped at all.

The second shape is a **use-after-free**: a field still holds where something
used to be. It arrives at `0x52ecfd9`, reached from `0x52ecfbd
mov rdx, qword ptr [rdi + 0x58]`, so the title read its own object field and
found a dangling address there.

The diagnostic that separates them is already in the build. Before blaming a
wall, check the three counters this session added:

- `physical pages freed` - if it never prints, the title never returns pages;
- `XMemVirtualAlloc releases` - if it never prints, the title never releases
  address space either;
- `XMemMapPhysicalPages refused` - if it never prints, no mapping was refused.

A run with **all three at zero** and a wild pointer cannot be a memory wall. In
that run the host was healthy and the title read memory it had already given up.
That is the opposite direction of effort from tuning budgets, which is where
many earlier runs went.

This is the fifth silent subsystem this session: the scripted keys, the release
path, the free path, the map refusal and the pipeline refusal were all reporting
nothing, and each silence was read as an answer. The pattern is strong enough to
be a rule: **when a run fails, first ask what the layer is not saying, not what
it is not doing.**

## The counter was on the wrong function

Three counters were added to answer one question - does the title ever give
memory back - and all three printed nothing:

- `physical pages freed`, in `XMemFreePhysicalPages`;
- `XMemVirtualAlloc releases`, in the XMem allocator's `MEM_RELEASE` branch;
- and their absence was read as "the title never frees".

That reading was wrong, and the way it was wrong is worth keeping. The title
does not free through either of those. It frees through the console's kernel
call, which the layer exports as **`VirtualFree`** from
`crates/victory-hle/src/modules/xmem/virtual_memory.rs`. That path had no
counter at all, so the title could have been freeing terabytes and every switch
would have stayed silent.

This is the same mistake as the release branch itself (guarded by
`base.is_null()`, so releases logged nothing), one level up: **I instrumented
the function I expected the title to use, not the function it actually calls.**
The fix is always to grep for the export table first -
`hle_export!(VirtualFree)` - and instrument the export, not the internal
helper that happens to share its name.

The new counter separates four outcomes, because they need different
responses:

- `released_mb` - the title freeing, as it should;
- `refused_boundary` - the address was not one of ours;
- `refused_lazy` - the lazy page path declined;
- `failed_by_host` - Windows said no.

A refused free is worse than a refused allocation: the title believes the bytes
are gone and may ask for the same size again while the address space stays
mapped, so the run grows and the growth is attributed to whatever allocated
next.

## The page table cannot shrink, and the arithmetic says that is fine

`XMemAllocatePhysicalPages` hands out page numbers from `physical.next_page`,
which starts at `0x10_0000` and is only ever added to:

```
let first = physical.next_page;
physical.next_page += n * FRAMES;      // FRAMES = 16 for a 64 KiB page
```

Nothing rewinds it, because the title never calls `XMemFreePhysicalPages` (the
counter added earlier reports zero calls in every run). Each entry in
`physical.pages` holds an `Arc` to its section, so a section stays reachable for
as long as any of its numbers is in the table.

It is tempting to call that the leak. **The arithmetic says it is not, at this
scale.** The title stores numbers as 21-bit `number >> 4` and rebuilds them with
`<< 4`, so the addressable window ends at `0x2_0000_0000`. From `0x10_0000`
that is 2,031,616 page slots, and at 64 KiB each it is **124 GiB of headroom**.
A run that dies around 12 GB has used a tenth of the window.

The same arithmetic closed a different question. The fault that ended the last
run read `0x2400230008` - **144 GiB**, which is 136 GiB beyond the window the
title can represent at all. A page number cannot produce that address, so the
wild pointer did not come from number exhaustion or aliasing. It came from a
stale pointer to something already released, which is the use-after-free the
other note describes.

So the table is a real floor on how far a run can shrink, worth reporting, and
not the thing that kills the run. Both facts are now in one place so the next
reader does not spend a round on the first and miss the second.

## Two free figures, and the gate that only read one

The worst run so far ended like this:

```
memory: 11838 MB private (9083 MB of it in memory; the PC has 204 MB free and 1733 MB left to commit)
WARN victory_gpu::host: no mapped buffer error=Not enough memory resources are available ... size=131072
ERROR victory_gpu::host: a host command list did not close (0x8007000E); debug layer:
  ID3D12Device::CreateCommittedResource: Returning E_OUTOFMEMORY, meaning memory was exhausted.
kelvaroq: Le moteur natif s'est arrete (exit code: 0x887a0005).
```

Read the two figures in that first line. The host had **204 MB of RAM** and
**1,733 MB of commit**. One is nearly gone, the other is comfortably healthy, and
the layer died of the one that was gone.

For the three samples before it, the same pair reads 239/1910, **147**/1682,
204/1733. At no point did commit approach its floor. The process peaked at
11,838 MB private, not at the 18 GB that was first assumed - the 18 GB figure
was an outside observation and does not appear anywhere in the log, so the
honest statement is "it peaked near 12 GB and left the host with 147 MB".

### Why commit was the wrong figure to trust

A committed page still has to be *resident* before it can be handed to a
resource. Commit is headroom in the pagefile-backed pool; RAM free is whether
the machine can actually reach the memory it has already promised. When the
first is 1.7 GB and the second is 147 MB, the allocation that fails is the
resident one, and `CreateCommittedResource` reports `E_OUTOFMEMORY` exactly as
the log shows.

The gate that was supposed to stop this read only commit:

```rust
pub(crate) fn room() -> bool {
    texture_headroom(false) != 0 && host_commit_ok()
}
```

`host_commit_ok` goes through `crate::host::available_commit()`, which reads
`ullAvailPageFile`. The companion probe `available_physical_ram()`, which reads
`ullAvailPhys`, had existed all along and was called from exactly three places -
`shadow.rs`, `texture.rs` and `library.rs` - each of them to decide how long to
*dawdle* (`ram_idle_ms`), never to decide whether to allocate. So the upload gate
answered **yes** for the entire stretch in which the machine was being killed,
and it logged "short of committed memory" exactly once in the whole run, at the
end, after the death.

### The fix

`room()` now requires both, and each has its own floor:

```rust
pub(crate) fn room() -> bool {
    texture_headroom(false) != 0 && host_commit_ok() && host_ram_ok()
}
```

`VICTORY_HOST_RAM_FLOOR_MB` defaults to **768** and `0` switches it off. It is
deliberately lower than the commit floor's 1,536 MB, because the two resources
recover differently: commit comes back only when somebody frees a section, while
RAM is recovered continuously by trimming working sets and paging. A host that
is briefly tight is not a host that cannot commit. Below roughly 150 MB the
shell and the desktop are already being starved, which is the state that took
`explorer.exe` down on an earlier run - so 768 MB is the margin that stops the
run before the desktop pays for it, not the margin that lets the run continue.

An unanswerable host still counts as having room, the same courtesy the commit
gate makes. A probe that fails once must not disable every upload for the rest
of the run.

### The test that would have caught it

`the_measured_death_state_is_not_room` asserts the real numbers rather than the
shape of them:

```rust
let commit = Some(1_682 * mib);
let ram = Some(147 * mib);
assert!(super::commit_verdict(commit, commit_floor),
    "the old gate alone said yes here, which is the whole defect");
assert!(!super::commit_verdict(ram, ram_floor),
    "147 MB of RAM against a 768 MB floor must refuse");
```

The first assertion is the one that matters. It pins the *old* decision as
passing, so the test documents why the second gate had to exist, and it would
have failed the moment anybody removed `host_ram_ok` from `room()`.

### What this does not fix

It does not make the run smaller. It converts an uncontrolled death at the peak
into a refusal to upload once the host is nearly out, which is the difference
between an engine that stops growing and a machine that stops working. Where the
11.8 GB goes is still open: the memory map shows it is dominated by
reservation, not residency, and the per-page views churn rather than leak.

### The refusal that said nothing

The first version of this gate refused correctly and reported nothing. That is
the same defect this file records twice already - a switch that is in the binary
and never speaks looks exactly like a switch that is missing - and it would have
left the next reader with a queue that stopped and no reason for it.

The commit gate had always announced itself every five seconds:

```
WARN victory_gpu::resource: the host is short of committed memory: holding back host copies until it recovers
```

The RAM gate now does the same, with the same interval so a host that sits just
under the floor for a minute costs twelve lines rather than one per frame:

```
WARN victory_gpu::resource: the host is short of RAM: holding back host copies before the desktop pays for them
```

The distinction the two messages carry is the point of having both. "Short of
committed memory" means the machine has promised more than it can back and will
recover when a section is freed. "Short of RAM" means the machine cannot keep
what it already promised resident, which is the state that starves the desktop,
and no amount of commit headroom helps it.
### A soft instrument below a hard one is dead code

The RAM floor was first set to 768 MB. Two runs were launched to watch it work
and neither ever printed its message, because an external watchdog was already
killing the engine at 1,200 MB of free host RAM:

```
KILLING because the host has only 854 MB free (floor 1200 MB) while the engine holds 4748 MB
KILLING because the host has only 253 MB free (floor 1200 MB) while the engine holds 4747 MB
```

Both kills are above 768, so the in-engine gate was never consulted in the only
range where it could have acted, and every conclusion drawn from its silence
would have been wrong. The watchdog was doing its job; the gate was placed where
it could not run.

The general rule this is an instance of: when a hard instrument and a soft one
watch the same quantity, the soft one's threshold has to be the looser of the
two, or it never fires. A gate is useful only if there is a band in which it
refuses *and the run continues* - otherwise it is indistinguishable from absent.

The floor is now 2,048 MB against a 1,200 MB kill floor, which leaves 848 MB in
which the gate can hold uploads back while the run keeps presenting frames. The
engine's own default stays at 768, because a bare engine does not know whether a
watchdog exists; the launcher raises it to 2,048 because it does know.
## The floor before the first frame

Every run this session died inside twenty-five seconds having presented nothing,
and the counters could not say why: `log_memory` is only reached from the
per-frame statistics, and the address-space walk inside it fires on every sixth
line, so a run with zero frames had zero walks. Three runs with the pool commit
cap at 3000, 1200 and 800 MB all reached the same 4.7-5.6 GB and died, which
ruled the pool out but named nothing else.

`start_early_walk`, called from device creation, walks the space eight times
over the first minute on its own thread. The first walk puts the state at six
seconds: 4,557 MB of title heap reserved with **79 MB resident**, against 8,202
MB of file and other host mappings with **1,784 MB resident**. Twelve seconds
later the resident total has gone 2.0 GB to 8.7 GB, and the two lines that
moved are

    4,557 MB (79 MB)  ->  4,581 MB (454 MB)    the title's heaps
    8,202 MB (1,784 MB) -> 9,088 MB (5,474 MB) files and other host mappings

so the growth is residency, not reservation, and it is concentrated in views
placed at host addresses. Those are the pool's slab views: `View::map` in
`crates/victory-hle/src/modules/xmem.rs` uses `MapViewOfFile`, which places at
a host address, whenever the section has no pre-reserved whole-section view.
A 4,096-region walk costs 149 ms at six seconds and 1,062 ms at eighteen, which
is the price of asking this question at all.

What this means for the host: the engine's footprint before it renders anything
is dominated by pool pages that are actually touched, not by anything it
reserves, so a cap on how much the pool may *request* does not bound what it
costs. The measured figure is 7,232 MB private at 27 seconds with the host at
261 MB free, and that is the number a launcher gate has to survive.
## The 8 GB that was never ours

Eighteen runs in a day, every one dying at 20-27 s, and every counter I had said
the process was smaller than the machine. The counters were not wrong; they were
answering a question I had not asked. `memory map` splits the address space by
kind, and its last kind is `files and other mappings at host addresses`. For
weeks I read that line as "the exe and some DLLs". It was 9,089 MB.

Two instruments closed it. First a histogram of those mappings by whole
allocation size, which reported a single mapping of `8192.00 MB`. Then
`K32GetMappedFileNameW` on every one of them over 16 MiB, which printed:

    8192 MB at 0x2893bf30000: \Device\HarddiskVolume3\Users\...\NVIDIA\DXCache\408da938415ef499.nvph
    20 MB at 0x288ebc50000: no file (a pagefile-backed section)

The driver's compiled-shader cache, mapped whole into the process that compiles
shaders. That directory held 396 files and 11,134 MB; that one file was
8,589,934,592 bytes exactly. Resident memory summed to 8,423 MB against an
engine private of 7,263 MB, and the difference is this file-backed mapping. It
is evictable, it is not private, and no budget of ours could ever have seen it.

That is why every theory failed in the same way. Pool caps, commit gates, RAM
floors and texture eviction all measure or bound *private* memory. A mapped file
is none of those things.

### What the measurement changed

Before clearing the cache, the same flags gave 9,089 MB of host-address mappings
with 5,483 MB resident. After clearing, 402 MB with 389 MB resident, and the only
mapping left over 16 MiB was our own 372 MB pipeline library. The engine then ran
**eleven minutes with memory flat at 9,510 MB** and zero crashes, where every
previous run had died inside 27 s.

The honest caveat: it was still on the account picker at 13 draws a frame. What
the cache change bought was survival, not the world. Two separate things were
being conflated - the title's own abort reporters, and a host that could not keep
it alive long enough to reach one.

### It is a workaround, and it grows back

Clearing is safe by construction: a shader cache holds no user content and the
driver recompiles what it needs. It also regrew 274 MB within 25 s. So the
launcher clears it before every launch and prints how much it took:

    driver cache   cleared 272 MB in 2 files (13 in use by the driver, left alone)

The durable fix is not here yet. Either `DXCache` needs a size bound, or this
title's compiles need to stop being the biggest producer on the machine. Until
then, a launch that skips the clear is a launch that inherits every earlier run's
garbage.

## The budget that stopped the loading screen

Set 2026-12-01, measured the same evening, reverted and unset.

`VICTORY_TEXTURE_BUDGET_MB` was set to 2000 in the launcher on the reasoning that
reclamation needs a budget below the working set to create pressure. That
reasoning was never measured; the first live run with the value refuted it.

A run that otherwise presented 30 fps steadily sat on the title's key-art
loading screen with:

```
textures picked by index: 5950 uploaded so far (1945 MB), 16855 waiting
```

16,855 textures were queued behind a 2000 MB budget that had already filled to
1945 MB. The texture queue is exactly what a loading screen waits for, so a
budget below the working set does not "let the queue push back" - it stops the
loading screen from ever finishing. With the value unset the same run drained
the queue to `0 waiting` and reached a second, different loading screen.

The reclamation the budget was meant to arm is owed to two other things, both in
place and measured: `VICTORY_TEXTURE_EVICT_FRAMES` counts wall clock as well as
frames (patch 0085), and `room()` refuses on free RAM as well as on free commit
(patch 0077), which is what sets the upload pressure reclamation needs. The
budget was therefore both redundant and harmful.

### The loading screen is not I/O bound

Worth recording because the opposite is the obvious guess on this machine, whose
streamed data sits on a 35 MB/s USB link:

```
E: disk read     0 B/s   (three 2-second samples, mid loading screen)
D: disk read     0.1-0.3 MB/s
```

and the engine's own process counters: `ReadOperationCount` unchanged across a
30-second window, `0.0 MB` read. Whatever the loading screen is waiting for, it
is not the disk, so moving the 86 GB of streamed data onto the NVMe would not
shorten it. What it is waiting for is the texture queue, and that queue is gated
on host memory.

### Two A/B results that closed hypotheses

- **The D3D12 debug layer does not block startup.** With everything else equal,
  `VICTORY_D3D12_DEBUG=1` produced a 2,099-line log with 22 fps lines and
  `VICTORY_D3D12_DEBUG` unset in the other arm produced 4,361 lines with 24 fps
  lines. Both ran past device creation. The startup deaths that looked like the
  layer were host RAM contention at launch.
- **Scripted keys do reach the title and do advance it.** `VICTORY_KEYS` at
  70/120/160/200/250 s with a mix of Enter and Y moved the title from its account
  picker to one key-art loading screen and then to a second, different one. The
  draw count stays at 11-13 because those screens are 11-13 draw frames; open
  world frames are in the hundreds.

## The loading screen needs the host, not the disk, and the host does not have it

Measured across 2026-12-01 evening, after the 8 GB driver cache was cleared and
every fix above was in the binary.

The title reaches its key-art loading screens and stays there. The texture queue
is the thing it waits for, and that queue is gated on host memory:

```
t= 65s  up   562 (  202 MB) wait     72 |  13 draws | eng  9,117 MB free 5,179 MB
t=130s  up   648 (  270 MB) wait     19 |  12 draws | eng  9,522 MB free 3,456 MB
t=195s  up  5461 ( 1323 MB) wait   7283 |  12 draws | eng 11,356 MB free 1,508 MB
```

Uploads run while the host has room, and stop the moment `room()` refuses.
`short of RAM` fired 7 times in that run with free RAM between 1,064 and
6,446 MB. So the sequence is: the title streams textures, uploads push the
engine to ~11 GB, the host drops under the floor, the gate holds the uploads
back, the queue never drains, the loading screen never finishes.

A memory map diff over one run shows where the growth is, and it is not one
thing:

```
the title's heaps                reserve   4558 ->   4628 (   +70)  resident   203 ->  1554 (+1351)
views of the title's pages       reserve   6841 ->  13091 ( +6250)  resident    10 ->  2648 (+2638)
process heap segments            reserve     94 ->    862 (  +768)  resident    92 ->   856 (  +764)
write-combined                   reserve    294 ->   3392 ( +3098)  resident   281 ->   637 (  +356)
other private allocations >1 MB  reserve    497 ->   2249 ( +1752)  resident   467 ->  2181 (+1714)
files and other mappings         reserve    386 ->    658 (  +272)  resident   375 ->   134 (  -241)
```

Every kind fills, and `views of the title's pages` doubles its reservation. No
single knob owns this; the title genuinely works in about 10-13 GB.

### The capacity arithmetic, stated plainly

- Host: 23,764 MB total.
- Engine at world load: 7,427 MB minimum, 10,306 MB in the best run, 13,325 MB
  at the worst observed peak.
- The user's own work routinely holds 7-18 GB: on 2026-12-01 at 23:44 a Python
  job held 7,662 MB across 7 processes, with node at 3,965 MB across 16.

So a run fits only in the windows where the host happens to be free, and the
watchdog kills it when it is not. Measured this session: the same flags produced
an 11-minute run at flat 9,510 MB on 2026-12-01 19:42, and died at 11,577 MB
peak two hours later with a Python job running. **The difference was the host,
not the layer.**

## The loading screen is gated on host RAM, not on the disk or the card

Measured 2026-12-02 over four launches with the same title and the same keys.
The sequence in every one is the same three steps, and only the third fails.

1. The texture queue drains, then empties: `uploaded so far 202 MB, 0 waiting`.
   The loading screen is finished at that point and the title asks for more.
2. The title then dumps a whole scene at once. One run went
   `0 -> 84 -> 666 -> 1702 -> 5984 -> 12535 -> 17496 waiting` in about 40 s.
3. Uploads stop, not because the card is full (2,874 MB in use of a 7,188 MB
   budget, 6,469 MB usable at the 90 percent line), but because the host has
   no RAM left to hold the copies the card would receive:
   `the host is short of RAM: holding back host copies before the desktop pays
   for them free_mb=1979 floor_mb=2048`.

So on this 23,764 MB host the loading screens are a memory problem wearing a
progress bar. Two measurements bound it:

- Refuted: the disk. With the queue stalled, `E:` read 0 B/s in three
  consecutive 2 s samples and the engine's `ReadOperationCount` was unchanged
  over 30 s. Moving the streamed data to the NVMe would not shorten a screen.
- Refuted: the per-frame texture budget. Raising it to the fork's 250 ms
  per-pass changed nothing, because the budget was never reached while 0 slots
  were due; the queue only grows once the host refuses the copies.

### What did move the number

In order of measured effect on the engine's own peak:

| change | peak private |
|---|---|
| none (baseline this session) | 13,325 MB |
| driver shader cache cleared before launch | 11,007 MB |
| + `VICTORY_LAZY_REMAP=1` | 9,173 MB |

`VICTORY_LAZY_REMAP=1` is the single largest lever: `views of the title's
pages` reserved grew +6,764 MB with eager mapping and +4,587 MB with the
lazy handler, and resident grew +3,019 MB against +1,824 MB. That is the
difference between a run that reaches 10.9 GB and dies and one that reaches
9.2 GB, and 9.2 GB is inside what this host can hold when its owner's own
work is quiet.

### Still not reached

No run has entered the world. Every one ends with the queue in the thousands
and the host at its floor, and the cap or the watchdog then stops it. The
remaining gap on a busy host is about 4 GB, and it is other processes' memory,
not ours to take.

## A fix already in the binary that ran in no run

`VICTORY_DISPLAY_MODE` was set by the tuning script to `1920x1080` and the
layer did report `display mode reported to the title width=1920 height=1080`.
The title ignored it and made a `presenting to a window width=3840 height=2160`
swap chain anyway, which `fit_into` then shrank to 1834x1032 - four times the
pixels, made and thrown away. Changing the layer to answer the host screen by
default is right on its own terms, but it does not recover this title's cost,
because the title does not consult the answer before sizing its buffers. Said
plainly here so the change is not mistaken for a win it did not deliver.

## Three memory strategies measured at the same elapsed time

The engine's peak private bytes are the difference between a run that reaches
the world and one that does not, so the levers were compared at matched
elapsed times rather than at their own peaks. Every run below used the same
title, the same flags and the same cleared driver cache.

| strategy | t | private | host RAM free | commit free |
|---|---|---|---|---|
| eager mapping, pool committed 3000 MB | 90 s | 9,548 MB | 3,041 MB | 4,239 MB |
| eager mapping, pool committed 1500 MB | 45 s | 8,980 MB | 4,599 MB | 5,769 MB |
| eager mapping, pool committed 1500 MB | 200 s | 11,281 MB | 673 MB | 2,965 MB |
| `VICTORY_LAZY_REMAP=1` | 15 s | 7,283 MB | 1,382 MB | 5,899 MB |
| `VICTORY_LAZY_REMAP=1` | 20 s | 7,416 MB | 1,322 MB | 5,746 MB |

The last row is not a peak: the run was killed by the host floor
(`the host has only 1170 MB free (floor 1200 MB) while the engine holds
7472 MB`). It never had the chance to grow, so the lazy figure at 20 s is a
lower bound on what it would have cost, not a measurement of its ceiling.

### What the memory map showed, before and after

At 11.3 GB private the eager run's accounting read:

```
the title's heaps                4,629 MB (1,556 MB in memory)
views of the title's pages       11,158 MB (1,563 MB in memory)   <-- 84% reservation
process heap segments              815 MB (  810 MB in memory)
write-combined                   2,820 MB (  601 MB in memory)
other private allocations 1 MB+  2,178 MB (2,111 MB in memory)
files and other mappings         7,789 MB (  438 MB in memory)
programs and libraries             488 MB (  204 MB in memory)
```

and the same walk with lazy remapping on read `views of the title's pages
6,500 MB (257 MB in memory)`. So the lever acts exactly where it was
predicted to act: the reservation side of the section views, not the resident
side. This is why every private-bytes budget set from the resident counters
was surprised - 84 per cent of that line is address space that eager
`MapViewOfFile3` charges the moment each page is mapped, and only the lazy
handler can avoid making those views at all.

### The pool cap is a true 1:1 lever that costs more than it saves

`VICTORY_UMA_POOL_COMMIT_MB=1500` produced `pool_charge_mib=1499
pool_budget_mib=768`, which confirms the exact relationship: the charge
tracks the cap, not the request. But at that cap the texture queue stalled at
`2512 uploaded so far (833 MB), 10235 waiting`, against roughly double the
uploaded count at the default cap. The queue is what the loading screen waits
on, so shrinking the pool trades engine memory for load time and never gets
the world on screen. Recorded as a negative result so it is not retried as a
win.

### The binding limit moved, and it is no longer the engine

In every one of the runs above the kill came from the host side, not from the
engine's own budget: `the host has only 1170 MB free (floor 1200 MB) while the
engine holds 7472 MB`, and earlier `... 772 MB free ... while the engine holds
6530 MB`. On a 23.7 GB host whose user-space processes hold 15-18 GB, the
engine is stopped at 6.5-7.5 GB - below every peak a run has ever needed to
reach the world. The honest reading is that the remaining gap is occupancy,
not a layer defect, and that no flag can close it.

Measured limit of the instruments, stated plainly: `VICTORY_LAZY_REMAP` is
read once and announces itself (`the lazy page handler is installed`), which
is the one thing that made this comparison possible at all - a previous
attempt to measure it failed because the switch was silent and the remap
counter stayed at 358 a second, indistinguishable from the feature being
absent.

## The startup growth is not gateable, and the gap is outside the process

Two more levers were measured and both are inert for this failure, which
further narrows what is left.

### The RAM floor cannot slow the startup growth

`VICTORY_HOST_RAM_FLOOR_MB` was raised 2048 -> 3000 on the theory that the
engine would then refuse work before the watchdog's 1200 MB kill line. It
changed nothing: the run died in the same place, 14 s in and at 5,975 MB
private. Reading the source explains why, and it is a real limitation rather
than a tuning miss:

```
resource.rs:1439: texture_headroom(false) != 0 && host_commit_ok() && host_ram_ok()
resource.rs:1571: fn host_ram_ok() -> bool
```

`host_ram_ok()` is reached from exactly one place - `room()` - and `room()` is
the texture-upload gate. The path that actually grows at startup is the
section view:

```
xmem.rs:1264: fn map(physical: &mut Physical, base: usize, len: usize, slice: Slice) -> bool
xmem.rs:1275:     MapViewOfFile3(
```

and that path consults no host-memory gate at all. So the floor can only ever
stop a texture upload, never a view, which is the sequence that runs first.
The useful conclusion is architectural: a host-RAM gate on the view path is
the missing instrument, and it cannot be reached by a switch.

### Series S halves the reservation and leaves the resident figure alone

Same flags, same moment in startup, only `-Console` differs:

| line in the memory map | Series X | Series S |
|---|---|---|
| the title's heaps | 4,558 MB (285 resident) | 2,919 MB (301 resident) |
| views of the title's pages | 6,841 MB (10 resident) | 4,582 MB (10 resident) |
| files and other mappings | 7,517 MB (375 resident) | 5,080 MB (375 resident) |
| **resident total across the map** | **1,693 MB** | **1,768 MB** |

So Series S gives back 6.3 GB of address space and not one byte of RAM, which
is why it neither helps nor hurts the kill and why the earlier observation
that it "turned the screen black" could never have been a memory effect.

### Where the memory actually is

At the moment of the kill the engine held roughly 3 GB resident. Everything
else on the host held 19-20.5 GB:

```
6,691 MB  x12  node                 (the harness hosting this session)
2,856 MB  x18  floorp               (the user's own browser)
1,370 MB  x11  Wispr Flow
1,081 MB  x91  svchost
  933 MB  x1   Taskmgr
  880 MB  x12  msedgewebview2
```

None of that is a job of mine and none of it was taken. The engine's own
budget is not the binding constraint - the honest statement is that boot needs
about 3-4 GB resident and the host has about 1.8 GB it can safely give once
the watchdog's 1.2 GB floor is respected. That shortfall is occupancy, not a
layer defect, and no flag found in this pass closes it.

You need your own copy of the game. Kelvaroq contains and distributes no game
files, no game code, no assets, no keys and no download links. It only runs a
game that you own and that you installed yourself from your own lawful copy.

## The in-engine RAM gate must sit above the watchdog line, or it is dead code

`VICTORY_HOST_RAM_FLOOR_MB` is read only by `host_ram_ok()`, whose only caller is
`room()` in `crates/victory-gpu/src/resource.rs`. `room()` is the texture-upload
gate, not an allocation gate: the section view path
(`crates/victory-hle/src/modules/xmem.rs` `fn map` -> `MapViewOfFile3`) consults no
host-memory gate at all. So the floor can only ever *refuse uploads*; it cannot
stop the thing that actually grows at startup.

That makes the ordering load-bearing. With the floor at 1024 MB and the external
watchdog killing at 1200 MB, the watchdog always fired first and the gate never
ran. Measured across four runs, every death was the external watchdog at
`host free 862-1187 MB (floor 1200 MB)`, and the engine's own message never
appeared. Raised to 1800 MB (600 MB above the watchdog line) the gate fires
first and says so:

```
the host is short of RAM: holding back host copies before the desktop pays for
them free_mb=1792 floor_mb=1800
```

So: a soft threshold that is tighter than the hard one is unreachable, and a
threshold that is far looser than it (3000 MB) refuses every upload during the
load screen and guarantees the load never finishes. The working band is a few
hundred MB above the watchdog line.

## The most stable run so far, and exactly where it stops

Stock configuration, floor 1800 MB, no texture budget override:

| t | private | host free | fps | texture queue |
|---|---|---|---|---|
| 20 s | 9,024 MB | 3,661 MB | 30.1 | - |
| 60 s | 9,443 MB | 2,578 MB | 30.1 | - |
| 100 s | 9,658 MB | 2,792 MB | 30.5 | 0 waiting |
| 180 s | 9,541 MB | 3,024 MB | 30.0 | - |

Private memory is **flat at 9.5 GB for three minutes**, the queue drains to zero,
and the frame time is a steady 33.3 ms. This is the healthiest the layer has
looked: no growth, no leak, no stutter. It is also not moving - draws stay at
10-13 the whole time, which is account-picker territory, not open world.

Two things end it. Pressing Enter (the picker's advance) pushes private memory
from 9.5 GB to 10.7 GB within one sample and the watchdog kills at
`host free 1187 MB`. Not pressing Enter leaves it alive and idle forever.

## Negative results recorded so that they are not retried

- **`VICTORY_TEXTURE_BUDGET_MB=3200` with `VICTORY_TEXTURE_EVICT_FRAMES=30`**: a
  0-byte log and death at 347 MB in 8 s. A budget below the working set does not
  make the queue push back, it makes the load screen never end. The launcher
  default of leaving it unset is correct.
- **`--console series-s`**: returns 6.3 GB of address space and not one byte of
  RAM (resident 1,693 -> 1,768 MB across the memory map), so it neither helps nor
  hurts the kill.
- **`VICTORY_LAZY_REMAP=1`**: installs (`the lazy page handler is installed`) and
  lowers the reservation, but every run that used it was killed early, so there is
  still no matched-time comparison with a completed load.

## Who is holding the machine (measured at the moment of a kill)

Engine ~3 GB resident; everything else 18,973-19,093 MB: node x12 6,691 MB (this
harness), floorp x18 2,856 MB, Wispr Flow x11 1,370 MB, svchost x91 1,081 MB,
Taskmgr 933 MB, msedgewebview2 x12 880 MB. Nothing was taken from the user. The
~4 GB shortfall between what a world load needs and what is available is
occupancy, not a layer defect, and I am not going to claim a switch closes it.

## Audio: the layer has no mute switch, so mute the session instead

Every crate was grepped for `VICTORY_*AUDIO*`, `*SOUND*`, `*MUTE*`, `*VOLUME*`,
`*XAUDIO*`, `*APU*`, `*DSP*`: **zero matches**. The audio modules
(`crates/victory-hle/src/modules/{audio,apu,dsp}.rs`) read no environment at
all, so there is nothing to set to keep the title quiet.

`mute-engine.ps1` therefore mutes the engine's session at the Windows Core Audio
level, by pid, leaving every other application alone. Proven end to end on a
live session rather than assumed:

```
1 of 7 render sessions belong to floorp
  pid 4264  muted=True   {0.0.0.00000000}.{46751525-...}|...\floorp.exe%b{...}|1%b4264
muted: 1 session(s)
...
  pid 4264  muted=False  (restored)
```

The launcher runs it for a 90 second window on every launch, because the title
opens its stream partway into startup rather than at the first frame, so a
single pass at t=0 finds no session (`nothing muted: the engine has no audio
session yet`). `-NoMute` skips it; `mute-engine.ps1 -Unmute` restores it.

## A fourth way to die: system commit, not RAM

One run ended with the engine at 8,484 MB private and **2,042 MB of host RAM
still free**, so neither the RAM floor nor the private cap was the cause:

```
KILLING because the system has only 3 MB of commit left (floor 1500 MB);
engine 8484 MB private, host free 2042 MB
```

followed in the log by `memory allocation of` ... and exit `0xffffffff`. That is
the `0xc0000409` allocation-failure class seen before on this host. Three
resource limits can each end a run and they are **not** interchangeable:

| limit | what it measures | how it looks |
|---|---|---|
| private bytes cap | what the engine has committed | flat until the cap |
| host free RAM | what can stay resident | watchdog at a free-RAM floor |
| system commit | what the machine has promised | free RAM healthy, commit near zero |

Only the first and second had a guard before this round; the commit line was
added earlier and it is the one that fired here. Reporting the run as a RAM
death would have been wrong.

## The engine renders the story loading screen; the blocker is the host, not a fault

Captured with the engine's own capture path (`VICTORY_CAPTURE`) rather than a
screen grab, because `PrintWindow` cannot read a flip-model swap chain. Frame
2048 of a stock run is the full-resolution story art at 1920x1080, 1.86 MB:
real rendered content, not a black screen and not the account picker. So the
layer is not failing to draw. The remaining failures are all resources.

Two consequences worth stating plainly:

* The menu counts of 10-13 draws per frame are the *normal* count for these
  screens. They are not a broken renderer.
* Every run still ends at the watchdog, in `Prestream`, with the host out of
  free RAM. There is no new engine fault to chase.

## Naming the memory: `named-big-regions.ps1`

`copystat` reports "other private allocations of 1 MB and more: 3 of
1024.00 MB", which cannot say who allocated them, because a private allocation
has no file behind it. `named-big-regions.ps1` walks the target with
`VirtualQueryEx`, merges regions by `AllocationBase`, and names anything that
has a file with `K32GetMappedFileNameW` — the technique that identified the
8 GB NVIDIA DXCache mapping. It samples repeatedly and writes after each pass,
so a run killed part-way still leaves the last snapshot.

Measured at peak (~7.4 GB private), stable across three runs with different
pool sizes:

| size | address | kind | note |
|---|---|---|---|
| 2,199.0 MB | varies | private | not the pool: identical with 1536/1200 and 4096/3000 |
| 1,172.0 MB | varies | private | likewise |
| 596.0 / 563.0 MB | varies | private | |
| 372.5 MB | varies | mapped | `cache\pipelines\host-pipelines.bin` |
| 176.4 MB | varies | image | the translated title |
| 256.0 MB | varies | mapped | `NVIDIA\DXCache\...nvph` |

The pool is therefore **not** what holds the two big blocks: shrinking
`VICTORY_UMA_POOL_OPEN_MB` to 1536 and commit to 1200 changed neither of them.
An earlier note in this file said the pool "does not help"; this is the
underlying reason, and it remains a negative result.

## Series S is worth about 2 GB at the same instant

Same flags, same moment, `--console series-x` against `--console series-s`:

* series-x: peak private **7,572 MB**, watchdog kill at 46 s
* series-s: peak private **5,560 MB**, watchdog kill at 36 s

Both were still killed, but Series S reaches the same state with 2 GB less.
It is not a fix on its own; it widens the margin. The launcher still defaults
to series-x, which should be revisited once the load actually completes.

## The texture queue pumps, it does not starve

Per-sample upload rate over a Series S run:

```
21:19:24  up 206  wait 358     +23.3/s
21:19:29  up 455  wait 431     +48.9/s
21:19:34  up 562  wait 440     +19.8/s
21:19:39  up 562  wait 440       0.0/s   <- stall begins
21:19:55  up 562  wait   0       0.0/s   <- queue drains with NO uploads
21:20:21  up 760  wait 266     +38.5/s
21:20:31  up 844  wait 449       0.0/s
21:20:57  up 844  wait 1095      0.0/s
```

The queue empty itself at 21:19:55 while the upload counter did not move, so
those 440 slots were **cancelled**, not served. The title asks, waits, gives
up, asks again. That is why raising the per-frame budget did nothing (a
measured negative result earlier): on the frames the budget would have been
spent there is nothing due.

## 396 compute pipelines report unreadable lane bounds

`wave_lanes()` in `crates/victory-gpu/src/pipeline/host.rs:696` reads PSV0
offsets 16..20 and 20..24. Across one run: `wave_lanes=Some([0,
4294967295])` **396 times** against `Some([32, 32])` **342 times**. The
malformed value is `[0, u32::MAX]`, i.e. the field was read but holds a
sentinel, so the lane policy cannot be applied to those pipelines. Every one
of them still built and dispatched, so this is not the crash; it is a
population of shaders whose wave requirement is unknown to the layer.
Not yet chased to its cause.

You must own your own copy of the title this layer runs. This repository
contains and distributes no game files, no game code, no assets, no keys and
no download links.

## The load stall is my own RAM gate, not VRAM — and the card is 90% empty

The texture queue was reported as "cancels rather than starves". That reading was
wrong in its cause and right in its symptom. Read from `crates/victory-gpu/src`:

`crates/victory-gpu/src/draw.rs:2183` `let mut room = crate::resource::room();`

and `crates/victory-gpu/src/resource.rs:1439`:

```rust
pub(crate) fn room() -> bool { texture_headroom(false) != 0 && host_commit_ok() && host_ram_ok() }
```

So `room` is false if EITHER the card is out of space OR the host is short of RAM.
When `room` is false, `draw.rs:2428-2444` refuses the slot and, because
`full_card_pass()` is on by default, `draw.rs:2437`
`host.texture_slot_held(index, write, frame + most)` parks it in
`TextureQueue::held` (`descriptor/host.rs:548`). Those slots are not due while
held, which is exactly the census pattern observed: `1,095 slots, 1 due, 0
waiting for their memory` with `uploads_waiting_for_vram=1095`.

Measured on one run, interleaved:

```
21:19:41  RAM-GATE  free=1792 floor=1800   <- gate closes
21:19:41  CARD-FULL (the once-only line)
21:19:55  RAM-GATE  free=1701 floor=1800
21:19:55  census    slots=0 due=0 away=0   <- queue EMPTIED, nothing uploaded
21:20:05  RAM-GATE  free=1441 floor=1800
21:20:57  census    slots=1095 due=1 away=0
```

And the card at that same moment:

```
21:20:57  the card's own: budget 7188 MB, in use 883 MB, line90 6469, headroom 5586 MB
```

**5,586 MB of the card free, and the texture queue is refusing uploads.** The
blocker is `host_ram_ok()` — a floor I set myself at 1800 MB. The card-full path
fired exactly once in the whole run.

### The A/B, and why this is not simply "turn the gate off"

Same launcher, `VICTORY_HOST_RAM_FLOOR_MB=0`:

```
t+ 12s  priv 5494 MB  ws 1058 MB  host free 1121 MB
watchdog: KILLING because the host has only 874 MB free (floor 1200 MB)
          while the engine holds 5510 MB     (8 s after launch)
```

Against the gated run, which reached 9,541 MB private and lived three minutes at
a flat 30 fps. So the gate buys survival and costs the load. The two are the
same resource: the host has ~1,000 MB free of 23,764 MB before the engine starts,
and a world load wants roughly 2 GB more than that.

Occupancy at the moment of that measurement, none of it mine to take:

```
node    x18  5,616 MB   (this harness)
python  x9   5,184 MB   (4,601 of it pid 22832, a KiCad relief refiner
                         started 22:03 by another session)
floorp  x17  2,410 MB
```

### What this changes

* The load is not blocked by streaming, by VRAM, or by a layer defect. It is
  blocked by free host RAM, and the layer's own courtesy gate converts "short of
  RAM" into "never finish loading".
* A floor above the watchdog (1800 vs 1200) turns a recoverable shortage into a
  permanent stall; a floor below it lets the watchdog win the race instead. The
  gate can only ever choose which way a run fails while the host is this full.
* Nothing here is fixable from the layer side at this occupancy. Stated plainly
  so the next attempt does not re-derive it.

You must own your own copy of the title this layer runs. This repository
contains and distributes no game files, no game code, no assets, no keys and
no download links.

## The upload gate asked the wrong question, and splitting it proved it

`room()` answered one boolean for two unrelated questions: whether the card
has space for another texture, and whether the host has room for the copy that
is staged for it. When the host was short, the second question refused the
upload — so the one action that *gives host memory back* was the action held
off. Measured 2026-12-02: the card sat at 883 MB of a 7,188 MB budget while
`room` answered false for a host shortage, 1,095 slots were parked in
`TextureQueue::held`, and the world never finished loading.

Patch 0099 splits it:

- `resource.rs` — `room()` becomes `card_room() && host_room()`, with
  `card_room()` = `texture_headroom(false) != 0` and `host_room()` =
  `host_commit_ok() && host_ram_ok()`.
- `draw.rs` — the texture pass asks `card_room()`, both at entry and at the
  re-ask every 32 MiB. Host pressure now halves the per-frame staging budget
  (`per_frame / 8`, floored at 16 MiB) instead of stopping the pass, so the
  run keeps making progress while growth stays bounded.
- `tiles.rs` — mip-level uploads ask `card_room()` for the same reason.

Result, same title, same flags otherwise, log
`max-20261202-230902.err.log`:

| measure | before | after |
|---|---|---|
| `uploads_waiting_for_vram` | 1,095 | **0** |
| `N waiting for their memory` | 1,095 | **0** |
| card in use | 883 MB of 7,188 | 443-475 MB |
| `the card has no room for more` | fired | never |

The frame time improved in the same run (`0.4 fps, 2564.9 ms/frame` at 5 draws
to `27.2 fps, 36.8 ms/frame` at 3 draws).

**This does not close the memory problem, and the same runs show it.** Private
bytes never exceeded 7,675 MB while host free RAM fell to 13 MB; a second run
logged `free_mb=14 floor_mb=1800` four times in a row. The host's missing
roughly 16 GB belongs to other processes (measured: `node` 5,588 MB across 18
processes, `floorp` 2,876 MB, `msedgewebview2` 832 MB), and no engine-side
change reaches it. The floor is a brake that keeps the desktop alive; removing
it is not a fix, and one earlier attempt at that killed `explorer.exe`.

The 1 GiB private reservations that appear in the map histogram are not a
literal in the crates. Every `MEM_WRITE_WATCH` site was enumerated:
`descriptor.rs:1364` and `pipeline.rs:861` and `watch.rs:1409` and
`host.rs:9923,10086` are tests; `inplace.rs:811,954,1333` are probe-rig code
with `const SIZE: usize = 64 * K64;`. The runtime site is
`victory-hle/src/modules/xmem.rs:136`, where the title's own heaps are reserved
with `kind |= MEM_WRITE_WATCH` — so those blocks are the title's heaps, and
they grow because the title allocates, not because the layer reserves.