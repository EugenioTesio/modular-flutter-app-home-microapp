# Home Micro App Constitution

The **local** constitution of the Home micro app, which composes the user's home screen from what other micro apps offer. It adds to the [global constitution](https://github.com/EugenioTesio/modular-flutter-app-container/blob/main/.specify/memory/constitution.md) (`.specify/memory/constitution.md` in the container repository), and never relaxes it.

**Extends**: global constitution 1.x

Home has no code and no specification yet. Most rules apply what the approved specifications decided to Home's role. The ones marked **Proposed** were drafted with this file, and no specification covers them yet. Merging this file accepts them.

## Core Principles

### I. Compose, Don't Own

- Home owns the layout and the order of the home screen. It MUST NOT own another micro app's data, rules, or wording.
- Content from another micro app comes from its widget endpoint.
- **Proposed**: Home MUST NOT rebuild that content from raw data the owner already presents.
- Home MUST NOT decide what only the owner can know, such as whether a user may see an amount. It asks, and the owner answers.

```mermaid
flowchart TD
    home["Home screen<br/>layout and order"]
    home -->|"widget endpoint"| a["Element owned<br/>by Accounts"]
    home -->|"widget endpoint"| t["Element owned<br/>by Transfers"]
    home -->|"own widget"| own["Content that<br/>belongs to Home"]
```

### II. Every Section Can Be Missing

- Home MUST work in a build where any other micro app is absent.
- For each section, Home defines what the user sees when the provider answers with an exception: its own fallback, or nothing.
- **Proposed**: one section that isn't available MUST NOT hide, block, or delay the others.
- After a provider returns its element, loading and errors inside the element belong to the provider.

```mermaid
flowchart TD
    ask["Request the element"] --> answer{"Result"}
    answer -->|"Ok"| show["Show the element.<br/>Its loading and errors<br/>belong to its provider"]
    answer -->|"any exception,<br/>404 included"| fallback["Home's fallback,<br/>or leave the section out"]
```

### III. Navigate by Path

- Home opens another micro app's screen by its path, and MUST handle the path not being in the build.
- Home's own routes start with `/home`, and each one opens from a deep link with no extra values.

### IV. Prove It Without the Others

- Home's example and tests MUST run with stub endpoints in place of the real micro apps.
- **Proposed**: every section MUST have a test for the element, for an absent provider, and for an exception.

## Local Constraints

- The id is `home`.
- **Proposed**: Home publishes an endpoint only when another micro app needs something that Home owns.

## Open Decisions

These are undecided on purpose. Home's first specification settles them, and this file is amended with the result:

1. The sections of the home screen, and their order.
2. Whether signed-out users have a home screen.
3. Whether the user, or a feature flag, can change the sections.

## Governance

The global constitution's rules on precedence, amendments, versioning, and compliance apply. A change to this file goes through a pull request in this repository.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
