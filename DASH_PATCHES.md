# Dash patches to adk-go

This is `google.golang.org/adk/v2` **v2.11.0**, the version Dash requires, plus
one patch. Dash pins it with

    replace google.golang.org/adk/v2 => github.com/dashlytix/adk-go/v2 v2.11.0-dash.1

so every Dash package still imports `google.golang.org/adk/v2/...`.

## Dropped: thought signature on aggregated text

The v2.5.0 fork attached a trailing signature-only part to the buffered text
part, because Vertex rejected its replay beside inline document data (400
INVALID_ARGUMENT). v2.11.0 fixes the same failure at request time
(c71f49dc, google/adk-go#1639): it sends `text: ""` on a part that carries
only a thought signature. That also covers history stored before the upgrade,
so the patch is dropped.

## Patch: plugins see the error the runner yields

`plugin.Config.OnRunErrorCallback`: called with the exact error before
`Runner.Run` or `Runner.RunLive` yields it to the caller. `AfterRunCallback`
gets no error, so before this a plugin could not tell a failed run from a
clean one. Dash's turn-outcome plugin (DAS-862) uses it to record `run_error`.
This is google/adk-go#1892 (issue #1883), squashed onto v2.5.0 and carried
to v2.11.0. Upstream closed #1892 for #2748, which was also closed unmerged.
v2.11.0 adds `OnAgentErrorCallback`, which reports errors that escape an
agent but not runner errors such as a failed session append, so Dash still
needs this hook.

    go test ./runner/ ./plugin/...

## Upstream

The patch: google/adk-go#1892 and
#2748, both closed unmerged. Drop this fork and the `replace` line once a release contains it.
