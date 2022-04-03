[[Character Definition]] • [[Act! HUD Manual]]

----

In my experience in as a resident of the Second Life® world¹, systems attempting to provide mechanics for role-playing games are mostly built on a model of first-person shooters, with a light patina of healing thrown over it -- more about combat that anything else. I feel like this plays directly into the biggest weaknesses of the platform and ignores the rich possibilities of user-generated content.

Act! is an attempt to address those shortcomings. Foremost, Act! aims to be customizable. Act! provides a way for users to create their own challenges and tasks for Act! characters, using only a notecard to configure things. A door may open only for supernatural beings, or a forge may give up crafted items only to those with the skill to forge them. Residents can customize their abilities' animations and appearance.

While Act! is open source, things that can unbalance play are gated behind [Second Life® Experiences](https://community.secondlife.com/knowledgebase/english/experiences-in-second-life-r1365/), so that region owners can control them.

Act! attempts to integrate with in-world _de facto_ standards, such as the [AVsitter](https://avsitter.github.io) multi-pose system. As the system matures I hope to integrate more seamlessly with a wider range of closed-source products through their APIs, but at this time they are not available to us.

While Act! has a combat system, it need not be real-time, and is based more on the model of MMOs than shooters. The player directs their character's strategy and manages resources, leaving simple matters of hitting the target to the skill of the character rather than the reflexes of the player and the vagaries of Second Life's infamous lag.

# How it works

For programatic purposes, a character is a Second Life® avatar wearing an Act! HUD. Characters can interact with each other or with Act! enabled objects. So a character with the Thief trait might be able to open a locked door others could not, or someone with the Doctor trait might be informed when a character they examine is pregnant. See [Character Definition](https://github.com/MysticGems/act-system/wiki/Character-Definition) for more details about how we describe a character.

The [Experience](https://community.secondlife.com/knowledgebase/english/experiences-in-second-life-r1365/) key-value store is the source of truth for Act!. Much data is cached locally – transient resources are stored in the Act! HUD and not written to the key-value store. The key-value store is also used to store secrets (encryption keys, etc.) to authenticate Act! transactions between characters or characters and objects; this allows for frequent key rotation, and ensures that anyone scripting those transactions is approved as an [administrator or collaborator](https://community.secondlife.com/knowledgebase/english/experiences-in-second-life-r1365/#Section__4_3) in the Experience.

# Systems

Act! provides a basic framework. There are two systems under construction based on that framework.

## Magic Act!

Magic Act! attempts to bring a magic system to Act! based on real-world occult thought, but with a large dash of fantastic functionality. If you want to frame your Second Life experience as the exploration of alternate planes of existence, Magic Act! will give you a way to do that. If you just want to play a kitsune or a demon in Act!, Magic Act! will also enable that.

## Sex Act!

Adult role-play is a thriving part of the Second Life® experience. Sex Act! aims to integrate sex with the rest of Act!. If sex is a part of your role-playing experience, Sex Act! will try to take it into account when you explore new territories and meet new challenges.

----

¹: Blame this awkward phrasing on the [requirements for using the trademark](https://secondlife.com/corporate/trademark).

Second Life® is a trademark of Linden Research, Inc. Nothing here is affiliated with or sponsored by Linden Research.

