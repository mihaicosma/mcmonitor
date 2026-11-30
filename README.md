# McMonitor

A single bash script that checks your servers and emails you when something is wrong. 
No agents, no daemons, no binaries. Run from cron, configure checks in an ini file.

It can check:

- any shell command that prints `1` or `0` - generally recommended for web pages and ports
- disk space, remote connections and processes
- anything else you can script, with a severity and a message per check

Each run also writes a JSON status file and one line of history per host. 
Optionally, instead or in addition to email, it uploads the status to a small dashboard (not in this repo).

## Quick start

```bash
cp mcmonitor_v1.00.sh mcmonitor.ini ~/mcmonitor/
# edit mcmonitor.ini: mail group, checks, schedules (see the sample mcmonitor.ini)

~/mcmonitor/mcmonitor_v1.00.sh -e -n      # try it: print results, send no mail

# cron every 5 minutes, only mail when the status changes
*/5 * * * * ~/mcmonitor/mcmonitor_v1.00.sh -c
```

Recommended: call the script by its absolute path. It changes into its own directory and reads `mcmonitor.ini` from there.

## Options

```
Usage: mcmonitor [--option] [--option] [...]
  -e | --echo            Echos messages to display
  -d | --debug           Debug mode
  -f | --force_email     Forces sending of email even if everything is OK
  -n | --no_email        Disables sending of email
  -r | --no_row_update   Disables the updating of the log rows cursor
  -c | --change_only     Send email only on status change
  -h | --help            Prints this message
```

## Configuration

`mcmonitor.ini` is a set of sections: `default`, `schedules`, `mail_groups`, `command_check`, `disk_space`, `remote_connections` and more. [mcmonitor.ini](mcmonitor.ini) is a commented sample. A few things to know:

- The lines are `eval`ed. Write `\\$(...)` when a command needs a literal `$(...)`.
- Numbered entries (`command[1]`, `message_YES[1]`, ...) must run without gaps from 1.
- Mail goes through `nodemailx` (separate project) if it is next to the script, else through curl's SMTP if the ini sets `SMTP_URL` (+ `SMTP_USER`, `SMTP_PASSWORD`; TLS required), else `mailx`.

## History and dashboard

Every run appends one line to `mcmonitor_history_<hostname>.jsonl` next to the status file. Set `HISTORY_FILE=/dev/null` to turn this off.

If the ini sets `UPLOAD_URL`, the status file and the newest history line are also sent with curl. 
The dashboard that receives these files lives in its own repo. It is a small dependency-free Node.js app that shows every host it receives files from, with no configuration.

## Versions

`mcmonitor_v0.99.sh` is kept for historical reasons. 
`mcmonitor_v1.00.sh` is the current version that has the history and upload.
