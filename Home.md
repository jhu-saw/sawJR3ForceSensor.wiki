
#### License
CISST License:  
https://github.com/jhu-cisst/cisst/blob/master/license.txt

#### Hardware 
* JR3 (Model number ?)
* PCI Card: comes with JR3 force sensor

#### Driver 
**Build**   
sawJR3ForceSensor depends on CISST library.  
The easist way is to get cisst-saw. Turn on 
```sawJR3ForceSensor``` flag in cmake and build. 

**Example** 

**Supported System** 
* Linux with Comedi 
* QNX (Not sure check with Min)

**Notes** 
* JR3 uses left-hand coordinate frame and US unit
* Reported FT in SI unit 

### Device Documentation
* Device: comedi device 
* Driver: _jr3_pci_, _comedi_ 
* 1 subdevice 58 channels type: COMEDI_SUBD_AI

**How to create comedi device**
JR3 offers 7 types of filters. So the first 56 of 58 channels are 7 groups of 
8 channels. First 6 of 8 channels are valid values. 

Table of filter types: 

| ID | Name | Comments |
|----|------|----------|
| 0  | F1   |          |
| 1  |      |          |
| 2  |      |          |
| 3  |      |          |
| 4  |      |          |
| 5  |      |          |
| 6  |      |          |


#### Reference
* http://www.jr3.com/documents/manuals.php
* http://www.comedi.org/doc/functionreference.html
