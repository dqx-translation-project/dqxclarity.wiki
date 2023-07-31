## Can I get in trouble for using Clarity?

Short answer: probably not. Longer answer: Clarity doesn't modify any game files directly, but it does modify memory loaded into RAM. Whether or not this is considered against the game's ToS is up to Square Enix. However, many overseas players have been using Clarity for over a year and a half since its inception (at the time the writing of this FAQ) and not a single player has been banned, or even warned for using it. This doesn't mean that it _can't_ happen, so there will always be an inherent risk, but it is likely to be very small.

## Can Japanese players see that I'm using Clarity?

Almost everything Clarity does is client side, so only you will see it. However, there are 2 specific instances where they _can_ see Clarity in action:
* Crafting a 3 star item
* Catching a King sized fish

Doing either of these things will broadcast a message that all nearby players can see, and it will be translated into English instead of Japanese. English itself isn't prohibited, but this message is automated, so seeing it in English instead of Japanese may raise some eyebrows. It's recommended to craft and fish in secluded places, such as your home, a My Town, or a less populated server/area.

## Every time I talk to an NPC, my game freezes for a few seconds.

This is not a bug, but an (unfortunate) expected experience. As we don't have access to server-side text in game, text that is encountered is translated on-the-fly by sending it to a translation service like DeepL or Google Translate. The time it takes for the text to send, be translated and returned is the duration of the pause you're experiencing. There isn't really anything we can do about this issue and it's just a behavior you have to get used to.

## Every time I encounter a loading screen or change zones, the game throws an error or crashes!

The reason this happens is because `dqxclarity` does not currently have an intelligent way to re-hook itself back into the game. During loading screens, the game has to "hide" the fact that it's inside of the process, or you will receive an error message (INVALID_CALL_1). `dqxclarity` is configured to wait a short period of time during loading screens before re-attaching to the game. If you have a slow/older computer that takes too much time to transition out of the loading screen, you will inconsistently (and possibly consistently) run into this problem.

**Workaround:** Note that I will not support installations that run into these issues. This problem is usually seen with people that run DQX on very slow/old computers or laptops. I can provide you a workaround that you can try, but it's just a workaround.

- Inside of your `dqxclarity` folder, go into the `hooking` folder and open `hide_hooks.py` in a text editor (like Notepad, Notepad++, etc.)
- Look for this very specific line: `time.sleep(1)`
    - This number indicates how long `dqxclarity` waits (in seconds) before it re-attaches itself to the game
- You can attempt to tweak the wait time by changing this number from `1` -> `2`.
    - If the errors continue, you can try increasing this number in `.5` second increments until the issue goes away. Changing this value too high will most certainly have diminishing returns and could affect other areas of `dqxclarity`.

**Since you've directly edited the file, any future updates from `dqxclarity` will overwrite these changes. You will need to come back into this file and change the value back to what you used before.**
