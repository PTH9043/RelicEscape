# RelicEscape

직접 핵심 데모를 구현하기 위한 빈 Unity 프로젝트입니다.

## Day 1 — 프로젝트 및 모델 준비

- 빈 Unity 프로젝트 생성
- 프로젝트명을 `RelicEscape`로 변경
- Kenney CC0 던전·캐릭터 FBX 모델 다운로드 및 임포트
- 라이선스와 8월 19~23일 구현 계획 정리
- 게임 기능은 아직 구현하지 않음

## 현재 상태

- Unity 버전: `6000.5.8f1`
- 저장된 게임 씬 없음(처음 열어서 MainScene부터 직접 생성)
- Kenney CC0 FBX 모델과 텍스처만 다운로드 및 임포트
- 게임용 C# 스크립트 없음
- 프리팹, 커스텀 머티리얼, Animator Controller 없음
- NavMesh, 인벤토리, 전투, 체력, UI 구현 없음

즉, 플레이어와 몬스터 모델을 직접 씬에 올려보는 단계부터 시작하면 됩니다.

## 에셋 위치

- `Assets/ThirdParty/KenneyMiniDungeon`
  - 던전 바닥·벽·문·상자·함정·아이템·인간·오크 모델
- `Assets/ThirdParty/KenneyBlockyCharacters`
  - 외형이 다른 캐릭터 FBX 모델 18개

각 폴더에 원본 `License.txt`와 미리보기 이미지가 포함되어 있습니다.

## 처음 열었을 때 확인할 것

1. Unity Hub에서 이 폴더를 프로젝트로 등록합니다.
2. Unity `6000.5.8f1`로 엽니다.
3. Console에 빨간 오류가 없는지 확인합니다.
4. 새 씬을 만든 뒤 원하는 이름으로 직접 저장합니다.
5. Project 창에서 FBX 하나를 선택해 `Model`, `Rig`, `Animation`, `Materials` 탭을 직접 확인합니다.
6. 실제 게임 구조는 `Docs/PLAN_TO_AUG_23.md` 순서로 직접 만듭니다.

## 원칙

- 하루 작업을 시작하기 전에 오늘의 완료 조건을 한 줄로 정합니다.
- 제가 제안하는 코드는 그대로 붙이지 말고, 먼저 구조와 역할을 설명한 다음 직접 작성합니다.
- 새 기능을 추가하기 전에 현재 기능을 Play Mode에서 확인합니다.
- 8월 23일까지는 완성도보다 요구 기능이 서로 연결되어 동작하는 것을 우선합니다.
