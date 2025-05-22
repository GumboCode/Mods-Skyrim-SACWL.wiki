# About

Here is a list of the contents within the Elders Scrolls plugin file, along with an explanation as to what they are for.

## Object Classes
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Category:Object_Classes)</sup>

* [Books](#books)
     * [GM_SACWL_ChgWM_Tome](#gm_sacwl_chgwm_tome)
* [Globals](#globals)
     * [GM_SACWL_ChgW_Global](#gm_sacwl_chgw_global)
* [Messages](#messages)
     * [GM_SACWL_Menu1_Msg](#gm_sacwl_menu1_msg)
     * [GM_SACWL_Menu2_Msg](#gm_sacwl_menu2_msg)
* [Magic Effects](#magic-effects)
     * [GM_SACWL_ChgW_MagicEf](#gm_sacwl_chgw_magicef)
     * [GM_SACWL_ChgWM_MagicEf](#gm_sacwl_chgw_magicef)
* [Spells](#spells)
     * [GM_SACWL_ChgW_Spell](#gm_sacwl_chgw_spell)
     * [GM_SACWL_ChgWM_Spell](#gm_sacwl_chgwm_spell)

## Books
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Book)</sup>

### *GM_SACWL_ChgWM_Tome*
<sup>Form IDs: (ESP = 001D91) | (ESL = 006)</sup>

This tome is used to learn the spell that allows the player to change their weight.

## Globals
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Global)</sup>

### *GM_SACWL_ChgW_Global*
<sup>Form IDs: (ESP = 0012C7) | (ESL = 001)</sup>

This global helps to choose the magnitude of the spell, based on what option was selected in the menu. Each effect in the [GM_SACWL_ChgW_Spell](#gm_sacwl_chgw_spell) index is assigned a conditional that checks if this global’s value matches the index number.

## Messages
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Message)</sup>

### *GM_SACWL_Menu1_Msg*
<sup>Form IDs: (ESP = 001D8F) | (ESL = 00A)</sup>

Menu options: `Exit     Disable     100     1K     10K     100K     1M`

The first message box is where the player selects an initial value to start with, or selects the disable option to remove the effect. Disabling the effect just removes the [GM_SACWL_ChgW_Spell](#gm_sacwl_chgw_spell) from the player, this helps to ensure there are no active effects left on the player. The player’s selection assigns a starting value for the [GM_SACWL_AME_Menu](https://github.com/GumboCode/Mods-Skyrim-SACWL/blob/main/Source/Scripts/GM_SACWL_AME_Menu.psc) script array.

The reason for the 10M carry weight limit is because testing has shown that numbers as high as ~100M start to cause issues with other carry weight modifiers. The [Extra Pockets](https://elderscrolls.fandom.com/wiki/Perks_(Skyrim)#Pickpocket) perk carry weight bonus will start to deteriorate, the only known fix for this is to remove and reapply the perk.

According to the [wiki](https://ck.uesp.net/wiki/Global#Global_Dialog):
>The technical implementation of floating-point numbers means that they are inaccurate at very large or very small values.

Testing has also shown that negative values will reduce other carry weight bonuses, but it will not reduce the player’s base carry weight.

### *GM_SACWL_Menu2_Msg*
<sup>Form IDs: (ESP = 001D90) | (ESL = 00B)</sup>

Menu options: `1X     2X     3X     4X     5X     6X     7X     8X     9X     10X`

The second message box is where the player chooses which value to select inside the [GM_SACWL_AME_Menu](https://github.com/GumboCode/Mods-Skyrim-SACWL/blob/main/Source/Scripts/GM_SACWL_AME_Menu.psc) script array with 10 entries (array[0-9]). If the player chose the 1K option initially, the effect index number with a magnitude of 1K in the [GM_SACWL_ChgW_Spell](#gm_sacwl_chgw_spell) is 9, so the script array[0] (1X) would equal 9. To get a value of 2K, the array inside the script will assign the value of 10 to array[1] (2X).

## Magic Effects
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Magic_Effect)</sup>

### *GM_SACWL_ChgW_MagicEf*
<sup>Form IDs: (ESP = 0012C5) | (ESL = 002)</sup>

This magic effect modifies the player’s carry weight, and it shows the magnitude in the player’s active effects menu. This spell is not casted by the player directly, it’s used by the [GM_SACWL_AME_Menu](https://github.com/GumboCode/Mods-Skyrim-SACWL/blob/main/Source/Scripts/GM_SACWL_AME_Menu.psc) script.

### *GM_SACWL_ChgWM_MagicEf*
<sup>Form IDs: (ESP = 0012C9) | (ESL = 003) Scripts: ([GM_SACWL_AME_Menu](https://github.com/GumboCode/Mods-Skyrim-SACWL/blob/main/Source/Scripts/GM_SACWL_AME_Menu.psc))</sup>

This magic effect opens the carry weight menu when it's casted, and it shows in their inventory as a spell once they learn it. The [GM_SACWL_AME_Menu](https://github.com/GumboCode/Mods-Skyrim-SACWL/blob/main/Source/Scripts/GM_SACWL_AME_Menu.psc) script is what controls the spell and its magnitude based on the player’s selection. It modifies the [GM_SACWL_ChgW_Global](#gm_sacwl_chgw_global) with a number used by the [GM_SACWL_ChgW_Spell](#gm_sacwl_chgw_spell) effects to choose a magnitude, then adds the spell to the player.

## Spells
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Spell)</sup>

### *GM_SACWL_ChgW_Spell*
<sup>Form IDs: (ESP = 0012C8) | (ESL = 005)</sup>

This spell is what applies the [GM_SACWL_ChgW_MagicEf](#gm_sacwl_chgw_magicef) to the player, its magnitude is controlled by an entry in the effect index. Each entry has a condition that compares the [GM_SACWL_ChgW_Global](#gm_sacwl_chgw_global) value to a value that matches the entry’s index number; if the entry’s index is 7, it will check to see if the global equals 7.

### *GM_SACWL_ChgWM_Spell*
<sup>Form IDs: (ESP = 0012C4) | (ESL = 004)</sup>

This spell is what the player casts to open the menu, it applies the [GM_SACWL_ChgWM_MagicEf](#gm_sacwl_chgwm_magicef).