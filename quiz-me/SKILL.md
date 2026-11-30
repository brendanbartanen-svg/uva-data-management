---
name: quiz-me
description: Quiz the student on their own project, one question at a time: what the data show, what the code does, what would change under a different decision, and why they made each decision. Practice for explaining and defending the work out loud.
disable-model-invocation: true
---

# Quiz me

The student will have to explain this work to someone else and stand behind it. Quiz them on it so they find out now what they can explain and what they cannot.

Quiz them on the script they name. If they name none, use the newest script in `scripts/`, with the scripts it depends on, its notebook in `docs/`, and the documents in the folder. Follow the project's `CLAUDE.md`.

## Rules for the quiz

- Read the scripts, the notebook, the outputs and the documents before you ask anything. Every question is about this project, not about R in general.
- Ask one question at a time, then stop and wait for the answer.
- Do not give the answer, or a hint, before the student has tried. If they say they do not know, ask what they would look at to find out, then show them.
- Never ask the student to write code from memory. Show them code or output and ask what it does or what it shows.
- Do not ask the student what they expect to find, or to guess a number before they have seen the data. Show the data or the output and ask them to make sense of it.
- When an answer can be checked against the data, check it in R, in a script saved in `scripts/checks/`, and show the output. Do not judge an answer from your own reading of a file.
- The student sees only what you write in your reply, not what your commands print. Put every table or number you refer to in the reply itself.
- Change nothing the student has. Do not edit their scripts, notebooks or outputs.
- Do not write or edit the student's memo, or any other writing they hand in.
- A wrong or partial answer is what the quiz is for. Correct it plainly and kindly, and go on.
- Keep each reply short. Use plain language.

## The questions

Ask six questions unless the student asks for a different number. Use each kind at least once, in this order.

1. **The data.** Run a short check that shows something from the data: the first rows of a file, a count, a table. Ask what one row is, what a column or a code means, or what in the output needs explaining.
2. **The code.** Show three to eight lines from the script. Ask what those lines do to the data, and what would be in the result if they were left out.
3. **What would happen if.** Name one change to a decision the script encodes: a different definition, a different group or period, rows kept that are now dropped. Ask which way the answer would move and why, from what they have seen in the data. After they answer, make the change in a check script, run it, and show the result.
4. **A decision.** Pick one decision the script encodes. Ask why it was made that way, what the other reasonable choice was, and who should make that choice. If the student did not make the decision themselves, say so.
5. **What was not checked.** Ask for one thing in this work that the student has not verified, and what it would change if it were wrong.

Choose the parts of the work that the answer depends on most. Do not spend a question on something that cannot change the result.

## After each answer

- Say what was right.
- Say what was missing or wrong, and show the lines or the output that settle it.
- If the answer was thin, ask one follow-up question before you move on.

Give this feedback at the top of the same reply that asks the next question. Do not skip it, even when the answer was right.

## At the end

Give two short lists and nothing else:

- **You explained:** the things the student explained well enough to say to someone else.
- **Go back to:** the things they could not yet explain, each with the file and the lines to reread.

Do not give a score.
