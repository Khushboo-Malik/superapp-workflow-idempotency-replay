# Document Job Orchestration & Idempotent Step Replay Inspector (SuperApp Concept)

> **Prototype note:** I was looking at SuperApp's backend engineering role around workflow orchestration, document processing, and billing, and realized a live step-checkpoint replay inspector makes worker crashes and duplicate callbacks easy to debug. So I built this quick prototype on sample data to show how idempotent step locks fit right into SuperApp. Would love to hear what you think!

An unofficial concept prototype by **Khushboo Malik** for **SuperApp**.

## What it does
- Compares a Naive Retry Worker against an Idempotent Step-Checkpoint Ledger across a 4-stage document pipeline (`Ingest -> OCR Extract -> Compliance Check -> Usage Billing`).
- Lets you inject worker timeout retries, duplicate webhook callbacks, or mid-run crash recovery and observe exact ledger impact.

## Live Demo
https://khushboo-malik.github.io/superapp-workflow-idempotency-replay/
