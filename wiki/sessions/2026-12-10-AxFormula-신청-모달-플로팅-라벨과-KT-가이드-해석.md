---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [css, floating-label, forms, validation, dialog, autofill, design-system, esbuild, responsive]
sources: []
status: stable
---

## 무엇을·왜

광고주가 준 KT Design System의 Text Field 가이드(이미지 기반, 데스크톱·모바일 두 탭)를 보고 신청 모달의 입력 칸을 고쳤다. 이어서 피드백에 따라 모바일의 라벨 처리 방식을 PC에도 같게 맞췄다. 코드는 `front/modal.css`·`front/modal.js`·`front/company.js`, 마크업은 `html/2027/modals.php`다.

## 결과

- 입력 칸이 플로팅 라벨이다(빈 칸은 라벨만, 포커스·입력 시 라벨이 위로 올라가고 칸이 커진다). PC 56→72px, MO 52→68px. 오류는 알럿·브라우저 말풍선 대신 칸 아래 문구(해결 방법 포함)다.
- 모달을 열 때마다 초기화한다(`resetApply`). 인증 버튼·타이머는 칸 안 오른쪽에 둔다. 회사명은 칸을 눌러 검색 창을 연다.
- 라벨 이동은 0.18초 transition이고 `prefers-reduced-motion`이면 끈다.

## 알아낸 것

- **플로팅 라벨은 CSS만으로 된다.** `.input:is(:focus, :not(:placeholder-shown))`로 칸 높이와 위쪽 패딩을 바꾸고, `.field:has(.input:is(…)) .field__label`로 라벨 위치·크기를 바꾼다. 전제는 모든 칸에 `placeholder`가 있어야 한다는 것이다. 안 눌렀을 때는 `::placeholder { color: transparent }`로 숨겨 라벨이 안내를 대신하게 한다. 칸 높이는 `--fh`·`--fh-up` 변수 하나로 두면 칸 안 버튼·타이머 위치와 회사 검색 창 입력 높이가 같이 따라온다(MO에서 값만 바꾼다).
- **칸 안 오른쪽에 버튼이 있으면 라벨이 잘린다.** 라벨은 칸 안에 절대 위치라 `.field-row .field__label { right: calc(var(--btn-w) - 16px) }`로 버튼 폭만큼 줄여야 한다. 320px에서 "회사 이메일 * (본인인증용)"이 버튼에 가렸고, 보조 문구를 `.field__note`로 감싸 라벨이 안 올라간 상태에서는 숨겨서 풀었다.
- **transition은 `transform`으로 못 한다.** 라벨만 `transform`으로 옮기면 칸 높이 변화와 따로 놀아 어긋난다. `top`·`line-height`·`font-size`와 칸의 `height`·`padding-top`을 같이 0.18초로 움직여야 한다. 중간값이 실제로 나오는지는 값을 넣은 직후 40·100·160ms에 `getComputedStyle`로 읽어 확인했다(라벨 top이 0→2.2→9.9→11.9→12px). 칸이 커지면 아래 칸들도 밀려 내려간다.
- **오류 색은 파랑이 안 된다.** 남색 배경에서 `#ff2d55`(붉은색)는 파란 포커스와 겹쳐 떨려 읽기 어려웠고, 반대로 파란색은 오류로 인식되지 않았다. 밝은 코랄(`#ff7b8a`, 대비 약 7.7:1) + 아이콘으로 정했다. 색만으로 구분하지 않도록 아이콘을 붙인다. 필수 표시(`*`)는 기존 붉은색을 유지한다.
- **밝은 바탕용 시안을 어두운 UI에 그대로 옮기면 안 된다.** KT 가이드는 흰 바탕이라 칸 배경이 없는데, 그대로 `background: transparent`로 바꿨더니 남색 모달에서 칸 구분이 약해졌다(사용자 지적). 원래 `--bg-raised`(`#121826`)로 되돌렸다. 간격·크기·라벨 규격은 가이드를 따르되 색은 이 사이트 토큰에서 다시 고른다. 가이드가 이미지라 직접 경로(`uxdesign.kt.com/uploads/*.jpg`) 이동이 거부돼, 가이드 페이지에 이미지를 전체 폭으로 띄우는 JS 오버레이로 간격을 쟀다. 처음 보이는 탭이 데스크톱이 아니라서 탭을 눌러 맞춰야 했다.
- **`<dialog>`는 닫아도 DOM이 남아 있다.** `form.reset()`만으로는 부족하다. 타이머 interval, 코드 입력 `disabled`, 만료 플래그(`dataset.expired`), 동적으로 붙인 `.field__error`·`aria-invalid`·`aria-describedby`, 접어 둔 동의 본문 상태까지 `resetApply()`가 직접 지워야 한다. `showModal()` 전에 호출하고 열린 뒤 `scrollTop = 0`.
- **검증은 `novalidate` + 직접 검사.** 브라우저 말풍선은 문구·위치를 못 바꾸고, 읽기 전용 회사명 칸은 필수 검사에서 빠진다. `validate()`가 칸 단위로 오류를 붙이고 `input`·`change`에서 다시 검사한다. 선택 값을 JS로 넣으면 `input` 이벤트를 직접 발생시켜야 오류가 풀린다.
- **자동완성은 칸을 밝은 파랑으로 칠한다.** 입력 뒤 "이상한 스타일"(밝은 파랑 칸에 흰 라벨이 안 보임)이 원인으로 보여 `:-webkit-autofill`에서 글자색을 고정하고 배경 transition을 길게 줘 막았다. **실제 자동완성으로는 확인하지 못했다.**
- **esbuild 산출물에서는 한글이 `\uXXXX`로 이스케이프된다.** 그래서 빌드 결과 `main.js`를 한글로 `grep`하면 0건이 나와도 들어가 있다. `node -e`로 파일을 읽어 `includes('입…')`로 확인하거나 `indexOf` 주변을 `JSON.stringify`로 찍는다.
- **회사명 "검색" 버튼은 플로팅 라벨과 어울리지 않았다.** 칸 안에 두면 라벨이 줄고 칸이 커질 때 어색했다. 사용자 선택으로 버튼을 없애고 칸 전체를 눌러 검색 창을 열며, 칸 아래에 "입력창을 눌러 회사명을 검색해 주세요." 안내를 두었다(선택하거나 오류가 뜨면 숨김). 오류 문구도 "입력창을 눌러 회사명을 검색한 뒤 선택해 주세요."(사용자 지정 표현, "칸"이 아니라 "입력창").
- 기각: 오류를 파랑으로, 오류를 `--pink`로, PC는 라벨을 칸 위에 두는 KT 데스크톱 시안 그대로(피드백이 모바일 방식 통일), 칸 안 돋보기 아이콘·칸 밖 버튼.
- 작업 방식: 브라우저 미리보기 창이 작아 스크린샷이 흐렸고 DOM 측정(`getBoundingClientRect`, `getComputedStyle`)으로 확인했다. 뷰포트 에뮬레이션은 턴이 끝나면 풀린다.

## 후속 과제

- 실기기(iOS·Android)와 실제 자동완성 확인, 광고주 확인이 남았다.
- 이 변경 이후 커밋 전에는 항상 `git pull`을 먼저 하기로 했다(다른 세션·담당자도 main에 커밋한다).
