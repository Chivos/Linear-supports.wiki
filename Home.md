# Usage
## Installation
There is non real installation process at this time. Just copy this repo and run the file launcher.py in a terminal :
`python launcher.py`
Make sure that the folders containing scripts and data are in the same folder than launcher.py.

## Thoughts on criterias

# Code structure
### launcher.py
Script creating user interface
When running the calculation, the subscript solver.py is called twice.
A first time to calculate section geometric properties. A second time to calculate stress.
If signs iteration are checked in the user interface, stresses calculation is performed 64 times, with all signs combinaisons possible (without geometric calculation which is time consuming.

### solver.py

### RCCM.py