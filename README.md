# harbor
| Sequence | Component                         | Role in Image Push                                     | Logs / Messages to Look For                                                     |
| -------- | --------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| 1        | **Docker Client**                 | Builds image, splits into layers, initiates HTTPS push | `Pushing layer`, `Waiting`, `TLS handshake`, slow upload per layer              |
| 2        | **Ingress / Load Balancer**       | Routes request to Harbor Core / Registry service       | `200 OK`, `502/504 timeout`, TLS handshake errors                               |
| 3        | **Harbor Core / API**             | Authenticates user, validates project permissions      | `POST /v2/project/repo/blobs/uploads/`, `401 Unauthorized`, `permission denied` |
| 4        | **Registry (StatefulSet)**        | Receives layer uploads, writes to storage              | `received blob`, `writing layer`, `error saving layer`                          |
| 5        | **Job Service (async)**           | Optional: triggers replication or GC jobs after push   | `Replication queued`, `Job started`, `Job finished`                             |
| 6        | **Database (Postgres)**           | Stores metadata about artifacts, tags, timestamps      | `INSERT INTO registry_artifact`, `UPDATE registry_artifact`                     |
| 7        | **Filebeat / Logging (Optional)** | Ships logs to ELK / logging system                     | Logs each push event with user/project info                                     |
| 8        | **Scanner / Notary (Optional)**   | Vulnerability scan or signing triggered after push     | `Scan job started`, `Scan finished`, `Signature applied`                        |

Image push workflow
==
```
Harbor Core / API => Logs authentication and authorization events.
[INFO] User 'john.doe' authenticated successfully
[INFO] Validated project permissions for 'project/myapp'
[ERROR] 401 Unauthorized for blob upload
```
Registry
==
```
time="2026-01-18T12:45:01Z" level=info msg="received blob: sha256:xyz123"
time="2026-01-18T12:45:10Z" level=info msg="writing layer /storage/.../sha256/xyz123"
time="2026-01-18T12:46:20Z" level=error msg="failed to write layer: disk I/O timeout"
```

Job Service
==
```
Tracks async jobs like replication, GC, or scanner triggers.
[INFO] Job 'replicate/project/myapp' queued
[INFO] Job 'replicate/project/myapp' finished
```

Database
==
```
INSERT INTO registry_artifact (repo_id, digest, size, uploaded_by, push_time)
```
- Stores metadata for artifacts.
- Not directly visible in logs, but Core logs may show DB errors.

Filebeat / Logging
==
```
{"user":"john.doe","project":"myapp","action":"push","artifact_digest":"sha256:abc123"}
Sends structured logs to ELK/Kibana for auditing.
```

Scanner
==
```
[INFO] Trivy scan started for myapp:1.0
[INFO] Scan finished, vulnerabilities found: 0
[INFO] Notary signature applied
```

```
Docker Client
   |
   v
Ingress / Load Balancer
   |
   v
Harbor Core / API
   |
   v
Registry (StatefulSet) --> Storage (PVC)
   |
   v
Job Service (async) --> Scanner / Notary
   |
   v
Database (metadata)
   |
   v
Filebeat / ELK (optional)
```

Summary
==
```
“During a Harbor image push: the Docker client uploads image layers via HTTPS through the ingress to Harbor Core, 
which authenticates the user. 
The Registry stores the layers in persistent storage S3. 
After successful push, Job Service may trigger replication, vulnerability scanning, and signing. 
Database updates metadata, and optional Filebeat/ELK logs the event. 
Each component logs specific events that help troubleshoot slow or failed pushes.”
```

```
“During a Harbor image pull, the Docker client requests layers through the ingress to Harbor Core,
which authenticates and checks project permissions.
The Registry serves the requested layers from persistent storage.
Database reads artifact metadata, optional Filebeat ships logs, and scanners are not involved during pull.”
No Job Service involvement – scanning, replication, signing only happen on push.
```

```
“When an image is pushed to Harbor, the Registry stores the layers and Core inserts artifact metadata into the database.
Harbor Core then creates a ‘job’ record in the job table for scanning, replication, or signing.
The Job Service continuously polls the database for pending jobs, picks up the new job, executes it, updates status, and logs progress.
This decouples image push from async processing and allows horizontal scaling of Job Service.”
```

```
Docker Client
   |
   v
Registry StatefulSet
   | (write layers)
   v
Harbor Database (artifact metadata inserted) => Harbor core inserts the artifacts and also inserts a job.
   |
   v
Harbor Core / API creates Job (type: IMAGE_SCAN)    
   |
   v
Job Service polls DB for PENDING jobs (polls postgres database to find new jobs)
   |
   v
Job Service executes scan / replication / signing (if new job is found and logs the progress)
   |
   v
Job status updated + logs sent filebeat.
```

