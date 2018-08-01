# Registering and Testing Ability
Time to make the dream come true.

## Dota 2 Addon: Ability Lua Example
Valve actually made their own tutorial on how to create custom abilities using lua. Well, "giving examples" is more accurate, but still it's very useful. The tutorial is an addon (custom game) named `ability_lua_example`.

To play the addon, simply open Dota 2, then on your console (make sure you enabled it first), put:<br>
`dota_launch_custom_game lua_ability_example hero_demo_main`

Go with the flow, (e.g. pick Lina), and voila: it looks like a hero demo! Go play with her and everything seems normal, except for the fact that she has 5 abilities.

If you still didn't notice it, here's the hint: all of her abilities are written in Lua, and you may see (also edit) the script file(s).
The addon files are located on:<br>
`<YourSteamLibrary>/dota 2 beta/game/dota_addons/lua_ability_example/`<br>
The lua scripts were stored in `scripts/vscripts` within the folder.

Excited? Go explore them. Confused? Let's go on.

## Important Files
Here, I'll explain folders and files that will be important in this tutorial.

[`scripts/npc/herolist.txt`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/npc/herolist.txt)<br>
This is the file where you can enable/disable heroes during the custom game.<br>
To add more heroes, simply add the hero's technical name as the key (remember it?), and `"1"` as its value.

[`scripts/npc/npc_heroes_custom.txt`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/npc/npc_heroes_custom.txt)<br>
Currently, you don't actually create heroes; you override existing heroes. For example, you can override Lina's ablilities.<br>
To replace her abilities, simply change the value of `Ability1` (or 2,3,4) with your ability's technical name.

[`scripts/npc/npc_abilities_custom.txt`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/npc/npc_abilities_custom.txt)<br>
Looks familiar? This is where the custom game lists all of its custom abilities. If you want your ability be playable, register it here.

[`resource/addon_english.txt`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/resource/addon_english.txt)<br>
This is where you would store your ability's actual name, its description, lore, etc. The game made a separate file for those kind of things so that the descriptions may be displayed differently in other language.

[`resource/flash3/images/spellicons`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/resource/flash3/images/spellicons)<br>
This is where you store your ability icons. Follow the format, okay?

## Installing your custom ability
Okay, I assume that you already fill the ability form for your own ability.<br>
In my case, I have filled the form for [Antimage's Spell Shield](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/vscripts/lua_abilities/antimage_spell_shield_lua/antimage_spell_shield_lua.txt).

### Put on the correct folder
First of all, make sure you place your script files in the correct folder. In the ability's `.txt` above, I've set the script file as<br>
[`"lua_abilities/antimage_spell_shield_lua/antimage_spell_shield_lua"`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/vscripts/lua_abilities/antimage_spell_shield_lua/antimage_spell_shield_lua.txt#L13).

So, the `.txt` file and main lua's file path should be
[`".../lua_ability_example/scripts/vscripts/lua_abilities/antimage_spell_shield_lua/antimage_spell_shield_lua.lua"`](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/vscripts/lua_abilities/antimage_spell_shield_lua/antimage_spell_shield_lua.lua).<br>
The rest of supporting files should be within the same folder. You may store in different folder, but make sure you set it correctly on the ability form, okay?

### Register at `npc_abilities_custom.txt`
Next step is registering the ability form into `npc_abilities_custom.txt`. Simply add the `.txt` path file like [this](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/npc/npc_abilities_custom.txt#L1051), the one with `#base` at the bottom of the file.

### Let Lina have it
Now that the ability has been registered, let the engine know that Lina will have that ability. Open `npc_heroes_custom.txt`, and change the value of `Ability1` to the ability's technical name, `antimage_spell_shield_lua`, like [this](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/scripts/npc/npc_heroes_custom.txt#L60).

### Add icon for it
Technically, your ability has been registered. One small step is to add the ability's icon, but this is optional.<br>
To do that, go to `spellicons` folder specified above, store the icon there, then rename it as what you write on `.txt` file. In my case, the ability icon has been [prepared for use](https://github.com/Elfansoer/dota-2-lua-abilities/blob/tutorial/resource/flash3/images/spellicons/antimage_spell_shield_lua.png).

Finally, go ahead and run the addon again. Lina's first ability should have changed and when you play her, you may test the ability.

## Conclusion
I think it's time to stop.
Next time, we'll create an actual Dota 2 ability, Antimage's Spell Shield, step-by-step. This ability is very simple if you don't include its aghanims upgrade (which is nasty in-game, by the way). See you later!

### P.S
To test the ability, you may want to use cheat mode and summon an enemy Lina.<br>
Enter `sv_cheats 1` in your console, then put `-createhero lina enemy` on the chatbox to summon an enemy Lina at your cursor's location.
Level up Spell Shield on your Lina and LSA on enemy Lina. Then, let enemy Lina to cast LSA at yours.
You may also want `-wtf` on chatbox to spam LSA.