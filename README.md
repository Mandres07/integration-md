# integration.md

An open draft for writing integration guides that developers can hand to a coding agent. A guide takes a specific request from account setup through a working sandbox or a safe, read-only exercise.

## Try a guide

1. Open the [Stripe Checkout example](examples/stripe-checkout/integration.md) or the [GitHub Issues example](examples/github-issues/integration.md).
2. Hand the agent the raw Markdown URL or attach the file. Include your request and run the agent in the repository where the integration belongs.
3. Ask for the verification report from the guide. The GitHub example gives you a quick way to try the format without creating an account or supplying a token.

> Use the attached integration.md to add a command that lists the ten newest open GitHub issues. Adapt it to this repository, run the documented checks, and report the evidence.

## Write a guide

Copy the [template](templates/integration.md), fill in the sections, and check it against the [draft specification](SPEC.md). Publish the guide on a stable URL and link it next to the service's quickstart. Label community examples as such and link the provider docs they depend on.

To evaluate the draft, give two agents the same starter app and request. Compare runs using the vendor docs alone with runs that start from an integration guide. Track whether each run reaches the acceptance checks, how many clarifications it needs, and where it guesses incorrectly.

The included guides are community-authored examples based on official documentation.
