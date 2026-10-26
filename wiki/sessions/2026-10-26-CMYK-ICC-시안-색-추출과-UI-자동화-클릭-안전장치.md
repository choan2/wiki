---
type: session
domain: work
project: TED
created: 2026-10-26
updated: 2026-10-26
tags: [color, icc, cmyk, jpeg, wpf, ui-automation, pdfsharp, powershell, windows]
sources: []
status: stable
---

## 무엇을·왜

디자인 시안 이미지(JPEG)를 보고 PDF 출력물을 같은 모양으로 만들면서 세 가지에서 시간을 썼다. 시안의 색을 정확히 뽑는 법, 실행 중인 WPF 앱을 UI 자동화로 조작할 때의 함정, 카드·둥근 모서리가 있는 문서를 PDF로 직접 그리는 방법이다. 프로젝트와 무관하게 다시 만날 조건이라 일반화해서 남긴다.

## 결과

- 시안 색을 ICC 변환값으로 뽑아 출력물에 반영했다. 처음에 눈으로 어림잡은 색은 사용자가 보는 시안과 달랐다.
- 자동화로 앱을 출력 단계까지 몰고 갔지만, 확인 방식은 결국 사용자가 직접 출력한 파일을 받아 대조하는 쪽으로 정해졌다.
- PDF는 PdfSharp 직접 그리기로 시안과 같은 모양을 냈다.

## 알아낸 것

### 1. 시안 JPEG 가 CMYK + ICC 이면 도구마다 색이 다르다

- **판별법**: JPEG 마커를 읽어 `SOF` 의 컴포넌트 수가 **4** 이고 `APP2` 에 `ICC_PROFILE`, `APP14` 에 `Adobe` 가 있으면 CMYK + ICC 파일이다. 파일 크기만 봐서는 모른다.
- **증상**: `System.Drawing`(GDI+)은 ICC 프로필을 무시하고 CMYK 를 단순 변환해 색이 칙칙하게 나온다. 같은 영역이 GDI+ 에서 `#587CB4` 로 읽히고 프로필 변환하면 `#3C80C4` 로 읽혔다. 대화형 도구가 화면에 보여 주는 이미지 색을 눈으로 어림잡은 값(`#4299FF`)은 둘 다와 달랐다. **눈으로 헥스를 추정하지 않는다.**
- **변환**: WPF 의 `BitmapDecoder.Create(uri, PreservePixelFormat, OnLoad)` 로 프레임을 열고 `ColorConvertedBitmap(frame, frame.ColorContexts[0], new ColorContext(sRGB.icm), PixelFormats.Bgra32)` 로 바꾼 뒤 `CopyPixels` 로 읽는다. sRGB 프로필은 `C:\Windows\System32\spool\drivers\color\sRGB Color Space Profile.icm`. PowerShell 5.1 에서도 `Add-Type -AssemblyName PresentationCore` 로 된다.
- **샘플링**: JPEG 잡음 때문에 한 픽셀을 읽으면 ±4 정도 흔들린다. 영역을 2px 간격으로 훑어 값을 짝수로 양자화한 **최빈값**을 쓴다. 글자 위나 테두리에 걸치지 않는 면적이 넓은 곳을 고른다.
- **한계**: 변환 결과는 렌더링 의도와 보는 프로그램의 색 관리에 따라 달라질 수 있다. 값을 반영한 뒤 사용자가 보는 화면과 한 번 대조한다.

### 2. UI 자동화로 WPF 앱을 조작할 때

- **UIA 에 안 잡히는 버튼이 있다.** 오버레이 모달처럼 `Border`/`Grid` 에 마우스 핸들러만 붙인 컨트롤은 `InvokePattern` 도 요소도 없다. 일반 `Button` 은 `InvokePattern.Invoke()` 로 누를 수 있고, 이름이 없으면 안의 `TextBlock` 이름에서 부모로 올라가며 Invoke 가능한 조상을 찾는다. 오버레이 버튼만 화면 좌표 클릭이 필요하다.
- **화면 좌표 클릭은 맨 위 창으로 간다.** 앱이 다른 창에 가려 있으면 클릭이 엉뚱한 창으로 들어간다. 누르기 전에 `WindowFromPoint(pt)` → `GetAncestor(hwnd, GA_ROOT=2)` → `GetWindowThreadProcessId` 로 그 지점의 최상위 창이 대상 프로세스인지 확인하고, 아니면 클릭하지 않는다. `SetForegroundWindow` 는 포그라운드 잠금에 막혀 소용없을 수 있어서, 클릭하는 동안만 `SetWindowPos(HWND_TOPMOST=-1, … flags 0x13)` 로 올렸다가 `HWND_NOTOPMOST=-2` 로 되돌린다.
- **캡처는 `PrintWindow(hwnd, hdc, 2)`.** `PW_RENDERFULLCONTENT=2` 로 호출하면 다른 창에 가려도 앱 내용만 나온다. `CopyFromScreen` 은 맨 위에 있는 것을 그대로 찍어 무관한 창의 내용까지 담긴다.
- **`ShowDialog` 를 여는 버튼의 Invoke 는 돌아오지 않을 수 있다.** 별도 프로세스에서 누르고 타임아웃을 건다.
- **가상화된 목록은 보이는 행만 UIA 트리에 있다.** `ScrollPattern.SetScrollPercent(-1, pct)` 를 100/75/50/25/0 으로 돌려 가며 매번 다시 열거한다.
- **한글 인수가 깨진다.** `Start-Process powershell -ArgumentList` 로 한글을 넘기면 코드 페이지 때문에 깨진다. BOM 있는 UTF-8 파일에 쓰고 스크립트가 `Get-Content -Encoding UTF8` 로 읽게 한다.
- **앱이 실행 중이면 빌드가 실패한다.** 출력 `exe` 를 앱이 잡고 있어 `MSB3027`/`MSB3021`(복사 불가) 이 난다. 컴파일 오류 `CS` 가 없으면 코드는 통과한 것이다. 내가 띄운 앱이 아니면 종료를 요청한다.

### 3. 카드·둥근 모서리가 있는 PDF 는 PdfSharp 직접 그리기로

- **MigraDoc 흐름 표로는 안 된다.** 둥근 모서리, 카드, 쪽 전체를 덮는 배경은 못 그린다.
- **시안 픽셀 좌표를 그대로 쓴다.** 시안이 A4 150dpi(1240×1754)이면 `gfx.ScaleTransform(595.276 / 1240)` 한 번으로 이후 좌표·글자 크기를 모두 시안 픽셀로 적을 수 있어 시안과 대조하기 쉽다. 글자 크기도 같은 배율로 따라간다.
- **쪽 넘김은 높이를 미리 재서 직접 한다.** 셀마다 줄바꿈해 행 높이를 정해 두어야 묶음 단위로 쪽을 넘길 수 있다. 줄바꿈은 `CreateMeasureContext` 로 글자 폭을 재서 한다(공백이 없는 한글은 글자 단위로 끊는다).
- **벡터 아이콘을 PDF 에 넣기.** WPF `DrawingImage` 를 `DrawingVisual` 에 그려 `RenderTargetBitmap`(가로세로·DPI 8배)에 렌더하고 PNG 로 인코딩해 `XImage.FromStream` 으로 넣는다. 스트림은 `Save` 가 끝날 때까지 살려 둔다.
- **PNG 투명 로고를 자르려면** `CroppedBitmap` 으로 잘라 같은 방식으로 넣는다.

## 후속 과제

- 색 변환값이 사용자 화면과 맞는지는 출력물을 받아 한 번 대조했다. 다른 시안에서는 렌더링 의도 차이를 다시 확인한다.
- UI 자동화 스크립트는 임시 폴더에서 일회용으로 쓰고 보관하지 않았다. 반복해서 쓸 일이 생기면 위 안전장치(맨 위 창 검사·`PrintWindow`)를 기본값으로 가진 보조 모듈로 묶는다.
