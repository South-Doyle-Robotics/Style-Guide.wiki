# 4.1 Subsystems

## A. Access Control
Access Control Subsystem hardware (m_ fields) must be private. Only expose functionality to commands/states via public methods (e.g., setFrontSpeed(), backHasCoral()). Commands and States should never directly access hardware fields.

## B. Hardware Initialization
Hardware initialization and configuration (inversions, current limits, neutral modes, PID values) must occur only in the Subsystem's constructor or a dedicated configuration method called once at startup.

## C. The periodic() Method
The periodic() method of a Subsystem should be kept lightweight and minimal. It is primarily used for logging, sensor reading, or calling state logic.

Example:
```java
public void periodic() {
    statePeriodic();
}
```

# 4.2 State Machines

## Separation of Concerns (The Golden Rule)
State classes (implementing the State interface) must only interact with the Subsystem via its public methods. DO NOT directly access the Subsystem's private member fields (m_backMotor) from the state implementation.

# 4.3 Local Variable Type Inference (var)

## Permitted

### Obvious Type
The type is immediately obvious from the initializer expression.

Example:
```java
var motor = new SparkFlex(id, MotorType.kBrushless);
```

### Loop Indexing
Simple loop indices.

Example:
```java
for (var item : myList)
```

## Forbidden
When the type is not clear without inspecting the return type of a method or the initializer is a simple literal.

Example:
```java
var position = sensor.getPosition(); (The unit/type of position is unclear).
```
