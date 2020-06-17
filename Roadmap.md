## Welcome to the DiscordDegeneSix wiki!

Several people have shown interest in working in complementary tools for katharsys integration into discord. Instead of having several avenues and work duplication, collaboration can make work more efficient.

### Currently implemented features:
- Roll dice and count successes, triggers and checks for botches.
- Roll dice against a difficulty, as the above but also returns success or failure of the roll.
- Initiative tracking system (see [here](https://github.com/MrMstislav/DiscordDegeneSix/wiki/Initiative-Improvements) for improvements)

### Planned features:
- Character sheet keeping (see below)

### IDEALISTIC DREAMS
- Full integration of items and their effects
- Full integration of relevant potentials (most are narratively situational so it's stupid to have a bot track it)

### Character sheet
This one's going to be tricky, as persistence of the character sheets is a problem on its own. Serialization into a datastring that is PMd to the player/GM might be an ugly, yet cost efficient solution and we use discord messaging itself as reliable and scalable storage.

**Development tiers**
- keep statblocks and retrieve skill and potential levels as numbers
- associating calls from a discord user to roll a certain skill (+ Attribute)
- track inventory and encumberance (allow disabling encumberance as many players houserule it?)
- track other complications and bonuses (visibility, weather)
- manage scars and constellations

Once the second tier is implemented, a simple syntax bonuses/maluses system (`!roll Stealth +2`) should be developed to account for these until a full integration is available.