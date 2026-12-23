# Battery backup calculator

How long will a battery keep your stuff running when the power goes out? This is a clickable Figma prototype that answers that.

**[Try it in Figma](https://www.figma.com/proto/sOTIEctVMxRKLyMLxHiFf8/Battery-backup-calculator?node-id=1-2&starting-point-node-id=1-2)**

<img src="screenshot.png" width="300" alt="Calculator showing 2.88 hours for a 300 W load on a 100 Ah, 12 V lithium battery">

Set the load, the battery capacity and the voltage with the + and − buttons, then pick lithium or lead-acid. The backup time updates as you tap.

## The maths

```
hours = Ah × V × usable % × 0.9 ÷ W
```

You shouldn't drain a battery all the way, so only part of it counts: 80% for lithium, 50% for lead-acid. The 0.9 is there because the inverter wastes some energy too (I assumed 90% efficiency).

With a 300 W load on a 100 Ah, 12 V battery:

| Battery | Usable energy | Backup time |
|---|---|---|
| Lithium | 864 Wh | 2.88 h |
| Lead-acid | 540 Wh | 1.8 h |

Expect a bit less in real life. Cold weather, an old battery and long cables all eat into it, and the calculator doesn't model any of them.

## Screen size

The frame is 390 × 844, so it suits the iPhone 12, 13 and 14 best for now. On other screens Figma just scales the same layout to fit. I plan to rebuild it with auto layout so it adapts properly to other phone sizes.

## About this project

This is a practice project. I'll keep adding to it as I get better at Figma. There's no code in this repo. Everything lives in the Figma file.
