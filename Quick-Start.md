# Quick Start Guide

Integrate TrackedController into your robot code in under 5 minutes! This guide walks you through adding TrackedController to both a basic elevator subsystem and a more advanced subsystem using IO layers and AdvantageKit.

## Basic Elevator Subsystem

For newer teams or programmers with basic Java and WPILib knowledge.

Check out the [BasicElevator](https://github.com/Team10219/TrackedController/tree/master/BasicElevator) for the elevator subsystem code.

### Copy repo code into your folder:
Copy this into the VSCode terminal (open with Ctrl + `) 

Press enter until everything copies correctly
```powershell
git clone https://github.com/Team10219/TrackedController temp-repo
New-Item -ItemType Directory -Name "BasicElevator" -Force
Copy-Item -Path "temp-repo\BasicElevator\*" -Destination ".\BasicElevator\" -Recurse
Remove-Item -Path "temp-repo" -Recurse -Force
```

The basic example demonstrates TrackedController in a simple, straightforward elevator subsystem without the complexity of IO layers or AdvantageKit logging. This is perfect for teams who want to:

- ✅ **Start simple** - Focus on learning TrackedController without advanced patterns  
- ✅ **See immediate benefits** - Watch control types change in real-time on SmartDashboard  
- ✅ **Understand the core concept** - Learn why tracking control types matters  
- ✅ **Quick integration** - Drop into existing robot code with minimal changes  

### What You'll Get

**Before TrackedController:**  
- ❌ No way to know what control mode your SparkMax is using  
- ❌ Difficult to debug position/velocity control issues  
- ❌ Can't log control state for analysis  

**After TrackedController:**  
- ✅ Real-time control type display: `"kMAXMotionPositionControl"`, `"kVelocity"`, etc.  
- ✅ Better debugging: Know if your motor is doing what you think it's doing  

### What's Included

The basic example contains:  
- **`Elevator.java`** - Simple subsystem with TrackedController integration  
- **`RobotContainer.java`** - Button bindings to test different control modes  
- **Detailed comments** - Every line explained for learning  

### Try It Out

1. **Copy the files** from [BasicElevator](https://github.com/Team10219/TrackedController/tree/master/BasicElevator) into your robot project  
2. **Update `Constants.java`** with your elevator's CAN ID  
3. **Click the WPILib button** in the top right of VSCode  
4. **Type in "Simulate Robot Code"**  
5. **Plug in your controller** (it will be Joystick[0])  
6. **Expand SmartDashboard/Elevator**  
7. **Change the Robot State to "Teleoperated" Mode**  
8. **Press different controller buttons (A or B)**  
9. **Watch the magic** — see control types change in real-time!  

### Button Controls

- **A Button** - Move to position 9 (watch control type become `kMAXMotionPositionControl`)  
- **B Button** - Run upward velocity (watch control type become `kVelocity`)  
- **X Button** - Stop motor (control type tracking continues)  

### Next Steps

Once you're comfortable with the basic example, consider upgrading to the [Advanced Elevator Subsystem](#advanced-elevator-subsystem) to learn proper IO layering and AdvantageKit integration.

---

## Advanced Elevator Subsystem

For more experienced teams familiar with IO layering, WPILib, and AdvantageKit.
