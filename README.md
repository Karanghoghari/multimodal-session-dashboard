# Multimodal Session Dashboard

Aligning three sensors that disagree about what time it is, and reading one
learning session from the result.

> **The data in this project is synthetic.** No person was recorded.
> `01_make_dataset.ipynb` generates a simulated session in the same file formats,
> units and clocks as a real eye-tracking study export. Everything downstream -
> the alignment, the windowing, the dashboard - is the work it would be on real data.

![Dashboard](docs/dashboard.png)

## The problem

A learner solves Python exercises for half an hour. Three devices watch:

| Source | Records | Clock |
|---|---|---|
| Tutoring system | every attempt: correct, incorrect, hint | Berlin local time |
| Eye tracker | gaze, pupil diameter, blinks - 120 Hz, 101 columns | **milliseconds since the device was switched on** |
| Wristband | pulse, movement, skin temperature, EDA - once a minute | **UTC**, for the whole 24-hour day |

None of them agree about the time, and the eye tracker doesn't know the time at
all. Before anything can be plotted, all three have to land on one axis.

## The notebooks

**`01_make_dataset.ipynb`** builds the synthetic session: 51 attempts across five
exercises (one abandoned unsolved), 324,721 eye-tracker samples at 120 Hz across
101 columns, and a full day of per-minute wristband readings. One channel is
deliberately dead, because real exports have dead channels.

**`02_dashboard.ipynb`** does the actual work:

1. The tutoring log defines minute zero.
2. The eye tracker's start time is read from its *metadata columns* - repeated on
   every row, not a file header - giving a **629-second head start**: the device
   was running through setup and calibration before the session began.
3. The wristband is shifted from UTC and cut from 1,440 rows to the 33 that matter.
4. Every channel is checked for being constant; the dead one is reported rather
   than silently plotted as a flat line.
5. 245,250 in-session samples are averaged into 131 fifteen-second windows.
6. Four channels are drawn on one shared axis, divided into phases.

## Reading the dashboard

| Phase | Minutes | Attempts | Correct | Pupil | Gaze | Pulse |
|---|---|---|---|---|---|---|
| A - Warming up | 0–6 | 6 | 1 | 3.95 mm | 89.5% | 71.8 bpm |
| B - Steady work | 6–16 | 17 | 2 | 4.01 mm | 92.0% | 74.0 bpm |
| **C - Stuck** | **16–27** | **21** | **0** | **4.46 mm** | **76.7%** | **81.6 bpm** |
| D - Recovery | 27–33 | 7 | 1 | 4.09 mm | 91.9% | 73.5 bpm |

Phase C is the interesting one. Twenty-one attempts, not one of them correct, and
the exercise is eventually abandoned. The gaze channel collapses to a low of
**63.2% at minute 21.6**.

Read on its own, that gaze drop says *disengagement* - the learner has stopped
looking at the task. But pupil diameter and pulse both rise at exactly the same
moment, and those go **up** with effort, not down. Looking away from the screen
while thinking hard is well documented.

One channel gives the wrong answer. Three channels together correct it. That is
the argument for multimodal analytics, and it is why the dashboard stacks the
channels on a shared axis instead of reporting them separately.

## What the dashboard still can't tell you

It measures arousal, but not its direction. A pulse of 82 bpm and a dilated pupil
look identical whether the learner was frustrated, absorbed, or had just climbed
the stairs. The EDA channel, which might have separated those, was constant at 0.0
and unusable. The task log records *that* an attempt was wrong, never *why*.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook
```

Run `01_make_dataset.ipynb` first - it writes `SIM01/` (~116 MB).
Then `02_dashboard.ipynb`.