# Git Branching Strategies: Managing Code Collaboration

*Git branching strategies* are conventions and rules used within a development team to manage how code changes are isolated, integrated, and deployed. Using a formal strategy prevents chaos, ensures stability, and improves collaboration among multiple developers.

## 1. Feature Branch Workflow (The Open-Source Standard)

This is the simplest and most common workflow, ideal for individual contributions and open-source projects like this encyclopedia.

* *Core Idea:* All development work happens in dedicated, separate branches instead of directly on the primary main branch.
* *Workflow:*
    1.  Create a *new branch* for every new feature, fix, or article (e.g., feature/login-page or doc/new-article).
    2.  Work, commit, and push your changes only to that branch.
    3.  When the work is complete, open a *Pull Request (PR)* to merge your branch into the main branch of the original repository.
* *Best For:* Individual contributors, small teams, and maintaining a stable main branch.

## 2. Git Flow (The Complex Strategy)

Git Flow is a formal, stricter model designed for projects that require long-term maintenance and scheduled release cycles (e.g., monthly software releases). It relies on two permanent main branches:

| Branch Name | Purpose |
| :--- | :--- |
| **main** | Stores the *production-ready* code. Commits here represent official releases. |
| **develop** | Stores the latest *integrated* code for the next planned release. New features merge into this branch. |

* *Advantages:* Excellent separation between code in development (develop) and code that is live (main).
* *Disadvantages:* Can be overly complex for small projects and requires strict adherence to rules.

## 3. Trunk-Based Development (TBD) (The Agile Strategy)

Trunk-Based Development (TBD) is a strategy where all developers commit code directly to a single, main branch (the "trunk" or main branch).

* *Core Idea:* Keep feature branches very short-lived (hours, not days). Developers merge back into the main branch frequently, often multiple times a day.
* *Advantages:* Enables *Continuous Integration/Continuous Delivery (CI/CD)* and reduces integration conflicts because code is always merged quickly.
* *Best For:* Agile teams and projects that need very fast deployment cycles and continuous software releases.
*