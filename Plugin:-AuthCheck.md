# AuthCheck

The AuthCheck plugin ensures users with certain hostmasks cannot join the channel before properly identifying with Services.

## Configuration

AuthCheck has a few configuration options, they are found in the configuration documentation in the sidebar.

## Commands

All commands for AuthCheck are prefixed with 'authcheck', AuthCheck listens to the following options:

- `authcheck exempt <hostmask>`: temporarily exempt a hostmask from being kicked/banned.  
- `authcheck info`: Reply with information about the current configuration.

Users can message the bot themselves with `/msg botname !authcheck bypass` to automatically bypass the restriction.