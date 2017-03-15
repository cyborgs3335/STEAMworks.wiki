# Build Season

## Kickoff

#### January 8th
[INITIAL COMMIT!!!](https://github.com/cyborgs3335/STEAMworks/commit/4ea4a06d163a468725924bf2c78e9add0a16c2ae)


## Week 2

### Creating the development project
#### January 12th
[Creating the eclipse project](https://github.com/cyborgs3335/STEAMworks/commit/501c900979b0864b59f7c93b146b887370ea3689)

There were many pointless commits that followed that day, all which led to a little cleanup and a new [RobotPreferences](https://github.com/cyborgs3335/STEAMworks/blob/1.0/src/org/usfirst/frc/team3335/robot/RobotPreferences.java) class for managing things like speed, control modes, and PID.

### The development begins
#### January 14th
[First subsystem & command, along with the LoggableSubsystem Interface](https://github.com/cyborgs3335/STEAMworks/commit/10e1ea7a359c7b0040f9c502f3ad7cf7d5cf9ce3)

[Vision gets its first code](https://github.com/cyborgs3335/STEAMworks/commit/10e1ea7a359c7b0040f9c502f3ad7cf7d5cf9ce3)

#### January 15th
The adding of SmartDashboard data is now done via [a list of subsystems](https://github.com/cyborgs3335/STEAMworks/commit/607787dad81e701a9e62f24ed91c509c8d3e08bb)


## Week 3

### Pneumatics
This was the 2017 programming team's first experience with programming pneumatics (the previous year, we avoided that).
#### January 21st
[Initially added DoubleSolenoid and SingleSolenoid subsystems](https://github.com/cyborgs3335/STEAMworks/commit/61de816c5ae67adfc1dc2889f390795e58a9eedc), only to be scrapped later, due to it becoming a needless wrapper for preexisting classes in the WPI library.

[Added a ball shifter for the drive train](https://github.com/cyborgs3335/STEAMworks/commit/045ead52612875f95018c3e2d8e888cd6afef94b) + [a](https://github.com/cyborgs3335/STEAMworks/commit/da798d5ccd2a225468faeafacf3a0cdabbb40706) [few](https://github.com/cyborgs3335/STEAMworks/commit/3036c69a4f29e7d8056844b5d86ba088e82d5556) [extras](https://github.com/cyborgs3335/STEAMworks/commit/67cbe5e3378c4b067a32ed28485ef12732d572f3).

### Vision
#### January 21st
[New vision pipeline](https://github.com/cyborgs3335/STEAMworks/commit/15d6ee20f6bd5d432da14f2405dac57c9193cde8)

## Week 4

### Pneumatics
#### January 27th
[Added dumper for low boiler shooting](https://github.com/cyborgs3335/STEAMworks/commit/19368adcb65cfd2f9aefbb5faf6ea6c86d6316f7)
#### January 28th
[Rewrote methods in Dumper](https://github.com/cyborgs3335/STEAMworks/commit/cd0b3eaf9d723a5c9048829d7947703e9abe2c62)

[Added a Gate subsystem](https://github.com/cyborgs3335/STEAMworks/commit/f4c11bd0a7df748fa51ea8470b7d8956114b4c94)

[Added command for Dumper](https://github.com/cyborgs3335/STEAMworks/commit/42b411aded2aeda00e3d92f6c954f3ece90e605c): this change also brought a new system for adding Joystick buttons.

[The compressor wrapper](https://github.com/cyborgs3335/STEAMworks/commit/34afc079c88ddeea9c76a6e5cfac243931264f4b) making its first appearance

[Making two Ball Shifting commands](https://github.com/cyborgs3335/STEAMworks/commit/2b000e09379cfff6285d7e0a35e4f0c6fbe3b892)

### Climber
#### January 28th
[An added climber subsystem](https://github.com/cyborgs3335/STEAMworks/commit/cfc053e4566daf27d287b369e7bf08a93703af1d)

### NavX
#### January 28th
An added [NavX subsystem](https://github.com/cyborgs3335/STEAMworks/commit/2b8e58d4effdca67ddb07fbed670d1562d32aad2), albeit very simple, just returning the yaw

### Vision
#### January 28th
Vision computes [distance and azimuth](https://github.com/cyborgs3335/STEAMworks/commit/750da348814bd85eb7c60feabb76be0d1aac87fd) (probably not accurate, though)

### [The Cumbersome Commit](https://github.com/cyborgs3335/STEAMworks/commit/7cbb2cdea1f84391242836b3723c1553c019ec72)
#### January 28th
This update did quite a bit, so we'll go through a list of its changes:
* OI gets a climb up and climb down button
* Ball Shifter and Climber get minor electronics changes
* Climber's manual climb is edited
* There's a new Climb command
* Robot adds the new subsystems
* Compressor is turned off

## Week 5

### High Boiler
The first code is started on a possible shooter for fuel into the high boiler
#### February 2nd
First version of a [high shooter subsystem](https://github.com/cyborgs3335/STEAMworks/commit/922a75191894ff38adb891472196db162a947b19)

### Vision
#### February 3rd
New [vision pipeline with a blur](https://github.com/cyborgs3335/STEAMworks/commit/ca47c9f862de951a9ff1f7ac6548413d0c9043b5)

#### February 4th
[A method added](https://github.com/cyborgs3335/STEAMworks/commit/bac26673f29862370e93a7356a8548d9d96d5d3a) to return target detection

### Ultrasonics
#### February 4th
Added an [ultrasonic subsystem](https://github.com/cyborgs3335/STEAMworks/commit/ee07d6e59322c39595a2e552a2ce5313aeab5e5e)