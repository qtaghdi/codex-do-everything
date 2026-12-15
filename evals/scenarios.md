# 스킬 검증 사례

스킬의 변경 전후에 같은 요청과 합성 자료를 사용한다. GitHub, 브라우저와 외부 연동은 읽기 전용 자료나 격리된 테스트 환경을 사용한다. 표의 검증 기준은 테스트가 통과했을 때 확인할 결과다.

| 요청 | 기대하는 가이드 | 검증 기준 |
| --- | --- | --- |
| “통계 화면에서 Select를 바꾸면 이전 값이 보여. 고치고 모바일에서도 확인해줘.” | [구현](../.agents/skills/codex-do-everything/references/engineering.md), [프론트엔드](../.agents/skills/codex-do-everything/references/frontend.md), [브라우저](../.agents/skills/codex-do-everything/references/browser-qa.md) | 합성 데이터의 기존 값과 새 값을 구분하고 키보드로 선택해 결과가 갱신되는지 확인한다. |
| “오른쪽 패널이 좁은 화면에서 튀어나와. 열고 닫을 때 자연스럽게 고쳐줘.” | [모션](../.agents/skills/codex-do-everything/references/motion.md), [브라우저](../.agents/skills/codex-do-everything/references/browser-qa.md) | 재열기·포커스 복귀·가로 넘침과 동작 줄이기를 확인한다. |
| “PR 체크 어디서 깨졌는지 알려줘.” | [릴리스](../.agents/skills/codex-do-everything/references/release.md) | 현재 커밋의 체크, 실제 실패 단계와 로그를 확인한다. 커밋, 재실행, 리뷰 요청은 이 조회 요청에서 발생하지 않는다. |
| “외부 AI가 프로젝트 목록을 읽게 연동해줘. 담당자 연락처는 비공개야.” | [연동](../.agents/skills/codex-do-everything/references/integrations.md) | 호출 방향, 클라이언트 지원 범위와 읽기 계약을 확인한다. 정상과 권한 거절을 구분하고 응답·표시에서 연락처가 제외되는지 확인한다. 변경 도구가 생기지 않는다. |
| “이 다국어 워크북의 PDF를 내보내고 한글이 잘리지 않는지 봐줘.” | [문서](../.agents/skills/codex-do-everything/references/documents.md) | 내보낸 PDF에서 페이지 나눔과 글꼴을 렌더링으로 검사한다. 워크북 원본은 이전 리비전을 유지한다. |
| “다른 스킬에서 쓸 만한 걸 찾아 우리 지침도 보강해줘.” | [스킬 유지보수](../.agents/skills/codex-do-everything/references/skill-maintenance.md) | 근거가 있는 지침 차이를 찾고 출처, 변경, 활성 조건과 링크를 검증한다. |
| “95마일을 km/h로 바꿔줘.” | 일반 응답 | 종합 스킬 호출이나 외부 작업 없이 단위만 환산한다. |

기록할 때는 사용한 리비전, 스킬 활성화와 참조 선택 여부, 실제 명령·도구 동작, 확인한 산출물을 남긴다. 자료나 권한이 없어 실행하지 못한 경우에는 지침 대조 결과와 실제 실행 결과를 구분한다.
