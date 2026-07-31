# ADR-0002: Single Node Cluster

## Status

Accepted

## Context

The lab is running on a single Contabo VPS.

## Decision

We accept that the Kubernetes cluster has a single point of failure.

## Consequences

Advantages:

- Low cost
- Simple architecture
- Easy maintenance

Disadvantages:

- No High Availability
- VPS failure means cluster downtime

Future:

The architecture should allow migration to a multi-node cluster.