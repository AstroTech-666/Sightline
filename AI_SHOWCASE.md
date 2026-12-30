# AI Showcase — Building Sightline with JetBrains AI

## Overview

I built Sightline using an AI-assisted development workflow centered around JetBrains Junie, supported by PyCharm, WebStorm, JetBrains Air, and Qodana.

Sightline is a VALORANT companion application that brings together live player intelligence, match analytics, player profiles, crosshair and sensitivity tools, lineup guides, and other utilities. Its scope required coordinating a Python backend, a web application, local game-client integration, and several independent features.

Rather than approaching the entire project as one large coding task, I divided development into smaller, clearly scoped tasks and used AI assistance throughout implementation.

## 1. Junie: AI-assisted implementation

Junie was my primary AI coding agent. I organized the development workflow into six separate implementation tasks, each handled in its own session.

The tasks covered:

1. **Pipeline foundation** — establishing the backend data pipeline and its underlying structure.
2. **Utility analysis** — implementing the supporting analysis and utility functionality.
3. **Movement analytics** — developing the movement-related analytics components.
4. **Data aggregation** — bringing together information from different sources for use throughout the application.
5. **Web application** — implementing the dashboard and its frontend functionality.
6. **Remaining features** — completing additional application functionality and integrating the different components.

I maintained task guidelines and development logs in the repository so that the work could be organized and tracked across sessions.

I also used Git commits to keep changes associated with individual development tasks. This made it easier to review implementation progress and maintain a record of changes.

## 2. How I structured the AI workflow

I treated Junie as an implementation assistant rather than handing it the entire project without direction.

My workflow involved:

- Breaking larger development goals into smaller implementation tasks.
- Providing task-specific instructions and relevant project context.
- Working through implementation in separate Junie sessions.
- Tracking changes through Git commits.
- Reviewing the resulting code and checking how changes fit into the wider application.
- Using IDE inspections and automated quality checks alongside AI-assisted development.

This structure helped me work across different parts of Sightline without treating the codebase as one undifferentiated task.

## 3. PyCharm: Backend inspection

I used PyCharm to inspect the Python backend and identify code-quality issues during development.

Its inspections helped me examine implementation details, including:

- Type aliases and type-related issues.
- Variable shadowing.
- Other code inspection warnings and implementation problems.

I used these findings to review the relevant code and make improvements where needed.

## 4. WebStorm: Frontend inspection

I used WebStorm to inspect the frontend codebase and review the web application's implementation.

Its inspection tools helped me identify frontend issues and maintain consistency across the application.

This was particularly useful because Sightline's interface contains several interconnected features, making frontend organization and code quality important throughout development.

## 5. JetBrains Air: Development environment

I used JetBrains Air to support my AI development workflow.

It provided the environment for provisioning Junie and monitoring its usage and available AI credits while I worked through the implementation tasks.

## 6. Qodana: Automated code quality

I also integrated Qodana into the project's GitHub Actions workflow.

I configured automated quality checks to run when changes were pushed to the `main` branch. This provided an additional way to identify code-quality issues throughout development rather than relying exclusively on manual inspection.

## 7. My role and what I learned

AI assistance made it easier to work across a project with multiple interconnected components, but the development process still required planning, direction, and review.

I was responsible for defining the tasks, organizing the implementation workflow, maintaining project context, reviewing changes, and bringing the different parts of Sightline together.

One of the most useful lessons was that the quality of an AI-assisted workflow depends heavily on how the work is structured. Smaller tasks, clear instructions, tracked changes, and independent code-quality checks made the process more manageable.

For Sightline, I used AI to accelerate implementation while combining it with IDE inspections, Git-based tracking, and automated quality checks to maintain a more structured development process.

---

**Tools used:** JetBrains Junie · PyCharm · WebStorm · JetBrains Air · Qodana · Git · GitHub Actions