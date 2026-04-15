# Architecture

## Data Flow

1. Source event: An invoicing event enters the system. This can be a new invoice creation, an invoice update, or a scheduled batch check for invoices needing a notification.
2. Ingestion: The event is received by the n8n workflow defined in `workflow/Invoicing messages automation.json`.
3. Normalization: Invoice and customer data are extracted and transformed into a standardized payload for processing.
4. Message generation: The workflow applies business rules and templates to produce the appropriate follow-up message, reminder, or notification.
5. Delivery: The generated message is sent through the configured outbound channel(s), such as email, SMS, chat, or a CRM update.
6. Logging and status update: Delivery results are recorded and the invoice status is updated if needed for retry, audit, or reconciliation.

## Triggers

- **Event trigger**: The primary trigger is an invoice event, such as a new invoice or invoice status change.
- **Webhook trigger**: A webhook can be used to receive real-time notification from the invoicing system or CRM.
- **Scheduled trigger**: Periodic checks can run on a schedule to handle reminders, overdue notices, or batch notification processing.
- **Manual trigger**: The workflow can also be started manually for ad hoc message generation or testing.

## Processing Logic

1. **Validation**: Confirm that the incoming payload contains required invoice fields, customer contact details, due date, and amount.
2. **Enrichment**: Enrich the invoice data with customer metadata, payment terms, overdue flags, or message template selection.
3. **Decisioning**: Determine the correct message type based on invoice state, due date, payment status, and customer preferences.
4. **Template rendering**: Populate the selected message template with invoice-specific fields such as invoice number, amount due, due date, customer name, and payment link.
5. **Dispatch**: Send the rendered message to the chosen channel and capture the response.
6. **Error handling**: Retry transient failures, route permanent failures to a fallback path, and surface critical issues for review.
7. **Persistence**: Record the notification outcome, update workflow state, and optionally notify downstream systems of success or failure.

## Notes

- The architecture is centered around the n8n workflow implementation in `workflow/Invoicing messages automation.json`.
- The system is designed for extensibility: new triggers, channels, or message templates can be added without changing the core processing flow.
