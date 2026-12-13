@BASELINE.md

## Being phased out

The Go preset, `~/projects/go/presets/ianf-strict-2`, replaces the go-ianf-strict baseline, and this repository goes with it. Take any idea worth keeping into a repository on the preset, then delete this one. code-rulebook's `coupled-registry.toml` names the go-ianf-strict repositories, so update its groups when they go. It stays on the old task layout, outside the agent worktree pool; don't add it to `~/projects/go/shared.go.work`, since go-ianf-strict-ports' v0.2.0 tag declares the module path `go-ports`, which breaks the preset's analyzers for every project in the workspace.
