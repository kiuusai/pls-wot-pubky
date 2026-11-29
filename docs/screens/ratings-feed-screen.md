# Ratings Feed Screen

**Route:** `/feed`

## What It Shows

Paginated feed of rating records from users that the authenticated user follows.

## Utility

- Stay updated on new ratings from trusted contacts
- Discover new counterparts
- Also used for negative path updates (untrustful as well)

## Flow

- Feed updates via SSE events from followed Homservers
- Partial results displayed when some Homservers are unavailable

## Access

Login required.

---

## References

- [network.md](../network.md#ratings-table-feed)

- [Communication choices](../network.md#communication-choices)
