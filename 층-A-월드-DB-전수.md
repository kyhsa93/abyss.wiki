# 층 A — 월드 DB 전수

> **2026-09-13 기준**: 1절이 지목한 *"있는데 안 읽는 필드"* 목록이
> 전부 닫혔다 — `MCLY`/`MCAL`(지면 칠), `MODF` 회전, `MDDF` 크기, 그리고
> 마지막까지 남았던 `holes`(동굴 입구) 까지. 그 사이에 새로 읽기 시작한 표:
> `gameobject`(1,365개), `creature_template_spell`, `smart_scripts`,
> `conditions`, `creature_formations`, `pool_*`, `spell_threat`,
> `player_class_stats`, `player_race_stats`, `npc_vendor`, `trainer_spell`,
> `item_template`, `game_graveyard`, `game_weather`, `areatrigger_involvedrelation`.


이슈 [#43](https://github.com/kyhsa93/abyss/issues/43)

`azerothcore-wotlk/data/sql/base/db_world/` 에 mysqldump 형식으로 들어 있는 것.
받으면 끝이고, [배포 경계](저작권과-배포-경계)의 기준으로 거르면 된다. 사실상
**게임 컨텐츠 전부**가 여기 있다.

아래 숫자는 전부 2026-09-11에 master를 받아서 직접 센 것이다.

## 1. 먼저 알아야 할 세 가지 사실

### (1) 309개 중 104개는 비어 있다

스키마만 있고 행이 하나도 없는 테이블이 **104개**다. 그중 95개가 `*_dbc`이고,
나머지 9개는 `creature_sparring`, `game_event_condition`, `game_event_model_equip`,
`game_event_prerequisite`, `game_event_quest_condition`, `module_string`,
`module_string_locale`, `playercreateinfo_spell_custom`, `waypoint_data_addon`.

**테이블이 있다는 것이 데이터가 있다는 뜻이 아니다.** 파이프라인이 "이 테이블에서
읽는다"고 적힌 코드를 가지고 있는데 실제로는 0행이면, 조용히 아무것도 안 하고
지나간다. 이런 건 검사가 잡아야 한다.

### (2) 296 MiB 중 178 MiB가 번역이다

`*_locale` 테이블 **18개, 1,515,995행, 178.0 MiB**. 전체 크기의 **60%**다.
[배포 경계](저작권과-배포-경계)에서 문장을 쓰지 않기로 했으므로 **통째로 버린다.**
여기에 `broadcast_text`(9 MB), `npc_text`(3.5 MB), `page_text` 같은 원문
테이블까지 더하면 200 MiB 넘게 사라진다.

### (3) `*_dbc` 테이블은 **110개인데 15개만 채워져 있다**

아제로스코어는 클라이언트 DBC를 SQL로 옮기는 작업을 진행 중이고, 그래서
`*_dbc` 테이블은 이동 중인 경계선이다. 채워져 있는 15개:

| 테이블 | 행 |
| --- | ---: |
| `spell_dbc` | 4,491 |
| `gtcombatratings_dbc` | 3,200 |
| `gtregenmpperspt_dbc` | 1,100 |
| `gtregenhpperspt_dbc` | 1,100 |
| `gtoctregenhp_dbc` | 1,100 |
| `gtchancetospellcrit_dbc` | 1,100 |
| `gtchancetomeleecrit_dbc` | 1,100 |
| `factiontemplate_dbc` | 841 |
| `spelldifficulty_dbc` | 604 |
| `gtoctclasscombatratingscalar_dbc` | 352 |
| `gtnpcmanacostscaler_dbc` | 100 |
| `gtbarbershopcostbase_dbc` | 100 |
| `gtchancetospellcritbase_dbc` | 11 |
| `gtchancetomeleecritbase_dbc` | 11 |
| `achievement_dbc` | 3 |

나머지 95개 — `chrclasses_dbc`, `chrraces_dbc`, `areatable_dbc`, `spellrange_dbc`,
`spellduration_dbc`, `talent_dbc`, `skillline_dbc`, `map_dbc`, `faction_dbc` … — 는
**전부 0행이다.** 클라이언트에서 와야 한다 ([층 C](층-C-DBC-112종)).

**규칙이 하나 나온다.** 파이프라인은 "있으면 SQL, 없으면 DBC"로 짜되, **어느
쪽에서 왔는지를 판정하는 것은 코드가 아니라 검사여야 한다.** 위 목록을 코드에
박아 두면 다음 업스트림 동기화에서 조용히 틀린다.

한 가지 좋은 소식: **채워진 15개는 전투 계산의 보간표다.** `gtCombatRatings`,
`gtChanceToMeleeCrit`, `gtOCTRegenHP`, `gtRegenMPPerSpt` — 전투 공식에 쓰는
표가 이미 AGPL 저장소 안에 있다.

## 2. 조인 사슬

슬라이스를 자를 때 따라가야 하는 길. 자세한 것은 각 데이터 페이지에.

```
creature (위치)
  └→ creature_template (종류)
       ├→ creature_template_addon / creature_addon    오라·이모트
       ├→ creature_equip_template                     무기
       ├→ creature_template_movement · waypoint_data  경로
       ├→ creature_template_spell / _resistance / creature_immunities
       ├→ creature_classlevelstats                    레벨별 기초값
       ├→ creature_text (+ broadcast_text)            대사 ← 버린다
       ├→ creature_loot_template ─→ reference_loot_template (재귀)
       │                        └→ item_template
       ├→ creature_onkill_reputation
       ├→ creature_queststarter / _questender ─→ quest_template (+ 13개 테이블)
       └→ smart_scripts (source_type=0)               행동

gameobject ─→ gameobject_template ─→ gameobject_loot_template, Lock.dbc

conditions ── 위 거의 전부에 조건을 건다
```

**`conditions` 를 빼면 데이터가 거짓말을 한다.** 퀘스트가 보이는 조건, 전리품이
떨어지는 조건, 대화 선택지가 나타나는 조건이 전부 저 테이블 하나에 모여 있다.

## 3. 전수 표

전체 **309개 테이블 / 2,901,106행 / 296 MiB**.

### 크리처 — 31개 테이블, 673,182행, 43.4 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `creature_template_locale` | 196,827 | 5 | 10289 KiB |
| `creature` | 149,879 | 27 | 14707 KiB |
| `creature_loot_template` | 93,667 | 10 | 6571 KiB |
| `creature_template_model` | 40,213 | 6 | 1040 KiB |
| `creature_addon` | 35,300 | 8 | 959 KiB |
| `creature_template` | 29,947 | 55 | 5296 KiB |
| `creature_model_info` | 24,143 | 6 | 562 KiB |
| `creature_text` | 18,591 | 13 | 2108 KiB |
| `creature_text_locale` | 14,693 | 5 | 1152 KiB |
| `creature_template_addon` | 11,992 | 8 | 310 KiB |
| `creature_equip_template` | 10,854 | 6 | 289 KiB |
| `creature_template_spell` | 9,556 | 4 | 210 KiB |
| `creature_questender` | 7,901 | 2 | 110 KiB |
| `creature_queststarter` | 7,447 | 2 | 103 KiB |
| `creature_formations` | 6,021 | 7 | 162 KiB |
| `creature_template_movement` | 4,528 | 8 | 116 KiB |
| `creature_questitem` | 4,416 | 4 | 80 KiB |
| `creature_template_resistance` | 2,209 | 4 | 42 KiB |
| `creature_onkill_reputation` | 2,070 | 10 | 66 KiB |
| `creature_summon_groups` | 1,256 | 11 | 105 KiB |
| `creature_default_trainer` | 806 | 2 | 11 KiB |
| `creature_immunities` | 456 | 9 | 69 KiB |
| `creature_classlevelstats` | 400 | 18 | 30 KiB |
| `creature_movement_override` | 10 | 8 | 3 KiB |
| `creature_sparring` | 0 | 2 | 2 KiB |
| `creaturedisplayinfo_dbc` | 0 | 16 | 3 KiB |
| `creaturedisplayinfoextra_dbc` | 0 | 21 | 3 KiB |
| `creaturefamily_dbc` | 0 | 28 | 4 KiB |
| `creaturemodeldata_dbc` | 0 | 28 | 3 KiB |
| `creaturespelldata_dbc` | 0 | 9 | 2 KiB |
| `creaturetype_dbc` | 0 | 19 | 3 KiB |

### 게임오브젝트 — 12개 테이블, 312,091행, 20.5 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `gameobject_template_locale` | 152,487 | 5 | 6851 KiB |
| `gameobject` | 96,624 | 21 | 10071 KiB |
| `gameobject_template` | 21,581 | 35 | 2292 KiB |
| `gameobject_template_addon` | 21,493 | 9 | 552 KiB |
| `gameobject_loot_template` | 17,968 | 10 | 1192 KiB |
| `gameobject_questitem` | 863 | 4 | 18 KiB |
| `gameobject_questender` | 457 | 2 | 9 KiB |
| `gameobject_queststarter` | 457 | 2 | 9 KiB |
| `gameobject_addon` | 109 | 7 | 6 KiB |
| `gameobject_summon_groups` | 52 | 14 | 8 KiB |
| `gameobjectartkit_dbc` | 0 | 8 | 2 KiB |
| `gameobjectdisplayinfo_dbc` | 0 | 19 | 3 KiB |

### 퀘스트 — 17개 테이블, 253,628행, 64.3 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `quest_template_locale` | 61,287 | 12 | 38178 KiB |
| `quest_poi_points` | 57,162 | 6 | 1403 KiB |
| `quest_offer_reward_locale` | 48,058 | 4 | 11569 KiB |
| `quest_request_items_locale` | 29,683 | 4 | 4047 KiB |
| `quest_poi` | 18,771 | 9 | 507 KiB |
| `quest_template` | 9,464 | 105 | 6869 KiB |
| `quest_template_addon` | 9,464 | 18 | 421 KiB |
| `quest_offer_reward` | 8,660 | 11 | 1920 KiB |
| `quest_request_items` | 7,757 | 5 | 766 KiB |
| `quest_details` | 2,951 | 10 | 83 KiB |
| `quest_greeting` | 206 | 6 | 30 KiB |
| `quest_money_reward` | 80 | 11 | 6 KiB |
| `quest_greeting_locale` | 75 | 5 | 16 KiB |
| `quest_mail_sender` | 10 | 2 | 2 KiB |
| `questfactionreward_dbc` | 0 | 11 | 2 KiB |
| `questsort_dbc` | 0 | 18 | 3 KiB |
| `questxp_dbc` | 0 | 11 | 2 KiB |

### 아이템 — 14개 테이블, 437,942행, 37.1 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `item_template_locale` | 342,652 | 5 | 20604 KiB |
| `item_template` | 46,096 | 138 | 15781 KiB |
| `item_enchantment_template` | 28,594 | 3 | 466 KiB |
| `item_set_names_locale` | 14,850 | 4 | 796 KiB |
| `item_loot_template` | 3,269 | 10 | 238 KiB |
| `item_set_names` | 2,481 | 4 | 106 KiB |
| `item_dbc` | 0 | 8 | 2 KiB |
| `itembagfamily_dbc` | 0 | 18 | 3 KiB |
| `itemdisplayinfo_dbc` | 0 | 25 | 3 KiB |
| `itemextendedcost_dbc` | 0 | 16 | 2 KiB |
| `itemlimitcategory_dbc` | 0 | 20 | 3 KiB |
| `itemrandomproperties_dbc` | 0 | 24 | 4 KiB |
| `itemrandomsuffix_dbc` | 0 | 29 | 4 KiB |
| `itemset_dbc` | 0 | 53 | 5 KiB |

### 주문 — 34개 테이블, 19,030행, 3.6 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `spell_dbc` | 4,491 | 234 | 3106 KiB |
| `spell_ranks` | 3,502 | 3 | 57 KiB |
| `spell_script_names` | 2,698 | 2 | 109 KiB |
| `spell_bonus_data` | 1,270 | 6 | 61 KiB |
| `spell_cooldown_overrides` | 1,064 | 6 | 67 KiB |
| `spell_proc` | 893 | 16 | 40 KiB |
| `spell_proc_event` | 840 | 12 | 32 KiB |
| `spell_area` | 722 | 10 | 26 KiB |
| `spell_target_position` | 684 | 8 | 33 KiB |
| `spell_linked_spell` | 609 | 4 | 33 KiB |
| `spelldifficulty_dbc` | 604 | 5 | 17 KiB |
| `spell_group` | 532 | 2 | 9 KiB |
| `spell_custom_attr` | 413 | 2 | 8 KiB |
| `spell_loot_template` | 163 | 10 | 10 KiB |
| `spell_scripts` | 130 | 11 | 7 KiB |
| `spell_threat` | 106 | 4 | 4 KiB |
| `spell_cone` | 76 | 2 | 3 KiB |
| `spell_group_stack_rules` | 69 | 3 | 4 KiB |
| `spell_required` | 50 | 2 | 3 KiB |
| `spell_pet_auras` | 49 | 4 | 3 KiB |
| `spell_enchant_proc_data` | 42 | 5 | 3 KiB |
| `spell_mixology` | 21 | 2 | 2 KiB |
| `spell_jump_distance` | 2 | 2 | 2 KiB |
| `spellcasttimes_dbc` | 0 | 4 | 2 KiB |
| `spellcategory_dbc` | 0 | 2 | 2 KiB |
| `spellduration_dbc` | 0 | 4 | 2 KiB |
| `spellfocusobject_dbc` | 0 | 18 | 3 KiB |
| `spellitemenchantment_dbc` | 0 | 38 | 4 KiB |
| `spellitemenchantmentcondition_dbc` | 0 | 31 | 3 KiB |
| `spellradius_dbc` | 0 | 4 | 2 KiB |
| `spellrange_dbc` | 0 | 40 | 5 KiB |
| `spellrunecost_dbc` | 0 | 5 | 2 KiB |
| `spellshapeshiftform_dbc` | 0 | 35 | 4 KiB |
| `spellvisual_dbc` | 0 | 32 | 3 KiB |

### 전리품 — 9개 테이블, 40,161행, 2.4 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `reference_loot_template` | 24,097 | 10 | 1314 KiB |
| `pickpocketing_loot_template` | 13,525 | 10 | 945 KiB |
| `skinning_loot_template` | 1,940 | 10 | 120 KiB |
| `fishing_loot_template` | 251 | 10 | 15 KiB |
| `disenchant_loot_template` | 123 | 10 | 8 KiB |
| `mail_loot_template` | 112 | 10 | 8 KiB |
| `prospecting_loot_template` | 48 | 10 | 4 KiB |
| `milling_loot_template` | 45 | 10 | 5 KiB |
| `player_loot_template` | 20 | 10 | 4 KiB |

### 인스턴스·스크립트 — 12개 테이블, 57,228행, 7.2 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `smart_scripts` | 52,768 | 31 | 7137 KiB |
| `script_waypoint` | 2,025 | 7 | 99 KiB |
| `instance_encounters` | 612 | 5 | 23 KiB |
| `waypoint_scripts` | 574 | 11 | 21 KiB |
| `event_scripts` | 461 | 10 | 25 KiB |
| `npc_spellclick_spells` | 334 | 4 | 8 KiB |
| `areatrigger_scripts` | 176 | 2 | 7 KiB |
| `dungeon_access_template` | 121 | 7 | 8 KiB |
| `instance_template` | 85 | 4 | 5 KiB |
| `dungeon_access_requirements` | 35 | 8 | 7 KiB |
| `lfg_dungeon_template` | 22 | 7 | 3 KiB |
| `lfg_dungeon_rewards` | 15 | 4 | 2 KiB |

### 플레이어·펫 — 20개 테이블, 6,572행, 0.3 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `pet_levelstats` | 2,800 | 12 | 119 KiB |
| `player_factionchange_items` | 1,395 | 4 | 105 KiB |
| `player_class_stats` | 746 | 9 | 25 KiB |
| `pet_name_generation` | 312 | 4 | 8 KiB |
| `player_factionchange_quests` | 293 | 2 | 6 KiB |
| `playercreateinfo_action` | 283 | 5 | 7 KiB |
| `player_factionchange_achievement` | 124 | 4 | 9 KiB |
| `player_factionchange_spells` | 113 | 4 | 8 KiB |
| `player_shapeshift_model` | 112 | 5 | 4 KiB |
| `pet_name_generation_locale` | 106 | 5 | 5 KiB |
| `player_xp_for_level` | 79 | 2 | 3 KiB |
| `playercreateinfo_skills` | 77 | 5 | 4 KiB |
| `playercreateinfo` | 62 | 8 | 5 KiB |
| `player_factionchange_titles` | 22 | 4 | 3 KiB |
| `player_totem_model` | 20 | 3 | 2 KiB |
| `player_factionchange_reputations` | 15 | 4 | 3 KiB |
| `player_race_stats` | 10 | 6 | 2 KiB |
| `playercreateinfo_cast_spell` | 2 | 4 | 2 KiB |
| `playercreateinfo_item` | 1 | 5 | 2 KiB |
| `playercreateinfo_spell_custom` | 0 | 4 | 2 KiB |

### 게임 이벤트·풀 — 20개 테이블, 95,918행, 3.6 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `pool_gameobject` | 32,865 | 4 | 1876 KiB |
| `game_event_gameobject` | 32,386 | 2 | 373 KiB |
| `game_event_creature` | 11,783 | 2 | 147 KiB |
| `pool_template` | 9,229 | 3 | 553 KiB |
| `pool_pool` | 6,476 | 4 | 536 KiB |
| `pool_creature` | 1,671 | 4 | 83 KiB |
| `game_event_seasonal_questrelation` | 690 | 2 | 10 KiB |
| `game_event_creature_quest` | 242 | 3 | 6 KiB |
| `game_event` | 181 | 10 | 21 KiB |
| `pool_quest` | 161 | 3 | 8 KiB |
| `game_event_npc_vendor` | 129 | 7 | 6 KiB |
| `game_event_gameobject_quest` | 78 | 3 | 3 KiB |
| `game_event_arena_seasons` | 8 | 2 | 2 KiB |
| `game_event_pool` | 8 | 2 | 2 KiB |
| `game_event_battleground_holiday` | 6 | 2 | 2 KiB |
| `game_event_npcflag` | 5 | 3 | 2 KiB |
| `game_event_condition` | 0 | 6 | 2 KiB |
| `game_event_model_equip` | 0 | 4 | 2 KiB |
| `game_event_prerequisite` | 0 | 2 | 2 KiB |
| `game_event_quest_condition` | 0 | 4 | 2 KiB |

### NPC 대화·상점·훈련사 — 16개 테이블, 798,851행, 101.3 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `broadcast_text_locale` | 583,570 | 5 | 74637 KiB |
| `broadcast_text` | 73,039 | 14 | 9073 KiB |
| `npc_vendor` | 37,753 | 7 | 942 KiB |
| `gossip_menu_option_locale` | 35,233 | 5 | 2222 KiB |
| `npc_text_locale` | 22,015 | 18 | 6921 KiB |
| `page_text_locale` | 11,079 | 4 | 4800 KiB |
| `npc_text` | 8,361 | 90 | 3412 KiB |
| `trainer_spell` | 6,417 | 10 | 222 KiB |
| `gossip_menu` | 6,082 | 2 | 82 KiB |
| `npc_trainer` | 4,934 | 7 | 148 KiB |
| `gossip_menu_option` | 4,677 | 14 | 343 KiB |
| `points_of_interest_locale` | 2,524 | 4 | 110 KiB |
| `page_text` | 1,951 | 4 | 723 KiB |
| `trainer_locale` | 627 | 4 | 50 KiB |
| `points_of_interest` | 463 | 7 | 26 KiB |
| `trainer` | 126 | 5 | 10 KiB |

### DBC 미러 — 78개 테이블, 10,118행, 0.4 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `gtcombatratings_dbc` | 3,200 | 2 | 46 KiB |
| `gtchancetomeleecrit_dbc` | 1,100 | 2 | 19 KiB |
| `gtchancetospellcrit_dbc` | 1,100 | 2 | 16 KiB |
| `gtoctregenhp_dbc` | 1,100 | 2 | 18 KiB |
| `gtregenhpperspt_dbc` | 1,100 | 2 | 17 KiB |
| `gtregenmpperspt_dbc` | 1,100 | 2 | 16 KiB |
| `factiontemplate_dbc` | 841 | 14 | 35 KiB |
| `gtoctclasscombatratingscalar_dbc` | 352 | 2 | 5 KiB |
| `gtbarbershopcostbase_dbc` | 100 | 2 | 3 KiB |
| `gtnpcmanacostscaler_dbc` | 100 | 2 | 3 KiB |
| `gtchancetomeleecritbase_dbc` | 11 | 2 | 2 KiB |
| `gtchancetospellcritbase_dbc` | 11 | 2 | 2 KiB |
| `achievement_dbc` | 3 | 62 | 8 KiB |
| `achievement_category_dbc` | 0 | 20 | 3 KiB |
| `achievement_criteria_dbc` | 0 | 31 | 4 KiB |
| `areagroup_dbc` | 0 | 8 | 2 KiB |
| `areapoi_dbc` | 0 | 54 | 6 KiB |
| `areatable_dbc` | 0 | 36 | 4 KiB |
| `auctionhouse_dbc` | 0 | 21 | 3 KiB |
| `bankbagslotprices_dbc` | 0 | 2 | 2 KiB |
| `barbershopstyle_dbc` | 0 | 40 | 5 KiB |
| `battlemasterlist_dbc` | 0 | 32 | 4 KiB |
| `charstartoutfit_dbc` | 0 | 77 | 5 KiB |
| `chartitles_dbc` | 0 | 37 | 5 KiB |
| `chatchannels_dbc` | 0 | 37 | 5 KiB |
| `chrclasses_dbc` | 0 | 60 | 7 KiB |
| `chrraces_dbc` | 0 | 69 | 8 KiB |
| `cinematiccamera_dbc` | 0 | 7 | 2 KiB |
| `cinematicsequences_dbc` | 0 | 10 | 2 KiB |
| `currencytypes_dbc` | 0 | 4 | 2 KiB |
| `destructiblemodeldata_dbc` | 0 | 19 | 3 KiB |
| `dungeonencounter_dbc` | 0 | 23 | 3 KiB |
| `durabilitycosts_dbc` | 0 | 30 | 3 KiB |
| `durabilityquality_dbc` | 0 | 2 | 2 KiB |
| `emotes_dbc` | 0 | 7 | 2 KiB |
| `emotestext_dbc` | 0 | 19 | 2 KiB |
| `faction_dbc` | 0 | 57 | 6 KiB |
| `gemproperties_dbc` | 0 | 5 | 2 KiB |
| `glyphproperties_dbc` | 0 | 4 | 2 KiB |
| `glyphslot_dbc` | 0 | 3 | 2 KiB |
| `holidays_dbc` | 0 | 55 | 4 KiB |
| `lfgdungeons_dbc` | 0 | 49 | 5 KiB |
| `light_dbc` | 0 | 15 | 2 KiB |
| `liquidtype_dbc` | 0 | 45 | 4 KiB |
| `lock_dbc` | 0 | 33 | 3 KiB |
| `mailtemplate_dbc` | 0 | 35 | 5 KiB |
| `map_dbc` | 0 | 66 | 7 KiB |
| `mapdifficulty_dbc` | 0 | 23 | 4 KiB |
| `movie_dbc` | 0 | 3 | 2 KiB |
| `namesprofanity_dbc` | 0 | 3 | 2 KiB |
| `namesreserved_dbc` | 0 | 3 | 2 KiB |
| `overridespelldata_dbc` | 0 | 12 | 2 KiB |
| `powerdisplay_dbc` | 0 | 6 | 2 KiB |
| `pvpdifficulty_dbc` | 0 | 6 | 2 KiB |
| `randproppoints_dbc` | 0 | 16 | 2 KiB |
| `scalingstatdistribution_dbc` | 0 | 22 | 3 KiB |
| `scalingstatvalues_dbc` | 0 | 24 | 3 KiB |
| `skillline_dbc` | 0 | 56 | 7 KiB |
| `skilllineability_dbc` | 0 | 14 | 2 KiB |
| `skillraceclassinfo_dbc` | 0 | 8 | 2 KiB |
| `skilltiers_dbc` | 0 | 33 | 3 KiB |
| `soundentries_dbc` | 0 | 30 | 3 KiB |
| `stableslotprices_dbc` | 0 | 2 | 2 KiB |
| `summonproperties_dbc` | 0 | 6 | 2 KiB |
| `talent_dbc` | 0 | 23 | 3 KiB |
| `talenttab_dbc` | 0 | 24 | 4 KiB |
| `taxinodes_dbc` | 0 | 24 | 3 KiB |
| `taxipath_dbc` | 0 | 4 | 2 KiB |
| `taxipathnode_dbc` | 0 | 11 | 2 KiB |
| `teamcontributionpoints_dbc` | 0 | 2 | 2 KiB |
| `totemcategory_dbc` | 0 | 20 | 3 KiB |
| `transportanimation_dbc` | 0 | 7 | 2 KiB |
| `transportrotation_dbc` | 0 | 7 | 2 KiB |
| `vehicle_dbc` | 0 | 40 | 4 KiB |
| `vehicleseat_dbc` | 0 | 58 | 4 KiB |
| `wmoareatable_dbc` | 0 | 28 | 4 KiB |
| `worldmaparea_dbc` | 0 | 11 | 2 KiB |
| `worldmapoverlay_dbc` | 0 | 17 | 2 KiB |

### 업적 — 3개 테이블, 3,160행, 0.1 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `achievement_criteria_data` | 2,816 | 5 | 62 KiB |
| `achievement_reward_locale` | 229 | 4 | 62 KiB |
| `achievement_reward` | 115 | 8 | 18 KiB |

### 이동·경로 — 4개 테이블, 161,191행, 9.1 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `waypoint_data` | 147,377 | 13 | 8466 KiB |
| `waypoints` | 13,794 | 8 | 831 KiB |
| `transports` | 20 | 4 | 4 KiB |
| `waypoint_data_addon` | 0 | 6 | 2 KiB |

### PvP·전장 — 5개 테이블, 252행, 0.0 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `battlemaster_entry` | 146 | 2 | 3 KiB |
| `arena_season_reward` | 47 | 3 | 3 KiB |
| `arena_season_reward_group` | 39 | 9 | 4 KiB |
| `battleground_template` | 13 | 13 | 3 KiB |
| `outdoorpvp_template` | 7 | 3 | 2 KiB |

### 기술·전문기술 — 4개 테이블, 740행, 0.0 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `skill_discovery_template` | 347 | 4 | 10 KiB |
| `skill_extra_item_template` | 227 | 4 | 7 KiB |
| `skill_fishing_base_level` | 94 | 2 | 3 KiB |
| `skill_perfect_item_template` | 72 | 4 | 4 KiB |

### 평판·진영 — 2개 테이블, 42행, 0.0 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `reputation_spillover_template` | 26 | 19 | 4 KiB |
| `reputation_reward_rate` | 16 | 8 | 3 KiB |

### 그 밖 — 28개 테이블, 31,000행, 2.3 MiB

| 테이블 | 행 | 열 | 크기 |
| --- | ---: | ---: | ---: |
| `conditions` | 14,630 | 15 | 1186 KiB |
| `linked_respawn` | 4,279 | 3 | 78 KiB |
| `updates` | 2,671 | 5 | 269 KiB |
| `game_tele` | 1,989 | 7 | 118 KiB |
| `acore_string` | 1,298 | 10 | 293 KiB |
| `areatrigger` | 1,217 | 10 | 65 KiB |
| `disables` | 893 | 6 | 47 KiB |
| `warden_checks` | 793 | 8 | 66 KiB |
| `graveyard_zone` | 704 | 4 | 44 KiB |
| `command` | 699 | 3 | 104 KiB |
| `game_graveyard` | 685 | 6 | 48 KiB |
| `areatrigger_teleport` | 276 | 7 | 22 KiB |
| `vehicle_template_accessory` | 196 | 7 | 13 KiB |
| `holiday_dates` | 153 | 4 | 5 KiB |
| `areatrigger_tavern` | 113 | 3 | 5 KiB |
| `antidos_opcode_policies` | 102 | 3 | 3 KiB |
| `exploration_basexp` | 80 | 2 | 3 KiB |
| `areatrigger_involvedrelation` | 76 | 2 | 3 KiB |
| `spawn_group` | 43 | 3 | 2 KiB |
| `game_weather` | 35 | 14 | 4 KiB |
| `vehicle_seat_addon` | 32 | 7 | 3 KiB |
| `mail_level_reward` | 24 | 4 | 2 KiB |
| `spawn_group_template` | 6 | 3 | 2 KiB |
| `updates_include` | 4 | 2 | 2 KiB |
| `vehicle_accessory` | 1 | 7 | 2 KiB |
| `version` | 1 | 4 | 2 KiB |
| `module_string` | 0 | 3 | 2 KiB |
| `module_string_locale` | 0 | 4 | 2 KiB |

## 4. 다시 세는 법

아제로스코어는 움직이는 표적이다. 숫자를 다시 쓸 때는 다시 센다.

```bash
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/azerothcore/azerothcore-wotlk.git ac
cd ac && git sparse-checkout set data/sql/base

for p in data/sql/base/db_world/*.sql; do
  printf '%s\t%s\n' "$(basename "$p" .sql)" "$(grep -c '^(' "$p")"
done
```

행 하나가 한 줄인 mysqldump 형식이라 `^(` 로 세면 맞다. 괄호 깊이를 따라가는
파서와 대조해서 `creature` 149,879 / `item_template` 46,096 / `smart_scripts`
52,768 로 일치하는 것을 확인했다.

## 5. 아직 답이 없는 것

- ~~`conditions` 의 조건 타입 목록~~ → [대화와 조건](데이터-대화와-조건)에서
  세었다. 47종, 상위 아홉이 대부분을 덮는다.
- ~~`pool_*` 과 `spawn_group`~~ → [세계의 변화](데이터-세계의-변화).
- ~~`game_event_*`~~ → 같은 페이지에서 범위 밖으로 정했다.
- `npc_vendor` (37,753행)는 오래 빠져 있었다 →
  [경제와 상점](데이터-경제와-상점).
