# SuperDuperObjective (ST-SuperObjective-KR)

**SuperDuperObjective**는 [ForgottenGlory/ST-SuperObjective](https://github.com/ForgottenGlory/ST-SuperObjective)를 포크하여 **전체 한글화**, **가독성 및 디자인 개선**, **실리태번 테마색 연동**, **팝업 UI 분리(메인 화면과 설정 화면 분리)**만 적용한 한국어 커스텀 버전입니다.

> **안내:** 원본 확장의 핵심 로직, 내부 LLM 프롬프트(영어 원문 유지), 기존 기능은 변경하지 않았습니다. 오직 UI 한글화 및 가독성·디자인(팝업 분리)만 개선했습니다.

---

## 설치 방법

1. **기존 확장 제거:** 기존 `Objective` 또는 `SuperObjective` 확장이 설치되어 있다면 먼저 실리태번 **확장 관리(Manage Extensions)**에서 삭제하세요. (동시 설치 시 충돌이 발생합니다.)
2. 실리태번 상단 **확장(Extensions)** → **확장 설치(Install extension)** 메뉴를 엽니다.
3. 아래 주소를 붙여넣고 설치합니다.
   ```text
   https://github.com/chatsi-svg/ST-SuperObjective-KR.git
   ```

---

## 사용 방법

1. **팝업 열기:**
   * 확장 목록에서 **SuperDuperObjective** 서랍을 열고 **`SuperDuperObjective 열기`** 버튼을 누르거나,
   * 채팅 입력창 왼쪽 **마법봉 메뉴(확장 메뉴) → `SuperDuperObjective 열기`**를 클릭합니다.
2. **목표 및 태스크 설정 (메인 화면):**
   * **최종 목표 / 시나리오** 입력란에 원하는 목표나 전개 틀을 적습니다.
   * **`태스크 자동 생성`**을 누르면 AI가 단계별 태스크를 자동으로 만들어 줍니다. (직접 추가·수정·드래그 순서 변경·하위 태스크 분기도 가능합니다.)
   * 하단에서 다음 AI 완료 체크까지 남은 메시지 수를 확인하거나 **`지금 완료 체크`** 버튼으로 즉시 판정할 수 있습니다.
3. **세부 설정 (상단 ⚙️ 아이콘):**
   * 팝업 오른쪽 위의 **톱니바퀴(⚙️) 아이콘**을 누르면 설정 화면으로 전환됩니다.
   * **기본 동작 설정:** 채팅 내 삽입 위치(Depth), 완료 체크 빈도, 태스크 주입 빈도, 프롬프트 역할(Role), 리롤(스와이프) 카운트 포함 여부
   * **컨텍스트 포함 설정:** 최근 완료된 태스크 / 예정된 태스크를 프롬프트에 함께 넣을지 여부 및 개수
   * **프롬프트·템플릿·데이터 관리:** 프롬프트 수정, 템플릿 저장/불러오기, JSON 내보내기/가져오기, 통계 보기
   * 설정이 끝나면 다시 **톱니바퀴(⚙️) 아이콘**을 눌러 메인 화면으로 돌아갈 수 있습니다.

---

## 라이선스

본 저장소는 원본 [ForgottenGlory/ST-SuperObjective](https://github.com/ForgottenGlory/ST-SuperObjective)의 **AGPL-3.0** 라이선스를 따릅니다.
