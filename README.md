# Actually Portable in PureScript

**Portability is a semantic property, not merely the ability to run on multiple platforms.**

Actually Portable in PureScript (APPS) is a specification-driven portability audit of the PureScript ecosystem, with conformance tests and portable alternatives where needed.

## Motivation

PureScript compiles to JavaScript, allowing programs to run across various JavaScript environments.

However, successful execution across multiple environments does not necessarily imply equivalent behavior.

For example:

- Mathematical functions may return implementation-dependent approximations.
- Asynchronous computations may exhibit different scheduling behavior.
- Text processing may depend on Unicode and locale data.
- External effects may have different semantics across host environments.

Even a function with a pure type is not necessarily portable.

APPS aims to identify, document, and address these differences through explicit semantic contracts.

## Goals

- Establish a precise notion of semantic portability.
- Identify the assumptions under which portability can be guaranteed.
- Audit existing PureScript libraries at the API level.
- Provide evidence-based portability classifications.
- Develop cross-runtime conformance tests.
- Provide portable alternatives where existing implementations are insufficient.

## Non-goals

APPS does not aim to:

- Replace the PureScript standard libraries.
- Implement a new programming language or compiler.
- Guarantee identical performance or resource consumption across runtimes.
- Eliminate all nondeterminism.
- Treat non-portability as an indication of poor software quality.
- Guarantee portability beyond explicitly stated assumptions.

## Target Environments

The initial target environments are:

- Node.js
- Chromium
- Safari on iOS
- Cloudflare Workers

These environments represent desktop browsers, mobile browsers, local and server-side execution, and serverless deployment.

Firefox and other JavaScript runtimes may be included in additional portability assessments.

Non-JavaScript compilation targets are currently outside the scope of this project.

Portability claims must explicitly identify their applicable environments and assumptions. Not every API is expected to be available in every target environment.

## Principles

### Specification First

Portability claims should be grounded in explicit semantic contracts rather than observed behavior alone.

### Evidence Before Classification

Every portability claim should be accompanied by its assumptions, scope, and supporting evidence.

### Reuse Before Reimplementation

Existing libraries should be preferred whenever they satisfy the required contracts.

### Unknown Is a Valid Result

A lack of evidence must not be mistaken for either portability or non-portability.

### Portability Is Not Correctness

Portable behavior is not necessarily correct behavior, and correct behavior is not necessarily portable.

### Portability Is Not Determinism

Nondeterministic computations can be portable if their observable behavior satisfies a common semantic contract.

## Roadmap

- [ ] Define semantic portability and observational equivalence.
- [ ] Establish the trusted computing base.
- [ ] Define the audit methodology and classification criteria.
- [ ] Build an ECMAScript portability catalog.
- [ ] Audit foundational PureScript libraries.
- [ ] Establish a cross-runtime conformance testing infrastructure.
- [ ] Audit application-oriented libraries.
- [ ] Develop portable alternatives where necessary.

## Project Status

APPS is currently in the specification and research phase.

No portability guarantees are established at this stage.

## Contributing

Discussions, counterexamples, specification references, audit contributions, and corrections are welcome.

## License

MIT
