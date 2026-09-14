# 층 C — DBC 112종

이슈 [#45](https://github.com/kyhsa93/abyss/issues/45)

아제로스코어의 `src/server/game/DataStores/DBCStores.cpp` 가 실제로 여는 DBC
파일은 **112개**다. 전부 클라이언트 MPQ 안에 있고, [배포 경계](저작권과-배포-경계)에
따라 **저장소에 들어가지 않는다.**

그래서 이 페이지의 목적은 두 가지다. 하나는 **각 파일이 무엇을 담는지** 아는 것.
다른 하나는 **어느 것이 없어도 게임이 서는지** 아는 것 — 클라이언트가 없는
사람에게도 도는 배포물을 만들려면 그 목록이 필요하다.

`슬` = [제안된 슬라이스](수직-슬라이스)(엘윈 숲, 1~10, 인간 전사)에 닿는가.
`SQL` = [층 A](층-A-월드-DB-전수)에 이미 채워진 대응 테이블이 있는가.

## 주문 (16)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `Spell.dbc` | 주문 본체. 효과 3개, 대상, 학파, 플래그. **가장 큰 DBC** | ○ | ✗ |
| `SpellDuration.dbc` | 지속시간. `Spell.dbc`가 ID로 가리킨다 | ○ | ✗ |
| `SpellRange.dbc` | 사거리 (최소/최대, 우호/적대) | ○ | ✗ |
| `SpellRadius.dbc` | 범위 반경 | ○ | ✗ |
| `SpellCastTimes.dbc` | 시전 시간 | ○ | ✗ |
| `SpellCategory.dbc` | 재사용 대기 범주 | ○ | ✗ |
| `SpellDifficulty.dbc` | 난이도별 다른 주문 ID | ✗ | **○ 604행** |
| `SpellShapeshiftForm.dbc` | 변신 형태 | ✗ | ✗ |
| `SpellItemEnchantment.dbc` | 무기 인챈트 효과 | △ | ✗ |
| `SpellItemEnchantmentCondition.dbc` | 인챈트 조건 | ✗ | ✗ |
| `SpellFocusObject.dbc` | 시전에 필요한 주변 오브젝트 (모루 등) | △ | ✗ |
| `SpellRuneCost.dbc` | 죽음의 기사 룬 비용 | ✗ | ✗ |
| `SpellVisual.dbc` | 시각 효과 — **블리자드 예술을 가리킨다. 쓰지 않는다** | ✗ | ✗ |
| `OverrideSpellData.dbc` | 액션바 교체 (차량 등) | ✗ | ✗ |
| `SummonProperties.dbc` | 소환물의 성격 (펫/토템/수호자) | △ | ✗ |
| `TotemCategory.dbc` | 토템·도구 범주 | ✗ | ✗ |

## 아이템 (15)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `Item.dbc` | 아이템의 클래스/표시 정보. 월드 DB `item_template`과 별개 | ○ | ✗ |
| `ItemDisplayInfo.dbc` | 아이콘·모델 — **예술. 쓰지 않는다** | ✗ | ✗ |
| `ItemSet.dbc` | 세트 효과 | ✗ | ✗ |
| `ItemBagFamily.dbc` | 특수 가방 종류 | ✗ | ✗ |
| `ItemExtendedCost.dbc` | 화폐·명예로 사는 비용 | ✗ | ✗ |
| `ItemCondExtCosts.dbc` | 위의 조건 | ✗ | ✗ |
| `ItemLimitCategory.dbc` | 소지·장착 개수 제한 | ✗ | ✗ |
| `ItemRandomProperties.dbc` | 접두사 무작위 속성 ("~의") | △ | ✗ |
| `ItemRandomSuffix.dbc` | 접미사 무작위 속성 | △ | ✗ |
| `RandPropPoints.dbc` | 아이템 레벨별 무작위 속성 점수 | △ | ✗ |
| `ScalingStatDistribution.dbc` | 유동 스탯 분포 (하트 아이템) | ✗ | ✗ |
| `ScalingStatValues.dbc` | 위의 값 | ✗ | ✗ |
| `GemProperties.dbc` | 보석 | ✗ | ✗ |
| `DurabilityCosts.dbc` / `DurabilityQuality.dbc` | 수리 비용 | △ | ✗ |

## 크리처 (7)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `CreatureType.dbc` | 인간형/야수/언데드 … 14종 | ○ | ✗ |
| `CreatureFamily.dbc` | 야수 계열 (늑대/곰 …), 펫 길들이기 | △ | ✗ |
| `CreatureDisplayInfo.dbc` | 외형 ID — **예술. 쓰지 않는다** | ✗ | ✗ |
| `CreatureDisplayInfoExtra.dbc` | 인간형 NPC의 장비 외형 | ✗ | ✗ |
| `CreatureModelData.dbc` | 모델 경로·크기·경계 — **예술** | ✗ | ✗ |
| `CreatureSpellData.dbc` | 길들인 펫의 주문 | ✗ | ✗ |
| `DestructibleModelData.dbc` | 부술 수 있는 오브젝트 | ✗ | ✗ |

**`CreatureType.dbc` 하나만 필요하다.** 14종뿐이고, [아트 방향](아트-방향)의
크리처 → 스프라이트 매핑이 이걸 축으로 쓴다.

## 캐릭터·클래스·기술 (16)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `ChrClasses.dbc` | 클래스 정의. 자원 종류, 표시 이름 | ○ | ✗ (0행) |
| `ChrRaces.dbc` | 종족 정의. 진영, 시작 지역, 이동 속도 | ○ | ✗ (0행) |
| `CharStartOutfit.dbc` | 종족·클래스별 시작 장비 | ○ | ✗ |
| `CharTitles.dbc` | 칭호 | ✗ | ✗ |
| `Talent.dbc` | 특성 하나하나 | △ | ✗ |
| `TalentTab.dbc` | 특성 트리 | △ | ✗ |
| `GlyphProperties.dbc` / `GlyphSlot.dbc` | 문양 | ✗ | ✗ |
| `SkillLine.dbc` | 기술 계열 (무기 숙련, 전문 기술, 클래스 주문서) | ○ | ✗ |
| `SkillLineAbility.dbc` | **주문 ↔ 기술 ↔ 클래스·종족·레벨의 연결**. 누가 무엇을 배울 수 있는가 | ○ | ✗ |
| `SkillRaceClassInfo.dbc` | 종족·클래스별 기술 가능 여부 | ○ | ✗ |
| `SkillTiers.dbc` | 기술 숙련도 단계 | △ | ✗ |
| `BarberShopStyle.dbc` | 이발소 | ✗ | **○ (gt 표는 있음)** |
| `PowerDisplay.dbc` | 특수 자원 표시 | ✗ | ✗ |
| `NamesProfanity.dbc` / `NamesReserved.dbc` | 이름 금칙어 | ✗ | ✗ |

**`SkillLineAbility.dbc` 에 대해서는 초안이 과장했다.** "레벨 4 전사가 배울 수
있는 주문"이 이 표에서만 나온다고 썼는데, 세어 보니 **제안된 슬라이스에서는
훈련사 데이터(`trainer_spell`)가 거의 다 덮고 남는 구멍이 다섯 줄이다.**
[클라이언트가 정말 필요한가](클라이언트가-정말-필요한가) 2절 참조.

## 성장 보간표 — gt* (12)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `gtCombatRatings.dbc` | 레이팅 → 퍼센트 환산, 32종 × 100레벨 | ○ | **○ 3,200행** |
| `gtChanceToMeleeCrit.dbc` | 민첩 → 근접 치명타 | ○ | **○ 1,100행** |
| `gtChanceToMeleeCritBase.dbc` | 클래스별 기본 근접 치명타 | ○ | **○ 11행** |
| `gtChanceToSpellCrit.dbc` | 지능 → 주문 치명타 | ○ | **○ 1,100행** |
| `gtChanceToSpellCritBase.dbc` | 클래스별 기본 주문 치명타 | ○ | **○ 11행** |
| `gtOCTRegenHP.dbc` | 체력 재생 | ○ | **○ 1,100행** |
| `gtOCTRegenMP.dbc` | 마나 재생 | △ | ✗ (0행) |
| `gtRegenHPPerSpt.dbc` | 정신력 → 체력 재생 | ○ | **○ 1,100행** |
| `gtRegenMPPerSpt.dbc` | 정신력 → 마나 재생 | △ | **○ 1,100행** |
| `gtOCTClassCombatRatingScalar.dbc` | 클래스별 레이팅 보정 | ○ | **○ 352행** |
| `gtNPCManaCostScaler.dbc` | NPC 주문 마나 비용 | △ | **○ 100행** |
| `gtBarberShopCostBase.dbc` | 이발소 비용 | ✗ | **○ 100행** |

**이 묶음은 12개 중 10개가 이미 아제로스코어 SQL 안에 있다.** 전투 수학의
입력을 클라이언트 없이 얻을 수 있다는 뜻이고, [배포 경계](저작권과-배포-경계)의
"1안으로 배포하고 2안을 지원한다"가 실제로 가능한 이유다. 구멍은
`gtOCTRegenMP` 하나 — 마나 클래스를 넣을 때 필요해진다.

## 지역·맵 (10)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `Map.dbc` | 맵 ID → 디렉터리 이름, 인스턴스 종류 | ○ | ✗ (0행) |
| `AreaTable.dbc` | 지역 ID → 이름, 상위 지역, 깃발, 탐험 경험치 | ○ | ✗ (0행) |
| `AreaGroup.dbc` | 지역 묶음 | ✗ | ✗ |
| `AreaPOI.dbc` | 지도 위 관심 지점 | △ | ✗ |
| `WMOAreaTable.dbc` | 실내(WMO) 조각 → 지역 ID | △ | ✗ |
| `WorldMapArea.dbc` | **지도 타일이 덮는 월드 사각형** | ○ | ✗ |
| `WorldMapOverlay.dbc` | 지도 위 탐험 덮개 | ✗ | ✗ |
| `MapDifficulty.dbc` | 인스턴스 난이도 | ✗ | ✗ |
| `LiquidType.dbc` | 물/용암/늪의 종류 | ○ | ✗ |
| `Light.dbc` | 지역별 조명·안개 | △ | ✗ |

`WorldMapArea.dbc` 가 조용히 중요하다 — **지도 그림의 픽셀과 월드 야드를 잇는
환산이 여기 있다.** 옛 아비스가 지도 그림에서 방을 재다 틀렸을 때 쓴 "1.3528
야드/픽셀"이 바로 이 표에서 나오는 종류의 값이다. 이번에는 그림을 안 재지만
([층 D](층-D-지형과-내비)), 미니맵을 우리가 그릴 때 필요하다.

## 퀘스트 (4)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `QuestXP.dbc` | 레벨별 경험치 등급 표 | ○ | ✗ |
| `QuestSort.dbc` | 퀘스트 분류 (지역 또는 전문 기술) | ○ | ✗ |
| `QuestFactionReward.dbc` | 퀘스트 평판 보상 등급 | △ | ✗ |
| `LFGDungeons.dbc` | 던전 찾기 목록 | ✗ | ✗ |

## 진영·평판 (2)

| 파일 | 무엇 | 슬 | SQL |
| --- | --- | --- | --- |
| `Faction.dbc` | 평판 세력 | ○ | ✗ (0행) |
| `FactionTemplate.dbc` | **누가 누구에게 적대적인가.** 전투의 전제 | ○ | **○ 841행** |

`FactionTemplate.dbc` 가 SQL에 있는 것이 큰 이익이다 — 이게 없으면 무엇이 나를
공격하는지를 알 수 없다.

## 이동·탈것 (7)

| 파일 | 무엇 | 슬 |
| --- | --- | --- |
| `TaxiNodes.dbc` / `TaxiPath.dbc` / `TaxiPathNode.dbc` | 비행 경로 | ✗ |
| `Vehicle.dbc` / `VehicleSeat.dbc` | 탑승물 | ✗ |
| `TransportAnimation.dbc` / `TransportRotation.dbc` | 배·비행선의 움직임 | ✗ |

## 소셜·UI·연출 (12)

| 파일 | 무엇 | 슬 |
| --- | --- | --- |
| `Emotes.dbc` / `EmotesText.dbc` | 감정표현과 그 문장 | △ |
| `ChatChannels.dbc` | 대화 채널 | ✗ |
| `SoundEntries.dbc` | 소리 — **예술** | ✗ |
| `Movie.dbc` / `CinematicSequences.dbc` / `CinematicCamera.dbc` | 연출 | ✗ |
| `MailTemplate.dbc` | 우편 서식 | ✗ |
| `AuctionHouse.dbc` | 경매장 | ✗ |
| `BankBagSlotPrices.dbc` / `StableSlotPrices.dbc` | 은행·애완동물 칸 가격 | ✗ |
| `CurrencyTypes.dbc` | 화폐 | ✗ |

## PvP·업적·기타 (11)

| 파일 | 무엇 | 슬 |
| --- | --- | --- |
| `Achievement.dbc` / `Achievement_Category.dbc` / `Achievement_Criteria.dbc` | 업적 | ✗ |
| `BattlemasterList.dbc` / `PvpDifficulty.dbc` / `TeamContributionPoints.dbc` | 전장·투기장 | ✗ |
| `DungeonEncounter.dbc` | 던전 보스 목록 | ✗ |
| `Holidays.dbc` | 계절 이벤트 | ✗ |
| `Lock.dbc` | **자물쇠·채집 조건**. 광석·약초·상자를 열 수 있는가 | ○ |
| `GameObjectDisplayInfo.dbc` / `GameObjectArtKit.dbc` | 오브젝트 외형 — **예술** | ✗ |

`Lock.dbc` 가 이 묶음에서 유일하게 필요하다 — 채집과 상자 열기가 슬라이스 안에 있다.

## 요약

| | 개수 |
| --- | ---: |
| 전체 | 112 |
| 슬라이스에 닿는다 (○) | 약 30 |
| 아마 (△) | 약 20 |
| 안 쓴다 (✗) | 약 62 |
| **그중 예술을 가리키는 것** | 8 (`*DisplayInfo`, `CreatureModelData`, `SpellVisual`, `SoundEntries`, `GameObjectArtKit`, `Movie`·`Cinematic*`) |
| 이미 아제로스코어 SQL에 채워져 있다 | 12 |

**○ 30개 중 12개가 이미 SQL에 있다.** 남는 18개를 한 줄씩 따져 본 결과가
[클라이언트가 정말 필요한가](클라이언트가-정말-필요한가)이고, 결론은
**진짜로 대체물이 없는 것은 `Spell.dbc` 의 값 하나뿐**이라는 것이다.
`ChrClasses`/`ChrRaces` 는 10×10이라 손으로 쓰고, `SkillLineAbility` 는 다섯 줄이
남고, `FactionTemplate` 과 gt* 는 이미 SQL에 있고, `AreaTable`/`Map` 은 슬라이스가
지역 하나면 이름 하나다.

**즉 [배포 경계](저작권과-배포-경계)가 말한 "약한 고리"는 열몇 개의 표가 아니라
주문 표 하나다.**

## 아직 답이 없는 것

- ~~**`Spell.dbc` 의 실제 행 수를 직접 세지 못했다.**~~ → **세었다: 49,839행 × 234열, 47.1 MiB, 그중 문자열 블록이 2.6 MiB.** 그 블록은 한 번도 안 읽는다 ([저작권과 배포 경계](저작권과-배포-경계))
- 3.3.5a DBC의 컬럼 정의 정본을 무엇으로 삼는가: WoWDBDefs / wowdev.wiki /
  trinitycore.info. 셋이 다를 때 누구를 믿는가.
- 파싱 도구: 직접 파서 / [`gtker/wow_dbc`](https://github.com/gtker/wow_dbc) /
  [`wowgaming/node-dbc-reader`](https://github.com/wowgaming/node-dbc-reader).
  DBC 포맷 자체는 단순(고정 폭 레코드 + 문자열 블록)해서 직접 파서도 현실적이다.
- 각 DBC의 실제 크기. 빌드 타임에만 쓸 것과 브라우저로 보낼 것을 가르려면 필요하다.

## 참고

- [wowdev.wiki — DBC WotLK](https://wowdev.wiki/Category:DBC_WotLK)
- [TrinityCore — DBCs (3.3.5a)](https://trinitycore.info/en/files/DBC/335/DBC)
- [AzerothCore — DBC 데이터를 DB에 넣는 법](https://www.azerothcore.org/wiki/how-to-import-dbc-data-in-db)
