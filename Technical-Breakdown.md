### What is this?

If you're thinking about contributing to the project, read on
### The React Frontend

All of piano logic is done within React. Rust handles our MIDI connections. Piano Trainer is heavily reliant on [react-piano](https://github.com/kevinsqi/react-piano/blob/master/src/MidiNumbers.js) which has helpful functions within `MidiNumbers.js`.

Everything starts in `./src/App.tsx` where we return all of the UI contents. These are the top-level components that store the state data:
- `KVProvider`: Key-value Provider. This is responsible for storing settings persistently and managing the setting states
- `SidebarProvider`: Simple wrapper to give the entire app access to the sidebar overlay
- `TrainerProvider`: Contains information about what's being practiced. Also handles logic for incrementing notes
- `ScreenManager`: Simple wrapper to switch between practice mode and quiz mode

Within that, here are the main components of the UI:
- `Keyboard`: The on-screen keyboard at the bottom. Responsible for playing piano sound and mouse input. Also handles MIDI input
- `TrainerPiano`: The on-screen keyboard at the top. Responsible for highlighting the `activeNotes` to the user
- `Quiz`: The quiz screen. All of the question generation logic is in here for now
    - `QuizOption`: The quiz answer choices
- `SettingsSidebar`: Displays all of the Settings within the sidebar as a `SettingRow`
    - `SettingRow`: Displays either a checkbox or dropdown
- `SidebarProvider`: Simple wrapper to allow any component to open/close the sidebar
- `SoundfontProvider`: Loads a Soundfound and allows for playback
- `TrainerDisplay`: Contains the Scale & Mode dropdowns as well as ping-pong mode, etc.

That's it! To start running the program locally, read the [development guide here](https://github.com/ZaneH/piano-trainer#run-locally).