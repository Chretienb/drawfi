<div align="center">
<img src="https://raw.githubusercontent.com/Chretienb/drawfi/main/assets/drawfi-logo.svg" alt="DrawFi" width="120">
</div>

# DrawFi

A construction-loan management platform. When a bank finances a building project, the money goes out in stages called draws, each one tied to work that has actually been done and inspected. DrawFi handles that whole flow: draw requests, inspections, approvals and the project's progress, in one place instead of spreadsheets and email.

Website: https://drawfi.io

I work on the engineering, alongside the rest of the team.

## Why this repo has no code

DrawFi is a real fintech product that handles lending workflows and sensitive borrower and lender data, so the source stays in a private repository. This page describes what it is and what I worked on, without the code.

## What it is

Construction lending is slow and error-prone because the money, the paperwork and the site inspections live in different places. DrawFi brings them together:

- Lenders and borrowers each see the project from their own side, with access to only what they should.
- Draw requests move through a clear approval flow instead of back-and-forth email.
- Inspections and project progress are tracked against the money being released.

## What I worked on

I work across the stack — the data model, the API and the screens people use. The parts I care most about getting right are the access control, so the right people see the right things and nothing else, and keeping the money flow correct and auditable, because this is a system people make real financial decisions on.

The backend is built in Rust, which was a deliberate choice for a system where correctness and reliability matter more than moving fast and breaking things.

See it at https://drawfi.io.
