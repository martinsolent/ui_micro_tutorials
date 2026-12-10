# UI micro tutorials overview

Four short tasks that introduce user interface design through basic layout. You drag ready-made components onto a phone-sized screen, put them where the brief says and check your work. You don't need to write any code.

| Task | What you make | What you practise | Checks |
| --- | --- | --- | --- |
| [1. Card component](https://martinsolent.github.io/ui_micro_tutorials/card_comp/card-task.html) | An event card | Spacing, padding, alternative text, card behaviour | 12 checks and 3 questions |
| [2. Login screen](https://martinsolent.github.io/ui_micro_tutorials/login_comp/login-task.html) | A sign-in screen | Margins, alignment, order of a form | 11 checks |
| [3. Linking screens](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/link_screen.html) | Three linked screens | Duplicating, linking, previewing | 11 checks |
| [4. Material Design mock-up](https://martinsolent.github.io/ui_micro_tutorials/material_mock_up/mockup-board.html) | Your own screens | Using what you learned with a larger set of components | 6 layout checks |

Do them in this order. The first three give you a set brief. The fourth is open practice.

## How the tool works

All four tasks use Wireboard. The components are on the left, your screen is in the middle, and the task or properties are on the right.

- Drag a component onto the screen, or tap it to add it.
- Select a component to change its text, X, Y, width and height.
- X is the distance from the left edge of the screen and Y is the distance from the top.
- **Snap** keeps things on a 4pt grid. **Margins** shows the 16px side margins.
- Arrow keys move a selected component by 1. Hold Shift to move it by 8.
- Shift-click to select several components, then align them or space them evenly.
- **Undo** (Ctrl+Z, or Cmd+Z on a Mac) reverses a mistake.
- **▶ Preview** lets you try your screen as a user would.

Press the **Check** button as often as you like. Anything not yet right is marked, usually with a note of what it is now.

Your work saves in the browser you are using. To keep a copy or move to another computer, open **Project** and download the project file. The same menu can export your screens as PNG images or as a clickable prototype page.

## Three layout ideas to learn first

**Grid.** Positions and sizes go in steps of 4, so things line up without guesswork.

**Margins.** Leave 16 between the content and each side of the screen. On a screen 360 wide, a full-width component starts at X 16 and is 328 wide.

**Centring.** To centre something, subtract its width from 360 and halve the answer. A logo 120 wide starts at X 120.

## Task 1: card component

Build an event card for a harbour walk, with a picture, text and two buttons, on a screen 360 × 760. You can choose an elevated, filled or outlined card. **Aim for this** shows the finished design.

### Layout

1. Add one card at X 16, width 328.
2. Put the image across the top of the card, edge to edge, 180 to 200 high.
3. Place the headline 16 below the image.
4. Put the subhead directly under the headline, with no gap.
5. Place the supporting text 16 below the subhead.
6. Add two buttons in one row, 16 below the supporting text and 8 apart, with the filled button on the right.
7. Leave 16 to the right of the buttons and below them.

The headline, subhead and supporting text all sit 16 inside the card on both sides.

### Accessibility

- Choose the supporting text style you can read comfortably against the card.
- Write alternative text that describes the picture, for people using a screen reader.
- Give each button its own label that says what it does.

### Interaction

Decide whether the whole card is one target or only the buttons act, then answer the three questions about focus, hover and keyboard use. Test your answer in Preview with the mouse and the Tab, Space and Enter keys. **See the card states** shows rest, hover, focus, pressed, dragged and disabled.

Further reading: [Material 3 card guidance](https://m3.material.io/components/cards/overview).

## Task 2: login screen

Build a sign-in screen, 360 × 760, using ten components. The component list includes a few you don't need, so read the names carefully.

| Order | Component | X | Y | Width × height |
| --- | --- | --- | --- | --- |
| 1 | Status bar | 0 | 0 | 360 × 24 |
| 2 | Small app bar | 0 | 24 | 360 × 64 |
| 3 | Text button: join | 240 | 96 | 104 × 40 |
| 4 | Logo | 120 | 144 | 120 × 120 |
| 5 | Outlined field: email | 16 | 280 | 328 × 56 |
| 6 | Outlined field: password | 16 | 352 | 328 × 56 |
| 7 | Checkbox: remember me | 16 | 416 | 160 × 48 |
| 8 | Text button: forgot | 16 | 464 | 144 × 40 |
| 9 | Filled button: log in | 16 | 520 | 328 × 40 |
| 10 | Text button: sign up | 80 | 576 | 200 × 40 |

Nothing should overlap. In Preview, try the checkbox and the eye icon in the password field.

Think about why the screen runs in this order, and why **Log in** is the only filled button.

## Task 3: linking screens

Make three screens, Home, Information and Contact, each 360 × 640, and link them with buttons.

### Build the Home screen

1. Add the centre app bar at X 0, Y 0 (360 × 64), titled Home.
2. Add a picture directly under it at X 0, Y 64 (360 × 232).
3. Write alternative text for the picture, at least 12 characters long.
4. Stack the Home, Information and Contact buttons at X 84, with Y at 336, 416 and 496.
5. For each button, set **While pressing** to **Show pressed state**.

Do step 5 before you copy the screen, so the copies keep the setting.

### Make the other two screens

1. Use **Duplicate screen** twice.
2. Name the new screens Information and Contact.
3. Change each app bar title to match its screen.
4. Give each screen a different picture and new alternative text.

### Link them

Select a button and drag its blue **+** onto the screen it should open. On each screen, link the two buttons that lead somewhere else. The button for the screen you are already on stays unlinked.

Open Preview and tap through every button, then try again using only Tab and Enter.

Material 3 would normally use a navigation bar to move between three main screens. This task uses buttons so you can practise linking.

## Task 4: Material Design mock-up

Design your own screens, 360 × 800, with Material 3 components. There is no set answer. You can add, duplicate, rename and delete screens, and link them as you did in task 3.

| Group | Components |
| --- | --- |
| Bars and navigation | Status bar, app bars, tabs, navigation bar, search bar |
| Buttons | Filled, tonal, elevated, outlined, text, floating action button, segmented |
| Inputs and controls | Text fields, checkbox, radio button, switch, slider, chips |
| Content | Headline, body text, pictures, cards, list item, divider |
| Feedback | Dialog, bottom sheet, snackbar, progress bar |

A good first go is two screens, a home page and a details page, with a link in each direction. **Load this example** shows one way to do it, and **Undo** brings your own work back.

**Check my mockup** looks at six things:

1. Everything sits inside its screen.
2. Anything that isn't full width keeps a 16 margin at each side.
3. X and Y positions divide by 4.
4. Nothing overlaps, apart from dialogs, sheets, snackbars and floating action buttons.
5. Every picture has alternative text.
6. Every screen can be reached from Home.

The checks cover layout and links only. Ask someone else to try your preview to find out whether it makes sense to them.

Photos used in tasks 3 and 4 are by Olav Tvedt, Dhiva Krishna and Joey Banks on Unsplash.
