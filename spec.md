# Piano chord trainer: specification

## 1. Purpose

An interactive page that acts as a piano teacher. It shows what the learner plays on a MIDI keyboard, names each chord as it is played, and sets chord progression challenges the learner moves through at their own pace.

Requirements marked **[P]** come from the original prompt. Those marked **[D]** are design decisions that fill gaps in it, and can be changed.

## 2. Learner

- Knows the basics of piano. **[P]**
- Needs to learn chords and the notes that make them up. **[P]**
- Needs to play chords beyond root position. **[P]**
- Wants progressions that follow the circle of fifths or similar patterns. **[P]**
- Likes playing arpeggios. **[P]**
- Plays a Novation Launchkey MK3, which appears as "LKMK3 MIDI". **[P]**

## 3. Functional requirements

### 3.1 MIDI input

| ID | Requirement | Source |
|---|---|---|
| M1 | Receive notes from the LKMK3 MIDI keyboard. | [P] |
| M2 | Connect from a button, and reconnect automatically if permission was already granted. | [D] |
| M3 | Choose the LKMK3 MIDI port over the LKMK3 DAW port. Offer a port selector when there is more than one. | [D] |
| M4 | Ignore channel 10, so drum pads don't register as piano notes. | [D] |
| M5 | Treat note-on with velocity 0 as note-off, and support the sustain pedal (CC 64). | [D] |
| M6 | Handle the keyboard being plugged in or unplugged while the page is open. | [D] |
| M7 | Accept mouse and computer keyboard input as a fallback. | [D] |

### 3.2 On-screen piano

| ID | Requirement | Source |
|---|---|---|
| K1 | Display a piano keyboard showing the notes being played, live. | [P] |
| K2 | Distinguish correct notes, wrong notes, and notes still held from the previous chord. Don't rely on colour alone for wrong notes. | [D] |
| K3 | Mark the target notes with note names and suggested fingering, for either hand. | [D] |
| K4 | Support 25, 37, 49 and 61 keys, and extend the display if a note falls outside the range. | [D] |
| K5 | Play a piano-like sound with volume control, as the Launchkey makes no sound itself. | [D] |

### 3.3 Chord naming

| ID | Requirement | Source |
|---|---|---|
| N1 | Name each chord as it is played. | [P] |
| N2 | Recognise inversions and name them as slash chords, for example "C/E, 1st inversion". | [P] |
| N3 | Recognise 20 chord types: major, minor, diminished, augmented, sus2, sus4, 6ths, 7ths, added 9ths and 9ths. | [D] |
| N4 | Spell notes correctly for the chord, for example D♭ F A♭ and not C♯ F G♯. | [D] |
| N5 | Name arpeggiated chords from notes played one at a time. | [D] |
| N6 | Where the same notes have two names, prefer the challenge's chord, then the chord whose root is lowest, and show the alternative in free play. | [D] |

### 3.4 Challenges

| ID | Requirement | Source |
|---|---|---|
| C1 | Challenge the learner to play chord progressions, one chord at a time. | [P] |
| C2 | Include progressions that follow the circle of fifths and similar patterns (section 4). | [P] |
| C3 | Let the learner move to the next progression when they are ready. Never advance to a new challenge automatically. | [P] |
| C4 | Advance to the next chord within a progression once the current one is played correctly. | [D] |
| C5 | Accept a chord in any octave, provided the notes and the lowest note are right. | [D] |
| C6 | On a mistake, say what is wrong, for example "Right notes. Now put B at the bottom." Let the learner try again without losing their place. | [D] |
| C7 | At the end, show how many chords were clean and the time taken. Offer next challenge, repeat, or the same progression a fifth higher. | [D] |
| C8 | Offer "Hear it", "Show me" and "Skip chord" on every chord. | [D] |
| C9 | Play any challenge in all 12 keys, chosen by clicking a circle of fifths that also traces the progression. | [D] |

A chord is **clean** when it is played without a mistake, "Show me" or a skip.

### 3.5 Practice settings

| Setting | Options | Default | Source |
|---|---|---|---|
| Position | Smoothest inversion, root, 1st, 2nd, 3rd (7ths), random, any | Smoothest inversion | [P] for inversions, [D] for options |
| Play it as | Block chords; arpeggio up, down, or up and down; Alberti | Block chords | [P] for arpeggios, [D] for options |
| Show the notes | Always, after a mistake, only if asked | Always | [D] |
| Hand | Right, left | Right | [D] |

**Smoothest inversion** picks the position that moves the hand least from the previous chord.

### 3.6 Learning the notes in each chord

| ID | Requirement | Source |
|---|---|---|
| L1 | Look up any chord by root and type, showing its notes and every position on a keyboard. | [P] for the need, [D] for the lookup |
| L2 | Show the chord's formula and its distances in half steps. | [D] |
| L3 | Turn any looked-up chord into a drill of all its positions. | [D] |
| L4 | Provide a free play mode that names whatever is played, with no target. | [D] |

## 4. Progression library

The prompt asks for circle of fifths and similar patterns. This selection is a design decision.

| Group | Progressions |
|---|---|
| Foundations | Inversion ladder (I, IV, V); I–IV–V–I; I–V–vi–IV; I–vi–IV–V |
| Minor | i–iv–V–i; i–VII–VI–V |
| Longer sequence | I–V–vi–iii–IV–I–IV–V |
| Circle of fifths in one key | I–IV–vii°–iii–vi–ii–V–I; i–iv–VII–III–VI–ii°–V–i |
| Circle through all 12 keys | Major clockwise; major anticlockwise; minor clockwise; relative major and minor pairs; dominant 7ths |
| Jazz and blues | ii7–V7–Imaj7; ii–V–I through four keys; iiø7–V7–i7; 12-bar blues |

Loops may add a final tonic chord so that they end at rest.

## 5. Technical constraints

- One self-contained HTML file with no build step or server. Web fonts are optional and have fallbacks.
- MIDI uses the browser's Web MIDI API and needs the user's permission. Target Chrome and Edge on a computer. Safari does not support it.
- Open the file directly. Embedded previews can block MIDI access, and the page must say so when that happens.
- Browsers block audio until the user clicks, so the first click on the page enables sound.
- Settings and completed keys are saved in the browser on that computer only.
- Usable at phone width, by keyboard, in light and dark themes, and with reduced motion.

## 6. Acceptance criteria

1. With the LKMK3 connected, pressing a key lights the matching on-screen key and releasing it clears it.
2. Playing C E G shows "C". Playing E G C shows "C/E" and "1st inversion".
3. With G/B as the target, playing G B D from G reports the right notes in the wrong position and does not advance.
4. Playing the target correctly advances to the next chord, including when shared notes stay held.
5. In arpeggio mode, notes must be played in the set order. A wrong note does not erase progress.
6. Finishing a progression shows the result and waits for the learner to choose what comes next.
7. Every challenge can be completed in every play style and position.
8. Notes from the drum pads do not appear on the piano.

## 7. Out of scope

- Reading sheet music
- Rhythm, metronome and timing accuracy
- Separate parts for both hands at once
- Accounts, or syncing progress between devices
- Recording or exporting performances

## 8. Open questions

- Should a metronome or tempo target be added?
- Should left-hand bass notes be allowed under a right-hand inversion? At present the lowest note decides the inversion.
- Which Launchkey size is in use? The default is 49 keys.
