# Changelog — rt-i915-soplos

## 1.3.0 — 2026-12-21

### Added

- `0001-rt-i915-7.4.patch` — port of the 7.3 patch to Linux 7.4. Linux 7.4 no longer disables interrupts around `execlists_dequeue()` (the `execlists_dequeue_irq()` wrapper is gone), so the `intel_execlists_submission.c` change is dropped and the patch touches 6 files instead of 7. The vblank, cursor, tracepoint and Kconfig changes apply with fuzz 1-2 and offsets up to 131 lines, and were checked to land in the same functions. This file is written with the new offsets and applies to `v7.4` without fuzz. The remaining `local_irq_disable()` calls of `intel_gt_pm.c` only protect a seqcount. Not compiled or boot-tested.

## 1.2.0 — 2026-11-08

### Added

- `0001-rt-i915-6.18.patch` — port of the 7.2 patch to the Linux 6.18
  long-term line (6.18.62). The 7.2 patch applies to 6.18.62 only with fuzz 2:
  without it 3 hunks fail and the offsets reach 72 lines. All the hunks are
  kept and three were re-anchored (`local_irq_enable()` in
  `intel_pipe_update_end()` and two scanline samples of the tracepoints),
  because their context differs; the change they make is the same. Applies to
  6.18.62 with `patch -p1 --fuzz=0`. Not yet compiled or boot-tested.

## 1.1.0 — 2026-10-19

### Added

- `0001-rt-i915-7.3.patch` — port of the 7.2 patch to Linux 7.3.
  The logic is identical; only two hunk offsets in `intel_cursor.c`
  changed by -2 lines due to unrelated upstream additions above the
  patched sections. Validated clean with `patch -p1 --dry-run` against
  linux-7.3 (zero fuzz, zero rejected hunks).

---

## 1.0.0 — 2026-09-20

Initial release.

### Added

- `0001-rt-i915-7.2.patch` — lets the i915 driver build and run on
  PREEMPT_RT for Linux 7.2. Removes `depends on !PREEMPT_RT` from `DRM_I915`
  and stops i915 taking `spinlock_t` locks with interrupts disabled in the
  vblank evasion path, the display tracepoints and `execlists_dequeue_irq()`.

### Notes

- Applies clean to the 7 touched files of Linux 7.2.6, and compiles without
  errors or warnings with PREEMPT_RT and without it, for both i915 and xe.
- Not boot-tested yet.
- Soplos RT kernels 7.0.3 through 7.2.6 shipped without `CONFIG_DRM_I915`
  because of the upstream dependency; this patch is the fix for that.
- Written by Soplos, not a rebase. Not submitted upstream.
