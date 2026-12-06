# Delimma: an interactive comic

A short web comic where the reader makes one decision under time pressure.
Panels are images; you page through them with arrow buttons, and on the
third panel you get **6 seconds** to choose A or B while a ticking sound
plays. Each choice leads to its own ending, and not choosing in time leads
to a third. Each ending offers **Begin** (start again) or **End** (back to
the start page).

**Live:** <https://iam-agyenim.github.io/Comic/index.html>

Made as a team: Liz (team leader), Richmond, Ian and David.
`TODO(you):` name the course, and say which parts you made (art, story,
code, sound).

## How it is built

| File | Role |
|---|---|
| `index.html` | landing page |
| `displayC.html` | the comic: panel image, arrows, choice buttons, five `<audio>` elements |
| `script.js` | page logic: which panel shows, the 6-second choice timer, sounds |
| `style.css` | layout, with `@media` rules for small screens |

All the story logic is in `updateComicPage()` in `script.js`, keyed on the
panel index: panel 2 (the third image) is the choice, panels 5, 8 and 10 are
the endings, and panels 4 and 7 play a door-break sound. The Previous button
is hidden on the choice and ending panels, so you cannot go back and change
your answer.

Uses Tailwind CSS 2.2 and Font Awesome from a CDN.

## Notes

- Browsers block sound until the reader has clicked something, so the
  first audio may not play; the code catches that error and carries on.
- The landing page links to Discord, Instagram, Webtoons and TikTok. The
  Discord link is a public "comicbooks" invite and the Webtoons link is the
  Webtoons home page. `TODO(you):` check whether the Instagram and TikTok
  accounts belong to your team, and remove any link that is not about this
  comic.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
