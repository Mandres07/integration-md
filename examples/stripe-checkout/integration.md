# Stripe Checkout — one-time card payment

## Metadata

- **Format version** `0.1`
- **Service** Stripe Checkout
- **Environment** Stripe sandbox and a local application
- **API or SDK version** Use the app's existing official Stripe SDK and API version if it has them. For a new integration, use the supported SDK for the app's server language and record the selected versions.

## Applicability

> Add Stripe-hosted Checkout for a one-time card payment and verify that a successful test payment marks the order as paid.

Use this guide for a fixed-price item with a server-owned order and a Stripe-hosted payment page. Subscriptions, delayed payment methods, and amounts that depend on tax or discounts need a different workflow.

## Prerequisites

- Select a Stripe sandbox in the Dashboard. Create a one-time Price for the test item in that sandbox and set `STRIPE_PRICE_ID` to its ID. Ensure the app's expected amount and currency match the Price.
- Load the sandbox secret API key into `STRIPE_SECRET_KEY` through the app's local secret configuration. Keep it server-side. Use the Stripe CLI with access to the same sandbox.
- Set `APP_BASE_URL` to the app's local origin. The listener command below assumes port `4242`. `STRIPE_WEBHOOK_SECRET` comes from the listener during verification.
- If you need the account owner to sign in or supply sandbox access, build and test locally as far as possible and report where the end-to-end test is blocked.

## Implementation

1. Find the app's order model, route conventions, and tests. Use the server SDK. If starting from an empty app, use the official Checkout quickstart for the app's language and add a minimal durable order record.
2. Add a server-side POST endpoint that creates a hosted Checkout Session for an eligible pending order. Validate access to the order where the app uses accounts. Set `mode=payment`, `payment_method_types=[card]`, the configured Price, the server-owned quantity, and success and cancel URLs based on `APP_BASE_URL`. Use a per-attempt idempotency key for safe retries of Session creation. Store the returned Session ID against the local order before redirecting the browser to the returned URL. This call creates a Checkout Session in the sandbox.
3. Add `POST /webhooks/stripe`. Use the SDK to verify the `Stripe-Signature` header against the raw request body and `STRIPE_WEBHOOK_SECRET`. Return HTTP 400 for invalid signatures and acknowledge valid events irrelevant to the workflow.
4. For `checkout.session.completed`, find the local order by Session ID. Require a paid Session and the expected total and currency before recording payment. Make the pending-to-paid update atomic so duplicate deliveries are harmless. Return a retryable server error for transient persistence failures. The success page displays the order's current state and may show pending briefly while the webhook is processed.

## Verification

Use the repository's normal command to run the app locally. Start the Stripe CLI listener against the same sandbox:

```sh
stripe listen --events checkout.session.completed --forward-to localhost:4242/webhooks/stripe
```

Load the listener's signing secret as `STRIPE_WEBHOOK_SECRET` and restart the app if necessary.

| Check | Action | Expected evidence |
| --- | --- | --- |
| End to end | Start Checkout from the app. Enter `4242 4242 4242 4242`, any future expiration date, and any three-digit CVC. | The listener shows `checkout.session.completed` receiving a 2xx. The matching order changes from pending to paid. |
| Signature rejection | Send an unsigned test request to the local webhook route. | HTTP 400 and no order change. |
| Duplicate delivery | Exercise the same paid Session twice in the webhook test suite using a signed fixture or through the payment-handler test boundary. | One paid transition and no duplicate side effect. |

Record which checks used the sandbox and which used fixtures. If sandbox access is missing, report the end-to-end check as blocked and identify the missing prerequisite.

## References

- [Hosted Checkout quickstart and SDK examples](https://docs.stripe.com/checkout/quickstart)
- [Create a Checkout Session](https://docs.stripe.com/api/checkout/sessions/create)
- [Checkout fulfillment](https://docs.stripe.com/checkout/fulfillment.md?ui=full-page)
- [Stripe CLI listen](https://docs.stripe.com/cli/listen)
- [Webhook signature verification](https://docs.stripe.com/events/manage-webhook-endpoints#signature-errors)
- [Sandbox test cards](https://docs.stripe.com/testing#cards)
