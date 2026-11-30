# Scoop bucket for Dictator

[Dictator](https://github.com/golovinengineer/canopen-dictator) is a CANopen
object dictionary editor: a desktop window, a terminal UI and a command line
in one app.

```powershell
scoop bucket add golovinengineer https://github.com/golovinengineer/scoop-bucket
scoop install dictator
```

This installs Dictator for you alone, without admin rights, puts `dictator`
on `PATH`, so `dictator --help`, the terminal UI and `dictator export` work
from a terminal, and adds Dictator to the Start menu. `scoop update dictator`
picks up new releases; `scoop uninstall dictator` removes it.

Scoop doesn't register file types: for opening `.objdict` projects on a
double click, use the installer from
[Releases](https://github.com/golovinengineer/canopen-dictator/releases)
instead.

The manifest is updated automatically by Dictator's release workflow.
