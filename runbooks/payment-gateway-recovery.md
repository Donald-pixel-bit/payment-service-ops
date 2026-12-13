# Payment Gateway Recovery Procedure

## Diagnostic Checks
1. Inspect processor webhook queue depth for backlog spikes over 500 events.
2. Verify TLS certificate validity on external settlement endpoints.
3. Check idempotency key lock timeouts in the transaction ledger.

## Failover Execution
- Switch primary routing weight from Processor A to Processor B.
- Re-queue failed settlement webhooks from the last 15-minute window.
- Confirm authorization success rate recovers from 99.5 percent.
