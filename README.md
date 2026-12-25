# Seoul Storybook ♡

A Pinterest-inspired interactive K-drama storybook built with **HTML, CSS and vanilla JavaScript**. Create a lead character, choose a story world, style an outfit, and make choices that shape each episode.

## Features

- **10 story routes**, with 10 episodes planned in each route.
- Character creator with selectable personality traits.
- **Personality Compass**: a four-question quiz that suggests a story personality and lets you apply it to your character.
- Branching story choices, dialogue moments and episode decisions.
- Outfit Studio with 12 style moods; selections are saved locally.
- Couple gallery and locally bundled character, outfit and scene images.
- Story progress, profile details and other game state saved in the browser with `localStorage`.
- Responsive scrapbook-inspired interface.

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html` to open it in a modern browser.

If your browser restricts local files, run a simple local server from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```text
seoul-storybook/
├── index.html
├── style.css
├── game.css
├── script.js
├── game.js
├── photos.js
├── Images/
│   ├── couples/
│   ├── outfits/
│   └── photos/
└── screenshots/
```

## Screenshots

The `screenshots/` folder contains instructions for adding genuine captures of the homepage, character creator, Personality Compass and a story scene. Add your own screenshots there after opening and testing the project in a browser.

## Notes

- This is a front-end project; it does not require a backend or account.
- Game data is stored in the current browser's local storage. Clearing browser data may clear saved progress.
- Google Fonts are loaded from Google Fonts when an internet connection is available; local fallback fonts are used otherwise.
- Some of the newer story routes reuse portrait images already included in the project. The story routes and characters themselves are distinct.
- Character portraits and selected scene artwork are original AI-generated fictional visuals included with the project; they do not depict real actors or characters.

## Tech stack

HTML5 · CSS3 · Vanilla JavaScript · Browser localStorage
