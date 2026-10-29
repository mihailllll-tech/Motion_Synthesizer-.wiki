
## 1. Overview

The frontend of Motion Synthesizer provides the user interface for interacting with the application. It allows users to switch between the Synthesizer and Drums modes and access the available musical settings.

The frontend is built using **HTML, CSS, and JavaScript**, without additional frameworks or build tools.

## 2. Interface Layout

The interface includes the following elements:

- **Camera area** — the main visual area of the application, designed for camera-based interaction with the synthesizer.
- **Mode selectors** — two controls for switching between Synthesizer and Drums.
- **Mode-specific controls** — settings displayed for the currently selected mode.
- **Visual assets** — images used to represent the two musical modes.

The interface is designed to keep the main interaction area visible while providing access to the relevant settings.

## 3. Implemented Functionality

### Mode Switching

Users can switch between two modes:

- **Synthesizer** — intended for controlling musical sounds through hand gestures.
- **Drums** — intended for creating rhythmic patterns by tapping and capturing the resulting sound through a microphone.

Switching modes updates the interface to display the controls associated with the selected mode.

### Synthesizer Controls

The synthesizer interface provides settings for:

- Selecting the starting note.
- Selecting the musical instrument.

The frontend also defines an integration point for receiving gesture data, including the chord number, chord inversion, and dynamics.

### Drums Controls

The drums interface includes a BPM setting for configuring the tempo.

The interface is prepared for integration with audio-based rhythm recognition. The intended interaction uses microphone input to capture tapping, rather than video-based gesture recognition.

## 4. JavaScript Integration

JavaScript handles interface interactions and provides entry points for communication with other application components.

The current integration points include:

- `window.onGesture(1)` — selects the Drums mode.
- `window.onGesture(2)` — selects the Synthesizer mode.
- `window.onSynthGesture(data)` — receives gesture data for the synthesizer, including chord number, inversion, and dynamics.
- `window.onDrumGesture(data)` — provides an entry point for drum-related events.

These functions define points of interaction between the frontend and the application's other components. Their presence does not, by itself, mean that gesture recognition, audio recognition, or sound generation is fully implemented.

## 5. Technologies

- **HTML** — defines the page structure.
- **CSS** — controls the layout and visual appearance.
- **JavaScript** — implements interface behavior and provides integration points.

## 6. Current Limitations and Next Steps

The current frontend provides the main interface, mode switching, basic synthesizer settings, and BPM configuration.

The following tasks remain for further development, depending on the state of the connected components:

- Connecting the interface to the actual camera-based gesture recognition.
- Integrating microphone input and audio-based rhythm recognition for the Drums mode.
- Completing the drum settings, including drum instrument selection, time signature, and loop length.
- Connecting user interactions to the audio engine for sound generation and playback.
- Testing the integration between the frontend and the music-processing components.

## 7. Frontend Architecture

The frontend serves as the user-facing layer of Motion Synthesizer. It is responsible for displaying the interface, handling user interactions, and providing integration points for the application's other components.

The intended interaction flow consists of two separate input methods:

- **Synthesizer:** camera input → gesture recognition → musical control.
- **Drums:** microphone input → audio-based rhythm recognition → drum pattern.

Both modes are presented through the same interface, while their input processing and musical logic remain separate.