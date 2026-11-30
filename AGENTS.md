# Grad-Link 2.0 협업 규칙

> AGENTS.md는 CLAUDE.md와 같은 내용이다. 고칠 때는 CLAUDE.md를 고치고 복사한다. 최종 수정: 2026-11-30

## 개요

프로젝트 내용을 몰라도 이 문서만 보고 이슈를 쓰고, PR을 올리고, 리뷰받고, 머지할 수 있게 하는 협업 절차다. 기획서나 명세서가 없어도 그대로 적용되고, 작업 기록은 나중에 발표·보고서 자료로 쓸 수 있게 남는다. 넘겨줘 해커톤의 "docs 원본 → 레포 사본" 구조를 가져오되, Backend에서 이미 잘 쓰고 있는 이슈·라벨·마일스톤 체계를 기준으로 삼는다.

| 전제 | 내용 |
| --- | --- |
| 팀 | 5역할: BE1 계정·인증, BE2 멘토·탐색, BE3 상담·채팅·배포, FE1 화면·UI, FE2 기능·연동 |
| 일정 | 1차 제출 2026-12-01, 최종 제출 2026-12-20 |
| AI 도구 | 대회 규정상 제한 없음. 숨기지 않고 강점으로 보여 준다 |
| 심사 | 발표 슬라이드·시연·보고서. 여러 학과가 참가하는 대회라 심사위원이 레포를 직접 보지 않는다 |
| GitHub | org Free 플랜 + private 레포라 브랜치 보호를 켤 수 없다. 규칙과 경고 검사로 지킨다 |

이 문서가 확정되면 docs 레포의 `CLAUDE.md`로 옮기고, 각 코드 레포에 사본을 둔다.

## 레포 구성과 규칙 원본

규칙 원본은 docs 레포 하나에만 두고, 코드 레포에는 사본을 둔다. 사람과 AI 도구(Claude Code는 `CLAUDE.md`, Codex는 `AGENTS.md`를 읽음)가 같은 규칙으로 일하게 하기 위해서다.

| 레포 | 두는 것 |
| --- | --- |
| docs | 규칙 원본 `CLAUDE.md`·`AGENTS.md`, 의사결정 기록 `결정/`, 협업 리포트 `협업_리포트/`, 기획 문서(있을 때) |
| Backend | 규칙 사본 + 이 레포의 실행·검사 명령, `.github/`(이슈 양식, PR 양식, CI) |
| frontend | Backend와 같음 |

- 규칙을 바꾸려면 docs의 `CLAUDE.md`를 PR로 고친다(리뷰 필수). 머지되면 같은 날 두 코드 레포의 사본도 PR로 맞춘다.
- 코드 레포 사본 맨 위에 원본 링크와 "어긋나면 원본이 이긴다"를 적는다.
- `AGENTS.md`는 `CLAUDE.md`와 같은 내용이다. 고칠 때는 `CLAUDE.md`를 고치고 복사한다.
- 이슈·PR 양식은 각 코드 레포의 `.github/`에 둔다. org 공용 `.github` 레포는 public일 때만 다른 레포에 적용되기 때문이다.

## 작업 흐름 한눈에

모든 작업은 이슈 하나에서 시작해 PR 하나로 끝난다. 새로 들어온 사람도 이 7단계만 따르면 된다.

1. **이슈 만들기**: 양식을 골라 무엇을·왜·해결 방법·완료 조건을 쓰고, 라벨·담당자·마일스톤을 단다. 보드의 "할 일" 칸에 들어간다.
2. **브랜치 만들기**: 최신 `main`에서 `<종류>/<이슈번호>-<짧은-설명>`으로 만든다. 이슈를 "진행 중"으로 옮긴다.
3. **커밋하기**: `<type>: 제목` 형식으로 작게 자주 커밋한다.
4. **PR 올리기**: `main`을 대상으로 PR 양식에 어떤 문제를 어떻게 해결했는지 채우고, 본문에 `Closes #이슈번호`를 적는다.
5. **검사 통과**: CI와 PR 규칙 검사가 자동으로 돈다. ❌가 나오면 고쳐서 새 커밋을 올린다.
6. **리뷰**: 리뷰 필수 PR이면 리뷰어 1명의 Approve를 받는다.
7. **머지**: Squash and merge로 합치고 브랜치를 지운다. 이슈는 자동으로 닫히고 보드에서 "완료"로 간다.

어느 단계에서든 막히면 이슈에 `상태: 막힘` 라벨을 달고, 무엇을 기다리는지 댓글로 남기고, 기다리는 이슈를 링크한다.

## 이슈 작성법

이슈는 다른 사람이 이슈만 읽고도 시작하고, 끝났는지 확인할 수 있게 쓴다. 그래서 **해결 방법**과 **완료 조건**은 모든 양식의 필수 칸이고, 비어 있으면 GitHub이 등록을 막는다. 해결 방법을 아직 모르면 "조사 필요"라고 쓰고 무엇을 조사할지 적는다.

**양식 4종** (New issue를 누르면 고를 수 있고, 종류 라벨이 자동으로 붙는다)

| 양식 | 쓸 때 | 필수 칸 |
| --- | --- | --- |
| 작업 | 기능 추가, 정리, 문서, 배포 등 할 일 | 무엇을 · 왜 · **해결 방법** · 완료 조건 |
| 버그 | 예상과 다르게 동작할 때 | 재현 순서 · 예상 동작 · 실제 동작 · **원인 추정과 해결 방법** · 완료 조건 |
| 다른 영역에 요청 | 프론트↔백엔드처럼 내가 못 고치는 것이 필요할 때 | 무엇이 · 왜 · 주고받는 모양(요청·응답 예시) · **해결 방법(구현 순서)** · 완료 조건 |
| 결정 필요 | 팀이 골라야 하는 것이 생겼을 때 | 배경 · 선택지 · **제안하는 결정과 결정 후 할 일** · 정할 사람과 기한 |

**해결 방법에 쓸 것**: 작업 순서(1, 2, 3…), 고칠 파일·화면·API, 바뀌는 데이터나 상태, 확인 방법. 다른 사람이 이슈를 가져가도 그대로 따라 할 수 있는 수준으로 쓴다. 작업하다가 방법이 바뀌면 이슈 본문을 고치고 댓글로 이유를 남긴다.

**제목**: 마일스톤에 속하면 `[마일스톤-순번] 할 일 한 줄`로 쓴다. 예: `[3-2] 상담 목록 화면 API 연결`

**달아야 할 것** (이슈를 만든 사람이 단다)

| 항목 | 규칙 |
| --- | --- |
| `종류:` 라벨 | 1개 필수. 기능 구현, 버그, 보안 수정, 기존 코드 정리, 프론트 연동, 배포·검증, 정책 결정, 문서 |
| `우선:` 라벨 | 1개 필수. P0 긴급, P1 필수, P2 선택 |
| `담당:` 라벨 | 1개 이상. BE1, BE2, BE3, FE1, FE2, 전원 |
| Assignee | 실제로 할 사람 1명. 모르면 비워 두고 협업 담당이 배정한다 |
| 마일스톤 | 언제까지 끝낼지. 없으면 다음 주간 점검에서 정한다 |
| `상태:` 라벨 | 필요할 때만. 막힘, 질문 있음, 도움 필요, 중복, 진행 안 함 |

**크기**: 한 이슈는 1~2일 안에 PR 하나로 끝나는 크기로 자른다. 더 크면 쪼개고, 상위 이슈에 하위 이슈 체크리스트를 둔다.

**결정이 나면**: 결정 이슈에 결론을 댓글로 남기고 닫는다. 다른 작업에 영향을 주는 결정이면 docs의 `결정/`에 한 장으로 옮긴다(부록 양식).

## 브랜치·커밋·PR 올리는 법

브랜치는 `main` 하나에서 갈라져 PR로 `main`에 돌아온다. `develop`과 개인 이름 브랜치는 쓰지 않는다. `main`에 직접 푸시하지 않는다.

**브랜치 이름**: `<종류>/<이슈번호>-<짧은-설명>`. 종류는 `feature` `fix` `docs` `chore` `refactor` `test` 중 하나다.

```bash
git switch main && git pull
git switch -c feature/61-public-board
```

**커밋**: `<type>: 제목`. type은 `feat` `fix` `refactor` `docs` `test` `chore` `perf` `style` 중 하나이고, 제목 언어는 자유다. 한 커밋에는 한 가지 변경만 담는다. 본문은 선택이며, 쓰면 무엇을·왜를 적는다.

**PR 올리기**

```bash
git push -u origin feature/61-public-board
gh pr create --base main   # 또는 GitHub 화면의 Compare & pull request
```

- PR 제목도 `<type>: 제목`으로 쓴다. Squash 머지를 하면 이 제목이 `main`의 커밋 메시지가 된다.
- 본문은 PR 양식을 채운다: 어떤 문제였나(이슈를 읽지 않아도 이해되게), 어떻게 해결했나(핵심 변경과 그렇게 한 이유, 이슈의 해결 방법과 달라진 점), 어떻게 확인했나, `Closes #이슈번호`, 체크리스트.
- 작업 중에 보여 주고 싶으면 Draft PR로 올리고, 다 되면 Ready for review로 바꾼다.
- AI 도구가 코드의 상당 부분을 썼으면 `ai-assisted` 라벨을 단다. 커밋에는 AI 흔적을 남기지 않는다.
- PR을 올린 뒤 `main`이 바뀌었으면 `git merge origin/main`으로 반영한다. 이미 올린 커밋은 강제 푸시로 덮지 않는다.
- 리뷰 지적은 새 커밋으로 고치고, 고친 뒤 해당 댓글에 답한다.

## 리뷰·머지 기준과 자동 검사

기능 추가와 규칙 변경만 리뷰를 받고, 나머지는 검사가 통과하면 작성자가 바로 머지한다. 머지는 리뷰어가 아니라 PR을 올린 사람이 한다(리뷰 필수 PR도 Approve를 받은 뒤 작성자가 머지). org 멤버 4명은 세 레포 모두 admin 권한이라 자기 PR을 머지할 수 있다.

| PR | 머지 조건 | 머지하는 사람 |
| --- | --- | --- |
| 제목이 `feat:` | 검사 ✅ + 리뷰 1명 Approve | 작성자 |
| 규칙 파일(`CLAUDE.md`, `AGENTS.md`, `.github/`) 변경 | 검사 ✅ + 리뷰 1명 Approve | 작성자 |
| 그 밖의 모든 PR | 검사 ✅ | 작성자(기다리지 않음) |

- **리뷰 요청**: PR 오른쪽 Reviewers에서 1명을 지정한다. 같은 영역 사람을 우선하되, 누구든 된다.
- **리뷰 응답**: 리뷰어는 24시간 안에 Approve, Request changes, 댓글 중 하나로 답한다. 24시간이 지나면 다른 사람에게 요청해도 된다.
- **리뷰에서 보는 것**: 이슈의 해결 방법대로 했나(다르게 했다면 PR에 이유가 있나), 완료 조건을 채웠나, PR에 적힌 확인 방법대로 동작하나, 이슈 범위 밖의 변경이 섞이지 않았나. 코드 스타일은 검사 도구에 맡긴다.
- **머지 방식**: Squash and merge만 쓴다. 머지하면 브랜치는 자동으로 삭제된다(레포 설정).

**자동 검사**: org가 Free 플랜이라 머지를 막지는 못하고 ❌로 알린다. **❌가 하나라도 있는 PR은 머지하지 않는다.**

| 검사 | 레포 | 확인 내용 |
| --- | --- | --- |
| CI | Backend | 기존 `ci.yml`·`acceptance.yml`(빌드, 테스트, API 계약) |
| CI | frontend | `npm ci`, `npm run typecheck`, `npm run build` (새로 추가) |
| PR 규칙 검사 | 두 레포 | 제목 `<type>:` 형식, 본문의 `Closes #`, `feat`·규칙 파일 PR의 Approve 여부, 본문의 "어떤 문제였나요"·"어떻게 해결했나요" 칸(각 10자 이상) (부록 A) |
| 보드 자동 이동 | 두 레포 | 이슈가 생기면 "할 일", PR이 머지되면 "완료" (Projects 기본 워크플로) |

## 댓글 규칙

댓글은 받는 사람이 무엇을 해야 하는지 바로 알 수 있게, 앞에 종류를 붙여 쓴다. 채팅에서 정한 것도 해당 이슈나 PR에 댓글로 옮겨야 기록에 남는다.

### PR·리뷰 댓글

| 접두어 | 뜻 | 작성자가 할 일 |
| --- | --- | --- |
| `[필수]` | 고치지 않으면 머지할 수 없음(버그, 보안, 완료 조건 미충족) | 고치고 답한다 |
| `[제안]` | 더 나은 방법이 있음 | 반영하거나, 안 하는 이유를 한 줄로 답한다 |
| `[질문]` | 이해가 안 되는 부분 | 답하고, 필요하면 PR 본문이나 코드에 반영한다 |

- 리뷰어는 해당 줄에 달고, **문제 · 이유 · 바꾸면 좋을 모양**을 함께 쓴다. 예: `[필수] 종료된 상담도 저장돼요. 화면만 막으면 API로 우회돼서, 저장 전에 상태를 확인해 주세요.`
- Request changes는 `[필수]`가 있을 때만 쓴다. `[제안]`·`[질문]`만 있으면 Approve나 Comment로 남긴다.
- 작성자는 고쳤으면 `반영: <커밋 해시>`, 안 고치면 `미반영: <이유>`로 답한다.
- Resolve conversation은 `[필수]`는 리뷰어가 확인 후 누르고, `[제안]`·`[질문]`은 답을 단 작성자가 눌러도 된다. **`[필수]` 대화가 남아 있으면 머지하지 않는다.**
- 댓글이 3번 넘게 오가면 새 이슈(필요하면 결정 이슈)로 옮기고 링크를 남긴다.
- 코드와 결과에 대해 쓰고, 사람에 대해 쓰지 않는다.

### 이슈 댓글

| 언제 | 형식 |
| --- | --- |
| 작업을 시작할 때 | `시작: <브랜치 이름>` |
| 하루 넘게 걸릴 때(하루 1번) | `진행: 한 것 / 남은 것 / 막힌 것` |
| 막혔을 때 | `막힘: 무엇을 기다리는지 + #이슈 또는 @담당자` + `상태: 막힘` 라벨 |
| 물어볼 게 있을 때 | `질문: @받을 사람 + 내용` + `상태: 질문 있음` 라벨 |
| 해결 방법이 바뀔 때 | `방법 변경: 이유` + 본문의 해결 방법 수정 |
| 결정이 났을 때 | `결정: 결론 / 이유 / 다음 할 일` 후 닫기 |
| PR 없이 닫을 때 | `닫음: 이유` (중복이면 `중복: #원본이슈`) |

- 멘션(@)을 받은 사람은 24시간 안에 답한다. 바로 못 하면 `확인, <언제>까지 답할게요`라고만 남겨도 된다.
- 답이 오면 질문한 사람이 `상태:` 라벨을 떼고, 답에 따라 본문을 고친다.
- 코드에 관한 이야기는 PR에, 할 일·방향에 관한 이야기는 이슈에 쓴다.

## 관리: 보드·정기 점검·기록

협업 담당 1명이 주 2회 점검하고, 나머지는 보드와 검사가 알아서 굴러가게 한다.

**Projects 보드**: org에 보드 하나를 만들고 두 레포의 이슈·PR을 모두 담는다. 칸은 할 일 → 진행 중 → 리뷰 → 완료 4개다. "진행 중"과 "리뷰"는 본인이 옮기고, "할 일"과 "완료"는 자동으로 옮겨진다.

**정기 점검** (협업 담당, 월·목 15분)

- [ ] 담당자·라벨·마일스톤이 빠진 이슈를 채우고, 해결 방법이 "조사 필요"로 남은 이슈는 작성자에게 보강을 요청한다
- [ ] `상태: 막힘` 이슈를 확인하고, 풀어 줄 사람을 붙인다
- [ ] 3일 넘게 "진행 중"에 멈춘 이슈를 담당자에게 묻는다
- [ ] 리뷰 요청이 24시간 넘게 응답 없는 PR을 알린다
- [ ] 마감이 지난 마일스톤의 남은 이슈를 다음 마일스톤으로 옮기고 사유를 댓글로 남긴다

점검표는 매번 복사해서 쓰고, 결과는 팀 채팅에 한 줄로 공유한다.

**역할과 리뷰 짝** (현재 Backend 이슈 담당 기준)

| 역할 | 담당 | 리뷰 짝 |
| --- | --- | --- |
| BE1 계정·인증 | Bacassss | BE 중 1명 |
| BE2 멘토·탐색 | heedongg | BE 중 1명 |
| BE3 상담·채팅·배포 | kjinhub | BE 중 1명 |
| FE1 화면·UI | 정하는 중 | FE2 |
| FE2 기능·연동 | 정하는 중 | FE1 |
| 협업 담당(점검·기록) | 정하는 중 | - |

역할은 주로 맡는 일이지 경계가 아니다. 누구나 어느 레포든 이슈를 가져가 작업할 수 있다.

**기록 남기기**: 마일스톤이 끝날 때마다 협업 담당이 docs의 `협업_리포트/`에 한 장을 남긴다. 내용은 닫은 이슈 수, 머지된 PR 수, 리뷰 수, `ai-assisted` 비율, 주요 결정 링크다(집계 명령은 부록 F). 최종 제출 전에는 이 리포트들을 발표 슬라이드 1~2장과 보고서 한 섹션(일정 타임라인, 숫자 요약, AI 협업 구조도, 의사결정 사례)으로 옮긴다.

## 부록: 그대로 복사해 쓰는 파일

아래 파일을 각 레포의 표시된 경로에 넣으면 위 규칙이 그대로 동작한다.

### A. PR 규칙 검사 — `.github/workflows/pr-rules.yml` (Backend, frontend, docs)

```yaml
name: PR 규칙 검사
on:
  pull_request:
    types: [opened, edited, synchronize, reopened, ready_for_review]
  pull_request_review:
    types: [submitted, dismissed]
permissions:
  contents: read
  pull-requests: read
jobs:
  rules:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            const pr = context.payload.pull_request;
            const q = { owner: context.repo.owner, repo: context.repo.repo, pull_number: pr.number };
            const body = (pr.body || '').replace(/<!--[\s\S]*?-->/g, '');
            const errors = [];
            const m = pr.title.match(/^(feat|fix|refactor|docs|test|chore|perf|style)(\(.+\))?: .+/);
            if (!m) errors.push('제목이 "<type>: 제목" 형식이 아닙니다.');
            if (!/(close[sd]?|fix(e[sd])?|resolve[sd]?) #\d+/i.test(body)) errors.push('본문에 "Closes #이슈번호"가 없습니다.');
            const section = name => { const i = body.indexOf('## ' + name); if (i < 0) return ''; const rest = body.slice(i).split('\n').slice(1).join('\n'); return rest.split(/\n## /)[0].trim(); };
            for (const name of ['어떤 문제였나요', '어떻게 해결했나요']) if (section(name).length < 10) errors.push(`"${name}" 칸을 10자 이상 채워 주세요.`);
            const files = await github.paginate(github.rest.pulls.listFiles, q);
            const ruleFile = files.some(f => /^(CLAUDE\.md|AGENTS\.md|\.github\/)/.test(f.filename));
            if ((m && m[1] === 'feat') || ruleFile) {
              const reviews = await github.paginate(github.rest.pulls.listReviews, q);
              const last = {};
              for (const r of reviews) if (r.user.login !== pr.user.login && r.state !== 'COMMENTED') last[r.user.login] = r.state;
              if (!Object.values(last).includes('APPROVED')) errors.push('feat 또는 규칙 파일 PR은 리뷰 1명의 Approve가 필요합니다.');
            }
            if (errors.length) core.setFailed(errors.join('\n'));
```

### B. frontend CI — `.github/workflows/ci.yml` (frontend)

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: react-app
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: react-app/package-lock.json
      - run: npm ci
      - run: npm run typecheck
      - run: npm run build
```

### C. PR 양식 — `.github/pull_request_template.md` (세 레포)

```markdown
## 어떤 문제였나요
<!-- 이슈를 읽지 않아도 이해되게: 무엇이 안 됐거나 필요했고, 누가 어떤 상황에서 불편했나요? -->

## 어떻게 해결했나요
<!-- 핵심 변경(파일·화면·API)과 그렇게 한 이유. 이슈의 해결 방법과 달라진 점이 있으면 이유와 함께 -->

## 어떻게 확인했나요
<!-- 실행한 명령, 테스트, 확인한 화면. 화면 변경이면 스크린샷 -->
- 

## 관련 이슈
Closes #

## 체크리스트
- [ ] 제목이 `<type>: 제목` 형식이다
- [ ] 로컬 검사를 통과했다
- [ ] 이슈의 완료 조건을 모두 채웠다
- [ ] (feat·규칙 파일) 리뷰어를 지정했다
- [ ] AI가 상당 부분을 썼다면 `ai-assisted` 라벨을 달았다
```

예시: "어떤 문제였나요 — 멘토가 종료된 상담 채팅방에 계속 메시지를 보낼 수 있었다." / "어떻게 해결했나요 — 메시지 저장 전에 상담 상태를 확인해, 종료 상태면 409를 돌려주도록 했다. 화면만 막으면 API로 우회할 수 있어서 서버에서 막았다."

### D. 이슈 폼 — `.github/ISSUE_TEMPLATE/` (두 코드 레포)

마크다운 양식 대신 이슈 폼(YAML)을 쓴다. `required: true`인 칸이 비어 있으면 GitHub 화면에서 등록이 막힌다. `config.yml`로 빈 이슈를 막아 반드시 폼을 고르게 한다. `gh issue create`처럼 CLI로 만들면 폼이 적용되지 않으므로, 이슈는 웹에서 만든다.

`config.yml`

```yaml
blank_issues_enabled: false
```

`1-task.yml` (나머지 3종도 같은 모양으로 만든다)

```yaml
name: 작업
description: 기능 추가, 정리, 문서, 배포 등 할 일
title: "[M-n] "
labels: ["종류: 기능 구현"]
body:
  - type: textarea
    id: what
    attributes:
      label: 무엇을
      description: 이 이슈가 끝나면 무엇이 달라지나요?
    validations:
      required: true
  - type: textarea
    id: why
    attributes:
      label: 왜
      description: 이 작업이 없으면 누가 어떻게 불편한가요?
    validations:
      required: true
  - type: textarea
    id: how
    attributes:
      label: 해결 방법
      description: 다른 사람이 이슈만 보고 따라 할 수 있게 순서대로 적어요. 고칠 파일·화면·API, 바뀌는 데이터, 확인 방법. 모르면 "조사 필요"와 조사할 것을 적어요.
      placeholder: |
        1. 
        2. 
        3. 
    validations:
      required: true
  - type: textarea
    id: done
    attributes:
      label: 완료 조건
      description: 누가 확인해도 끝났다고 판단할 수 있는 체크리스트
      placeholder: "- [ ] 로그인한 학생이 목록에서 자기 글을 볼 수 있다"
    validations:
      required: true
  - type: textarea
    id: ref
    attributes:
      label: 참고
```

| 파일 | 자동 라벨 | 필수 칸 |
| --- | --- | --- |
| `1-task.yml` | 종류: 기능 구현 | 무엇을, 왜, 해결 방법, 완료 조건 |
| `2-bug.yml` | 종류: 버그 | 재현 순서, 예상 동작, 실제 동작, 원인 추정과 해결 방법, 완료 조건 |
| `3-request.yml` | 종류: 프론트 연동 | 무엇이, 왜, 주고받는 모양, 해결 방법(구현 순서), 완료 조건 |
| `4-decision.yml` | 종류: 정책 결정 | 배경, 선택지, 제안하는 결정과 결정 후 할 일, 정할 사람과 기한 |

### E. 결정 기록 양식 — `결정/001-제목.md` (docs)

```markdown
# 001. 제목
- 날짜:
- 정한 사람:
- 관련 이슈: #

## 배경
## 선택지
## 결정
## 결과·영향
```

### F. 협업 지표 집계 명령 (협업 리포트용)

```bash
R=SapphireClubCompetition/Backend    # frontend도 같은 방식
FROM=2026-12-01; TO=2026-12-13       # 마일스톤 기간

gh issue list -R $R --state closed --search "closed:$FROM..$TO" --limit 500 --json number --jq length
gh pr list -R $R --state merged --search "merged:$FROM..$TO" --limit 500 --json labels,reviews \
  --jq '{merged: length, reviewed: (map(select((.reviews|length) > 0))|length), ai_assisted: (map(select(any(.labels[]; .name == "ai-assisted")))|length)}'
```

## 적용 체크리스트

아래를 한 번만 해 두면, 그 뒤로는 위 절차가 보드와 검사로 굴러간다.

**브랜치 정리**

- [ ] Backend: `develop`을 `main`으로 PR 통합 → 기본 브랜치를 `main`으로 변경 → `develop` 삭제, CI 트리거에서 `develop` 제거
- [ ] frontend: `jsy`를 `main`으로 PR 통합 → PR #2의 대상을 `main`으로 변경 → 개인 브랜치 정리

**파일 추가**

- [ ] docs: 이 문서를 `CLAUDE.md`로 옮기고 `AGENTS.md`로 복사, `결정/`·`협업_리포트/` 폴더 만들기
- [ ] Backend·frontend: `CLAUDE.md`·`AGENTS.md` 사본, 부록 A(PR 규칙 검사), C(PR 양식), D(이슈 양식 4종)
- [ ] frontend: 부록 B(CI)
- [ ] docs: 부록 A, C

**GitHub 설정**

- [ ] 세 레포 머지 방식을 Squash만 허용하고 머지 후 브랜치 자동 삭제: `gh repo edit <레포> --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge`
- [ ] frontend에 Backend 라벨 복사: `gh label clone SapphireClubCompetition/Backend -R SapphireClubCompetition/frontend`
- [ ] 두 코드 레포에 `ai-assisted` 라벨 만들기
- [ ] org Projects 보드를 만들고(할 일 / 진행 중 / 리뷰 / 완료) 두 레포를 연결, 기본 워크플로(추가 → 할 일, 닫힘·머지 → 완료) 켜기
- [ ] 마일스톤 마감일을 1차 12/01, 최종 12/20 기준으로 다시 잡고 frontend에도 같은 마일스톤 만들기

**사람**

- [ ] FE1·FE2·협업 담당 정하기
- [ ] frontend에 커밋한 Sung Yong을 org에 초대하기(지금은 담당·리뷰어로 지정할 수 없음)
- [ ] 고정 이슈 "여기서 시작"(#39)에 이 문서 링크를 넣고 팀 채팅에 공지하기
