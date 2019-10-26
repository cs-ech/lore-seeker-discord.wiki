This command can be used to start a game of [Mental Judge Tower](Mental-Judge-Tower) with only official cards.

With this command, all official cards, except for ante cards and uncards, are used as the library. The exact query is: `f:Vintage or (banned:Vintage -o:/\Wante\W/)`. This includes all cards from [Vintage](%28f%3AVintage+or+%28banned%3AVintage+-o%3A%2F%5CWante%5CW%2F%29+or+st%3Acustom%29), as well as [Chaos Orb](https://lore-seeker.cards/card/2ed/236) and [Falling Star](https://lore-seeker.cards/card/leg/145), which have received errata on Lore Seeker to no longer be dexterity cards, and [Shahrazad](https://lore-seeker.cards/card/arn/10), which doesn't actually do much in Mental Judge Tower.

A list of players can optionally be mentioned in the command, causing the bot to generate a random turn order.

To filter down the list of cards, add a [query](https://lore-seeker.cards/help/syntax) to the command (after the player mentions, if any). For example, `%mjt @foo @bar @baz r>=R` will generate a random turn order for the three players and generate a Mental Judge Tower library with only rare/mythic cards.