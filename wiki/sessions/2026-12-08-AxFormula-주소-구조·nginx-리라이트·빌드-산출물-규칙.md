---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [nginx, php, git, gitattributes, build, esbuild, error-page, rename]
sources: []
status: stable
---

## 무엇을·왜

서비스 웹 주소를 eventopen과 같은 구조(`/axformula2027/main`)로 맞췄다가, 12-08에 폴더명을 `2027`로 바꿔 목표 주소를 `axformula.com/2027/main`으로 확정했다. 관리자 웹은 eventopen의 `adm/` 구조로 교체했다. 이 과정에서 걸린 것을 남긴다.

## 알아낸 것

- **확장자 없는 PHP 주소는 `try_files … @php_extless` + `rewrite ^/(.*)$ /$1.php last`로 처리한다.** `$uri.php`가 실제로 있을 때만 리라이트해야 없는 주소가 404다(무조건 `.php`를 붙이면 php-fpm이 "File not found." 평문을 낸다).
- **그 자리에서 `fastcgi_pass`를 직접 쓰면 안 된다.** location 매칭을 다시 거치지 않아 `/data` 이하 PHP 실행 금지 규칙이 우회된다(`/data/probe`가 실행됐다). 반드시 `rewrite … last`로 location을 다시 타게 한다.
- **`html/index.php`가 없으면 `/`는 403이다**(디렉터리 인덱스 금지). KT 캠페인 페이지가 iframe으로 도메인만 가리키면 이 403이 그대로 보인다 — 그래서 KT에는 도메인이 아니라 `…/2027/main`까지 주소를 줘야 한다(eventopen 쪽도 `/axformula2027/`이 403이었다).
- **폴더명을 `git mv`로 바꾸면 경로를 적어 둔 곳도 함께 바꿔야 한다.** `front/build.mjs`(`OUT`), `.githooks/pre-commit`, `.gitattributes`, 주석·문서. 특히 **`.gitattributes`의 `-text` 규칙 경로를 빠뜨리면** `core.autocrlf=true` 때문에 빌드할 때마다 산출물 전체가 변경으로 잡히고 pre-commit 훅이 커밋을 막는다. `git check-attr text`가 `unset`인지, 재빌드 후 `git status`가 비는지로 확인한다.
- **빌드 산출물(esbuild 결과)도 커밋한다.** 상용은 git으로, TB는 FTP로 결과물만 올리는 구조라 서버에 node가 필요 없게 하려는 것이다. pre-commit 훅이 산출물과 원본의 불일치를 막는다. 이 결정의 근거는 [[2026-11-30-AxFormula-히어로-three.js-로딩과-esbuild-번들-결정]]에 있다.
- **eventopen에서 퍼블리싱 완료본을 가져올 때** 이쪽 전용 수정이 없는 파일만 덮어쓴다. 덮어쓰기 전에 처음 가져온 기준 커밋과 바이트 동일한지 확인했다. `front/`·`.githooks/`·`handoff/`는 경로가 갈라졌으므로 `build.mjs`·`pre-commit`·`.gitattributes`·`handoff/`는 덮어쓰지 않는다. 가져온 퍼블리싱 완료본에서 「신청 내역 조회」 기능이 통째로 빠져 있었다(조회 API는 개발 범위가 아니다).
- **에러 페이지(404·50x)가 스타일 없이 뜬 원인은 nginx가 아니라 자산 경로였다.** `error_page`는 이미 걸려 있었고, 페이지가 참조하는 CSS·이미지가 `html/` 밑에 없었다(서비스 자산은 `html/2027/assets/`). 문서 루트의 에러 페이지가 연도 폴더에 의존하지 않도록 `/assets/css`·`/assets/img`·`/assets/fonts`로 두었다. 이 유형의 문제는 `error_page` 설정부터 의심하기 쉬우니 먼저 참조 파일이 실제로 있는지 본다.
- 폰트 CSS의 eot 폴백 경로에 확장자가 빠져 있었다(저장소에서 그 한 줄뿐). 화면은 안 깨지고(요즘 브라우저는 `.woff`를 쓴다) 쓸데없는 404 요청만 하나 생긴다.
- 관리자 쪽: eventopen의 `adm/inc/library.php`는 `isTb`/`isTb2`/`isPro` 규약이고 이 프로젝트는 `isDev`/`isTb`/`isProduct`다. 서비스 웹과 관리자의 `isTb()`가 어긋나면 서로 다른 환경으로 동작한다. 주석으로 남아 있던 다른 프로젝트 DB 접속정보는 지웠다.
- 템플릿에서 가져온 `adm_member`의 `fail_count`·`lock_date`·`pwd_change_date` 컬럼이 `dbTable.sql`에 없어, 로그인 성공 시점에 `Unknown column`으로 깨진다(eventopen 로컬도 같다). 계정관리 화면은 `level = 99`만 들어가는데 모든 계정이 `NULL`이다.
- 로컬 도커 세팅: `server_script`가 systemd로 돌면 `HOME`이 없어 composer가 조용히 실패한다. `dnf install firewalld`가 자동 enable돼 포트가 막힌다. MariaDB 13은 `./maria`가 비면 자동 초기화를 안 해 `mysql.db does not exist`로 죽는다. 초기화가 만드는 익명 계정(`''@'localhost'`)이 `'user'@'%'`보다 먼저 걸려 소켓 접속을 거부한다(키 파일·비번 문제로 착각하기 쉽다). `dbTable.sql` 가져올 때 클라이언트 charset이 없으면 한글이 이중 인코딩된다.
- 키를 코드에서 빼는 과정은 [[2026-12-09-AxFormula-관리자-보안-점검과-평문-로그-차단]]에 있다.
