## 1. Authors

- Bogdan Myakishev
- Egor Egorov
- Mikhail Kalantaev

## 2. Introduction

Motion Synthesizer is a web application that allows users to create music through natural physical interactions.

The application provides two main modes: Synthesizer and Drums.

In Synthesizer mode, the user controls musical sounds using hand gestures captured by a camera. The system recognizes gestures and converts them into musical commands, such as playing chords, changing inversions and controlling dynamics.

In Drums mode, the user creates rhythmic patterns by tapping. The application receives audio from a microphone, detects individual taps and records their timing. The recorded rhythm can then be played repeatedly as a drum loop.

The application provides a unified graphical interface for selecting modes and configuring musical parameters. Both modes use a shared Audio Engine responsible for sound generation and playback.

The main goal of the project is to make music creation more intuitive and accessible without requiring traditional musical instruments or controllers.

## 3. Glossary

**Synthesizer** — a mode in which musical sounds are controlled using hand gestures.

**Drums** — a mode in which rhythmic patterns are created by tapping and detected through microphone input.

**Gesture Recognition** — the process of detecting and interpreting hand gestures using camera input.

**Tap Detection** — the process of detecting individual taps in microphone audio.

**Audio Engine** — the component responsible for generating sounds, processing musical commands and playing audio.

**Synth Controller** — the component that converts recognized gestures into musical commands.

**Drum Loop Controller** — the component that records, manages and plays drum patterns.

**BPM (Beats Per Minute)** — the tempo of music, measured in beats per minute.

**Time Signature** — a musical parameter that defines the number and type of beats in a measure, for example 4/4 or 3/4.

**Bar (Measure)** — a segment of music containing a fixed number of beats determined by the time signature.

**Drum Loop** — a recorded rhythmic pattern that can be repeated continuously.

**Chord** — a group of musical notes played together.

**Inversion** — a different arrangement of the notes in a chord.

**Dynamics** — the variation in the intensity or loudness of musical sounds.

**Velocity** — a parameter representing the intensity of a musical event.

## 4. Actors

### 4.1. User

The primary actor who interacts with the application.

Goals and responsibilities:
- Select the Synthesizer or Drums mode.
- Configure musical parameters.
- Perform hand gestures to control synthesizer sounds.
- Tap rhythms to create drum patterns.
- Start and stop playback.

### 4.2. Camera

An external device used to provide video input for gesture recognition.

Goals and responsibilities:
- Capture video of the user's hands.
- Provide video input to the Gesture Recognition component.

### 4.3. Microphone

An external device used to provide audio input for tap detection.

Goals and responsibilities:
- Capture the user's tapping sounds.
- Provide audio input to the Tap Detection component.

## 5. Functional Requirements

### 5.1. Strategic Use-cases

#### 5.1.1. UC-S-1: Create music using hand gestures

The user selects Synthesizer mode and controls musical sounds through hand gestures.

#### 5.1.2. UC-S-2: Create music using rhythmic tapping

The user selects Drums mode, configures the rhythm and records a drum loop by tapping.

### 5.2. Use-cases for User

#### 5.2.1. UC-1: Select application mode

Actors: User.

Goals:
- Select the desired music creation mode.
- Access the controls for the selected mode.

Precondition:
- The application is open.

Trigger condition:
- The user selects one of the mode buttons.

Main success scenario:
1. The user opens the application.
2. The application displays the available modes.
3. The user selects Synthesizer or Drums.
4. The application activates the selected mode.
5. The application displays the corresponding settings.

#### 5.2.2. UC-2: Configure synthesizer settings

Actors: User.

Goals:
- Select the starting note.
- Select the synthesizer instrument.

Precondition:
- Synthesizer mode is active.

Trigger condition:
- The user changes one of the synthesizer settings.

Main success scenario:
1. The user opens Synthesizer mode.
2. The application displays synthesizer settings.
3. The user selects a starting note.
4. The user selects an instrument.
5. The application updates the synthesizer configuration.

#### 5.2.3. UC-3: Play sounds using hand gestures

Actors: User, Camera.

Goals:
- Control musical sounds through hand gestures.
- Play chords and control their musical characteristics.

Precondition:
- Synthesizer mode is active.
- Camera access is available.

Trigger condition:
- The user performs a recognizable hand gesture.

Main success scenario:
1. The camera captures the user's hands.
2. Gesture Recognition detects and interprets the gestures.
3. The recognized gesture information is sent to the Synth Controller.
4. The Synth Controller determines the required musical action.
5. The Synth Controller sends a musical command to the Audio Engine.
6. The Audio Engine generates and plays the corresponding sound.
7. When the user releases the gesture, the corresponding sound is stopped when applicable.

#### 5.2.4. UC-4: Configure drum settings

Actors: User.

Goals:
- Configure the tempo and structure of a drum loop.
- Select the desired drum sound.

Precondition:
- Drums mode is active.

Trigger condition:
- The user changes a drum setting.

Main success scenario:
1. The user opens Drums mode.
2. The application displays drum settings.
3. The user selects the tempo (BPM).
4. The user selects the number of bars in the loop.
5. The user selects the time signature.
6. The user selects the drum type, such as Kick, Snare, Closed Hi-Hat, Open Hi-Hat, Tom or Clap.
7. The application updates the drum configuration.

#### 5.2.5. UC-5: Record a drum loop

Actors: User, Microphone.

Goals:
- Create a rhythmic pattern by tapping.
- Record the timing of individual taps.

Precondition:
- Drums mode is active.
- Microphone access is available.
- Drum settings have been configured.

Trigger condition:
- The user performs the first tap.

Main success scenario:
1. The microphone captures the user's tapping sounds.
2. Tap Detection identifies the first tap.
3. The Drum Loop Controller starts recording.
4. The user continues tapping to create a rhythm.
5. The system records the timing and intensity of detected taps.
6. Recording continues for the configured loop length.
7. The system finishes recording and prepares the drum loop for playback.

#### 5.2.6. UC-6: Play and stop a drum loop

Actors: User.

Goals:
- Play the recorded drum loop repeatedly.
- Stop loop playback when desired.

Precondition:
- A drum loop has been recorded.

Trigger condition:
- The user starts or stops playback.

Main success scenario:
1. The user starts playback.
2. The Drum Loop Controller sends the recorded rhythmic events to the Audio Engine.
3. The Audio Engine plays the drum pattern.
4. The pattern repeats continuously.
5. The user selects the stop action.
6. The application stops loop playback.

Alternative scenario — No recorded loop:
1. The user attempts to start playback.
2. The application informs the user that no drum loop has been recorded.
3. Playback does not start.

### 5.3. Use-cases for Camera

#### 5.3.1. UC-7: Provide video input

Actors: Camera.

Goals:
- Provide video input for hand gesture recognition.

The detailed description is provided in UC-3.

### 5.4. Use-cases for Microphone

#### 5.4.1. UC-8: Provide audio input

Actors: Microphone.

Goals:
- Provide audio input for tap detection.

The detailed description is provided in UC-5.

## 6. System-wide Functional Requirements

1. The application shall provide two main modes: Synthesizer and Drums.
2. The application shall allow the user to switch between modes.
3. The application shall use a shared Audio Engine for sound generation and playback.
4. The application shall pass recognized gestures to the Synth Controller.
5. The application shall pass detected taps to the Drum Loop Controller.
6. The application shall pass musical commands from both controllers to the Audio Engine.
7. The application shall request permission before accessing the camera or microphone.
8. The application shall inform the user when camera or microphone access is unavailable.
9. The application shall apply user-selected settings to the corresponding mode.

## 7. Non-functional Requirements

### 7.1. Environment

1. The application shall run in a modern web browser.
2. The frontend shall be implemented using HTML, CSS and JavaScript.
3. Audio generation and playback shall use the Web Audio API.
4. Camera input shall use the browser's media access capabilities.
5. Microphone input shall use the browser's media access capabilities.
6. Camera and microphone access shall require user permission.
7. Camera and microphone access shall be provided through a secure context, such as HTTPS or localhost.

### 7.2. Performance

1. Gesture recognition should provide sufficiently fast feedback for interactive music creation.
2. Tap detection should identify rhythmic events with minimal delay.
3. Audio playback should maintain stable timing and avoid noticeable interruptions.
4. Changes to musical settings should be applied without unnecessary delays.
5. Drum loops should repeat continuously without noticeable timing drift.

### 7.3. Reliability

1. The application shall handle unavailable camera or microphone devices without crashing.
2. The application shall handle denied device permissions and inform the user.
3. Invalid parameter values shall not be accepted.
4. The application shall not attempt to play a drum loop if no loop has been recorded.
5. Errors in one mode should not prevent the user from switching to the other mode.

### 7.4. Extensibility

1. The application architecture shall allow new synthesizer instruments to be added.
2. New drum sound types shall be configurable without redesigning the entire application.
3. New gestures and gesture mappings shall be supported.
4. The system shall allow additional musical parameters to be introduced.
5. The Gesture Recognition, Tap Detection, Controllers and Audio Engine components shall remain logically separated to simplify future development and maintenance.