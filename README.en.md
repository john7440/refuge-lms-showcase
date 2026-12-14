# Refuge LMS

[Français](README.md) · **English**

Refuge LMS brings training, learning progress and portfolios together. People can build personal learning paths, train with a cohort, organise sessions for an organisation and choose which work to share.

This repository showcases the application through screenshots. The source code is private.

[Follow a training example](https://github.com/john7440/refuge-lms-showcase/wiki/Launching-a-training-course) · [Browse the screenshot gallery](docs/Gallery.en.md) · [Read the English wiki](https://github.com/john7440/refuge-lms-showcase/wiki/English)

![Refuge LMS homepage and public navigation](captures/en/01-home.png)

## Four ways to use Refuge LMS

| Area | What it supports |
| --- | --- |
| **Learn** | Organise personal paths, track goals and skills, and find session activities and personal work |
| **Teach** | Design versioned learning paths, run sessions and schedule activities. Track attendance, assessments, feedback and follow-up booklets |
| **Organise** | Manage organisation members and teams, delegate session responsibilities and follow activity from a dedicated workspace |
| **Share** | Document projects, link them to skills, publish a selection in a portfolio or explore public projects |

## From a learning path to a project

The personal workspace lets learners plan several paths and track their progress without enrolling in a training course.

![Three illustrated personal learning paths and their progress](captures/en/03-learning-paths.png)

When a project is ready to share, it can join a portfolio. Projects that the author does not want to publish remain separate.

![Camille’s public demo portfolio featuring Workshop Atlas](captures/en/04-portfolio.png)

[See the dashboard, session calendar and other English screenshots](docs/Gallery.en.md) · [More examples in French](docs/Galerie.md)

## Under the hood

Angular and TypeScript power the frontend. The backend uses Django and Django REST Framework with PostgreSQL. Refuge LMS uses a modular monolith; the web application and background jobs can run in separate processes.

The [English architecture wiki](https://github.com/john7440/refuge-lms-showcase/wiki/English) explains versioned paths and sessions, permissions, publishing and validation.

Screenshots show the real interface with demonstration data. They do not provide access to a public instance or to the source code.
