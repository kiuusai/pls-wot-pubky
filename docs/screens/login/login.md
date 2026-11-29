# Login Mode Selection Screen

## Purpose

Allows the user to choose between the two login modes: watch-only or full login. Also provides the option to create a new user account.

## Input

- Selection of login mode:
  - Watch-Only Mode
  - Full Login Mode
  - Create New User (flow to be created later)

## Utility

- Determines the user's access level and capabilities within the app
- Routes the user to the appropriate login flow based on selection

## Flow

1. User selects one of the available options

2. Based on selection:
   - **Watch-Only** → Direct to Watch-Only Mode Screen (public data access)
   - **Full Login** → Direct to Full Login Screen (requires private key/seed)
   - **Create New User** → Flow to be created later

## Post-Login Access

| Screen | Available via Watch-Only | Available via Full Login |
| ------ | ---------------------- | ------------------------ |
| Ratings Feed Screen | ✓ | ✓ |
| User Ratings Graph Screen | ✓ | ✓ |
| Publish Rating Screen | ✗ | ✓ |

## Access

- Public screen - no login required to make a selection

## References

- [network.md](../network.md)
- [data.md](../data.md)