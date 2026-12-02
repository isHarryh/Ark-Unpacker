ArkUnpacker附加说明文档

# 游戏资源查找指南

> **注意：**  
> - 请在合理范围内使用本程序。根据 BSD 3-Clause 许可证，对于非法使用本程序解包出来的资源造成的侵权行为，作者不承担相应责任。
> - 以下内容基于 **《明日方舟》国服 Android `v2.8.01`（`V080`，2026年12月）** 整理，不同客户端版本与区服（如国际服/日服/韩服）的文件名与路径可能略有差异。
> - 本文档内所有内容仅供参考，如需转载请注明出处。

<!-- spell-checker: disable -->

## 资源导览

资源根目录（**Android**）下的子目录与文件说明：

**Android**  
├─`*.idx` / 资源清单索引（如 `fbf3d0097cb850f8ac5a823ff6cb20eb.idx`）  
├─`[uc]lipsync.ab` / 角色语音口型同步烘焙数据  
├─`[uc]shaders.ab` / 核心与剧情（AVG）着色器  
├─`[uc]uishaders.ab` / UI 着色器与着色器变体  
├─[activity](#activity) / 活动专属界面与资源  
├─[akvt](#akvt-与-arkvent) / Arkvent 探索玩法特效、Spine 与交互物件预制体  
├─anon / 匿名 `.bin` 资源包（游戏数据表、热更新开屏素材、国际化文本等）  
├─[arkvent](#akvt-与-arkvent) / Arkvent 探索玩法通用单元与镜头控制器  
├─[arts](#arts) / 美术图素、图标、立绘、半身像、地图、动态立绘与图集索引中心  
├─[audio](#audio) / 音乐、音效与各语言语音包  
├─[avg](#avg) / 剧情背景、立绘、CG 插图、特效与时间轴  
├─[battle](#battle) / 战斗预制体、敌人预制体与战斗特效  
├─[building](#building) / 基建、宿舍与家具素材  
├─[chararts](#chararts) / 干员默认资源（默认立绘、基建小人与默认战斗皮肤 Spine）  
├─[charpack](#charpack) / 干员战斗角色控制器预制体  
├─config / 战斗与 Buff 模板配置（`buff_template_holder.ab`、`common.ab`）  
├─[crisisv2longterm](#retro-与-crisisv2longterm) / 新版危机合约赛季 UI 与图集  
├─cutin / 角色插入特写资源  
├─graphics / 渲染与反射配置文件  
├─npcpack / NPC Spine 模型与预制体  
├─[pkgrps](#pkgrps) / 打包的战斗预制体组（召唤物/装置、敌方/地图/召唤物特效）  
├─[prefabs](#prefabs) / 通用界面与系统预制体  
├─raw / 未打包原始文件（如 `raw/video/` 下的 `.usm` 过场视频）  
├─[refs](#refs) / 跨包引用的共享资源（敌人 Spine 贴图、集成战略主题、共享特效贴图）  
├─[retro](#retro-与-crisisv2longterm) / 常驻主线与插曲/别传活动回顾资源  
├─[scenes](#scenes) / 关卡与场景数据  
├─shaders / 独立着色器资源包  
├─[skinpack](#skinpack) / 干员与召唤物时装（时装立绘、基建小人与战斗皮肤 Spine）  
├─[spritepack](#spritepack) / 打包的 UI 图集与各类图标  
└─[ui](#ui) / 用户界面、弹窗与各玩法模块 UI  

> **提示：**  
> - 常规 AB 解包仅处理 `.ab` 与 `.bin` 格式的 AssetBundle 文件。`raw/video/` 中的 `.usm` 视频等非 AB 文件会在 AB 解包时跳过——请使用 ArkUnpacker 的**自定义 Criware USM 音视频提取**模式（`-m cu`）对 `raw/video/` 进行提取。  
> - 对于从 `anon/*.bin` 中解包出的加密/FlatBuffers 游戏数据（或其他 TextAsset 数据），请使用 ArkUnpacker 的**自定义文本数据解码**模式（`-m fb`）。  
> - `arts/` 目录下的许多 `*_hub.ab` 仅包含 `.asset` 引用索引（Hub），并不直接包含图片纹理；其实际引用的图片通常打包在 `spritepack/` 中。

---

## 常用资源定位

资源条目较多，可使用浏览器或编辑器的查找功能（如 `Ctrl+F`）来检索关键词。

[返回顶部](#资源导览)

---

### Activity

- `activity/[uc]act{xxx}.ab` 特定活动的界面与资源（如 `[uc]act1museum.ab`、`[uc]act3autochess.ab`、`[uc]act55side.ab`、`[uc]multiv3.ab`、`[uc]vecbreakv2.ab`）  
- `activity/commonassets.ab` 活动通用道具图标与共享素材  

---

### Akvt 与 Arkvent

**Arkvent**（3D 交互探索玩法，用于奇象巡展 `act1arkhub`、活动探索 `ark_odc` 等活动）相关资源：

- `akvt/prfb_fx_0.ab` 玩法专属特效预制体  
- `akvt/prfb_spn_{x}.ab` 玩法专属 Spine 预制体（角色、NPC、敌人与道具）  
- `akvt/prfb_trp_0.ab` 玩法专属交互物件、装置与终端预制体  
- `arkvent/[uc]common.ab` 通用单元与镜头控制器预制体  
- `refs/arts/akvt_spn_art_{x}.ab` `akvt` 引用的 Spine 贴图与图集  
- `scenes/arkvent/` Arkvent 探索场景与地图数据  

---

### Arts

**通用与图标**
- `arts/ui_item_icons_{x}.ab` 物品图标（活动道具 `acticon`、理智补给、信物、材料等；新版本已从 `spritepack/` 迁移至此）  
- `arts/items/` 物品图标索引中心（`icon_hub.ab`、`item_icons_no_tiny_hub.ab`、`item_icons_stack_hub.ab`）  
- `arts/clue_hub.ab` 线索图标  
- `arts/elite_hub.ab` 精英化图标  
- `arts/number_hub.ab` UI 风格化数字图素  
- `arts/potential_hub.ab` 潜能图标  
- `arts/profession_hub.ab`、`arts/profession_large_hub.ab`、`arts/profession_no_shadow_hub.ab`、`arts/friend_assist_profession_hub.ab` 职业图标  
- `arts/misc/profession_icons_hub.ab`、`arts/misc/profession_icons_v2_hub.ab` 职业图标索引中心  
- `arts/rarity_hub.ab` 稀有度星级图标  
- `arts/specialized_hub.ab` 技能专精图标  

**角色、加载图与插画**
- `arts/dynchars/` 动态立绘（Live2D）干员与时装资源（`dyn_illust_*`、`dyn_portrait_*`、`dyn_entrance_*` 及入场音效）  
- `arts/dynavatars_{x}.ab` 动态玩家头像预制体  
- `arts/loadingillusts_{x}.ab` 关卡/界面加载插画（自 `spritepack/` 迁移并扩展）  
- `arts/loadingdecors/` 加载画面装饰素材  
- `arts/charavatars/avatar_hub.ab` 干员头像索引中心（实际图片在 `spritepack/ui_char_avatar_{x}.ab`）  
- `arts/charportraits/portraits_hub.ab` 干员半身像索引中心（实际图片在 `spritepack/char_portrait_{x}.ab`）  
- `arts/shopskinportraits/portrait_hub.ab` 采购中心时装半身像索引中心（实际图片在 `spritepack/arts_shop_skin_portrait_{x}.ab`）  
- `arts/skills/hub_skillicon.ab` 技能图标索引中心（实际图片在 `spritepack/skill_icons_{x}.ab`）  
- `arts/camplogo/logo_hub.ab`、`arts/teamicon/team_icon_hub.ab` 阵营与小队徽章索引中心  
- `arts/enemies/ahub_enemy_icons.ab` 敌人头像索引中心（实际图片在 `spritepack/icon_enemies_{x}.ab`）  

**地图、指引与商店**
- `arts/building/` 基建相关图标与界面美术（如 `[uc]wsbonus.ab`）  
- `arts/guidebookpages/` 新手指引与教学图页资源  
- `arts/guidebooktextprefab/` 指引文本预制体  
- `arts/maps/` 地图地形贴图、3D 网格及光照/效果配置  
- `arts/rglktopic.ab` 集成战略事件/抉择界面插图  
- `arts/shop/` 采购中心美术、家具套装横幅（`furngroup/`）与推荐标签（`recommendshopgroup/`）  
- `arts/effects/` 地图与屏幕视觉特效（`[pack]map.ab`、`[pack]screen.ab`）  

**UI 美术与关卡预览（`arts/ui/`）**
- `arts/ui/stage_mappreview_h2_{stage}_0.ab`、`arts/ui/stage/mappreviews/{stage}.ab` 关卡地图预览缩略图（主线、支线、集成战略、剿灭作战等）  
- `arts/ui/[uc]campaign.ab` 剿灭作战关卡图标  
- `arts/ui/[uc]climbtower.ab` 保全派驻关卡按钮索引中心  
- `arts/ui/[uc]crisisv1.ab`、`arts/ui/[uc]crisisv2.ab` 危机合约界面美术  
- `arts/ui/[uc]openserver.ab`、`arts/ui/[uc]shop.ab`、`arts/ui/[uc]specified6gachapool.ab` 新人活动、采购中心与自选寻访 UI 美术  
- `arts/ui/[pack]skinres.ab` 时装品牌与界面美术  
- `arts/ui/homebackground/` 主界面背景插画与索引中心  
- `arts/ui/hometheme/` 主界面主题皮肤资源（`[uc]tm_*.ab`）  
- `arts/ui/namecardskin/` 个人名片主题皮肤（`[uc]nc_*.ab`）  
- `arts/ui/artgallery/`、`arts/ui/artmagazine/`、`arts/ui/cggallery/` 美术陈列馆、画册与 CG 陈列馆收藏资源  
- `arts/ui/storyreview/` 剧情回顾索引中心与封面  
- `arts/ui/uniequip*/` 干员模组 UI 美术与图集索引中心  
- `arts/ui/specialoperator/` 特限干员 UI 特效与资源  

---

### Audio

- `audio/[uc]profiles.ab` 音频空间混合与混音器配置  
- `audio/autochess_skin_se/` 卫戍协议皮肤/变体音效  
- `audio/custom_se/` 特定玩法/活动自定义音效（如 `act1autochess.ab`）  
- `audio/persist_se/` 常驻与共享音效  
- `audio/sound_beta_2/music/` 背景音乐（BGM）与活动曲目  
- `audio/sound_beta_2/player/` 干员战斗音效  
- `audio/sound_beta_2/enemy/` 敌人战斗音效（另含 `enmy_snd_atk_{x}.ab`、`enmy_snd_imp_{x}.ab`、`enmy_snd_skill_{x}.ab`）  
- `audio/sound_beta_2/btl_snd_{x}.ab` 通用战斗音效  
- `audio/sound_beta_2/avg_se_{x}.ab` 剧情（AVG）音效与环境音  
- `audio/sound_beta_2/cnstrct_snd_{x}.ab` 基建与家具互动音效  
- `audio/sound_beta_2/general_{x}.ab` 通用 UI 与活动音效  
- `audio/sound_beta_2/ambience.ab`、`dialog.ab`、`info.ab`、`vox.ab`、`beta1leaveover.ab` 环境氛围、对话/提示及早期遗留音效  
- `audio/sound_beta_2/voice/` 语音包（日文）  
- `audio/sound_beta_2/voice_cn/` 语音包（中文普通话）  
- `audio/sound_beta_2/voice_en/` 语音包（英文）  
- `audio/sound_beta_2/voice_kr/` 语音包（韩文）  
- `audio/sound_beta_2/voice_custom/` 定制与方言/地域语音包（如中文方言、意大利语、德语等）  

> **提示：**  
> 解包出的语音包内容取决于您本地下载的游戏文件。若某语种语音包未在游戏内下载（或被下载器配置排除），则解包结果中不会包含该语音包。

---

### Avg

- `avg/backgrounds/` 与 `avg/bg/` 剧情背景图（`backgrounds/` 为单图分包，`bg/` 为合包）  
- `avg/characters/` 剧情角色立绘与差分表情  
- `avg/images/` 与 `avg/imgs/` 剧情 CG 插图（`images/` 为单图分包，`imgs/` 为合包）  
- `avg/items/` 剧情道具图片  
- `avg/effects/` 与 `avg/fx/` 剧情视觉特效  
- `avg/animatedkv/` 动态主视觉图  
- `avg/animatetext/` 剧情动态文字印章  
- `avg/spellsticker/` 剧情特殊法术贴纸素材  
- `avg/timeline/` 可交互/过场演出镜头与时间轴资源  
- `avg/[uc]common.ab` 通用剧情动画与遮罩  

---

### Battle

- `battle/[pack]common.ab` 通用战斗资源  
- `battle/enm_pfb_{x}.ab` 与 `battle/enm_pfb_base_0.ab` 敌人预制体与 Spine 骨骼（引用的 Spine 贴图与图集位于 `refs/arts/enm_art_*.ab`）  
- `battle/panel_stage_info.ab` 关卡信息面板预制体  
- `battle/prefabs/effects/` 干员与技能战斗特效预制体  
- `battle/prefabs/levelprefabs/` 特定关卡战斗预制体（如生息演算等）  
- `battle/prefabs/skins/trap.ab` 机关/装置皮肤预制体  
- `battle/prefabs/[uc]dynamicabilities.ab`、`[uc]envsystems.ab`、`[uc]equips.ab`、`[uc]globalbuffs.ab`、`[uc]projectiles.ab`、`[uc]skills.ab`、`[uc]tiles.ab` 核心战斗机制预制体  

---

### Building

- `building/blueprint/[uc]rooms.ab` 基建房间蓝图 UI  
- `building/[pack]room.ab` 打包的基建房间资源  
- `building/diy/arts/`、`materials/`、`prefabs/` 基建宿舍装扮模式与家具素材  
- `building/ui/` 基建各功能模块 UI（`[uc]diy.ab`、`common/`、`meeting/`、`messageleaveboard/`、`recycle/`、`stationblueprint/` 等）  
- `building/vault/` 基建功能室 Sprite 与模型（`[uc]arts.ab`、`[uc]doors.ab`、`[uc]rooms.ab`、`characters/build_char_proto.ab`）  

---

### Chararts

- `chararts/char_{id}_{name}.ab` 每名干员对应一个资源包，包含其默认资源：
  - 默认干员立绘（`illust_char_{...}_1.png`、`_1+.png`、`_2.png`、`_2b.png` 等）  
  - 默认基建 Q 版小人 Spine 模型（`build_char_{...}.prefab` → 导出至 `Building/` 目录）  
  - 默认战斗皮肤 Spine 模型（`defaultskin.prefab` → 导出至 `BattleFront/` 与 `BattleBack/` 目录）  
- `chararts/token_10002_kalts_mon3tr.ab` Mon3tr 的默认立绘资源  
- `chararts/trap_{id}_{name}.ab` 特殊友方/NPC 装置立绘（如 `trap_024_npcsld.ab`、`trap_035_emperor.ab`、`trap_304_izdoc.ab`）  

> **提示：**  
> 动态立绘 / Live2D 资源（`DynIllust`、`DynIllustStart`、`DynPortrait`）**不在** `chararts/` 中，请前往 `arts/dynchars/` 查找。干员半身像和头像则位于 `spritepack/char_portrait_{x}.ab` 与 `spritepack/ui_char_avatar_{x}.ab`。

---

### Charpack

- `charpack/char_{id}_{name}.ab` 每名干员对应一个资源包，包含干员的战斗角色控制器预制体（`dyn/battle/prefabs/characters/char_{...}.prefab`）  

> **提示：**  
> 在当前版本客户端中，干员的战斗 Spine 小人模型已拆包存放在 `chararts/`（默认皮肤）和 `skinpack/`（干员时装）内，而 `charpack/` 主要存放战斗角色控制预制体及其关联引用。

---

### Pkgrps

从原 `battle/prefabs/` 拆分并打包的战斗预制体与特效包：

- `pkgrps/btl_pfb_tokens_{x}.ab` 战斗召唤物、可部署装置与道具 Spine/预制体  
- `pkgrps/btl_pfb_fx_token_{x}.ab` 召唤物与装置特效预制体  
- `pkgrps/btl_pfb_fx_enemy_{x}.ab` 敌人攻击/技能特效预制体  
- `pkgrps/btl_pfb_fx_mapeff_{x}.ab` 地图与关卡环境特效预制体  

---

### Prefabs

- `prefabs/gacha/` 公开招募与干员寻访 UI 及阶段预制体（`gacha_dlg_mgr_host.ab`、`gacha_phase_0.ab`、`gacha_phase_1.ab`）  
- `prefabs/shop/shopkeeper/` 可露希尔（`live_007_closre.ab`）  
- `prefabs/termdescription/` 词条说明弹窗预制体  
- `prefabs/texts/` 带批注文本背景预制体  

---

### Refs

跨多个资源包共用的引用资源：

- `refs/arts/enm_art_{x}.ab` 与 `enm_art_base_0.ab` 敌人 Spine 贴图与模型  
- `refs/arts/akvt_spn_art_{x}.ab` Arkvent 探索玩法 Spine 贴图  
- `refs/arts/rogue_*` 集成战略美术资源  
- `refs/fx/` 共享战斗、技能与 Live2D 特效贴图（`blood`、`color`、`fire`、`flipbook`、`flow`、`lighting`、`mask`、`object`、`pattern`、`ray`、`smoke`、`star`、`trail`、`water`、`overseas/`）  
- `refs/rglktp_rogue_{n}.ab` 与 `rglktp_rogue_{n}add.ab` 集成战略各主题 UI 图素与 Spine 资源（IS#1–IS#6）  
- `refs/rogue_cmnart1.ab`、`rogue_cmnart2.ab` 集成战略通用 UI 美术  

---

### Retro 与 CrisisV2LongTerm

- `retro/permanent_main_{x}.ab` 主线常驻回顾资源（UI 与定制任务管理器）  
- `retro/permanent_sidestory_{x}.ab` 插曲与别传常驻活动资源  
- `crisisv2longterm/[uc]crisis_v2_season_{n}_1.ab` 新版危机合约赛季 UI 与图集  

---

### Scenes

- `scenes/obt/` 按玩法分类的常驻关卡数据：
  - `main/`、`hard/` 主线普通与险地关卡  
  - `campaign/` 剿灭作战关卡  
  - `legion/` 保全派驻关卡  
  - `roguelike/` 集成战略关卡  
  - `sandbox/` 生息演算关卡  
  - `rune/`、`crisis/` 危机合约关卡  
  - `memory/` 干员悖论模拟关卡  
  - `weekly/`、`training/`、`promote/`、`guide/` 物资筹备、训练与新手教学关卡  
- `scenes/activities/` 按活动 ID 分组的活动关卡数据  
- `scenes/arkvent/` Arkvent 探索玩法场景数据  
- `scenes/lightingsettings/`、`done.ab`、`screenshotconfig.ab` 场景光照与配置资源  

---

### Skinpack

- `skinpack/char_{id}_{name}.ab` 每名干员对应一个资源包，包含其所有非默认时装：
  - 时装立绘（`char_{...}_{brand}#{n}.png`、`b.png` 背景变体，以及 `_sp.png` 差分/特殊立绘）  
  - 时装基建 Q 版小人 Spine 模型（`Building/`）  
  - 时装战斗小人 Spine 模型（`BattleFront/`、`BattleBack/`）  
- `skinpack/token_{id}_{name}.ab` 干员召唤物与可部署装置的时装皮肤（如 `token_10002_kalts_mon3tr.ab`、`token_10005_mgllan_drone1.ab`、`token_10020_ling_soul1.ab`、`token_10035_wisdel_wward.ab`、`token_10051_radian_tower1.ab`）  

> **提示：**  
> 动态时装资源（`DynIllust`、`DynIllustStart`、`DynPortrait`）存放在 `arts/dynchars/char_{...}_{skin}.ab`。采购中心时装半身像位于 `spritepack/arts_shop_skin_portrait_{x}.ab`。

---

### Spritepack

> **提示：**  
> 为简洁起见，下方省略或以 `{x}` 代替了诸如 `_h1_0`、`_h2_0`、`_0`、`_1` 等分包后缀。注意：**物品图标**（`arts/ui_item_icons_{x}.ab`）、**加载画面**（`arts/loadingillusts_{x}.ab`）和**关卡地图预览图**（`arts/ui/stage_mappreview_*`、`arts/ui/stage/mappreviews/*`）已位于 `arts/` 下而非 `spritepack/`。

**半身像与头像**
- `spritepack/char_portrait_{x}.ab` 干员半身像  
- `spritepack/arts_shop_skin_portrait_{x}.ab` 采购中心时装半身像  
- `spritepack/ui_char_avatar_{x}.ab` 干员头像  
- `spritepack/icon_enemies_{x}.ab` 敌人头像  
- `spritepack/ui_player_avatar_list_h2_0.ab` 玩家头像  
- `spritepack/cutin_char_{x}.ab` 角色插入特写图素  

**图标、技能与阵营**
- `spritepack/skill_icons_{x}.ab` 干员技能图标  
- `spritepack/ui_sub_profession_icon_hub_h2_0.ab` 职业分支（子职业）图标  
- `spritepack/ui_camp_logo_0.ab` 阵营标志  
- `spritepack/ui_team_icon_h2_0.ab` 小队标志  
- `spritepack/character_sort_type_icon_0.ab` 干员筛选要素图标  
- `spritepack/ui_diff_group_type_hub_h2_0.ab` 难度分组图标  

**基建与家具**
- `spritepack/building_ui_buff_skills_h1_0.ab` 基建技能图标  
- `spritepack/building_ui_clues_h2_0.ab` 会客室线索图标  
- `spritepack/building_ui_music_player_0.ab` 基建音乐播放器图标  
- `spritepack/building_ui_trading_order_icon_0.ab` 贸易站订单图标  
- `spritepack/building_diy_theme_ui_h1_0.ab` 家具套装主题 UI  
- `spritepack/building_select_room_icon_bkg_h1_0.ab` 基建房间选择图标背景  
- `spritepack/fur_icon_{x}.ab` 家具图标  

**干员模组与特限干员**
- `spritepack/ui_equip_big_img_hub_{x}.ab` 模组大图  
- `spritepack/ui_equip_small_img_hub_{x}.ab` 模组小图  
- `spritepack/ui_equip_type_hub_h2_0.ab` 模组类型图标  
- `spritepack/ui_equip_type_direction_hub_h2_0.ab` 模组方向类型图标  
- `spritepack/ui_equip_extra_type_hub_h2_0.ab` 额外模组类型图标  
- `spritepack/ui_uniequip_archive_character_rarity_0.ab` 模组图鉴稀有度图标  
- `spritepack/ui_uniequip_color_shining_hub_h1_0.ab` 模组高亮色板  
- `spritepack/special_operator_elte_icon_{x}.ab`、`spritepack/ui_special_operator_*` 特限干员图标与面板背景  

**蚀刻章**
- `spritepack/ui_medal_banner_list_h1_0.ab` 蚀刻章套组横幅  
- `spritepack/ui_medal_diy_frame_bkg_{x}.ab` 蚀刻章卡槽背景  
- `spritepack/ui_medal_icons_{x}.ab` 蚀刻章图标  

**剧情回顾、档案与陈列馆**
- `spritepack/story_review_chapter_bg_h1_0.ab` 剧情回顾章节背景  
- `spritepack/story_review_mini_activity_bg_h1_*` 故事集入口与试玩封面  
- `spritepack/story_review_mini_char_h1_{act}_0.ab` 干员密录/子故事封面  
- `spritepack/story_review_mini_detail_h1_0.ab` 剧情回顾详情界面图素  
- `spritepack/act_archive_{x}.ab` 活动归档插图与 UI 图素（`act13side`、`act17side`、`act25side`、`rogue`、`sandbox`）  
- `spritepack/cg_gallery_thumbnail_sprites_{x}.ab` CG 陈列馆缩略图  
- `spritepack/art_gallery_*` 美术陈列馆收藏与筛选图素  
- `spritepack/mixstory_*` 主线/合集剧情封面、标志与主视觉图  
- `spritepack/ui_record_note_pic_h1_main_{x}_0.ab` 主线记录笔记插图  

**首页、商店与玩法主题**
- `spritepack/ui_home_act_banner_gacha_h2_0.ab` 首页新寻访宣传横幅  
- `spritepack/ui_home_act_banner_shop_h2_0.ab` 首页采购中心推荐横幅  
- `spritepack/ui_home_act_banner_zone_0.ab` 首页新章节/新活动横幅  
- `spritepack/ui_homebackground_preview_h1_0.ab` 首页背景预览图  
- `spritepack/ui_zone_home_theme_{zone}.ab` 终端区域封面（主线章节、活动、集成战略、生息演算）  
- `spritepack/ui_kv_img_{x}.ab` 时装展示主视觉大图  
- `spritepack/ui_brand_image_hub_0.ab` 时装品牌标志  
- `spritepack/ui_gp_shop_dyn_{x}.ab` 采购中心组合包素材  
- `spritepack/arts_shop_gp_tab_*`、`ui_shop_recommend_template_gift_icon_0.ab` 商店页签与礼包图标  
- `spritepack/ui_recalrune_*` 复现/合约相关符文图素与阵营标志  
- `spritepack/ui_roguelike_topic_item_h1_rogue_{n}_0.ab` 集成战略收藏品图标  
- `spritepack/sandbox_1_stage_mappreview_{x}.ab` 生息演算关卡地图预览图  

**其他**
- `spritepack/chapter_title_bg_h2_0.ab` 章节标题背景  
- `spritepack/ui_main_mission_bg_0.ab` 主线任务背景  
- `spritepack/ui_start_battle_button_h1_0.ab` 开始行动按钮图素  
- `spritepack/ui_charm_icon_list_h1_0.ab` 活动：多索雷斯假日标志物图标  
- `spritepack/ui_key_item_unlock_img_{x}.ab` 关键道具解锁展示图  
- `spritepack/ui_special_story_panel_img_{x}.ab` 特殊剧情面板插图  
- `spritepack/ui_training_camp_stage*.ab` 训练营关卡图标  
- `spritepack/ui_mail_back_0.ab`、`ui_background_item_icon_0.ab`、`item_*_img_h2_0.ab` 邮件底图、背景道具图标与兑换券插图  

---

### UI

**玩法与功能子目录（`ui/*/`）**
- `ui/actarkhub/` 奇象巡展（ArkHub）探索活动 UI  
- `ui/activity/` 各活动专属 UI  
- `ui/archivedynamiccomponent/` 往期支线活动动态档案组件  
- `ui/arkodc/` 活动探索交互 UI（`ark_odc_*`）  
- `ui/autochess/` 卫戍协议（自走棋）玩法与变体皮肤 UI（`autochessvariantskin/`）  
- `ui/bossrush/` 引航者试炼（Boss Rush）战斗 UI  
- `ui/character/`、`ui/characterinfo/`、`ui/characterpotential/`、`ui/characterrepo/` 干员详情、精英化、潜能与列表动画  
- `ui/configs/` 动态 UI 页面与状态配置  
- `ui/cooperate/` 多人协作玩法 UI  
- `ui/emoticon/` 聊天与局内表情贴纸主题  
- `ui/enemyduel/` 争锋频道玩法 UI  
- `ui/firework/`、`ui/pixelmap/` 小游戏 UI（烟花、像素绘图）  
- `ui/footballcup/` 阵地足球锦标活动战斗 UI  
- `ui/friendassist/`、`ui/squadassist/` 助战系统与好友助战编队 UI  
- `ui/gacha/`、`ui/recruit/` 干员寻访与公开招募 UI  
- `ui/giftpackageshop/`、`ui/recommendshop/` 采购中心礼包与推荐页 UI  
- `ui/handbook/`、`ui/handbookv2/` 干员档案、敌人图鉴与关系网 UI  
- `ui/home/` 主界面图素索引中心  
- `ui/kvimg/` 主视觉大图索引中心  
- `ui/legion/` 保全派驻战斗 UI  
- `ui/levelrelatedcameraplugin/` 关卡镜头插件  
- `ui/luaui/wardrobe/` 时装衣柜 Lua UI  
- `ui/mainmapdecro/` 主线地图装饰  
- `ui/medal/` 蚀刻章陈列、版式与 DIY 卡槽 UI（`medalcolumn/`、`medalgrid/`、`sidebar/`）  
- `ui/mission/`、`ui/missionarchive/` 任务弹窗与归档 UI  
- `ui/operation/[uc]openserverv3.ab`、`ui/operation/[uc]returning.ab` 新人/开服与玩家回归活动 UI  
- `ui/pages/` 通用顶层 UI 页面  
- `ui/playeravatar/` 玩家头像选择与展示 UI  
- `ui/retro/` 常驻回顾活动编队主页与装置模板插件（`templatetrap/`）  
- `ui/rglktopic/`、`ui/roguelike.ab` 集成战略各主题与主界面 UI  
- `ui/sandboxperm/`、`ui/sandboxv2/`、`ui/sandboxv3/` 生息演算 UI  
- `ui/skillrange/` 技能攻击范围指示器 UI  
- `ui/skinselect/`、`ui/skinshop/`、`ui/skin_groups.ab` 时装预览、商店与品牌分类 UI  
- `ui/stage/` 选关界面、敌人档案与战斗 UI  
- `ui/storyreadtips/`、`ui/storyreview/` 剧情阅读提示与剧情回顾 UI  
- `ui/strife/` 特殊挑战（Strife）战斗 UI  
- `ui/timelydrop/` 限时掉落活动 UI  
- `ui/uniequip/`、`ui/uniequiparchive/` 干员模组 UI 与图鉴筛选  

**顶层 UI 资源包（`ui/*.ab`）**
- `ui/[pack]charselect.ab`、`ui/[pack]commoncharselect.ab`、`ui/[pack]metaui.ab` 打包干员选择与通用界面 UI  
- `ui/[uc]actarchive.ab`、`ui/[uc]artgallery.ab`、`ui/[uc]artmagazine.ab`、`ui/[uc]cggallery.ab` 活动归档、美术陈列馆、画册与 CG 陈列馆  
- `ui/[uc]battlefinish.ab`、`ui/[uc]sixstar.ab` 战斗结算与六星干员招募/结算界面  
- `ui/[uc]bossrush.ab`、`ui/[uc]campaign.ab`、`ui/[uc]climbtower.ab`、`ui/[uc]crisisv2.ab` 引航者试炼、剿灭作战、保全派驻与危机合约 UI  
- `ui/[uc]charsortfilter.ab`、`ui/[uc]choosechar.ab`、`ui/[uc]squad.ab`、`ui/[uc]stage.ab` 编队、筛选与关卡页 UI  
- `ui/[uc]common.ab`、`ui/[uc]home.ab`、`ui/[uc]itemrepo.ab`、`ui/[uc]shop.ab`、`ui/[uc]pc.ab` 通用、首页、仓库、商店与 PC 客户端 UI  
- `ui/[uc]arknews.ab`、`ui/[uc]birthday.ab`、`ui/[uc]namecardv2.ab`、`ui/[uc]ordergainitem.ab`、`ui/[uc]socialcardalbum.ab` 罗德岛动态频道、生日祝贺、个人名片、道具获取顺序与收藏相册 UI  
- `ui/[uc]roguelikeentry.ab`、`ui/[uc]sandboxpermentry.ab` 集成战略与生息演算入口 UI  
- `ui/[uc]anniv7thmainline.ab`、`ui/[uc]fifthannivmainline.ab`、`ui/[uc]cars.ab`、`ui/[uc]carving.ab`、`ui/[uc]deepsea.ab`、`ui/[uc]dossolesholiday.ab`、`ui/[uc]guntask.ab`、`ui/[uc]informant.ab`、`ui/[uc]mixstory.ab`、`ui/[uc]monopoly.ab`、`ui/[uc]recalrune.ab`、`ui/[uc]rhine.ab`、`ui/[uc]siracusamap.ab`、`ui/[uc]specialoperator.ab`、`ui/[uc]tuning.ab`、`ui/[uc]vasebreaker.ab` 各类大型活动与特殊机制 UI  
- `ui/zonemap_{x}.ab` 主线区域地图背景（`0`–`3`、`misc`）  

[返回顶部](#资源导览)
