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

### The knobs that bound it

- `VICTORY_TEXTURE_BUDGET_MB` caps the indexed upload budget directly
  (`crates/victory-gpu/src/resource.rs`, `texture_headroom`), overriding the
  adapter-derived figure. `VICTORY_TEXTURE_ROOM_PERCENT` (default 90, clamp
  50–97) shifts how much of that budget is left spare.
- `VICTORY_UMA_POOL_COMMIT_MB` bounds the pool's committed charge. Measured
  `pool_charge_mib` fell 6143 → 2971 when it was set to 3000, and frames
  reached went **up** (5,970 → 6,528), so the pool was competing with the
  texture queue for the same host memory.
- `VICTORY_LAZY_TEXTURES=0` must stay off. It is the eager-copy regression
  switch: it took host textures from 1,605 alive / 1,095 MB to 8,011 alive /
  6,530 MB and produced 79 `no card copy` refusals per run.

### The two host gates in the launcher

the launcher script refuses to launch on either, because both were measured
to produce a fake crash that costs minutes to reproduce:

- card memory free below `-VramMinMb` (default 6600). The engine's budget
  comes from DXGI, so another process on the card shrinks it silently and the
  world buffer falls back to host memory.
- host RAM free below 3,500 MB or commit left below 2,500 MB. This one exists
  because the memory wall above kills the engine on an allocation failure, and
  because a 23.2 GB host running this title has driven `explorer.exe` to zero
  processes once.

Neither gate is a fix. They stop runs that cannot succeed from being mistaken
for a regression in the last change.