Java app random restarts — likely K8s-related causes:

1) **OOMKilled on the app container**:
   - JVM heap (`-Xmx=1000M`) ~ ≈954Mi. Add metaspace, direct buffers, thread stacks, JIT, plus app off-heap usage — total can exceed container memory **limit (1500Mi)** under load.
   - Other sidecars (logrotate, fluentd, mongos) consume memory inside the same pod; the **pod-level cgroup** competes for the same node resources.

   Actions:
   - Raise limit to e.g. 2Gi–2.5Gi; set `-XX:MaxRAMPercentage` or `-Xmx` to ~60–70% of the container limit.
   - Right-size **requests** to avoid CPU starvation; ensure `requests < limits` where appropriate.

2) **Probe failures (CrashLoopBackOff)**:
   - Liveness/readiness probes too strict (low `timeoutSeconds`, `failureThreshold` or short `periodSeconds`).
   - Start-up time of JVM > probe grace (`initialDelaySeconds` / `startupProbe`).

   Actions: add a `startupProbe`; relax probe thresholds; add exponential backoff on readiness endpoints.

3) **CPU throttling or starvation**:
   - CPU **request 1000m** may be too low during warmup/GC; if GC cannot progress, app may appear unhealthy.
   - Increase CPU limit (e.g., to 3000m) or use `Burstable` QoS; pin GC threads reasonably.

4) **Node pressure/eviction / ephemeral-storage exhaustion**:
   - Fluentd or app logs fill `/var/log` → **Evicted** due to disk pressure.
   - Set per-container `ephemeral-storage` requests/limits, inspect `kubectl describe node` & events.

5) **Config/secret reload crashes**:
   - Rolling mounts (ConfigMap/Secret) without reload handling causes NPEs; bake config or implement hot-reload.

Always confirm with:
- `kubectl describe pod`, `kubectl get events`, and previous logs; check `reason: OOMKilled` or `BackOff`.
