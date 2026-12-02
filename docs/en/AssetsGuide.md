Additional Documentation for ArkUnpacker

# Game Resource Navigation Guide

> **Note:**  
> - Please use this tool within reasonable limits. Under the BSD 3-Clause License, the author is not responsible for any infringement caused by illegal use of unpacked resources.
> - The following content is compiled against **Arknights CN Android `v2.8.01` (`V080`, Dec 2026)**. Exact filenames and locations may vary slightly across client versions and servers (e.g., Global/JP/KR).
> - All content in this document is for reference purposes only. Please cite the source if you wish to copy it.

<!-- spell-checker: disable -->

## Resource Overview

Contents stored under the resource root directory (**Android**):

**Android**  
├─`*.idx` / Resource manifest index (e.g., `fbf3d0097cb850f8ac5a823ff6cb20eb.idx`)  
├─`[uc]lipsync.ab` / Lip-sync baked data for character voices  
├─`[uc]shaders.ab` / Core & AVG shaders  
├─`[uc]uishaders.ab` / UI shaders & shader variants  
├─[activity](#activity) / Event-specific UI & assets  
├─[akvt](#akvt-and-arkvent) / Arkvent exploration mode VFX, Spine, and interactive prop prefabs  
├─anon / Anonymous `.bin` bundles (gamedata, hotupdate splash assets, i18n)  
├─[arkvent](#akvt-and-arkvent) / Arkvent exploration mode common unit & camera controllers  
├─[arts](#arts) / Art assets, icons, portraits, maps, dynamic illustrations, and sprite hubs  
├─[audio](#audio) / Music, SFX, and voice packs  
├─[avg](#avg) / Story backgrounds, characters, CGs, effects, and timelines  
├─[battle](#battle) / Battle prefabs, enemy prefabs, and effects  
├─[building](#building) / Base (Infrastructure), dormitories, and furniture  
├─[chararts](#chararts) / Default operator assets (illustrations, base chibi, and default battle skin Spine)  
├─[charpack](#charpack) / Operator battle character controller prefabs  
├─config / Battle & buff template configs (`buff_template_holder.ab`, `common.ab`)  
├─[crisisv2longterm](#retro-and-crisisv2longterm) / Contingency Contract (new version) season UI & atlases  
├─cutin / Character cut-in assets  
├─graphics / Rendering & reflection profiles  
├─npcpack / NPC Spine models & prefabs  
├─[pkgrps](#pkgrps) / Packed battle prefab groups (tokens, summons, enemy/map/token VFX)  
├─[prefabs](#prefabs) / General UI & system prefabs  
├─raw / Unpacked raw files (e.g., `.usm` cutscenes under `raw/video/`)  
├─[refs](#refs) / Shared referenced assets (enemy Spine, IS themes, shared VFX textures)  
├─[retro](#retro-and-crisisv2longterm) / Permanent main story & side story archive assets  
├─[scenes](#scenes) / Stage & level data  
├─shaders / Standalone shader bundles  
├─[skinpack](#skinpack) / Operator & summon outfits (illustrations, base chibi, and battle skin Spine)  
├─[spritepack](#spritepack) / Packed UI sprite atlases & icons  
└─[ui](#ui) / User Interface pages, dialogs, and mode plugins  

> **Tip:**  
> - Standard AB unpacking only processes `.ab` and `.bin` AssetBundle files. Non-AB files such as `.usm` videos under `raw/video/` are skipped during AB unpacking — use ArkUnpacker's **Criware USM Audio/Video Extraction** mode (`-m cu`) on `raw/video/` to extract video/audio.  
> - For encrypted/FlatBuffers game data extracted from `anon/*.bin` (or other TextAssets), use ArkUnpacker's **Decode Text Data** mode (`-m fb`).  
> - In `arts/`, many `*_hub.ab` bundles only contain `.asset` reference hubs rather than image textures; the actual sprites referenced by those hubs are usually packed inside `spritepack/`.

---

## Common Resource Locations

There are many resource entries. You can use your browser or editor's search function (e.g., `Ctrl+F`) to find keywords.

[Back to top](#resource-overview)

---

### Activity

- `activity/[uc]act{xxx}.ab` UI and assets for a specific event (e.g., `[uc]act1museum.ab`, `[uc]act3autochess.ab`, `[uc]act55side.ab`, `[uc]multiv3.ab`, `[uc]vecbreakv2.ab`)  
- `activity/commonassets.ab` Common event item icons and shared assets  

---

### Akvt and Arkvent

Assets for **Arkvent** (the 3D interactive exploration mode used in events such as *ArkHub* `act1arkhub` and *ArkODC* `ark_odc`):

- `akvt/prfb_fx_0.ab` Mode-specific VFX prefabs  
- `akvt/prfb_spn_{x}.ab` Mode-specific Spine prefabs (characters, NPCs, enemies & props)  
- `akvt/prfb_trp_0.ab` Mode-specific interactive prop, trap & terminal prefabs  
- `arkvent/[uc]common.ab` Common unit & camera controller prefabs  
- `refs/arts/akvt_spn_art_{x}.ab` Referenced Spine textures/atlases for `akvt`  
- `scenes/arkvent/` Arkvent exploration stage/map scenes  

---

### Arts

**General & Icons**
- `arts/ui_item_icons_{x}.ab` Item icons (`acticon`, sanity supplies, tokens, materials, etc.; moved from `spritepack/` in newer versions)  
- `arts/items/` Item icon hubs (`icon_hub.ab`, `item_icons_no_tiny_hub.ab`, `item_icons_stack_hub.ab`)  
- `arts/clue_hub.ab` Clue icons  
- `arts/elite_hub.ab` Elite promotion icons  
- `arts/number_hub.ab` Styled UI number sprites  
- `arts/potential_hub.ab` Potential icons  
- `arts/profession_hub.ab`, `arts/profession_large_hub.ab`, `arts/profession_no_shadow_hub.ab`, `arts/friend_assist_profession_hub.ab` Class icons  
- `arts/misc/profession_icons_hub.ab`, `arts/misc/profession_icons_v2_hub.ab` Class icon hubs  
- `arts/rarity_hub.ab` Rarity/star icons  
- `arts/specialized_hub.ab` Skill mastery icons  

**Characters, Loading & Illustrations**
- `arts/dynchars/` Dynamic (Live2D/animated) operator & skin illustration assets (`dyn_illust_*`, `dyn_portrait_*`, `dyn_entrance_*` + entrance audio)  
- `arts/dynavatars_{x}.ab` Dynamic/animated player avatar prefabs  
- `arts/loadingillusts_{x}.ab` Loading screen illustrations (moved/expanded from `spritepack/`)  
- `arts/loadingdecors/` Loading screen decorative assets  
- `arts/charavatars/avatar_hub.ab` Operator avatar reference hub (sprites in `spritepack/ui_char_avatar_{x}.ab`)  
- `arts/charportraits/portraits_hub.ab` Operator half-body portrait reference hub (sprites in `spritepack/char_portrait_{x}.ab`)  
- `arts/shopskinportraits/portrait_hub.ab` Shop skin portrait reference hub (sprites in `spritepack/arts_shop_skin_portrait_{x}.ab`)  
- `arts/skills/hub_skillicon.ab` Skill icon reference hub (sprites in `spritepack/skill_icons_{x}.ab`)  
- `arts/camplogo/logo_hub.ab`, `arts/teamicon/team_icon_hub.ab` Faction/team logo reference hubs  
- `arts/enemies/ahub_enemy_icons.ab` Enemy icon reference hub (sprites in `spritepack/icon_enemies_{x}.ab`)  

**Maps, Guides & Store**
- `arts/building/` Base-related icons & UI art (e.g., `[uc]wsbonus.ab`)  
- `arts/guidebookpages/` Tutorial & guidebook page assets  
- `arts/guidebooktextprefab/` Guidebook text prefabs  
- `arts/maps/` Map terrain textures, 3D meshes, and lighting/effect profiles  
- `arts/rglktopic.ab` Integrated Strategies UI event/choice illustrations  
- `arts/shop/` Store UI assets, furniture set banners (`furngroup/`), and recommendation tags (`recommendshopgroup/`)  
- `arts/effects/` Map & screen visual effects (`[pack]map.ab`, `[pack]screen.ab`)  

**UI Art & Previews (`arts/ui/`)**
- `arts/ui/stage_mappreview_h2_{stage}_0.ab`, `arts/ui/stage/mappreviews/{stage}.ab` Stage map preview thumbnails (main, side stories, IS, annihilation, etc.)  
- `arts/ui/[uc]campaign.ab` Annihilation stage icons  
- `arts/ui/[uc]climbtower.ab` Stationary Security Service stage button hub  
- `arts/ui/[uc]crisisv1.ab`, `arts/ui/[uc]crisisv2.ab` Contingency Contract UI art  
- `arts/ui/[uc]openserver.ab`, `arts/ui/[uc]shop.ab`, `arts/ui/[uc]specified6gachapool.ab` New player, store & selector headhunting UI art  
- `arts/ui/[pack]skinres.ab` Outfit brand/UI art  
- `arts/ui/homebackground/` Home screen background illustrations & hubs  
- `arts/ui/hometheme/` Home screen theme assets (`[uc]tm_*.ab`)  
- `arts/ui/namecardskin/` Profile namecard theme skins (`[uc]nc_*.ab`)  
- `arts/ui/artgallery/`, `arts/ui/artmagazine/`, `arts/ui/cggallery/` Art gallery, magazine & CG gallery collection assets  
- `arts/ui/storyreview/` Story review hubs & covers  
- `arts/ui/uniequip*/` Operator module UI art & sprite hubs  
- `arts/ui/specialoperator/` Special operator UI effects & assets  

---

### Audio

- `audio/[uc]profiles.ab` Audio spatial blend & mixer profiles  
- `audio/autochess_skin_se/` Stronghold Protocol skin/variant SFX  
- `audio/custom_se/` Mode/event-specific custom SFX (e.g., `act1autochess.ab`)  
- `audio/persist_se/` Persistent & shared SFX  
- `audio/sound_beta_2/music/` Background music & event tracks  
- `audio/sound_beta_2/player/` Operator combat SFX  
- `audio/sound_beta_2/enemy/` Enemy SFX (plus `enmy_snd_atk_{x}.ab`, `enmy_snd_imp_{x}.ab`, `enmy_snd_skill_{x}.ab`)  
- `audio/sound_beta_2/btl_snd_{x}.ab` General battle SFX  
- `audio/sound_beta_2/avg_se_{x}.ab` Story SFX & ambient sounds  
- `audio/sound_beta_2/cnstrct_snd_{x}.ab` Base & furniture interaction SFX  
- `audio/sound_beta_2/general_{x}.ab` General UI & event SFX  
- `audio/sound_beta_2/ambience.ab`, `dialog.ab`, `info.ab`, `vox.ab`, `beta1leaveover.ab` Ambient, dialog/UI, and legacy SFX  
- `audio/sound_beta_2/voice/` Voice pack (Japanese)  
- `audio/sound_beta_2/voice_cn/` Voice pack (Mandarin Chinese)  
- `audio/sound_beta_2/voice_en/` Voice pack (English)  
- `audio/sound_beta_2/voice_kr/` Voice pack (Korean)  
- `audio/sound_beta_2/voice_custom/` Custom & dialect voice packs (e.g., regional Chinese, Italian, German, etc.)  

> **Tip:**  
> Extracted voice content depends on your downloaded game files. If a language voice pack is not downloaded in-game (or omitted by your downloader config), it will not appear in the extracted output.

---

### Avg

- `avg/backgrounds/` & `avg/bg/` Story backgrounds (individual bundles in `backgrounds/`, packed bundles in `bg/`)  
- `avg/characters/` Story character sprites & expressions  
- `avg/images/` & `avg/imgs/` Story CG illustrations (individual bundles in `images/`, packed bundles in `imgs/`)  
- `avg/items/` Story item images  
- `avg/effects/` & `avg/fx/` Story visual effects  
- `avg/animatedkv/` Animated key visuals  
- `avg/animatetext/` Animated story text stamps  
- `avg/spellsticker/` Special story spell stickers  
- `avg/timeline/` Playable/cutscene camera & timeline assets  
- `avg/[uc]common.ab` Common AVG animations & masks  

---

### Battle

- `battle/[pack]common.ab` Common battle resources  
- `battle/enm_pfb_{x}.ab` & `battle/enm_pfb_base_0.ab` Enemy prefabs & Spine skeletons (referenced Spine textures/assets are in `refs/arts/enm_art_*.ab`)  
- `battle/panel_stage_info.ab` Stage info panel prefab  
- `battle/prefabs/effects/` Operator & skill battle VFX prefabs  
- `battle/prefabs/levelprefabs/` Stage-specific battle prefabs (e.g., Reclamation Algorithm)  
- `battle/prefabs/skins/trap.ab` Trap skin prefabs  
- `battle/prefabs/[uc]dynamicabilities.ab`, `[uc]envsystems.ab`, `[uc]equips.ab`, `[uc]globalbuffs.ab`, `[uc]projectiles.ab`, `[uc]skills.ab`, `[uc]tiles.ab` Core battle mechanics prefabs  

---

### Building

- `building/blueprint/[uc]rooms.ab` Base room blueprint UI  
- `building/[pack]room.ab` Packed base room assets  
- `building/diy/arts/`, `materials/`, `prefabs/` Base dormitory decoration & furniture assets  
- `building/ui/` Base UI modules (`[uc]diy.ab`, `common/`, `meeting/`, `messageleaveboard/`, `recycle/`, `stationblueprint/`, etc.)  
- `building/vault/` Base facility sprites & models (`[uc]arts.ab`, `[uc]doors.ab`, `[uc]rooms.ab`, `characters/build_char_proto.ab`)  

---

### Chararts

- `chararts/char_{id}_{name}.ab` One bundle per operator containing default assets:
  - Default operator illustrations (`illust_char_{...}_1.png`, `_1+.png`, `_2.png`, `_2b.png`, etc.)  
  - Base (Infrastructure) chibi Spine model (`build_char_{...}.prefab` → exported under `Building/`)  
  - Default battle skin Spine model (`defaultskin.prefab` → exported under `BattleFront/` & `BattleBack/`)  
- `chararts/token_10002_kalts_mon3tr.ab` Default illustration assets for Mon3tr  
- `chararts/trap_{id}_{name}.ab` Illustrations for special ally/NPC traps (e.g., `trap_024_npcsld.ab`, `trap_035_emperor.ab`, `trap_304_izdoc.ab`)  

> **Tip:**  
> Live2D / dynamic illustrations (`DynIllust`, `DynIllustStart`, `DynPortrait`) are **not** inside `chararts/`; check `arts/dynchars/` instead. Operator half-body portraits and avatars are in `spritepack/char_portrait_{x}.ab` and `spritepack/ui_char_avatar_{x}.ab`.

---

### Charpack

- `charpack/char_{id}_{name}.ab` One bundle per operator containing the operator's battle character controller prefab (`dyn/battle/prefabs/characters/char_{...}.prefab`)  

> **Tip:**  
> In modern client versions, operator battle Spine models are packed inside `chararts/` (default skin) and `skinpack/` (outfits), while `charpack/` primarily holds the combat character prefabs and references.

---

### Pkgrps

Packed battle prefab & VFX bundles (split out from `battle/prefabs/`):

- `pkgrps/btl_pfb_tokens_{x}.ab` Battle tokens, deployable devices, and summon Spine/prefabs  
- `pkgrps/btl_pfb_fx_token_{x}.ab` Token & summon VFX prefabs  
- `pkgrps/btl_pfb_fx_enemy_{x}.ab` Enemy attack/skill VFX prefabs  
- `pkgrps/btl_pfb_fx_mapeff_{x}.ab` Map & stage environmental VFX prefabs  

---

### Prefabs

- `prefabs/gacha/` Recruitment / Headhunting UI & phase prefabs (`gacha_dlg_mgr_host.ab`, `gacha_phase_0.ab`, `gacha_phase_1.ab`)  
- `prefabs/shop/shopkeeper/` Closure (`live_007_closre.ab`)  
- `prefabs/termdescription/` Term tooltip popup prefabs  
- `prefabs/texts/` Commented text background prefabs  

---

### Refs

Shared referenced assets used across multiple bundles:

- `refs/arts/enm_art_{x}.ab` & `enm_art_base_0.ab` Enemy Spine textures & models  
- `refs/arts/akvt_spn_art_{x}.ab` Arkvent exploration mode Spine textures  
- `refs/arts/rogue_*` Integrated Strategies art assets  
- `refs/fx/` Shared battle, skill, and Live2D VFX textures (`blood`, `color`, `fire`, `flipbook`, `flow`, `lighting`, `mask`, `object`, `pattern`, `ray`, `smoke`, `star`, `trail`, `water`, `overseas/`)  
- `refs/rglktp_rogue_{n}.ab` & `rglktp_rogue_{n}add.ab` Integrated Strategies theme UI sprites & Spine assets (IS#1–IS#6)  
- `refs/rogue_cmnart1.ab`, `rogue_cmnart2.ab` Common Integrated Strategies UI art  

---

### Retro and CrisisV2LongTerm

- `retro/permanent_main_{x}.ab` Permanent Main Story archive assets (UI & custom mission holders)  
- `retro/permanent_sidestory_{x}.ab` Permanent Side Story & Intermezzi archive assets  
- `crisisv2longterm/[uc]crisis_v2_season_{n}_1.ab` Contingency Contract (new version) season UI & atlases  

---

### Scenes

- `scenes/obt/` Permanent stage data organized by mode:
  - `main/`, `hard/` Main story normal & adverse/hard stages  
  - `campaign/` Annihilation stages  
  - `legion/` Stationary Security Service stages  
  - `roguelike/` Integrated Strategies stages  
  - `sandbox/` Reclamation Algorithm stages  
  - `rune/`, `crisis/` Contingency Contract stages  
  - `memory/` Operator Paradox Simulation stages  
  - `weekly/`, `training/`, `promote/`, `guide/` Supply, training, and tutorial stages  
- `scenes/activities/` Event stage data grouped by activity ID  
- `scenes/arkvent/` Arkvent exploration mode scene data  
- `scenes/lightingsettings/`, `done.ab`, `screenshotconfig.ab` Scene lighting & config assets  

---

### Skinpack

- `skinpack/char_{id}_{name}.ab` One bundle per operator containing all of their non-default outfits:
  - Outfit illustrations (`char_{...}_{brand}#{n}.png`, `b.png` background variants, and `_sp.png` alternate/special illustrations)  
  - Outfit base chibi Spine models (`Building/`)  
  - Outfit battle chibi Spine models (`BattleFront/`, `BattleBack/`)  
- `skinpack/token_{id}_{name}.ab` Outfit skins for operator summons & deployable tokens (e.g., `token_10002_kalts_mon3tr.ab`, `token_10005_mgllan_drone1.ab`, `token_10020_ling_soul1.ab`, `token_10035_wisdel_wward.ab`, `token_10051_radian_tower1.ab`)  

> **Tip:**  
> Dynamic / Live2D skin assets (`DynIllust`, `DynIllustStart`, `DynPortrait`) are stored in `arts/dynchars/char_{...}_{skin}.ab`. Outfit shop half-body portraits are in `spritepack/arts_shop_skin_portrait_{x}.ab`.

---

### Spritepack

> **Tip:**  
> For simplicity, suffixes such as `_h1_0`, `_h2_0`, `_0`, `_1`, etc. are omitted or written as `{x}` below. Note that **item icons** (`arts/ui_item_icons_{x}.ab`), **loading screens** (`arts/loadingillusts_{x}.ab`), and **stage map previews** (`arts/ui/stage_mappreview_*`, `arts/ui/stage/mappreviews/*`) are located under `arts/` rather than `spritepack/`.

**Portraits & Avatars**
- `spritepack/char_portrait_{x}.ab` Operator half-body portraits  
- `spritepack/arts_shop_skin_portrait_{x}.ab` Outfit shop half-body portraits  
- `spritepack/ui_char_avatar_{x}.ab` Operator avatars  
- `spritepack/icon_enemies_{x}.ab` Enemy avatars  
- `spritepack/ui_player_avatar_list_h2_0.ab` Player avatars  
- `spritepack/cutin_char_{x}.ab` Character cut-in sprites  

**Icons, Skills & Factions**
- `spritepack/skill_icons_{x}.ab` Operator skill icons  
- `spritepack/ui_sub_profession_icon_hub_h2_0.ab` Subclass (branch) icons  
- `spritepack/ui_camp_logo_0.ab` Faction logos  
- `spritepack/ui_team_icon_h2_0.ab` Team/squad logos  
- `spritepack/character_sort_type_icon_0.ab` Operator filter icons  
- `spritepack/ui_diff_group_type_hub_h2_0.ab` Difficulty group icons  

**Base & Furniture**
- `spritepack/building_ui_buff_skills_h1_0.ab` Base skill icons  
- `spritepack/building_ui_clues_h2_0.ab` Reception room clue icons  
- `spritepack/building_ui_music_player_0.ab` Base music player sprites  
- `spritepack/building_ui_trading_order_icon_0.ab` Trading post order icons  
- `spritepack/building_diy_theme_ui_h1_0.ab` Furniture set theme UI  
- `spritepack/building_select_room_icon_bkg_h1_0.ab` Base room selection icon backgrounds  
- `spritepack/fur_icon_{x}.ab` Furniture item icons  

**Operator Modules & Special Operators**
- `spritepack/ui_equip_big_img_hub_{x}.ab` Module large images  
- `spritepack/ui_equip_small_img_hub_{x}.ab` Module small images  
- `spritepack/ui_equip_type_hub_h2_0.ab` Module type icons  
- `spritepack/ui_equip_type_direction_hub_h2_0.ab` Module type direction icons  
- `spritepack/ui_equip_extra_type_hub_h2_0.ab` Extra module type icons  
- `spritepack/ui_uniequip_archive_character_rarity_0.ab` Module archive rarity icons  
- `spritepack/ui_uniequip_color_shining_hub_h1_0.ab` Module highlight colors  
- `spritepack/special_operator_elte_icon_{x}.ab`, `spritepack/ui_special_operator_*` Special operator icons & board backgrounds  

**Medals**
- `spritepack/ui_medal_banner_list_h1_0.ab` Medal set banners  
- `spritepack/ui_medal_diy_frame_bkg_{x}.ab` Medal frame backgrounds  
- `spritepack/ui_medal_icons_{x}.ab` Medal icons  

**Story Review, Archives & Galleries**
- `spritepack/story_review_chapter_bg_h1_0.ab` Story review chapter backgrounds  
- `spritepack/story_review_mini_activity_bg_h1_*` Story collection entry & trial covers  
- `spritepack/story_review_mini_char_h1_{act}_0.ab` Sub-story / vignette covers  
- `spritepack/story_review_mini_detail_h1_0.ab` Story review detail UI sprites  
- `spritepack/act_archive_{x}.ab` Event archive illustrations & UI sprites (`act13side`, `act17side`, `act25side`, `rogue`, `sandbox`)  
- `spritepack/cg_gallery_thumbnail_sprites_{x}.ab` CG gallery thumbnails  
- `spritepack/art_gallery_*` Art gallery collection & filter sprites  
- `spritepack/mixstory_*` Main story / mixstory covers, logos & key visuals  
- `spritepack/ui_record_note_pic_h1_main_{x}_0.ab` Main story record note illustrations  

**Home, Shop & Mode Themes**
- `spritepack/ui_home_act_banner_gacha_h2_0.ab` Home headhunting banner  
- `spritepack/ui_home_act_banner_shop_h2_0.ab` Home store recommendation banner  
- `spritepack/ui_home_act_banner_zone_0.ab` Home new chapter/event banner  
- `spritepack/ui_homebackground_preview_h1_0.ab` Home background previews  
- `spritepack/ui_zone_home_theme_{zone}.ab` Terminal zone covers (main chapters, events, IS, RA)  
- `spritepack/ui_kv_img_{x}.ab` Outfit showcase key visuals  
- `spritepack/ui_brand_image_hub_0.ab` Outfit brand logos  
- `spritepack/ui_gp_shop_dyn_{x}.ab` Store pack/bundle assets  
- `spritepack/arts_shop_gp_tab_*`, `ui_shop_recommend_template_gift_icon_0.ab` Store tab & gift icons  
- `spritepack/ui_recalrune_*` Recalibration / Contingency-related rune sprites & camp logos  
- `spritepack/ui_roguelike_topic_item_h1_rogue_{n}_0.ab` Integrated Strategies collectible icons  
- `spritepack/sandbox_1_stage_mappreview_{x}.ab` Reclamation Algorithm stage map previews  

**Others**
- `spritepack/chapter_title_bg_h2_0.ab` Chapter title backgrounds  
- `spritepack/ui_main_mission_bg_0.ab` Main mission backgrounds  
- `spritepack/ui_start_battle_button_h1_0.ab` Start battle button sprites  
- `spritepack/ui_charm_icon_list_h1_0.ab` Event: Dossoles Holiday sticker/charm icons  
- `spritepack/ui_key_item_unlock_img_{x}.ab` Key item unlock images  
- `spritepack/ui_special_story_panel_img_{x}.ab` Special story panel images  
- `spritepack/ui_training_camp_stage*.ab` Training camp stage icons  
- `spritepack/ui_mail_back_0.ab`, `ui_background_item_icon_0.ab`, `item_*_img_h2_0.ab` Misc UI backgrounds & voucher images  

---

### UI

**Mode & Feature Subdirectories (`ui/*/`)**
- `ui/actarkhub/` ArkHub exploration event UI  
- `ui/activity/` Event-specific UI  
- `ui/archivedynamiccomponent/` Dynamic archive components for past side stories  
- `ui/arkodc/` ArkODC event exploration UI (`ark_odc_*`)  
- `ui/autochess/` Stronghold Protocol (auto-chess) mode & variant skin UI (`autochessvariantskin/`)  
- `ui/bossrush/` Trials for Navigator (Boss Rush) battle UI  
- `ui/character/`, `ui/characterinfo/`, `ui/characterpotential/`, `ui/characterrepo/` Operator detail, promotion, potential, and roster animations  
- `ui/configs/` Dynamic UI page & state configs  
- `ui/cooperate/` Co-op / multiplayer battle UI  
- `ui/emoticon/` Chat/in-game sticker themes  
- `ui/enemyduel/` Enemy Duel mode UI  
- `ui/firework/`, `ui/pixelmap/` Mini-game UI (fireworks, pixel drawing)  
- `ui/footballcup/` Football Cup event battle UI  
- `ui/friendassist/`, `ui/squadassist/` Support unit & friend assist UI  
- `ui/gacha/`, `ui/recruit/` Headhunting & Recruitment UI  
- `ui/giftpackageshop/`, `ui/recommendshop/` Store bundle & recommendation UI  
- `ui/handbook/`, `ui/handbookv2/` Operator Records & Enemy/Network Archive UI  
- `ui/home/` Home screen sprite hub  
- `ui/kvimg/` Key visual picture hub  
- `ui/legion/` Stationary Security Service battle UI  
- `ui/levelrelatedcameraplugin/` Stage camera plugins  
- `ui/luaui/wardrobe/` Outfit wardrobe Lua UI  
- `ui/mainmapdecro/` Main story map decorations  
- `ui/medal/` Medal set display, layout & DIY frame UI (`medalcolumn/`, `medalgrid/`, `sidebar/`)  
- `ui/mission/`, `ui/missionarchive/` Mission dialogs & archives  
- `ui/operation/[uc]openserverv3.ab`, `ui/operation/[uc]returning.ab` New player / server launch & returning player event UI  
- `ui/pages/` General top-level UI pages  
- `ui/playeravatar/` Player avatar selection & display UI  
- `ui/retro/` Retro event squad home & template trap plugins (`templatetrap/`)  
- `ui/rglktopic/`, `ui/roguelike.ab` Integrated Strategies topic & main UI  
- `ui/sandboxperm/`, `ui/sandboxv2/`, `ui/sandboxv3/` Reclamation Algorithm UI  
- `ui/skillrange/` Skill attack range indicator UI  
- `ui/skinselect/`, `ui/skinshop/`, `ui/skin_groups.ab` Outfit preview, shop, and brand groups  
- `ui/stage/` Stage selection, enemy handbook, and battle UI  
- `ui/storyreadtips/`, `ui/storyreview/` Story reading tips & Story Review UI  
- `ui/strife/` Strife mode battle UI  
- `ui/timelydrop/` Limited-time drop event UI  
- `ui/uniequip/`, `ui/uniequiparchive/` Operator Module UI & archive filters  

**Top-level UI Bundles (`ui/*.ab`)**
- `ui/[pack]charselect.ab`, `ui/[pack]commoncharselect.ab`, `ui/[pack]metaui.ab` Packed character select & meta UI  
- `ui/[uc]actarchive.ab`, `ui/[uc]artgallery.ab`, `ui/[uc]artmagazine.ab`, `ui/[uc]cggallery.ab` Archives, art gallery, magazine & CG gallery  
- `ui/[uc]battlefinish.ab`, `ui/[uc]sixstar.ab` Battle result & 6-star recruitment/finish screens  
- `ui/[uc]bossrush.ab`, `ui/[uc]campaign.ab`, `ui/[uc]climbtower.ab`, `ui/[uc]crisisv2.ab` Trials for Navigator, Annihilation, SSS & Contingency Contract UI  
- `ui/[uc]charsortfilter.ab`, `ui/[uc]choosechar.ab`, `ui/[uc]squad.ab`, `ui/[uc]stage.ab` Squad, filter & stage UI  
- `ui/[uc]common.ab`, `ui/[uc]home.ab`, `ui/[uc]itemrepo.ab`, `ui/[uc]shop.ab`, `ui/[uc]pc.ab` Common, home, depot, shop & PC client UI  
- `ui/[uc]arknews.ab`, `ui/[uc]birthday.ab`, `ui/[uc]namecardv2.ab`, `ui/[uc]ordergainitem.ab`, `ui/[uc]socialcardalbum.ab` Rhodes Island Dynamic Channel, birthday, profile namecard, item order & album UI  
- `ui/[uc]roguelikeentry.ab`, `ui/[uc]sandboxpermentry.ab` Integrated Strategies & Reclamation Algorithm entry UI  
- `ui/[uc]anniv7thmainline.ab`, `ui/[uc]fifthannivmainline.ab`, `ui/[uc]cars.ab`, `ui/[uc]carving.ab`, `ui/[uc]deepsea.ab`, `ui/[uc]dossolesholiday.ab`, `ui/[uc]guntask.ab`, `ui/[uc]informant.ab`, `ui/[uc]mixstory.ab`, `ui/[uc]monopoly.ab`, `ui/[uc]recalrune.ab`, `ui/[uc]rhine.ab`, `ui/[uc]siracusamap.ab`, `ui/[uc]specialoperator.ab`, `ui/[uc]tuning.ab`, `ui/[uc]vasebreaker.ab` Event & special mechanic UI  
- `ui/zonemap_{x}.ab` Main story zone map backgrounds (`0`–`3`, `misc`)  

[Back to top](#resource-overview)
