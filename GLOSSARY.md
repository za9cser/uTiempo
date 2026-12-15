# uTiempo

uTiempo helps athletes and coaches define and perform timed training routines. Its initial scope covers reusable training definitions and their execution.

## Language

**Training Program**:
A reusable, named training definition composed of ordered sections, intervals, repetitions, and signal settings.
_Avoid_: Workout, timer program

**Section**:
An ordered sequence of **Intervals** within a **Training Program**, repeated as a complete sequence a configured number of times.
_Avoid_: Block, round

**Interval**:
A named exercise or rest period within a **Section**, with a whole-second duration and optional preparation, signals, and **Metronome** settings.
_Avoid_: Step, timer

**Preparation**:
An optional, distinct whole-second phase immediately before every occurrence of an **Interval**, including occurrences created by **Section** repetition. The **Metronome** is inactive during preparation.
_Avoid_: Countdown, lead-in

**Program Management**:
The bounded context concerned with creating, editing, listing, and deleting **Training Programs**.
_Avoid_: Program editor

**Interval Signal**:
An audible event configured for an **Interval** at its start, during its final countdown, or at a fractional point in its progress. Each configured signal fires once per interval occurrence.
_Avoid_: Alert, notification

**Training Playback**:
The bounded context concerned with executing an immutable snapshot of a **Training Program**, automatically progressing through its phases without modifying its definition.
_Avoid_: Timer, workout session

**Metronome**:
The audible rhythmic guide used during **Training Playback**, configured by tempo and sound.
_Avoid_: Beat timer
