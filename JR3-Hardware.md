### Device Documentation
* Device: comedi device 
* Driver: _jr3_pci_, _comedi_ 
* 1 subdevice 58 channels 
* type: COMEDI_SUBD_AI

**Table of filter types**

| ID | Name       | Frequency   |  Channel No. |
|----|------------|------------:|--------------|
| 0  | Unfiltered |   8 kHz     |  Chan 00-07  |
| 1  | Filter 1   |   500 Hz    |  Chan 08-15  |
| 2  | Filter 2   |   125 Hz    |  Chan 16-23  |
| 3  | Filter 3   |   31.25 Hz  |  Chan 24-31  |
| 4  | Filter 4   |   7.813 Hz  |  Chan 32-39  |
| 5  | Filter 5   |   1.953 Hz  |  Chan 40-47  |
| 6  | Filter 6   |  0.4883 Hz  |  Chan 49-56  |

**Table of 58 Channels** 

| Chan     | Data Value |
|----------|------------|
| 0-55     |  See above |
| 56       |   Model No |
| 57       | Serial No  |

**Table of Filter Output Data**

| Index |  0 | 1  | 2  | 3  | 4  | 5  | 6   | 7   |
|------:|---:|----|----|----|----|----|-----|-----|
| Data  | Fx | Fy | Fz | Mx | My | Mz | N/A | N/A |


#### JR3 Manual Notes 
Cable: Identical RJ11 cable 

**Internal Electronics**
* Ch01: Sensor orientation, ref point (geometric center)
* Ch02: Installation (Physical)
* Ch03: Electrical Interface 
  * Digital Output: RJ11/RJ45 Cable (6/8 pins) 
  * Analog Output: DE-9P (DB9) Interface
     * Needs to be processed with calibration matrix (provided with sensor)
* Ch04: Calibration Matrix 
  * Digital Output: 
     * Calibration matrix is stored in non-volatile memory (EEPROM on FT sensor)
     * Automatically applied
  * Analog Output: 
     * Calibration matrix is provided on Spec Sheet
     * Needs manual multiply with raw readings  

**JR3 DSP based receivers**
* DSP 
   * Offset removal & decoupling matrix 
   * Digital filtering (will introduce delay: 1/f)
* Appendix PCI Bus
   * 5V, 33MHz, 32-bit PCI Card 
   * Code Download 
      * "JR3 PCI DSP recevier's card code must be downloaded from host"
      * This is firmware file (jr3pci.idm)
* IMPORTANT API Documentation:
   * Data structure 
   * Data address 
   * Code example

### Reference
* JR3 Manual: 
  * Force Torque Sensors with Internal Electronics
  * JR3 DSP Based Receiver 
  * http://www.jr3.com/documents/manuals.php