# Tally Counter

The Tally Counter tool lets you manually increment a count by pressing Enter. Useful for counting anything that happens in real time — reps, laps, events, or anything else you need to keep track of.

---

## Launching the Tool

From the directory, type:
```
> tally counter
```
or
```
> tly
```

---

## Usage

Once launched, simply press **Enter** to increment the count by 1. The current count will be displayed after each press.

```
Hit enter to increase the count by 1. To end the counter, type 'stop':
The count is currently at 1.
The count is currently at 2.
The count is currently at 3.
```

To stop counting, type `stop` and press Enter. The final count will be displayed:

```
stop
Final count: 3
```

---

## Colours

- The current count displays in **cyan**
- The final count displays in **green**

---

## Notes

> **Note:** The count always starts at 0 when the tool is launched or restarted.

> **Note:** Any input other than `stop` will increment the counter — including accidental keypresses. Be mindful of unintended Enter presses.

---

## After the Tally

Once you type `stop`, you will be asked:

```
Do this again? (y/n):
>
```

- Type `y` to start a fresh count from 0.
- Type anything else to return to the main directory prompt.