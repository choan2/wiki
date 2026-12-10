---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [og, iframe, csp, frame-ancestors, utm, redirect, nginx, php, preview-gate]
sources: []
status: stable
---

## 무엇을·왜

홍보는 `axformula.com`으로 하고, 그 주소가 KT 캠페인 페이지(`enterprise.kt.com/campaign/axformula2027.do`)로 넘어가며, 그 페이지가 우리 페이지(`axformula.com/2027/main`)를 iframe으로 담는 구조다. SNS 공유 정보(OG)를 어디에 둘지와, 공개 전에 준비중 화면을 보이는 게이트를 만들었다. 이 기록은 12-07~09 세션 기록과 `handoff/apply-plan.md`에서 추렸다.

## 결과

- 공개 게이트: `html/2027/main.php`의 `$openAt`(한국 시간, 공식 오픈 2026-12-15 11:00)과 `$previewIps`(사내 IP). 공개 전에는 검은 전체 화면에 "페이지 준비중입니다."가 나가고, 허용 IP는 본 화면을 본다.
- iframe 허용: `main.php`가 `Content-Security-Policy: frame-ancestors 'self' https://enterprise.kt.com`을 보낸다.
- OG는 우리 쪽에 두지 않고 KT JSP에 두도록 요청했다(전달 문안과 이미지 포함).

## 알아낸 것

- **공유 크롤러는 공유된 URL의 HTML `<head>`만 읽는다.** 302를 따라가 목적지 HTML을 읽고 **iframe 안의 OG는 읽지 않는다.** 그래서 `axformula.com` → 302 → `enterprise.kt.com`이면 미리보기는 KT 페이지의 OG를 쓰고, 부모 안에 들어가는 우리 페이지의 OG는 의미가 없다. 공유되는 주소가 `axformula.com/2027/main`이 되는 경우에만 우리 OG가 쓰인다. 둘은 충돌하지 않는다.
- **`og:url`은 UTM 집계가 목적이면 빼는 것을 권했다.** 고정 주소로 두면 카드를 누른 사용자가 UTM 없는 주소로 들어와 유입 채널이 빠진다. 빼면 접속한 주소가 대표 주소가 된다. 동적으로 UTM을 넣으려면 크롤러가 JS를 실행하지 않으므로 서버(PHP/JSP)에서 넣어야 한다. 처음 "`og:url`=B 도메인이 기본"이라고 한 안내는 UTM 집계를 고려하지 않은 것이라 바로잡았다.
- **카드에 `axformula.com`이 보이게 하려면 크롤러 UA에만 OG를 직접 주고 사람은 302로 넘기는** nginx `map $http_user_agent`(facebookexternalhit·kakaotalk-scrap·LinkedInBot) 방식이 있다. 회의 안건으로만 올렸다.
- **서버 권한이 없어도 `main.php`에서 iframe 허용 헤더는 낼 수 있다.** 파일 맨 위 한 줄로 준비중 화면과 본 화면 모두에 적용된다. nginx의 `X-Frame-Options: SAMEORIGIN`은 CSP `frame-ancestors`가 있으면 브라우저가 무시한다(스펙대로). 단 상용은 자동 배포가 아니라 서버 권한자가 `git pull --ff-only`를 한 번 해야 반영된다.
- **게이트는 iframe 안에서도 방문자 IP로 동작한다.** iframe `src`는 방문자 브라우저가 직접 요청하므로 `REMOTE_ADDR`가 방문자 IP다. 서버 시계는 서버에서 읽고 `Asia/Seoul`로 `$now`·`$openAt` 둘 다 해석해서 서버·php.ini 시간대가 UTC여도 한국 시간이다. 방문자 PC 시계를 바꿔도 미리 볼 수 없다.
- **로컬 도커는 접속자를 도커 게이트웨이 IP(`172.x.0.1`)로 본다.** 사내 공인 IP를 넣어도 로컬에서는 준비중 화면이 나오는 것이 정상이고, 로컬에서 본 화면을 보려면 게이트웨이 IP를 넣는다. 사내 공인 IP는 인터넷을 거쳐 서버에 접속할 때만 보인다. IP는 정확히 일치하는 주소만 된다(대역·`*` 불가).
- 사용자가 "로딩 화면"이라고 한 것은 준비중 화면이었다. 이 용어 혼선으로 한 번 헛다리를 짚었다(실제 로딩 화면 노출 시간 분석). 용어가 둘 이상 해석되면 어느 화면인지 먼저 확인한다.
- **내가 커밋 메시지에 틀린 날짜를 적었다.** 파일에는 `2026-12-08 10:00`이었는데 "12-10으로 미룬다"고 보고했다. 커밋 전에 파일을 다시 읽지 않은 것이 원인이다. 푸시 전이라 메시지만 고쳤다. 값을 보고할 때는 파일에서 다시 읽은 값으로 쓴다. 공개 시각은 이후 12-15 11:00으로 확정됐다.
- 12-10 저녁 KT가 iframe `src`를 `axformula.com/2027/main`으로 바꿀 예정인데, 도메인만 주면 `/`가 403이라 `/2027/main`까지 주어야 한다([[2026-12-08-AxFormula-주소-구조·nginx-리라이트·빌드-산출물-규칙]]).
- 부모 CSS가 `html,body{overflow:hidden}` + iframe `100dvh`라 부모는 스크롤하지 않고 iframe이 화면을 채운다. 부모 CSP는 `default-src … *`라 프레임을 허용한다. 부모에 `postMessage` 수신이 없어 iframe 안의 전환을 부모 GTM이 측정하지 못한다.
- 기각: 자식 페이지(`index.php`·`main.php`)의 OG 설정(공유 주소가 부모일 때 의미 없음), `og:url` 고정.

## 후속 과제

- KT 담당자에게 OG 태그(제목·설명·이미지)와 iframe 주소 변경을 요청하는 문안은 전달했다. 카카오톡 미리보기는 실제 주소가 생기면 한 번 확인해야 한다.
- 공개 직전에는 외부 네트워크에서 준비중 화면과 본 화면 전환을 한 번 확인한다. 서버에서 `curl`하면 `127.0.0.1`이 허용 목록에 있어 게이트를 통과한다.
