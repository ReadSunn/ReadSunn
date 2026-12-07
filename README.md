# Read Sunn

I work a rotation on Alaska's North Slope for an industrial contractor. My title is coater but the group runs lean and everybody wears every hat, so day to day I'm coating, doing carpentry, maintenance, whatever the current jobs call for. Along the way I ended up as the one building the AI tools for our admin, supervisors and safety group, and most of that gets done on my time off at home in Wasilla.

I also co-own a small industrial company, and I built the scanner that goes through new bid listings for us.

I'm self-taught on the software side and almost all of this is built with Claude. I know the work these tools are for from the field side, and I don't call a tool done until the people it's for are using it without me.

## What I've built

- A report builder the office staff use for purchasing reports. They pick filters in the app and get a finished Excel report back.
- Job cost tracking that pulls the actual labor hours for a few hundred jobs out of our time tracking system so they can sit next to the bid.
- A training records workbook for the safety group, plus expiry notices that go out 45, 30 and 15 days ahead. The workbook is in use and the notices are built but not turned on yet.
- A nightly run that files new bids into the right job folders for estimating. Work plan drafting is getting rebuilt.
- The bid scanner, which reads new listings and their spec books and puts together a ranked briefing for my partners and me.
- A personal finance dashboard with 1,076 tests behind it and a read-only connector, so I can ask Claude what I can afford from my phone.
- The system that runs the rest of it, with scheduled briefs, a monthly audit and a set of written skills.

## Where to look

- [field-ai-systems](https://github.com/ReadSunn/field-ai-systems) is the place to start. It covers how each system works, what broke and what I changed.
- [bid-scanner](https://github.com/ReadSunn/bid-scanner) is the scanner's analysis pipeline.
- [claude-skill-library](https://github.com/ReadSunn/claude-skill-library) is a handful of skills I wrote for my own setup.

Most of my repos are private because they either belong to my employer or sit next to my own accounts. I'm glad to walk through any of them on a call.

## Background

- BS, Energy Resource Management and Development, University of Wyoming
- AMPP Basic Coatings Inspector (CIP Level 1)
- Working through CS50P, Harvard's Python course
