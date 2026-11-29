# Publish Rating Screen

**Route:** `/publish`

## What It Shows

Form to create and submit a new rating record.

## Utility

- Evaluate a counterpart or arbitrator by signing a rating

## Use Case

Users in full login mode who want to contribute to the Web of Trust.

## Access

Must be logged in with full login mode (private key/seed).

## Form Fields

1. **Target Identity**: Public key or npub of the user being evaluated
2. **Rating**: Positive or negative indicator - marks the person as trustworthy or not
3. **Business Relationship**: Whether the evaluator had business with the target
4. **Written Explanation**: Required free text context for the rating

## Flow

1. User enters target identity (pubkey/npub)
2. System validates identity format
3. User fills out rating details - rating field marks person as trustworthy or not
4. User submits; SDK handles authentication and HTTP write to user's Homserver
5. SSE subscription updates affected screens

---

## References

- [network.md](../network.md#communication-choices)
