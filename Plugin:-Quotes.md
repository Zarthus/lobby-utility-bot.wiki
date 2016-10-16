# Quotes

The Quotes plugin stores memorable moments for later reviewing.

## Configuration

Quotes are stored in `conf/quotes.yaml`

The option `plugin.quotes.url` exists to add a pointer to the webserver the quotes are publically visible on. An example of such project is available at [Zarthus/notaru-quotes](https://github.com/zarthus/notaru-quotes)

## Commands

The following commands can be used:

`addquote <quote>`: Store a new quote, you must be registered or a channel op.  
  - (aliases: `quoteadd`)  

`delquote <quote id>`: Remove (or restore) a quote. Requires you to be channel op.  
  - (aliases: `quotedel`, `undelquote`, `quoteundel`)  

`quote [id]`: Review quote with [id], or retrieve a random quote.

`quotes`: Return the number of quotes in the DB.

## Thanks

Quotes is a Cinch plugin made by `caitlin` on GitHub, the original source can be found here:
https://github.com/caitlin/cinch-quotes/blob/master/lib/cinch/plugins/quotes.rb