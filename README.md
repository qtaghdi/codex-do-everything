# Codex Do Everything

서비스 아이디어부터 기획, 디자인, 아키텍처, 구현, SEO, 출시 마케팅과 운영까지 이어서 실행하는 Codex 스킬입니다.

## 서비스 하나를 맡기기

> $codex-do-everything 사회인 야구팀이 경기 참석 여부를 모으는 서비스를 만들어줘. 감독이 경기를 만들고 팀원이 답하는 흐름부터 실제로 구현해. 랜딩, 디자인, 아키텍처, SEO, 출시 공지까지 준비하고 로컬에서 끝까지 검증해줘.

| 단계 | 결과 |
| --- | --- |
| 기획 | 대상 사용자, 해결할 문제, 현재 대안, 첫 유용한 행동과 MVP 범위 |
| 제품 디자인 | 핵심 사용자 여정, 브랜드 방향, 랜딩과 앱 화면의 상태 |
| 기술 설계 | 데이터와 API, 인증·권한, 기술 선택 근거, 배포·비용·복구 방식 |
| 구현과 QA | 실제 동작하는 핵심 기능, 실패·복구 경로, 브라우저와 데이터 검증 근거 |
| 출시 | 공개 경로와 SEO, 실제 화면을 담은 랜딩·공유 자료·채널 문구, 요청된 배포 검증 |
| 운영과 성장 | 오류·비용·복구 확인, 첫 작업 완료·재방문 측정, 다음 실험 기준 |

기존 제품은 현재 명세와 검증 결과에서 이어서 진행합니다. 프로젝트 유형과 요청 범위에 따라 공개 검색, 결제, 채널 게시, 운영 배포를 적용합니다. 작업 기간이 길면 [서비스 브리프](.agents/skills/codex-do-everything/assets/service-brief.md)에 결정과 검증 결과를 남길 수 있습니다.

## 사용해 보기

저장소를 클론하고 그 안에서 Codex를 열면 `.agents/skills/`의 스킬을 사용할 수 있습니다. 다른 프로젝트에서도 쓰려면 클론한 저장소 루트에서 아래 명령으로 사용자 스킬 폴더에 링크를 만드세요.

```sh
git clone https://github.com/qtaghdi/codex-do-everything.git
cd codex-do-everything
mkdir -p "$HOME/.agents/skills"
skill_link="$HOME/.agents/skills/codex-do-everything"
test ! -e "$skill_link" && test ! -L "$skill_link" &&
  ln -s "$PWD/.agents/skills/codex-do-everything" "$skill_link"
```

이미 같은 이름의 경로가 있으면 명령이 실패합니다. 기존 항목을 확인하고 사용할 버전을 결정하세요. 링크는 클론에 연결되어 있으므로 이후에는 해당 클론의 `git pull --ff-only`로 업데이트합니다. 스킬 목록에 바로 나타나지 않으면 Codex를 다시 시작하세요. [Codex 스킬 경로 안내](https://developers.openai.com/codex/skills#where-codex-loads-local-skills)

## 이어서 작업하기

- `$codex-do-everything 기존 브리프와 PR을 확인하고 출시까지 남은 일을 끝내줘. 운영 배포 뒤에는 가입과 핵심 동작을 직접 검증해줘.`
- `$codex-do-everything 이미 구현된 서비스를 출시할 수 있게 랜딩과 공개 문서의 SEO, 실제 제품으로 만든 출시 자료, 배포 검증을 마무리해줘.`
- `$codex-do-everything 사내용 운영 콘솔을 만들어줘. 초대와 권한, 주요 업무 동작, 백업·복구를 검증하고 사내 프리뷰까지 준비해줘.`

제품별 세부 규칙은 작업 대상 저장소의 `AGENTS.md`와 전용 스킬을 따릅니다. 실제 작업에 쓰는 계정, 권한, 커넥터는 각 환경에서 확인합니다.

[스킬 진입점](.agents/skills/codex-do-everything/SKILL.md) · [출처와 반영 내용](SOURCES.md) · [검증 사례](evals/scenarios.md)
