# New User Registration Screen

## Purpose

Guides the user through the registration process to create a new account with a seed phrase.

**Route:** `/login/new-user`

## Input

- None required to start the process

## Utility

- Generates a new seed phrase for the user
- Verifies the user has securely stored the seed phrase
- Displays derived keys for Nostr compatibility

## Flow

### Step 1: Generation

- System generates 24-word seed phrase (mnemonic)
- Seed phrase is displayed to the user
- User is instructed to write down the 24 words on paper or another secure medium of their preference

### Step 2: Verification

- App asks user to verify they have stored the seed phrase
- User must re-enter 4 randomly selected words from the 24-word seed phrase
- Example format: "Enter words 4, 8, 15, and 22"

### Step 3: Result

Upon successful verification, the app displays:

- **npub** - Nostr public key
- **pubky id** - User's pubky identifier
- **nsec** (derived) - Nostr private key derived from the seed for compatibility

## Screen Order

The screen always follows this sequence:

**Generation** → **Verification** → **Result**

## Post-Login Access

| Screen                    | Available |
| ------------------------- | --------- |
| Ratings Feed Screen       | ✓         |
| User Ratings Graph Screen | ✓         |
| Publish Rating Screen     | ✓         |

## References

- [network.md](../network.md)
- [data.md](../data.md)
