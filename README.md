# Hi, I'm Cameron

I like building things and then finding out how well they really work. Most of my projects start with a simple question, like "is my bus running late?" or "how fast can I make this?"

These days that means web apps, AI tools and a bit of C++.

## Projects

### [LateBus ATX](https://github.com/Cam-Torres/latebus-atx) · [see it live](https://latebus-atx.onrender.com)
A live map of which Austin buses are running late, using CapMetro's public data.
- Compares live bus predictions with the official timetable every 15 seconds
- Right 90.3% of the time in a first test of 166 buses
- Writes AI summaries of the worst delays, and rejects any that contain a number not in the data

`Python` `React` `TypeScript` `Postgres`

### [tinyexchange](https://github.com/Cam-Torres/tinyexchange)
A mini stock exchange that matches buy and sell orders. Fake money only.
- Matches 32.9 million orders per second on one core, up from 14.0 million in the first version
- Checked against a slower, simpler version with 100,000 random orders

`C++20` `CMake` `GitHub Actions`

I build with the help of Claude Code. Each project's `docs/DECISIONS.md` explains why it works the way it does.
