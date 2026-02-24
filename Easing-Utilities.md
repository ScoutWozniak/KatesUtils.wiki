


Easing provides the ability to add variation to any linear function.  Several easing functions are implemented such as quadratic easing and cubic easing, as well as variations for in, out, and "In-n-Out".  Inputting a value between 0-1 returns a value remapped to the new equation.

https://github.com/user-attachments/assets/26676767-c996-4bf8-a960-538e2276a8a4

## Example:
```
float value = Easing.GetValue(EasingTypes.Cubic, EasingMode.In, 0.1f);
```