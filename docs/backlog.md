# Backlog

Unscheduled bugs and ideas, one short entry each: what's wrong or possible, and where it came from. Work that's ready to build gets a plan in `docs/plans/` instead.

## Bugs

- **`pause` and `resume` are registered twice,** so `watchmen --help` lists each of them twice. `cmd/root.go` adds `pauseCmd` and `resumeCmd` to the root command, and `cmd/pause.go` and `cmd/resume.go` add them again in their own `init()`. Delete the two lines in `root.go`. (Found December 2026.)
