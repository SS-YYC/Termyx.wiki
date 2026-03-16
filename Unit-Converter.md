# Unit Converter

The Unit Converter tool converts between metric units of length, mass, and temperature.

---

## Launching the Tool

From the directory, type:
```
> unit converter
```
or
```
> uc
```

---

## Usage

```
Categories: length (len) | mass (ms) | temperature (temp)
> len

Units: mm, cm, m, km
From:
> cm
To:
> km
Enter value:
> 5000

5000.0 cm = 0.05 km
```

---

## Categories

### Length (`len`)

| Unit | Full Name |
|------|-----------|
| `mm` | Millimetre |
| `cm` | Centimetre |
| `m` | Metre |
| `km` | Kilometre |

> **Note:** Length values cannot be negative.

---

### Mass (`ms`)

| Unit | Full Name |
|------|-----------|
| `mg` | Milligram |
| `g` | Gram |
| `kg` | Kilogram |

> **Note:** Mass values cannot be negative.

---

### Temperature (`temp`)

| Unit | Full Name |
|------|-----------|
| `c` | Celsius |
| `f` | Fahrenheit |

Temperature values can be negative. If the from and to units are the same, the original value is returned unchanged.

---

## Notes

> **Note:** Results are rounded to 6 decimal places.

> **Note:** If you enter the same unit for both from and to in length or mass, the tool will let you know no conversion is needed and return to the category prompt.

---

## After the Conversion

Once a result is displayed, you will be asked:

```
Do this again? (y/n):
>
```

- Type `y` to run another conversion from the category selection.
- Type anything else to return to the main directory prompt.
