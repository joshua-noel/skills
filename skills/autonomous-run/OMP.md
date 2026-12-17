## In OMP

The coordinator skill holds the general limits (`skill://coordinator`).

### Who does the work

Code is written by `task` agents, and purely mechanical edits by `sonic`.

### Usage meter

```
omp usage -p anthropic -j -r
```

In the JSON, take `reports[0].limits` and find the entry whose `id` is `anthropic:5h`. `amount.used` is the percentage used. `window.resetsAt` is the reset time in milliseconds since 1970.

### Wake-up

Start one `bash` command with `timeout` 0 and `notify` set to `^WAKE$`, sleeping until five minutes after `resetsAt`:

```
sleep <seconds until resetsAt, plus 300>; echo WAKE
```

After 60 seconds it becomes a background job. End the turn without calling `wait`; the `WAKE` line comes back as a message and starts a new turn. It does not survive OMP closing or restarting.

### Checking an agent

Read `history://<agent name>` for the last thing a cut-off agent did.

### What has been checked

Checked in OMP on 9 December 2026:

- The meter command returns the five-hour percentage and reset time.
- A 75 second wake-up, set and then left alone, started a new turn with nobody typing. That test used the bash tool's old `async` setting, which OMP has since removed; the `notify` form above has not been tested yet.
- An agent killed during step 2 of 5 was replaced by a fresh agent that read the note, started at step 2 and finished without redoing step 1.

Not checked: a wake-up lasting hours; a cut-off in the middle of writing a file; a cut-off caused by the usage limit itself.
