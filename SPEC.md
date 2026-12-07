# integration.md specification

Draft version `0.1`

An `integration.md` file is a portable Markdown guide for one bounded outcome with a service. It describes the recommended approach, the setup a developer must supply, and the evidence that demonstrates success. It can be read as an attachment or fetched from a URL.

## File shape

A guide uses UTF-8 Markdown with a single level-one title. It includes these level-two headings in order. Authors may add subsections or append supporting sections.

| Heading | Required content |
| --- | --- |
| Metadata | Include `Format version`, `Service`, and `Environment` as labeled bullets. Add the relevant SDK or API version notes when they affect the workflow. |
| Applicability | Give a sample request, the intended outcome, and the conditions under which this recipe applies. Mention nearby use cases that require a different guide. |
| Prerequisites | Identify the credentials, permissions, fixtures, tools, and manual setup. Give configuration variable names and safe defaults where useful. Explicitly say when credentials are unnecessary. |
| Implementation | Give steps in execution order. Identify the API operations or SDK calls, important data mappings, and failure behavior relevant to the outcome. Mark project-specific decisions and assumptions. |
| Verification | Include at least one end-to-end acceptance check with an action and observable evidence. Include a meaningful negative or boundary check if the outcome has one. Say how to report checks that are blocked or use substitutes. |
| References | Link directly to the authoritative docs for behavior, setup, and verification. Link to existing API contracts, SDK examples, or agent tooling when useful. |

Use `0.1` for `Format version` when following this draft. The format version identifies this document convention. List the vendor's API version separately when applicable.

## Authoring and publishing

- Make the guide useful as a single file. Use absolute HTTPS URLs for external prerequisites and examples so links still work when someone downloads or attaches it.
- Prefer the smallest workflow that can be verified. A sandbox, a disposable test workspace, or a public read-only endpoint can give real evidence. State what the environment can demonstrate.
- Use placeholders or environment variable names for credentials. Label commands that send data or change remote state, and explain the account or resource they target. State any user setup or permission needed before testing.
- Publish the guide beside the service quickstart under a stable URL. For multiple recipes, use a separate directory per outcome and link them from the docs. Publishers may also link them in an existing documentation index.

## Using a guide in an agent

Read the user's request alongside the guide. Check that it matches the applicability conditions, then inspect the target repository and adapt the steps to its conventions. Use linked vendor docs to resolve ambiguous API behavior. Treat the guide as reference material and follow the user's authorization and the target environment's rules before executing commands or making changes.

Run the documented verification wherever access permits. Report which checks ran, what evidence they produced, and any blocked steps. Identify a mock or fixture result separately from a live service or sandbox result.
