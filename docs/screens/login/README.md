# Login Screens

**Route: `/login`**

## Index

- [Login Mode Selection](login.md)
- [New User Registration](new-user-screen.md)
- [Watch-Only Mode Screen](watch-only-mode-screen.md)
- [Full Login Screen](full-login-screen.md)

## Navigation Flows

### After Login Mode Selection

**Watch-Only Mode** provides access to public data:

- Ratings Feed
- User Ratings Graph

**Full Login** provides access to all features:

- Ratings Feed
- User Ratings Graph
- Publish Rating

### Post-Login Access

| Screen                    | Available via Watch-Only | Available via Full Login |
| ------------------------- | ------------------------ | ------------------------ |
| Ratings Feed Screen       | ✓                        | ✓                        |
| User Ratings Graph Screen | ✓                        | ✓                        |
| Publish Rating Screen     | ✗                        | ✓                        |

## References

- [network.md](../network.md)
- [data.md](../data.md)