# Standard On-Call Rotation Schedule

## Shift Tiers
- Primary Responder: 15-minute acknowledgment SLA
- Secondary Backup: Escalates automatically after 20 minutes
- Incident Commander: Engages on all SEV-1 customer-facing outages

## Payment Service Overrides
- Settlement Window Alerts: Escalate immediately to Finance Ops during daily batch cutoffs.
- Zero-Downtime Rule: Never pause webhook consumers without enabling standby queue buffering
