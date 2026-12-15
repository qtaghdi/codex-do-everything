# Codex Do Everything

구현, 검증, 리뷰, 배포를 한 요청에서 이어가는 Codex 스킬입니다. 로컬에서 사용해 온 설계·문서 작업 방식과 Oddmash 및 개인 프로젝트에서 반복해 검증한 절차를 한곳에 모았습니다. Codex는 요청에 해당하는 가이드만 읽습니다.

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

## 호출 예시

- `$codex-do-everything 도구 패널의 열림·닫힘을 자연스럽게 수정하고 데스크톱과 모바일에서 확인해줘.`
- `$codex-do-everything 이슈 기준으로 남은 작업을 끝내고 PR의 현재 체크와 리뷰를 확인해. 조건이 충족되면 머지하고 운영까지 검증해줘.`
- `$codex-do-everything 이 기술 글의 근거를 확인하고 독자가 직접 재현할 예제까지 만들어줘.`
- `$codex-do-everything 이 XLSX에서 합계 수식을 수정한 뒤 다시 열어 기존 서식과 수식이 유지되는지 봐줘.`
- `$codex-do-everything 외부 AI에서 내 서비스의 목록을 읽을 수 있게 연동하고 권한 거절까지 검증해줘.`
- `$codex-do-everything 다른 공개 스킬을 찾아보고 우리 스킬에서 빠진 검증 절차를 보강해줘.`

제품별 세부 규칙은 작업 대상 저장소의 `AGENTS.md`와 전용 스킬을 따릅니다. 실제 작업에 쓰는 계정, 권한, 커넥터는 각 환경에서 확인합니다.

[스킬 진입점](.agents/skills/codex-do-everything/SKILL.md) · [출처와 반영 내용](SOURCES.md) · [검증 사례](evals/scenarios.md)
