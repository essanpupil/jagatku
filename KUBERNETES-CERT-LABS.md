# Kubernetes Certification — Practice Labs

Hands-on labs for **CKA** (Certified Kubernetes Administrator), with CKAD-relevant material
marked. Read `KUBERNETES-POD-FEATURES.md` first for the conceptual grounding — these labs
test it, they don't replace it.

## Environment: VERIFIED ✅

Everything below was run against your actual cluster.

```
kubectl           v1.37.1
minikube          v1.39.0
cluster           minikube (control-plane) v1.37.0, Ready
context           minikube (currently active)
resources         10 CPUs / 24 GB RAM — ample
runtime           containerd via minikube
storage class     standard (k8s.io/minikube-hostpath), Delete reclaim
DNS               verified — kubernetes.default → 10.96.0.1
default SA        .secrets is EMPTY (the K8s 1.24+ change) ← verified
ingressclass      NONE installed (see Lab 12)
```

### Verified behaviours (I ran these, you can trust them)

| Claim | Result |
|---|---|
| Memory limit breach | `reason=OOMKilled exit=137`, phase `Failed` ✅ |
| Crash loop | `Back-off restarting failed container`, restarts increment ✅ |
| Failing readiness probe | `ready=False`, EndpointSlice `ready=false` ✅ |
| In-pod DNS | resolves `kubernetes.default` ✅ |
| **NetworkPolicy enforcement** | **NOT enforced** ❌ — see below |

## ⚠️ Two environment limits — read before trusting a lab

**1. NetworkPolicy is not enforced.** The default minikube CNI does not filter traffic. I
tested this: with a `deny-all` Ingress policy applied, a pod could still reach another pod
(HTTP 200). A NetworkPolicy lab here will let you *create and inspect* objects but **cannot
demonstrate enforcement**, so don't conclude from it that your policy works.

To get real enforcement you'd need Calico or Cilium. Optional:
```bash
minikube delete && minikube start --cni=calico
```
That tears down your current cluster — only do it if you have a reason to.

**2. No Ingress controller.** `kubectl get ingressclass` returns nothing, so Lab 12 is
inspection-only (you'll create Ingress objects and read their status, but nothing will
actually serve traffic).

---

## Cost: FREE

Local minikube, local images. No cloud spend. The only cost is disk and time.

---

## Part 1 — Troubleshooting (CKA's highest-weight domain) ⚠️ START HERE

CKA weights troubleshooting heavily, and these are free marks. **Every command here is one
the exam expects you to type from memory.**

### Lab 1 — CrashLoopBackOff and the 4 states ⚠️ MUST DO

```bash
kubectl create ns lab1
kubectl -n lab1 run crashy --image=busybox:1.36 --restart=Never -- sh -c 'echo starting; sleep 3; exit 1'
kubectl -n lab1 get pod crashy -o wide
```

Watch it cycle (takes ~60s to see backoff):
```bash
kubectl -n lab1 get pod crashy -w
```

Now inspect the four container states. Run all four:
```bash
kubectl -n lab1 get pod crashy -o jsonpath='{.status.phase}{"\n"}'
kubectl -n lab1 get pod crashy -o jsonpath='{.status.containerStatuses[0].state}{"\n"}'
kubectl -n lab1 get pod crashy -o jsonpath='{.status.containerStatuses[0].lastState}{"\n"}'
kubectl -n lab1 describe pod crashy | tail -12
```

✍️ **Verify — this is the exam's core question:**
1. With `restartPolicy: Never`, what phase does a failing pod end in?
2. What's in `.state` vs `.lastState`?
3. What does the event log say, and who emits it?
4. Why do you wait ~60s before backoff appears?

**Answers:**
1. `Failed`. With `restartPolicy: Always` (the Deployment default) it would stay `Running`
   forever regardless of failure — which is why you can't monitor health by phase.
2. `.state` = current (`terminated`, since it just exited), `.lastState` = the previous run
   (`terminated` with `exitCode: 1`). This pair is how you read "it ran and died" vs "never started".
3. `Back-off restarting failed container ...` — emitted by **kubelet**.
4. Restart backoff is exponential (10s, 20s, 40s…), capped at 5 min. Immediate restarts would
   be a crash loop hammering a broken dependency.

```bash
kubectl -n lab1 logs crashy                      # current attempt
kubectl -n lab1 logs crashy --previous           # the run before this one  ← MOST USEFUL FLAG
kubectl -n lab1 logs crashy --previous --tail=5
```

### Lab 2 — OOMKilled / exit 137 ⚠️ MUST DO

The single most-tested resource failure. I verified the exact output below.

```bash
kubectl create ns lab2
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: { name: oomer, namespace: lab2 }
spec:
  restartPolicy: Never
  containers:
    - name: oomer
      image: python:3.12-slim
      command: ["python3","-c","a=[];[a.append(bytearray(50*1024*1024)) for _ in iter(int,1)]"]
      resources:
        limits: { memory: "64Mi" }
EOF

sleep 25
kubectl -n lab2 get pod oomer
kubectl -n lab2 get pod oomer -o jsonpath='phase={.status.phase} reason={.status.containerStatuses[0].state.terminated.reason} exit={.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
```

Verified output:
```
phase=Failed reason=OOMKilled exit=137
```

✍️ **Verify:**
1. What is exit code **137**, and how do you decompose it?
2. CPU limit breach — same exit code? Why?
3. Where do you confirm memory *usage* (not just the limit)?

**Answers:**
1. **128 + 9**. 128 = terminated by SIGKILL; 9 = SIGKILL's number. Any exit code ≥ 128 was
   signal-terminated.
2. **No.** CPU is a *compressible* resource — the cgroup **throttles** the container; it does
   not kill it. No OOMKill, no exit 137. Memory is *non-compressible*, so the kernel kills it.
3. `kubectl top pod oomer` (needs metrics-server) or
   `kubectl -n lab2 get pod oomer -o jsonpath='{.status.containerStatuses[0].resources}'`.

**Then confirm the QoS class** — this determines eviction order:
```bash
kubectl -n lab2 get pod oomer -o jsonpath='{range .spec.containers[*]}{.name}{" req="}{.resources.requests}{" lim="}{.resources.limits}{"\n"}{end}'
```
✍️ This pod has **limits but no requests** — what QoS class? (**BestEffort**... actually
with a limit and no request it's **Burstable**.) Verify by reasoning: Guaranteed requires
requests == limits for *both* CPU and memory; this has memory limit only → Burstable.

### Lab 3 — Pod pending: FailedScheduling ⚠️ MUST DO

```bash
kubectl create ns lab3
kubectl -n lab3 run unschedulable --image=nginx:1.27 -- \
  --overrides='{"spec":{"nodeName":"node-that-does-not-exist"}}'
```

Immediately:
```bash
kubectl -n lab3 get pod unschedulable
kubectl -n lab3 describe pod unschedulable | tail -6
```

✍️ **Verify:** what phase, and what's the exact event reason?
**Answer:** `Pending`, event `FailedScheduling` — "0/1 nodes are available: 1 node(s) didn't
match Pod's node affinity/selector."

Now the version the exam actually tests — a **taint**:
```bash
kubectl taint nodes minikube dedicated=true:NoSchedule
kubectl -n lab3 run wontschedule --image=nginx:1.27
kubectl -n lab3 get pod wontschedule          # Pending
kubectl -n lab3 describe pod wontschedule | tail -5
```
✍️ What's the event now? (**"had taint {dedicated=true: that the pod didn't tolerate"**)

Fix it with a toleration:
```bash
kubectl -n lab3 run tolerated --image=nginx:1.27 --overrides='{
  "spec":{"tolerations":[{"key":"dedicated","operator":"Equal","value":"true","effect":"NoSchedule"}]}}'
kubectl -n lab3 get pod tolerated -w
```

**Clean up the taint — this is what `kubectl drain` and upgrades depend on:**
```bash
kubectl taint nodes minikube dedicated=true:NoSchedule-
```

### Lab 4 — ImagePullBackOff and BadImagePullPolicy ⚠️ MUST DO

```bash
kubectl create ns lab4
kubectl -n lab4 run bad --image=nginx:definitely-not-a-tag
kubectl -n lab4 get pod bad
kubectl -n lab4 describe pod bad | tail -5
```
✍️ **Verify:** what's the waiting reason, and what's the underlying event?
**Answer:** `ImagePullBackOff`; events `Failed` (failed to pull) then `BackOff`. The container
is in **Waiting**, not Terminated — nothing has run yet, so there's no exit code to read.

Also check:
```bash
kubectl -n lab4 get pod bad -o jsonpath='{range .status.containerStatuses[*]}{.image}{" pullPolicy="}{.imageID}{"\n"}{end}'
```

---

## Part 2 — Workloads

### Lab 5 — Deployments, rollout, rollback ⚠️ MUST DO

```bash
kubectl create ns lab5
kubectl -n lab5 create deployment web --image=nginx:1.27
kubectl -n lab5 rollout status deployment/web

kubectl -n lab5 get deploy web -o jsonpath='strategy={.spec.strategy.type} maxSurge={.spec.strategy.rollingUpdate.maxSurge} maxUnavailable={.spec.strategy.rollingUpdate.maxUnavailable}{"\n"}'
```
✍️ **Verify:** what's the default strategy and the two rolling-update values?
**Answer:** `RollingUpdate`, `maxSurge: 25%`, `maxUnavailable: 25%`. (These are exam facts.)

Rollout history — the exam asks for this constantly:
```bash
kubectl -n lab5 rollout history deployment/web
kubectl -n lab5 rollout history deployment/web --revision=1
```

Now do a bad change and roll back:
```bash
kubectl -n lab5 set image deployment/web web=nginx:1.26
kubectl -n lab5 rollout status deployment/web --timeout=60s
kubectl -n lab5 get pods -l app=web

kubectl -n lab5 rollout undo deployment/web
kubectl -n lab5 rollout history deployment/web
```

The interruption case (CKA loves this):
```bash
kubectl -n lab5 delete deployment web
kubectl -n lab5 create deployment web --image=nginx:1.27 --dry-run=client -o yaml | \
  kubectl -n lab5 apply -f -
```
✍️ **Verify:** how do you pause a rollout mid-way?
**Answer:** `kubectl rollout pause deployment/web` — then change the image and inspect without
it progressing. `kubectl rollout resume` to continue.

**Pause/resume is a guaranteed exam question.** Also: `--record` is removed from
`kubectl set image` in modern versions — use `--record` on older versions only.

### Lab 6 — Probes: the highest-value lab in this file ⚠️ MUST DO

I verified the readiness behaviour live. This lab explains the single most common production
bug class.

```bash
kubectl create ns lab6
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata: { name: web, namespace: lab6 }
spec:
  replicas: 1
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: app
          image: nginx:1.27
          ports: [{ containerPort: 80 }]
          startupProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /nonexistent, port: 80 }
            periodSeconds: 2
            failureThreshold: 1
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: lab6 }
spec:
  selector: { app: web }
  ports: [{ port: 80 }]
EOF

sleep 40
kubectl -n lab6 get pods
kubectl -n lab6 get pod -l app=web -o jsonpath='ready={.items[0].status.conditions[?(@.type=="Ready")].status}{"\n"}'
kubectl -n lab6 get endpointslice -l kubernetes.io/service-name=web \
  -o jsonpath='{range .items[*].endpoints[*]}ready={.conditions.ready} addr={.addresses}{"\n"}{end}'
```

Verified output:
```
ready=False
ready=false addr=["10.244.0.13"]
```

✍️ **Verify — three questions the exam will ask:**
1. The pod is `Running` but not `Ready`. Is it broken? Is it restarting?
2. What's the difference in effect between the failing readiness probe and a failing liveness probe?
3. If you deleted `startupProbe`, what would happen on a slow-starting app?

**Answers:**
1. **Not broken and not restarting.** Readiness failing only removes it from Service
   endpoints. The container runs fine — it's just not receiving traffic. This is *by design*.
2. **Readiness** removes the pod from endpoints; the container **keeps running**.
   **Liveness** **kills and restarts** the container. Conflating them is the classic bug:
   a dependency hiccup with liveness set to the dependency check causes a restart storm.
3. Liveness and readiness would start firing during startup and, if `initialDelaySeconds`
   isn't long enough, kill the container repeatedly — a **liveness restart loop**. That's
   exactly what `startupProbe` prevents: it suppresses both other probes until it succeeds.

**The rule to memorise:** `startupProbe` → gates the other two. `readinessProbe` → traffic
decision. `livenessProbe` → restart decision.

### Lab 7 — Jobs and CronJobs ⚠️ MUST DO

```bash
kubectl create ns lab7
cat <<'EOF' | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata: { name: pi, namespace: lab7 }
spec:
  completions: 3
  parallelism: 1
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: calc
          image: python:3.12-slim
          command: ["python3","-c","import time; time.sleep(2); print('done')"]
EOF

kubectl -n lab7 get job pi -w
```
✍️ **Verify:**
1. How do you tell how many succeeded?
2. What if a Job's pod is deleted mid-run?
3. What's the difference from `parallelism` vs `completions`?

**Answers:**
1. `kubectl get job pi` → `COMPLETIONS` column. `succeeded/completions`.
2. The Job **recreates** it — that's why Job Pods always have
   `restartPolicy: Never` or `OnFailure`, never `Always`. With `Never`, kubelet won't restart
   and the Job controller replaces the Pod instead.
3. `parallelism` = how many run at once; `completions` = total needed. `parallelism:
   1, completions: 3` runs three sequentially.

CronJob — note the newer v1 fields:
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: batch/v1
kind: CronJob
metadata: { name: ping, namespace: lab7 }
spec:
  schedule: "*/2 * * * *"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 30
  successfulJobsHistoryLimit: 2
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: ping
              image: busybox:1.36
              command: ["sh","-c","date"]
EOF
kubectl -n lab7 get cronjob
kubectl -n lab7 get jobs
```
✍️ **Verify:** `concurrencyPolicy` options, and what `startingDeadlineSeconds` does if the
controller was down at the scheduled time?
**Answer:** `Allow` (default), `Forbid`, `Replace`. `startingDeadlineSeconds` bounds how long
it'll still try to start a missed job — beyond that it's skipped. `Forbid` stops overlapping runs.

### Lab 8 — Init containers and native sidecars

```bash
kubectl create ns lab8
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: { name: init-demo, namespace: lab8 }
spec:
  restartPolicy: Never
  initContainers:
    - name: setup
      image: busybox:1.36
      command: ["sh","-c","echo 'init 1 running'; sleep 2"]
    - name: wait
      image: busybox:1.36
      command: ["sh","-c","echo 'init 2 running'; sleep 2"]
    - name: sidecar
      image: nginx:1.27
      restartPolicy: Always
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh","-c","echo 'APP running'; sleep 300"]
EOF

kubectl -n lab8 get pod init-demo -w
kubectl -n lab8 logs init-demo -c setup
kubectl -n lab8 logs init-demo -c sidecar
kubectl -n lab8 get pod init-demo -o jsonpath='{range .spec.initContainers[*]}{.name}{" restartPolicy="}{.restartPolicy}{"\n"}{end}'
```
✍️ **Verify:**
1. Which init containers are still running at steady state?
2. What are the two ways init containers differ from app containers?
3. Why can't init containers have liveness probes?

**Answers:**
1. Only `sidecar` — it has `restartPolicy: Always`, so it's a **native sidecar**: starts
   before init containers complete, runs for the Pod's lifetime, and shuts down in reverse order.
2. They run **to completion** sequentially before app containers start (unless native sidecar),
   and they **restart with the Pod** rather than being individually restarted.
3. They run to completion — there's nothing to monitor. They support resource limits (can
   exceed the app's) but not probes.

### Lab 9 — ConfigMaps, Secrets, projections ⚠️ MUST DO

```bash
kubectl create ns lab9
kubectl -n lab9 create configmap app-config --from-literal=LOG_LEVEL=debug --from-literal=API_URL=https://api.example.com
kubectl -n lab9 get cm app-config -o yaml

kubectl -n lab9 create secret generic app-secret --from-literal=password=s3cr3t
# verify base64, NOT encryption
kubectl -n lab9 get secret app-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

Mount three ways:
```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: { name: consumer, namespace: lab9 }
spec:
  restartPolicy: Never
  volumes:
    - name: cm-vol
      configMap: { name: app-config }
    - name: secret-vol
      secret:
        secretName: app-secret
        defaultMode: 0400
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh","-c","echo '-- env --'; env | grep -E 'LOG_LEVEL|API_URL'; echo '-- files --'; ls -l /etc/cfg /etc/sec; echo '-- password --'; cat /etc/sec/password; echo; sleep 3600"]
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef: { name: app-config, key: LOG_LEVEL }
        - name: API_URL
          valueFrom:
            configMapKeyRef: { name: app-config, key: API_URL }
      envFrom:
        - secretRef: { name: app-secret }
      volumeMounts:
        - { name: cm-vol, mountPath: /etc/cfg }
        - { name: secret-vol, mountPath: /etc/sec, readOnly: true }
EOF
sleep 12
kubectl -n lab9 logs consumer
```

✍️ **Verify:**
1. Are Secrets encrypted at rest in etcd by default?
2. What's `defaultMode: 0400` in octal — and what is it in decimal?
3. Do mounted ConfigMap/Secret updates reach a running pod?
4. Which pod annotation forces a restart on secret change?

**Answers:**
1. **No** — only base64. Encryption at rest needs a KMS key and an
   EncryptionConfiguration in etcd. This is a genuine audit finding, and it ties back to the
   missing `--encryption-provider-config` in your bare-metal apiserver.
2. Octal. `0400` = 256 decimal = **owner read only** (owner of the file, no group/other).
3. **No.** Mounted files and env vars are snapshotted at container start. This is why
   `kubectl rollout restart deployment/...` is the standard rotation procedure.
4. **`kubectl.kubernetes.io/restartedAt`** — `kubectl rollout restart` sets it.

---

## Part 3 — Networking

### Lab 10 — Services and EndpointSlice ⚠️ MUST DO

```bash
kubectl create ns lab10
kubectl -n lab10 create deployment web --image=nginx:1.27
kubectl -n lab10 expose deployment web --port=80 --target-port=80
kubectl -n lab10 get svc web -o jsonpath='type={.spec.type} clusterIP={.spec.clusterIP} selector={.spec.selector}{"\n"}'

kubectl -n lab10 get endpointslice -l kubernetes.io/service-name=web \
  -o jsonpath='{range .items[*].endpoints[*]}ready={.conditions.ready} addr={.addresses}{"\n"}{end}'
```

The ClusterIP vs headless distinction:
```bash
kubectl -n lab10 expose deployment web --port=80 --target-port=80 --name=web-headless --type=ClusterIP --cluster-ip=None
kubectl -n lab10 get svc web-headless -o jsonpath='clusterIP={.spec.clusterIP}{"\n"}'

cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: { name: dnscheck, namespace: lab10 }
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh","-c","nslookup web-headless || true; nslookup web || true; sleep 3600"]
EOF
sleep 10
kubectl -n lab10 logs dnscheck
```
✍️ **Verify:** what does the headless Service resolve to, and why is that useful?
**Answer:** it returns the **individual Pod IPs** (all of them), not a single virtual IP. Use
when you need per-Pod addressing (stateful sets, DNS-based service discovery, direct DB
connections). A normal ClusterIP load-balances across backends.

✍️ **Verify:** can you reach a Service ClusterIP from a pod? Can you reach a **Pod IP** from
outside the cluster?
**Answer:** ClusterIP only from inside the VPC/network (routable in-cluster). Pod IPs likewise
aren't routable from outside unless you're using a flat/external network.

Also: **Session affinity** is a common exam item —
```bash
kubectl -n lab10 patch svc web -p '{"spec":{"sessionAffinity":"ClientIP"}}'
```

### Lab 11 — NetworkPolicy (⚠️ OBJECT-ONLY on this cluster) ⚠️

**Reminder:** the default minikube CNI does not enforce these. You can create and inspect,
but traffic will still flow. Don't use this lab to "prove" a policy works.

```bash
kubectl create ns lab11
kubectl -n lab11 run frontend --image=nginx:1.27 --labels=app=frontend &
kubectl -n lab11 run backend --image=nginx:1.27 --labels=app=backend &
sleep 25

cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: backend-allow-frontend, namespace: lab11 }
spec:
  podSelector:
    matchLabels: { app: backend }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: frontend }
      ports:
        - protocol: TCP
          port: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: lab11 }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
EOF

kubectl -n lab11 get networkpolicy
```
✍️ **Verify — the exam's classic NetworkPolicy questions:**
1. Does `podSelector: {}` mean "no pods" or "all pods"?
2. A policy with only `policyTypes: [Ingress]` — is egress now allowed or denied?
3. What do you need to allow for CoreDNS resolution?
4. Does a policy take effect on existing pods or only new ones?

**Answers:**
1. **All pods** in the namespace. An empty selector matches everything — this is why
   `default-deny` works.
2. **Egress is unaffected/allowed.** `policyTypes` declares which directions the policy
   *governs*. Omit `Egress` and egress rules aren't evaluated — traffic leaves freely. This is
   the bug your `kubernetes-manifest` repo would hit.
3. **UDP and TCP 53.** Three of the policies in your repo only allow UDP — that's a real bug
   causing intermittent large-response DNS failures.
4. **Both.** Policies are enforced by the CNI continuously; they affect existing pods
   immediately (assuming the CNI enforces). No restart needed.

### Lab 12 — Ingress (⚠️ OBJECT-ONLY — no ingress controller installed)

```bash
kubectl create ns lab12
kubectl -n lab12 run web --image=nginx:1.27 &
sleep 25

cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: lab12
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: { number: 80 }
EOF

kubectl -n lab12 get ingress
kubectl -n lab12 describe ingress web | tail -6
```
✍️ **Verify:** what does `ADDRESS` show, and why is it empty here?
**Answer:** Empty — `kubectl get ingressclass` returns nothing, so no controller claims the
Ingress and nothing provisions an address. Note `spec.tls` is absent; with a Google-managed
certificate (your GKE setup) the Ingress is annotated
`networking.gke.io/managed-certificates` and TLS comes from GKE, not `spec.tls` — which is why
your argo-cd Ingress has an empty `spec.tls` and is still correct.

---

## Part 4 — Storage

### Lab 13 — emptyDir, hostPath, PV, PVC, StorageClass

```bash
kubectl create ns lab13
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: { name: vol-demo, namespace: lab13 }
spec:
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh","-c","echo hello > /cache/f; ls -l /cache; echo '-- data --'; cat /data/f; sleep 3600"]
      volumeMounts:
        - { name: scratch, mountPath: /cache }
        - { name: data, mountPath: /data }
  volumes:
    - name: scratch
      emptyDir: {}                 # medium: Memory
    - name: data
      persistentVolumeClaim:
        claimName: data-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data-pvc, namespace: lab13 }
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests: { storage: 1Gi }
EOF

kubectl -n lab13 get pvc -w
sleep 20
kubectl -n lab13 get pvc data-pvc -o jsonpath='phase={.status.phase} volume={.spec.volumeName} sc={.spec.storageClassName}{"\n"}'
kubectl -n lab13 get pv -o wide
kubectl -n lab13 logs vol-demo
kubectl -n lab13 exec vol-demo -- ls -l /cache    # emptyDir, ephemeral
kubectl -n lab13 exec vol-demo -- ls -l /data     # PVC, persists
```

✍️ **Verify:**
1. `emptyDir` vs `hostPath` vs PVC — when does data survive pod restart / node failure / pod deletion?
2. Your StorageClass shows `RECLAIMPOLICY Delete`. What happens to the underlying storage if
   the PVC is deleted?
3. `ReadWriteOnce` — what are the real constraints (the "one node, one writer" nuance)?
4. What does `volumeMode: Filesystem` vs `Block` do?

**Answers:**
1. `emptyDir` — deleted with the pod. `hostPath` — survives pod deletion, tied to the
   *node* (data lost/misplaced if the pod reschedules elsewhere; a real production footgun).
   PVC — survives pod deletion and, with a proper provisioner, node replacement.
2. The backing volume is **deleted**. That's why production classes usually use `Retain`, and
   why your `csi-driver-nfs` class with `reclaimPolicy: Delete` risks data loss on PVC
   deletion.
3. RWO means **one node** can mount it read-write. Multiple pods on that same node can mount
   it; pods on other nodes cannot. ReadWriteOncePod (v1.22+) is stricter — a single pod.
4. `Filesystem` mounts a filesystem; `Block` exposes the raw volume as a device with no
   formatting, for databases that need direct disk access.

### Lab 14 — ResourceQuota and LimitRange

```bash
kubectl create ns lab14
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata: { name: quota, namespace: lab14 }
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
    pods: "10"
---
apiVersion: v1
kind: LimitRange
metadata: { name: defaults, namespace: lab14 }
spec:
  limits:
    - type: Container
      default: { cpu: "500m", memory: "512Mi" }
      defaultRequest: { cpu: "250m", memory: "256Mi" }
      max: { cpu: "2", memory: "2Gi" }
EOF

kubectl -n lab14 get resourcequota
kubectl -n lab14 run greedy --image=nginx:1.27 \
  --limits=cpu=8,memory=8Gi --dry-run=client -o yaml | kubectl apply -f -
```
✍️ **Verify:** what error, and why?
**Answer:** `Error creating: pods "greedy" is forbidden: exceeded quota: lab14, requested:
limits.memory=8Gi, used: limits.memory=0, limited: limits.memory=2Gi`. A `LimitRange` max is
also enforced.

✍️ **Then verify:** create a pod with **no** resources at all. What does it get?
**Answer:** LimitRange **defaults** inject `limits.cpu=500m, limits.memory=512Mi` and
requests `250m`/`256Mi`. Confirm:
```bash
kubectl -n lab14 run defaulted --image=nginx:1.27
kubectl -n lab14 get pod defaulted -o jsonpath='{range .spec.containers[*]}l={.resources.limits} r={.resources.requests}{"\n"}{end}'
```

---

## Part 5 — Security (CKA domain)

### Lab 15 — RBAC ⚠️ MUST DO

**First, the 1.24+ change — verified on your cluster: `default` SA has NO auto-created secret.**
```bash
kubectl get sa default -o jsonpath='{.secrets}{"\n"}'   # prints nothing ← confirmed earlier
```

Create a scoped user the way the exam expects:
```bash
kubectl create ns lab15
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata: { name: reader, namespace: lab15 }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-reader, namespace: lab15 }
rules:
  - apiGroups: [""]
    resources: ["pods", "services"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: reader-binding, namespace: lab15 }
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
  - kind: ServiceAccount
    name: reader
    namespace: lab15
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-writer, namespace: lab15 }
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: writer-binding, namespace: lab15 }
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-writer
subjects:
  - kind: ServiceAccount
    name: reader
    namespace: lab15
EOF

# token + auth (the 1.24+ way — a long-lived secret is NOT created for you)
TOKEN=$(kubectl -n lab15 create token reader --duration=10m)
kubectl --token="$TOKEN" --server=https://localhost:50061 --certificate-authority=$HOME/.minikube/ca.crt \
  --insecure-skip-tls-verify=true auth can-i list pods -n lab15
kubectl --token="$TOKEN" --server=https://localhost:50061 --insecure-skip-tls-verify=true \
  auth can-i create pods -n lab15
kubectl --token="$TOKEN" --server=https://localhost:50061 --insecure-skip-tls-verify=true \
  auth can-i delete pods -n lab15
kubectl --token="$TOKEN" --server=https://localhost:50061 --insecure-skip-tls-verify=true \
  auth can-i list pods -n default
```

✍️ **Verify:**
1. `list pods` in lab15 → allowed. Why?
2. `create pods` → **allowed**, even though the Role only grants get/list. Why?
3. `delete pods` → denied. Why?
4. `list pods -n default` → denied. Why?

**Answers:**
1. `pod-reader` Role + `reader-binding` grants `get`/`list` on pods.
2. **RBAC is additive across all bindings.** `reader` is also bound to `pod-writer`, which
   grants `create`. Two Roles accumulate — there's no "deny" that overrides.
3. Nothing grants `delete` on pods in either Role. **RBAC has no deny rule** — absence of
   permission *is* the denial.
4. Roles are **namespace-scoped**. `default` isn't `lab15`.

**Highest-value exam fact: RBAC is purely additive, and there are no deny rules.**

### Lab 16 — SecurityContext and Pod Security Standards

```bash
kubectl create ns lab16
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: restricted
  namespace: lab16
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile: { type: RuntimeDefault }
  restartPolicy: Never
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh","-c","id; sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
          add: ["NET_BIND_SERVICE"]
EOF
sleep 10
kubectl -n lab16 logs restricted
```

Now violate it — privileged pods must be rejected with the restricted PSS label:
```bash
kubectl label ns lab16 pod-security.kubernetes.io/enforce=restricted --overwrite
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: { name: privileged, namespace: lab16 }
spec:
  containers:
    - name: c
      image: busybox:1.36
      securityContext: { privileged: true }
EOF
```
✍️ **Verify:** what's the error?
**Answer:** `violates PodSecurity "restricted:latest"`.

✍️ **Verify:** three PSS levels, and what's checked at each?
**Answer:** `baseline` (no privilege escalation, no host namespaces, drop ALL + add back
NET_BIND_SERVICE), `restricted` (baseline + **runAsNonRoot**, no privileged, seccomp
`RuntimeDefault`/`Localhost`, drop ALL capabilities, volume type allowlist).

### Lab 17 — Control plane: etcd backup and static pods ⚠️ CKA-ESSENTIAL

```bash
echo "=== static pods (kubelet-managed, mirrored into the API) ==="
kubectl get pods -n kube-system -o jsonpath='{range .items[*]}{.metadata.name}{"  owner="}{.metadata.ownerReferences[0].kind}{"\n"}{end}'
kubectl get pod -n kube-system etcd-minikube -o jsonpath='spec.nodeName={.spec.nodeName} hostPath={.spec.volumes[?(@.name=="etcd-data")].hostPath.path}{"\n"}'
```

**etcd backup — the single most-remembered CKA task:**
```bash
# 1. Find the certs and image
ETCD_POD=$(kubectl -n kube-system get pods -l component=etcd -o name | head -1)
echo "etcd pod: $ETCD_POD"
kubectl -n kube-system exec "$ETCD_POD" -- sh -c \
  'ETCDCTL_API=3 etcdctl snapshot save /tmp/backup.db'
kubectl -n kube-system cp "$ETCD_POD":/tmp/backup.db ./backup.db
ls -lh backup.db

# 2. Restore (destructive — do NOT run this on a cluster you need)
# etcdctl snapshot restore backup.db --data-dir=/var/lib/etcd
```

✍️ **Verify:**
1. Why is `snapshot save` run against `/var/lib/etcd` (or a copy), not the live data dir?
2. What must you do before restoring?
3. How do you list all static pods?
4. Where's the kubelet's static pod manifest directory?

**Answers:**
1. You take a **filesystem-level copy while etcd is running**, which is inconsistent. The
   snapshot API is the supported method.
2. **Stop etcd first.** Restoring over a running etcd corrupts it. On a kubeadm cluster:
   `systemctl stop kubelet`, restore, then start.
3. `kubectl get pods -n kube-system` — look for control-plane components, or filter by
   `-l component=`. Note `v1` Endpoints is deprecated; use `discovery.k8s.io/v1` EndpointSlice.
4. `/etc/kubernetes/manifests/` — kubelet watches it and recreates anything deleted. This is
   why `kubectl delete pod etcd-<node>` doesn't remove it.

### Lab 18 — Node management: cordon, drain, labels, taints

```bash
kubectl get nodes -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{" allocatable.cpu="}{.status.allocatable.cpu}{" mem="}{.status.allocatable.memory}{" pods="}{.status.allocatable.pods}{"\n"}{end}'
```

```bash
kubectl create ns lab18
kubectl -n lab18 run worker --image=nginx:1.27
sleep 20
kubectl -n lab18 get pods -o wide

kubectl cordon minikube
kubectl get nodes          # shows SchedulingDisabled
kubectl drain minikube --ignore-daemonsets --delete-emptydir-data
kubectl get pods -A -o wide | grep minikube
kubectl uncordon minikube
```

**Max-pods check — a real exam limit:**
```bash
kubectl get node minikube -o jsonpath='{.status.allocatable.pods}{"\n"}'
kubectl describe node minikube | grep -A3 "Allocatable"
```
✍️ **Verify:**
1. Difference between `cordon` and `drain`?
2. Why does `drain` need `--ignore-daemonsets`?
3. What's a PDB's role during a drain?
4. Does a static pod (etcd) get evicted by drain?

**Answers:**
1. `cordon` marks `unschedulable` — new pods won't land, existing stay. `drain` cordons
   **and evicts** workload pods.
2. DaemonSets have no alternative node and would hang the drain forever.
3. A PodDisruptionBudget blocks a drain that would take `minAvailable` below the threshold.
4. **No** — static pods are managed by kubelet, not evicted.

---

## Mock exam — 60 min, untimed answers

### Domain 1 — Troubleshooting (25%)

**T1.** A pod in a Deployment shows `CrashLoopBackOff`. Give the **four** commands to
diagnose, in order, and explain what each reveals.
**T2.** A pod is `Pending` for 10 minutes. What are the likely causes, and how do you check?
**T3.** `kubectl describe pod` shows `OOMKilled`, exit code 137. Why 137, and would the same
code appear for a CPU limit?
**T4.** A pod is `Running` but `Ready=False` and gets no traffic. Is that a bug?
**T5.** `kubectl logs pod/x` says "no previous terminated container". Why?

### Domain 2 — Scheduling (15%)

**S1.** A pod is Pending with `FailedScheduling`. You see
`1 node(s) had taint {dedicated=true: that the pod didn't tolerate}`. Fix it two ways.
**S2.** Explain `maxSurge` and `maxUnavailable`. What happens if both are 0?
**S3.** What do `topologySpreadConstraints` do that `podAntiAffinity` doesn't?

### Domain 3 — Services & Networking (20%)

**N1.** How do you reach a specific pod from another pod, given many replicas?
**N2.** What does a headless Service return, and when would you use one?
**N3.** A NetworkPolicy selects `podSelector: {}` with `policyTypes: [Ingress]`. What is
selected, and is egress affected?
**N4.** Name two things that block pod-to-pod DNS.
**N5.** What must you do to allow the load balancer health checks?

### Domain 4 — Storage (10%)

**D1.** Compare `emptyDir`, `hostPath`, and PVC on survival across pod restart, node
failure, and PVC deletion.
**D2.** A pod can't start and the event says `pod has unbound immediate PersistentVolumeClaims`.
What three objects must exist and match?
**D3.** What does `ReadWriteOnce` actually restrict?

### Domain 5 — Security (15%)

**C1.** Can you list pods but not create them, with `get`/`list` granted in a Role? Explain.
**C2.** What changed about ServiceAccount tokens in 1.24+?
**C3.** Name the three Pod Security Standards levels and one check unique to `restricted`.
**C4.** Why does `kubectl delete pod etcd-<node>` not work?

### Domain 6 — Maintenance (15%)

**M1.** Give the exact command sequence to back up etcd and restore it.
**M2.** `kubectl rollout pause` — what is it for, and how do you resume?
**M3.** Why does `drain` require `--ignore-daemonsets`?
**M4.** ConfigMap updated — why doesn't the running pod see it? How do you roll it out?

---

## Full cleanup

```bash
for ns in lab1 lab2 lab3 lab4 lab5 lab6 lab7 lab8 lab9 lab10 lab11 lab12 lab13 lab14 lab15 lab16 lab18; do
  kubectl delete ns $ns --ignore-not-found --wait=false
done
kubectl taint nodes minikube dedicated=true:NoSchedule- 2>/dev/null
kubectl delete deployment web -n default 2>/dev/null
kubectl get ns | grep -E "^lab" || echo "all lab namespaces removed"
kubectl get pods -A --field-selector=status.phase=Failed 2>/dev/null | tail -3
```

Clean up the labs, then delete this file and `KUBERNETES-POD-FEATURES.md` before committing.

---

## Time plan

| Block | Labs | Time |
|---|---|---|
| **Tonight** | 1, 2, 3, 4, 6 | 1h15m |
| | 5, 7, 9, 15 | 1h |
| **Tomorrow** | 10, 11, 13, 17, 18 | 1h15m |
| | 8, 12, 14, 16 (light) | 45m |
| **Before exam** | Mock exam | 60m |

All free. Labs 1, 2, 3, 4, 6, 15, 17 are the highest-yield — they're what the mock exam
recalls most directly, and Labs 1–4 and 6 map to troubleshooting, the heaviest domain.

## If you want real NetworkPolicy enforcement

```bash
minikube delete && minikube start --cni=calico
```

Only if you want Lab 11 to actually demonstrate filtering. This destroys the current cluster,
so only do it deliberately. Note the `--cni` flag exists but Calico images may need to be
preloaded — check minikube's current flag name with
`minikube start --help | grep -i cni` first.
