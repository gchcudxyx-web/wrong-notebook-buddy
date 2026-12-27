# Wrong-Notebook Buddy

Learn from the mistake, not the answer. A ForgeHacks December 2026 entry (AI + Education track).

![Screenshot of Wrong-Notebook Buddy main interface with the discount sample problem, wrong answer $96 and correct answer $100](screenshot.png)

## Try it
- Demo: https://gchcudxyx-web.github.io/wrong-notebook-buddy/
- No login needed. No account, no API key.
- Try this sample: "A jacket costs $80 after a 20% discount. What was the original price?" Wrong answer: $96. Correct: $100.

## What it does
Students enter a problem and their wrong answer. Wrong-Notebook Buddy asks three guided Socratic questions before revealing anything, then diagnoses the error pattern (concept gap, calculation slip, misreading, wrong formula, rushing) and saves it to a local notebook that surfaces the student's most frequent pattern.

## How to run
Open `index.html` in any browser, or use the demo link above. No build step, no account, no API key. All data stays in browser localStorage; no student data leaves the device.

## How it was built — and why
A single self-contained HTML/CSS/JS page: sample problems with hand-written Socratic prompts, rule-based question templates for custom problems (percentages, fractions, averages), and localStorage for the notebook. Demo prompts are guided templates, not a live model call — stated honestly in the submission.

That restraint is deliberate: zero accounts, no student data leaves the device, and it runs offline in a classroom. Privacy and reachability first; a server-side model comes next, with keys never in the browser.

## What's next
Photo/OCR input, a server-side model for open-ended subjects (keys never in the browser), spaced review of saved patterns, and a teacher view of class-wide error patterns.
