* [Back Home](Home)

## Revision History/Updates

#### 6.8. Optimisation of Comms
  * More optimised code for Serial Communications.
  * Reduces command response time for more reliable Guiding.

#### 6.7. Acceleration delay reduced at low speed
  * For speed < 2X Sidereal, the mount will start directly at that speed
  * Reduced starting time of mount
  * Support for PHD Guiding through EQMOD completed.

#### 6.6. Testing Version Not Publically Released (PHD Support Added)

#### 6.5. Completely Rewritten Ac/Deceleration Routines
  * New & improved acceleration and deceleration routines
  * Correct Behaviour when reversing direction - slow to a stop, then accelerate.
  * Much more linear profile.

#### 6.4. Testing Version Not Publically Released

#### 6.3. Deceleration Routines Bugfix
  * Fixes a glitch which causes the mount to not decelerate under EQMOD Rate Limiting

#### 6.2. Added ability to change Goto Speed
  * The Goto Speed used for each axis can be set using the Configuration Utility
  * Set as a user defined multiple of the sidereal rate.

#### 6.1. Added ST4 Support
  * Software now supports ST4
  * Refer to the ST4-Mod-Pics.zip file in the Downloads folder for how to add a guide port.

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