# Pessimistic UI

## The Absolute Software Quality Standard

**Specification v0.0.0**

*Just write it correctly.*

Zero dependencies. Zero errors. Zero compromises. Zero implementations.

---

## 1. Introduction

Pessimistic UI (PUI) is a software engineering standard for building user interfaces that have no right to fail.

Unlike Optimistic UI, which assumes that an operation will succeed before receiving confirmation, Pessimistic UI does not permit assumptions.

The standard is based on the fundamental premise that any software error may cause the entire universe to collapse into a singularity.

The absence of scientific evidence supporting this premise does not justify relaxing software quality requirements.

**The universe is not a staging environment.**

## 2. Fundamental Principles

- **Error First** — error reporting takes precedence over all other interface functionality.
- **Fail White** — a non-compliant interface MUST cease to exist.
- **Zero Observability** — knowing that an error occurred is sufficient.
- **Absolute Type Safety** — uncertainty is not a valid type.
- **Functional Presence** — non-functional interface elements MUST NOT exist.
- **Rebuild, Not Repair** — defective software MUST be replaced in its entirety.
- **Zero Compromise** — the impossibility of meeting a requirement does not invalidate the requirement.

The terms MUST and MUST NOT indicate mandatory requirements and absolute prohibitions.

The term SHOULD is deliberately excluded because it introduces unnecessary uncertainty.

## 3. Error First

An error is a first-class interface element.

Every error notification MUST consist of exactly three components:

1. A permanent error identifier.
2. A human-readable error title.
3. A randomly generated error code.

Example:

**PUI-0001**

Operation failed.

Error code: 8F2A-91D0

The identifier and title are defined by the specification. The error code MUST be generated randomly every time an error occurs.

The randomly generated code MUST NOT contain any information about the cause of the error, application state, or execution context.

Code collisions are acceptable because the codes have no diagnostic value.

When contacting technical support, the user MUST provide the randomly generated code.

### 3.1. Standard Error Identifiers

| Identifier | Error title |
|---|---|
| PUI-0000 | Unknown error |
| PUI-0001 | Operation failed |
| PUI-0002 | Failed to determine the cause of the error |
| PUI-0003 | Failed to prevent the error |
| PUI-0004 | Failed to handle the error |
| PUI-0005 | Failed to reproduce the error |
| PUI-0006 | Failed to generate an error code |
| PUI-0007 | No error occurred |
| PUI-0100 | Diagnostic attempt detected |
| PUI-0101 | Unauthorized interest in implementation details |
| PUI-0102 | Attempt to inspect source code detected |
| PUI-0103 | Failed to conceal the cause of the error |

An unexpected success MAY NOT be interpreted as evidence of software quality.

## 4. Ephemeral Error Reporting

An error notification MUST remain visible for exactly 1,000 milliseconds.

After this interval, the notification MUST be destroyed and the application MUST enter the Fail White state.

Hovering, focusing, interacting with the notification, or having difficulty reading it MUST NOT extend its lifetime.

Copying error information through the interface is prohibited.

Users who fail to read the notification within the allocated time are considered insufficiently interested in its contents.

The one-second interval is provided exclusively on humanitarian grounds.

## 5. Fail White

Upon encountering any error, contract violation, type mismatch, or deviation from this specification, the application MUST terminate all interface rendering.

The only permitted terminal visual state is a completely white screen.

The following requirements apply:

- The background color MUST be exactly `#FFFFFF`.
- No text.
- No images.
- No icons.
- No interactive elements.
- No loading indicators.
- No navigation.
- No recovery mechanisms.

Dark mode preferences MUST be disregarded.

Partial interface functionality is prohibited.

Error boundaries MUST propagate errors throughout the entire application rather than isolate them.

A white screen is the visual representation of the universe following its collapse.

Rendering nothing is preferable to rendering anything incorrectly.

## 6. Zero Observability

The sole purpose of error reporting is to establish that defective software has been produced.

The developer only needs to know that an error occurred.

Knowing why would imply that the application is worth repairing.

The following practices are prohibited:

- Console logging.
- Error history.
- Stack traces.
- Crash reports.
- Telemetry.
- Application performance monitoring.
- Sentry and equivalent services.
- Persistent error codes.
- Recording execution context.

Diagnostic information creates the misleading impression that the application can still be salvaged.

It cannot.

### 6.1. Developer Tools

Opening browser developer tools MUST be treated as an independent error.

Implementations MUST prevent access to DevTools.

If a browser does not provide a reliable mechanism for disabling its developer tools, the browser is considered defective software.

Failure to prevent debugging constitutes a violation of this specification.

### 6.2. Error Reproduction

Reproducing an error is prohibited because doing so unnecessarily exposes the universe to the risk of another collapse.

A single occurrence is sufficient to establish the application's lack of quality.

Further investigation is redundant.

## 7. Rebuild, Not Repair

An application containing at least one error is defective in its entirety.

Fixing individual errors is prohibited because it implies continued reliance on software that has already demonstrated unacceptable quality.

The following practices are prohibited:

- Hotfixes.
- Patches.
- Workarounds.
- Fallbacks.
- Retries.
- Partial recovery.
- Backward compatibility with defective implementations.

Defective applications MUST be decommissioned.

The developer MUST create a new repository and implement the application again.

Correctly, this time.

**Don't fix bugs. Stop writing bad software.**

## 8. Pessimistic Versioning

Semantic Versioning is replaced by Pessimistic Versioning.

Only two versions are permitted:

| Version | Meaning |
|---|---|
| 0.0.0 | The application is not ready. |
| 1.0.0 | The application has been implemented correctly. |

Version 1.0.1 indicates that version 1.0.0 was defective.

Version 1.1.0 indicates that the original implementation was incomplete.

Version 2.0.0 indicates fundamental architectural inadequacy.

All three are prohibited.

Every replacement implementation MUST begin at version 0.0.0 in a new repository.

## 9. Cosmological Type Safety

Conventional TypeScript strict mode is considered insufficiently strict.

The following language constructs are prohibited:

| Construct | Reason |
|---|---|
| `any` | Unacceptable risk to the continued existence of matter. |
| `unknown` | Explicit admission of developer ignorance. |
| `null` | Precursor to a singularity. |
| `undefined` | Violation of universal determinism. |
| `as` | Substitution of objective reality with developer opinion. |
| `!` | Unjustified optimism. |
| `?` | Unacceptable uncertainty. |
| `@ts-ignore` | A crime against spacetime. |

The required compiler configuration is:

```json
{
  "compilerOptions": {
    "strict": true,
    "strictest": true,
    "absolutelyStrict": true,
    "noImplicitAny": true,
    "noImplicitHope": true,
    "noImplicitAssumptions": true,
    "noExistentialUncertainty": true,
    "allowHumanError": false,
    "preserveUniverse": true
  }
}
```

Compilers that do not recognize these options are non-compliant and MUST be rewritten.

The specification is not responsible for deficiencies in existing compiler implementations.

### 9.1. Cosmological Risk Assessment

| Violation | Potential consequence |
|---|---|
| Type mismatch | Breakdown of causality |
| Unhandled Promise rejection | Rupture of the spacetime continuum |
| Division by zero | Formation of a singularity |
| Memory leak | Accelerated heat death of the universe |
| Race condition | Timeline fragmentation |
| Rounding error | Alteration of fundamental physical constants |
| Optional parameter | Uncertainty in the laws of physics |

A compiler warning is not a warning.

It is an opportunity to prevent a cosmological incident.

## 10. Functional Presence

An interface element has the right to exist only if its functionality is guaranteed.

A button that does not work MUST NOT exist.

Why would it?

A button MUST be rendered only when all of the following conditions are satisfied:

- Its event handler exists.
- Its input is valid.
- The operation is authorized.
- All required infrastructure is available.
- Successful execution is guaranteed.

A success probability of 99.999% is insufficient grounds for rendering a button.

### 10.1. Prohibited Components

| Component | Reason |
|---|---|
| Disabled button | Does not work. |
| Coming Soon | Does not exist. |
| Beta feature | Intentionally defective software. |
| Retry button | The application has already been disqualified. |
| Loading skeleton | Simulation of nonexistent content. |
| Placeholder | Advertisement of missing functionality. |
| Unavailability tooltip | Documentation of non-functionality. |

An empty interface is an acceptable outcome when no operation can be guaranteed to succeed.

A compliant empty interface and the Fail White state are visually indistinguishable.

There is no requirement to distinguish between them.

## 11. Zero Loading

Loading indicators are prohibited.

If the data is not ready to be displayed, there is nothing to display.

Users MUST NOT be exposed to the application's computational difficulties.

Waiting is not part of the user's job description.

## 12. No Confirmation

Confirmation dialogs are prohibited.

If an operation is dangerous, why was the user allowed to initiate it?

If an operation is safe, why does it require confirmation?

Undo and Redo are prohibited because they imply that the application allowed an incorrect operation to occur.

## 13. Universal Responsive Compliance

Every interface MUST operate correctly at every integer viewport width and height between 1 and 9,000,000,000 CSS pixels, inclusive.

Screen orientation, hardware limitations, and the current technological capabilities of human civilization are not valid exemptions from compliance.

### 13.1. Reference Resolutions

| Resolution | Intended use |
|---|---|
| 1 × 1 | Minimum supported display |
| 320 × 480 | Legacy mobile devices |
| 1920 × 1080 | Desktop computers |
| 6144 × 3456 | Professional workstations |
| 1 × 9,000,000,000 | Vertical display |
| 9,000,000,000 × 1 | Horizontal display |
| 9,000,000,000 × 9,000,000,000 | Maximum supported display |

### 13.2. Pixel First

Breakpoints are prohibited because they discriminate against intermediate viewport dimensions.

Mobile First and Desktop First are replaced by Pixel First.

Every pixel has an equal right to a satisfactory user experience.

An overflow of even one pixel MUST trigger Fail White.

Horizontal scrolling constitutes an admission of professional inadequacy on the part of the designer.

### 13.3. Acceptance Testing

All 81,000,000,000,000,000,000 viewport combinations MUST be tested.

Sampling is prohibited.

Project deadlines do not justify reducing the test matrix.

The client should have considered software quality when planning the project.

## 14. Zero Latency

The maximum permitted delay between a user interaction and its result is 0 milliseconds.

Debouncing and throttling are prohibited.

Users MUST NOT be required to adjust their interaction speed to accommodate the application's computational limitations.

The speed of light is an implementation detail and MUST NOT affect the user experience.

## 15. Network Independence

The absence of an internet connection does not relieve a web application of its obligations.

If the application requires a server, the developer MUST ensure that the server is available.

HTTP 503 is not a response status.

It is an admission of professional incompetence.

## 16. Cache Prohibition

Caching is prohibited because cached data may be outdated.

The absence of caching does not exempt an implementation from Zero Latency requirements.

Data MUST be both immediately available and absolutely current.

## 17. Stateless State Management

Application state may become inconsistent.

Therefore, storing state is prohibited.

Losing user data as a consequence of not storing state is also prohibited.

Both requirements MUST be satisfied simultaneously.

## 18. Zero User Error

Users cannot make mistakes.

If an interface allows a user to make a mistake, the developer has made a mistake.

If a user enters an invalid value, the input component has permitted an invalid value to exist.

In either case, Fail White MUST be applied.

User education MUST NOT be used as a substitute for competent software engineering.

## 19. No User Preferences

If users need to configure an interface, the developer has failed to determine the correct configuration.

Settings are prohibited.

The default interface MUST satisfy the individual preferences of every user.

Conflicting user preferences are not the user's problem.

## 20. Deterministic Design

Design quality MUST NOT be subjective.

If at least one person dislikes the interface, the interface has been designed incorrectly.

A/B testing is prohibited because it deliberately exposes a subset of users to a potentially inferior interface.

There is no acceptable percentage of users to whom defective design may be served.

## 21. Absolute Accessibility

The application MUST be accessible to every user regardless of physical, cognitive, or technical ability.

This includes users who do not possess a device capable of running the application.

The absence of suitable hardware MUST NOT constitute an accessibility barrier.

## 22. Universal Localization

The interface MUST support every existing, extinct, and yet-to-be-developed language.

Missing translations constitute type violations.

Falling back to English is prohibited.

The English language has no privileged status in the universe.

## 23. No Authentication Failure

If a user forgets their password, the authentication system has been designed incorrectly.

If an unauthorized user gains access, the authentication system has been designed incorrectly.

Authentication MUST establish the user's identity with absolute certainty and without causing inconvenience.

Security and convenience MUST NOT be treated as competing requirements.

## 24. Zero Vulnerability

All vulnerabilities are prohibited, including undiscovered vulnerabilities.

Security updates are prohibited because they demonstrate that the previous release contained a vulnerability.

The application MUST be protected against future attack techniques that are currently unknown to computer science.

A zero-day vulnerability indicates that the developer had insufficient foresight.

## 25. Zero Dependencies

Using a third-party dependency delegates responsibility for the continued existence of the universe to an unknown individual maintaining a GitHub repository.

The number of dependencies MUST be exactly zero.

The number of errors MUST also be exactly zero.

Defective dependencies do not absolve the developer of responsibility for the resulting defective application.

Supply chain risk is eliminated by eliminating the supply chain.

## 26. Backward and Forward Compatibility

The application MUST support every browser released before and after the date of its implementation.

Full compatibility with future browser versions is mandatory.

Polyfills are prohibited because they conceal defective browser implementations.

Browsers that cannot accommodate this specification MUST be rewritten.

Browser vendors are not exempt from quality requirements.

## 27. Zero Technical Debt

Technical debt is prohibited.

Developers are not authorized to borrow on behalf of the application.

Refactoring released software is prohibited because it demonstrates inadequacy in the original architecture.

The appropriate time to write good code is when writing the code.

## 28. Zero Documentation

If an interface requires documentation, the interface has been designed incorrectly.

If a library requires documentation, its API has been designed incorrectly.

The only permitted documentation is documentation explaining why documentation is prohibited.

This specification does not constitute application documentation because no compliant application currently exists.

## 29. No Maintenance

Correctly implemented software does not require maintenance.

If an application requires maintenance, it is unfinished.

If it is unfinished, why was it released?

## 30. No Roadmap

A public roadmap is a documented inventory of deficiencies in the current implementation.

Users MUST NOT be expected to finance the developer's intention to eventually produce adequate software.

Future functionality belongs in the initial release.

## 31. Pessimistic Testing

Tests cannot establish software quality.

They can only disprove it.

Passing tests merely indicates that evidence of defective software has not yet been discovered.

100% test coverage does not establish correctness. It establishes that the developer has failed to write tests capable of detecting the remaining errors.

Green indicators in CI reports are prohibited because they encourage unjustified confidence.

The continued existence of the universe after compilation is a necessary but insufficient condition for passing CI/CD.

## 32. Absolute Quality Metrics

| Metric | Required value |
|---|---:|
| Errors | 0 |
| Vulnerabilities | 0 |
| Technical debt | 0 |
| Dependencies | 0 |
| Response time | 0 ms |
| Error budget | 0 ms |
| Availability | 100% |
| Type safety | 100% |
| Supported viewport combinations | 100% |

Actual values are unknown because telemetry is prohibited.

### 32.1. Core Web Fatalities

Core Web Vitals are replaced by Core Web Fatalities:

- **TTD** — Time to Disappointment.
- **LCP** — Largest Contentful Problem.
- **CLS** — Cumulative Loss of Sanity.
- **INP** — Interaction to Nervous Panic.

Collecting these metrics is prohibited under Zero Observability requirements.

## 33. Technical Support

Technical support MUST NOT request additional information about an error.

By reporting that an error occurred, the user has already provided sufficient information.

The standard incident report contains the following fields:

| Field | Value |
|---|---|
| Did an error occur? | Yes |
| Is the application acceptable? | No |
| What caused the error? | Irrelevant |
| Recommended action | Write a correct application |

All incidents MUST be closed with the resolution `REWRITE_REQUIRED`.

Known issues are incompatible with the concept of a released product.

## 34. Specification Integrity

If two requirements of this specification contradict each other, neither requirement may be relaxed.

Both requirements MUST be satisfied simultaneously.

The impossibility of implementation does not justify modifying the specification.

If a developer considers the requirements impossible to satisfy, the developer does not meet the requirements.

## 35. Certification Paradox

An application cannot declare itself compliant with Pessimistic UI because that declaration may be incorrect.

Third-party certification is also prohibited because third parties may be incorrect.

Consequently, no officially certified implementations of Pessimistic UI exist.

This includes the reference implementation.

## 36. Licensing

MIT — Mightn't Implement This.

The software is provided not only AS IS, but also AS IT WILL PROBABLY REMAIN.

The absence of software does not exempt developers from compliance with this specification.

## 37. Installation

There is currently no installation procedure.

Introducing one would introduce an additional point of failure.

Package managers are prohibited under Zero Dependencies requirements.

Manual installation is prohibited because it introduces the possibility of human error.

Automatic installation is prohibited because it introduces the possibility of automation error.

If installation is required, the application is not sufficiently accessible.

## 38. Contributing

Pull requests are not accepted.

The existence of a necessary change would invalidate the original implementation.

Bug reports are not accepted because defective implementations MUST be rewritten rather than repaired.

Feature requests are not accepted because missing functionality indicates an incomplete implementation.

Questions are not accepted because they indicate inadequate API design.

Contributors are encouraged to create their own repositories and implement the standard correctly.

## 39. Frequently Asked Questions

**How do I get started?**

If you need to ask, you are not ready.

**Which frontend frameworks are supported?**

All frameworks, including those that do not yet exist. Using them is prohibited under Zero Dependencies requirements.

**Is Pessimistic UI production-ready?**

The universe is still observable. This is a necessary but insufficient condition.

**Can I migrate an existing application to Pessimistic UI?**

No. Existing applications may contain errors. Create a new repository.

**What happens if my application crashes?**

You have written a bad application.

**How do I debug my application?**

You do not.

**How do I know whether my implementation is compliant?**

You do not.

**Is there a working demo?**

Publishing a demo would imply that its functionality is guaranteed.

Such a guarantee cannot currently be provided.

**When will version 1.0.0 be released?**

When it is ready.

**What if there is an error in this specification?**

The specification MUST be rewritten in its entirety.

---

## Project Status

| Indicator | Status |
|---|---|
| Build | Unnecessary |
| Test coverage | Insufficient |
| Bugs | Prohibited |
| Dependencies | 0 |
| Implementations | 0 |
| Hope | Deprecated |
| Universe | Still exists |
| Production deployment | Not authorized |

Green status badges are prohibited.

---

## The Pessimistic UI Manifesto

We do not fix errors.

We prevent them.

If an error occurred, we failed to prevent it.

Therefore, we failed to comply with the specification.

Therefore, it was not Pessimistic UI.

---

# Pessimistic UI

*An uncompromising standard for software that has no right to fail.*

**Because the universe is not a staging environment.**
