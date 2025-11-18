# 🍧 Naming Conventions

This page details the mandatory casing and prefixes for all identifiers to maintain clarity.

### 3.1 General Naming Table

| Identifier Type | Case Style | Prefix/Suffix | Example | Key Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Package Names** | All lowercase, dot-separated | None | `frc.robot.subsystems` | Group related classes. |
| **Class Names** | **PascalCase** | Descriptive suffix | `HallwaySubsystem`, `SetPointCommand` | Nouns or noun phrases. |
| **Method Names** | **camelCase** | `get`, `set`, `is`, `has`, `can` | `setFrontSpeed()`, `runTelescope()` | Verbs or verb phrases. |
| **Local Variables** | **camelCase** | None | `canBusName`, `targetAngle` | Descriptive, short names encouraged. |
| **Instance Fields** | **m\_camelCase** | **`m_` prefix** | `m_frontMotor`, `m_backConfig` | **REQUIRED** for all non-static member fields. |
| **Constants (static final)** | **SCREAMING\_SNAKE\_CASE** | **`k` prefix for Tuning Values** | `GEAR_RATIO`, `FRONT_CAN_ID`, **`kArmP`** | Global and configuration values. |
| **Enums** | **PascalCase** | None | `RollerSpeed`, `Mode` | Type names. |
| **Enum Members** | **SCREAMING\_SNAKE\_CASE** | None | `REAL`, `EXTENDED`, `INTAKE` | Consistent with the Constants model. |

---

### 3.2 Method-Specific Rules

#### A. Boolean Return Methods
Methods that return a `boolean` must consistently start with one of the following prefixes:

* **`is`**: (e.g., `isAtTarget()`)
* **`has`**: (e.g., `backHasCoral()`)
* **`can`**: (e.g., `canTransition()`)

#### B. The `m_` Prefix (Instance Fields)
The **`m_` prefix** (for "member") is **REQUIRED** for all non-static, non-constant fields within a class (e.g., `private SparkFlex m_backMotor;`). This rule instantly distinguishes member variables from local variables.

---

### 3.3 The `k` Prefix for Constants

Use the **`k` prefix** only for **tuning variables and gain values**:

| Use `k` Prefix | Example |
| :--- | :--- |
| **Tuning Gains** | `kP_DRIVE`, `kArmP`, `kElevatorI` |
| **Feedforward Gains** | `ksVolts`, `kvVoltSec` |
| **Limits/Deadbands** | `kDriveDeadband`, `kElevatorMaxCurrent` |

Do **not** use the `k` prefix for hardware IDs or simple physical constants:

| Do NOT Use `k` Prefix | Example |
| :--- | :--- |
| **CAN/DIO/PWM IDs** | `frontCANID`, `servoPort` |
| **Physical Constants** | `GEAR_RATIO`, `triggerDistance` |

Exception: Empty Blocks
An empty block can have braces on the same line. This is the standard for empty default interface methods (as used in State.java).

Java

public default void enter() {}
2.2 Whitespace and Indentation
Indentation: Use the four-space indent. The tab character is forbidden.

Line Length: Maximum line length is 100 characters.

Vertical Whitespace
Single blank lines should separate:

All members of a class (fields, constructors, methods).

Logical sections within a method or constructor. For example, separate configuration steps in a Subsystem constructor.

2.3 Vertical Alignment is Forbidden
Do not use spaces to align variable names, assignment operators, or other elements across multiple lines.

Bad (Vertical Alignment):

Java

private int    id     = 22;
private double speed  = 0.6;
private String status = "OK";
Good (No Alignment):

Java

private int id = 22;
private double speed = 0.6;
private String status = "OK";