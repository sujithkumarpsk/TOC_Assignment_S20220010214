# Theory of Computation Simulator

A web-based interactive simulator for Theory of Computation concepts, designed to help visualize state machines, tape execution, transitions, and decidability.

## Features

- Browser-based DFA/NFA / Turing-style simulation interface
- Interactive tabs for machine setup and custom rule creation
- Step-by-step execution and auto-run mode
- Infinite tape visualization with scrollable tape view
- Live machine status, head position, and active symbol display
- Built-in example machines and support for custom inputs
- Responsive, modern UI with a clear academic layout

## Project Structure

- `index.html` — main application layout and UI structure
- `style.css` — visual styling, layout, and responsive design
- `script.js` — JavaScript simulation logic and UI behavior

## How to Run

### Option 1: Open directly
1. Open `index.html` in your web browser.
2. The app will load and run immediately.

### Option 2: Run a local server (recommended)
From the project folder, run:

```powershell
python -m http.server 8000
```

Then open this URL in your browser:

```
http://localhost:8000/index.html
```

## How to Use

1. Select a machine or custom mode.
2. Enter an input string in the input field.
3. Click **Load Machine**.
4. Use **Step →** for manual execution or **Run ▶** to run automatically.
5. Watch the tape and state updates in the Status panel.

## Example Inputs

- Unary addition: `aaaBaa`
- Unary multiplication: `aaBaaa`
- Balanced language: `aabbcc`

## Notes

- `script.js` is browser-side code and must be run in a browser environment.
- Do not run `script.js` directly with Node.js because it uses DOM APIs like `document`.

## Contact

For questions or updates, use your GitHub repository or local project files.
