# Hulkenstein JNU A-Unit Crash Course

A static, single-page course listing site. Same visual language (dark/light "Precision" theme, floating glass nav, animated accordion chapters) as the Arisha Academy site, adapted for this course's own JSON data.

- `index.html` — the whole site (fetches `course.json` at runtime, no build step).
- `course.json` — the course data (chapters, videos, exam links) as exported from the course platform.

Two tabs, read straight from the data: **Course Content** (video lessons, grouped by section then subject) and **Exam** (links out to each paper's test on qztestexam.com).

To update the course, just replace `course.json` — the page renders from it automatically.
