# Gamebook Engine

Gamebook Engine is an all-in-one iOS app for creating and playing gamebooks, a type of interactive fiction where your choices influence the outcome of the story.

## What makes Gamebook Engine special?

Gamebooks created with Gamebook Engine can be a little more robust than a simple [Choose Your Own Adventure](https://en.wikipedia.org/wiki/Choose_Your_Own_Adventure) book: what [[Decisions|Decision]] a player can make on each [[Page|Page]] are determined by [[Rules|Rule]] that look at the player's [[Attributes|Attribute]]. Of course, the player's [[Attributes|Attribute]] are modified by the [[Consequences| Consequence]] of the player's actions throughout the story.

Gamebooks can be exported to `.gbook` files, which are actually just your gamebook in plain-text, JSON-formatted. Gamebook Engine can, of course, import in any `.gbook` file. These lightweight files can easily be sent over iMessage, Discord, or Email.

### Privacy First

You should note that Gamebook Engine has **no online services or accounts**. Gamebook Engine runs entirely on your device and never sends any data about you or what you are writing to anyone. Your privacy is totally and absolutely assured. The only way anyone will ever read any of your gamebooks is if you manually export them and send the exported file to someone.

# Download

Gamebook Engine is currently available on TestFlight
1. Download [TestFlight](https://apps.apple.com/us/app/testflight/id899247664?platform=iphone) on your iOS devices from [the App Store](https://apps.apple.com/us/app/testflight/id899247664?platform=iphone).
2. Then [join the Gamebook Engine beta](https://testflight.apple.com/join/FjHHmoVy).

# Learn More 

- [[Gamebook|Gamebook]]
  - [[Attribute|Attribute]]
  - [[Page|Page]]
    - [[Consequence|Consequence]]
    - [[Decision|Decision]]
      - [[Rule|Rule]]

## Gamebook Structure Overview

At the most basic level, a Gamebook is composed of [[Pages|Page]]. Every Page, except for ending Pages, must have at least one [[Decision|Decision]] that the player can make. These Decisions lead to other Pages. This is your basic choosable path adventure game format, just a bit automated for you and the player so you don't need to say, "Turn to page 24". But Gamebook Engine goes a little bit further by adding Attributes.

[[Attributes|Attribute]] hold just a floating point number, but they're very powerful. Attributes allows you to write dynamic adventures without having to manually keep track of every player decision. Want to remember that the player saw a certain event or picked up a certain item? Create an Attribute for it to keep track of it. You can also use Attribute to manage player health, currency, NPC relationships, ... and whatever else you can think of.

When you're setting up a Decisions on a Page, you can set [[Rules|Rule]] to govern whether that Decision is available to the player at that time. You can set multiple rules, where either any or all the rules must be matched. To keep things simple, more complex matching patterns are not possible. Rules are also fairly simple, they can only check whether the Attribute is equal, not equal, greater than, or less than another number.

Modifying Attributes is handled via [[Consequences|Consequence]], which are defined at the Page level. The general idea being that it's the content of the page that really determines what has changed for the player, which means that the Consequences could be "the consequences of your actions" or simply the "consequences of that page". Like if the player character picks up a key, or if the player character damages their relationship with another character.

With these simple underlying concepts you should be able to build dynamic gamebooks that entertain and delight players. Never be afraid to experiment and try new things, and be sure to share your gamebooks with your friends!