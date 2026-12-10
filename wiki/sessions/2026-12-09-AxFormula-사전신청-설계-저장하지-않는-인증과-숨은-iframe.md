---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [iframe, salesforce, web-to-lead, hmac, session-cookie, proxy, rate-limit, cors]
sources: []
status: stable
---

## 무엇을·왜

사전 신청 폼을 "개인정보를 우리 서버에 저장하지 않는다"는 전제로 설계했다. 흐름은 회사명 검색 → 회사 이메일 인증 → 신청하기(Salesforce Web-to-Lead로 직접 전송)다. 작업 계획서는 `handoff/apply-plan.md`에 있다.

## 결과

- 법인명 조회 프록시(`html/2027/api/company.php`)와 결과 목록 UI(페이징 10건)를 만들었다.
- 회사 이메일 인증(`html/2027/api/mailauth.php`)을 만들어 로컬·TB·상용에서 확인했다. 발송은 [[2026-12-10-AxFormula-SES-인증메일-발송과-바운스-통지]]에 있다.
- Salesforce 전송은 기준 문서(`FORMULA_2027_Web-to-Lead.html`) 구조 그대로 가되 응답을 받는 창만 숨은 iframe으로 바꾸기로 했다(작성자와 공유 필요).

## 알아낸 것

- **이 페이지는 KT 캠페인 페이지(`enterprise.kt.com`)의 iframe 안에서 열려서 PHP 세션을 못 쓴다.** 부모와 iframe이 cross-site이고 php-fpm 풀이 `session.cookie_samesite = Lax`라 iframe 안 AJAX에 세션 쿠키가 안 실린다. `SameSite=None`으로 바꾸면 되지만 ⑴ 일부러 강화한 설정을 되돌리고 ⑵ Safari처럼 서드파티 저장소를 막는 환경에서는 그래도 실패하며 ⑶ 개인정보가 서버 세션 파일에 평문으로 쓰인다. 세션에 이름·회사명을 잠시 담는 방식도 같은 이유로 안 쓴다.
- **그래서 인증 상태를 저장하지 않는 토큰으로 했다.** `token = base64(exp : HMAC-SHA256(key, email|code|exp))`. code는 메일로, token은 브라우저로 보낸다. 확인할 때 (email, code, token)을 받아 만료와 HMAC만 검사한다. 이메일은 비교에만 쓰고 기록하지 않는다. HMAC 비밀값은 키 파일에 줄을 더하지 않고 `hash_hmac('sha256', 'axformula-mailauth-v1', CRYPTO_KEY, true)`로 용도를 나눠 끌어냈다(보안이 더해지지는 않지만 키를 겹쳐 쓰지 않는다, 환경별 재배포가 없다). 제한은 재발송 60초, 발송 IP당 1시간 10회, 확인 IP당 10분 15회. 유효시간 기준은 서버이고 응답의 `ttl`로 화면 타이머가 돈다.
- **이 인증은 화면 차원의 통제다.** 최종 전송이 브라우저 → Salesforce 직결이라 서버가 "인증된 사람만 신청"을 강제하지 못한다. 강제하려면 우리 서버 중계(개인정보가 서버를 지남)로 가야 한다. 이 맞교환을 알고 고른 것이다. 인증 뒤 이메일을 고치면 인증이 풀리게 해서 A로 인증하고 B로 신청하는 것만 막는다.
- **Web-to-Lead 응답은 `retURL` 복귀 대신 숨은 iframe(`target`)으로 받는다.** 부모가 `overflow:hidden`에 iframe이 `100dvh`라 전송 중 캠페인 페이지 전체가 Salesforce 화면으로 바뀐 것처럼 보이고, 프레임 안에서 응답이 거부되면 차단 화면이 전체로 뜨며, 복귀는 재로드라 스크롤과 히어로가 처음으로 돌아간다. `load` 이벤트는 cross-origin 응답에도 발동하므로 내용은 읽지 않고 "응답이 왔는지"만 보고, 10초 안에 안 오면 전송 실패로 알린다. 어느 쪽이든 **Lead 적재 증거가 아니라서** Salesforce 화면에서 확인해야 한다. 제출은 `HTMLFormElement.prototype.submit.call(form)`로 한다(폼 안에 `name="submit"` 요소가 있으면 `form.submit()`이 가려진다).
- **법인명 조회 API 사실(상용 서버에서 직접 호출해 확인).** 인증 헤더 없이 `200`이 온다. 최대 500건에서 잘린다. `totalCnt`는 전체 건수가 아니라 `records` 길이다(500이면 잘렸다는 뜻, 전체 수는 알 수 없다). offset·page가 없어 서버 페이징이 불가능하다. 2글자 미만은 `400`에 메시지가 부정확하다. CORS 헤더가 없어 브라우저가 직접 못 부르므로 PHP 프록시가 필수다. 개발용 호스트는 DNS가 풀리지 않아 TB·로컬도 상용 API를 부른다. 정의서상 이 인터페이스의 호출 주체는 Salesforce→중계서버라, 우리 웹서버 호출은 정의서에 없는 사용법이다(나중에 IP 허용목록이 붙으면 끊길 수 있어 KT 확인 필요).
- 프록시는 응답을 축약했다(`name`·`size`·마스킹한 `bizNo`만). 500건 응답이 97KB에서 38.8KB가 됐다. 처음 "1/4 이하"라고 적은 것은 과했다 — 법인명 자체가 응답 대부분이다. 길이 검사를 레이트리밋보다 먼저 둬서 1글자 오타가 카운터를 소모하지 않는다.
- php-fpm이 `PrivateTmp=yes`면 레이트리밋 카운터 파일이 `/tmp/systemd-private-*/tmp/` 안에 생긴다. `/tmp`에서 찾으면 안 보인다. 로컬 컨테이너에 APCu가 없어 파일 기반으로 갔다.
- 프록시는 공개 시각 게이트를 받지 않는다. KT 쪽에서 iframe 테스트를 돌려야 해서이고, 공개 법인 정보에 분당 10회 제한이라 열어 둬도 된다고 사용자가 확인했다.
- 기존 코드에서 반복하지 말 것으로 모은 것: 결과를 무조건 성공으로 덮어쓰기, 발송 횟수 제한 없이 내보내기, 비밀번호·코드를 로그에 남기기, 보안 분기에 `isTb()`, 응답을 `innerHTML`로 넣기. 샘플 HTML을 가져올 때 Cloudflare beacon 스크립트와 조직 선택 `<select>`(테스트 전용), URL 파라미터로 받는 `lead_source`는 가져오지 않는다.
- 기각: `retURL` 복귀(위), 세션 쿠키 방식(위), 서버 중계 전송(개인정보 서버 통과), reCAPTCHA(사용자 결정으로 미사용).

## 후속 과제

- Salesforce Sandbox 연동 테스트(D 단계)와 상용 `lead_source` 값 확인(E 단계)이 남았다. 숨은 iframe 방식은 기준 문서 작성자에게 공유해야 한다.
- 부모 페이지에 `postMessage` 수신 코드가 없어 iframe 안의 전환을 부모 GTM이 측정하지 못한다.
