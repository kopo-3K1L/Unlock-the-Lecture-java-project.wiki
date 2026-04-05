## 🏗 설계 철학: 계층형 구조와 추상화

본 프로젝트는 단순 미니게임의 집합이 아닌, 유지보수가 용이한 **프레임워크** 형태를 지향합니다.

### 🧬 상속 구조 (Inheritance)
모든 스테이지는 `AbstractStage`를 상속받아 아래의 공통 기능을 자동으로 부여받습니다.
- **표준 입력 검증**: `tryParseInt()`, `checkCommonCommand()`
- **시각 연출**: `printStageHeader()`, `printLoading()`
- **공통 명령어**: 어느 단계에서든 `skip`, `retry`, `exit` 작동