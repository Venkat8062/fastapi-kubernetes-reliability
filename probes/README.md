# Probes Deployment

This deployment introduces Kubernetes readiness and liveness probes
to distinguish between application process state and traffic readiness.

## Why This Exists
Without probes, Kubernetes routes traffic to any running pod,
even if the application is not safe to serve requests.

## What This Solves
- Prevents traffic to partially initialized pods
- Enables safe rolling updates
- Reduces blast radius during deployments
