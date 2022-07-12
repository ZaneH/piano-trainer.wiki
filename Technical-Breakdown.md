### What is this?

If you're thinking about contributing to the project, start here. I'll break down the parts.

### The React Frontend

All of the logic is done within React. Piano Trainer is heavily reliant on [react-piano](https://github.com/kevinsqi/react-piano/blob/master/src/MidiNumbers.js) which has helpful functions within `MidiNumbers.js`.

Everything starts in `./src/App.tsx` where we return all of the UI contents:
- KVProvider: Key-value Provider. This is responsible for storing settings persistently and managing the setting states
- SidebarProvider: Simple wrapper to give the entire app access to the sidebar overlay
- TrainerProvider: Contains information about what's being practiced. Also handles logic for incrementing notes
- ScreenManager: Simple wrapper to switch between "pages"
