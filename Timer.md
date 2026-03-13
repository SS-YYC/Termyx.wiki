# Timer

The Timer tool offers two modes: a standard **countdown** timer and an **interval** timer that steps down from a starting number to an end number at a custom pace.

---

## Launching the Tool

From the directory, type:
```
> timer
```
or
```
> tmr
```

You will then be prompted to select a mode.

---

## Modes

### Countdown (`cd`)

Counts down from a specified number of seconds to zero. When the timer reaches zero, the app prints `Completed!` and sounds a beep five times to alert you.

**Usage:**
```
Timer modes: countdown (cd) | interval (int)
> cd
Please enter the duration of your timer in seconds:
> 30
```

The timer will then count down live in the terminal, updating each second:
```
30  29  28 ...
```

**Inputs:**

| Input | Type | Notes |
|-------|------|-------|
| Duration | Whole number | Must be greater than 0 |

---

### Interval (`int`)

Counts down from a starting number to an end number in custom steps, with a configurable delay between each step. Useful for things like counting down reps, intervals, or any custom sequence. When the timer reaches zero, the app prints Completed! and sounds a beep five times to alert you.

**Usage:**
```
Timer modes: countdown (cd) | interval (int)
> int
Please enter the starting number:
> 100
Please enter the end number (must be less than the starting number):
> 0
Please enter the interval to count down by:
> 10
Please enter the delay between steps (secs):
> 2
```

This would print `100`, `90`, `80` ... `0`, with a 2 second pause between each step.

**Inputs:**

| Input | Type | Notes |
|-------|------|-------|
| Starting number | Decimal or whole number | Must be greater than the end number |
| End number | Decimal or whole number | Must be less than the starting number |
| Interval | Decimal or whole number | Must be greater than 0 |
| Delay | Decimal or whole number | Must be 0 or greater. Set to `0` for no delay |

> **Note:** The interval timer only counts **downward**. It will reject your input if the end number is greater than or equal to the starting number.

> **Note:** If the interval does not divide evenly into the range, the end number will still be printed as the final step to ensure the sequence always completes correctly.

---

## After the Timer

Once a timer completes, you will be asked:

```
Do this again? (y/n):
> 
```

- Type `y` to run the timer again from the mode selection screen.
- Type anything else to return to the main directory prompt.


