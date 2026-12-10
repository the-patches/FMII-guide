# Changelog

## 0.7.0 - December 10, 2026

- Obelisk, Ra, and Slifer use blue, yellow, and red anime frames by default, including the R, SR, and UR variants in the updated Collector add-on. To restore the orange TCG frames, open Mods > FMII-Recomp > Settings, turn off Anime God Card Frames, and restart the game. The enlarged card keeps the standard title and ATK and DFD labels. Frames adapted from TCG Frame Colors by ZET.
- Exodia wins again when all five distinct pieces are in hand. Collector's R, SR, and UR variants also count. Different variants of the same piece count once.
- Remastered the HD artwork and thumbnails for Horakhty and VWXYZ-Force.
- Removed the 126 fusion recipes that used Horakhty as an ingredient. Its ritual and instant-win effect still apply.
- All 15 FMII-Recomp options have English names and descriptions. The descriptions explain when each option applies, the Smart Drops copy limit, the B/C/D reward fallback, and conversion to StarChips.

## 0.6.0 - December 7, 2026

- Added 38,052 mixed fusions with a defined result in the review list. The 158 pairs with different results in the original game and the FM2 disc now use the FM2 result.
- The 30 expansion Equip Cards that used Mushroom Man now use Magician of Black Chaos as their base card.
- The Fusion Helper still shows suggestions and the result of the selected cards when a Collector rarity from the expansion blocks the Recomp preview. Enable it under View > Fusion Helper.
- The 40-card starter deck combines the original game and FMII lists in each of its seven groups, with equal total weight per source. Raigeki can be drawn from group 5.

## 0.5.0 - December 4, 2026

- The descriptions of Heart of Clear Water and Obelisk the Tormentor fit in the card view’s eight lines. The FMII-Recomp description in the Mods panel displays accents correctly.
- Arrows-Hand by Dinothebear is off by default. When enabled, a glove replaces the duel arrows and shows the current rank with stars (S: 3, A: 2, B/C/D: 1).
- Heart of Clear Water describes its targets with 1,000 ATK or less, the exception for monsters that can use any FMII Equip Card, and protection from destructive attack traps. Gagagigo the Risen, Relinquished, Mystical Beast of Serket, and Obelisk the Tormentor state that they can use any FMII Equip Card.
- With Collector, Smart Drops can still draw R, SR and UR variants from the same rank once common cards reach the cap. Only enabled rarities with room for another copy enter the draw.
- In the trunk, the original card and its R, SR, and UR variants stay together when cards share the same sort value and name key.
- Deck limits count the original card and its Collector R, SR, and UR variants together. The trunk shows the combined count for cards limited by FMII.
- Collector R, SR and UR copies use the original FMII card effects and Collector refreshes its add-on when it detects this version. Rarities count for named-card effects such as King of the Skull Servants and Chain Destruction, and as Polymerization tributes.
- The AI considers United We Stand’s actual bonus and skips equipping it when it would give no ATK or DEF. The AI filter preserves Fusion Helper.
- Smart Drops is off by default. When enabled, it filters card drops by copy count, can fall back to B/C/D rank and converts exhausted draws into StarChips. Based on Smart Drops + StarChips 1.1.2 by jonasfelix92.
- Rebuilt the campaign’s HD busts at 4× from the FMII disc sprites, preserving the original poses, speech, and blinking.
- The Millennium Eye uses the correct artwork again in HD scene 134.
- The optional duel against Pharaoh Atem is available again after the campaign credits.
- The selected Palace Challenge opponent enters on the right, alongside the host.
- The Palace Challenge now requires 40 Free Duel wins against Zorc Necrophades.
- FMII-Recomp adds an optional Dual Play setting, off by default. Each side can play one Monster and one Support card per turn. The integration is based on Dual Play 0.5.20 by jonasfelix92.
- The six new Traps no longer inherit Invisible Wire's fusions and remain compatible with Fusion Helper.

## 0.4.0 — November 29, 2026

- When Gorgon's Eye is revealed at the end of a turn, its enlarged card stays in position and Mirror Wall no longer flashes outside combat.
- Duelists without hidden-card knowledge keep the original AI decision for attacking hidden targets, with no added ATK minimum or per-turn attack limit.
- Improved AI can put its monsters in Defense Position instead of passing when facing face-down Attack Position monsters. It uses their visible battle position.
- When improved AI cancels an attack against a stronger visible target and finds no safe alternative, it tries to put the monster in Defense Position. This attempt can reveal Gorgon's Eye.
- Gryphon Wing turns Harpie's Feather Duster against its caster's Spells and Traps. Available by password for 9,000 Starchips and limited to one copy in the player's deck.
- Added five Traps inspired by The Duelists of the Roses: Anti Raigeki, Royal Decree, Mirror Wall, Gorgon's Eye, and White Hole. All five use the native in-duel activation animation, have native and HD artwork, and can be purchased by password. Gorgon's Eye triggers on a Defense Position attempt or when a player ends their turn with a defending monster. It then blocks new Defense Positions and switches the turn player's defending monsters to Attack Position at the end of their turn. The AI accounts for the ATK reduction when Mirror Wall is face up.
- The new Traps' enlarged previews share the same display and fade timing. Continuous Traps stay on the field without burning.
- The five new Traps use pink text. Player decks allow two copies of White Hole and one copy each of the other four.
- Mai Valentine's deck now includes Mirror Wall with a weight of 90 and Gryphon Wing with a weight of 70.
- Mai Valentine can drop Gryphon Wing at S/A-Tec with a weight of 1.
- Thief King Bakura drops Gorgon's Eye, Teana 2nd drops White Hole, Seto Kaiba drops Anti Raigeki, and Zorc Necrophades drops Mirror Wall. Each drop has a weight of 1 at S/A-Tec.
- Zorc Necrophades's deck includes Mirror Wall with a weight of 50.
- Guardian Para's deck includes Mirror Wall with a weight of 20.
- Mirror Wall keeps its pause, camera motion, and field flash each time it reduces ATK. The enlarged card appears only on reveal.
- Maximillion Pegasus's deck now includes Gorgon's Eye with a weight of 30.
- Mirror Wall and Gorgon's Eye each cost 25,000 Starchips when purchased by password.
- Royal Decree costs 15,000 Starchips when purchased by password.
- High Mage Atenza uses Royal Decree in his deck with a weight of 30 and can drop it at S/A-Tec with a weight of 1.
- Seto Kaiba's deck now includes Anti Raigeki with a weight of 60.
- White Hole joins the decks of Teana and Teana 2nd with weights of 80 and 50, respectively.
- Yami Marik 2nd's deck now includes Anti Raigeki with a weight of 50 and Gorgon's Eye with a weight of 40.
- Thief King Bakura's deck now includes Anti Raigeki and Gorgon's Eye with a weight of 30 each.
- Duelists weigh visible threats, targets and life points when choosing spells and traps, including with AI Hard Mode turned off.
- Hidden-card knowledge moves from Seto Kaiba to Maximillion Pegasus and is also granted to Pharaoh Atem.
- The AI checks whether attack Traps can affect the opposing monster. Pyramid of Light gains priority against Egyptian Gods.
- Egyptian Gods are immune to Mirror Wall's ATK reduction and Gorgon's Eye's Defense Position restriction.
- Riryoku takes half the opponent's LP and adds that amount to the equipped monster's ATK and DEF.
- HD Textures are enabled by default on new installations.
- Free Duel and campaign portraits now work alongside Forbidden Memories HD, even when FMII HD Textures is off.
- 34 cards now have a one- or two-copy limit, shown in Build Deck and the guide. Turn off the FMII deck limits setting to restore the standard rules.
- Mod settings let players turn off FMII tactical AI and toggle recovery above 9,999 LP. The extended 32,767 LP cap is on by default.
- AI, deck limits, LP, ATK and DEF options are available in the FMII-Recomp Settings tab.
- ATK and DEF can exceed 9,999 and reach 32,767. Turn off the extended ATK/DEF setting to restore the standard cap.
- Moved the Holactie the Creator of Light Ritual Card drop from Zorc Necrophades to Pharaoh Atem's S/A-Tec pool. The Winged Dragon of Ra and Obelisk the Tormentor now each have a weight of 20 in Atem's deck.

- Added 1774 × 887 HD artwork for scene 108, with separate background and overlay layers.

- Restored Spellbinding Circle's animation. It still reduces the ATK and DEF of opposing monsters on the field by 700.

## 0.3.0 — November 22, 2026

- Restored Horakhty's original description. Its ATK and DEF are now 0, and its instant-win effect still applies.
- Updated Jinzo's description to say that neither player can activate destructive traps while it is face up.
- Updated the frames of 555 cards that had blue, purple, gold, or orange frames. The existing green and pink frames were preserved.
- Standardized 75 expansion card names.
- All 518 expansion cards now have HD large artwork and thumbnails. Marine's Revenge, VWXYZ-Force, and Horakhty use upscaled and sharpened versions of the native textures. Polymerization and Chimaera, the Master of Beasts still need framing adjustments.

## 0.2.0 — November 21, 2026

### Card Effects

- Horakhty immediately wins the duel for whoever summons it face up.

### Drops

- Replaced all 117 drop tables for the 39 duelists using the Compilation - FM II spreadsheet. Added original disc drops for original cards absent from FMII through name matches and user-defined counterparts.
- Added original disc drops for 491 cards absent from FMII across the 39 matched duelists, including Kaiba and Seto Kaiba, and Pegasus and Maximillion Pegasus.
- Added the matches Thief Bakura/Heishin, Thief King Bakura/Heishin 2nd, Guardian Dox/Labyrinth Mage, Yami Marik/Seto 2nd, Yami Marik 2nd/Seto 3rd, Diabound/DarkNite, Zorc Necrophades/Nitemare, Ryo Bakura/Yami Bakura, Joey Wheeler/Jono 2nd, Ishizu Ishtar/Isis, Priest Seto/Seto, and Pharaoh Atem/Duel Master K.
- Completed the remaining matches in order from Guardian Para/Mage Soldier through Aknadin/Guardian Sebek, Odion Ishtar/Guardian Neku, Karim/Jono, Mahad/Villager 1, Karim 2nd/Shadi, Mako Tsunami/Villager 3, and Marik Ishtar/Villager 2.
- The distribution includes 1,239 distinct cards across 11,006 card, duelist, and rank entries.
- Rescaled weights to total 2,048 per table, with a positive weight for every listed card. The 200 entries without a reference weight have a final weight of 1.
- Added weight-1 rewards for 19 previously unobtainable cards according to deck lists. Seto Kaiba drops Obelisk the Tormentor at S/A-Pow with weight 1. Horakhty remains unobtainable as a drop.
- Zorc Necrophades now drops 30 cards that had no duel reward and did not appear in decks. Each has weight 1 at the rank for its type and stats.

### Compatibility and Graphics

- Removed card frames and palettes imported from the FMII disc. Blue uses Recomp's native Ritual palette. Cards marked for purple use that frame, including B. Skull Dragon. The remaining cards that were orange in FMII use Recomp orange. Blue-Eyes White Dragon uses the default frame.
- Added 246 optional HD illustrations for expansion cards. HD Textures enables their large artwork and 160 × 128 thumbnails.
- Added native-resolution versions of the mod's 84 approved scenes. Turning off HD Textures keeps these scenes and their original layers and effects in place of the US disc backgrounds.
- Added native-resolution versions of the Forbidden Memories 2 logo and opening hieroglyph panel for use with HD off.
- Restored all 65 native FMII character sprite banks, including the intermediate animation frames, when HD is off.
- Adjusted the HD mouth crops for Mahad and Karim to limit changes to the rest of the face. Other character sprites keep their previous artwork.
- Included compiled Android arm64 code in the PC package. Android still awaits on-device testing.
- Restored the optional HD Textures setting and made it off by default. Native FMII images are used by default. Restart the game after enabling HD.
- Removed mandatory PNG loading for duelist portraits and character sprites. The mod uses its native images with optional HD replacements.
- Restricted the character sprite cache fix to HD Textures mode.

### Equipment

- Extended 42 FMII Equip cards to original monsters absent from FMII, adding 3,253 compatible pairs.
- Compatibility considers type, attribute, level, ATK, ritual, or card family, preserving existing FMII targets, exceptions, and bonuses.
- Hidden-card knowledge moves from Seto Kaiba to Maximillion Pegasus and is also granted to Pharaoh Atem.
- Riryoku and Megamorph now accept all 1,068 eligible monsters. Gearfried the Iron Knight remains excluded.

### Passwords and Shop

- Applied passwords and prices from the Compilation - FM II spreadsheet to all 722 FMII cards, including 175 shared cards that previously used the original values.
- Corrected four prices, respected the eight cards flagged as unavailable for password purchase, and preserved leading zeroes.

### Duelists

- Pharaoh Atem's deck now includes The Winged Dragon of Ra at weight 8 and The Creator of Light at weight 50.
- Corrected the capitalization of Seto Kaiba's surname.

## 0.1.0 — Initial Release

- First public version with campaign, scenes, portraits, character sprites, and an HD opening.
- Added 518 expansion cards and preserved the IDs of the 722 original cards.
- Adapted decks, drops, fusions, rituals, and effects from FMII.
- Added the campaign's 20-duel Palace Challenge.
- Detailed notes are in releases/0.1.0/LEIA-ME.md. The official package SHA-256 is ea2f2baec72fdf7c0d387d8a56abe27a979a4aca95e05c2ff95834b09a2ea3df.
