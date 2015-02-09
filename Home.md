### License
CISST License:  
https://github.com/jhu-cisst/cisst/blob/master/license.txt

### IMPORTANT ASSUMPTIONS !!!!!
* Force Sensor is using English Unit 
* A revised comedi kernel module has been installed 
  * Change range[0-5] times 1000,000 instead of 1000 and 100
  * http://lxr.free-electrons.com/source/drivers/staging/comedi/drivers/jr3_pci.c?v=3.5#L613
  * See [Comedi Notes](wiki/Comedi-Notes) for more details 

**Other Important Notes**   
* JR3 uses left-hand coordinate frame and US unit (??? REALLY ???)
* Reported FT in SI unit 

### Setup 
The ```jr3_pci``` and ```comedi``` modules should come with kernel (Version 3.x). 
You still need to install comedi user library and copy JR3 DSP firmware to 
```/lib/firmware/comedi``` folder.

```sh
# install comedi user library
sudo apt-get install libcomedi-dev 

# copy JR3 DSP firmware 
# File: jr3pci.idm
#   - comes with your force sensor, you can also get from jr3.com
sudo mkdir -p /lib/firmware/comedi
sudo cp jr3pci.idm /lib/firmware/comedi
```

### Hardware 
* PCI Card: comes with JR3 force sensor
* Model: 67M25A-U562S
   * 67 mm diameter, 25mm thick
   * Range: ```25 25 25 lbs 65 65 65 in-lbs```
   * English Unit
* Receiver model:
   * DSP Receiver with PCI bus interface 
   * data communication and processing 
* [Other hardware note](wiki/JR3-Hardware)

### Driver 
**Build**   
sawJR3ForceSensor depends on CISST library.  
The easist way is to get cisst-saw. Turn on 
```sawJR3ForceSensor``` flag in cmake and build. 

**Supported System** 
* Linux with Comedi Driver 

### Coordinate Frame

![jr3](/jhu-saw/sawJR3ForceSensor/wiki/imgs/jr3_ref.png)  
Figure: From Installation manual: Force torque sensors with internal electronics

### Reference
* Comedilib Function Reference 
  * http://www.comedi.org/doc/functionreference.html
* Source Code 
  * http://lxr.free-electrons.com/source/drivers/staging/comedi/drivers/jr3_pci.h
  * http://lxr.free-electrons.com/source/drivers/staging/comedi/drivers/jr3_pci.c