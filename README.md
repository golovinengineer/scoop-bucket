# Scoop bucket

```powershell
scoop bucket add golovinengineer https://github.com/golovinengineer/scoop-bucket
```

The release workflows of both projects update this bucket.

## scat

[scat](https://github.com/golovinengineer/scat) is a serial terminal for
embedded developers.

```powershell
scoop install scat
```

## Dictator

[Dictator](https://github.com/golovinengineer/canopen-dictator) is a CANopen
object dictionary editor: a desktop window, a terminal UI and a command line
in one app.

```powershell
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
