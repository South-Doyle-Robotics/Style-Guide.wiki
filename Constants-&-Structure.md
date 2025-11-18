# 5.1 Mandatory Constants Structure

All constants must reside in the top-level `public final class Constants` or in well-organized nested classes.

### Example of Required Structure:

```java
public final class Constants {

    // Top-level robot constants (e.g., currentMode)

    public static final class ElevatorConstants {

        // All fields must be public static final
        public static final int elevatorCANID = 32;
        public static final double upElevatorP = 2.2;

        public static enum elevatorStops {
            // Enum members in SCREAMING_SNAKE_CASE
            PROCESSOR(0.0),
            ZERO(0.0);

            private final double value;
            elevatorStops(double value) { this.value = value; }
        }
    }

    // other nested Constants classes
}
```

---

# 5.2 Constants Rules

1. **Field Modifiers:**  
   All fields within a `...Constants` class must be declared as `public static final`.

2. **No Magic Numbers:**  
   All literal numeric values (other than `0`, `1`, `-1`, or basic array indexing) must be replaced by a named constant.

3. **WPIlib Units:**  
   Use WPIlib unit types (`Distance`, `Velocity`, etc.) for physical quantities over raw doubles when possible.
