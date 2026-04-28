# Passing_Values

https://rhoded-uwp.github.io/Passing_Values/

# Globals vs. Parameters — Interactive Exercise

A single-file static website for **CS1430 (Intro to Computer Science)** at the university level. Students rewrite three Python programs, replacing global variables with parameter-and-return patterns. Their code is executed in the browser via Pyodide; both the runtime output and a static AST check are used to grade correctness.

Live demo: deploy [index.html](index.html) to GitHub Pages (instructions below).

---

## Full disclosure: how this was built

This activity was designed and built collaboratively with [Claude](https://www.anthropic.com/claude) (Anthropic's AI assistant), running inside Claude Code. The goal of this section is transparency about which decisions came from the human instructor and which were AI-generated.

### The instructor's one-paragraph brief

> A single HTML file as a static website on GitHub that reviews global variables versus passing variables in and out of functions. Show a 5–10 line program that uses a global variable, then ask the student to rewrite it to pass values instead. Three different problems. Pressing RUN should grade the rewrite — if correct, advance to the next problem; if wrong, highlight the errors.

### Clarifying questions Claude asked before writing any code

Rather than guessing at gaps in the brief, Claude asked seven questions up-front. The instructor's answers are what made the activity concrete enough to build in a single pass — they're the load-bearing decisions of the project.

| # | Question | Instructor's answer |
|---|---|---|
| 1 | Which language? | **Python** (CS1430 is a Python intro course) |
| 2 | How should "RUN" judge correctness? | **Both** — code must run with correct output **and** must not use globals |
| 3 | What does "highlight the errors" mean? | **Red marker** next to lines that use a global or are otherwise wrong |
| 4 | Audience level and tone? | **University intro CS**; many students are into video games — use variables like `score`, `health`, `cash`, `lives_remaining` |
| 5 | Should the three problems be progressive? | **Yes** |
| 6 | What happens at the end? | **Victory screen** |
| 7 | Any UI preferences? | **Tabbed approach**; tabs shadowed/locked until the previous one is solved; final tab clickable only after all challenges complete |

### Design decisions that flowed from those answers

- **Three progressive problems**, each adding one dimension of difficulty:
  1. **Read a global** — `score` is read inside `show_score`. Fix: add a parameter.
  2. **Read and write a global** — `health` is mutated via `global health` inside `take_damage`. Fix: take it as a parameter, return the new value, reassign at each call site.
  3. **Two globals at once** — `cash` and `lives_remaining` are both mutated in `buy_extra_life`. Fix: pass both, return a tuple, unpack at the call site.
- **Game-themed variable names** throughout, per the audience note.
- **Locked-tab gating.** Tabs after the active one are dimmed and not clickable until the prior problem passes. The Victory tab unlocks only after all three.
- **Module-level state is allowed.** The lesson is *"functions shouldn't reach outside their scope,"* not *"never assign at the top of a file."* This is called out in the instructions and is enforced by the static check, which only flags free-variable reads **inside** function bodies — not module-level assignments.

---

## Technical approach

### Python in the browser: Pyodide

[Pyodide](https://pyodide.org) is CPython compiled to WebAssembly. It runs entirely client-side — no server, no backend. Trade-off: the first page load fetches ~10 MB and takes 5–10 seconds; after that, code executions are near-instant. The RUN buttons stay disabled with a *"Loading Python runtime…"* banner until Pyodide is ready.

### Grading: two checks must both pass

1. **Static AST check.** The student's source is parsed with Python's `ast` module. For each function definition the checker:
   - Flags any `global` statement.
   - Collects locally-bound names (parameters, assignments, loop variables, `with` targets, imports, nested defs).
   - Walks the function body looking for `Name` nodes in `Load` context. If a name isn't local, isn't a Python builtin, and **is** a module-level name, it's flagged as a global being read inside the function.
   - Each issue carries a line number and a specific message — e.g., *"'health' is a global being read inside function 'take_damage'. Pass it in as a parameter."*
2. **Output match.** The student's code is `exec`'d with stdout redirected to a `StringIO`. Captured output, stripped of trailing whitespace, must match the expected output for that problem exactly.

A submission passes only if **both** succeed: zero static issues, no runtime exception, exact output match.

### Why both, and not just one?

- **Output match alone** would let students keep using globals if their printed output happened to match. The lesson would be lost.
- **Static check alone** would let students write a function that touches no globals but doesn't compute the right answer. False confidence.
- **Together**, they enforce both the technique and the correctness.

### Failure UI

When a submission fails, the result panel shows:
- A bulleted list of issues with line numbers and specific guidance.
- The student's code, echoed line-by-line, with a red `✗` next to any line carrying an issue.
- If the code ran but produced wrong output, a side-by-side diff of *your output* vs. *expected*.
- If the code crashed, the exception name and message.

---

## File layout

Deliberately simple:

```
index.html     # everything: HTML, CSS, JavaScript, and embedded Python helpers
README.md      # this file
```

No build step. No bundler. No dependencies installed locally. The one external dependency is the Pyodide CDN (`cdn.jsdelivr.net/pyodide`), loaded at runtime.

---

## Deploying to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Source:** *Deploy from a branch* → branch `main`, folder `/` (root) → **Save**.
3. Wait ~30 seconds, then visit `https://<your-username>.github.io/<repo-name>/`.

That's it. No CI, no Actions, no build.

---

## Limitations

- **First load is slow.** Pyodide is ~10 MB. Subsequent visits are cached by the browser.
- **No progress persistence.** Refreshing the page resets state. Adding `localStorage` for solved-state would be a small change if you want it.
- **The static check is heuristic.** It catches the patterns this activity targets, but a determined student could find edge cases (e.g., `globals()['score']`). For a self-paced practice tool aimed at intro students this is fine; for a high-stakes graded assessment, treat accordingly.
- **Output matching is exact** (after stripping trailing whitespace). Intentional — it teaches students to read specs carefully — but worth knowing.
- **No multi-user / LMS integration.** This is a practice tool, not a gradebook.

---

## What was AI-generated vs. human-decided

| | |
|---|---|
| **Human (instructor)** | Pedagogical intent · language choice · audience framing · tab-gating mechanic · game-themed variables · criteria for "correct" · final acceptance |
| **AI (Claude)** | Clarifying questions · specific problem text · AST analyzer · UI structure and CSS · Pyodide integration · line-by-line error rendering · this README |

The collaboration was iterative: the instructor's seven answers were load-bearing; everything downstream followed from them. The instructor reviewed the questions before answering and reviewed the generated code before accepting it.

---

## License

Use freely for educational purposes. Attribution appreciated but not required.
