# SecMentor

**A beginner-first cybersecurity learning platform with guided, isolated practice labs and an AI tutor that teaches without giving away the answer.**

> **Project status: planning / initial scaffold.** This repository does not yet contain a runnable app, lab environment, or AI tutor. The roadmap below describes proposed work, not shipped features.

SecMentor is intended for learners who want to understand the fundamentals before tackling advanced CTF environments. The goal is to pair short, zero-setup exercises with explanations of the commands and concepts a learner encounters, while keeping all practice inside controlled environments.

## Goals

- Teach foundational Linux, networking, web, and security concepts in small, achievable steps.
- Make labs reproducible and isolated so learners do not need to configure a vulnerable machine themselves.
- Explain commands and observations in context; offer progressive hints rather than immediately revealing solutions.
- Be accessible to beginners, with clear instructions, defined learning objectives, and useful error messages.

## Non-goals and safety boundaries

- No scanning, exploitation, or testing of third-party systems.
- No labs that require public targets, real credentials, or access to a learner's host filesystem.
- No claim that AI-generated explanations are authoritative; learners should be able to inspect the lab state and verify results.

Initial labs should use intentionally vulnerable, local-only targets with explicit resource limits and resettable state. The isolation model must be reviewed and tested before labs are exposed to users.

## Proposed architecture

These are planned choices, not implemented components:

- **Frontend:** React and TypeScript for the learning interface.
- **API:** Python with FastAPI for lesson, session, and tutor endpoints.
- **Lab runtime:** Docker-based, short-lived containers with restricted networking and resource limits.
- **Tutor:** a provider-agnostic interface that can explain lesson-specific commands and observations, with hint levels designed to avoid spoiling exercises.

The first implementation should prove one complete learning path end to end before expanding the lesson catalog or adding orchestration complexity.

## Roadmap

The GitHub Projects board is not configured yet. Until then, this table reflects the current GitHub issue statuses; each issue describes planned work, not a shipped feature.

| Stage | Deliverable | Tracking issue | Status |
| --- | --- | --- | --- |
| 1. Scope | Define the first learner journey, lesson topic, and measurable MVP acceptance criteria. | [#1](https://github.com/hayderaa/SecMentor/issues/1) | Todo |
| 2. Safety | Specify and verify isolation, resource limits, reset, and cleanup requirements for lab execution. | [#2](https://github.com/hayderaa/SecMentor/issues/2) | Todo |
| 3. Foundation | Build the minimal React + TypeScript frontend and FastAPI service with documented local setup and checks. | [#3](https://github.com/hayderaa/SecMentor/issues/3) | Todo |
| 4. First lab | Implement one resettable, local-only exercise with automated behavior and isolation checks. | [#4](https://github.com/hayderaa/SecMentor/issues/4) | Backlog |
| 5. Tutor | Prototype lesson-grounded progressive hints and test for correctness, spoiler avoidance, and safety. | [#5](https://github.com/hayderaa/SecMentor/issues/5) | Backlog |

## Development status

There is no local development setup yet because application code has not been added. Setup instructions will be published with the first runnable milestone. Until then, please treat this repository as an early project plan and use issues to discuss scope and contribute ideas.

## Contributing

Contributions and constructive feedback are welcome. Please open an issue before starting substantial work so the scope and safety assumptions can be discussed. Do not submit instructions or code for testing against systems you do not own or have explicit authorization to assess.

## License

SecMentor is licensed under the [MIT License](LICENSE).
