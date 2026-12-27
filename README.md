# Raven AI — 설치 파일 배포 저장소

**Raven AI** 는 AON Agentic vNPU 위에서 돌아가는 **이 PC 안의 AI 비서**입니다. AI 답변·문서 검색·대화 저장이 모두 설치한 PC 안에서 일어납니다.
이 저장소에는 **설치 파일만** 있습니다(소스 코드는 없습니다).

[**⬇ 최신 버전 받기**](https://github.com/channiya-source/ravenai-releases/releases/latest) · [모든 버전](https://github.com/channiya-source/ravenai-releases/releases) · [홈페이지](https://www.vnpuedge.com) · [English](#english)

---

## 받기

[최신 릴리스](https://github.com/channiya-source/ravenai-releases/releases/latest)의 **Assets** 에서 받습니다.

| 파일 | 누가 | 설명 |
|---|---|---|
| `RavenSetup-<버전>.exe` | **처음 설치하는 PC** | 기본 AI 모델이 들어 있어 인터넷 없이 설치됩니다 (약 1 GB) |
| `RavenUpdate.exe` | 이미 설치된 PC | 프로그램만 바꾸는 업데이트 파일 (모델 제외, 약 11 MB). 보통은 Raven 이 스스로 받습니다 |
| `latest.json` | Raven 프로그램 | 서명된 버전 목록. Raven 이 새 버전을 확인할 때 읽습니다 |

**필요한 것**: Windows 10 / 11 (64비트), 디스크 여유 2 GB 이상(기본 모델 1.1 GB 포함). 그래픽 카드 없이 CPU 로 동작합니다.

## 설치

1. `RavenSetup-<버전>.exe` 를 실행합니다.
2. 설치가 끝나면 바탕화면의 **Raven** 아이콘을 누릅니다. 브라우저에 Raven 화면이 열립니다.
3. 처음에는 관리자 계정(이메일·비밀번호)을 만듭니다.

자세한 사용법은 설치 폴더의 `README.md`(사용 설명서)에 있습니다.

## 업데이트

- **2.2.7 이상**: Raven 이 이 저장소의 최신 릴리스를 스스로 확인하고 받아 둔 뒤 "새 버전이 준비되었습니다" 를 띄웁니다.
- **2.2.6 이하**: 예전 주소를 보므로, 이번 한 번은 `RavenSetup-<버전>.exe` 로 직접 설치해 주세요. 설정·모델·문서는 그대로 남습니다.

## 받은 파일 확인

각 릴리스 설명에 파일마다 **SHA-256** 이 적혀 있습니다. 받은 파일의 값과 같으면 중간에 바뀌지 않은 파일입니다.

```powershell
Get-FileHash .\RavenSetup-2.2.7.exe -Algorithm SHA256
```

- 두 exe 는 코드 서명되어 있습니다(파일 속성 → 디지털 서명).
- `latest.json` 은 Raven 업데이트 키로 서명되어 있어, Raven 은 크기·SHA-256 이 목록과 다른 파일을 설치하지 않습니다.

## 개인정보

- 대화·문서·메일 사본·학습 결과는 **설치한 PC 에만** 저장됩니다.
- 밖으로 나가는 것은 사용자가 켠 것뿐입니다: 웹 검색, 원격 AI 연결, 모델 받기, 업데이트 확인, 직접 연결한 Gmail·도구. 나간 기록은 설정의 「무엇이 나갔는가」에서 볼 수 있습니다.

## 주요 기능

- 내 문서·PC 파일 검색과 근거 표시, 프로젝트 방(업무·마감)
- Gmail 연결(계정 여러 개, 읽기 전용), 대화에서 `/gmail` `/kestrel` `/sql` `/mes` 로 연결 부르기
- 맞춤학습(LoRA): 허락한 문서로 어댑터 학습, 전후 비교 뒤 교체
- 14일 체험, 이후 PC 별 라이선스

바뀐 점은 각 [릴리스](https://github.com/channiya-source/ravenai-releases/releases) 설명에 있습니다.
설치·라이선스 문의는 [홈페이지](https://www.vnpuedge.com)의 문의하기로 연락해 주세요.

---

<a id="english"></a>
## English

**Raven AI** is an on-PC AI assistant running on AON Agentic vNPU. Answers, document search and chat history all stay on the PC where it is installed. This repository holds **installers only** (no source code).

- **Download**: [latest release](https://github.com/channiya-source/ravenai-releases/releases/latest) → Assets → `RavenSetup-<version>.exe` (first install, includes the default model, ~1 GB). `RavenUpdate.exe` is the program-only update that installed Raven fetches by itself.
- **Requirements**: Windows 10 / 11 (64-bit), at least 2 GB free disk (including the 1.1 GB default model). Runs on the CPU, no GPU needed.
- **Updates**: 2.2.7 and later check this repository automatically. 2.2.6 and earlier: install the new `RavenSetup` once by hand (settings, models and documents are kept).
- **Verify**: compare `Get-FileHash <file> -Algorithm SHA256` with the SHA-256 in the release notes. Both exe files are code-signed, and `latest.json` is signed with the Raven update key.
- **Privacy**: your data stays on your PC. Only what you turn on goes out (web search, remote AI, model downloads, update check, Gmail and tools you connect), and Settings → "What was sent" lists it.
- **Contact**: via the contact form at [vnpuedge.com](https://www.vnpuedge.com).
