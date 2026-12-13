# 20개 무협 세력 특성, 건물, 시설 및 장비 체계

대상 Unciv 버전: `5.0.6` / 기본 규칙: `Civ V - Gods & Kings`

## 1. 20개 무협 세력 분류

- 구파일방(10개): 소림사, 무당파, 화산파, 종남파, 공동파, 곤륜파, 아미파, 청성파, 점창파, 개방
- 오대세가(5개): 남궁세가, 사천당가, 하북팽가, 제갈세가, 모용세가
- 기타 세력(5개): 마교, 혈교, 녹림, 북해빙궁, 남만야수궁

별도의 21번째 사파 세력은 추가하지 않습니다. 모든 세력의 국가 특성은 소속 일반 병종을 포함한 세력 전체 규칙으로 적용되며(문파 전용 부대 전용으로 축소하지 않음), 각 세력의 문파 전용 부대는 기본 전투 경험치 획득 +25%를 공통으로 가집니다.

## 2. 20개 세력 특성 요약과 실제 구현 방식

| 번호 | 분류 | 문파 | 내부 ID | 특성 이름 | 구현 상태 | 시작 지형 편향 | 실제 적용 효과 요약 |
|---:|---|---|---|---|---|---|---|
| 1 | 구파일방 | 소림사 | `WH Shaolin` | 천하의 귀의처 | 원안 구현 | 없음 | 남는 양의 행복 50%를 문화로 추가 획득하며, 모든 도시의 행복이 1 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 2 | 구파일방 | 무당파 | `WH Wudang` | 폐관연구 | 원안 구현 | 없음 | 게임 초반부터 도시의 생산력을 과학으로 전환하는 연구 작업을 사용할 수 있으며, 연구 전환 작업의 과학 효율이 50% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 3 | 구파일방 | 화산파 | `WH Huashan` | 매화의 부흥 | 원안 구현 | 없음 | 새로운 사회정책을 채택할 때마다 황금기 2턴을 얻거나 기존 황금기를 2턴 연장합니다(분기 완성 보너스 제외). 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 4 | 구파일방 | 종남파 | `WH Zhongnan` | 본산의 전승 | 원안 구현 | 없음 | 수도에 이미 건설된 일반 건물을 다른 도시에서 건설할 때 생산력이 100% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 5 | 구파일방 | 공동파 | `WH Kongtong` | 석굴의 유산 | 원안 구현 | 없음 | 세계 불가사의를 직접 완공하면 해당 도시가 확보 가능한 미소유 타일 3개와 금 100을 즉시 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 6 | 구파일방 | 곤륜파 | `WH Kunlun` | 선경 탐구 | 원안 구현 | Hill | 새로운 자연경관을 발견하면 과학 100을 얻으며(세계 최초 발견 시 총 200), 발견한 자연경관마다 턴당 과학 +2를 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 7 | 구파일방 | 아미파 | `WH Emei` | 구휼과 정착 | 원안 구현 | 없음 | 직접 건설한 도시가 인구 5에 도달하면 구휼원(식량 +2, 행복 +1), 인구 10에 도달하면 의약원(식량 +2, 행복 +2)을 무료로 받습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 8 | 구파일방 | 청성파 | `WH Qingcheng` | 청산도맥 | 원안 구현 | Forest | 철학 연구 후 자원이 없는 숲에 숲을 보존한 채 청성도관(문화 +2, 과학 +1, 서로 인접 건설 불가)을 건설할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 9 | 구파일방 | 점창파 | `WH Diancang` | 창산의 맹약 | 원안 구현 | 없음 | 도시국가와 10턴 연속 동맹을 유지하면 금을 지불해 직할 합병하거나 꼭두각시 도시로 편입할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 10 | 구파일방 | 개방 | `WH Beggars` | 천하분타 | 원안 구현 | 없음 | 직접 건설한 도시는 인구 2로 시작하며 무료 개방분타(금 +1, 문화 +1)를 얻습니다. 도시 수 증가로 인한 사회정책 문화 비용 부담이 50% 줄어듭니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 11 | 오대세가 | 남궁세가 | `WH Nangong` | 명가의 상권 | 원안 구현 | 없음 | 마지막 사치 자원을 다른 세력에 수출해도 해당 자원의 행복을 100% 유지하며, 일반 건물의 금 구매 비용이 20% 감소합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 12 | 오대세가 | 사천당가 | `WH Tang` | 독과 기관의 비전 | 원안 구현 | Forest | 철기 연구 후 철 1을 점유하는 고유 건물 기관연구방(과학 +4, 생산력 +2)을 건설할 수 있습니다. 전용 문파원은 기본 사거리 2의 원거리 암기 부대이며 전투 경험치 획득 +25%를 가집니다. |
| 13 | 오대세가 | 하북팽가 | `WH Peng` | 하북개척 | 대안 구현 | 없음 | 보유 도시 수가 2~5개가 되는 직접 건설 도시에 무료 일꾼 1명이 등장하며, 농장 건설 속도가 25% 빨라집니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 14 | 오대세가 | 제갈세가 | `WH Zhuge` | 천기연산 | 미구현 | 없음 | 천기연산 세력 특성은 Unciv 5.0.6 기본 엔진 제약으로 미구현 상태입니다. 전용 문파원은 전투 경험치 획득 +25%와 진법 지원 무공을 가집니다. |
| 15 | 오대세가 | 모용세가 | `WH Murong` | 백가수집 | 부분 대안 구현 | 없음 | 첩보가 활성화된 게임에서 수도 건설 시 첩보원 1명을 초반부터 확보하며, 외국 도시 첩보 효율 +33%로 기술 탈취 시간을 약 25% 줄입니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 16 | 기타 | 마교 | `WH HeavenlyDemon` | 군림천하 | 부분 대안 구현 | 없음 | 점령 도시를 직할 합병하면 무료 천마법원을 얻으며, 꼭두각시 도시에서도 금 구매가 가능합니다. 도시 점령 및 야만인 주둔지 금 수입이 50% 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 17 | 기타 | 혈교 | `WH BloodCult` | 혈해귀원 | 원안 구현 | 없음 | 적 전투 부대(야만인 포함)를 처치할 때마다 해당 부대의 기본 근접 및 원거리 전투력 중 큰 값의 100%를 문화로 얻습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 18 | 기타 | 녹림 | `WH Greenwood` | 녹림십팔채 | 원안 구현 | Forest | 모든 소속 부대는 약탈 시 이동력을 소모하지 않고 타일 약탈 수입이 100% 증가하며, 개척자 금 구매 비용이 25% 감소합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 19 | 기타 | 북해빙궁 | `WH IcePalace` | 동토개간 | 원안 구현 | Tundra | 농업 연구 후 언덕, 산악, 자원이 없는 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장을 건설할 수 있습니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |
| 20 | 기타 | 남만야수궁 | `WH BeastPalace` | 밀림의 길 | 원안 구현 | Jungle | 자국 영토의 숲과 정글을 도로처럼 이용하고 바퀴 연구 후 도시 연결에도 활용하며, 시민이 일하는 정글 타일의 식량이 1 증가합니다. 전용 문파원은 전투 경험치 획득 +25%를 가집니다. |

## 3. 세력별 상세 구현 규칙

### 소림사 (`WH Shaolin`) - 천하의 귀의처 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Cultural`
- 원안 목표: 남는 양의 행복 50%만큼 추가 문화(소수점 버림, 행복 미소비, 행복 0 이하일 때 0), 도시마다 행복 +1.
- 실제 구현: [50]% of excess happiness converted to [Culture]와 [+1 Happiness] [in all cities]를 국가 특성으로 적용한다. 행복이 0 이하이면 전환 문화는 0이다.
- 확인 근거 및 참고: CivInfoStatsForNextTurn.kt에서 행복이 양수일 때만 0.5배를 문화에 더하며, 전체 턴 문화 합산 시 정수로 반영된다.
- 적용 Unciv 효과:
  - `[50]% of excess happiness converted to [Culture]`
  - `[+1 Happiness] [in all cities]`

### 무당파 (`WH Wudang`) - 폐관연구 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Scientific`
- 원안 목표: 초반부터 도시 생산력을 과학으로 전환하는 연구 작업 사용 가능, 해당 전환 작업 과학 +50%.
- 실제 구현: Enables conversion of city production to [Science]와 Production to [Science] conversion in cities changed by [+50]%를 적용한다.
- 확인 근거 및 참고: PerpetualConstruction.kt와 CityStats.kt 확인 결과 연구 전환 작업을 수행하는 도시에만 전환 효율 1/4에서 3/8로 +50%가 적용되며 상시 과학 보너스는 주어지지 않는다.
- 적용 Unciv 효과:
  - `Enables conversion of city production to [Science]`
  - `Production to [Science] conversion in cities changed by [+50]%`

### 화산파 (`WH Huashan`) - 매화의 부흥 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Domination`
- 원안 목표: 새 정책 채택 시 황금기 2턴(황금기 중이면 2턴 연장), 정책당 최초 1회, 시작 정책과 분기 완성 보너스 제외.
- 실제 구현: Civ V - Gods & Kings의 선택 가능한 사회정책 60종(분기 개방 10종과 분기 내 정책 50종, 분기 완성 보너스 10종 제외)에 대해 hidden from users 트리거를 연결하고, 사용자용 Comment로 요약 표시한다.
- 확인 근거 및 참고: PolicyManager.kt에서 TriggerUponAdoptingPolicyOrBelief는 정책 이름 완전 일치를 검사하므로 G&K 기본 선택 정책 60종을 명시했다. GoldenAgeManager.kt는 이미 황금기일 때 남은 턴에 가산한다. 다른 모드가 추가한 비기본 정책에는 발동하지 않는다.
- 적용 Unciv 효과: `Comment [...]` 1개 + G&K 기본 선택 가능 사회정책 60종 각각에 `Empire enters a [2]-turn Golden Age <upon adopting [정책명]> <hidden from users>` 적용(분기 완성 보너스 10종 제외).

### 종남파 (`WH Zhongnan`) - 본산의 전승 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Domination`
- 원안 목표: 수도에 이미 있는 일반 건물을 다른 도시에서 건설할 때 생산력 +100%. 불가사의 제외, 금 구매 가격 유지.
- 실제 구현: [+100]% Production towards any buildings that already exist in the Capital을 적용한다.
- 확인 근거 및 참고: 로마 기본 특성과 동일한 엔진 고유 효과로, 수도에 실제로 존재하는 일반 건물 건설 생산력에만 적용되며 불가사의와 금 구매 가격에는 적용되지 않는다.
- 적용 Unciv 효과:
  - `[+100]% Production towards any buildings that already exist in the Capital`

### 공동파 (`WH Kongtong`) - 석굴의 유산 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Cultural`
- 원안 목표: 세계 불가사의 직접 완공 시 해당 도시가 확보 가능한 미소유 타일 3개 획득 및 금 100 획득. 점령과 국가 불가사의 제외.
- 실제 구현: Gain control over [3] tiles [in this city] <upon constructing [World Wonder]>와 Gain [100] [Gold] <upon constructing [World Wonder]>를 적용한다.
- 확인 근거 및 참고: Building.kt의 World Wonder 필터는 세계 불가사의만 일치하며, CityConstructions.kt의 TriggerUponConstructingBuilding은 직접 완공 시에만 발동한다. 금 보상은 표준 속도 기준 100이며 게임 속도에 따라 조정된다.
- 적용 Unciv 효과:
  - `Gain control over [3] tiles [in this city] <upon constructing [World Wonder]>`
  - `Gain [100] [Gold] <upon constructing [World Wonder]>`

### 곤륜파 (`WH Kunlun`) - 선경 탐구 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Scientific`
- 원안 목표: 새 자연경관 발견 시 과학 100(세계 최초 발견 시 총 200으로 대체), 발견한 자연경관마다 국가 턴당 과학 +2.
- 실제 구현: [+100 Science] for discovering a Natural Wonder (bonus enhanced to [+200 Science] if first to discover it)와 [+2 Science] for every known Natural Wonder를 적용한다.
- 확인 근거 및 참고: 스페인 기본 자연경관 발견 고유 효과와 동일한 엔진 로직으로, 자연경관당 최초 1회만 일회성 보상을 주며 세계 최초 발견 시 합산이 아니라 200으로 대체된다.
- 적용 Unciv 효과:
  - `[+100 Science] for discovering a Natural Wonder (bonus enhanced to [+200 Science] if first to discover it)`
  - `[+2 Science] for every known Natural Wonder`

### 아미파 (`WH Emei`) - 구휼과 정착 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Cultural`
- 원안 목표: 직접 건설한 도시가 인구 5 도달 시 구휼원(식량 +2, 행복 +1), 인구 10 도달 시 의약원(식량 +2, 행복 +2) 무료 제공. 수동 건설과 판매 불가, 재성장 중복 불가, 점령 및 거래 도시 제외.
- 실제 구현: MultiFilter의 {non-[Annexed]} {non-[Puppeted]} 도시 필터(foundingCivObject == civ && !isPuppet)와 population 조건으로 무료 건물을 지급한다. 두 건물은 Unbuildable, Cannot be purchased, Unsellable을 가진다.
- 확인 근거 및 참고: City.kt에서 Annexed는 foundingCivObject != civ && !isPuppet이고 Puppeted는 isPuppet이므로 {non-[Annexed]} {non-[Puppeted]}는 직접 건설한 도시만 일치한다. CivConstructions.kt는 이미 보유한 건물을 중복 지급하지 않는다.
- 적용 Unciv 효과:
  - `Gain a free [WH Emei Relief House] [{non-[Annexed]} {non-[Puppeted]}] <in cities with at least [5] [Population]>`
  - `Gain a free [WH Emei Clinic] [{non-[Annexed]} {non-[Puppeted]}] <in cities with at least [10] [Population]>`

### 청성파 (`WH Qingcheng`) - 청산도맥 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Cultural`
- 원안 목표: 철학 이후 자원이 없는 숲에 숲을 제거하지 않고 고유 시설 청성도관(문화 +2, 과학 +1) 건설 가능. 다른 청성도관과 인접 건설 불가.
- 실제 구현: TileImprovements.json에 WH Qingcheng Shrine을 추가한다. Forest 전용, Philosophy 해금, RemovesFeaturesIfBuilt 미지정으로 숲 보존, resource 타일 및 인접 WH Qingcheng Shrine 타일 건설 금지 조건을 적용한다.
- 확인 근거 및 참고: 인접 청성도관 검사는 미약탈 시설 기준이다. 숲의 기본 지형 산출은 그대로 유지되며 시민이 일하는 타일에서만 산출을 얻는다.
- 적용 Unciv 효과:
  - `Comment [철학 이후 자원이 없는 숲에 숲을 유지한 채 고유 시설 청성도관(문화 +2, 과학 +1, 인접 건설 불가) 건설 가능]`

### 점창파 (`WH Diancang`) - 창산의 맹약 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Diplomatic`
- 원안 목표: 도시국가와 10턴 연속 동맹이면 금으로 편입 가능. 동맹 단절 시 연속 기간 초기화. 기본 도시국가 편입 산식 사용.
- 실제 구현: Can spend Gold to annex or puppet a City-State that has been your Ally for [10] turns를 적용한다.
- 확인 근거 및 참고: 오스트리아 기본 특성(5턴)과 동일한 엔진 기능으로, 동맹 단절 시 연속 턴이 초기화되며 편입 시 직할 합병과 꼭두각시 중 선택할 수 있다. 권장 게임 설정에 도시국가를 포함해야 활용할 수 있다.
- 적용 Unciv 효과:
  - `Can spend Gold to annex or puppet a City-State that has been your Ally for [10] turns`

### 개방 (`WH Beggars`) - 천하분타 [원안 구현]

- 분류: 구파일방 / 선호 승리 유형: `Domination`
- 원안 목표: 직접 건설한 도시는 인구 2로 시작하고 개방분타(금 +1, 문화 +1, 유지비 0, 수동 건설과 판매 불가) 무료 제공. 도시 증가에 따른 정책 문화 비용 추가 부담 50% 감소. 점령 및 거래 도시 제외.
- 실제 구현: upon founding a city 트리거로 인구 +1(총 2)과 WH Beggars Branch를 지급하고, Each city founded increases culture cost of policies [50]% less than normal을 적용한다.
- 확인 근거 및 참고: PolicyManager.kt 확인 결과 LessPolicyCostFromCities는 양수 50이 50% 감소를 의미한다. 트리거는 직접 도시를 세울 때만 발동하므로 점령이나 거래 도시에는 적용되지 않는다.
- 적용 Unciv 효과:
  - `[+1] population [in this city] <upon founding a city>`
  - `Gain a free [WH Beggars Branch] [in this city] <upon founding a city>`
  - `Each city founded increases culture cost of policies [50]% less than normal`

### 남궁세가 (`WH Nangong`) - 명가의 상권 [원안 구현]

- 분류: 오대세가 / 선호 승리 유형: `Domination`
- 원안 목표: 마지막 사치 자원을 수출해도 행복 100% 유지(중복 지급 없음). 일반 건물 금 구매 비용 -20%(유닛, 타일, 도시국가 편입 제외).
- 실제 구현: Retain [100]% of the happiness from a luxury after the last copy has been traded away와 [Gold] cost of purchasing [Building] buildings [-20]%를 적용한다.
- 확인 근거 및 참고: Building.kt의 Building 필터는 세계 불가사의와 국가 불가사의를 제외한 일반 건물만 일치하며, 유닛이나 타일 및 도시국가 편입에는 적용되지 않는다.
- 적용 Unciv 효과:
  - `Retain [100]% of the happiness from a luxury after the last copy has been traded away`
  - `[Gold] cost of purchasing [Building] buildings [-20]%`

### 사천당가 (`WH Tang`) - 독과 기관의 비전 [원안 구현]

- 분류: 오대세가 / 선호 승리 유형: `Scientific`
- 원안 목표: 고유 건물 기관연구방(생산비 100, 유지비 2, 과학 +4, 생산력 +2, 철 1 점유, 철기 해금). 시설 소멸 시 철 반환.
- 실제 구현: Buildings.json에 WH Tang Mechanism Lab을 추가하고 requiredTech를 Iron Working, requiredResource를 Iron으로 지정한다.
- 확인 근거 및 참고: 기본 규칙의 공장(석탄)과 동일한 requiredResource 규칙을 사용하므로 철 1을 점유하고 판매 또는 파괴 시 가용량으로 반환한다.
- 적용 Unciv 효과:
  - `Comment [철기 이후 철 1을 점유하는 고유 건물 기관연구방(생산비 100, 유지비 2, 과학 +4, 생산력 +2) 건설 가능]`

### 하북팽가 (`WH Peng`) - 하북개척 [대안 구현]

- 분류: 오대세가 / 선호 승리 유형: `Domination`
- 원안 목표: 수도를 제외하고 처음 직접 건설한 후속 도시 4개에 일꾼 1명씩 무료 제공(도시 상실 시 횟수 초기화 불가), 농장 건설 속도 +25%.
- 실제 구현: Free [Worker] appears <upon founding a city> <when number of [Cities] is between [2] and [5]>와 Can build [Farm] improvements at a [+25]% rate를 적용한다.
- 확인 근거 및 참고: 사용자 합의 대안이다. Unciv 5.0.6 기본 JSON에는 영구 누적 도시 건설 횟수 변수가 없어 현재 보유 도시 수 2~5개 구간으로 구현했다. 도시를 잃어 보유 도시 수가 5개 미만으로 내려간 뒤 다시 도시를 건설하면 재발동할 수 있는 한계가 있다.
- 적용 Unciv 효과:
  - `Free [Worker] appears <upon founding a city> <when number of [Cities] is between [2] and [5]>`
  - `Can build [Farm] improvements at a [+25]% rate`

### 제갈세가 (`WH Zhuge`) - 천기연산 [미구현]

- 분류: 오대세가 / 선호 승리 유형: `Scientific`
- 원안 목표: 수도에서 과학 제공 일반 건물을 생산력으로 완공 시 기본 생산비의 20%만큼 과학 즉시 획득(종류당 1회, 금 구매 및 철거 후 재건설 제외).
- 실제 구현: 사용자 합의에 따라 미구현으로 두며, 임의 수치 보너스로 대체하지 않았다.
- 확인 근거 및 참고: Unciv 5.0.6 기본 엔진은 생산 완공과 금 구매 구분, 건물별 기본 생산비의 20% 동적 과학 계산, 철거 후 재건설 영구 차단을 지원하지 않는다. 바닐라 한국의 기술 도약 효과는 현재 연구 비용 기준이며 불가사의와 금 구매를 포함해 원안과 다르다.
- 적용 Unciv 효과:
  - `Comment [천기연산 특성은 Unciv 5.0.6 기본 엔진 제약으로 미구현 (호환성 문서 참고)]`

### 모용세가 (`WH Murong`) - 백가수집 [부분 대안 구현]

- 분류: 오대세가 / 선호 승리 유형: `Scientific`
- 원안 목표: 게임 초반 기술 탈취용 첩보원 1명 확보, 기술 탈취 시간 25% 감소, 기본 탈취 조건 유지.
- 실제 구현: Gain an extra spy <upon founding a city> <when number of [Cities] is equal to [1]>로 수도 건설 시 첩보원 1명을 즉시 지급하고, [+33]% spy effectiveness [in foreign cities]로 기술 탈취 진행도를 1.33배(소요 시간 약 25% 감소)로 높인다.
- 확인 근거 및 참고: UniqueTriggerActivation.kt 확인 결과 OneTimeGainSpy는 첩보 옵션이 켜져 있으면 시대 제한 없이 첩보원을 지급한다(새 게임 설정에서 첩보 활성 필요). Spy.kt 확인 결과 SpyEffectiveness는 기술 탈취뿐 아니라 외국 도시에서의 첩보 작업 효율 전반에 함께 작용한다.
- 적용 Unciv 효과:
  - `Gain an extra spy <upon founding a city> <when number of [Cities] is equal to [1]>`
  - `[+33]% spy effectiveness [in foreign cities]`

### 마교 (`WH HeavenlyDemon`) - 군림천하 [부분 대안 구현]

- 분류: 기타 / 선호 승리 유형: `Domination`
- 원안 목표: 점령 도시 직할 합병 시 무료 법원 제공, 꼭두각시 도시에서 금 구매 가능, 도시 점령 금 +50%.
- 실제 구현: Gain a free [WH Demon Court] [in annexed cities], May buy items in puppet cities, Receive [+50]% Gold from Barbarian encampments and pillaging Cities를 적용한다.
- 확인 근거 및 참고: WH Demon Court는 Unsellable을 가진 법원 대체 건물로 재점령 판매 편법을 차단하며, 합병 직후 다음 턴 시작 시 무료로 제공된다. Unciv 5.0.6의 점령 금 보너스는 도시 점령 금과 야만인 주둔지 제거 금이 하나의 고유 효과로 묶여 있어 주둔지 금에도 함께 적용된다.
- 적용 Unciv 효과:
  - `Gain a free [WH Demon Court] [in annexed cities]`
  - `May buy items in puppet cities`
  - `Receive [+50]% Gold from Barbarian encampments and pillaging Cities`

### 혈교 (`WH BloodCult`) - 혈해귀원 [원안 구현]

- 분류: 기타 / 선호 승리 유형: `Domination`
- 원안 목표: 적 전투 부대 처치 시 기본 근접 전투력과 기본 원거리 전투력 중 큰 값의 100%를 문화로 획득. 공격, 방어, 도시 공격 처치 및 야만인 포함, 민간인 포획 제외.
- 실제 구현: Earn [100]% of killed [Military] unit's [Strength] as [Culture]를 적용한다.
- 확인 근거 및 참고: Battle.kt 확인 결과 max(baseUnit.strength, baseUnit.rangedStrength)를 사용하며 승급이나 지형 및 부상 보정을 포함하지 않는다. 공격 처치, 방어 처치, 도시 공격 처치 모두 적용되고 야만인 경험치 상한 60의 영향을 받지 않는다.
- 적용 Unciv 효과:
  - `Earn [100]% of killed [Military] unit's [Strength] as [Culture]`

### 녹림 (`WH Greenwood`) - 녹림십팔채 [원안 구현]

- 분류: 기타 / 선호 승리 유형: `Domination`
- 원안 목표: 모든 소속 부대 약탈 시 이동력 소모 없음, 타일 약탈 수입 +100%, 개척자 금 구매 비용 -25%. 최종 무학과 합산 시 목표 3.5배.
- 실제 구현: No movement cost to pillage, [+100]% Yield from pillaging tiles, [Gold] cost of purchasing [Settler] units [-25]%를 적용한다.
- 확인 근거 및 참고: UnitActionsPillage.kt 확인 결과 약탈 수입 보너스는 곱연산으로 적용된다. 국가 특성 [+100]%(2.0배)와 녹림패왕공 [+75]%(1.75배)가 곱해져 정확히 3.5배(+250%)가 된다. 자국 타일과 이미 약탈된 시설은 엔진에서 자동 제외된다.
- 적용 Unciv 효과:
  - `No movement cost to pillage`
  - `[+100]% Yield from pillaging tiles`
  - `[Gold] cost of purchasing [Settler] units [-25]%`

### 북해빙궁 (`WH IcePalace`) - 동토개간 [원안 구현]

- 분류: 기타 / 선호 승리 유형: `Domination`
- 원안 목표: 농업 이후 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장 건설 가능. 언덕, 산악, 자원 타일 불가. 일반 농장 강화 미중복.
- 실제 구현: TileImprovements.json에 WH IcePalace Tundra Farm을 추가하고 Snow/Tundra 조건부 산출과 Hill, Mountain, resource 제외 규칙을 적용한다.
- 확인 근거 및 참고: 고유 시설 이름이 Farm과 다르므로 일반 농장 강화 효과(공공행정, 비료 등)가 자동으로 중복 적용되지 않는다.
- 적용 Unciv 효과:
  - `Comment [농업 이후 평지 설원(식량 +3, 생산력 +1)과 평지 툰드라(식량 +2, 생산력 +1)에 고유 시설 빙원농장 건설 가능]`

### 남만야수궁 (`WH BeastPalace`) - 밀림의 길 [원안 구현]

- 분류: 기타 / 선호 승리 유형: `Domination`
- 원안 목표: 자국 영토의 숲과 정글을 도로처럼 이용, 바퀴 기술 이후 도시 연결 활용, 시민이 일하는 정글 타일 식량 +1.
- 실제 구현: All units move through Forest and Jungle Tiles in friendly territory as if they have roads. These tiles can be used to establish City Connections upon researching the Wheel.와 [+1 Food] from [Jungle] tiles [in all cities]를 적용한다.
- 확인 근거 및 참고: 이로쿼이 기본 특성과 동일한 엔진 기능으로 실제 도로를 만들지 않아 도로 유지비가 들지 않으며, 중립 및 적 영토에는 적용되지 않는다.
- 적용 Unciv 효과:
  - `All units move through Forest and Jungle Tiles in friendly territory as if they have roads. These tiles can be used to establish City Connections upon researching the Wheel.`
  - `[+1 Food] from [Jungle] tiles [in all cities]`

## 4. 추가 건물(7개)과 고유 시설(2개)

### 건물 목록 (`Buildings.json`)

| 내부 ID | 한국어 이름 | 전용 세력 | 대체 건물 | 해금 기술 | 생산비 / 유지비 | 효과 요약 |
|---|---|---|---|---|---|---|
| `WH Training Yard` | 연무장 | `공통` | `없음` | `Bronze Working` | 70 / 1 | `New [Military] units start with [10] XP [in this city]` |
| `WH Inner Hall` | 내공수련당 | `공통` | `없음` | `Education` | 160 / 2 | `New [Military] units start with [10] XP [in this city]` |
| `WH Beggars Branch` | 개방분타 | `WH Beggars` | `없음` | `없음` | 기본값 / 0 | 금 +1, 문화 +1, `Unbuildable`, `Cannot be purchased`, `Unsellable` |
| `WH Demon Court` | 천마법원 | `WH HeavenlyDemon` | `Courthouse` | `Mathematics` | 기본값 / 4 | `Removes extra unhappiness from annexed cities`, `Can only be built <in [Annexed] cities>`, `Unsellable` |
| `WH Emei Relief House` | 구휼원 | `WH Emei` | `없음` | `없음` | 기본값 / 0 | 식량 +2, 행복 +1, `Unbuildable`, `Cannot be purchased`, `Unsellable` |
| `WH Emei Clinic` | 의약원 | `WH Emei` | `없음` | `없음` | 기본값 / 0 | 식량 +2, 행복 +2, `Unbuildable`, `Cannot be purchased`, `Unsellable` |
| `WH Tang Mechanism Lab` | 기관연구방 | `WH Tang` | `없음` | `Iron Working` | 100 / 2 | 생산력 +2, 과학 +4, 필요 자원: Iron 1 점유 |

### 고유 시설 목록 (`TileImprovements.json`)

| 내부 ID | 한국어 이름 | 전용 세력 | 해금 기술 | 건설 가능 지형 | 산출 및 제약 |
|---|---|---|---|---|---|
| `WH Qingcheng Shrine` | 청성도관 | `WH Qingcheng` | `Philosophy` | Forest | 과학 +1, 문화 +2, `Cannot be built on [resource] tiles`, `Cannot be built on [Forest] tiles <in tiles adjacent to [WH Qingcheng Shrine] tiles>`, `Pillaging this improvement yields approximately [+15 Gold]` |
| `WH IcePalace Tundra Farm` | 빙원농장 | `WH IcePalace` | `Agriculture` | Snow, Tundra | `[+3 Food, +1 Production] from [Snow] tiles`, `[+2 Food, +1 Production] from [Tundra] tiles`, `Cannot be built on [Hill] tiles`, `Cannot be built on [Mountain] tiles`, `Cannot be built on [resource] tiles`, `Pillaging this improvement yields approximately [+15 Gold]` |

## 5. 7단계 장비 업그레이드와 문파당 3종 이미지 연결

모든 문파는 7단계 장비 유닛을 가지며, 사천당가만 기본 사거리 2의 원거리 암기 부대(근접 방어력은 원거리 전투력의 약 62%, 최소 5)로 구성됩니다. 사천당가 문파원은 원거리 부대이므로 도시를 직접 점령할 수 없고 별도의 일반 근접 부대가 필요합니다.

| 단계 | 장비 이름 | 대체 기본 유닛 | 해금 기술 | 생산비 | 일반 문파 전투력 | 사천당가 전투력(근접 / 원거리 / 사거리) | 지도 유닛 이미지 단계 |
|---:|---|---|---|---:|---:|---|---|
| 1 | 문파원 (`Basic`) | `Warrior` | `시작 시 사용 가능` | 40 | 8 | 5 / 8 / 사거리 2 | 초급 이미지 (1종) |
| 2 | 철제무장대 (`Iron`) | `Swordsman` | `Iron Working` | 75 | 14 | 9 / 14 / 사거리 2 | 초급 이미지 (1종) |
| 3 | 강철무장대 (`Steel`) | `Longswordsman` | `Steel` | 120 | 21 | 13 / 21 / 사거리 2 | 중급 이미지 (2종) |
| 4 | 정련무장대 (`Refined`) | `Musketman` | `Gunpowder` | 150 | 24 | 15 / 24 / 사거리 2 | 중급 이미지 (2종) |
| 5 | 명장무장대 (`Masterwork`) | `Rifleman` | `Rifling` | 225 | 34 | 21 / 34 / 사거리 2 | 상급 이미지 (3종) |
| 6 | 극제무장대 (`Grandwork`) | `Great War Infantry` | `Replaceable Parts` | 320 | 50 | 31 / 50 / 사거리 2 | 상급 이미지 (3종) |
| 7 | 신병무장대 (`Supreme`) | `Infantry` | `Plastics` | 375 | 70 | 43 / 70 / 사거리 2 | 상급 이미지 (3종) |

- 지도 유닛 이미지 총계: 20개 문파 x 3단계 = 정확히 60종 (`units.atlas` 내 `TileSets/FantasyHex/Units/` 경로, 문파별 기본, 외곽색 `-1`, 내부색 `-2` 3레이어).
- 문파 문장(`NationIcons/` 20개), 병종 아이콘(`UnitTypeIcons/` 20개), 승급 아이콘(`UnitPromotionIcons/` 400개), 건물 및 시설 아이콘(`BuildingIcons/` 7개, `ImprovementIcons/` 2개)은 지도 유닛 이미지 60종 집계와 별도 자산으로 분리해 관리합니다.
- 각 문파의 1단계와 2단계 유닛은 초급 이미지를, 3단계와 4단계는 중급 이미지를, 5단계부터 7단계는 상급 이미지를 공유하며, 서로 다른 문파끼리 지도 유닛 이미지를 공유하지 않습니다.
