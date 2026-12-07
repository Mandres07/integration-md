# [Service] — [outcome]

## Metadata

- **Format version** `0.1`
- **Service** [Service name]
- **Environment** [Vendor sandbox, disposable test workspace, or public read-only API]
- **API or SDK version** [Pin where it matters, or remove this bullet]

## Applicability

> [A request someone can give a coding agent.]

[Describe the observable outcome. State when this recipe applies and when a different workflow is needed.]

## Prerequisites

- [List the tools, account or workspace, and minimum permissions. Say when credentials are unnecessary.]
- [List configuration variable names, fixture values or setup steps, and where to supply secrets.]
- [Identify anything the account owner must do and how to confirm the intended environment.]

## Implementation

1. [Describe what to inspect in the existing app before making changes.]
2. [Name the recommended API or SDK, operations in order, important inputs and outputs, and application state changes.]
3. [Describe the relevant failure, duplicate, or retry behavior. Identify any remote writes or other side effects.]

## Verification

| Check | Action | Expected evidence |
| --- | --- | --- |
| End to end | [Run a command or take a user action in the designated environment.] | [Describe the resulting response, event, or state.] |
| Failure or boundary | [Exercise a representative edge case.] | [Describe what the app returns or preserves.] |

[State how to report blocked checks. If a fixture is useful offline, explain what it verifies and what still requires the service.]

## References

- [Official setup or quickstart](https://example.com/quickstart)
- [Official API or SDK reference](https://example.com/api)
- [Official sandbox or testing guide](https://example.com/testing)
