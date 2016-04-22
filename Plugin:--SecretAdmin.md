# SecretAdmin

The SecretAdmin plugin allows for anonymous user-facing administrative actions. Other channel operators still can see your commands.

A few caveats this plugin has is that it requires the server to have STATUSMSG support, and it also listens to quiets regardless of whether the ircd supports it. 

## Configuration

SecretAdmin has no configuration options.

## Commands

All commands are triggered via channel-operator-level STATUSMSG. For example with `/notice @#channel !k baduser`

- (`k` | `kick`) `<nick>` `[reason]` - Kick `<nick>` with `[reason]` or default to fallback reason.  
- (`b` | `ban`) (`<nick>` | `<host>`) - Ban `<nick>` or `<host>` from the channel.  
- (`kb` | `kickban`) (`<nick>` | `<host>`) `[reason]` - An alias for kick+ban, kicking may fail if using a hostmask.  
- (`q` | `quiet`) (`<nick>` | `<host>`) - Silences the `<nick>` or `<host>` - requires the present ircd to support chanmode `+q`  
- (`ub` | `unban`) (`<nick>` | `<host>`) - Unbans `<nick>` or `<host>`  
- (`uq` | `unquiet`) (`<nick>` | `<host>`) - Unquiets `<nick>` or `<host>`  