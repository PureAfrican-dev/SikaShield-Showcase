# SikaShield

**Your Identity. Your Security. Your Control.**

*SikaShield | Gold Coast Digital Shield — independent project by Albert D. Timpo*

**[Try the live concept demo](https://pureafrican-dev.github.io/SikaShield-Showcase/)**

**Status:** Active prototype development. This repository is a public product and architecture overview with an independent interactive concept demonstration; the working implementation remains private.

## The problem

Individuals increasingly rely on a mixture of online accounts, devices, cloud services and personal data. After credential compromise or a service breach, it may be difficult to understand what protections are already in place, what is missing, and which action to take first. Enterprise-grade security concepts can feel inaccessible without an administrator or a technical background.

## Product vision

SikaShield translates practical identity security and Zero Trust principles into approachable, guided steps for individuals. The goal is to help a person understand their security posture, prioritize meaningful improvements, and maintain control of their own digital identity.

It is designed as a complementary guidance platform, not a replacement for existing identity providers, endpoint security, password managers or professional incident response.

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

This deliberately simplified demonstration was created for the portfolio and is separate from the private working implementation, its real assessment logic and infrastructure. It is not production software.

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

## Why I am building it

My background is in hybrid Microsoft infrastructure, cloud administration and identity security. SikaShield brings that experience into a consumer-focused software project while expanding my knowledge of frontend engineering, serverless backends, architecture, automated testing and secure development practices.

## About this public showcase

This repository contains product documentation and a simplified standalone demonstration built only for the public portfolio. No proprietary application source, private assessment rules, account information, tenant identifiers, API secrets, production deployment configurations, production credentials or private repository links are included. It is not a production release or a guarantee of cybersecurity protection.

[Albert D. Timpo — GitHub](https://github.com/PureAfrican-dev) | [LinkedIn](https://www.linkedin.com/in/alberttimpo/)
