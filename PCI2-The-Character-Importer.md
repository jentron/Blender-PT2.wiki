# The character importer imports Characters (cr2/crz files). 

It also loads materials and textures (if it can find them) and the associated morphs!
Look under the Blender shape-key entry on the Object Data tab. External morphs are not (yet) supported.

* Poser 4 Scale: 1 PNU = 8 feet (or 96 inches/2.43 meters) Posette is 1.72564 m tall
* Dr Geep Scale: 1 PNU = 8 feet 4 inches (or 100 inches/2.54 meters) Posette is 1.79754 m tall
* Poser 6+ Scale: 1 PNU = 8.6 feet (or 103.2 inches/2.62 meters) Posette is 1.85506 m tall

An armature based on the bones settings is created, along with a crude weight painting

Notes on Poser characters as found in Poser10Content/Runtime/Libraries/Character/People/
##  Alyson/
##  Ben/
##  Ben 2/
##  Creech/
##  Don/
##  GreyAlien/
##  James/
##  Jessi/
##  Judy/
##  Kate/
### Kate
* Both legs texture maps are in the same spot.
### Kate Casual
##  Kate 2/
### P7Kate
* Loads with an extra head group and geometry 8k verts. Need to check the obz file to see if its really there or a bug in PCI2 
* Both legs texture maps are in the same spot.
### P7Kate Casual
* Clothes are additional geometry files 
## Poser Originals
###  Poser 2 Hi
* all cr2 files have Mac line endings
* using GetStringRes(1052,x) for geometry. 
* alternateGeom used for hands
###  Poser 2 Lo
* most cr2 files have Mac line endings
* using GetStringRes(1052,x) for geometry. 
* alternateGeom used for hands
###  Poser 4 Hi
* Business Man
* Business Woman
* Casual Boy
* Casual Girl
* Casual Man
* Casual Woman
* Nude Boy
* Nude Girl
* Nude Infant
  * alternateGeom hip for no genitals
* P3 Nude Man
  * alternateGeom hip for no genitals
* P3 Nude Woman
* P4 Nude Man
  * alternateGeom hip for no genitals
* P4 Nude Woman
###  ProjectHuman/
###  Rex/
###  Roxie/
###  Ryan/
###  SimonG2/
###  SydneyG2/
