# 층 B — 규칙의 출처 지도

이슈 [#44](https://github.com/kyhsa93/abyss/issues/44)

층 A가 컨텐츠라면 층 B는 **규칙**이다. 그리고 규칙은 데이터가 아니라 C++ 코드다 —
받아서 쓰는 게 아니라 **읽어서 다시 써야** 한다.

## 0. 이 페이지의 형식이 왜 이런가

[배포 경계](저작권과-배포-경계)의 3번 규칙: *아제로스코어 C++는 읽고 다시 쓴다.
옮겨 붙이지 않는다. 출처는 적는다.*

그래서 이 페이지에는 **코드가 없다.** 대신 항목마다 "무엇을 하는가"와 "어느 파일
어느 줄인가"가 있다. 구현할 때는 그 줄을 열어 읽고, 읽은 것을 우리 말로 쓴다.
줄 번호는 2026-09-11 master 기준이고 업스트림이 움직이면 어긋난다 — **함수
이름이 진짜 주소이고 줄 번호는 편의다.**

## 1. 규모

| 파일 | 줄 |
| --- | ---: |
| `Entities/Unit/Unit.cpp` | 17,452 |
| `Entities/Player/Player.cpp` | 16,729 |
| `Spells/Spell.cpp` | 9,284 |
| `Spells/Auras/SpellAuraEffects.cpp` | 7,083 |
| `Spells/SpellEffects.cpp` | 6,376 |
| `AI/SmartScripts/SmartScript.cpp` | 5,651 |
| `Spells/SpellMgr.cpp` | 3,640 |
| `Spells/SpellInfo.cpp` | 3,290 |
| `Entities/Unit/StatSystem.cpp` | 1,402 |

`src/server/scripts/` 아래 손으로 쓴 스크립트가 **598개의 .cpp** 더 있다.
`creature_template.ScriptName` 이 채워진 크리처는 **1,838종**이다.

전부 포팅하는 건 불가능하고 그럴 필요도 없다. **필요한 건 지도이고, 슬라이스에
닿는 것만 옮긴다.**

## 2. 지도

`슬` 열은 [제안된 슬라이스](수직-슬라이스)(엘윈 숲, 1~10, 인간 전사)에 닿는지.

### 근접 전투

| 무엇 | 어디 | 슬 |
| --- | --- | --- |
| 공격 타이머, 자동공격 진행 | `Unit::AttackerStateUpdate` (Unit.cpp:2736), `Unit::resetAttackTimer` (:761) | ○ |
| **명중표 굴림** | `Unit::RollMeleeOutcomeAgainst` (Unit.cpp:2949, :2972) | ○ |
| 무기 피해 범위 | `Unit::CalculateDamage` (Unit.cpp:3150), `Player::CalculateMinMaxDamage` (StatSystem.cpp:544) | ○ |
| 근접 피해 보정 | `Unit::MeleeDamageBonusDone` (:10178) / `...Taken` (:10368) | ○ |
| 방어도 감소 | `Unit::CalcArmorReducedDamage` (Unit.cpp:2216) | ○ |
| 피해 적용 | `Unit::CalculateMeleeDamage` (:1665), `Unit::DealMeleeDamage` (:2007), `Unit::DealDamage` (:982) | ○ |
| 공격력 배수(정규화) | `Unit::GetAPMultiplier` (:13638) | ○ |
| 사거리 | `Unit::IsWithinMeleeRange` (:782), `Unit::GetMeleeRange` (:799) | ○ |

**명중표는 한 번의 굴림이다.** `RollMeleeOutcomeAgainst`는 0~10000에서 한 번
뽑고, 빗나감 → 피하기 → 막아내기 → 막기 → 빗맞음/치명타/으스러뜨리기 순으로
누적 구간을 만들어 처음 걸리는 곳에서 멈춘다. 즉 **결과들이 서로 확률을 빼앗는다**
— 피하기가 오르면 치명타가 실제로 줄어든다. 두 번 굴리는 구조로 잘못 만들면
숫자가 전부 조금씩 틀리고, **그건 눈에 안 보인다.** [검사 하니스](검사-하니스-설계)가
붙들어야 할 1번 항목.

굴림에 들어가는 각 확률의 출처:

| 확률 | 어디 |
| --- | --- |
| 빗나감 | `Unit::GetUnitMissChance` (Unit.cpp:3842), `Player::GetMissPercentageFromDefence` (StatSystem.cpp:726) |
| 피하기 | `Unit::GetUnitDodgeChance` (:3795), `Player::UpdateDodgePercentage` (StatSystem.cpp:799) |
| 막아내기 | `Unit::GetUnitParryChance` (:3812), `Player::UpdateParryPercentage` (:753) |
| 막기 | `Unit::GetUnitBlockChance` (:3857), `Player::UpdateBlockPercentage` (:633), `Player::UpdateShieldBlockValue` (:539) |
| 치명타 | `Unit::GetUnitCriticalChance` (:3883), `Player::UpdateCritPercentage` (:658) |
| 숙련(expertise) | `Player::UpdateExpertise` (StatSystem.cpp:895) |

### 주문

| 무엇 | 어디 | 슬 |
| --- | --- | --- |
| 주문 명중 판정 | `Unit::SpellHitResult` (:3632, :3693) → `MeleeSpellHitResult` (:3317) / `MagicSpellHitResult` (:3490) | ○ |
| 주문 피해 보정 | `Unit::SpellDamageBonusDone` (:8767) / `...Taken` (:8941), `SpellPctDamageModsDone` (:8439) | △ |
| 치유 보정 | `Unit::SpellHealingBonusDone` (:9585) / `...Taken` (:9705) | ✗ |
| 주문 치명타 피해 | `Unit::SpellCriticalDamageBonus` (:9421), `SpellCriticalHealingBonus` (:9460) | △ |
| **레벨 페널티** | `Unit::CalculateLevelPenalty` (Unit.cpp:3206) | ○ |
| 저항 | `Unit::GetEffectiveResistChance` (:2289) | ○ |
| 흡수·분산 | `Unit::CalcAbsorbResist` (:2327), `CalcHealAbsorb` (:2673) | △ |
| 기제 저항 | `Unit::GetMechanicResistChance` (:3296) | △ |
| 주문 시전 전 과정 | `Spells/Spell.cpp` 전체 | ○ |
| 효과 하나하나 | `Spells/SpellEffects.cpp` | ○ |
| 오라 효과 하나하나 | `Spells/Auras/SpellAuraEffects.cpp` | ○ |
| DBC 값 보정 | `Spells/SpellInfoCorrections.cpp` | ○ |
| 주문 관계 적재 | `Spells/SpellMgr.cpp` | ○ |

`CalculateLevelPenalty` 는 짧고 중요하다. 주문 레벨이 20 미만이면 `(20 - 주문레벨) × 3.75%`
만큼 깎고, 거기에 `(주문레벨 + 6) / 시전자레벨` (최대 1)을 곱한다. **저레벨
주문을 고레벨에서 쓰는 것을 막는 장치**이고, 1.12에는 없던 것이다
([3.3.5a와 1.12 사이](3.3.5a와-1.12-사이) 참조).

### 스탯

`Entities/Unit/StatSystem.cpp` 한 파일이 거의 전부다. 1,402줄로 짧다 — **층 B에서
가장 먼저 옮길 파일.**

| 무엇 | 어디 |
| --- | --- |
| 기본 스탯 → 파생 | `Player::UpdateStats` (:97), `Player::UpdateAllStats` (:205) |
| 체력 / 마나 | `GetHealthBonusFromStamina` (:293), `GetManaBonusFromIntellect` (:303), `UpdateMaxHealth` (:313), `UpdateMaxPower` (:326) |
| 공격력 | `Player::UpdateAttackPowerAndDamage` (:347) |
| 방어도 / 저항 | `UpdateArmor` (:269), `UpdateResistances` (:242) |
| 방어 보너스 | `UpdateDefenseBonusesMod` (:626) |
| 재생 | `UpdateManaRegen` (:939), `UpdateEnergyRegen` (:973), `UpdateRuneRegen` (:983) |
| 크리처 스탯 | `Creature::UpdateStats` (:1034), `Creature::UpdateAllStats` (:1039) |

여기서 쓰는 보간표 — `gtCombatRatings`, `gtChanceToMeleeCrit`, `gtOCTRegenHP`,
`gtRegenMPPerSpt`, `gtOCTRegenMP` — 는 **이미 아제로스코어 SQL 안에 있다**
([층 A](층-A-월드-DB-전수) 1절). 클라이언트 없이 얻을 수 있다.

**분노는 예외다.** 전사의 분노는 스탯이 아니라 피해에서 생성된다. **찾았다 —
`Player.cpp` 가 아니라 `Unit.cpp` 였다.**

| 무엇 | 어디 |
| --- | --- |
| 분노 생성 | `Unit::RewardRage` (Unit.cpp:16071) |
| 무기 속도 몫 | `Unit::GetRageWeaponSpeedHitFactor` (Unit.h:923) — `uint32(공격시간/1000 * 3.5)`, 보조무기는 1.75 |
| 치명타의 두 배 | `Unit::DealDamage` (Unit.cpp:1115) — `weaponSpeedHitFactor *= 2` |
| 막힘·회피·빗맞음에서도 생성 | `Unit::CalculateMeleeDamage` (Unit.cpp:2074) |
| 전투 밖 감소 | `Player::Regenerate` (Player.cpp:1935) — `-20 * rate`, 2초 틱, 내부 단위가 10배이므로 **초당 1** |

곡선 `0.0091107836·L² + 3.225598133·L + 4.2652911` 은 이 저장소가 이미 쓰고
있던 것과 정확히 같았다. **틀린 것은 셋이었다** — 속도 몫이 `uint32` 라 2.9초
무기는 10.15가 아니라 **10**을 내고, 치명타면 **두 배**이고, 전투 밖 감소가
초당 2.5가 아니라 **1**이다.

### 위협 수준

| 무엇 | 어디 |
| --- | --- |
| 위협 추가 | `ThreatManager::AddThreat` (ThreatManager.cpp:392) |
| 위협 조회·정렬 | `ThreatManager::GetThreat` (:290), `Update` (:235) |
| 도발 | `ThreatManager::TauntUpdate` (:526), `ThreatReference::UpdateTauntState` (:136) |
| 주문별 위협 배수 | 월드 DB `spell_threat` |

싱글플레이여도 필요하다 — 펫, 소환수, 그리고 여러 마리가 붙었을 때 누구를
때리는지가 위협으로 결정된다.

### 경험치와 성장

| 무엇 | 어디 |
| --- | --- |
| 처치 보상 전체 | `Entities/Player/KillRewarder.cpp` — `KillRewarder::Reward` (:289) |
| 레벨별 요구 경험치 | 월드 DB `player_xp_for_level` (79행) |
| 퀘스트 경험치 | `QuestXP.dbc` + `quest_template.RewardXPDifficulty` |
| 레벨업 | `Player.cpp` |

### 이동

| 무엇 | 어디 |
| --- | --- |
| 속도 계산·적용 | `Unit::UpdateSpeed` (Unit.cpp:11125), `Unit::SetSpeed` (:11305) |
| 이동 생성기 | `Movement/MotionMaster.cpp`, `Movement/MovementGenerator.cpp` |
| 크리처 기본 속도 | `creature_template.speed_walk / speed_run` |

## 3. 옮기는 순서 (제안)

1. **`StatSystem.cpp`** — 짧고, 다른 전부의 입력이다.
2. **`RollMeleeOutcomeAgainst` 와 그 여섯 확률** — 전투의 심장.
3. **`CalculateDamage` → 방어도 → `DealDamage`** — 한 대 때리는 전체 경로.
4. **`KillRewarder`** — 경험치. 여기까지 오면 마일스톤 M4가 끝난다.
5. **주문**: 시전 → 명중 판정 → 효과 → 오라. [데이터: 주문](데이터-주문)과 맞물린다.
6. **위협**.

## 4. 규칙

- 이 페이지는 "우리가 이렇게 정했다"를 적는 곳이 **아니다.** "아제로스코어가
  이렇게 한다"를 적는 곳이다.
- 우리 판단이 들어간 곳은 **그렇다고 표시한다.** 표시 없는 항목은 전부 아제로스코어다.
- 옮긴 항목마다 검사가 하나씩 붙는다. 정답을 어디서 얻는지는
  [시뮬레이션 코어 설계](시뮬레이션-코어-설계) 6절.

## 5. 아직 답이 없는 것

- ~~**분노 생성·소모 공식의 정확한 위치.**~~ → **`Unit::RewardRage` (Unit.cpp:16071).** 3절. [#202](https://github.com/kyhsa93/abyss/issues/202)
- ~~**전역 재사용 대기시간**이 어디서 결정되는가~~ → **`Spell::TriggerGlobalCooldown`, Spell.cpp:8971** — 그리고 상수가 아니라 열이다
- 크리처의 기초 피해가 `creature_classlevelstats` 와 `creature_template` 의
  배수에서 어떻게 나오는지 — [크리처와 스폰](데이터-크리처와-스폰)과 겹친다.
- 598개 스크립트 중 슬라이스에 닿는 것의 목록. 아직 안 세었다.
