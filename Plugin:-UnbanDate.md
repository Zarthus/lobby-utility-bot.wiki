# UnbanDate

The UnbanDate plugin helps channel operators clear older channel bans.

## Configuration

The UnbanDate plugin has no configuration options.

## Commands

All UnbanDate commands are prefixed with `list`, and must be triggered via STATUSMSG (i.e. `/notice @#channel !list <command>`)

- `list clearbans`: Clear the entire banlist.
- `list unban <timespan>`: Clear bans older than `<timespan>`.
- `list help`: Information on how to use the UnbanDate plugin.


### Unsupported

- `list clearquiets`: Clear the entire quiet list.
- `list unquiet <timespan>`: Clear quiets older than `<timespan>`.

While partially implemented, the following commands are still nonfunctional:

## Timespans

Timespans are a string that consist of <amount> of <unit> date units. For example `1d` will be read as 'one day', and `5d` will be read as 'five days' of time. Large timespans will be silently ignored but may have a side effect of clearing your entire banlist.

Valid timeunits are `h`, `hour`, `hours`, `d`, `day`, `days`, `w`, `week`, `weeks`, `m`, `month`, `months`