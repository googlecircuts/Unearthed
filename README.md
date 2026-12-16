# Unearthed

A Frankenstein trivia dig game for English class. Rarer answers dig you deeper, from the forest floor down to the frozen Arctic.

**Play it:** https://googlecircuts.github.io/Unearthed/

## Editing at school

1. Open this repo on GitHub and press the `.` key. That opens a code editor in the browser.
2. Everything is in `index.html`.
3. Save, then commit using the Source Control tab on the left. The site updates about a minute later.

## Where things are in index.html

| What | Look for |
|---|---|
| Questions and answers | `const P=[` (around line 305) |
| Buried quotes (eggs) | `const E=[` (around line 294) |
| Tier names and points | `const T=[` (around line 276) |
| How far each tier digs | `const DIG=` (around line 511) |
| Relics in the dirt | `const RL=[` |
| Chapter receipts | `const REF=` |

### Adding a question

Each question looks like this:

```js
{q:'Name a place in the novel.',a:[
  [0,'Geneva','geneva'],
  [4,'The Orkney Islands','orkney|orkneys|orkney islands'],
  [5,'Evian','evian']]},
```

- The first number is the tier: `0` Surface (most common) up to `5` Unearthed (rarest). Use `-1` for a **movie myth**, something people think is in the book but is only in the movies (like Igor). It shows "MOVIE MYTH!" and digs 0 m.
- Next comes the name that shows on screen.
- Last come all the ways someone might type it, separated by `|`. Typos and short forms are handled automatically.

There are 16 questions, and every game uses all 16 in a random order.

## Presenter mode

Tap the UNEARTHED title or the DEPTH box 3 times fast, or press the `` ` `` key on a laptop. From there you can jump to any layer, fill in the rarest answer, or play the secret ending.
