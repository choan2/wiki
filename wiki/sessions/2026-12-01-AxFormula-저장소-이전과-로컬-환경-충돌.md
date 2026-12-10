---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [git, remote, docker, subnet, branch, history, secrets]
sources: []
status: stable
---

## 무엇을·왜

AxFormula는 처음에 별도 폴더·저장소에서 시작해 eventopen 저장소의 `axformula2027` 브랜치를 거쳐, 12-08~09에 이 저장소(`E:\GIT_NEX\axformula2027`, 원격 `B2bsummit`)에서 독립 개발하는 것으로 정리됐다. 이전 이력 일부는 git에 없고 Claude 세션 기록에만 남아 있어, 그 내용을 추려 둔다.

## 알아낸 것

- **세션 기록 위치.** 이 프로젝트의 11/30~12/08 세션은 `D:\Claude\projects\e--GIT-NEX-axformula2027\*.jsonl`(소문자 `e`)에, 12/08 이후는 `…\E--GIT-NEX-axformula2027\`(대문자)에 있다. 폴더 이동 뒤에는 같은 프로젝트가 두 폴더로 갈라진다. 11월 `e--GIT-NEX-eventopen`·`e--SVN-221-www-eventopen-co-kr`의 세션은 확인한 범위(첫 메시지·제목 기준)에서 AxFormula와 무관했다(다른 행사 작업). 저장소가 옮겨져도 이전 결정 이력을 찾으려면 세션 기록을 `grep`한다.
- **원격 주소만 바꿔도 push는 옛 저장소로 갈 수 있다.** `git remote set-url origin <새주소>`와 함께 `git config --unset remote.origin.pushurl`을 해야 한다(`pushurl`이 따로 설정돼 있었다). `git push -u origin main:<새브랜치>`의 `-u`가 없으면 로컬 `main`은 새 저장소에 없는 `origin/main`을 계속 가리켜 `pull`·`status`가 어긋난다. 푸시 전 로컬 커밋은 원격 주소를 바꿔도 그대로 남고, 새 원격에 처음 push할 때 전체 이력이 올라간다.
- **주소와 브랜치명을 받은 것을 실행 요청으로 읽고 바로 push했다.** 사용자는 "커밋 상태 그대로, 푸시는 아직"이었다. 원격 브랜치를 지워 되돌렸다(`git push origin --delete <브랜치>` + `git branch --unset-upstream`). 다만 GitHub 쪽에 남을 수 있는 기록(푸시 이벤트, 캐시된 커밋)은 로컬에서 확인할 수 없다. 주소·값을 전달받은 것만으로는 push하지 않는다.
- **같은 저장소 안에 무관한 이력의 브랜치를 둘 수 있다.** 공통 커밋이 없어도 된다. 로컬끼리는 `git fetch <다른 폴더 경로> <브랜치>:<새 브랜치>`로 원격 없이 옮길 수 있다. 하지만 사본이므로 한쪽에서 더 커밋하면 자동 반영되지 않고 어느 폴더가 진짜인지 헷갈린다 — 옮긴 뒤 새 커밋이 어느 폴더에만 있는지 매번 확인해야 했다.
- **브랜치를 옮긴 뒤 작업 트리가 다른 프로젝트 내용이면 브랜치 버전 파일이 미커밋 변경으로 남은 것이다.** `axformula2027` 브랜치에서 `main`으로 돌아오자 `docker-compose.yml`·`CLAUDE.md`가 브랜치 버전 그대로 미커밋 변경으로 남았다(`git diff`로 브랜치 커밋과 차이 0을 확인). 작업 트리가 갑자기 다른 프로젝트 내용이면 `reflog`의 마지막 checkout을 본다.
- **로컬 전용 설정은 추적하지 않는다.** 서브넷 충돌을 `docker-compose.yml`에서 고쳐 커밋했다가 사용자 판단으로 `git reset --hard`로 되돌리고, 추적하지 않는 로컬 전용 override 설정으로 이 PC에서만 쓰기로 했다(실서버 세팅과 로컬이 어긋날 때 소스가 섞이지 않게). 같은 PC에서 여러 프로젝트의 도커 네트워크가 서브넷 충돌을 낸 것이 발단이었고, 이 프로젝트는 지금 `172.30.0.0/16`을 쓴다.
- **`dev.md`처럼 협업자가 추적하게 한 파일은 그대로 둔다.** 평문 DB 비밀번호가 있어 보여도 실제값이 아닐 수 있고 의도한 것이 아니라 협업자가 올린 것이라, 추적 해제·치환을 다시 제안하지 않기로 했다.
- **시크릿 패턴 `grep`은 내용을 출력하면 값이 그대로 세션에 남는다.** `GRANT|IDENTIFIED BY` 같은 패턴으로 줄 내용을 출력해 `dev.md`의 DB 비밀번호가 노출됐다. 위치만 찾을 때는 `files_with_matches`나 `count` 모드를 쓴다. 키 파일은 `wc -l`·길이로만 확인하고 `grep -o`도 쓰지 않는다. 같은 일이 12-10에도 한 번 더 있었다([[2026-12-08-AxFormula-상용·TB-서버-세팅과-배포-함정]]).
- **문서(핸드오프·결정 기록)를 형상에서 빼는 방법**과 그 선택은 [[2026-11-30-AxFormula-히어로-three.js-로딩과-esbuild-번들-결정]]에 있다. `docs/`가 담당자 로컬 전용 별도 저장소라 이 저장소에는 없다.
- 팝업 → 모달 방향 전환: 처음에는 신청·조회·수정을 외부 업체에 맡기는 윈도우 팝업으로 전달본을 만들었다가(12-03), 12-07에 자체 모달 + API로 바꿨다. 팝업 호출 코드(`front/popup.js`)와 `handoff/popup/` 전달본은 그 이전 결정의 흔적이다.

## 후속 과제

- 이전 세션의 `docs/decisions.md`가 지금 이 PC의 저장소에는 보이지 않는다. 필요하면 세션 기록에서 결정 항목을 찾는다.
