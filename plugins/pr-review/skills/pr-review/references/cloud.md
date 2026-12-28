# Azure and AWS infrastructure, pipeline and container checklist

## Identity and secrets
- Secret, key or connection string in code, IaC, pipeline YAML, image or logs.
- Access key or shared key where a managed identity or IAM role fits.
- Wildcard action or resource in a policy; Owner, Contributor or `*:*` where a narrow role fits.
- Secret readable by a pipeline that builds untrusted pull requests.

## Exposure
- Storage, database, queue or key vault reachable from the public internet without need.
- Inbound rule open to `0.0.0.0/0` on a management or data port.
- TLS off or below 1.2; encryption at rest off.
- New public endpoint with no authentication, WAF or rate limit.

## Change safety
- Change that replaces or deletes a stateful resource (database, storage, queue).
- Resource with no delete lock, soft delete, backup or point-in-time restore where data lives.
- Deploy order that breaks the running version: schema before code, or code before schema.
- No rollback path: no slot swap, blue-green or previous-version redeploy.
- Environment value hard-coded in place of a parameter.

## Reliability
- Single instance or single zone for a service with an uptime target.
- Autoscale with no upper limit, or a limit below known peak load.
- No health probe, or a probe that passes while dependencies are down.
- Queue or topic consumer with no dead-letter path; handler not idempotent.
- No timeout on a function, job or outbound call.

## Observability
- New service with no logs, metrics or alerts routed to where on-call looks.
- No alert on failure rate, queue depth or dead-letter count.
- Log retention unset (unbounded cost) or too short for audit needs.

## Pipelines
- Third-party action or task pinned to a moving tag in place of a version or SHA.
- Production deploy with no approval or environment gate.
- Test, scan or migration step removed or set to continue on error.

## Containers
- Image runs as root; base image on `latest`.
- Build secret left in a layer.
- No resource limits.

## Cost
- SKU or instance size far above the stated load.
- Per-request or per-GB service on a hot path with no estimate.
