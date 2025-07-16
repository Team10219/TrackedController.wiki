# TrackedController Wiki

Welcome to the TrackedController documentation! TrackedController is a utility wrapper for REV SparkMax/Flex motor controllers that solves a critical limitation in the SparkMax API for FRC teams wanting to log all aspects of their robot.

## What is TrackedController? 

**The Problem**: The REV API doesn't provide a way to read back what control type (velocity, position, voltage, etc) was last commanded to the motor controller. This makes it impossible to log what control mode your motors are actually running in.

**The Solution**: TrackedController wraps the SparkClosedLoopController and automatically tracks the ControlType every time you set a reference. Perfect for logging.

```java
// Instead of this (can't log control type):
SparkClosedLoopController controller = spark.getClosedLoopController();
controller.setReference(setpoint, ControlType.kVelocity);

// Use this! (full tracking)
TrackedController controller = new TrackedController(spark.getClosedLoopController);
controller.setTrackedReference(setpoint, ControlType.kVelocity);

// Then you can reference it like this
ControlType currentMode = controller.getControlType();
```

## Key Features
- ControlType Tracking - Always know what mode your motors are in
- AdvantageKit/Logging Ready - Designed for easy logging integration