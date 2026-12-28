# Waiting for an Event, Not a Clock

A test ends because something happened, never because a timer ran out. On a loaded CI runner every fixed delay is eventually too short, and raising it only makes the failure rarer.

- Stop on a signal. Wait for the readiness or completion signal the code exposes (a channel, a callback, a hook; add a test hook when none exists), then stop the code explicitly. Never hand the code a `context.WithTimeout` as its stop trigger: the same timer then also bounds its startup.
- No `time.Sleep` to let something happen. When no signal exists, poll the condition every few milliseconds.
- The one wall-clock bound is a hang guard: one named constant, far above a healthy run, that turns a hang into a failure naming what never happened. Reuse the project's shared wait helper instead of writing another deadline loop.
- Code that is itself driven by time (retries, backoff, idle timeouts) runs under `testing/synctest` fake time. Not code doing real I/O, syscalls or networking: the fake clock cannot advance while they run.
- Retries, reruns, quarantine and larger timeouts contain a flaky test; they do not fix it.
