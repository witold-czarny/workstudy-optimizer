# WorkStudy Optimizer

**[Open the live application →](https://witold-czarny.github.io/workstudy-optimizer/)**

A browser-based work availability planner for university students balancing classes and employment.

## Features
- Editable weekly timetable with odd/even-week classes.
- Dynamic-programming schedule optimization in 15-minute increments, considering work hours, commuting, minimum work blocks, daily caps, available weekdays and office-day requirements.
- Weekly calendar and two-week capacity comparison.
- What-if analysis: compare three editable weekly targets under identical constraints.
- Independent job-requirement compatibility analysis, including a transparent 0–100 schedule compatibility score (hours and office-day coverage in the weaker week; not a hiring prediction).
- Smart recommendations: independently recalculate alternative work constraints and compare the resulting weekly hours, capacity and fit score.
- Downloadable PDF and CSV availability reports without class names.
- Polish and English interface, local browser storage, no dependencies.

## Run
Open `index.html` in a modern browser or deploy this repository to GitHub Pages.

The app starts with a blank timetable. Users can enter their own classes or load a fully fictional example; no real student data is included. The model conservatively reserves commuting buffers around classes and at the edges of the office availability window. Each workday uses one working mode. It is a planning aid, not a guarantee of employer acceptance or actual commuting times.
