---
type: session
domain: work
project: aistage
created: 2026-10-21
updated: 2026-10-21
tags: [favicon, ico, og-image, powershell, php, windows]
sources: []
status: stable
---

## 무엇을·왜

AI Stage 서비스 웹(`html/`)의 파비콘을 새 로고 PNG(512px)로 바꾸고, 공유 미리보기용 og 이미지(1200×630)를 메타에 연결했다.

## 결과

- `html/favicon.ico`와 `html/assets/img/favicon.ico` 두 곳을 16/32/48/64/256px 다중 크기 ICO로 교체했다. 기존 파일은 15x16 한 장짜리였다.
- `html/index.php`에 `og:image`·`og:image:width/height`·`twitter:image`를 넣고 `twitter:card`를 `summary_large_image`로 바꿨다.
- 정적 프로토타입 `html/index.html`에는 og:image를 넣지 않았다(호스트를 알 수 없음).

## 알아낸 것

- **이 PC에는 ICO 변환 도구가 없다.** `python`은 WindowsApps 스토어 스텁이고 Pillow가 없으며 ImageMagick도 없다(`/c/WINDOWS/system32/convert`는 디스크 변환기라 이미지와 무관). PowerShell 5.1의 `System.Drawing`으로 리사이즈하고 ICO를 직접 쓰면 된다. ICO 항목은 PNG 압축본을 그대로 넣을 수 있고, 256px는 헤더의 가로·세로 바이트를 `0`으로 쓴다. 리사이즈는 `HighQualityBicubic`+`PixelOffsetMode.HighQuality`.
- ICO 검증은 `file favicon.ico`가 「N icons, 16x16 with PNG image data …」로 항목 수와 크기를 보여 준다. 브라우저 탭에서 바뀌었는지는 캐시 때문에 새로고침만으로 확인이 안 될 수 있다.
- **og:image는 절대 URL이어야 한다.** 상대 경로는 크롤러마다 해석이 달라 쓰지 않는다. 운영 도메인이 저장소에 없어서 `library.php`의 `HOST` 상수(요청 `HTTP_HOST`)와 `HTTPS`/`X-Forwarded-Proto`로 만들었다. `HTTP_HOST`는 클라이언트가 정하는 값이므로 출력에서 반드시 `htmlspecialchars`를 건다. 리버스 프록시가 Host를 바꿔 넘기면 이 방식은 틀린 주소를 만든다.
- 도메인이 정해지면 고정 주소로 바꾸는 쪽이 안전하다. 그때 `index.html`에도 같은 값을 넣는다.
- 1200×630(약 1.91:1)은 Facebook·카카오톡·Slack·X가 공통으로 권장하는 규격이다. 36KB짜리 파일이라 용량 문제도 없다. 「너무 크다」는 지적에 600×315로 줄이는 안을 제시했지만 규격이라 그대로 두기로 했다. 600×315는 최소 규격이라 고해상도에서 흐려진다.
- `index.php`는 CRLF, `index.html`은 LF다. Edit 도구로 한 줄 단위 치환을 하면 CRLF가 유지된다(수정 후 CR=LF=547개로 확인).

## 후속 과제

- 운영 도메인 확정 후 `index.php`의 호스트 기반 URL을 고정 주소로 교체하고 `og:url`·`canonical`을 추가한다.
- `index.html`에 og:image를 같은 값으로 넣는다.
- 실제 공유 미리보기(카카오 디버거, Facebook 공유 디버거)는 운영 주소에서 확인하지 못했다.
