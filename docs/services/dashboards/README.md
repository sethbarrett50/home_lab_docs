# Infrastructure Overview dashboard

The versioned [infra-overview.json](infra-overview.json) is Grafana 13 V2 / Scenes spec-only JSON. Export the live dashboard before applying changes; reconcile live-only edits rather than overwriting them. Use the existing Grafana V2 JSON Model editor. A repository merge does not deploy Grafana.

## ARC migration reconciliation (2026-11-30)

The dashboard removes only the ten retired DFAIR and KC Docker panels. Live operator inventory on 2026-11-30 confirmed KC-Timing on gha-general-01 and KC Backend, Infra, and Streaming Docker containers on Lenovo still running. Retain existing Backend/Infra observer panels and KC-Timing; Streaming telemetry is a follow-up pending metric label verification. Do not stop these services or remove their scrape jobs. Both K3s nodes and ARC controllers/listeners were running; DFAIR metrics-server was available, while Lenovo returned Metrics API not available. Prometheus had 14 targets (12 up; Dell Mini and intentionally stopped LLM down), with no ARC/Kubernetes metric names in the returned inventory. Host metrics, Caddy, RG3 capture, and all eight GPU panels are preserved. The GPU row is labeled intentionally offline because VM 108 is shut down; no telemetry must not be treated as zero usage. Restore the normal label when the VM returns.

Native ARC metrics were enabled via controller Helm upgrades on both clusters on 2026-11-30 (DFAIR revision 2; Lenovo revision 3), and controller/listener metrics were observed through authenticated Kubernetes pod proxies. The dashboard now includes 20 native metric panels per pool, using confirmed metric families. It expects scrape jobs `arc-controller` and `arc-listener`, each with static `host` labels `gha-general-01` and `lenovo-lap`. Central scraping was deployed and verified on 2026-11-30: all four `arc-controller` / `arc-listener` targets UP after a successful promtool check and HUP reload. Both clusters have NodePort Services on 30980/30981 with externalTrafficPolicy Local; a dedicated inet arc_metrics_guard prerouting chain at priority -150 drops IPv6 and non-monitor-01 IPv4 requests to local NodePorts. The enabled arc-metrics-firewall.service loads the rules before K3s. All four HTTP requests from monitor-01 succeeded; all four requests from pve timed out. Reboot persistence, drop counters after negative tests, and pod-network isolation remain unverified. Historical job counters and duration histograms are collected from listeners; statistics only cover observed samples. Lenovo reported registered=0 and idle=1; retain raw values and investigate rather than force consistency. The legacy Docker observer cannot observe containerd pods. See [runner runbook](../github-actions-runners.md).

## Live inventory before ARC instrumentation

On monitor-01:

```bash
curl -fsS http://127.0.0.1:9090/api/v1/targets | jq '.data.activeTargets[] | {job:.labels.job, scrapeUrl, health, lastError}'
curl -fsS http://127.0.0.1:9090/api/v1/label/__name__/values | jq -r '.data[] | select(test("^(gha_|kube_|kubernetes_|k3s_|apiserver_)"))'
```

On each K3s host, using its authorized kubectl context:

```bash
kubectl get nodes -o wide
kubectl get autoscalingrunnersets -A
kubectl get ephemeralrunners -A
kubectl get pods -A
kubectl get svc -A
kubectl top nodes
kubectl top pods -A
docker ps --format '{{.Names}}'
```

The ARC rows distinguish controller/listener health, desired/registered/busy/idle runner counts (where actually exported), pending ephemeral runners, running listeners, job outcome counts and execution latency. Zero ephemeral runners is healthy when demand and minimum are zero. Do not expose Kubernetes API or metrics endpoints broadly, and do not export job secrets or credentials. Pause only confirmed obsolete Kuma checks and intentional LLM outage notifications if desired; retain LLM metrics configuration and history.

## Structural validation

```bash
python3 - <<'PY'
import json
from pathlib import Path
d = json.loads(Path("docs/services/dashboards/infra-overview.json").read_text())
assert "elements" in d and "layout" in d and "panels" not in d
refs = [i["spec"]["element"]["name"] for r in d["layout"]["spec"]["rows"] for i in r["spec"]["layout"]["spec"]["items"]]
assert len(refs) == len(set(refs)) == len(d["elements"])
assert set(refs) == set(d["elements"])
ids = [p["spec"]["id"] for p in d["elements"].values()]
assert len(ids) == len(set(ids))
assert all(f"panel-{i}" in d["elements"] for i in range(40,48))
print("Grafana V2 structural checks passed")
PY
```

**Operator validation (2026-11-30):** the initial 83-panel dashboard was imported into live Grafana and rendered successfully. Lenovo outcome panels initially showed No Data; both scrape targets were UP and no completed-job series existed. After the operator ran jobs on the Lenovo ARC pool, the raw completion and duration metrics populated. The rolling queries initially missed counters first observed at one, producing zero increases and NaN p95. A subsequent operator query confirmed six successes, one failure, cumulative p95 339 seconds and mean 124.714 seconds. The revised 91-panel model preserves rolling 24-hour statistics and adds four explicitly labeled listener-lifetime panels per pool. Lifetime outcome counts use a healthy-scrape-gated zero fallback; lifetime p95 remains absent without observations. The revised model has not yet been imported into live Grafana. No exporter restart was needed. This does not independently establish that the registered/idle gauge discrepancy cleared. Alert reconciliation, Streaming Docker instrumentation, retired exporter cleanup and Lenovo Metrics Server remain follow-ups. Restricted central ARC scraping passed the point-in-time tests above. Do not delete legacy scrape jobs until their remaining consumers have been inventoried.
