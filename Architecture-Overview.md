## 1. Overview

Motion Synthesizer is a web application that allows users to create music using hand gestures and rhythmic tapping.

The application consists of several main components. Each component has its own responsibility and communicates with other components through events or commands.

## 2. Main Components

### Frontend (UI)

Responsible for the user interface and interaction with the application.

Main responsibilities:
- Display the application interface.
- Allow users to switch between Synthesizer and Drums modes.
- Provide settings such as BPM, instrument and starting note.
- Send user settings and commands to the corresponding controllers.
- Display the current application state.

### Gesture Recognition

Responsible for recognizing hand gestures using the camera.

Main responsibilities:
- Receive video from the camera.
- Detect hands and recognize gestures.
- Determine which hand performs a gesture.
- Track gesture state and dynamics.
- Send recognized gestures to the Synth Controller.

Example of a gesture event:

```js
{
    hand: "left",
    gestureId: 5,
    isActive: true
}
```

### Tap Detection

Responsible for detecting rhythmic taps using the microphone.

Main responsibilities:
- Receive audio from the microphone.
- Detect individual taps.
- Determine the time and intensity of each tap.
- Send detected taps to the Drum Loop Controller.

Example of a tap event:

```js
{
    timestamp: 1250,
    intensity: 0.8
}
```

### Synth Controller

Responsible for converting recognized hand gestures into musical commands.

Main responsibilities:
- Interpret gestures received from Gesture Recognition.
- Determine chords, notes, inversions and dynamics.
- Handle note start and note stop events.
- Send musical commands to the Audio Engine.

Example of a musical command:

```js
{
    type: "noteOn",
    notes: ["C4", "E4", "G4"],
    velocity: 0.8
}
```

### Drum Loop Controller

Responsible for recording and playing drum patterns.

Main responsibilities:
- Receive detected taps.
- Record the timing of taps.
- Create a drum loop based on the selected BPM and loop length.
- Control recording, playback and stopping.
- Send drum events to the Audio Engine.

Example of a drum event:

```js
{
    time: 0.5,
    instrument: "kick",
    velocity: 0.8
}
```

### Audio Engine

Responsible for generating and playing sounds.

Main responsibilities:
- Generate synthesizer and drum sounds.
- Play and stop notes.
- Control volume and sound parameters.
- Schedule audio events accurately.
- Output the final audio.

The Audio Engine receives commands from both the Synth Controller and the Drum Loop Controller. It does not handle gesture recognition or tap detection.

## 3. Data Flow

The application has two main data flows.

Synthesizer:

Camera → Gesture Recognition → Synth Controller → Audio Engine → Sound Output

Drums:

Microphone → Tap Detection → Drum Loop Controller → Audio Engine → Sound Output

The Frontend sends settings and commands to the corresponding controllers.

For example, changing the BPM in the interface updates the Drum Loop Controller. Changing the instrument or starting note updates the Synth Controller.

## 4. Project Structure

The proposed project structure:

```text
src/
├── index.html
├── styles/
│   └── style.css
└── js/
    ├── main.js
    ├── ui.js
    ├── gesture-recognition.js
    ├── tap-detection.js
    ├── synth-controller.js
    ├── drum-loop-controller.js
    └── audio-engine.js
```

File responsibilities:

- main.js — application initialization and component integration.
- ui.js — user interface and settings.
- gesture-recognition.js — hand gesture recognition.
- tap-detection.js — microphone input and tap detection.
- synth-controller.js — converting gestures into musical commands.
- drum-loop-controller.js — recording and playing drum loops.
- audio-engine.js — sound generation and playback.

This is a proposed logical structure. The actual files may be organized differently during implementation.

## 5. Interaction Principles

The components should follow several basic principles:

1. Gesture Recognition and Tap Detection only detect user actions. They do not generate sounds.
2. Synth Controller and Drum Loop Controller process detected actions and convert them into musical commands.
3. Audio Engine is responsible only for sound generation and playback.
4. Frontend manages the interface and sends settings and commands to the corresponding components.
5. Components communicate through clearly defined events and commands.

## 6. Team Responsibilities

The work can be divided according to the main components:

- Frontend Developer: Frontend, UI and integration of components.
- Recognition Developer: Gesture Recognition and Tap Detection.
- Audio Developer: Audio Engine and sound generation.

The controllers connect the recognition components with the Audio Engine and can be implemented together during integration.

## 7. Implementation Strategy

The development can be divided into several stages:

1. Implement the basic user interface.
2. Define the data formats used for communication between components.
3. Implement the Audio Engine.
4. Implement gesture recognition and tap detection.
5. Implement the Synth Controller and Drum Loop Controller.
6. Connect all components and test the complete application.

During early development, mock events can be used instead of actual camera and microphone input. This allows the components to be developed and tested independently.
