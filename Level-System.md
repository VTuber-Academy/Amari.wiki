The VTA needs a reliable and fair activity tracker to record a member's involvement in the community. With this information we carry out relevant moderation tasks and enforce certain requirements when submitting applications, granting membership perks (like GIFs and Media), credibility in promotion and help channels and etc...

## Installation

```diff
-Please note that this requires Amari core to be connected to a MongoDB Database!-
```

This module is part of Amari by default. Clone the repo, copy the folder to your Amari folder and add it to the module registry! For details check the discussions page on installing a module!

## Usage

This module comes with 4 commands that we deem as "necessary". Though this module doesn't have aims for engagement, we acknowledge members that may be curious about their own involvement in the community!
- levels rank (of: User Option)> [defaults to the user who ran the command]
- levels leaderboard (of: String Select (VTuber OR Members OR ALL) defaults to ALL)> [defaults to the user who ran the command]
- levels give-level [to: User Option] [an amount of: Amount of levels to give]
- levels remove-level [from: User Option] [an amount of: Amount of levels to remove]

In the folder, the bot comes with hardcoded configurable options such as message cooldown and channel blacklist! There is an example of VTA's configuration in the repository if you want to check that out <3
```diff
-You will need to know how to get channel IDs from your guild in order to configure blacklist-
```

## Ranking Members

Members gain experience (commonly abbreviated by XP throughout the code) every time they send a message. To ensure that experience isn't spammed, they are rewarded points every minute of activity. By default, members gain a range from 15 to 30 experience randomly.

Members can also gain experience by using voice channels where they are rewarded points based on the amount of time in minutes, they spent in the voice channel. Switching voice channels do not affect the count (unless they moved to a blacklisted channel in the configuration).

The amount of points needed to level up is determined by the algorithm `2 * currentLevel + 20 * currentLevel + 40`.

## Level up notification

We didn't want to get annoying with level up messages cause let's be honest, we ignore them... We didn't want to be intrusive while members are having a lovely chat so we made it so we react with a '⭐' when a member levelled up!

VCs are an exception though. After you have ended your great voice session, the bot will attempt to DM you how many points you have gained from that voice session and let you know if you have levelled up or not!

## Analysis

Inside the VTA, this information is only used to assist moderator decisions, application requirements, community engagement and permission distribution. We only track activity within the VTA Discord server and no where else! Not even DMs! Members can see their activity anytime when they run /level rank. They will be able to see their level and experience!

## Troubleshooting

If you run into any errors, let @MiekoHikari on Discord know or create a issue in this git!