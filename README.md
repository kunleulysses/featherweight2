# Featherweight journal

This version of Featherweight accepts incoming email as part of its journaling workflow. The [shared schema](shared/schema.ts) defines the records for the journal, conversations, and email. The root [SendGrid webhook](server/webhook-sendgrid.ts) is a small path you can run and inspect without a database or a provider account.

## What happens when a reply fails?

A recognized user's message is saved before the conversation service generates a reply, so the inbox retains the email even if the reply fails. Saving it as a journal entry is a separate user decision. An unknown sender creates no email record. The [handler tests](test/sendgrid-webhook.test.mjs) exercise both outcomes with synthetic messages and check that the handler's diagnostics omit message content.

From the repository root with Node.js 24 or later, run both suites.

```sh
node --test test/email-content-extractor.test.mjs test/sendgrid-webhook.test.mjs
```

The [engineering walkthrough](ENGINEERING.md) maps the Express route to its parser and handler. The tests use the actual parsing and handler code with an in-memory store and conversation service. Inputs include decoded form fields, browser-encoded multipart data, and JSON.

The [original product overview](https://github.com/kunleulysses/featherweight2/blob/ae60232a1487c1d1d841abdfb248e52b8c7aa22c/README.md) records the project's wider journaling and companion plans. It identifies the open-source logic as MIT and the Flappy character and plush designs as proprietary to August9teen.
