<h1 align="center">integration.md</h1>

<p align="center"><strong>One file from a service integration request to a verified result.</strong></p>

<p align="center">
  <a href="#try-it">Try a guide</a> ·
  <a href="templates/integration.md">Use the template</a> ·
  <a href="SPEC.md">Read the draft spec</a>
</p>

<p align="center"><sub>Proposed Markdown convention · Draft v0.1</sub></p>

Give a developer or coding agent one guide for one concrete task. The file covers the recommended API, account setup, implementation steps, and what to look for when testing.

```mermaid
flowchart LR
    request["Your request"] --> guide["integration.md"]
    guide --> code["Implementation"]
    code --> evidence["Verification"]
```

## Try it

| Example | What you'll verify | What you need |
| --- | --- | --- |
| [GitHub Issues](examples/github-issues/integration.md) | A command lists open issues from a public repository and filters out pull requests. | Network access. No API credentials. |
| [Stripe Checkout](examples/stripe-checkout/integration.md) | A test card payment triggers a signed webhook and updates the order to paid. | A Stripe sandbox and the Stripe CLI. |

Start with GitHub Issues. Attach the guide or pass its raw Markdown URL to a coding agent in the repository where you want the integration. Then give it a request like this.

```text
Use the attached integration.md to add a command that lists the ten newest
open issues in a public GitHub repository. Follow this project's conventions,
run the guide's verification steps, and report the evidence and any blockers.
```

The examples are community-authored and link to the official provider docs.

## What's in a guide

| Section | What it answers |
| --- | --- |
| **Metadata** | Which service, environment, and format version does this guide cover? |
| **Applicability** | Does this recipe fit the request? |
| **Prerequisites** | What tools, permissions, and account setup are needed? |
| **Implementation** | Which calls should the app make, in what order, and how should it handle errors? |
| **Verification** | What should I run, and what result counts as success? |
| **References** | Where can I confirm the API contract and provider guidance? |

## Write and publish a guide

1. **Copy the template.** Pick a single outcome, such as accepting a one-time payment or reading public issues. [Open the template](templates/integration.md)
2. **Write the acceptance check.** Name the sandbox or read-only environment and describe the response, event, or state change a reader should observe.
3. **Try it in a real project.** Give the guide and a realistic request to a coding agent. Note where it still needs a human decision or missing setup.
4. **Publish beside your quickstart.** Give the guide a stable URL and link to the API reference, SDK examples, and any relevant OpenAPI, skill, or MCP resources. [Read the draft specification](SPEC.md)

## Help shape the draft

Try the same integration with vendor docs alone and then with an `integration.md` guide. Did both reach the acceptance check? How many clarifications did each need? Where did the agent guess?

[Open an issue](https://github.com/Mandres07/integration-md/issues/new) with the service, the request, and what the guide needed to get you to a verified result.
