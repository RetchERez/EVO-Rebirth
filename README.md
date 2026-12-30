# E.V.O.: Rebirth v1.0

By RetchERezzed

> E.V.O.: Search for Eden SNES restoration/rebalance hack restoring Japanese-style stomp damage and knockback, reworking horn permanence and costs, lowering selected evolution costs, and adding Perpetual Evolution (parts are free after purchase). BPS patch only

**[Download the latest version](https://github.com/RetchERez/EVO-Rebirth/releases/latest)**

## Summary

E.V.O.: Rebirth v1.0 is a fan-made gameplay restoration, rebalance, and quality-of-life patch for E.V.O.: Search for Eden on SNES.

This patch is based on the U.S. release and restores selected Japanese-style gameplay behavior, including full-strength jump/stomp damage and stronger collision knockback timing. It also reworks horns, updates selected evolution costs, and adds Perpetual Evolution.

Perpetual Evolution means a purchased evolution part stays unlocked. The first purchase still spends EVO.P. After that part has been bought once, it displays 0P and can be equipped again for free.

This is a vanilla-only v1.0 release. It does not add new parts, species, graphics, or story content.

## Features List

* Japanese-style jump/stomp damage restoration
* Stronger Japanese-style collision knockback timing
* Permanent normal horns
* Horn costs rebalanced around permanence
* Selected evolution costs lowered or adjusted so more vanilla parts are practical
* Evolution-menu price text updates
* Perpetual Evolution system
* Bought parts become free to reuse after first purchase
* Bought parts display as 0P after purchase
* First-time purchases still spend EVO.P
* Original/default rows keep their vanilla first-time prices until bought
* Remove options remain 0P where the vanilla menu provides them
* Evolution-menu freeze fix
* BPS-only patch packaging
* Expanded 2 MB target ROM
* Verified clean USA headerless ROM base

## Features Detail

Japanese-style jump/stomp damage  
The U.S. release reduced jump/stomp damage in a way that weakened Strength-based play. Rebirth restores the Japanese-style full-strength jump/stomp behavior so jumping attacks hit harder and feel closer to the original Japanese balance.

Collision knockback  
Rebirth restores stronger Japanese-style collision knockback timing. This helps reduce repeated-contact situations where the player can be hit or locked into contact too easily.

Permanent horns  
Normal horns are made permanent instead of breakable. This affects normal horns across Fish, Amphibian, Reptile, Bird, and Mammal evolution stages. Special horns that were already permanent remain permanent.

Horn cost rebalance  
Horn pricing was rebuilt around permanence. Early horns remain accessible, late horns remain meaningful, and expensive dual-horn style upgrades are reduced from vanilla extremes while still remaining premium choices.

Selected evolution cost rebalance  
Selected evolution costs were lowered or adjusted so more vanilla parts are practical during normal play. The goal is not to make every part free. The goal is to make more of the original evolution catalog worth using.

Evolution-menu text updates  
Menu prices were updated to match the rebalance work where needed. Bought parts also update to 0P after purchase through Perpetual Evolution.

Perpetual Evolution  
Perpetual Evolution is the main Rebirth quality-of-life system. When a part is purchased for the first time, the game spends EVO.P normally and marks that part as owned. After that, the player can return to that part later for 0P.

First-time purchases  
New parts still cost EVO.P the first time they are bought. This includes Original/default rows that vanilla lists with a price. This keeps the original progression loop intact while removing repeat-purchase friction after a part has actually been acquired.

Owned-part display  
Owned parts display as 0P after purchase. The display hook reads the owned bitset at $70:5000 and changes the visible price only after the part is owned.

Original/default rows  
A final balance recheck compared the patched menu against the clean ROM and found that vanilla shows priced Original/default rows such as Original Jaws, Original Horn, Original Fin, Original Dorsal Fin, and Original Tail. These are not given away for free by default. They become free only after being bought once through Perpetual Evolution. Remove remains a separate 0P option where available.

Freeze fix  
Earlier Rebirth test builds used unsafe dynamic menu-display hooks that could freeze in the evolution menu. v1.0 keeps the stable cost/free logic and the safer owned-price display hook.

Patch format  
This release is BPS-only. BPS verifies the source ROM and patched output with checksums. No IPS is included.

## Required Base ROM

* E.V.O. - Search for Eden (USA)
* Headerless .sfc
* Size: 1572864 bytes / 0x180000
* CRC32: DD49911E
* SHA-1: ba6386d52c6f032225e299812e6f03e41fe8d0ff
* SHA-256: 8481e47381bd98c27b9782b5727a5d5f0976fbb3aa3df25c2c42aa37e0586815

## Expected Patched ROM

* Size: 2097152 bytes / 0x200000
* CRC32: 197BA7E4
* SHA-1: bc7f7cd07bc1657136565a005a6aa18f7fec952d
* SHA-256: 632f54e30b2d79d19c89c99f356df4e83cd102460bfb72c054929ece2255fd45

## How To Patch

1. Start with the clean headerless USA ROM
2. Open Floating IPS or another BPS-compatible patcher
3. Apply USE_THIS_PATCH_EVO_Rebirth_v1_0.bps
4. Save the patched ROM as a new file
5. Do not apply this over another Rebirth build

## Future Ideas

* More Parts
* Pre-built Record of Evolution, for example 1. Jellyfish, 2. Eel, etc.

## Notes

* No ROM is included
* No savestate is required
* Do not stack this patch on top of older Rebirth builds
* This is a fan-made patch and is not affiliated with or endorsed by the original copyright holders

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
