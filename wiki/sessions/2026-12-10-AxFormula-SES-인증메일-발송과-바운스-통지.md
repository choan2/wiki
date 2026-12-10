---
type: session
domain: work
project: axformula2027
created: 2026-12-10
updated: 2026-12-10
tags: [aws, ses, smtp, dkim, spf, bounce, sns, cloudwatch, phpmailer, composer]
sources: ["[[2026-12-09-AxFormula-사전신청-설계-저장하지-않는-인증과-숨은-iframe]]"]
status: stable
---

## 무엇을·왜

사전 신청의 회사 이메일 인증 코드를 AWS SES(서울)로 보낸다. 저장소를 확인해 보니 메일을 보내는 코드가 아예 없었다(프론트 `sendCode()`는 더미, SMTP 설정·메일 라이브러리 없음, 도메인에 MX·SPF 없음). 발신은 `mail@axformula.com`, DNS는 가비아다.

## 결과

- 도메인 인증(Easy DKIM CNAME 3개) 완료, SMTP 자격증명(IAM 사용자, `ses:SendRawEmail` 하나만 허용) 생성, 상용에서 465로 한 통 발송해 네이버 받은편지함까지 도착을 확인했다.
- SES 상용 접근 승인(일 50,000통·초당 14통). 바운스·불만 통지를 기존 SNS 주제에 붙이고 바운스율·불만율 경보 2개를 만들었다.
- 구현은 PHPMailer 7.5 → SES SMTP 465다.

## 알아낸 것

- **이 서버는 465만 나간다.** 587·2587·25는 보안그룹에서 막혀 있다. 서버에 postfix·sendmail이 없어 PHP `mail()`도 안 된다(로컬 MTA로 던지는 함수라서). 인증·TLS로 외부 SMTP에 직접 보내려면 SMTP 클라이언트(PHPMailer)가 필요하다.
- **SES로 보낼 때 SPF는 필수가 아니다.** SES는 자기 MAIL FROM 도메인(`amazonses.com`)의 SPF로 나가므로 DKIM만 있으면 DMARC 정렬이 성립한다. 실제로 SPF TXT 없이 네이버가 받았다(DKIM 덕). 다만 SPF TXT는 도메인에 하나만 둘 수 있어, 가비아 메일호스팅 SPF를 쓰게 되면 그 include 값과 `include:amazonses.com`을 **한 레코드로 합친다.** 커스텀 MAIL FROM이 없으면 Return-Path가 `amazonses.com`이라, DMARC를 `p=quarantine` 이상으로 걸려면 먼저 설정해야 한다.
- **피드백 전달이 켜져 있으면 바운스 통지가 From 주소로 간다.** 그 주소(`mail@`)가 메일을 받지 못하면 통지가 사라진다. SNS 주제에 붙여야 한다. 기존 주제의 기본 정책이 `Principal.Service: "*"` + `SNS:Publish` + `AWS:SourceAccount` 조건이라 SES가 발행할 수 있어 새 주제를 만들 필요가 없었다. **순서가 중요하다** — 주제를 붙이고 시뮬레이터 바운스가 수신함에 오는 것을 눈으로 확인한 뒤에야 피드백 전달을 끈다. 뒤집으면 잘못 붙었을 때 통지가 갈 곳이 없다. 시험은 `bounce@simulator.amazonses.com`으로 한다(평판 지표에 안 잡힌다). 아무 주소에나 보내 반송시키면 바운스율이 오른다. 원본 헤더 포함을 켜야 어느 신청자 메일이 반송됐는지 알 수 있다.
- **`claude-builder` 권한은 정책 시뮬레이터 결과보다 실제 호출이 사실이다.** 시뮬레이터는 `cloudwatch:PutMetricAlarm`을 implicitDeny로 답했지만 실제로는 알람 6개를 만들고 7개를 지웠다. 반대로 `ses:*`와 `sns:CreateTopic` 계열은 실제로도 막혀 있어 사용자가 CloudShell에서 해야 한다.
- **SES 상용 접근 신청을 콘솔 양식으로 내면 옛 설명이 심사자에게 간다.** 양식에 Use case description 칸이 없는데 계정에 다른 프로젝트 설명이 붙어 있었고, 제출하면 그것이 `UseCaseDescription`을 빈 값으로 덮어썼다(길이 0). 그래도 승인됐다(도메인이 DKIM까지 검증돼 있어서로 보인다). 승인 뒤에는 `PutAccountDetails`를 다시 부르지 않는다 — 새 심사가 열려 받은 접근이 흔들릴 수 있다. 화면이 "Under review"로 남아도 `get-account`가 상용이면 상용이다. 계정 세부정보의 `GRANTED`를 상용 접근 승인으로 읽지 않는다(`ProductionAccessEnabled`와 별개다).
- **CloudWatch SES 지표는 몇 분 늦는다.** 발송 직후 `AWS/SES`의 `Send`를 읽으면 0이다. 즉시 확인은 `sesv2 GetAccount`의 `SendQuota.SentLast24Hours`를 본다.
- **From과 다른 주소를 `Reply-To`에 넣으면 메일 클라이언트가 피싱 의심 띠를 띄운다**(실제로 떴다). 인증 메일은 발신전용(`noreply@`, `Reply-To` 없음)이고 문의처는 본문으로 안내한다.
- **상용 composer.** `composer.lock`이 git에 없고 디스크에만 있어서 `install`로는 PHPMailer가 안 들어온다 → `composer update phpmailer/phpmailer --no-dev --optimize-autoloader`. `composer`는 `/usr/local/bin`에 있고 rocky의 PATH에 없다. `vendor/phpmailer`가 없으면 `mailauth.php`가 `require` 줄에서 죽어 404처럼 보인다.
- 키 파일 14·15행이 SMTP 사용자명·비밀번호(라벨이 붙어 있어 콤마 앞만 읽는다). 이름이 아니라 줄 번호로 읽으므로 `grep SMTP_HOST`로 검사하면 항상 없음이 나온다 — 길이(20·44자)로 확인한다.
- 샌드박스에서도 테스트는 된다. 샌드박스는 수신자도 검증된 주소여야 하는데, 발신은 도메인 인증 후 `mail@`, 수신은 이미 검증된 개발자 주소를 쓰면 조건이 맞는다. 검증된 주소로만 나가므로 테스트 중 남에게 메일이 갈 일이 없어서 상용 접근 승인 전까지 샌드박스를 그대로 뒀다.
- 기각: 새 SNS 주제 만들기(기존 것으로 충분).

## 후속 과제

- 문의 메일(`support@axformula.com`)을 받는 수단은 가비아 메일호스팅 + MX + 전달로 정하는 중이다(결정 미완). 바운스 통지는 개발 메일로 가고 있다.
- 사용자가 CloudShell에서 해야 하는 단계는 `setting/ses-bounce-alerts.sh` 기준이다.
