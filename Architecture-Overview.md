1. Overview</span></h2><p><span>Motion Synthesizer uses two different interaction methods to create music:</span></p><ul><li><p><strong><span>Synthesizer:</span></strong><span> users control musical sounds through hand gestures captured by a camera.</span></p></li><li><p><strong><span>Drums:</span></strong><span> users create rhythmic patterns by tapping, which is detected through microphone input.</span></p></li></ul><p><span>Both interaction methods are processed separately and connected to a shared Audio Engine responsible for sound generation and playback.</span></p><p><span>The application consists of six main components:</span></p><ol start="1"><li><p><span>Frontend / UI</span></p></li><li><p><span>Gesture Recognition</span></p></li><li><p><span>Audio Input / Tap Detection</span></p></li><li><p><span>Synth Controller</span></p></li><li><p><span>Drum Loop Controller</span></p></li><li><p><span>Audio Engine</span></p></li></ol><h2><span>2. System Architecture</span></h2><h3><span>Frontend / UI</span></h3><p><span>The user-facing part of the application.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Display the application interface.</span></p></li><li><p><span>Switch between Synthesizer and Drums modes.</span></p></li><li><p><span>Provide musical settings.</span></p></li><li><p><span>Send user settings and commands to the corresponding controllers.</span></p></li><li><p><span>Display recording and playback states.</span></p></li></ul><h3><span>Gesture Recognition</span></h3><p><span>Responsible for recognizing hand gestures using camera input.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Receive video input from the camera.</span></p></li><li><p><span>Detect and identify hand gestures.</span></p></li><li><p><span>Track gesture state and movement dynamics.</span></p></li><li><p><span>Send recognized gesture events to the Synth Controller.</span></p></li></ul><p><span>Example event:</span></p><pre><code><span>{
    hand: "left",
    gestureId: 5,
    isActive: true
}</span></code></pre><h3><span>Audio Input / Tap Detection</span></h3><p><span>Responsible for capturing microphone input and detecting rhythmic taps.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Receive audio input from the microphone.</span></p></li><li><p><span>Detect individual tapping events.</span></p></li><li><p><span>Determine the timing and relative intensity of each tap.</span></p></li><li><p><span>Send detected events to the Drum Loop Controller.</span></p></li></ul><p><span>Example event:</span></p><pre><code><span>{
    timestamp: 1250,
    intensity: 0.8
}</span></code></pre><h3><span>Synth Controller</span></h3><p><span>Converts recognized gestures into musical commands.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Interpret gestures from both hands.</span></p></li><li><p><span>Determine chords, inversions, and dynamics.</span></p></li><li><p><span>Handle note activation and release.</span></p></li><li><p><span>Send musical commands to the Audio Engine.</span></p></li></ul><p><span>Example command:</span></p><pre><code><span>{
    type: "noteOn",
    notes: ["C4", "E4", "G4"],
    velocity: 0.8
}</span></code></pre><p><span>When a gesture is released, the controller sends a corresponding </span><code><span>noteOff</span></code><span> command.</span></p><h3><span>Drum Loop Controller</span></h3><p><span>Responsible for recording and playing rhythmic patterns.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Receive detected taps.</span></p></li><li><p><span>Record the timing of each tap.</span></p></li><li><p><span>Create a drum loop based on the configured BPM and loop length.</span></p></li><li><p><span>Manage loop recording and playback.</span></p></li><li><p><span>Send drum events to the Audio Engine.</span></p></li></ul><p><span>Example event:</span></p><pre><code><span>{
    time: 0.5,
    instrument: "kick",
    velocity: 0.8
}</span></code></pre><h3><span>Audio Engine</span></h3><p><span>The shared component responsible for sound generation and playback.</span></p><p><span>Responsibilities:</span></p><ul><li><p><span>Generate synthesizer sounds.</span></p></li><li><p><span>Play drum sounds.</span></p></li><li><p><span>Handle note activation and release.</span></p></li><li><p><span>Control volume.</span></p></li><li><p><span>Schedule audio events accurately.</span></p></li><li><p><span>Provide audio output.</span></p></li></ul><p><span>The Audio Engine receives musical commands from both controllers and does not need to know whether they originated from gestures or microphone input.</span></p><h2><span>3. Data Flow</span></h2><h3><span>Synthesizer Mode</span></h3><ol start="1"><li><p><span>The camera captures the user's hands.</span></p></li><li><p><span>Gesture Recognition detects hand gestures.</span></p></li><li><p><span>The Synth Controller interprets the gestures and generates musical commands.</span></p></li><li><p><span>The Audio Engine receives the commands and plays the corresponding sounds.</span></p></li></ol><h3><span>Drums Mode</span></h3><ol start="1"><li><p><span>The microphone captures the user's tapping.</span></p></li><li><p><span>Audio Input / Tap Detection identifies individual taps.</span></p></li><li><p><span>The Drum Loop Controller records their timing and creates a rhythmic pattern.</span></p></li><li><p><span>The Drum Loop Controller sends drum events to the Audio Engine.</span></p></li><li><p><span>The Audio Engine plays the recorded pattern repeatedly.</span></p></li></ol><h3><span>User Settings</span></h3><p><span>The Frontend sends configuration changes to the corresponding controller.</span></p><p><span>For example, changing BPM updates the drum loop configuration and affects its playback tempo.</span></p><h2><span>4. Project Structure</span></h2><p><span>The proposed source code structure:</span></p><pre><code><span>src/
│
├── index.html
│
├── styles/
│   └── style.css
│
└── js/
    ├── main.js
    ├── ui.js
    │
    ├── gesture-recognition.js
    ├── tap-detection.js
    │
    ├── synth-controller.js
    ├── drum-loop-controller.js
    │
    └── audio-engine.js</span></code></pre>
File | Responsibility
-- | --
main.js | Application initialization and component integration
ui.js | User interface and settings
gesture-recognition.js | Hand gesture recognition
tap-detection.js | Microphone input and tap detection
synth-controller.js | Gesture-to-music conversion
drum-loop-controller.js | Drum loop recording and playback
audio-engine.js | Sound generation and playback

<p><span>The Synth Controller and Drum Loop Controller connect recognition components with the Audio Engine and can be developed collaboratively.</span></p><h2><span>7. Implementation Strategy</span></h2><p><span>The architecture is designed to support incremental development.</span></p><p><span>The first priority is to establish communication between components using clearly defined event and command formats. Individual modules can initially use mock data before being connected to actual camera, microphone, and audio processing implementations.</span></p><p><span>This approach allows the team to work on separate components in parallel and integrate them progressively.</span></p><!--EndFragment-->
</body>
</html>