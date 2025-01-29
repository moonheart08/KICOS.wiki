https://github.com/moonheart08/KICOS/blob/ea3fa5288ecda6aa0d1a0cfa899687854e954378/disk_template/sbin/drivers/keyboard.lua#L121

All key functions are part of the underlying keyboard driver, and have (relatively) high reliability. If they do not respond, you've got bigger issues.

| Key | Function |
|---|---|
| `w` | Log ptree output to syslog. |
| `m` | Calculate memory statistics, through repeated measurement and average |
| `c` | Log all attached components to syslog. |
| `s` | Run `/scratch.lua`. |
| `r` | Push a `dman_reload` event, triggering dman to reload. |
| `q` | Shutdown and restart the machine. |
| `t` | Run the `dotests` program. |
| `1`..`8` | Switch to VDisplay/VTerm `n`. |