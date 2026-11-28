# Fishbone Maker

Build a fishbone diagram (also called a cause and effect diagram, or an Ishikawa diagram): name the problem, sort possible causes into groups, and highlight the ones you suspect most.

**Live page:** https://mizsashagunn.github.io/fishbone-maker/

![A fishbone diagram with suspected causes highlighted in blue](screenshot.png)

## What it does

- **Step 1:** name the problem. It becomes the fish's head.
- **Step 2:** brainstorm causes in groups. Rename, add or remove groups (2 to 8). Drag a cause to another group, or use its Move menu with a keyboard or on a phone.
- **Step 3:** press **Suspect** on the causes that matter most. They turn blue, get a number on the diagram, and appear in a numbered list under an action headline like "Test these 3 suspects first: most are in Process".
- Starts from a service-team example, a manufacturing example (the "6 Ms"), or a blank diagram.
- Downloads the diagram as a picture, or as a plain-text outline to paste into notes or an email.
- Includes tips for running a good fishbone session, and points you to the [Control Chart Playground](https://mizsashagunn.github.io/control-chart-playground/) for checking suspects against data.

## How to use it

Open `index.html` in any browser. Nothing to install.

## Design

It follows Cole Nussbaumer Knaflic's "storytelling with data" approach, like the Control Chart Playground: gray for context, blue only for suspected causes, numbered markers that tie the diagram to the list, quiet controls, and a headline that says what to do next. Text meets WCAG AA contrast in light and dark mode, and the colours avoid red/green so they work for colour-blind readers.

## Privacy

Your diagram is saved only in your own browser (local storage), so it's still there when you come back. It is never sent anywhere. The page has no account, cookies, analytics or tracking, loads nothing from other websites, and uses your device's built-in font. **Start over and erase it**, at the bottom of the page, deletes the saved diagram. On a shared computer, erase it when you're done. The page also suggests describing systems rather than naming people, which keeps sessions blame-free and keeps personal details off the diagram.

The live site is hosted on GitHub Pages. GitHub may log visitors' IP addresses for security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Credits

Made by Sasha Gunn. Built with [Claude](https://claude.ai).
Released under the [MIT License](LICENSE).
