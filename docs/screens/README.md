# Screen Specifications

## Index

- [Login Screens](login/README.md)
  - [Login Mode Selection](login/login.md)
  - [Watch-Only Mode Screen](login/watch-only-mode-screen.md)
  - [Full Login Screen](login/full-login-screen.md)
- [Ratings Feed Screen](ratings-feed-screen.md)
- [User Ratings Graph Screen](ratings-graph-screen.md)
- [Publish Rating Screen](publish-rating-screen.md)
- [Drawer Navigation](drawer.md)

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

| Screen | Available via Watch-Only | Available via Full Login |
| ------ | ---------------------- | ------------------------ |
| Ratings Feed Screen | ✓ | ✓ |
| User Ratings Graph Screen | ✓ | ✓ |
| Publish Rating Screen | ✗ | ✓ |

## Access Rules by Screen

| Screen | Required Role |
| ------ | -------------- |
| Login Mode Selection | None (public access) |
| Watch-Only Mode Screen | None (public access) |
| Full Login Screen | None (public access, but requires credential entry to operate) |
| Ratings Feed Screen | Login required |
| User Ratings Graph Screen | Login required |
| Publish Rating Screen | Full login (private key/seed) |
| Drawer Navigation | Login required (Watch-Only or Full) |

**Note:** The drawer opens showing the profile header + navigation options. The initial screen is Feed. Screen switching occurs via the User Management Modal.

---

## References

- [network.md](../network.md)