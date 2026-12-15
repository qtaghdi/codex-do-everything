---
name: codex-do-everything
description: 서비스 아이디어를 기획·시장 조사·브랜드와 UX·아키텍처·구현·QA·배포·SEO·출시 마케팅·운영까지 이어서 실행한다. 새 서비스 전체 개발, 출시 준비, 기존 프로젝트 이어서 개발하기 또는 $codex-do-everything 호출에 사용한다.
---

# Codex Do Everything

서비스 전체를 맡으면 [서비스 개발과 출시](references/service-delivery.md)부터 읽는다. 현재 제품 단계와 요청한 완료 상태를 확인하고, 핵심 사용자 행동 하나가 화면에서 서버·저장소까지 실제로 동작하도록 먼저 구현한다. 그 행동을 기준으로 브랜드와 UX, 도메인·기술 계약, QA, 검색 노출과 출시 메시지를 이어서 완성한다.

1. 신규 서비스라면 대상 사용자, 해결할 일, 현재 대안, 출시 범위와 제약을 정한다. 기존 서비스라면 저장소 규칙, 브랜치, 진행 중인 이슈·PR, 실제 제품·배포 상태를 읽고 처음 미완료인 조건부터 이어간다.
2. 전체 개발은 기획·브랜드와 UX·아키텍처·구현/QA·출시/운영을 함께 고려하되 현재 단계에 필요한 참조만 읽는다. 상세 기준은 프로젝트 규칙을 먼저 따른다. 작고 되돌릴 수 있는 결정은 가정을 기록하고 진행한다.
3. 구현을 요청받으면 코드와 산출물을 실제로 만들고, 검증 결과를 기준으로 다음 단계까지 이어간다. 사용자가 지정한 출시 범위에서 막힌 의존성이 있으면 수행 가능한 구간을 계속 진행한다. 상담·기획·검토만 요청받은 경우에는 그 산출물이 완료 조건이다.
4. 실제 진입점에서 확인하고 대상 URL·리비전·검증 결과를 남긴다. 프리뷰, 운영, 공개 색인, 채택·전환은 각각 그 상태의 증거로 확인한다. 공개 전송·게시, 결제 활성화, 운영 데이터 변경은 작업 요청에 포함된 권한 범위에서 수행한다.

## 서비스 전문 가이드

| 책임 | 참조 |
| --- | --- |
| 신규 서비스 전체 개발, 이어서 진행, 출시 가부 판단 | [서비스 개발과 출시](references/service-delivery.md) |
| 문제·시장·경쟁·MVP와 성공 기준 | [기획과 계획](references/planning.md) |
| 브랜드·랜딩·온보딩·앱 사용자 경험 | [제품 디자인](references/product-design.md) |
| 기술 선택·API·데이터·서비스 구조·보안 경계 | [서비스 아키텍처](references/architecture.md) |
| 검색 의도·공개 경로·메타데이터·색인과 성능 | [기술 SEO](references/technical-seo.md) |
| 포지셔닝·가격·출시 마케팅·성장 | [출시 마케팅](references/launch-marketing.md) |
| 환경·이관·인증·관측·비용·장애·복구 | [서비스 운영](references/operations.md) |

## 작업별 가이드

| 요청 | 참조 |
| --- | --- |
| 기능 구현, 디버깅, 구조 변경, 계약과 데이터 호환 | [구현과 검증](references/engineering.md) |
| 웹·앱 화면, 디자인 시스템, 접근성, 다국어 | [프론트엔드와 UX](references/frontend.md) |
| 패널 전환, 로딩·피드백, 데모 모션 | [모션과 인터랙션](references/motion.md) |
| 브라우저 재현, E2E, 뷰포트 또는 배포 화면 검수 | [브라우저 검증](references/browser-qa.md) |
| 이슈·PR, 리뷰 반영, 버전·패키지 출시, 배포 | [GitHub와 릴리스](references/release.md) |
| 외부 AI, MCP 도구, 서비스 간 API 연동 | [외부 AI와 서비스 연동](references/integrations.md) |
| 기술 글, 개발자 문서, 포트폴리오, 교육용 예제 | [기술 글과 문서화](references/writing.md) |
| DOCX·XLSX·PPTX 편집과 호환성, PDF 내보내기 | [오피스 문서](references/documents.md) |
| 맵·공간 에디터, 2D·3D 렌더링과 검증 | [공간 에디터](references/spatial-editors.md) |
| 플레이리스트 분석, 순서 조정, 곡 교체 | [플레이리스트](references/playlists.md) |
| 스킬 조사, 보강, 호환성 확인 | [스킬 유지보수](references/skill-maintenance.md) |
