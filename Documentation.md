# Usage
## Installation
There is non real installation process at this time. Just copy this repo and run the file launcher.py in a terminal :
`python launcher.py`
Make sure that the folders containing scripts and data are in the same folder than launcher.py.

Dependancies required are : 
* sectionproperties, for geometric properties and stress calculation
* PySimpleGUI, for user interfance
* rich, for printing ASCII table in the terminal

## Qualification
This program isn't provided with guarantee on results, or perfect compliance with design code. Use at your own risks.
Some checks were done by comparison with results provided by external software, as RSTAB with ASD module.

## Information about criterias implementation
### U channel sections
Bending stress limit for U channels may be lower than the code limitation. Current implementation is at 0.6*Sy for both axis, which is on the safety side.
A good implementation might be 0.66*Sy, but I want to go deeper before doing this change.
ASD module for RSTAB seems having a strange behaviour, considering stress limits for double symmetrical sections (with 0.75*Sy on minor axis).

### Compression and bending
This cumulative criteria is checked even if axial stress is tension. In this case, axial stress is set at zero.
The background idea is to check sum of bending compression stress about the x and y axis. In case of non double symmetrical sections, the postitive stress due to bending may not be equal to the negative stress in bending.

# Code structure

Code isn't well written. It's a personnal project, made to learn Python while being useful for me.
Many parts could be re-written in a less idiotic way, but that's not a top priority.

### launcher.py
Script creating user interface
When running the calculation, the subscript solver.py is called twice.
A first time to calculate section geometric properties. A second time to calculate stress.
If signs iteration are checked in the user interface, stresses calculation is performed 64 times, with all signs combinaisons possible (without geometric calculation which is time consuming.

### solver.py

### RCCM.py

# Ideas to implement
* Load external torsor, from a csv file.
* Improve stress display (colors, text format)
* Warning when iteration box and plot box are both checked