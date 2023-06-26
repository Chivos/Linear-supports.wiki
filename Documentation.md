# Usage
## Installation
There is non real installation process at this time. Just copy this repo and run the file launcher.py in a terminal :
`python launcher.py`
Make sure that the folders containing scripts and data are in the same folder than launcher.py.

Dependancies required are : 
* sectionproperties, for geometric properties and stress calculation
* PySimpleGUI, for user interfance
* rich, for printing ASCII table in the terminal

## Using the app
### External torsor list
A torsor list in a csv file can be used. The option is greyed when opening the app and is available when the proper checkbox is activated.
The CSV file must comply with the folloxing rules
* csv file, with ";" as separator
* No header, firt row is first torsor
* Columns must follow the order as seen in the GUI (N, Fx, Fy, Mx, My, Mz)
If the reading of the file is inappropriate, there may be a encoding issue. The csv is read as "utf-8-sig". CSV generated from Excel seems to fit this criteria, and the ";" separator

## Personnal section (dxf)
It's possible to draw its own section and use it in the app. The drawing must be a dxf file. It's highly recommande to activate the graphical draw of stresses, to check if geometry is understood correctly.
The drawing must be a closed one. If the section as an hole, you may have to use polylines.
The RCC-M requires some checkings on the geometry (ratio with lenghts, thickness..) that aren't performed (for any section of the app).
You may have to calculate by yourself the stress limit (specific provisions for local weakening for instance).

# Qualification
This program isn't provided with guarantee on results, or perfect compliance with design code. Use at your own risks.
Some checks were done by comparison with results provided by external software, as RSTAB with ASD module.

## Information about stresses and criterias implementation
### Single angle sections (and all sections with 0 symmetry along geomoetrical axis)
Bending stress are used seperately for Mx and My bending moments. Maximum ratio is get for each axis, and get summed for traction and bending criteria. However, max stresses aren't located at the same point for the Mx and My bending moment...

Bending stress limit for U channels may be lower than the code limitation. Current implementation is at 0.6*Sy for both axis, which is on the safety side as criteria might be 0.66*Sy.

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
solver.py contains two functions.
calcul_geom, called one by the main script (launcher.py) performs a geometric data calculation using sectionproperties. This is done once.
calcul_contraintes, also called via the main script, performs a stress calculation using sectionproperties, calls the RCCM.py script for stress limits and ratios, and print results.
This is done once by default values, or 64 times if all possible signs are tested.


### RCCM.py
RCCM.py contains two functions.
criteres defines stress limites according to the RCCM rules.
ratios calculates ratios (stress/limit) for individual sollicitation (tension, bending, ...) and combined sollicitations.
The two functions returns a dictionnary with the values.

# Ideas to implement
See Issues section of this Github repo