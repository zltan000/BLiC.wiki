Welcome to the BLiC wiki!

Here I list simple usages of BLiC package, bugs are solving and uploads are on the way!

### import:
import BLiC \n
from BLiC.CalcBoxes import CalcBoxes

### initialize:
BLiC.blic.init('/home/username')
### The path should be the file path at where you are working.
### You are supposed to fill the .ini file generated.

### once you fill in the .ini file, run:
BLiC.blic.count_boxes('/absolute path of .ini file')

### You can change the .sub file by yourself, or run below code to submit it:
BLiC.blic.run('/absolute path of .ini file')

### if some properties of inputs are not suitable, try to use BLiC.blic.set_*() function:
#### if dataset of input .hdf5 file do not named as 'Subhalos' but '/Subhalos/particles'
BLiC.blic.set_hdf_database('/Subhalos/particles')
#### if the unit of input position is not Mpc/h, but kpc/h, the unit of input velocity is not km/s but m/s:
BLiC.blic.set_unit([1e-3, 1e-3])  # 1e-3 * 1 Mpc/h = 1 kpc/h; 1e-3 * 1 km/s = 1 m/s

