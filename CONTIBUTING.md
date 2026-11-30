
# Contributing Guidelines

Welcome to the Reconfigurable Attention Accelerator project!

This document defines the guidelines that all team members should follow while contributing to this repository.

## 1. Team Collaboration

- All three team members are contributors to this project.
- Discuss major architecture changes with the team before implementation.
- Keep team members updated about your progress.
- Avoid modifying another member's work without discussion.

## 2. Branch Management

- The `main` branch contains the stable version of the project.
- Do not directly push unfinished code to `main`.
- Create a separate branch for each task.

Branch naming examples:

- `feature/qk-matmul`
- `feature/softmax`
- `feature/input-stationary`
- `feature/weight-stationary`
- `feature/dataflow-controller`
- `test/attention-module`

## 3. Commit Guidelines

Write clear and meaningful commit messages.

Examples:

- `Add initial project documentation`
- `Implement QK matrix multiplication`
- `Add Softmax testbench`
- `Fix dataflow controller`
- `Update architecture documentation`

## 4. Code Guidelines

- Use meaningful module and signal names.
- Keep hardware modules organized.
- Add comments where necessary.
- Follow the agreed coding style.
- Verify your RTL using testbenches before submitting changes.

## 5. Pull Requests

Before merging code into `main`:

1. Push your branch to GitHub.
2. Create a Pull Request.
3. Describe the changes you made.
4. Include relevant simulation or verification results.
5. Ask another team member to review your changes.
6. Merge after approval and successful verification.

## 6. Documentation

- Update documentation whenever the architecture changes.
- Record important design decisions.
- Maintain meeting minutes and project progress.
- Keep simulation and synthesis results organized.

## 7. General Rules

- Never upload passwords, API keys, or private credentials.
- Do not upload unnecessary generated files.
- Do not submit unverified results as final results.
- Respect other team members' contributions.

Let's work together to maintain clean, organized, and reliable project development.

