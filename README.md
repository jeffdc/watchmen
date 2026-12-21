# watchmen

A command-line time tracker that turns tracked time into invoices and reports. Start a timer on a project, pause and resume it, stop it with a note, then bill the unbilled time.

```
watchmen project add ...      # set up a project and its hourly rate
watchmen start <project>      # start tracking
watchmen pause / resume       # take a break
watchmen stop                 # stop, with a note on what you did
watchmen status               # what's running now
watchmen summary              # unbilled time and amount per project
watchmen invoice <project>    # invoice the unbilled entries (text, Markdown or PDF)
watchmen report <project>     # a stakeholder report of the work
```

`watchmen <command> --help` gives the details. Data lives in `~/.watchmen/data.json` (`--data` points elsewhere).

## Build and install

Needs Go.

```
make            # fmt, vet, test, build
make install    # install to your GOBIN
```

`CLAUDE.md` describes the code layout. The `timer-*` and `wrap` skills in [agent-config](https://github.com/jeffdc/agent-config) drive watchmen from a coding agent.

Split out of [kit](https://github.com/jeffdc/kit) with its history.
