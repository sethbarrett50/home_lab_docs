# RG3 capture monitoring

CAPEX provides an independent observer with `/metrics` and `/health` endpoints, default TCP 9836 on loopback. The health endpoint returns 200 only when a matching live capture process is observed and 503 otherwise. This is not packet-delivery verification.

The Infrastructure Overview dashboard includes an RG3 row. Configure a Prometheus scrape job named `rg3-capture` at a verified, restricted management endpoint. Do not expose the mirror interface or open unrestricted access between VLANs. Confirm the actual route and firewall policy before configuring remote scraping.

In Uptime Kuma create an HTTP monitor named RG3 Capture with the verified observer URL ending in `/health` and HTTP 200 as the only accepted status. Idle and extraction periods are intentionally DOWN. Configure notifications only for the intended observation window.

Collect the independent observer service's structured JSON heartbeat with Alloy journald into Loki, labeling its stream `job=rg3-capture`. For example, query `{job="rg3-capture"} | json | event="rg3_capture_health"` once the label is deployed. Do not forward PCAP contents, device inventories or raw capture logs.

Before importing the dashboard, export and back up the live Infrastructure Overview and reconcile any live-only edits. Preserve the existing dashboard identity and datasource. Verify observer scrape health, idle DOWN, live passive smoke UP, extraction DOWN, shutdown UNKNOWN, Loki heartbeat ingestion and Kuma transitions. The dashboard changes are versioned but not yet deployed.
