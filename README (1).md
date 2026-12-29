# AI RFQ Assistant — n8n demo

This is my second automation portfolio project. I built it as an improvement to my first RFQ Request Processor. In the first project, I entered product information manually. In this project, I used a real AI model to extract the details from a customer message.

**Author:** Mohamed Irfan

## Problem

Preparing a quotation often starts with a message that contains a product name, model number, quantity and delivery details. Sometimes the customer leaves out important information. I wanted to see how AI could organize the request and how an automation workflow could check the result before further action.

## How it works

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Edit Fields: customer message]
    B --> C[Information Extractor]
    M[Google Gemini 4 Hydrogen] -.-> C
    C --> D{Valid quantity and required details?}
    D -->|True| E[Pending Review]
    D -->|False| F[Needs Clarification]
```

- The Edit Fields node holds a sample customer request.
- The Information Extractor uses Google Gemini 4 Hydrogen, a system prompt and a JSON Schema to extract product, quantity, delivery location and any explicitly stated unit price in SAR.
- The IF node checks that the quantity is a positive whole number and that the product and delivery location are present. Missing price is allowed because pricing still needs supplier confirmation.
- Both branches preserve the AI output and add a status and message.

## Example

Customer message:

> I need 1 ZKTeco SenseFace 2A Wi-Fi access control device delivered to Riyadh.

Output from my workflow:

```json
{
  "output": {
    "product": "ZKTeco SenseFace 2A Wi-Fi access control device",
    "quantity": 1,
    "delivery_location": "Riyadh",
    "price": null
  },
  "status": "pending_review",
  "message": "Request details validated. Verify supplier availability and price."
}
```

The AI correctly treated 2A as part of the model number, not the quantity. It did not invent a price when one was missing.

## Test results

I tested four scenarios using demo messages in n8n.

| Test | Observed extraction and routing |
| --- | --- |
| 5 Dell laptops delivered to Riyadh | Quantity 5; delivery location Riyadh; True branch |
| 3 HP printers, no delivery location | Delivery location null; False branch |
| -2 Dell laptops delivered to Riyadh | Quantity null; needs_clarification |
| 1 ZKTeco SenseFace 2A device delivered to Riyadh | Exact model preserved; quantity 1; pending_review |

During testing, I noticed that I had used the status value as a field name instead of creating separate status and message fields. I corrected both branches and confirmed the final outputs for the negative-quantity and exact-model tests.

AI responses can vary, so these results reflect my actual demo tests, not a guarantee that every possible request is handled correctly.

## How to run

1. Download and import `ai-rfq-assistant-portfolio.json` into a compatible n8n instance.
2. Open the Google Gemini Chat Model node and configure your **own** Gemini API credential with access to the model, or select a compatible available model. Check your provider's usage limits and pricing.
3. Open Edit Fields and enter a demo customer message into `request_text`.
4. Execute the workflow manually. Check the Information Extractor JSON output and the selected branch.
5. Change the sample message and repeat the tests above. If data is pinned, unpin it first for a fresh AI request.

The public export does not contain my API key or the original credential reference. Keep credentials in n8n's credential manager and do not post them on GitHub.

## What I learned

- Connecting an AI model to a workflow using an API credential.
- Using a system prompt and JSON Schema to guide structured output.
- The difference between Fixed and Expression values in n8n.
- Checking AI output with ordinary validation rules, instead of trusting it blindly.
- Handling missing data, invalid quantities and human review status.
- Debugging incorrect field mappings and testing different inputs.

## Current limitations and next steps

This is a learning demo for one product request at a time. It starts manually and does not connect to WhatsApp, Gmail or a database. It does not contact suppliers, confirm stock, validate product accuracy, generate quotations, send messages or actually obtain a human approval. The status indicates the next review step only. It does not independently verify an explicitly stated price, handle provider failures automatically or guarantee protection against prompt injection.

Next, I want to connect a real intake channel, log requests, improve error handling and include an actual human approval step.

**Status:** Portfolio demo, not intended for production use.
