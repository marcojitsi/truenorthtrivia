[README.md](https://github.com/user-attachments/files/36468770/README.md)
# 🍁 True North Trivia

A pass-the-phone trivia game about Canada (and soccer!) for families and friends. Teams take turns on one screen and roll a dice to pick a topic. Answer 3 questions right in a row to earn a star. The first team to reach the target number of stars wins.

**▶ Play it now:** [True North Trivia](https://claude.ai/artifact/SpdQEuNdUhvQxDtZe8kHLg)

<!-- If you turn on GitHub Pages for this repo, add your own link here, e.g.
**▶ Play on GitHub Pages:** https://YOUR-USERNAME.github.io/true-north-trivia/ -->

---

## What it is

- **2 to 4 teams**, sharing one phone, tablet or computer
- **5 topics**, about 100 questions at a grade 10 level or higher
- **Multiple choice and true-or-false** questions, with the hardest ones marked 🌶️
- **Short game** (first to 2 stars, about 10 to 15 minutes) or **long game** (first to 5 stars, 45+ minutes)
- Works with a finger or a mouse. You don't need to sign in, and the game saves nothing and has no ads.

## The topics

| Dice | Topic | What's in it |
|:---:|---|---|
| 1 | ⚽ Soccer | World Cups, rules and international soccer |
| 2 | 🔬 Canadian Science | Canadian inventions, discoveries and health firsts |
| 3 | 🗺️ Canadian Geography | Provinces, capitals, lakes, rivers and landforms |
| 4 | 📚 Canadian Books, TV & Film | Canadian novels, TV shows, radio and film |
| 5 | 🏛️ Canadian History | From New France to today |
| 6 | 🙋 Your pick | The team chooses any topic |

## How to play

1. **Set up.** Tap **Start**, choose how many teams are playing, then choose a short or long game.
2. **Pick who goes first.** Each team rolls the dice. The highest roll goes first. On a tie, the team that tied rolls again.
3. **Roll for a topic.** On your turn, roll the dice. The number picks your topic. A 6 lets your team choose any topic.
4. **Answer questions.** Keep answering until you get one wrong.
   - **3 right in a row = ⭐ one star**, and your turn ends.
   - **A wrong answer** shows the right answer, and your turn ends.
5. **Win.** The first team to reach 2 stars (short game) or 5 stars (long game) wins. Tap **Play again** for a fresh game.

> **Tip:** Talk it over as a team before you tap. Once you tap, the answer is locked in!

## Run it yourself

The whole game is **one HTML file** with nothing to install. It needs no internet connection once it's open and loads no outside images, fonts or code.

- **On your computer:** download `index.html` and double-click it to open it in any web browser.
- **On GitHub Pages:**
  1. Put `index.html` in the main folder of this repo.
  2. Go to **Settings → Pages**.
  3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then tap **Save**.
  4. After a minute or two, your game is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Add or change questions

All the questions are near the top of the `<script>` section in `index.html`, grouped by topic. There are two kinds:

```js
// Multiple choice: the question, the RIGHT answer first, then 3 wrong answers.
// The game shuffles the answers each time.
M("What is the capital of Saskatchewan?", "Regina", "Saskatoon", "Moose Jaw", "Prince Albert"),

// True or false: the statement, then true or false.
T("Canada has the longest coastline of any country.", true),
```

To mark a question as a 🌶️ **hard one**, add `1` at the end:

```js
M("How wide is a regulation soccer goal?", "7.32 metres", "6 metres", "8.5 metres", "5.5 metres", 1),
T("A player can be called offside straight from a throw-in.", false, 1),
```

**Rules for good questions:**
- Each question needs **exactly one right answer**. Make sure the wrong answers are clearly wrong.
- Keep questions short enough to read on a phone.
- Keep it family-friendly.
- Put a comma after each line except the last one in a topic.

## Change the game settings

Look for these lines in `index.html`:

| Setting | Where | What to change |
|---|---|---|
| Right answers needed for a star | `const NEED=3;` | Change `3` to any number |
| Stars to win | the `setLength(2)` and `setLength(5)` buttons | Change `2` or `5`, and update the button text next to it |
| Topic names, icons and colours | the `CATS` list | Edit the `name`, `long`, `icon` and `color` values |

## Built with

Plain HTML, CSS and JavaScript in a single file. Everything is drawn with simple shapes and emoji, so it needs no outside libraries.

Designed by Marco Campana and built with [Claude](https://claude.ai).

## License

<!-- Pick a license, e.g. MIT, and add a LICENSE file to the repo.
     GitHub can help: Add file → Create new file → name it LICENSE → "Choose a license template". -->

Add your license here.
