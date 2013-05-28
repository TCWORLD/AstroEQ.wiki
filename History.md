* [Back Home](Home)

## Revision History/Updates
#### 6.0. Major Software Rewrite
  * Completely rewritten motor control routines
  * Changed the way values are calculated for increased accuracy
  * Added configuration utility to make calculations easier - no more need for Excel.

***

#### 5.2. Software Patch + Alternative hardware possibility
  * Added the ability for the speed at which goto's move the mount has been added
  * Added support for using the Pololu A4983 Breakout Board, rather than the DRV8824 for ease of DIY.

#### 5.1. Software Patch
  * Added support for mounts which have a different gear ratio on each axis.

#### 5.0. Redesign of Hardware and software
  * Improved tracking rate calculation to account for rounding errors
  * Using hardware to send steps to drivers, which reduces unwanted delays (improves accuracy of step rate) 
  * Added a High Torque mode, which allows for increased torque at high speeds by silently switching to half stepping.

#### pre5.0. No Revisision history from older versions.