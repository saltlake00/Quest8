# Quest8 — GameLoop

Unreal Engine 5.5 C++ 과제. 레벨마다 `SpawnVolume`이 데이터 테이블 확률로 아이템(코인·힐·지뢰) 40개를 뿌리고, 코인을 다 모으거나 제한 시간(30초)이 끝나면 다음 레벨로 넘어간다. 3레벨을 마치면 게임 오버 메뉴가 뜬다.

- `ASpartaGameState`: 레벨 시작·종료, 타이머, HUD 갱신
- `USpartaGameInstance`: 레벨을 넘어가도 유지되는 총점·레벨 번호
- `ASpawnVolume`, `ABaseItem` 계열: 아이템 생성과 효과

## 실행

1. Unreal Engine 5.5와 Visual Studio 2022(C++ 게임 개발 워크로드)를 설치한다.
2. `GameLoop/GameLoop.uproject`를 우클릭 → **Generate Visual Studio project files**.
3. 생성된 `GameLoop.sln`을 열어 `Development Editor`로 빌드하거나, `.uproject`를 더블클릭해 빌드를 확인하고 에디터를 연다.
