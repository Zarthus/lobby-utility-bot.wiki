# Conversion

The Conversion plugin automatically detects temperatures (like Plugin: Title) and also does distance calculation (by just command)

## Configuration

There's no configuration.

## Commands

The Conversion plugin, like Title, works a bit uniquely in that the command may be caught mid-sentence. For example both `!convert 69 degrees celsius` is valid, but so is `Hello, !convert 69 deg c`

The commands are as follows:

- `!c[onvert][ temperature]` -- can be used mid-sentence, will retrieve last parsed value if no temperature is given.
- `!murica[ temperature]` -- will retrieve last parsed value if no temperature is given.
- `!di[stance] <amount><unit [km/mi]>`

## Known Issues

The convert plugin uses a static delimiter as `!`, I am lazy, my apologies.