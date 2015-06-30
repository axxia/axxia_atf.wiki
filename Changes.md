# ARM Trusted Firmware: Changes for Axxia

## 1.1.1.11

* Changes for X9 Multi-Cluster in Simulation.

## 1.1.1.10

* GIC address updates for XLF.
* Use the correct cluster mask bits for XLF.

## 1.1.1.9

* Add a memory mapping for CCN on XLF.
* Don't enable IGRPEN1 during GIC initialization.  Enabling IGRPEN1
  causes XLF to fail, and isn't necessary on X9.

## 1.1.1.8

* Use the same GIC addresses for simulation and emulation/hardware.

## 1.1.1.7

* Implement PSCI reset.
* Add the other clusters to the coherency domain as needed.

## 1.1.1.6

* Set the cluster coherency bits correctly for emulation.
* Flush the L3 cache in simulation.

## 1.1.1.5

* Enable the L3 cache before starting U-Boot.

## 1.1.1.4

* Handle simulation, emulation, and hardware differences at run time.
* Don't use a scratch register for the jump address, just jump to the
  base of LSM.
* Updated MMU setup for emulation.

## 1.1.1.3

* Add cluster 0 to the coherency domain.

## 1.1.1.2

* Change the 

## 1.1.1.1

* Initial version.
