# 20개 문파 400개 무공 승급 목록과 누적 계산 예시

대상 Unciv 버전: `5.0.6` / 기본 규칙: `Civ V - Gods & Kings`

## 1. 승급 구조와 경험치 비용 산식

- 문파당 사용자용 고유 승급: 정확히 20개 (무료 입문 표식 1개, 주력 무학 6개, 내공과 호신 6개, 기동과 보조 6개, 최종 무학 1개). 전체 400개이며 내부 구현용 숨겨진 보조 표식은 0개입니다.
- 분기 진행 순서: `입문 → 첫 무공 초성 → 첫 무공 대성 → 둘째 무공 초성 → 둘째 무공 대성 → 셋째 무공 초성 → 셋째 무공 대성`.
- 세 분기는 자유로운 순서로 번갈아 배울 수 있으며, 최종 무학은 세 분기의 마지막 대성 승급 3개를 **모두(AND)** 습득해야 해금됩니다.
- 경험치 비용 산식 확인(`UnitPromotions.kt` 72~75행, 134~138행): 유료 승급 번호 `n`의 기본 비용은 `10 * n`입니다. 무료 입문 표식은 `This Promotion is free`를 가지므로 `numberOfPromotions`에 포함되지 않습니다.
- 유료 승급 19회(분기 18개 + 최종 1개)의 단계별 경험치 비용은 `10, 20, 30, ..., 190`이며, 누적 필요 경험치는 **1,900 XP**입니다. 설계 원칙에 따라 기본 경험치 비용 산식은 임의로 낮추지 않았습니다.
- 수련 시설과 경험치 획득: 모든 문파원은 전투 경험치 획득 +25%를 기본 보유하며, 연무장(청동기술 이후, 시작 경험치 +10), 내공수련당(교육 이후, 시작 경험치 +10), 기본 병영 계열(병영 +15, 무기고 +15, 사관학교 +15)이 새로 생산된 부대의 시작 경험치에 합산됩니다. 야만인 전투 경험치 상한은 전역 60입니다.
- 명칭 출처 안내: 무공 이름은 무협의 여러 작품과 통용 자료를 바탕으로 정리한 모드용 재구성 명칭이며 통일된 공식 설정이 아닙니다. 혈교, 녹림, 남만야수궁 등의 일부 명칭은 모드용 보완 창작 명칭입니다. 모든 수치와 수련 순서는 본 모드의 게임 규칙용 재구성입니다.
- 동일 표시 이름 충돌 방지: 소림사와 모용세가에 모두 존재하는 `호신강기`는 내부 ID(`WH Shaolin I1T1/I1T2`와 `WH Murong I3T1/I3T2`)와 한국어 번역 이름(`소림사 호신강기 초성/대성`과 `모용세가 호신강기 초성/대성`)을 완전히 분리해 충돌하지 않습니다.

## 2. 누적 효과 계산 예시

초성, 대성, 최종 무학의 효과는 모두 누적됩니다. 아래 표는 일부 대표 문파가 19개 유료 승급을 모두 습득했을 때의 누적 합계 예시입니다.

### 예시 A. 소림사 전체 20승급 완료 시 누적
- 상시 전투력: `+40%` (역근경)
- 공격 시 추가: `+3% + 5% + 5% = +13%` (나한권 초성/대성, 백보신권 초성) → 공격 총 보정 `+53%`
- 방어 시 추가: `+5% + 8% + 3% + 5% = +21%` (금강불괴신공, 금강부동신법) → 방어 총 보정 `+61%`
- 상황별 추가: 근접 부대 상대 `+8%`, 도시 상대 `+25%`, 원거리 방어 `+8%`, 기병 상대 `+40%`, 강 도하 공격 불이익 제거
- 유틸리티: 휴식 회복 `+2 + 8 + 10 = +20 HP`, 시야 `+1`

### 예시 B. 사천당가 전체 20승급 완료 시 누적
- 기본 사거리 2 + 만천화우 `+1` = **사거리 3** (원거리 암기 부대, 도시 직접 점령 불가)
- 원거리 공격 시 보정: `+3% + 5% + 5% + 25% + 3% + 5% + 10% + 40% = +96%`
- 부상 적 상대 추가: `+5% + 8% + 5% + 8% = +26%` (부상 적 원거리 공격 시 총 `+122%`)
- 근접 방어: `+3% + 20% = +23%`
- 유틸리티: 휴식 회복 `+1 + 2 + 2 = +5 HP`, 인접 아군 휴식 회복 `+2 HP`, 시야 `+1`, 이동력 `+1`

### 예시 C. 혈교 전체 20승급 완료 시 누적
- 상시 전투력: `+3% + 5% = +8%` (혈해심법)
- 공격 시 추가: `+3% + 5% + 40% = +48%` (혈음장, 혈신대법) → 공격 총 보정 `+56%`
- 부상 적 상대 추가: `+3% + 5% + 5% + 30% + 5% + 30% = +78%` (부상 적 공격 시 총 `+134%`)
- 방어 시 추가: 방어 `+23%`, 근접 방어 `+8%`
- 처치 회복 합계: `+2 + 3 + 30 = +35 HP` (혈기공 초성/대성 + 혈신대법), 적 전투 부대 처치 시 국가 문화 획득(혈해귀원)과 동시 발동
- 기동과 시야: 시야 `+1`, 이동력 `+1`

### 예시 D. 녹림 전체 20승급 완료 + 국가 특성 조합 시 약탈 배율
- 약탈 이동력 소모: 0 (국가 특성 `녹림십팔채` 적용, 타일 이동 자체는 정상 비용)
- 약탈 수입 배율: Unciv 5.0.6(`UnitActionsPillage.kt`)은 약탈 수입 보너스를 곱연산으로 처리합니다. 따라서 국가 특성 `+100%`(2.0배)와 최종 무학 `녹림패왕공`의 실제 효과 `[+75]%`(1.75배)가 곱해져 정확히 **3.5배(+250%)**가 됩니다.
- 약탈 체력 회복: 기본 25 HP x 2.0(`+100%`) = **50 HP**
- 전투 보정: 상시 전투력 `+23%`, 공격 `+33%`, 방어 `+8%`, 험지 전투력 `+23%`, 험지 방어 `+13%`, 시야 `+2`, 이동력 `+1`, 숲 이동 효율 개선

### 예시 E. 북해빙궁 설원 또는 툰드라 조건부 전투력
- `빙백신장`은 `[+60]% Strength <when fighting in [Snow] tiles>`와 `[+60]% Strength <when fighting in [Tundra] tiles>` 두 조건을 가집니다. 기본 규칙에서 설원과 툰드라는 상호 배타적인 기본 지형이므로 한 전투에서 두 번 합산되지 않고 OR 조건으로 정확히 `+60%`만 적용됩니다.
- 설원 전투 시 총 보정: 상시 `+35%` + 현음진기 `+15%` + 빙백신장 설원 `+60%` = `+110%` (공격 시 `+8%`, 방어 시 `+8%`, 부상 적 `+35%`, 원거리 방어 `+23%` 별도 누적)
- 툰드라 전투 시 총 보정: 상시 `+35%` + 설영잠행 `+35%` + 빙백신장 툰드라 `+60%` = `+130%`

## 3. 후반 승급 속도에 대한 별도 밸런스 제안 (현재 미적용, 참고용)

이번 v0.3 구현에서는 기본 승급 비용 산식(19회 누적 1,900 XP)을 원안 원칙대로 유지했습니다. 만약 실제 장기 플레이에서 최종 무학 도달이 지나치게 늦게 느껴진다면, 추후 사용자 선택에 따라 다음 대안 중 하나를 별도 밸런스 패치로 검토할 수 있습니다.

1. 문파원 기본 전투 경험치 보너스를 `+25%`에서 `+50%`로 상향(승급 비용 산식은 유지하면서 전투 횟수 부담만 완화).
2. 연무장과 내공수련당의 시작 경험치를 각 `+15` 또는 `+20`으로 상향해 후반 신규 생산 부대의 초반 분기 진입을 가속.
3. `ModOptions.json` 또는 문파 특성으로 `[-25]% XP required for promotions` 적용(19회 누적 경험치를 약 1,425 XP 수준으로 단축).

## 4. 문파별 전체 400개 승급 목록

### 소림사 (`WH Shaolin`)

- 명칭 출처 구분: 전통 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Shaolin Initiate` | 소림사 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Shaolin M1T1` | 소림사 나한권 초성 | 주력 무학 | `WH Shaolin Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Shaolin M1T2` | 소림사 나한권 대성 | 주력 무학 | `WH Shaolin M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Shaolin M2T1` | 소림사 대력금강수 초성 | 주력 무학 | `WH Shaolin M1T2` | 근접 부대 상대 전투력 +3% | `[+3]% Strength <vs [Melee] units>` |
| 5 | `WH Shaolin M2T2` | 소림사 대력금강수 대성 | 주력 무학 | `WH Shaolin M2T1` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 6 | `WH Shaolin M3T1` | 소림사 백보신권 초성 | 주력 무학 | `WH Shaolin M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Shaolin M3T2` | 소림사 백보신권 대성 | 주력 무학 | `WH Shaolin M3T1` | 도시 상대 전투력 +25% | `[+25]% Strength <vs cities>` |
| 8 | `WH Shaolin I1T1` | 소림사 호신강기 초성 | 내공과 호신 | `WH Shaolin Initiate` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 9 | `WH Shaolin I1T2` | 소림사 호신강기 대성 | 내공과 호신 | `WH Shaolin I1T1` | 원거리 방어 +5% | `[+5]% Strength <vs [Ranged] units> <when defending>` |
| 10 | `WH Shaolin I2T1` | 소림사 금강불괴신공 초성 | 내공과 호신 | `WH Shaolin I1T2` | 방어 +5% | `[+5]% Strength <when defending>` |
| 11 | `WH Shaolin I2T2` | 소림사 금강불괴신공 대성 | 내공과 호신 | `WH Shaolin I2T1` | 방어 +8% | `[+8]% Strength <when defending>` |
| 12 | `WH Shaolin I3T1` | 소림사 세수경 초성 | 내공과 호신 | `WH Shaolin I2T2` | 휴식 회복 +2 | `[+2] HP when healing` |
| 13 | `WH Shaolin I3T2` | 소림사 세수경 대성 | 내공과 호신 | `WH Shaolin I3T1` | 휴식 회복 +8 | `[+8] HP when healing` |
| 14 | `WH Shaolin S1T1` | 소림사 금강부동신법 초성 | 기동과 보조 | `WH Shaolin Initiate` | 방어 +3% | `[+3]% Strength <when defending>` |
| 15 | `WH Shaolin S1T2` | 소림사 금강부동신법 대성 | 기동과 보조 | `WH Shaolin S1T1` | 방어 +5% | `[+5]% Strength <when defending>` |
| 16 | `WH Shaolin S2T1` | 소림사 일위도강 초성 | 기동과 보조 | `WH Shaolin S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Shaolin S2T2` | 소림사 일위도강 대성 | 기동과 보조 | `WH Shaolin S2T1` | 강을 건너 공격할 때의 불이익 제거 | `Eliminates combat penalty for attacking over a river` |
| 18 | `WH Shaolin S3T1` | 소림사 사자후 초성 | 기동과 보조 | `WH Shaolin S2T2` | 기병 상대 전투력 +5% | `[+5]% Strength <vs [Mounted] units>` |
| 19 | `WH Shaolin S3T2` | 소림사 사자후 대성 | 기동과 보조 | `WH Shaolin S3T1` | 기병 상대 전투력 +35% | `[+35]% Strength <vs [Mounted] units>` |
| 20 | `WH Shaolin Ultimate` | 소림사 역근경 | 최종 무학 | 모두 필요(AND): `WH Shaolin M3T2`, `WH Shaolin I3T2`, `WH Shaolin S3T2` | 전투력 +40%, 휴식 회복 +10 | `[+40]% Strength`; `[+10] HP when healing`; `Only available <for units with [WH Shaolin M3T2]>`; `Only available <for units with [WH Shaolin I3T2]>`; `Only available <for units with [WH Shaolin S3T2]>` |

### 무당파 (`WH Wudang`)

- 명칭 출처 구분: 전통 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Wudang Initiate` | 무당파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Wudang M1T1` | 무당파 면장 초성 | 주력 무학 | `WH Wudang Initiate` | 방어 +3% | `[+3]% Strength <when defending>` |
| 3 | `WH Wudang M1T2` | 무당파 면장 대성 | 주력 무학 | `WH Wudang M1T1` | 방어 +5% | `[+5]% Strength <when defending>` |
| 4 | `WH Wudang M2T1` | 무당파 태극권 초성 | 주력 무학 | `WH Wudang M1T2` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 5 | `WH Wudang M2T2` | 무당파 태극권 대성 | 주력 무학 | `WH Wudang M2T1` | 근접 방어 +8% | `[+8]% Strength <vs [Melee] units> <when defending>` |
| 6 | `WH Wudang M3T1` | 무당파 태극검법 초성 | 주력 무학 | `WH Wudang M2T2` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 7 | `WH Wudang M3T2` | 무당파 태극검법 대성 | 주력 무학 | `WH Wudang M3T1` | 공격 +20% | `[+20]% Strength <when attacking>` |
| 8 | `WH Wudang I1T1` | 무당파 태극기공 초성 | 내공과 호신 | `WH Wudang Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Wudang I1T2` | 무당파 태극기공 대성 | 내공과 호신 | `WH Wudang I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Wudang I2T1` | 무당파 양의심법 초성 | 내공과 호신 | `WH Wudang I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Wudang I2T2` | 무당파 양의심법 대성 | 내공과 호신 | `WH Wudang I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Wudang I3T1` | 무당파 순양무극공 초성 | 내공과 호신 | `WH Wudang I2T2` | 방어 +5% | `[+5]% Strength <when defending>` |
| 13 | `WH Wudang I3T2` | 무당파 순양무극공 대성 | 내공과 호신 | `WH Wudang I3T1` | 방어 +25% | `[+25]% Strength <when defending>` |
| 14 | `WH Wudang S1T1` | 무당파 구궁보 초성 | 기동과 보조 | `WH Wudang Initiate` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 15 | `WH Wudang S1T2` | 무당파 구궁보 대성 | 기동과 보조 | `WH Wudang S1T1` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 16 | `WH Wudang S2T1` | 무당파 제운종 초성 | 기동과 보조 | `WH Wudang S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Wudang S2T2` | 무당파 제운종 대성 | 기동과 보조 | `WH Wudang S2T1` | 이동력 +1 | `[+1] Movement` |
| 18 | `WH Wudang S3T1` | 무당파 진무칠절진 초성 | 기동과 보조 | `WH Wudang S2T2` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 19 | `WH Wudang S3T2` | 무당파 진무칠절진 대성 | 기동과 보조 | `WH Wudang S3T1` | 원거리 방어 +20% | `[+20]% Strength <vs [Ranged] units> <when defending>` |
| 20 | `WH Wudang Ultimate` | 무당파 태극혜검 | 최종 무학 | 모두 필요(AND): `WH Wudang M3T2`, `WH Wudang I3T2`, `WH Wudang S3T2` | 방어 +50%, 공격 +20%, 공격 후 남은 이동력으로 이동 가능 | `[+50]% Strength <when defending>`; `[+20]% Strength <when attacking>`; `Can move after attacking`; `Only available <for units with [WH Wudang M3T2]>`; `Only available <for units with [WH Wudang I3T2]>`; `Only available <for units with [WH Wudang S3T2]>` |

### 화산파 (`WH Huashan`)

- 명칭 출처 구분: 전통 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Huashan Initiate` | 화산파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Huashan M1T1` | 화산파 육합검법 초성 | 주력 무학 | `WH Huashan Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Huashan M1T2` | 화산파 육합검법 대성 | 주력 무학 | `WH Huashan M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Huashan M2T1` | 화산파 낙영검법 초성 | 주력 무학 | `WH Huashan M1T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 5 | `WH Huashan M2T2` | 화산파 낙영검법 대성 | 주력 무학 | `WH Huashan M2T1` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 6 | `WH Huashan M3T1` | 화산파 매화영롱검 초성 | 주력 무학 | `WH Huashan M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Huashan M3T2` | 화산파 매화영롱검 대성 | 주력 무학 | `WH Huashan M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Huashan I1T1` | 화산파 육합공 초성 | 내공과 호신 | `WH Huashan Initiate` | 전투 경험치 획득 +5% | `[+5]% XP gained from combat` |
| 9 | `WH Huashan I1T2` | 화산파 육합공 대성 | 내공과 호신 | `WH Huashan I1T1` | 전투 경험치 획득 +10% | `[+10]% XP gained from combat` |
| 10 | `WH Huashan I2T1` | 화산파 매화기공 초성 | 내공과 호신 | `WH Huashan I1T2` | 휴식 회복 +1 | `[+1] HP when healing` |
| 11 | `WH Huashan I2T2` | 화산파 매화기공 대성 | 내공과 호신 | `WH Huashan I2T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 12 | `WH Huashan I3T1` | 화산파 자하신공 초성 | 내공과 호신 | `WH Huashan I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Huashan I3T2` | 화산파 자하신공 대성 | 내공과 호신 | `WH Huashan I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Huashan S1T1` | 화산파 오행매화보 초성 | 기동과 보조 | `WH Huashan Initiate` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 15 | `WH Huashan S1T2` | 화산파 오행매화보 대성 | 기동과 보조 | `WH Huashan S1T1` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 16 | `WH Huashan S2T1` | 화산파 암향표 초성 | 기동과 보조 | `WH Huashan S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Huashan S2T2` | 화산파 암향표 대성 | 기동과 보조 | `WH Huashan S2T1` | 이동력 +1 | `[+1] Movement` |
| 18 | `WH Huashan S3T1` | 화산파 태을미리보 초성 | 기동과 보조 | `WH Huashan S2T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 19 | `WH Huashan S3T2` | 화산파 태을미리보 대성 | 기동과 보조 | `WH Huashan S3T1` | 근접 방어 +20% | `[+20]% Strength <vs [Melee] units> <when defending>` |
| 20 | `WH Huashan Ultimate` | 화산파 이십사수매화검법 | 최종 무학 | 모두 필요(AND): `WH Huashan M3T2`, `WH Huashan I3T2`, `WH Huashan S3T2` | 공격 +40%, 턴당 공격 기회 +1 (남은 이동력 필요) | `[+40]% Strength <when attacking>`; `[1] additional attacks per turn`; `Only available <for units with [WH Huashan M3T2]>`; `Only available <for units with [WH Huashan I3T2]>`; `Only available <for units with [WH Huashan S3T2]>` |

### 종남파 (`WH Zhongnan`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Zhongnan Initiate` | 종남파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Zhongnan M1T1` | 종남파 장괘장권구식 초성 | 주력 무학 | `WH Zhongnan Initiate` | 근접 부대 상대 전투력 +3% | `[+3]% Strength <vs [Melee] units>` |
| 3 | `WH Zhongnan M1T2` | 종남파 장괘장권구식 대성 | 주력 무학 | `WH Zhongnan M1T1` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 4 | `WH Zhongnan M2T1` | 종남파 유운검법 초성 | 주력 무학 | `WH Zhongnan M1T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 5 | `WH Zhongnan M2T2` | 종남파 유운검법 대성 | 주력 무학 | `WH Zhongnan M2T1` | 방어 +5% | `[+5]% Strength <when defending>` |
| 6 | `WH Zhongnan M3T1` | 종남파 낙뢰구검 초성 | 주력 무학 | `WH Zhongnan M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Zhongnan M3T2` | 종남파 낙뢰구검 대성 | 주력 무학 | `WH Zhongnan M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Zhongnan I1T1` | 종남파 정심토납 초성 | 내공과 호신 | `WH Zhongnan Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Zhongnan I1T2` | 종남파 정심토납 대성 | 내공과 호신 | `WH Zhongnan I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Zhongnan I2T1` | 종남파 현문축기 초성 | 내공과 호신 | `WH Zhongnan I1T2` | 전투 경험치 획득 +5% | `[+5]% XP gained from combat` |
| 11 | `WH Zhongnan I2T2` | 종남파 현문축기 대성 | 내공과 호신 | `WH Zhongnan I2T1` | 전투 경험치 획득 +10% | `[+10]% XP gained from combat` |
| 12 | `WH Zhongnan I3T1` | 종남파 은하천강신공 초성 | 내공과 호신 | `WH Zhongnan I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Zhongnan I3T2` | 종남파 은하천강신공 대성 | 내공과 호신 | `WH Zhongnan I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Zhongnan S1T1` | 종남파 월녀보 초성 | 기동과 보조 | `WH Zhongnan Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Zhongnan S1T2` | 종남파 월녀보 대성 | 기동과 보조 | `WH Zhongnan S1T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 16 | `WH Zhongnan S2T1` | 종남파 유운비수 초성 | 기동과 보조 | `WH Zhongnan S1T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 17 | `WH Zhongnan S2T2` | 종남파 유운비수 대성 | 기동과 보조 | `WH Zhongnan S2T1` | 부상 적 부대 상대 전투력 +8% | `[+8]% Strength <vs [Wounded] units>` |
| 18 | `WH Zhongnan S3T1` | 종남파 천둔장법 초성 | 기동과 보조 | `WH Zhongnan S2T2` | 기병 상대 전투력 +5% | `[+5]% Strength <vs [Mounted] units>` |
| 19 | `WH Zhongnan S3T2` | 종남파 천둔장법 대성 | 기동과 보조 | `WH Zhongnan S3T1` | 기병 상대 전투력 +35% | `[+35]% Strength <vs [Mounted] units>` |
| 20 | `WH Zhongnan Ultimate` | 종남파 천하삼십육검법 | 최종 무학 | 모두 필요(AND): `WH Zhongnan M3T2`, `WH Zhongnan I3T2`, `WH Zhongnan S3T2` | 전투력 +30%, 방어 +20%, 기본 협공 보너스 +60% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+30]% Strength`; `[+20]% Strength <when defending>`; `[+60]% to Flank Attack bonuses`; `Only available <for units with [WH Zhongnan M3T2]>`; `Only available <for units with [WH Zhongnan I3T2]>`; `Only available <for units with [WH Zhongnan S3T2]>` |

### 공동파 (`WH Kongtong`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Kongtong Initiate` | 공동파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Kongtong M1T1` | 공동파 복마검법 초성 | 주력 무학 | `WH Kongtong Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Kongtong M1T2` | 공동파 복마검법 대성 | 주력 무학 | `WH Kongtong M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Kongtong M2T1` | 공동파 복마대력수 초성 | 주력 무학 | `WH Kongtong M1T2` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 5 | `WH Kongtong M2T2` | 공동파 복마대력수 대성 | 주력 무학 | `WH Kongtong M2T1` | 근접 부대 상대 전투력 +8% | `[+8]% Strength <vs [Melee] units>` |
| 6 | `WH Kongtong M3T1` | 공동파 광성이십사단공 초성 | 주력 무학 | `WH Kongtong M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Kongtong M3T2` | 공동파 광성이십사단공 대성 | 주력 무학 | `WH Kongtong M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Kongtong I1T1` | 공동파 양의축기 초성 | 내공과 호신 | `WH Kongtong Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Kongtong I1T2` | 공동파 양의축기 대성 | 내공과 호신 | `WH Kongtong I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Kongtong I2T1` | 공동파 복마신공 초성 | 내공과 호신 | `WH Kongtong I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Kongtong I2T2` | 공동파 복마신공 대성 | 내공과 호신 | `WH Kongtong I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Kongtong I3T1` | 공동파 칠상조화결 초성 | 내공과 호신 | `WH Kongtong I2T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 13 | `WH Kongtong I3T2` | 공동파 칠상조화결 대성 | 내공과 호신 | `WH Kongtong I3T1` | 방어 +20% | `[+20]% Strength <when defending>` |
| 14 | `WH Kongtong S1T1` | 공동파 복마보 초성 | 기동과 보조 | `WH Kongtong Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Kongtong S1T2` | 공동파 복마보 대성 | 기동과 보조 | `WH Kongtong S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Kongtong S2T1` | 공동파 관혼팔담진 초성 | 기동과 보조 | `WH Kongtong S1T2` | 방어 +5% | `[+5]% Strength <when defending>` |
| 17 | `WH Kongtong S2T2` | 공동파 관혼팔담진 대성 | 기동과 보조 | `WH Kongtong S2T1` | 방어 +8% | `[+8]% Strength <when defending>` |
| 18 | `WH Kongtong S3T1` | 공동파 내경관통 초성 | 기동과 보조 | `WH Kongtong S2T2` | 도시 상대 전투력 +5% | `[+5]% Strength <vs cities>` |
| 19 | `WH Kongtong S3T2` | 공동파 내경관통 대성 | 기동과 보조 | `WH Kongtong S3T1` | 도시 상대 전투력 +35% | `[+35]% Strength <vs cities>` |
| 20 | `WH Kongtong Ultimate` | 공동파 칠상권 | 최종 무학 | 모두 필요(AND): `WH Kongtong M3T2`, `WH Kongtong I3T2`, `WH Kongtong S3T2` | 공격 +60%, 부상 적 부대 상대 전투력 +30% | `[+60]% Strength <when attacking>`; `[+30]% Strength <vs [Wounded] units>`; `Only available <for units with [WH Kongtong M3T2]>`; `Only available <for units with [WH Kongtong I3T2]>`; `Only available <for units with [WH Kongtong S3T2]>` |

### 곤륜파 (`WH Kunlun`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Kunlun Initiate` | 곤륜파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Kunlun M1T1` | 곤륜파 운학장 초성 | 주력 무학 | `WH Kunlun Initiate` | 근접 부대 상대 전투력 +3% | `[+3]% Strength <vs [Melee] units>` |
| 3 | `WH Kunlun M1T2` | 곤륜파 운학장 대성 | 주력 무학 | `WH Kunlun M1T1` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 4 | `WH Kunlun M2T1` | 곤륜파 용호풍운조 초성 | 주력 무학 | `WH Kunlun M1T2` | 험지 전투력 +5% | `[+5]% Strength <when fighting in [Rough terrain] tiles>` |
| 5 | `WH Kunlun M2T2` | 곤륜파 용호풍운조 대성 | 주력 무학 | `WH Kunlun M2T1` | 험지 전투력 +8% | `[+8]% Strength <when fighting in [Rough terrain] tiles>` |
| 6 | `WH Kunlun M3T1` | 곤륜파 용무선회각 초성 | 주력 무학 | `WH Kunlun M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Kunlun M3T2` | 곤륜파 용무선회각 대성 | 주력 무학 | `WH Kunlun M3T1` | 공격 +20% | `[+20]% Strength <when attacking>` |
| 8 | `WH Kunlun I1T1` | 곤륜파 옥심귀일공 초성 | 내공과 호신 | `WH Kunlun Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Kunlun I1T2` | 곤륜파 옥심귀일공 대성 | 내공과 호신 | `WH Kunlun I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Kunlun I2T1` | 곤륜파 상청무상신공 초성 | 내공과 호신 | `WH Kunlun I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Kunlun I2T2` | 곤륜파 상청무상신공 대성 | 내공과 호신 | `WH Kunlun I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Kunlun I3T1` | 곤륜파 운룡호신강기 초성 | 내공과 호신 | `WH Kunlun I2T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 13 | `WH Kunlun I3T2` | 곤륜파 운룡호신강기 대성 | 내공과 호신 | `WH Kunlun I3T1` | 원거리 방어 +20% | `[+20]% Strength <vs [Ranged] units> <when defending>` |
| 14 | `WH Kunlun S1T1` | 곤륜파 운해비영 초성 | 기동과 보조 | `WH Kunlun Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Kunlun S1T2` | 곤륜파 운해비영 대성 | 기동과 보조 | `WH Kunlun S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Kunlun S2T1` | 곤륜파 운룡대팔식 초성 | 기동과 보조 | `WH Kunlun S1T2` | 언덕 이동 효율 개선 (산악 통과 아님) | `Double movement in [Hill]` |
| 17 | `WH Kunlun S2T2` | 곤륜파 운룡대팔식 대성 | 기동과 보조 | `WH Kunlun S2T1` | 험지 공격 전투력 +5% | `[+5]% Strength <when fighting in [Rough terrain] tiles> <when attacking>` |
| 18 | `WH Kunlun S3T1` | 곤륜파 용봉대구식 초성 | 기동과 보조 | `WH Kunlun S2T2` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 19 | `WH Kunlun S3T2` | 곤륜파 용봉대구식 대성 | 기동과 보조 | `WH Kunlun S3T1` | 기본 협공 보너스 +40% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+40]% to Flank Attack bonuses` |
| 20 | `WH Kunlun Ultimate` | 곤륜파 태허도룡검법 | 최종 무학 | 모두 필요(AND): `WH Kunlun M3T2`, `WH Kunlun I3T2`, `WH Kunlun S3T2` | 험지 전투력 +50%, 공격 +25%, 강을 건너 공격할 때의 불이익 제거 | `[+50]% Strength <when fighting in [Rough terrain] tiles>`; `[+25]% Strength <when attacking>`; `Eliminates combat penalty for attacking over a river`; `Only available <for units with [WH Kunlun M3T2]>`; `Only available <for units with [WH Kunlun I3T2]>`; `Only available <for units with [WH Kunlun S3T2]>` |

### 아미파 (`WH Emei`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Emei Initiate` | 아미파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Emei M1T1` | 아미파 복호권 초성 | 주력 무학 | `WH Emei Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Emei M1T2` | 아미파 복호권 대성 | 주력 무학 | `WH Emei M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Emei M2T1` | 아미파 표설천운장 초성 | 주력 무학 | `WH Emei M1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 5 | `WH Emei M2T2` | 아미파 표설천운장 대성 | 주력 무학 | `WH Emei M2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 6 | `WH Emei M3T1` | 아미파 대라수미혜검 초성 | 주력 무학 | `WH Emei M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Emei M3T2` | 아미파 대라수미혜검 대성 | 주력 무학 | `WH Emei M3T1` | 공격 +20% | `[+20]% Strength <when attacking>` |
| 8 | `WH Emei I1T1` | 아미파 대정신공 초성 | 내공과 호신 | `WH Emei Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Emei I1T2` | 아미파 대정신공 대성 | 내공과 호신 | `WH Emei I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Emei I2T1` | 아미파 무상금광신공 초성 | 내공과 호신 | `WH Emei I1T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 11 | `WH Emei I2T2` | 아미파 무상금광신공 대성 | 내공과 호신 | `WH Emei I2T1` | 원거리 방어 +5% | `[+5]% Strength <vs [Ranged] units> <when defending>` |
| 12 | `WH Emei I3T1` | 아미파 관음금정신공 초성 | 내공과 호신 | `WH Emei I2T2` | 방어 +5% | `[+5]% Strength <when defending>` |
| 13 | `WH Emei I3T2` | 아미파 관음금정신공 대성 | 내공과 호신 | `WH Emei I3T1` | 방어 +25% | `[+25]% Strength <when defending>` |
| 14 | `WH Emei S1T1` | 아미파 탄금지 초성 | 기동과 보조 | `WH Emei Initiate` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 15 | `WH Emei S1T2` | 아미파 탄금지 대성 | 기동과 보조 | `WH Emei S1T1` | 부상 적 부대 상대 전투력 +8% | `[+8]% Strength <vs [Wounded] units>` |
| 16 | `WH Emei S2T1` | 아미파 구전환영보 초성 | 기동과 보조 | `WH Emei S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Emei S2T2` | 아미파 구전환영보 대성 | 기동과 보조 | `WH Emei S2T1` | 이동력 +1 | `[+1] Movement` |
| 18 | `WH Emei S3T1` | 아미파 비상련화 초성 | 기동과 보조 | `WH Emei S2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 19 | `WH Emei S3T2` | 아미파 비상련화 대성 | 기동과 보조 | `WH Emei S3T1` | 근접 방어 +20% | `[+20]% Strength <vs [Melee] units> <when defending>` |
| 20 | `WH Emei Ultimate` | 아미파 불광보조 | 최종 무학 | 모두 필요(AND): `WH Emei M3T2`, `WH Emei I3T2`, `WH Emei S3T2` | 전투력 +30%, 휴식 회복 +5, 인접한 다른 아군의 휴식 회복 +15 (자기 제외, 동일 오라 비중첩) | `[+30]% Strength`; `[+5] HP when healing`; `All adjacent units heal [+15] HP when healing`; `Only available <for units with [WH Emei M3T2]>`; `Only available <for units with [WH Emei I3T2]>`; `Only available <for units with [WH Emei S3T2]>` |

### 청성파 (`WH Qingcheng`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Qingcheng Initiate` | 청성파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Qingcheng M1T1` | 청성파 송풍검법 초성 | 주력 무학 | `WH Qingcheng Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Qingcheng M1T2` | 청성파 송풍검법 대성 | 주력 무학 | `WH Qingcheng M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Qingcheng M2T1` | 청성파 청풍검법 초성 | 주력 무학 | `WH Qingcheng M1T2` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 5 | `WH Qingcheng M2T2` | 청성파 청풍검법 대성 | 주력 무학 | `WH Qingcheng M2T1` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 6 | `WH Qingcheng M3T1` | 청성파 최심장 초성 | 주력 무학 | `WH Qingcheng M2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 7 | `WH Qingcheng M3T2` | 청성파 최심장 대성 | 주력 무학 | `WH Qingcheng M3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 8 | `WH Qingcheng I1T1` | 청성파 청명심법 초성 | 내공과 호신 | `WH Qingcheng Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Qingcheng I1T2` | 청성파 청명심법 대성 | 내공과 호신 | `WH Qingcheng I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Qingcheng I2T1` | 청성파 대라무위신공 초성 | 내공과 호신 | `WH Qingcheng I1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 11 | `WH Qingcheng I2T2` | 청성파 대라무위신공 대성 | 내공과 호신 | `WH Qingcheng I2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 12 | `WH Qingcheng I3T1` | 청성파 만상귀일신공 초성 | 내공과 호신 | `WH Qingcheng I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Qingcheng I3T2` | 청성파 만상귀일신공 대성 | 내공과 호신 | `WH Qingcheng I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Qingcheng S1T1` | 청성파 비류보 초성 | 기동과 보조 | `WH Qingcheng Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Qingcheng S1T2` | 청성파 비류보 대성 | 기동과 보조 | `WH Qingcheng S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Qingcheng S2T1` | 청성파 세류표 초성 | 기동과 보조 | `WH Qingcheng S1T2` | 숲 이동 효율 개선 (산악 통과 아님) | `Double movement in [Forest]` |
| 17 | `WH Qingcheng S2T2` | 청성파 세류표 대성 | 기동과 보조 | `WH Qingcheng S2T1` | 정글 이동 효율 개선 (산악 통과 아님) | `Double movement in [Jungle]` |
| 18 | `WH Qingcheng S3T1` | 청성파 환환미종보 초성 | 기동과 보조 | `WH Qingcheng S2T2` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 19 | `WH Qingcheng S3T2` | 청성파 환환미종보 대성 | 기동과 보조 | `WH Qingcheng S3T1` | 적 통제구역 무시, 근접 방어 +10% | `Ignores Zone of Control`; `[+10]% Strength <vs [Melee] units> <when defending>` |
| 20 | `WH Qingcheng Ultimate` | 청성파 청운적하검법 | 최종 무학 | 모두 필요(AND): `WH Qingcheng M3T2`, `WH Qingcheng I3T2`, `WH Qingcheng S3T2` | 공격 +40%, 이동력 +1, 공격 후 남은 이동력으로 이동 가능 | `[+40]% Strength <when attacking>`; `[+1] Movement`; `Can move after attacking`; `Only available <for units with [WH Qingcheng M3T2]>`; `Only available <for units with [WH Qingcheng I3T2]>`; `Only available <for units with [WH Qingcheng S3T2]>` |

### 점창파 (`WH Diancang`)

- 명칭 출처 구분: 전통 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Diancang Initiate` | 점창파 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Diancang M1T1` | 점창파 기봉검법 초성 | 주력 무학 | `WH Diancang Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Diancang M1T2` | 점창파 기봉검법 대성 | 주력 무학 | `WH Diancang M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Diancang M2T1` | 점창파 분광삼십육검 초성 | 주력 무학 | `WH Diancang M1T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 5 | `WH Diancang M2T2` | 점창파 분광삼십육검 대성 | 주력 무학 | `WH Diancang M2T1` | 공격 +8% | `[+8]% Strength <when attacking>` |
| 6 | `WH Diancang M3T1` | 점창파 회풍무류검법 초성 | 주력 무학 | `WH Diancang M2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 7 | `WH Diancang M3T2` | 점창파 회풍무류검법 대성 | 주력 무학 | `WH Diancang M3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 8 | `WH Diancang I1T1` | 점창파 점창심법 초성 | 내공과 호신 | `WH Diancang Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Diancang I1T2` | 점창파 점창심법 대성 | 내공과 호신 | `WH Diancang I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Diancang I2T1` | 점창파 관일심결 초성 | 내공과 호신 | `WH Diancang I1T2` | 전투 경험치 획득 +5% | `[+5]% XP gained from combat` |
| 11 | `WH Diancang I2T2` | 점창파 관일심결 대성 | 내공과 호신 | `WH Diancang I2T1` | 전투 경험치 획득 +10% | `[+10]% XP gained from combat` |
| 12 | `WH Diancang I3T1` | 점창파 사일진기 초성 | 내공과 호신 | `WH Diancang I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Diancang I3T2` | 점창파 사일진기 대성 | 내공과 호신 | `WH Diancang I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Diancang S1T1` | 점창파 추풍보 초성 | 기동과 보조 | `WH Diancang Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Diancang S1T2` | 점창파 추풍보 대성 | 기동과 보조 | `WH Diancang S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Diancang S2T1` | 점창파 응안결 초성 | 기동과 보조 | `WH Diancang S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Diancang S2T2` | 점창파 응안결 대성 | 기동과 보조 | `WH Diancang S2T1` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 18 | `WH Diancang S3T1` | 점창파 응비신법 초성 | 기동과 보조 | `WH Diancang S2T2` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 19 | `WH Diancang S3T2` | 점창파 응비신법 대성 | 기동과 보조 | `WH Diancang S3T1` | 기본 협공 보너스 +40% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+40]% to Flank Attack bonuses` |
| 20 | `WH Diancang Ultimate` | 점창파 사일검법 | 최종 무학 | 모두 필요(AND): `WH Diancang M3T2`, `WH Diancang I3T2`, `WH Diancang S3T2` | 부상 적 부대 상대 전투력 +70%, 공격 +30% | `[+70]% Strength <vs [Wounded] units>`; `[+30]% Strength <when attacking>`; `Only available <for units with [WH Diancang M3T2]>`; `Only available <for units with [WH Diancang I3T2]>`; `Only available <for units with [WH Diancang S3T2]>` |

### 개방 (`WH Beggars`)

- 명칭 출처 구분: 전통 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Beggars Initiate` | 개방 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Beggars M1T1` | 개방 쇄비권 초성 | 주력 무학 | `WH Beggars Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Beggars M1T2` | 개방 쇄비권 대성 | 주력 무학 | `WH Beggars M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Beggars M2T1` | 개방 취팔선권 초성 | 주력 무학 | `WH Beggars M1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 5 | `WH Beggars M2T2` | 개방 취팔선권 대성 | 주력 무학 | `WH Beggars M2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 6 | `WH Beggars M3T1` | 개방 용음십이수 초성 | 주력 무학 | `WH Beggars M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Beggars M3T2` | 개방 용음십이수 대성 | 주력 무학 | `WH Beggars M3T1` | 공격 +20% | `[+20]% Strength <when attacking>` |
| 8 | `WH Beggars I1T1` | 개방 개방토납 초성 | 내공과 호신 | `WH Beggars Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Beggars I1T2` | 개방 개방토납 대성 | 내공과 호신 | `WH Beggars I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Beggars I2T1` | 개방 항룡심결 초성 | 내공과 호신 | `WH Beggars I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Beggars I2T2` | 개방 항룡심결 대성 | 내공과 호신 | `WH Beggars I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Beggars I3T1` | 개방 유룡호체공 초성 | 내공과 호신 | `WH Beggars I2T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 13 | `WH Beggars I3T2` | 개방 유룡호체공 대성 | 내공과 호신 | `WH Beggars I3T1` | 원거리 방어 +20% | `[+20]% Strength <vs [Ranged] units> <when defending>` |
| 14 | `WH Beggars S1T1` | 개방 유랑보 초성 | 기동과 보조 | `WH Beggars Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Beggars S1T2` | 개방 유랑보 대성 | 기동과 보조 | `WH Beggars S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Beggars S2T1` | 개방 타구진 초성 | 기동과 보조 | `WH Beggars S1T2` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 17 | `WH Beggars S2T2` | 개방 타구진 대성 | 기동과 보조 | `WH Beggars S2T1` | 기본 협공 보너스 +20% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+20]% to Flank Attack bonuses` |
| 18 | `WH Beggars S3T1` | 개방 타구봉법 초성 | 기동과 보조 | `WH Beggars S2T2` | 기병 상대 전투력 +10% | `[+10]% Strength <vs [Mounted] units>` |
| 19 | `WH Beggars S3T2` | 개방 타구봉법 대성 | 기동과 보조 | `WH Beggars S3T1` | 기병 상대 전투력 +40% | `[+40]% Strength <vs [Mounted] units>` |
| 20 | `WH Beggars Ultimate` | 개방 항룡십팔장 | 최종 무학 | 모두 필요(AND): `WH Beggars M3T2`, `WH Beggars I3T2`, `WH Beggars S3T2` | 전투력 +40%, 해당 부대 유지비 -30% | `[+40]% Strength`; `[-30]% maintenance costs`; `Only available <for units with [WH Beggars M3T2]>`; `Only available <for units with [WH Beggars I3T2]>`; `Only available <for units with [WH Beggars S3T2]>` |

### 남궁세가 (`WH Nangong`)

- 명칭 출처 구분: 한국 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Nangong Initiate` | 남궁세가 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Nangong M1T1` | 남궁세가 철검십식 초성 | 주력 무학 | `WH Nangong Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Nangong M1T2` | 남궁세가 철검십식 대성 | 주력 무학 | `WH Nangong M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Nangong M2T1` | 남궁세가 대연검법 초성 | 주력 무학 | `WH Nangong M1T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 5 | `WH Nangong M2T2` | 남궁세가 대연검법 대성 | 주력 무학 | `WH Nangong M2T1` | 공격 +8% | `[+8]% Strength <when attacking>` |
| 6 | `WH Nangong M3T1` | 남궁세가 창궁무애검법 초성 | 주력 무학 | `WH Nangong M2T2` | 전투력 +3% | `[+3]% Strength` |
| 7 | `WH Nangong M3T2` | 남궁세가 창궁무애검법 대성 | 주력 무학 | `WH Nangong M3T1` | 전투력 +20% | `[+20]% Strength` |
| 8 | `WH Nangong I1T1` | 남궁세가 창궁대연신공 초성 | 내공과 호신 | `WH Nangong Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Nangong I1T2` | 남궁세가 창궁대연신공 대성 | 내공과 호신 | `WH Nangong I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Nangong I2T1` | 남궁세가 천뢰기 초성 | 내공과 호신 | `WH Nangong I1T2` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 11 | `WH Nangong I2T2` | 남궁세가 천뢰기 대성 | 내공과 호신 | `WH Nangong I2T1` | 근접 부대 상대 전투력 +8% | `[+8]% Strength <vs [Melee] units>` |
| 12 | `WH Nangong I3T1` | 남궁세가 천뢰제왕신공 초성 | 내공과 호신 | `WH Nangong I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Nangong I3T2` | 남궁세가 천뢰제왕신공 대성 | 내공과 호신 | `WH Nangong I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Nangong S1T1` | 남궁세가 천풍신법 초성 | 기동과 보조 | `WH Nangong Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Nangong S1T2` | 남궁세가 천풍신법 대성 | 기동과 보조 | `WH Nangong S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Nangong S2T1` | 남궁세가 천리호정 초성 | 기동과 보조 | `WH Nangong S1T2` | 해당 부대 유지비 -5% | `[-5]% maintenance costs` |
| 17 | `WH Nangong S2T2` | 남궁세가 천리호정 대성 | 기동과 보조 | `WH Nangong S2T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 18 | `WH Nangong S3T1` | 남궁세가 무한보 초성 | 기동과 보조 | `WH Nangong S2T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 19 | `WH Nangong S3T2` | 남궁세가 무한보 대성 | 기동과 보조 | `WH Nangong S3T1` | 근접 방어 +20% | `[+20]% Strength <vs [Melee] units> <when defending>` |
| 20 | `WH Nangong Ultimate` | 남궁세가 제왕검형 | 최종 무학 | 모두 필요(AND): `WH Nangong M3T2`, `WH Nangong I3T2`, `WH Nangong S3T2` | 전투력 +60% | `[+60]% Strength`; `Only available <for units with [WH Nangong M3T2]>`; `Only available <for units with [WH Nangong I3T2]>`; `Only available <for units with [WH Nangong S3T2]>` |

### 사천당가 (`WH Tang`)

- 명칭 출처 구분: 한국 무협 통용 명칭 기반, 지속 독 피해 미포함, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Tang Initiate` | 사천당가 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Tang M1T1` | 사천당가 우모침 초성 | 주력 무학 | `WH Tang Initiate` | 원거리 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Tang M1T2` | 사천당가 우모침 대성 | 주력 무학 | `WH Tang M1T1` | 원거리 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Tang M2T1` | 사천당가 수전 초성 | 주력 무학 | `WH Tang M1T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 5 | `WH Tang M2T2` | 사천당가 수전 대성 | 주력 무학 | `WH Tang M2T1` | 부상 적 부대 상대 전투력 +8% | `[+8]% Strength <vs [Wounded] units>` |
| 6 | `WH Tang M3T1` | 사천당가 폭우이화침 초성 | 주력 무학 | `WH Tang M2T2` | 원거리 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Tang M3T2` | 사천당가 폭우이화침 대성 | 주력 무학 | `WH Tang M3T1` | 원거리 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Tang I1T1` | 사천당가 독기토납 초성 | 내공과 호신 | `WH Tang Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Tang I1T2` | 사천당가 독기토납 대성 | 내공과 호신 | `WH Tang I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Tang I2T1` | 사천당가 독맥순환 초성 | 내공과 호신 | `WH Tang I1T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 11 | `WH Tang I2T2` | 사천당가 독맥순환 대성 | 내공과 호신 | `WH Tang I2T1` | 부상 적 부대 상대 전투력 +8% | `[+8]% Strength <vs [Wounded] units>` |
| 12 | `WH Tang I3T1` | 사천당가 만독호체 초성 | 내공과 호신 | `WH Tang I2T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 13 | `WH Tang I3T2` | 사천당가 만독호체 대성 | 내공과 호신 | `WH Tang I3T1` | 근접 방어 +20% | `[+20]% Strength <vs [Melee] units> <when defending>` |
| 14 | `WH Tang S1T1` | 사천당가 용독술 초성 | 기동과 보조 | `WH Tang Initiate` | 원거리 공격 +3% | `[+3]% Strength <when attacking>` |
| 15 | `WH Tang S1T2` | 사천당가 용독술 대성 | 기동과 보조 | `WH Tang S1T1` | 원거리 공격 +5% | `[+5]% Strength <when attacking>` |
| 16 | `WH Tang S2T1` | 사천당가 금침술 초성 | 기동과 보조 | `WH Tang S1T2` | 휴식 회복 +2 | `[+2] HP when healing` |
| 17 | `WH Tang S2T2` | 사천당가 금침술 대성 | 기동과 보조 | `WH Tang S2T1` | 인접한 다른 아군의 휴식 회복 +2 (자기 제외, 동일 오라 비중첩) | `All adjacent units heal [+2] HP when healing` |
| 18 | `WH Tang S3T1` | 사천당가 허공섭물 초성 | 기동과 보조 | `WH Tang S2T2` | 시야 +1 | `[+1] Sight` |
| 19 | `WH Tang S3T2` | 사천당가 허공섭물 대성 | 기동과 보조 | `WH Tang S3T1` | 이동력 +1, 원거리 공격 +10% | `[+1] Movement`; `[+10]% Strength <when attacking>` |
| 20 | `WH Tang Ultimate` | 사천당가 만천화우 | 최종 무학 | 모두 필요(AND): `WH Tang M3T2`, `WH Tang I3T2`, `WH Tang S3T2` | 사거리 +1, 원거리 공격 +40% | `[+1] Range`; `[+40]% Strength <when attacking>`; `Only available <for units with [WH Tang M3T2]>`; `Only available <for units with [WH Tang I3T2]>`; `Only available <for units with [WH Tang S3T2]>` |

### 하북팽가 (`WH Peng`)

- 명칭 출처 구분: 한국 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Peng Initiate` | 하북팽가 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Peng M1T1` | 하북팽가 파갑추 초성 | 주력 무학 | `WH Peng Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Peng M1T2` | 하북팽가 파갑추 대성 | 주력 무학 | `WH Peng M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Peng M2T1` | 하북팽가 건곤연환탈백도 초성 | 주력 무학 | `WH Peng M1T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 5 | `WH Peng M2T2` | 하북팽가 건곤연환탈백도 대성 | 주력 무학 | `WH Peng M2T1` | 부상 적 부대 상대 전투력 +8% | `[+8]% Strength <vs [Wounded] units>` |
| 6 | `WH Peng M3T1` | 하북팽가 오호단문도 초성 | 주력 무학 | `WH Peng M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Peng M3T2` | 하북팽가 오호단문도 대성 | 주력 무학 | `WH Peng M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Peng I1T1` | 하북팽가 건곤미허신공 초성 | 내공과 호신 | `WH Peng Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Peng I1T2` | 하북팽가 건곤미허신공 대성 | 내공과 호신 | `WH Peng I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Peng I2T1` | 하북팽가 혼원벽력신공 초성 | 내공과 호신 | `WH Peng I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Peng I2T2` | 하북팽가 혼원벽력신공 대성 | 내공과 호신 | `WH Peng I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Peng I3T1` | 하북팽가 철혈호체공 초성 | 내공과 호신 | `WH Peng I2T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 13 | `WH Peng I3T2` | 하북팽가 철혈호체공 대성 | 내공과 호신 | `WH Peng I3T1` | 방어 +20% | `[+20]% Strength <when defending>` |
| 14 | `WH Peng S1T1` | 하북팽가 혼원보 초성 | 기동과 보조 | `WH Peng Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Peng S1T2` | 하북팽가 혼원보 대성 | 기동과 보조 | `WH Peng S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Peng S2T1` | 하북팽가 미허신보 초성 | 기동과 보조 | `WH Peng S1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 17 | `WH Peng S2T2` | 하북팽가 미허신보 대성 | 기동과 보조 | `WH Peng S2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 18 | `WH Peng S3T1` | 하북팽가 어기신풍 초성 | 기동과 보조 | `WH Peng S2T2` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 19 | `WH Peng S3T2` | 하북팽가 어기신풍 대성 | 기동과 보조 | `WH Peng S3T1` | 기본 협공 보너스 +40% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+40]% to Flank Attack bonuses` |
| 20 | `WH Peng Ultimate` | 하북팽가 혼원벽력도 | 최종 무학 | 모두 필요(AND): `WH Peng M3T2`, `WH Peng I3T2`, `WH Peng S3T2` | 도시 상대 전투력 +80%, 공격 +30% | `[+80]% Strength <vs cities>`; `[+30]% Strength <when attacking>`; `Only available <for units with [WH Peng M3T2]>`; `Only available <for units with [WH Peng I3T2]>`; `Only available <for units with [WH Peng S3T2]>` |

### 제갈세가 (`WH Zhuge`)

- 명칭 출처 구분: 한국 무협 통용 명칭과 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Zhuge Initiate` | 제갈세가 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Zhuge M1T1` | 제갈세가 판관필법 초성 | 주력 무학 | `WH Zhuge Initiate` | 부상 적 부대 상대 전투력 +3% | `[+3]% Strength <vs [Wounded] units>` |
| 3 | `WH Zhuge M1T2` | 제갈세가 판관필법 대성 | 주력 무학 | `WH Zhuge M1T1` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 4 | `WH Zhuge M2T1` | 제갈세가 회풍무궁선법 초성 | 주력 무학 | `WH Zhuge M1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 5 | `WH Zhuge M2T2` | 제갈세가 회풍무궁선법 대성 | 주력 무학 | `WH Zhuge M2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 6 | `WH Zhuge M3T1` | 제갈세가 삼법오행검진 초성 | 주력 무학 | `WH Zhuge M2T2` | 기본 협공 보너스 +10% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+10]% to Flank Attack bonuses` |
| 7 | `WH Zhuge M3T2` | 제갈세가 삼법오행검진 대성 | 주력 무학 | `WH Zhuge M3T1` | 기본 협공 보너스 +40% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+40]% to Flank Attack bonuses` |
| 8 | `WH Zhuge I1T1` | 제갈세가 현원전단신공 초성 | 내공과 호신 | `WH Zhuge Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Zhuge I1T2` | 제갈세가 현원전단신공 대성 | 내공과 호신 | `WH Zhuge I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Zhuge I2T1` | 제갈세가 보화신공 초성 | 내공과 호신 | `WH Zhuge I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH Zhuge I2T2` | 제갈세가 보화신공 대성 | 내공과 호신 | `WH Zhuge I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH Zhuge I3T1` | 제갈세가 구운열염관 초성 | 내공과 호신 | `WH Zhuge I2T2` | 원거리 방어 +5% | `[+5]% Strength <vs [Ranged] units> <when defending>` |
| 13 | `WH Zhuge I3T2` | 제갈세가 구운열염관 대성 | 내공과 호신 | `WH Zhuge I3T1` | 원거리 방어 +25% | `[+25]% Strength <vs [Ranged] units> <when defending>` |
| 14 | `WH Zhuge S1T1` | 제갈세가 천기미리보 초성 | 기동과 보조 | `WH Zhuge Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Zhuge S1T2` | 제갈세가 천기미리보 대성 | 기동과 보조 | `WH Zhuge S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Zhuge S2T1` | 제갈세가 천기신행 초성 | 기동과 보조 | `WH Zhuge S1T2` | 시야 +1 | `[+1] Sight` |
| 17 | `WH Zhuge S2T2` | 제갈세가 천기신행 대성 | 기동과 보조 | `WH Zhuge S2T1` | 강을 건너 공격할 때의 불이익 제거 | `Eliminates combat penalty for attacking over a river` |
| 18 | `WH Zhuge S3T1` | 제갈세가 기문둔갑 초성 | 기동과 보조 | `WH Zhuge S2T2` | 도시 1타일 이내 방어 +10% (원안 도시 주둔 방어의 엔진 호환 대안) | `[+10]% Strength <when defending> <within [1] tiles of a [City center]>` |
| 19 | `WH Zhuge S3T2` | 제갈세가 기문둔갑 대성 | 기동과 보조 | `WH Zhuge S3T1` | 도시 1타일 이내 방어 +40% (원안 도시 주둔 방어의 엔진 호환 대안) | `[+40]% Strength <when defending> <within [1] tiles of a [City center]>` |
| 20 | `WH Zhuge Ultimate` | 제갈세가 팔진도 극의 | 최종 무학 | 모두 필요(AND): `WH Zhuge M3T2`, `WH Zhuge I3T2`, `WH Zhuge S3T2` | 전투력 +20%, 1타일 이내 다른 아군 전투 부대의 전투력 +25% (자기 제외, 동일 오라 비중첩) | `[+20]% Strength`; `[+25]% Strength bonus for [{Military} {other}] units within [1] tiles`; `Only available <for units with [WH Zhuge M3T2]>`; `Only available <for units with [WH Zhuge I3T2]>`; `Only available <for units with [WH Zhuge S3T2]>` |

### 모용세가 (`WH Murong`)

- 명칭 출처 구분: 전통 및 한국 무협 통용 명칭 기반, 피해 반사 미포함, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Murong Initiate` | 모용세가 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Murong M1T1` | 모용세가 건곤파섬검 초성 | 주력 무학 | `WH Murong Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Murong M1T2` | 모용세가 건곤파섬검 대성 | 주력 무학 | `WH Murong M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Murong M2T1` | 모용세가 건곤백절검해 초성 | 주력 무학 | `WH Murong M1T2` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 5 | `WH Murong M2T2` | 모용세가 건곤백절검해 대성 | 주력 무학 | `WH Murong M2T1` | 근접 부대 상대 전투력 +8% | `[+8]% Strength <vs [Melee] units>` |
| 6 | `WH Murong M3T1` | 모용세가 백가무학 초성 | 주력 무학 | `WH Murong M2T2` | 기병 상대 전투력 +5% | `[+5]% Strength <vs [Mounted] units>` |
| 7 | `WH Murong M3T2` | 모용세가 백가무학 대성 | 주력 무학 | `WH Murong M3T1` | 기병 상대 전투력 +35% | `[+35]% Strength <vs [Mounted] units>` |
| 8 | `WH Murong I1T1` | 모용세가 건곤무양신공 초성 | 내공과 호신 | `WH Murong Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Murong I1T2` | 모용세가 건곤무양신공 대성 | 내공과 호신 | `WH Murong I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Murong I2T1` | 모용세가 이화접목 초성 | 내공과 호신 | `WH Murong I1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 11 | `WH Murong I2T2` | 모용세가 이화접목 대성 | 내공과 호신 | `WH Murong I2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 12 | `WH Murong I3T1` | 모용세가 호신강기 초성 | 내공과 호신 | `WH Murong I2T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 13 | `WH Murong I3T2` | 모용세가 호신강기 대성 | 내공과 호신 | `WH Murong I3T1` | 원거리 방어 +20% | `[+20]% Strength <vs [Ranged] units> <when defending>` |
| 14 | `WH Murong S1T1` | 모용세가 일엽락 초성 | 기동과 보조 | `WH Murong Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Murong S1T2` | 모용세가 일엽락 대성 | 기동과 보조 | `WH Murong S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH Murong S2T1` | 모용세가 이형환위 초성 | 기동과 보조 | `WH Murong S1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 17 | `WH Murong S2T2` | 모용세가 이형환위 대성 | 기동과 보조 | `WH Murong S2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 18 | `WH Murong S3T1` | 모용세가 연자신법 초성 | 기동과 보조 | `WH Murong S2T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 19 | `WH Murong S3T2` | 모용세가 연자신법 대성 | 기동과 보조 | `WH Murong S3T1` | 방어 +20% | `[+20]% Strength <when defending>` |
| 20 | `WH Murong Ultimate` | 모용세가 두전성이 | 최종 무학 | 모두 필요(AND): `WH Murong M3T2`, `WH Murong I3T2`, `WH Murong S3T2` | 방어 +60%, 근접 방어 +30%, 공격 +15% | `[+60]% Strength <when defending>`; `[+30]% Strength <vs [Melee] units> <when defending>`; `[+15]% Strength <when attacking>`; `Only available <for units with [WH Murong M3T2]>`; `Only available <for units with [WH Murong I3T2]>`; `Only available <for units with [WH Murong S3T2]>` |

### 마교 (`WH HeavenlyDemon`)

- 명칭 출처 구분: 한국 무협 통용 명칭 기반, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH HeavenlyDemon Initiate` | 마교 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH HeavenlyDemon M1T1` | 마교 천마권법 초성 | 주력 무학 | `WH HeavenlyDemon Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH HeavenlyDemon M1T2` | 마교 천마권법 대성 | 주력 무학 | `WH HeavenlyDemon M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH HeavenlyDemon M2T1` | 마교 천마장법 초성 | 주력 무학 | `WH HeavenlyDemon M1T2` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 5 | `WH HeavenlyDemon M2T2` | 마교 천마장법 대성 | 주력 무학 | `WH HeavenlyDemon M2T1` | 근접 부대 상대 전투력 +8% | `[+8]% Strength <vs [Melee] units>` |
| 6 | `WH HeavenlyDemon M3T1` | 마교 천마검법 초성 | 주력 무학 | `WH HeavenlyDemon M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH HeavenlyDemon M3T2` | 마교 천마검법 대성 | 주력 무학 | `WH HeavenlyDemon M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH HeavenlyDemon I1T1` | 마교 천마심법 초성 | 내공과 호신 | `WH HeavenlyDemon Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH HeavenlyDemon I1T2` | 마교 천마심법 대성 | 내공과 호신 | `WH HeavenlyDemon I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH HeavenlyDemon I2T1` | 마교 천마기결 초성 | 내공과 호신 | `WH HeavenlyDemon I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH HeavenlyDemon I2T2` | 마교 천마기결 대성 | 내공과 호신 | `WH HeavenlyDemon I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH HeavenlyDemon I3T1` | 마교 천마강기 초성 | 내공과 호신 | `WH HeavenlyDemon I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH HeavenlyDemon I3T2` | 마교 천마강기 대성 | 내공과 호신 | `WH HeavenlyDemon I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH HeavenlyDemon S1T1` | 마교 천마유령보 초성 | 기동과 보조 | `WH HeavenlyDemon Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH HeavenlyDemon S1T2` | 마교 천마유령보 대성 | 기동과 보조 | `WH HeavenlyDemon S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH HeavenlyDemon S2T1` | 마교 천마잠영술 초성 | 기동과 보조 | `WH HeavenlyDemon S1T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 17 | `WH HeavenlyDemon S2T2` | 마교 천마잠영술 대성 | 기동과 보조 | `WH HeavenlyDemon S2T1` | 원거리 방어 +5% | `[+5]% Strength <vs [Ranged] units> <when defending>` |
| 18 | `WH HeavenlyDemon S3T1` | 마교 천마군림보 초성 | 기동과 보조 | `WH HeavenlyDemon S2T2` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 19 | `WH HeavenlyDemon S3T2` | 마교 천마군림보 대성 | 기동과 보조 | `WH HeavenlyDemon S3T1` | 기본 협공 보너스 +45% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+45]% to Flank Attack bonuses` |
| 20 | `WH HeavenlyDemon Ultimate` | 마교 천마신공 | 최종 무학 | 모두 필요(AND): `WH HeavenlyDemon M3T2`, `WH HeavenlyDemon I3T2`, `WH HeavenlyDemon S3T2` | 전투력 +50%, 부상에 따른 전투력 감소 제거 | `[+50]% Strength`; `No damage penalty for wounded units`; `Only available <for units with [WH HeavenlyDemon M3T2]>`; `Only available <for units with [WH HeavenlyDemon I3T2]>`; `Only available <for units with [WH HeavenlyDemon S3T2]>` |

### 혈교 (`WH BloodCult`)

- 명칭 출처 구분: 무협 작품 및 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH BloodCult Initiate` | 혈교 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH BloodCult M1T1` | 혈교 혈영수 초성 | 주력 무학 | `WH BloodCult Initiate` | 부상 적 부대 상대 전투력 +3% | `[+3]% Strength <vs [Wounded] units>` |
| 3 | `WH BloodCult M1T2` | 혈교 혈영수 대성 | 주력 무학 | `WH BloodCult M1T1` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 4 | `WH BloodCult M2T1` | 혈교 혈음장 초성 | 주력 무학 | `WH BloodCult M1T2` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 5 | `WH BloodCult M2T2` | 혈교 혈음장 대성 | 주력 무학 | `WH BloodCult M2T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 6 | `WH BloodCult M3T1` | 혈교 혈살조 초성 | 주력 무학 | `WH BloodCult M2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 7 | `WH BloodCult M3T2` | 혈교 혈살조 대성 | 주력 무학 | `WH BloodCult M3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 8 | `WH BloodCult I1T1` | 혈교 혈기공 초성 | 내공과 호신 | `WH BloodCult Initiate` | 적 부대 처치 시 체력 2 회복 | `Heals [2] damage if it kills a unit` |
| 9 | `WH BloodCult I1T2` | 혈교 혈기공 대성 | 내공과 호신 | `WH BloodCult I1T1` | 적 부대 처치 시 체력 3 회복 | `Heals [3] damage if it kills a unit` |
| 10 | `WH BloodCult I2T1` | 혈교 혈해심법 초성 | 내공과 호신 | `WH BloodCult I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH BloodCult I2T2` | 혈교 혈해심법 대성 | 내공과 호신 | `WH BloodCult I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH BloodCult I3T1` | 혈교 혈마호체공 초성 | 내공과 호신 | `WH BloodCult I2T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 13 | `WH BloodCult I3T2` | 혈교 혈마호체공 대성 | 내공과 호신 | `WH BloodCult I3T1` | 방어 +20% | `[+20]% Strength <when defending>` |
| 14 | `WH BloodCult S1T1` | 혈교 혈영보 초성 | 기동과 보조 | `WH BloodCult Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH BloodCult S1T2` | 혈교 혈영보 대성 | 기동과 보조 | `WH BloodCult S1T1` | 이동력 +1 | `[+1] Movement` |
| 16 | `WH BloodCult S2T1` | 혈교 혈둔술 초성 | 기동과 보조 | `WH BloodCult S1T2` | 근접 방어 +3% | `[+3]% Strength <vs [Melee] units> <when defending>` |
| 17 | `WH BloodCult S2T2` | 혈교 혈둔술 대성 | 기동과 보조 | `WH BloodCult S2T1` | 근접 방어 +5% | `[+5]% Strength <vs [Melee] units> <when defending>` |
| 18 | `WH BloodCult S3T1` | 혈교 혈혼추적술 초성 | 기동과 보조 | `WH BloodCult S2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 19 | `WH BloodCult S3T2` | 혈교 혈혼추적술 대성 | 기동과 보조 | `WH BloodCult S3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 20 | `WH BloodCult Ultimate` | 혈교 혈신대법 | 최종 무학 | 모두 필요(AND): `WH BloodCult M3T2`, `WH BloodCult I3T2`, `WH BloodCult S3T2` | 적 부대 처치 시 체력 30 회복, 공격 +40% | `Heals [30] damage if it kills a unit`; `[+40]% Strength <when attacking>`; `Only available <for units with [WH BloodCult M3T2]>`; `Only available <for units with [WH BloodCult I3T2]>`; `Only available <for units with [WH BloodCult S3T2]>` |

### 녹림 (`WH Greenwood`)

- 명칭 출처 구분: 무협 작품 및 모드 보완 명칭 혼합, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH Greenwood Initiate` | 녹림 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH Greenwood M1T1` | 녹림 감산도법 초성 | 주력 무학 | `WH Greenwood Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH Greenwood M1T2` | 녹림 감산도법 대성 | 주력 무학 | `WH Greenwood M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH Greenwood M2T1` | 녹림 개산부법 초성 | 주력 무학 | `WH Greenwood M1T2` | 험지 전투력 +5% | `[+5]% Strength <when fighting in [Rough terrain] tiles>` |
| 5 | `WH Greenwood M2T2` | 녹림 개산부법 대성 | 주력 무학 | `WH Greenwood M2T1` | 험지 전투력 +8% | `[+8]% Strength <when fighting in [Rough terrain] tiles>` |
| 6 | `WH Greenwood M3T1` | 녹림 녹림패도 초성 | 주력 무학 | `WH Greenwood M2T2` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 7 | `WH Greenwood M3T2` | 녹림 녹림패도 대성 | 주력 무학 | `WH Greenwood M3T1` | 공격 +25% | `[+25]% Strength <when attacking>` |
| 8 | `WH Greenwood I1T1` | 녹림 녹림토납 초성 | 내공과 호신 | `WH Greenwood Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH Greenwood I1T2` | 녹림 녹림토납 대성 | 내공과 호신 | `WH Greenwood I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH Greenwood I2T1` | 녹림 철포삼 초성 | 내공과 호신 | `WH Greenwood I1T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 11 | `WH Greenwood I2T2` | 녹림 철포삼 대성 | 내공과 호신 | `WH Greenwood I2T1` | 방어 +5% | `[+5]% Strength <when defending>` |
| 12 | `WH Greenwood I3T1` | 녹림 거령강체공 초성 | 내공과 호신 | `WH Greenwood I2T2` | 전투력 +3% | `[+3]% Strength` |
| 13 | `WH Greenwood I3T2` | 녹림 거령강체공 대성 | 내공과 호신 | `WH Greenwood I3T1` | 전투력 +20% | `[+20]% Strength` |
| 14 | `WH Greenwood S1T1` | 녹림 산림보 초성 | 기동과 보조 | `WH Greenwood Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH Greenwood S1T2` | 녹림 산림보 대성 | 기동과 보조 | `WH Greenwood S1T1` | 숲 이동 효율 개선 (산악 통과 아님) | `Double movement in [Forest]` |
| 16 | `WH Greenwood S2T1` | 녹림 매복결 초성 | 기동과 보조 | `WH Greenwood S1T2` | 험지 방어 전투력 +5% | `[+5]% Strength <when fighting in [Rough terrain] tiles> <when defending>` |
| 17 | `WH Greenwood S2T2` | 녹림 매복결 대성 | 기동과 보조 | `WH Greenwood S2T1` | 험지 방어 전투력 +8% | `[+8]% Strength <when fighting in [Rough terrain] tiles> <when defending>` |
| 18 | `WH Greenwood S3T1` | 녹림 추적술 초성 | 기동과 보조 | `WH Greenwood S2T2` | 시야 +1 | `[+1] Sight` |
| 19 | `WH Greenwood S3T2` | 녹림 추적술 대성 | 기동과 보조 | `WH Greenwood S3T1` | 이동력 +1, 험지 전투력 +10% | `[+1] Movement`; `[+10]% Strength <when fighting in [Rough terrain] tiles>` |
| 20 | `WH Greenwood Ultimate` | 녹림 녹림패왕공 | 최종 무학 | 모두 필요(AND): `WH Greenwood M3T2`, `WH Greenwood I3T2`, `WH Greenwood S3T2` | 공격 +25%, 약탈 수입 +75% 곱연산 적용 (녹림 국가 특성 +100%와 결합 시 기본의 3.5배, 총 +250%), 약탈 시 체력 회복량 +100% | `[+25]% Strength <when attacking>`; `[+75]% Yield from pillaging tiles`; `[+100]% Health from pillaging tiles`; `Only available <for units with [WH Greenwood M3T2]>`; `Only available <for units with [WH Greenwood I3T2]>`; `Only available <for units with [WH Greenwood S3T2]>` |

### 북해빙궁 (`WH IcePalace`)

- 명칭 출처 구분: 한국 무협 통용 명칭 기반, 빙결 상태 미포함, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH IcePalace Initiate` | 북해빙궁 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH IcePalace M1T1` | 북해빙궁 한빙장 초성 | 주력 무학 | `WH IcePalace Initiate` | 방어 +3% | `[+3]% Strength <when defending>` |
| 3 | `WH IcePalace M1T2` | 북해빙궁 한빙장 대성 | 주력 무학 | `WH IcePalace M1T1` | 방어 +5% | `[+5]% Strength <when defending>` |
| 4 | `WH IcePalace M2T1` | 북해빙궁 빙백검법 초성 | 주력 무학 | `WH IcePalace M1T2` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 5 | `WH IcePalace M2T2` | 북해빙궁 빙백검법 대성 | 주력 무학 | `WH IcePalace M2T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 6 | `WH IcePalace M3T1` | 북해빙궁 현빙지 초성 | 주력 무학 | `WH IcePalace M2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 7 | `WH IcePalace M3T2` | 북해빙궁 현빙지 대성 | 주력 무학 | `WH IcePalace M3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 8 | `WH IcePalace I1T1` | 북해빙궁 빙심결 초성 | 내공과 호신 | `WH IcePalace Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH IcePalace I1T2` | 북해빙궁 빙심결 대성 | 내공과 호신 | `WH IcePalace I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH IcePalace I2T1` | 북해빙궁 현음진기 초성 | 내공과 호신 | `WH IcePalace I1T2` | 설원 전투력 +5% | `[+5]% Strength <when fighting in [Snow] tiles>` |
| 11 | `WH IcePalace I2T2` | 북해빙궁 현음진기 대성 | 내공과 호신 | `WH IcePalace I2T1` | 설원 전투력 +10% | `[+10]% Strength <when fighting in [Snow] tiles>` |
| 12 | `WH IcePalace I3T1` | 북해빙궁 현빙호체공 초성 | 내공과 호신 | `WH IcePalace I2T2` | 원거리 방어 +3% | `[+3]% Strength <vs [Ranged] units> <when defending>` |
| 13 | `WH IcePalace I3T2` | 북해빙궁 현빙호체공 대성 | 내공과 호신 | `WH IcePalace I3T1` | 원거리 방어 +20% | `[+20]% Strength <vs [Ranged] units> <when defending>` |
| 14 | `WH IcePalace S1T1` | 북해빙궁 답설무흔 초성 | 기동과 보조 | `WH IcePalace Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH IcePalace S1T2` | 북해빙궁 답설무흔 대성 | 기동과 보조 | `WH IcePalace S1T1` | 설원 이동 효율 개선 (산악 통과 아님) | `Double movement in [Snow]` |
| 16 | `WH IcePalace S2T1` | 북해빙궁 빙영보 초성 | 기동과 보조 | `WH IcePalace S1T2` | 툰드라 이동 효율 개선 (산악 통과 아님) | `Double movement in [Tundra]` |
| 17 | `WH IcePalace S2T2` | 북해빙궁 빙영보 대성 | 기동과 보조 | `WH IcePalace S2T1` | 이동력 +1 | `[+1] Movement` |
| 18 | `WH IcePalace S3T1` | 북해빙궁 설영잠행 초성 | 기동과 보조 | `WH IcePalace S2T2` | 툰드라 전투력 +5% | `[+5]% Strength <when fighting in [Tundra] tiles>` |
| 19 | `WH IcePalace S3T2` | 북해빙궁 설영잠행 대성 | 기동과 보조 | `WH IcePalace S3T1` | 툰드라 전투력 +30% | `[+30]% Strength <when fighting in [Tundra] tiles>` |
| 20 | `WH IcePalace Ultimate` | 북해빙궁 빙백신장 | 최종 무학 | 모두 필요(AND): `WH IcePalace M3T2`, `WH IcePalace I3T2`, `WH IcePalace S3T2` | 전투력 +35%, 설원 전투력 +60%, 툰드라 전투력 +60% | `[+35]% Strength`; `[+60]% Strength <when fighting in [Snow] tiles>`; `[+60]% Strength <when fighting in [Tundra] tiles>`; `Only available <for units with [WH IcePalace M3T2]>`; `Only available <for units with [WH IcePalace I3T2]>`; `Only available <for units with [WH IcePalace S3T2]>` |

### 남만야수궁 (`WH BeastPalace`)

- 명칭 출처 구분: 무협 작품 및 모드 보완 명칭 혼합, 야수 소환 미포함, 효과와 수련 순서는 모드 재구성

| 번호 | 내부 ID | 한국어 표시 이름 | 분기 | 선행 조건 | 한국어 효과 설명 | 실제 Unciv 효과 문자열 |
|---:|---|---|---|---|---|---|
| 1 | `WH BeastPalace Initiate` | 남만야수궁 입문 | 입문 표식 | 없음(생산 시 무료 부여) | 무료 문파 입문 표식 (비용 승급 횟수에 포함되지 않음) | `This Promotion is free` |
| 2 | `WH BeastPalace M1T1` | 남만야수궁 맹호권 초성 | 주력 무학 | `WH BeastPalace Initiate` | 공격 +3% | `[+3]% Strength <when attacking>` |
| 3 | `WH BeastPalace M1T2` | 남만야수궁 맹호권 대성 | 주력 무학 | `WH BeastPalace M1T1` | 공격 +5% | `[+5]% Strength <when attacking>` |
| 4 | `WH BeastPalace M2T1` | 남만야수궁 웅왕장 초성 | 주력 무학 | `WH BeastPalace M1T2` | 근접 부대 상대 전투력 +3% | `[+3]% Strength <vs [Melee] units>` |
| 5 | `WH BeastPalace M2T2` | 남만야수궁 웅왕장 대성 | 주력 무학 | `WH BeastPalace M2T1` | 근접 부대 상대 전투력 +5% | `[+5]% Strength <vs [Melee] units>` |
| 6 | `WH BeastPalace M3T1` | 남만야수궁 표영조 초성 | 주력 무학 | `WH BeastPalace M2T2` | 부상 적 부대 상대 전투력 +5% | `[+5]% Strength <vs [Wounded] units>` |
| 7 | `WH BeastPalace M3T2` | 남만야수궁 표영조 대성 | 주력 무학 | `WH BeastPalace M3T1` | 부상 적 부대 상대 전투력 +30% | `[+30]% Strength <vs [Wounded] units>` |
| 8 | `WH BeastPalace I1T1` | 남만야수궁 수왕심법 초성 | 내공과 호신 | `WH BeastPalace Initiate` | 휴식 회복 +1 | `[+1] HP when healing` |
| 9 | `WH BeastPalace I1T2` | 남만야수궁 수왕심법 대성 | 내공과 호신 | `WH BeastPalace I1T1` | 휴식 회복 +2 | `[+2] HP when healing` |
| 10 | `WH BeastPalace I2T1` | 남만야수궁 야수호흡 초성 | 내공과 호신 | `WH BeastPalace I1T2` | 전투력 +3% | `[+3]% Strength` |
| 11 | `WH BeastPalace I2T2` | 남만야수궁 야수호흡 대성 | 내공과 호신 | `WH BeastPalace I2T1` | 전투력 +5% | `[+5]% Strength` |
| 12 | `WH BeastPalace I3T1` | 남만야수궁 만수호체공 초성 | 내공과 호신 | `WH BeastPalace I2T2` | 방어 +3% | `[+3]% Strength <when defending>` |
| 13 | `WH BeastPalace I3T2` | 남만야수궁 만수호체공 대성 | 내공과 호신 | `WH BeastPalace I3T1` | 방어 +20% | `[+20]% Strength <when defending>` |
| 14 | `WH BeastPalace S1T1` | 남만야수궁 밀림보 초성 | 기동과 보조 | `WH BeastPalace Initiate` | 시야 +1 | `[+1] Sight` |
| 15 | `WH BeastPalace S1T2` | 남만야수궁 밀림보 대성 | 기동과 보조 | `WH BeastPalace S1T1` | 정글 이동 효율 개선 (산악 통과 아님) | `Double movement in [Jungle]` |
| 16 | `WH BeastPalace S2T1` | 남만야수궁 야수교감 초성 | 기동과 보조 | `WH BeastPalace S1T2` | 전투 경험치 획득 +5% | `[+5]% XP gained from combat` |
| 17 | `WH BeastPalace S2T2` | 남만야수궁 야수교감 대성 | 기동과 보조 | `WH BeastPalace S2T1` | 전투 경험치 획득 +10% | `[+10]% XP gained from combat` |
| 18 | `WH BeastPalace S3T1` | 남만야수궁 군수합격술 초성 | 기동과 보조 | `WH BeastPalace S2T2` | 기본 협공 보너스 +15% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+15]% to Flank Attack bonuses` |
| 19 | `WH BeastPalace S3T2` | 남만야수궁 군수합격술 대성 | 기동과 보조 | `WH BeastPalace S3T1` | 기본 협공 보너스 +45% 강화 (고정 전투력이 아닌 협공 배율 보너스) | `[+45]% to Flank Attack bonuses` |
| 20 | `WH BeastPalace Ultimate` | 남만야수궁 만수귀원공 | 최종 무학 | 모두 필요(AND): `WH BeastPalace M3T2`, `WH BeastPalace I3T2`, `WH BeastPalace S3T2` | 험지 전투력 +50%, 이동력 +2 | `[+50]% Strength <when fighting in [Rough terrain] tiles>`; `[+2] Movement`; `Only available <for units with [WH BeastPalace M3T2]>`; `Only available <for units with [WH BeastPalace I3T2]>`; `Only available <for units with [WH BeastPalace S3T2]>` |
