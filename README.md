# Wrong-Notebook Buddy

A wrong answer is not a dead end; it is data. Wrong-Notebook Buddy turns the moment of being wrong into the lesson.

Students enter a problem and their wrong answer. The app asks three guided Socratic questions before revealing anything, then diagnoses the error pattern (concept gap, calculation slip, misreading, wrong formula, rushing) and saves it to a local notebook that surfaces the student's most frequent pattern.

## Run it

Open `index.html` in any browser. No build step, no account, no API key. Notebook data stays in the browser's localStorage; no student data leaves the device.

## How it was built

A single self-contained HTML/CSS/JS page: sample problems with hand-written Socratic prompts, rule-based question templates for custom problems (percentages, fractions, averages), and localStorage for the notebook. Demo prompts are guided templates, not a live model call.

## What's next

Photo/OCR input, a server-side model for open-ended subjects (keys never in the browser), spaced review of saved patterns, and a teacher view of class-wide error patterns.

Built for ForgeHacks (AI + Education track).
