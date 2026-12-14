# MUSCAL SDK

**The public developer interface for the MUSCAL ecosystem.**

MUSCAL is an extensible, agent-oriented software ecosystem designed to connect applications, tools, knowledge and workflows through explicit interfaces and verifiable interactions. Its broader architecture includes coordinated agents, shared context, cross-device continuity and controlled integration points.

This repository is intended to provide the public, developer-facing SDK layer: the contracts and client-side building blocks that external applications can use without depending on the private MUSCAL implementation.

> **Project status:** This repository is being established as the public SDK home. Until source packages, API references, compatibility guarantees and release artifacts are published and validated here, do not treat this repository as a released or production-ready SDK.

## What is MUSCAL?

MUSCAL is being developed as a modular environment for coordinating software capabilities, agents, data and user workflows. Rather than treating every integration as a one-off connection, the architecture aims to make capabilities discoverable and interactions explicit through stable contracts.

Key architectural themes include:

- **Intent-oriented interaction:** user goals and constraints provide the starting point for organizing work.
- **Composable capabilities:** tools, services and agents are connected through defined interfaces rather than hidden assumptions.
- **Context continuity:** relevant context can be carried across workflows and supported devices.
- **Cross-device interaction:** QR-based pairing and device synchronization are part of the wider product direction.
- **Governed execution:** permissions and policy decisions belong to the trusted MUSCAL environment; a client-provided claim must not itself grant authority.
- **Evidence and accountability:** important operations can be associated with structured records and independently verifiable proof artifacts.

These are architectural goals of the wider MUSCAL ecosystem. This SDK repository does not itself implement or expose the private orchestration and governance infrastructure.

## What this repository is for

The MUSCAL SDK is the public integration boundary for developers who want to build compatible applications, clients or services.

Its intended responsibilities are:

- expose documented public interfaces and data contracts;
- provide supported client libraries and integration utilities;
- define compatibility expectations between SDK versions and MUSCAL services;
- document authentication, connection and error-handling expectations where implemented;
- provide examples and tests for supported public use cases;
- make integration possible without distributing the private MUSCAL Core.

The exact modules, APIs and supported platforms will be documented as they are published and validated in this repository. An API should be considered supported only when it is present in the released source and covered by the corresponding documentation and tests.

## Relationship to the MUSCAL architecture

| Component | Responsibility |
|---|---|
| **MUSCAL Core** | Private runtime, central orchestration, internal governance and policy enforcement, event storage, synchronization services and proprietary implementation. |
| **MUSCAL SDK** | Public developer interfaces, client-side integration components, contracts and documentation. |
| **MUSCAL Proof Verifier** | Independent verification of supported MUSCAL proof and evidence artifacts. |

The SDK is not a copy of MUSCAL Core. It is a deliberately limited public interface to the wider ecosystem.

## Security and trust boundaries

Security-sensitive decisions must be enforced by the trusted service or runtime, not inferred from untrusted client input.

In particular:

- identity and authority must be derived from authenticated principals and server-side policy checks;
- request-body fields or user-controlled role headers must never establish privileges;
- sensitive operations must follow the applicable approval and governance requirements;
- secrets, private runtime internals and enterprise-only implementation details do not belong in this public repository.

The SDK may help clients express requests and handle responses. It does not replace server-side authorization or governance.

## What is deliberately out of scope

This repository does **not** publish or promise access to:

- the private MUSCAL Core implementation or runtime;
- central agent orchestration internals;
- internal governance, policy engines or approval workflows;
- private EventStore or synchronization infrastructure;
- proprietary licensing logic, secrets or enterprise-only modules;
- undocumented internal APIs.

Those boundaries are intentional. The public SDK should remain useful without exposing the implementation that operates the wider platform.

## Development and contribution

At this stage, use the repository contents as the source of truth for what is actually available.

Before relying on an API:

1. confirm that the relevant module exists in the current repository revision;
2. check its documentation and declared compatibility;
3. run the tests and examples associated with that module;
4. verify the version and release artifact you intend to use.

Contributions should preserve the public/private boundary, avoid introducing credentials or private implementation details, and include tests and documentation for new public contracts.

No package installation command or API example is provided here yet because a published package name, release artifact and stable public API surface have not been verified in this repository.

## Related project

- **MUSCAL Proof Verifier** — the separate project intended to validate supported MUSCAL proof artifacts independently of the private Core.

## Status and guarantees

This README describes the role and architectural boundaries of the repository. It is not a claim that every described ecosystem capability is implemented in this SDK, that a package has been released, or that the wider MUSCAL platform has been independently certified.

Implementation status, supported interfaces, release versions and test guarantees must be established by the code, tests and release records published here.
