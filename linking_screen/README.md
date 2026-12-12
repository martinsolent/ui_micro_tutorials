# Task 3: linking screens

[Open the task](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/link_screen.html)

[![Watch the narrated walkthrough](walkthrough-poster.jpg)](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/walkthrough.mp4)

[Click through a finished example](https://martinsolent.github.io/ui_micro_tutorials/linking_screen/link_example.html): tap the buttons, or use Tab and Enter, to see how the three screens should connect.

Make three screens, Home, Information and Contact, each 360 × 640, and link them with buttons. Use a desktop or laptop.

![The finished exercise: Home, Information and Contact screens joined by link arrows, with the component panel on the left and the checklist on the right](screenshot.png)

## Why do it

Vibe coding can give you a prototype quickly, but you still need to judge whether the layout is any good. This task covers the basics by hand: where things sit on the screen, how much space goes between them, and where each button takes the user.

## What you practise

- Placing an app bar, a picture and buttons
- Spacing and alignment on a 4pt grid
- Setting a pressed state on a button
- Writing alternative text for images
- Linking screens and testing the journey between them

## Build the Home screen

1. Add the centre app bar at X 0, Y 0 (360 × 64), titled Home.
2. Add a picture directly under it at X 0, Y 64 (360 × 232).
3. Write alternative text for the picture, at least 12 characters long.
4. Stack the Home, Information and Contact buttons at X 84, with Y at 336, 416 and 496.
5. For each button, set **While pressing** to **Show pressed state**.

Do step 5 before you copy the screen, so the copies keep the setting.

## Make the other two screens

1. Use **Duplicate screen** twice.
2. Name the new screens Information and Contact.
3. Change each app bar title to match its screen.
4. Give each screen a different picture and new alternative text.

## Link them

Select a button and drag its blue **+** onto the screen it should open. On each screen, link the two buttons that lead somewhere else. The button for the screen you are already on stays unlinked. To remove a link, set **When clicked, go to** to **No link**.

Open **▶ Preview** and tap through every button, then try again using only Tab and Enter. **Check my screens** marks 11 checks.

Material 3 would normally use a navigation bar to move between three main screens. This task uses buttons so you can practise linking.

## Try it on a phone

1. Go to **Project** and download the prototype page.
2. Rename it and add it to a GitHub repository with GitHub Pages turned on.
3. Open the Pages link on your phone and tap **Full screen**.

On an iPhone, Safari's toolbars stay visible. Use **Share → Add to Home Screen** and open it from the icon to remove them.

## Credits

- Based on the [Linking Screens Figma tutorial](https://martinsolent.github.io/figma/docs/interaction/child_5.html)
- Photos by Olav Tvedt, Dhiva Krishna and Joey Banks on [Unsplash](https://unsplash.com)

[Back to all tutorials](../README.md)
