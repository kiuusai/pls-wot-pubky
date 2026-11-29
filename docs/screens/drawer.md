# Drawer Navigation Screen

**Route:** N/A (persistent navigation drawer)

## Purpose

The Drawer is a persistent navigation component providing access to the main app screens. When opened, it displays:

1. **Profile Header** - Top section with current user information
2. **Navigation Options** - List of available screens
3. **User Management** - Modal for switching/logging out of accounts

## Structure

### Drawer Open State

When the drawer is open, the user sees simultaneously:

- **Profile Header** (at the top)
- **Navigation Options** (below the header)

### Profile Header (Top)

- Displays current user's photo
- User's full name
- Login type (Watch-Only or Full)
- **Action:** Clicking the header closes the drawer and opens the **User Management Modal**

### Navigation Options (Drawer Content)

| Option   | Route                 | Screen             | Description                                     |
| -------- | --------------------- | ------------------ | ----------------------------------------------- |
| Feed     | `/feed` (main screen) | **Initial Screen** | Displays ratings list                           |
| Graph    | `/graph`              | —                  | Visualizes ratings in graph format              |
| Settings | `/settings`           | —                  | App settings                                    |
| Publish  | `/publish`            | —                  | Create new rating (disabled in Watch-Only mode) |

### User Management Modal

**Trigger:** Click on profile header while drawer is open

#### Modal Content

1. **Connected Users List**
   - Each user entry displays:
     - Profile photo
     - Full name
     - Login type (Watch-Only or Full)
     - "Logout" button at the end of each item
   - **Action:** Clicking "Logout" removes that user and closes the modal

2. **Add New User**
   - "Add User" button (always last in the list)
   - **Action:** Navigates to login screen to connect a new account

## Navigation Flow

```
[App Access] → [Initial Screen: Feed] → [Open Drawer] → [View Profile Header + Options]

Case 1: Switch screen via drawer
  [Click navigation option] → [Selected screen loads]

Case 2: Manage users
  [Click Profile Header] → [User Management Modal] → [Select action]
```

## Access Rules

| Role                 | Drawer Access | Feed Access | Other Screens Access |
| -------------------- | ------------- | ----------- | -------------------- |
| None (not logged in) | ✗             | ✗           | ✗                    |
| Watch-Only           | ✓             | ✓           | ✓ (Publish disabled) |
| Full Login           | ✓             | ✓           | ✓ (all enabled)      |

**Note:** The drawer displays the Publish option but it remains disabled in Watch-Only mode.

## Cross References

- [Login Screens](login/README.md)
- [Ratings Feed Screen](ratings-feed-screen.md)
- [User Ratings Graph Screen](ratings-graph-screen.md)
- [Publish Rating Screen](publish-rating-screen.md)
