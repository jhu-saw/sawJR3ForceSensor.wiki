### About
Notes for Comedi library. Comedi library has three parts: 
* comedi: kernel module and drivers for different devices 
* comedilib: user space library for application 
* kcomedilib: kernel space user library

### Source Code 

#### Comedilib 
Version 0.10.2 

**Files**  

| Name              |  Comments                     |
|-------------------|-------------------------------|
| c++               | Include files for C++         |
| comedi_board_info | App to get board info         |
| comedi_config     | App manually config board     |
| demo              | Example programs              |
| doc               | Documentation                 |
| include           | Include files                 |
| lib               | Comedi lib source files       |
| m4                | Files for m4 macro processors |
| man               | man pages                     |
| perl              | Perl binding                  |
| scxi              | NI SCXI system code           |
| swig              | Python binding                |
| testing           | Library testing code          |
| Makefile.in       | Library make file


**Include Files**
* ```comedilib.h```: main include file (defines all functions)
* ```comedilib_errno.h```: comedi specific error number
* ```comedilib_version.h```: comedilib version number include 

#### Lib Files
**filter.c**   
* defined in /libinternal.h/
* get_subdevices: get subdev information
  * used in /comedi_open/ in comedi.c
* get_rangeinfo: get chan range info
  * used ONLY in /get_subdevices/ function

**range**: There are 3 range related types:  
* comedi_range: user space channel range data
* comedi_krange: kernel space range data, fixed point integers !!!, multiplied
   by a factor of 1000000, then /get_rangeinfo/ multiplies 1e-6 to get correct
   range value
* comedi_rangeinfo: pointer to an arrray of comedi_krange  
http://comedi.org/doc/datatypesstructures.html#ref-type-comedi-range



#### Comedi 
* Code is in ```comedi``` directory
* Device driver in ```comedi/drivers``` directory

### JR3 Specific 

#### jr3_pci
JR3 PCI Driver consists of two kernel modules
* comedi: comedi module, uses jr3_pci (sleonard)
* jr3_pci:
  * ```drivers/jr3_pci.h/cpp```
  * read PCI register read/write code

#### JR3 Range
To avoid data overflow, there is some hack in kernel. In particular, 
the unit is kN and 10kNm (if JR3 is SI unit). You need to compensate for 
this hack manually if you stick with vanilla kernel.   
http://lxr.free-electrons.com/source/drivers/staging/comedi/drivers/jr3_pci.c?v=3.5#L612

#### Example 
JR3 is an analog input device. This example shows the whole process to read a
data with physical meanings.

```python
# include comedi
from comedi import *

# open jr3
#  - internally calls get_subdevice/get_rangeinfo
#  - jr3 has all dev specific info
jr3 = comedi_open('/dev/comedi0')

# get maxdata & range
#  - these values are used to convert integer to physical values
maxdata = comedi_get_maxdata()
rng = comedi_get_range()

# raw data
data = comedi_data_read(jr3, 0, 0, AREF_GROUND)

# convert to physical data
#  phydata = data * (max - min)/maxdata + min
phydata = comedi_to_phys(data, rng, maxdata)

# ----------------------------
#  JR3 Specific
#   - Range: JR3 range has been hacked to avoid overflow
#      - comedi_krange should = range * 1000000
#      - jr3 force  = range * 1000 (Unit = kN if in SI unit)
#      - jr3 torque = range * 100 (Unit = 10kNm if in SI unit)
#   - File: comedi/drivers/jr3_pci.c
# ----------------------------

# convert to real physical valuse
# assume ft data has been read by previous process
# and saved as fx, fy, fz, mx, my, mz, to compensate
# the kernel hack. 
# NOTE:
#   - Unit depends on your JR3 sensor (either English or SI unit)
#   - Convert if necessary
ft = [fx * 1000.0,
      fy * 1000.0,
      fz * 1000.0,
      mx * 10000.0,
      my * 10000.0,
      mz * 10000.0]
```
