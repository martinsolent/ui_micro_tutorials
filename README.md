# UI micro tutorials

Short, practical tasks that introduce user interface design through basic layout. You drag ready-made components onto a phone-sized screen, put them where the brief says and check your work. You don't need to write any code.

## The tutorials

| Task | What you make | What you practise | Checks |
| --- | --- | --- | --- |
| [1. Card component](https://martinsolent.github.io/ui_micro_tutorials/card_comp/card-task.html) ([notes](card_comp/README.md)) | An event card | Spacing, padding, alternative text, card behaviour | 12 checks and 3 questions |
| [2. Login screen](https://martinsolent.github.io/ui_micro_tutorials/login_comp/login-task.html) ([notes](login_comp/README.md)) | A sign-in screen | Margins, alignment, order of a form | 11 checks |
| [3. Linking screens](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/link_screen.html) ([notes](linking_screen/README.md), [finished example](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/link_example.html)) | Three linked screens | Duplicating, linking, previewing | 11 checks |
| [4. Material Design mock-up](https://martinsolent.github.io/ui_micro_tutorials/material_mock_up/mockup-board.html) ([notes](material_mock_up/README.md)) | Your own screens | A larger set of components | 6 layout checks |

Do them in this order. The first three give you a set brief. The fourth is open practice. More tutorials will be added over time.

## How the tasks work

All four use [Wireboard](https://github.com/martinsolent/wireboard_app). The components are on the left, your screen is in the middle, and the task or properties are on the right.

- Drag a component onto the screen, or tap it to add it.
- Select a component to change its text, X, Y, width and height. X is measured from the left edge of the screen and Y from the top.
- **Snap** keeps things on a 4pt grid. **Margins** shows the 16px side margins.
- Arrow keys move a selected component by 1. Hold Shift to move it by 8.
- Shift-click to select several components, then align them or space them evenly.
- **Undo** (Ctrl+Z, or Cmd+Z on a Mac) reverses a mistake.
- **▶ Preview** lets you try your screen as a user would.

Press the check button as often as you like. Anything not yet right is marked, often with a note of what it is now.

Your work saves in the browser you are using. To keep a copy or move to another computer, open **Project** and download the project file. The same menu exports your screens as PNG images or as a clickable prototype page.

## Three layout ideas to learn first

Positions and sizes go in steps of 4 (the grid), so things line up without guesswork.

Leave a margin of 16 between the content and each side of the screen. On a screen 360 wide, a full-width component starts at X 16 and is 328 wide.

To centre something, subtract its width from 360 and halve the answer. A logo 120 wide starts at X 120.

## Adding a tutorial

1. Make a new folder for it, with the task as a single HTML file.
2. Add a `README.md` in the folder: what you make, what you practise, the steps and what gets checked.
3. Add a row to the table above.
