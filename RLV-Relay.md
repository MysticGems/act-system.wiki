The RLV relay is what connects your viewer’s RLV to the world.  If you have RLV enabled in your viewer (you must be using a third-party viewer, such as Firestorm or Catznip, that supports the RLV protocol), your menu will appear.

* **Off:** Turns off the relay, effectively disabling RLV.  (Some third-party RLV gadgets owned by you can still issue commands, but Act! commands always go through the relay.)  Clicking the menu button again will reactivate the RLV relay.

* **Unlock:** Allows removal of the HUD, if it is locked to you by RLV.

* **External:** If you prefer to use a different RLV relay, set this.  Your HUD will send RLV commands to that relay.

* **No Trusted:** Clears the list of people trusted to send you RLV commands.  The relay remembers the last 10 people or groups trusted.  You always trust yourself.

* **No Untrusted:** Clears the list of people you’ve said you do not trust to send you RLV commands.  The relay remembers the last 10 untrusted people or groups who tried to send you commands.

* **Free Me:** Removes any restrictions RLV has you under.

* **Any Restrict/Self Restrict:** By default, your relay accepts lasting restrictions only from you, so while anyone you trust can force you to sit, they cannot prevent you from standing again.  Setting this to “Any Restrict” accepts restrictions from anyone you trust; setting it back to “Self Restrict” puts it back to default.

Whenever an object owned by someone else attempts to issue commands to you, the relay will check the owner.  If it does not recognize the owner, it asks you if you trust him or not before it takes any further action.

The Act! relay conforms to the [Restrained Love Relay](http://wiki.secondlife.com/wiki/LSL_Protocol/Restrained_Love_Relay/Specification) spec in most respects.  It does not enforce any restrictions when the user logs in or when the HUD is detached and reattached; the list is cleared when the HUD rezes.  The relay remembers trusted and untrusted avatars and groups until reset or the lists are cleared.