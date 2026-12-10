---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [nginx, php-fpm, rocky, selinux, webhook, deploy, key-file, session]
sources: []
status: stable
---

## 무엇을·왜

KT AX FORMULA 2027 이벤트 사이트(PHP 8.3 + MariaDB)의 TB(`tb.axformula.com`)와 상용(`axformula.com`) 서버를 같은 저장소 clone으로 세팅했다. TB는 push 웹훅 자동 배포, 상용은 수동 `git pull --ff-only`로 정했다. 상용은 공개 시각(`$openAt`) 통제가 목적이라 자동 배포를 넣지 않았다.

## 결과

- 호스트 3개(주 도메인·www·관리자)·php-fpm 풀 2개·Let's Encrypt·DB까지 올렸다.
- 관리자 문자 인증 로그인이 막혀 있던 두 건(가비아 SMS 키, 세션 디렉터리 권한)을 고쳤다.
- 이 서버는 원래 다른 이벤트(eventopen) 이전용으로 만든 장비였다. 12-10에 `eventopen` 이름 흔적(알람·보안그룹 태그·풀)을 `axformula-*`로 바꾸거나 지웠다.

## 알아낸 것

- **환경 판정 줄의 오타는 조용히 fail-open 한다.** `isTb()`는 키 파일의 환경 구분 줄(10번째, 첨자 `[9]`)을 `== "isProduct"`로 비교한다. 오타(`isPro`, `isTB`)면 어느 분기에도 안 걸려 `else`(TB 값 + 로컬 업로드 경로)로 떨어지고 에러는 없다. **같은 오타를 두 번 겪었다**(TB `isTB`, 상용 `isPro`). 확인은 관리자 웹 `<title>`로 한다(상용 `…2027ADMIN`, TB `…2027 TBADMIN`). 서비스 웹은 `<title>`을 고정해 둬서 판별에 못 쓴다. 보안 분기에 `isTb()`를 쓰지 않는다 — 오타가 곧 구멍이다.
- **세션이 저장되지 않아 로그인 직후 "비정상 접근입니다"로 튕긴다.** Rocky 기본 `/var/lib/php/{session,opcache,wsdlcache}` 그룹이 `root:apache`인데 php-fpm 풀은 `nginx`로 돈다. 로그인 요청은 통과하고 **다음 요청에서만** 실패하며 **에러 로그에 아무것도 남지 않는다.** 새 서버마다 풀의 `user`·`group`과 이 세 디렉터리 그룹이 맞는지 먼저 본다. TB는 이미 `nginx`로 바뀌어 있어 드러나지 않았다.
- **웹훅 `200 pong`은 저장소가 맞다는 증거가 아니다.** `ping`은 URL·시크릿만 맞으면 다른 저장소에서 보내도 도착한다. 처음 등록이 다른 저장소에 달려 있어 ping은 성공하고 push만 안 왔다. 웹훅 페이지의 저장소 이름으로 확인한다. 접속 로그 응답 바이트로 동작을 추정하지 않는다 — HTTP/1.1은 청크 프레이밍이 붙어 같은 `pong`이 `15`바이트(HTTP/2는 `5`)로 찍힌다.
- **웹훅 핸들러는 git을 실행하지 않는다.** SELinux가 `httpd_t`의 sudo를 막기도 하고, 웹 요청이 실행할 것을 고르지 못하게 하려는 뜻도 있다. HMAC 검증 뒤 트리거 파일만 쓰고, 별도 서비스의 `watch.sh`가 `pull.sh`(`git reset --hard origin/main`)를 돈다. 서버에서 직접 고친 추적 파일은 다음 push에 지워지므로 설정은 저장소 쪽에서 바꾼다. `webhook.php`는 `pull.sh`가 갱신하지 않아 핸들러를 고치면 서버에서 다시 설치한다.
- **TB와 상용은 환경이 반대다.** TB는 SELinux Enforcing(11개 사이트 공용, 포트 라벨 필요), 상용은 Disabled. 상용은 아웃바운드 22가 막혀 `~/.ssh/config`로 `ssh.github.com:443`을 경유한다. 한쪽 절차를 그대로 쓰지 않는다. `php-fpm -t`는 바인딩을 검사하지 않아 통과해도 reload가 죽는다.
- **`reg_date`는 비밀번호 유효기간 기준이다.** `pwd_change_date`가 비면 `reg_date`로 90일을 센다. TB는 강제 변경을 피하려고 이 날짜를 손으로 옮겨 뒀고, 상용은 원값을 둬서 첫 로그인에 비밀번호를 바꾸게 했다. 그래서 상용 첫 로그인에 90일 만료 알럿이 뜨는 것이 정상이다.
- **상용 `git pull`이 로컬 수정으로 거부됐을 때**, 거부된 이유는 서버 HEAD가 68커밋 전이었기 때문이다. 옛 커밋과의 diff를 origin/main과의 diff로 착각하면 "사이트가 즉시 공개된다"는 잘못된 결론이 나온다(실제로 한 번 틀렸다). 비교는 `origin/main`을 fetch한 뒤 그 기준으로 한다.
- 상용에서 composer: `composer.lock`이 git에 없고 디스크에만 있어 `install`로는 새 패키지(PHPMailer)가 안 들어온다. `composer update <pkg> --no-dev`를 쓴다. `composer`는 `/usr/local/bin`에 있고 rocky의 PATH에 없어 `sudo -u rocky env HOME=/home/rocky /usr/local/bin/composer …`처럼 절대경로와 HOME을 준다.
- 공개 전 화면은 **서버 자신에서 `curl` 하면 확인이 안 된다.** `$previewIps`에 `127.0.0.1`이 있어 게이트를 통과한다. 다른 서버나 외부에서 공개 주소로 접속해 확인한다.
- 키 파일은 이름이 아니라 **줄 번호**로 읽는다. `grep SMTP_HOST`로 검사하면 반드시 없음이 나온다. 값 길이와 줄 수로 확인하고, `grep -o`로 값의 앞 글자를 찍지 않는다(세션 기록에 남은 적이 있다).
- 기각: TB·상용 자동 배포를 같게 하는 안(공개 시각 통제가 사라짐), 저장소 Deploy key(사용자가 계정 SSH key를 택함 — 서버를 내릴 때 `github.com/settings/keys`에서 같이 지워야 한다).

## 후속 과제

- 외부에서 HTTP 수준(500·지연)을 보는 모니터가 없다. 프로세스 알람만 있고 Route 53 health check 등은 `claude-builder` 권한 밖이다.
- 관리자 문자 발송 함수가 가비아 응답 코드를 `200`으로 덮어써 실패가 성공으로 보고된다(eventopen 템플릿 유래, 별건).
