# 추온 | CHUON

처음 직접 만든 Unity 소울라이크 액션 게임임. 시설에 침투해 보스 Type-D의 공격 전조를 읽고, 패링과 회피로 반격 기회를 만드는 전투를 구현함. 개발 중 보스가 일어나지 않거나 공격 모션과 실제 타격 시점이 어긋나는 문제를 살펴보면서 게임 QA에 관심을 갖게 됐음.

**손지훈 · Unity 2022.3.62f3 · C# · Windows PC**  
[보스 기상 오류 수정 기록](https://github.com/JJih129/chuon-test/commit/872760c8eaf0b9babc35ea2f80aa0acc7a7dc729) · [전투 QA 사례 발췌](https://github.com/JJih129/JJih129/blob/main/qa/chuon.md) · [보스 플레이테스트 체크리스트](Docs/BossCombat/BossCombatPlaytestChecklist.md)

## 초기 프로토타입 플레이 화면

| 게이트 앞에서 확인한 이동 공간과 카메라 거리 | 두 캐릭터가 접근한 전투 구도 | 공중 동작 중 캐릭터 자세 |
|:---:|:---:|:---:|
| ![캐릭터 뒤에서 시설 게이트를 바라본 실제 개발 화면](Docs/Media/prototype-gate.png) | ![시설 바닥에서 두 캐릭터가 접근한 화면](Docs/Media/encounter.jpg) | ![시설 벽 앞에서 공중 동작을 재생한 화면](Docs/Media/airborne.jpg) |

## 한 판의 흐름

1. **침투 훈련** — 골목과 검문소를 통과하며 이동과 잠입을 익힙니다. 실패한 구간에서는 재동기화해 다시 시도합니다.
2. **본사 진입** — 로비에서 보안 병력과 교전한 뒤 엘리베이터로 내려갑니다.
3. **Type-D 보스전** — 공격 전조를 읽고 패링하거나 회피합니다. 균형을 무너뜨리면 처형 기회가 열리며, 전투가 끝나면 엔딩과 크레디트로 이어집니다.

## 개발하면서 살펴본 문제

보스에게 공격이 닿아 보이는 순간, 실제 피해가 적용되는 순간, 넉백 애니메이션이 시작되는 순간은 서로 어긋날 수 있습니다. 추온을 만들면서 이 차이에 관심을 갖게 됐습니다. 아래는 이 저장소의 수정 기록을 토대로 정리한 회귀 사례입니다.

| 보스가 다운 후 약 50초간 기상하지 못한 사례 | 확인 내용 |
|---|---|
| 플레이어에게 보인 현상 | 보스가 쓰러진 상태에 머물고 다음 공격의 휘두르기와 히트박스가 나타나지 않았습니다. |
| 원인과 수정 | 기상 전환 도중에도 현재 상태가 다운으로 읽혀 감시 로직이 전환을 반복 요청했습니다. 이미 전환 중이면 새 요청을 보내지 않도록 수정했습니다. |
| 다시 확인할 범위 | 보스를 두 번 연속 다운시키고 브레이크가 끝날 때까지 기다립니다. 두 번 모두 기상한 뒤 다음 공격의 예고, 애니메이션, 타격 판정까지 이어지는지 확인합니다. |

[수정 커밋](https://github.com/JJih129/chuon-test/commit/872760c8eaf0b9babc35ea2f80aa0acc7a7dc729) · [보스 상태 전환 코드](Assets/Scripts/Boss/Overhaul/TypeDOverhaul.cs) · [공격 히트박스 코드](Assets/Scripts/HitHealth/hit/AttackHitbox.cs)

## 실행과 검수

Unity Hub에서 저장소 루트를 **2022.3.62f3**으로 열고 [TeamLogoScene](Assets/Scenes/TeamLogoScene.unity)에서 Play를 누르면 타이틀부터 시작합니다. [프로젝트 구조](Docs/Project_Structure.md)에서 씬과 주요 폴더를 확인할 수 있습니다.

에셋 재배치 당시 검수 기록에는 빌드 씬 6개의 누락 참조 0건, 튜토리얼 검사 18/18, 예외 0건이 남아 있습니다. 이 수치는 당시 검수 기록임. 지원용 엑셀에는 별도로 설계한 12개 시스템 104건을 미실행 상태로 기록함. [해당 검수 기록](https://github.com/JJih129/chuon-test/commit/7754f1ae71c0c91b2c4ba4205fb05e1edacad521) · [릴리스 점검 문서](Docs/Release_Readiness.md)
