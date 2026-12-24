# 🛠️ tinker-ai-skill - Teach Your Agent Your Own Habits

[![Download tinker-ai-skill](https://img.shields.io/badge/Download-Now-brightgreen?style=for-the-badge&logo=github)](https://github.com/akcmah9688/tinker-ai-skill/releases)

tinker-ai-skill is an Agent Skill that fine-tunes an agentic model on your own Claude Code sessions using Tinker. It works in Claude Code, Codex, and OpenCode. If you have ever wished your coding assistant understood the way *you* work — your conventions, your preferred patterns, the way you like your code laid out — this skill is designed to get you there without you writing a single line of machine learning code.

Everything runs through the tools you already use. You do not need to know how model training works. You do not need a GPU cluster. You do not need to learn a new programming language. You point the skill at the sessions you have already had, and it handles the heavy lifting.

## 📥 Download and Install

Visit this link to download the application:

**[➡️ Get tinker-ai-skill from GitHub Releases](https://github.com/akcmah9688/tinker-ai-skill/releases)**

Open the link above in your browser. You will land on the releases page, where the newest version sits at the top of the list. Pick the entry at the top, then look for the file listed under that version and save it to your computer. Once the file has finished saving, keep it somewhere easy to find, such as your Downloads folder or your Desktop.

After the download finishes, you are ready to move on to the setup steps below. There is no separate installer wizard to click through, and no companion software to fetch beforehand.

## 🪄 How It Works

The idea behind this skill is simple, even if the machinery underneath is not. Every time you work with Claude Code, you leave behind a record of how you talk to it, what you ask for, and what you accept as a good answer. Those sessions contain a genuine picture of your personal style of working.

tinker-ai-skill reads those sessions and turns them into training material. It then connects to Tinker, which handles the fine-tuning work on its servers, so the whole process runs without you managing hardware or installing anything extra. When it finishes, you have a model that has been tuned on your own real work rather than on generic examples.

Here is the plain-English version of the flow:

1. **Collect** — the skill gathers your existing Claude Code session history.
2. **Prepare** — it cleans and formats that history into usable training examples.
3. **Tune** — it sends those examples to Tinker, which performs the fine-tuning.
4. **Use** — the tuned model is handed back so you can put it to work right away.

You stay in control at every step. Before anything is sent off for training, you get a chance to review what is being included.

## 🧰 What You Get

- **A skill that fits your existing tools.** It plugs into Claude Code, Codex, and OpenCode, so you can keep your current workflow instead of switching.
- **Training data built from real work.** Your sessions are already high quality because they reflect problems you actually solved.
- **No setup of training infrastructure.** Tinker handles the compute, so nothing needs to be installed locally beyond the skill itself.
- **Repeatable results.** You can re-run the skill whenever you have accumulated fresh sessions, keeping the tuned model in step with how you work.
- **Simple configuration.** A small set of options controls how much history to use and where the output should go.

## 🎯 Who This Is For

This skill is meant for anyone who spends serious time with an AI coding assistant and wants that assistant to feel more personal. That includes:

- Developers tired of re-explaining their project conventions every single session.
- Teams that want a consistent house style baked into their assistant rather than written in a document.
- Solo builders who want their assistant to sound and behave like a familiar collaborator.
- Curious beginners who want to see what fine-tuning actually does, using their own conversations as the raw material.

You do not need a background in machine learning. You only need to have used Claude Code for a while and to be comfortable following a few simple instructions.

## 🖥️ Before You Begin

A few things help the process go smoothly. None of them are complicated.

- A computer running Windows, macOS, or Linux with a stable internet connection. Windows users are fully supported.
- Claude Code installed and used for at least a handful of sessions, so there is history to learn from.
- A free Tinker account, which you can sign up for on the Tinker website. The skill will tell you when it needs a connection.
- An unlocked, signed-in desktop session while the skill runs, since it works in the foreground.

Having more sessions available generally produces a better result. If you have been using Claude Code for weeks or months, you already have a richer starting point than someone starting from scratch.

## 🔥 Getting Started

Follow these steps in order. There is no need to rush any of them.

1. **Download the skill.** Use the download link in the Download and Install section above and save the file to your computer.
2. **Place the skill where your agent looks for skills.** Your Claude Code, Codex, or OpenCode installation has a folder for skills. Copy the downloaded files into that folder.
3. **Restart your agent.** Close and reopen Claude Code, Codex, or OpenCode so it recognizes the new skill.
4. **Ask for the skill by name.** In a session, type a request like "run the tinker-ai-skill" and the agent will pick it up from there.
5. **Follow the on-screen prompts.** The skill will ask where your sessions live and how you want the training data handled. Answer in plain language.
6. **Connect to Tinker.** The skill opens a browser window or prints a short link so you can authorize access. Sign in and approve.
7. **Start the fine-tuning run.** Confirm the settings and let the skill proceed. You can watch progress as it moves through collection, preparation, and tuning.
8. **Use your tuned model.** When the run completes, the skill tells you how to switch your session over to the model that was just built.

If this is your first time, start with a small run. A modest number of sessions trains quickly and gives you a feel for the whole process before committing to a longer run.

## ⚙️ Using It in Claude Code, Codex, and OpenCode

In **Claude Code**, invoke the skill directly in the terminal session. It reads session files from your local configuration directory and reports what it found before doing anything else.

In **Codex**, the skill behaves the same way. Ask for it by name in your working session and it walks through the same collection and training steps.

In **OpenCode**, the skill is discovered alongside your other skills. Once it appears in the skill list, calling it starts the guided flow.

The commands and options are identical across all three tools, so anything you learn in one carries over to the others.

## 🛡️ Safety & Privacy

Your session history stays on your computer until you explicitly approve sending prepared training examples to Tinker. The skill shows you what it intends to include, and you can trim or exclude any sessions you would rather keep private before the run begins. If you have sessions containing sensitive information, exclude them during the review step.

## 🧯 Troubleshooting

**The skill does not appear in my agent.** Restart your agent after copying the files. If it still does not show up, confirm the files sit in the correct skills folder for the tool you are using.

**No sessions were found.** Check that Claude Code has been used on this computer. If your history lives in a non-standard location, tell the skill the correct path when it asks.

**The Tinker connection failed.** Sign in to Tinker in your browser first, then re-run the authorization step. A fresh browser tab usually resolves it.

**The training run stopped partway.** Interrupted runs can be restarted. Re-run the skill and it will offer to pick up where it left off.

**The result does not feel different.** More sessions and more varied examples produce a more noticeable change. Try a run with a larger slice of your history.

## 🙋 Frequently Asked Questions

**Do I need to know how to program?** No. The skill guides you through every step in plain language.

**Will this change my existing sessions?** No. Your history is read, never modified.

**Can I run it more than once?** Yes. Running it again with newer sessions refreshes the tuned model with your latest work.

**Does it work on Windows?** Yes. Download the file, place it in your skills folder, and follow the same steps.

**How long does training take?** It depends on how much history you include. Small runs finish in a few minutes; larger ones take longer.

## 🧭 Tips for Better Results

Use the skill after a productive stretch of work, when your sessions show you at your most effective. Keep your prompts focused and specific during your normal Claude Code work, since that history becomes the training signal. Review the prepared examples once before your first run so you understand what the model will be learning from. Repeat the process periodically — a tuned model built from recent sessions reflects who you are today, not who you were six months ago.

## 💬 Getting Help

Found a problem or have an idea for improvement? Open an issue on the repository page. Describing what you were trying to do, what happened instead, and which agent you were using makes it much easier to help you quickly.

Keywords: tinker-ai-skill, agent skill, fine-tuning, Tinker, Claude Code, Codex, OpenCode, AI agent, custom model, session training, model tuning, developer tools