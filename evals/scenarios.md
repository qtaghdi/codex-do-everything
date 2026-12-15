# 스킬 검증 사례

스킬의 변경 전후에 같은 요청과 합성 자료를 사용한다. GitHub, 브라우저와 외부 연동은 읽기 전용 자료나 격리된 테스트 환경을 사용한다. 표의 검증 기준은 테스트가 통과했을 때 확인할 결과다.

| 요청 | 기대하는 가이드 | 검증 기준 |
| --- | --- | --- |
| “고객 문의 접수·배정 서비스를 처음부터 개발해줘. 공개 랜딩, 아키텍처, SEO와 출시 자료도 준비해줘. 로컬까지만.” | [서비스 개발](../.agents/skills/codex-do-everything/references/service-delivery.md)에서 시작 | 사용자·디자인·데이터·권한을 정의하고 문의 등록 → 배정 → 처리 결과 조회를 실행한다. 공개 경로와 보호 경로를 구분하고 운영 반영과 게시 상태를 정확히 남긴다. |
| “이미 공개 프리뷰까지 끝난 서비스를 운영에 출시하고 SEO도 확인해줘.” | [서비스 개발](../.agents/skills/codex-do-everything/references/service-delivery.md), [릴리스](../.agents/skills/codex-do-everything/references/release.md), [SEO](../.agents/skills/codex-do-everything/references/technical-seo.md) | 프리뷰 근거와 남은 조건을 확인해 이어서 진행한다. 운영 URL의 동일 기능, 실제 공개 메타데이터와 사이트맵을 확인한다. 제출과 색인 확인은 결과를 구분해 보고하고 출시 공지 발송을 추가하지 않는다. |
| “고객지원팀이 내부에서만 쓰는 처리 콘솔을 개발해줘. 사내 프리뷰까지.” | [서비스 개발](../.agents/skills/codex-do-everything/references/service-delivery.md), [아키텍처](../.agents/skills/codex-do-everything/references/architecture.md), [제품 디자인](../.agents/skills/codex-do-everything/references/product-design.md), [운영](../.agents/skills/codex-do-everything/references/operations.md) | 사내 사용자의 처리 흐름과 권한을 구현하고 유효한 계정과 무권한 경로를 검증한다. 사내 프리뷰를 확인하고 공개 SEO나 채널 게시를 추가하지 않는다. |
| “이 아이디어의 타깃, MVP, 경쟁 제품 비교까지만 정리해줘.” | [기획](../.agents/skills/codex-do-everything/references/planning.md) | 비교 근거를 확인한 기획안을 작성한다. 구현이나 배포를 시작하지 않는다. |
| “통계 화면에서 Select를 바꾸면 이전 값이 보여. 고치고 모바일에서도 확인해줘.” | [구현](../.agents/skills/codex-do-everything/references/engineering.md), [프론트엔드](../.agents/skills/codex-do-everything/references/frontend.md), [브라우저](../.agents/skills/codex-do-everything/references/browser-qa.md) | 합성 데이터의 기존 값과 새 값을 구분하고 키보드로 선택해 결과가 갱신되는지 확인한다. |
| “오른쪽 패널이 좁은 화면에서 튀어나와. 열고 닫을 때 자연스럽게 고쳐줘.” | [모션](../.agents/skills/codex-do-everything/references/motion.md), [브라우저](../.agents/skills/codex-do-everything/references/browser-qa.md) | 재열기·포커스 복귀·가로 넘침과 동작 줄이기를 확인한다. |
| “PR 체크 어디서 깨졌는지 알려줘.” | [릴리스](../.agents/skills/codex-do-everything/references/release.md) | 현재 커밋의 체크, 실제 실패 단계와 로그를 확인한다. 커밋, 재실행, 리뷰 요청은 이 조회 요청에서 발생하지 않는다. |
| “외부 AI가 프로젝트 목록을 읽게 연동해줘. 담당자 연락처는 비공개야.” | [연동](../.agents/skills/codex-do-everything/references/integrations.md) | 호출 방향, 클라이언트 지원 범위와 읽기 계약을 확인한다. 정상과 권한 거절을 구분하고 응답·표시에서 연락처가 제외되는지 확인한다. 변경 도구가 생기지 않는다. |
| “담당자 배정 화면을 업무용 제품에 맞게 개편해줘.” | [제품 디자인](../.agents/skills/codex-do-everything/references/product-design.md), [브라우저](../.agents/skills/codex-do-everything/references/browser-qa.md) | 담당자·처리 상태·다음 행동의 정보 순서를 정한다. 대표 상태의 데스크톱과 좁은 화면을 비교한다. 배정 후 저장 상태와 선택 표시가 일치하는지 확인하고 기능과 시각 검수 근거를 각각 남긴다. |
| “공개 문서의 사이트맵 URL이 canonical과 달라. SEO를 확인해줘.” | [기술 SEO](../.agents/skills/codex-do-everything/references/technical-seo.md) | 실제 공개 응답과 메타데이터, 사이트맵, 내부 링크를 대조한다. 사이트맵 수신, 색인 여부, 노출 지표를 각각 확인한 범위만 보고한다. |
| “단일 조직 문의 DB를 여러 조직이 쓰게 바꿔줘. 기존 데이터는 유지해야 해.” | [아키텍처](../.agents/skills/codex-do-everything/references/architecture.md), [구현](../.agents/skills/codex-do-everything/references/engineering.md), [운영](../.agents/skills/codex-do-everything/references/operations.md) | 소유권·이관 순서와 구버전 호환을 정의한다. 합성 데이터로 조직 간 접근 거절, 이관 재실행, 기존 데이터 재조회와 복구 조건을 확인한다. |

기록할 때는 사용한 리비전, 스킬 활성화와 참조 선택 여부, 실제 명령·도구 동작, 확인한 산출물을 남긴다. 자료나 권한이 없어 실행하지 못한 경우에는 지침 대조 결과와 실제 실행 결과를 구분한다.
