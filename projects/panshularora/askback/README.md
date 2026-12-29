<!-- Don't delete it -->
<div name="readme-top"></div>

<div align="center">
  <img alt="AOSSIE" src="brand/aossie-logo.svg" width="150">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img alt="AskBack" src="brand/logo.svg" width="120">
</div>

---

<div align="center">
<h1>AskBack</h1>
<p><b>You ask for a review. It asks you back.</b></p>
</div>

When a contributor opens a pull request (PR), AskBack asks them 3 short questions about their own change. The maintainer then sees what the author knows well and what is worth asking about.

It never blocks a PR, and using AI to write code is fine. AskBack only looks at whether you know what you are submitting.

> [!IMPORTANT]
> **Work in progress.** There is no code in this folder yet, only this plan and pictures of a working demo. The bot itself is about half built. The [roadmap](#-roadmap) shows what is done and what is missing.

---

## 📱 App Screenshots

<table>
  <tr>
    <td width="50%"><b>1. Two questions about the idea</b></td>
    <td width="50%"><b>2. One question about your code</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/1-idea-question.png" alt="A question about the design of a pull request, with four answers, a time bar and a Not sure button"></td>
    <td><img src="screenshots/2-code-question.png" alt="Eight lines of code and the question which line refuses a key file that is too short or too long"></td>
  </tr>
  <tr>
    <td><b>3. What the maintainer sees</b></td>
    <td><b>If you leave the page, the question is gone</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/3-maintainer-card.png" alt="A card that says 2 of 3 right in 23 seconds, stayed on the page, and which question is worth asking about"></td>
    <td><img src="screenshots/4-left-the-page.png" alt="The question is hidden, and a note says that a different one will come"></td>
  </tr>
</table>

The pictures show an example run of the demo, about a real PR ([OpenVerifiableLLM#376](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/376)). These questions were written with Claude and checked against the code, because the bot's own question writer is not finished.

---

## 💡 Why

- **AI makes it easy to open a PR without understanding it.** The maintainer loses time, and the contributor learns little.
- **Working code doesn't prove understanding.** In a [study with engineering students](https://arxiv.org/abs/2306.16267), 27% failed at least one simple question about their own working program.
- **AOSSIE already asks for it.** Its [rules on using AI](https://github.com/AOSSIE-Org/Info/blob/main/CONTRIBUTING.md#using-ai) say that contributors must understand and run what they submit. AskBack helps with the first part.

It adds something that the other checks on a PR don't cover:

| Tool | What it looks at |
|---|---|
| [CodeRabbit](https://www.coderabbit.ai/) | The code |
| [Anti Slop](https://github.com/peakoss/anti-slop) | The form of the PR, such as its size, title and description |
| **AskBack** | Whether the author knows their own change |

---

## 🚀 Features

These work in the demo today:

- **Questions about your own change.** Two are about the idea and one is about a few lines of your code. You just tap an answer.
- **"Not sure" is always fine.** After each question you see the right answer and a short reason, so you learn something either way.
- **A card for the maintainer.** It shows how many answers were right, how long they took and what is worth asking about.

The finished bot will never:

- block or close a PR;
- judge anyone for using AI, or say that someone cheated;
- ask for a camera or an installation;
- show a score in public.

---

## 🔒 What stops people from pasting the questions into an AI?

Nothing stops it completely, because no web page can block a second phone. The aim is to make cheating more work than reading your own PR. The demo tries to do that without getting in the way of honest people:

| What the demo does | What that makes harder |
|---|---|
| The question disappears when you leave the page, and a different one waits for you. The third time, the try ends. | Asking an AI in another tab |
| The text is drawn as a picture. | Copying it, or letting an AI read the page |
| The wrong answers are sensible designs that the PR did not choose. | Guessing without knowing the change |
| You get 20 to 30 seconds per question. Reading the code before it is not timed. | Long chats with an AI |
| The card mentions taps that look automatic. | Letting an AI agent click for you |

**What still gets through.** Here is how a small open model (`qwen3.5:4b`) did when it tried to answer the demo's questions. The first two rows are 7 idea questions, asked 4 times each:

| What the AI was given | Right answers |
|---|---|
| Only the question and its 4 answers | 10 of 28 (pure luck gives 7) |
| The same, plus the description of the PR | 25 of 28 |
| A picture of the screen with a code question | 11 of 15 |

So a photo from a second device works, and so does an AI that has already read the PR. A bigger model would do even better. That is why the card only shows facts and never gives a verdict. [Step 3 of the roadmap](#3-find-out-if-it-works) tests whether this is enough.

---

## 🔄 User Flow

This is how the finished bot will work.

**You open a PR**

1. AskBack leaves one comment with a link. It only asks newcomers. Members of the project, bots, drafts and people who already have 3 merged PRs there are skipped.
2. You sign in with GitHub, which asks for no permissions, and answer the 3 questions.
3. If it didn't go well, you can try once more with new questions.
4. If the page doesn't work for you, you ask for a short live chat instead.

**You maintain a project**

1. The PR shows whether the questions were answered, without a score.
2. You open the card if you want the details. Only you and the author can see it.
3. You can skip the check for anyone by adding a label.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    PR["New PR"] --> J["GitHub Actions job<br>a small open model<br>writes the questions"]
    J -- "one comment<br>with a link" --> PR
    J -- "questions and<br>right answers" --> S["Small server<br>keeps the answers<br>and the clock"]
    S -- "one question at a<br>time, as a picture" --> P["Page<br>the contributor<br>answers"]
    P -- "taps" --> S
    S --> C["Card<br>for the maintainer"]
```

- **Why is there a server?** AOSSIE prefers projects without one. But if the right answers were in the page, anyone could read them there. So a small server keeps them, and the heavy work happens in GitHub Actions.
- **Which AI writes the questions?** A small open model, so there is no API key to pay for and no code goes to an AI company. On a laptop, without using its graphics card, it took 11 to 27 seconds per question. It still writes some bad questions, so for now a person has to approve them.
- **How will it start?** Since December 2026, GitHub [blocks the `pull_request_target` event](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/) by default in public repos. The plan is one scheduled job for the whole organization instead of a workflow in every repo. This is not tested yet.
- **Is it safe?** The job reads the change as text and never runs the PR's code.
- **What is stored?** Your GitHub name, the PR, the questions and your answers. They are deleted after 90 days, or earlier if you delete them yourself.

---

## 💻 Tech Stack

| Part | Choice |
|---|---|
| Job | Python 3.11 or newer, without any packages, on GitHub Actions |
| Questions | A small open model with [Ollama](https://github.com/ollama/ollama). The final model is not chosen yet |
| Server | FastAPI, with SQLite for storage and Pillow for the pictures |
| Page | Plain HTML, CSS and JavaScript |

---

## 🧭 Roadmap

The steps are in order. There are no dates yet.

### 1. Idea and demo ✅

- [x] Share the idea on Discord and collect the first feedback
- [x] Rule out cameras, locked browsers and text that is hard to read
- [x] Build a demo with 3 readable questions about a real PR
- [x] Try to beat the demo with a small AI model

### 2. Build the bot 🚧

**Done when** a test PR goes from opened to a finished card without any help.

- [x] The rules of a check: order, clock, leaving the page, second try
- [x] Choosing who gets asked
- [x] Storage and GitHub sign-in
- [x] The job that sends the questions and leaves the comment
- [ ] The question writer, which turns any change into 3 checked questions (started, Python first)
- [ ] The web pages: the check, the card, privacy and "delete my data"
- [ ] Proof that questions really come from the project's own job
- [ ] The scheduled job that notices new PRs
- [ ] The code, its tests and the other missing files in this folder
- [ ] A setup guide and a video of installing and using it

The finished parts pass 150 tests, but only against a pretend GitHub. Nothing has run on the real one yet.

### 3. Find out if it works

**Done when** there is a clear gap between people who know the change and people who don't. If there is no gap, the design has to change.

- [ ] Contributors answer about their own PRs, and about PRs they have never seen, with and without AI
- [ ] Maintainers rate the questions
- [ ] More attacks: a second device, AI side panels and AI agents
- [ ] Tests with a keyboard, a screen reader, a phone and slow internet
- [ ] Measure how long it takes and how many people finish it
- [ ] Publish the results here, good or bad

### 4. Try it in one AOSSIE project

**Done when** its maintainers want to keep it.

- [ ] Find a project that wants to try it
- [ ] Find a home for the server and write down what it costs
- [ ] An easy way to turn it off
- [ ] A security review and an audit by another contributor

### 5. Release

**Done when** any AOSSIE project can turn it on by itself.

- [ ] One setup for the whole organization
- [ ] Questions for JavaScript, TypeScript, Dart and the other languages AOSSIE uses
- [ ] Releases that other organizations can host themselves
- [ ] All of AOSSIE's [project requirements](https://github.com/AOSSIE-Org/Info/blob/main/ProjectRequirements.md)

### Ideas for later

- Fine-tune a small model on questions that maintainers have rated, once there are enough of them.
- Ask the questions on Discord, together with [Gitcord](https://github.com/AOSSIE-Org/Gitcord-GithubDiscordBot).
- An answer history that contributors can see and delete themselves.
- Questions like "what breaks without this line?", with answers proven by the project's own tests in a sandbox.

---

## 🍀 Getting Started

There is nothing to install yet. The code comes to this folder in step 2. Until then, feedback helps the most:

- **Maintainers:** would you open this card before a review? What would annoy you about it?
- **Contributors:** can AskBack use one of your PRs for the test in step 3?
- **Everyone:** how would you beat it?

AskBack has no Discord channel of its own yet, so please write on [AOSSIE's server](https://discord.gg/hjUhu33uAn).

---

## ✅ Project Checklist

What this folder needs before it can be evaluated:

- [x] A README with screenshots
- [ ] The code and its tests
- [ ] A video that shows how to install and use it
- [ ] `CAA.md`, signed
- [ ] `AGENTS.md`
- [ ] `prompts/`, with private data removed
- [ ] `brand/`, which only has a draft logo so far
- [ ] `ProjectStatus.md`

---

## 🤖 How AI was used

The idea and the decisions are by [@panshularora](https://github.com/panshularora). Claude Code helped with the research and suggested parts of the design. The prompts and responses will be added in `prompts/`.

---

## 🙌 Contributing

Ideas and criticism are welcome on [Discord](https://discord.gg/hjUhu33uAn). Please also read AOSSIE's [Contribution Guidelines](https://github.com/AOSSIE-Org/Info/blob/main/CONTRIBUTING.md).

## ✨ Maintainers

[@panshularora](https://github.com/panshularora)

## 📍 License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](https://github.com/AOSSIE-Org/Incubator-Other/blob/main/LICENSE) file for details.
