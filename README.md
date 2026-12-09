<div align="center">

# R-IIT Bharat Mentors

**Personalized JEE and NEET coaching, practice and feedback in one place.**

<img alt="React" src="https://img.shields.io/badge/React-193b36">
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-44685a">
<img alt="Supabase" src="https://img.shields.io/badge/Supabase-294f41">

[Live website](https://riit-bharat-mentors-uu3f.onrender.com/) · [Student studio](https://riit-bharat-mentors-uu3f.onrender.com/learn) · [Deployment and setup guide](https://github.com/sahithya9550/coaching-platform/tree/riit-bharat-launch)

</div>

![R-IIT Bharat Mentors homepage with coaching actions and the student studio in navigation](docs/demo.webp)

## Explore the platform

| Workflow | Where to start |
| --- | --- |
| Coaching | Compare JEE, NEET and Foundation programs, then request an introductory lesson. |
| Study planning | Open the Study Guide from the homepage for a plan based on subject and time. |
| Timed practice | Open the student studio to take a test and review marks and topic-level results. |

## Architecture

```mermaid
flowchart TD
    A["React website and student studio"] --> B["Node.js application"]
    B --> C["Sessions, tests, scoring, and bookings"]
    C --> D["SQLite for local development"]
    C --> E["Supabase for hosted storage"]
```

## Quick start

The live deployment uses the `riit-bharat-launch` branch. From a clone of this repository with Node.js 22.13 or later, run:

```bash
git switch riit-bharat-launch
npm ci
npm run setup
npm run build
npm start
```

The [deployment branch README](https://github.com/sahithya9550/coaching-platform/tree/riit-bharat-launch) covers configuration, tests, question imports, bookings, and deployment.
