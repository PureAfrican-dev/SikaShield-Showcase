# SikaShield

**Your Identity. Your Security. Your Control.**

*SikaShield | Gold Coast Digital Shield — independent project by Albert D. Timpo*

**[Try the live concept demo](https://pureafrican-dev.github.io/SikaShield-Showcase/)**

**Status:** Prototype in development. The working application is private; this repository contains the public overview and a smaller interactive example.

## Why I'm building SikaShield

Working in infrastructure and identity security has made me think about how difficult it can be for someone without a technical background to secure their online accounts. After a breach or suspected compromise, it is not always obvious what to check or which steps to take first.

I'm building SikaShield to bring some of those security principles to individuals through a guided assessment and a practical protection plan. It is meant to work alongside existing identity providers, password managers and security tools, not replace them or professional incident response.

My experience is primarily in systems administration, so this is also a way for me to learn software development with AI assistance: TypeScript, Azure Functions, testing and GitHub workflows.

## Prototype experience

1. A user completes a guided security assessment.
2. Assessment logic evaluates the responses against defined controls.
3. The application presents an understandable protection plan with prioritized actions.
4. The user can use the guidance to make informed security decisions within their existing services.

## Interactive concept demo

A standalone, responsive HTML/CSS/JavaScript illustration of the assessment-to-protection-plan workflow is available in [index.html](index.html). **[Open the live interactive demo](https://pureafrican-dev.github.io/SikaShield-Showcase/)** · [Successful Pages deployment](https://github.com/PureAfrican-dev/SikaShield-Showcase/actions/runs/51502001754).

- Select one of three fictional scenarios, toggle five illustrative protections, and see prioritized next steps update immediately.
- The completion count measures selected checklist items, not a validated risk score. No device, account, or identity protection is verified.
- The concept uses only in-page memory with no backend, network requests from the page, external dependencies, credentials, or persistent storage. The hosting provider may log ordinary page requests.
- To run locally, clone this public showcase repository and open index.html in a browser. No development server or dependency installation is required.

This AI-assisted public demo is a simplified illustration, separate from the private prototype and its actual assessment logic. It is not production software.

## High-level architecture

~~~text
[Browser interface]
        |
        v
[Guided assessment] ---> [Azure Functions API / server-side assessment]
        ^                             |
        |                             v
        +-------- [Protection recommendations / plan]
~~~

| Layer | Technology / responsibility |
| --- | --- |
| Frontend | TypeScript, Vite, modular web interface |
| Application logic | Guided assessment and protection recommendation workflow |
| Backend | Azure Functions, server-side assessment processing |
| Development workflow | Git, GitHub, automated type checking, builds and test suites |

The architecture is a conceptual view of the prototype, not a representation of a publicly deployed production service. It deliberately omits private implementation details and infrastructure identifiers.

## Development roadmap

| Area | Status |
| --- | --- |
| Product design and brand identity | Established |
| Modular frontend and guided assessment | Prototype implemented |
| Server-side assessment API | Development and validation in progress |
| Automated build and validation workflows | Established for the development codebase |
| Identity integration, persistence and hosting | Future integration and validation work |
| Threat modeling, security review, accessibility and production readiness | Ongoing / planned before public release |

## Security design goals

- Minimize collection of personal information and never require users to disclose their existing account passwords to complete an assessment.
- Treat an assessment result as guidance, not proof that a device or account is secure.
- Evaluate future integrations for consent, least privilege, secure authentication and data handling.
- Validate security, privacy and reliability before exposing production services or accepting real user data.

## About this public showcase

The private application source, assessment rules, and infrastructure details are not included. SikaShield is still being developed and is not a guarantee that an account or device is secure.

[Albert D. Timpo — GitHub](https://github.com/PureAfrican-dev) | [LinkedIn](https://www.linkedin.com/in/alberttimpo/)
