# User Ratings Graph Screen

**Route:** `/graph/[targetPublicKey]`

## What It Shows

Graph visualization of rating records from a selected identity.

## Utility

- View the Web of Trust network around a specific user
- Evaluate connection depth and reliability

## Flow

- Graph data fetched on-demand from Homservers
- Explicit depth and request limits prevent unbounded reads
- Missing records treated as unavailable

## Access

Login required.

---

## References

- [network.md](../network.md#graph-screen)
