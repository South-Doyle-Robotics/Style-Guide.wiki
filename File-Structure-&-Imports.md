# 📁 File Structure & Imports

This page defines the mandated structure and ordering for every Java source file.

### 1.1 File Structure

Every source file must contain exactly one top-level class and must be structured in this **strict order**:

1.  **Copyright/License Block:** A standard license block (like the provided GNU GPL) is **REQUIRED** at the top of every source file.
2.  The `package` statement.
3.  `import` statements (separated by groups, see section below).
4.  The top-level `class` definition.

### 1.2 Import Ordering and Grouping

Imports must be **grouped**, separated by a **single blank line**, and **alphabetically sorted** within each group.

1.  **Static Imports** (`import static ...`)
    * **Priority 1 (WPIlib Units):** `import static edu.wpi.first.units.Units.*` is preferred.
    * **Priority 2 (Others):** Other static imports (e.g., specific WPIlib static methods).
2.  **WPIlib Imports** (`edu.wpi.first.wpilibj`, `edu.wpi.first.math`, etc.)
3.  **Third-Party Libraries** (e.g., `com.ctre.phoenix6`, `com.revrobotics`, `java.*`, etc.)
4.  **Team Internal Imports** (`frc.robot.*`)

#### Example:
```java
// 1. Static Imports (WPIlib Units First)
import static edu.wpi.first.units.Units.Inches;
import static edu.wpi.first.units.Units.Meters;

// 2. WPIlib Imports
import edu.wpi.first.math.geometry.Rotation2d;
import edu.wpi.first.wpilibj.RobotBase;

// 3. Third-Party Libraries
import com.ctre.phoenix6.configs.TalonFXConfiguration;
import com.revrobotics.spark.SparkFlex;

// 4. Team Internal Imports
import frc.robot.Constants.HallwayConstants;
import frc.robot.subsystems.StateMachine.Manager;
// ... package frc.robot; statement comes before imports