[[images/System HUD.png]]

The Act! HUD has ten default controls, four hot buttons, and three information bars.

# Standard Controls

## [[images/role-play.png]][[images/sex.png]] Role Play

This button activates the Role-Play menu. It will show dramatic masks if you are using standard Act!, and the male/female symbols if you are using Sex Act!.

**Sex Act! on/off:**
  Switches you between standard Act! and Sex Act!. With Sex Act! on, you can't engage in combat. Click to switch. If you are attacked in combat you will automatically switch to standard Act! mode. If you want to use Sex Act!, you must manually switch.

**Peace Mode:**
  This disables both combat and Sex Act!. Use this if you don't want to engage in any conflict or contest with other characters. You may still lose Endurance to threats in the environment, and abilities still consume Focus.

**Statistics:**
  This dumps your current Act! character sheet to chat, so you can see your capabilities for yourself.

**Reload:**
  Reloads your character data. Use this after updating your character.

**Say Status:**
  This toggles reporting of changes to your Endurance and Focus values to chat. This is a backup to the status bars, if you want to see precise values as they come and go.

## [[images/follow.png]] Follow Mode

Walking and talking in SL is hard, but in fiction a lot of conversations happen that way. While active, this will have you automatically follow your target, so you can focus on other things. Like any attempt to walk and do other things at the same time, watch out; you may trip or get stuck.

## [[images/clock.png]]/[[images/repeat.png]] Time Mode

When this icon looks like a clock, you are using clock-based time. How often you can act, the frequency with which you automatically act, and how long it takes for your abilities to prepare and cool down are measured in actual seconds.

When it is a circular arrow, you are taking turns. Your turn clock is advanced when you speak in open chat _or_ when you use an ability. Until your targets have all taken a turn, further posts in open chat won't count, and no other abilities can be used. The icon will be brighter when it is your turn. Clicking the brighter icon will take an automatic action without requiring you to post in chat, such as if you are playing entirely in IMs.

Sex Act! will switch you automatically to turn-based time if you are sitting on a piece of furniture with another avatar, or if your target is in turn based time, or if you take a Sex Act! action, or if one is taken on you. Standing up will switch you back to clock-based time.

## [[images/bang.png]] Action

In Act!, this button puts you into combat; you will also automatically go into combat if you are attacked. You will automatically attack your target every few seconds unless you are resisting or unable to take action. Toggling the button takes you out of combat.

In Sex Act!, the behavior is similar, but you start attempting to arouse your target instead of attacking them. If someone attempts to arouse you and you are not in combat, you will switch automatically to Sex Act! and this will come on. See the [[Sex Act! manual]] for more details.

## [[images/shield.png]] Resist

During combat or sex, toggling this button has you attempt to defend yourself or resist being aroused, at the expense of not doing anything else. You will gain Focus as long as you successfully resist.

## [[images/target.png]] Target

Many activities in Act! require you to have a target. If you click this button while your camera is focused on an avatar, that avatar will become your target.

The situation is a little more complicated if the avatar is sitting. You need to target the seat, not the avatar; this can be tricky if the animation has the avatar off to one side. If only one avatar is sitting on the item, or if they are sitting on it with you, that avatar will be targeted. (Other cases aren't yet defined. I'm working on a better way to handle this.)

> Proposed: Target all co-sitters, but menu to pick a primary target.

## [[images/quest.png]] Quest Tracker

In the course of your adventures, you will be given tasks to complete. To help you, the quest tracker will change color as you approach the location for a task.

When you have a quest, but it is in a different region, the tracker will be blue. When you are in the right region, the tracker will turn green. As you get closer, it will turn yellow, then red. When you are engaged in your quest task, it will turn white; after the quest is complete, it will switch to your next quest, or go dark if you don't have one. You can click on the tracker to get information about your current quest.

When you complete a quest, you may receive items in either your Act! HUD inventory or your SL inventory.

## [[images/info.png]] Info

A web link to this page.

## [[images/utility.png]] Utility

Pulls up a menu to manage this HUD's functions.

**Plugins:**
  Your HUD may include a number of plugins with additional functionality; by default, it has a Mystic Gems RLV relay. You can uninstall or access plugins from here.

**Flight:**
  The Act! HUD includes a script to help you when flying around SL. It has three functions.

  *Cruise On/Off:*
    When cruise is on, you will continue flying forward even after you release your keys. Hit the back key (down arrow, or S) to stop and exit cruise mode.

  *Move Lock On:*
    When move lock is on, you will resist being pushed by avatars or objects.

  *Hard/Soft Stop:*
    This governs how you will stop while move lock is enabled. On a hard stop, you stop abruptly; a soft stop is more natural.

**Help:**
  Sends you to this page for help about your HUD.

**Diags:**
  Dumps information about your HUD's current state to chat. If you're having problems, please include this output in a notecard.

**RESET:**
  Performs a reset of all scripts in the HUD. Use this if something is seriously kerblooie.

# Ability slots

The square buttons toward the center of your HUD are places to install special abilities as you gain them. They will be blank at first, and get icons when abilities are installed in them. Click the icon to activate the power. The border will turn white; the ability may then need a few seconds to fully activate (called _induction time_). After it activates, the border will dim, and the icon may also dim; if the icon is dimmed, the ability is in _cooldown_, and cannot be used again until the button relights. You will get chat notifications of these power states as well.

See the pages for the particular ability for more details.

# Information Bars

## Endurance

Your _Endurance_ is shown by a green bar on the left side of your HUD (red bar if using Sex Act!). Act! does not concern itself with damage so much as with your willingness to fight on; in Sex Act!, people trying to arouse you will also erode your Endurance, which you can recover through orgasm.  Your Endurance will be lowered less if you resist (or, in combat, defend).  Endurance is based on Resilience and Drive.

## Focus

Your _Focus_ is shown by a blue bar near the middle of the HUD. Taking any action requires Focus.  Your maximum Focus is based on your Drive and Insight, but you must work up to the maximum; your Focus will drift to a middle value based solely on Drive.  As you study a problem or gain knowledge of a foe, it will increase; taking actions will temporarily lower it.  If your Focus drops below zero, using further Focus will decrease your maximum Focus; if your maximum drops to zero you are unable to act.

## Target

The target status line is red, on the right of your HUD. It shows you your target's name, range, and general direction. It will also display several icons to give you information about the target:
* `…` – user is Away
* `✘` – user is Busy
* `▲` – avatar is flying
* `△` – avatar is in free fall
* `⚓` – avatar is sitting
* `⨇` – avatar is sitting on the same object as you
* `⚔` – avatar is in mouselook
* `❖` – avatar has an active RLV relay

If your target is also an Act! character, you will get a small indicator of their current Morale and Focus and other Act! details.

* `⚤` – target is using Sex Act!
* `↺` – target is using turn-based time
* `♥︎_▂▄▆█` – Morale mini-bar
* `⚡️_▂▄▆█` – Focus mini-bar
* `⊘` – target is Stunned
* `☤` – target is Wounded
* `◉` – target is Restrained
* `‼` – target is Vulnerable
