# Lazuli Client

**SSH CLI · SFTP · 내장 RDP(IronRDP) · 멀티 홉 ProxyJump**를 하나의 앱에서 제공하는 올인원 원격 접속 클라이언트입니다.  
Windows, macOS(Apple Silicon), Android를 지원하며, 이 저장소는 **공식 릴리즈 바이너리 배포 및 사용 안내** 전용 저장소입니다.

> **[최신 버전 다운로드 (Releases)](https://github.com/Sble0915/lazuli-client-releases/releases/latest)**

---

## 주요 기능

- **통합 멀티 탭 워크스페이스**: 하나의 SSH 세션 안에서 `CLI` / `RDP` / `SFTP` / `CLI+RDP`·`CLI+SFTP` 분할 뷰를 세션 종료 없이 즉시 전환할 수 있습니다.
- **내장 IronRDP 그래픽 탭**: 외부 RDP 프로그램 없이 앱 내부 캔버스에서 원격 데스크톱 및 단일 앱 화면을 사용할 수 있습니다. (데스크톱에서는 외부 RDP 실행도 지원)
- **SFTP 파일 탐색기**: 디렉토리 탐색, 업로드/다운로드, 이름 변경, 삭제, 데스크톱 드래그&드롭 업로드를 지원합니다.
- **네이티브 멀티 홉 ProxyJump**: `russh` 기반으로 Windows·macOS·Android 어디서나 SSH/SFTP/RDP 트래픽 전체가 경유(Bastion) 서버를 통과합니다.
  - **옵션 1 (저장된 서버 선택)**: 기존에 등록한 서버 프로필을 경유 서버로 지정 (다중 홉 체인 및 순환 참조 방지 지원)
  - **옵션 2 (직접 입력)**: 별도 프로필 없이 경유 서버의 호스트, 포트, 계정, 비밀번호/개인키를 대상 서버 안에 직접 입력
- **자격 증명 저장**: 인증 모달의 `비밀번호 저장` 토글을 켜면 다음 접속부터 팝업 없이 즉시 연결됩니다. (비밀번호 변경 등으로 인증 실패 시 다시 입력 팝업이 표시됩니다.)
- **비차단 다중 세션 연결**: 한 서버에 연결을 시도하는 동안에도 다른 서버에 바로 연결할 수 있으며, 단계별 타임아웃(15초)·즉시 취소·백그라운드 전환을 지원합니다.
- **런처 업데이트 확인**: 앱 실행 시 1회 자동으로 최신 버전을 확인하고, 언제든지 수동으로도 업데이트를 확인할 수 있습니다.

---

## 플랫폼별 다운로드 및 설치

[최신 Releases 페이지](https://github.com/Sble0915/lazuli-client-releases/releases/latest)에서 사용 환경에 맞는 파일을 내려받으세요.

| 플랫폼 | 파일명 패턴 | 비고 |
|---|---|---|
| **Windows (x64)** | `Lazuli.Client_<버전>_x64-setup.exe` | **권장** (설치형, 런처 내 자동 업데이트 지원) |
| **Windows (x64 MSI)** | `Lazuli.Client_<버전>_x64_en-US.msi` | MSI 설치 패키지 |
| **Windows (포터블)** | `lazuli-client.exe` | 무설치 단일 실행 파일 (런처 내 제자리 자동 교체 지원) |
| **macOS (Apple Silicon)** | `Lazuli.Client_<버전>_aarch64.dmg` | M1/M2/M3/M4 지원 (아래 Gatekeeper 안내 참고) |
| **Android (arm64-v8a)** | `lazuli-client-android-arm64.apk` | 스마트폰 / 태블릿 지원 |

### macOS (Apple Silicon) "손상되어 열 수 없음" 경고 해결 방법

현재 빌드에는 유료 Apple Developer 공증(Notarization)이 적용되어 있지 않아, 브라우저에서 내려받은 뒤 **최초 1회** 실행할 때 macOS Gatekeeper가 `"손상되었기 때문에 열 수 없습니다."` 경고를 표시할 수 있습니다. 파일 자체의 손상이 아니므로 아래 순서로 격리 속성을 해제해 주세요. *(이후 앱 내 자동 업데이트에서는 `xattr -cr`이 자동으로 실행됩니다.)*

1. `.dmg`를 열고 `Lazuli Client.app`을 **응용 프로그램(`/Applications`)** 폴더로 복사합니다.
2. **터미널**에서 아래 명령을 실행합니다.
   ```bash
   xattr -cr "/Applications/Lazuli Client.app"
   ```
   *(DMG 파일을 여는 단계부터 막히면 `xattr -cr ~/Downloads/Lazuli.Client_*_aarch64.dmg`를 먼저 실행하세요.)*
3. 이후에도 서명 관련 오류가 발생하면 아래 명령으로 로컬 임시(ad-hoc) 서명을 적용한 뒤 실행하세요.
   ```bash
   codesign --force --deep --sign - "/Applications/Lazuli Client.app"
   ```

### Android 설치 방법

1. [최신 Releases 페이지](https://github.com/Sble0915/lazuli-client-releases/releases/latest)에서 `lazuli-client-android-arm64.apk`를 내려받습니다.
2. 파일 앱이나 브라우저에서 실행하고 **"알 수 없는 앱 설치"** 권한을 허용한 뒤 설치합니다.

---

## 기본 사용 방법

### 1. 서버 추가 및 연결
1. 좌측 사이드바의 **`+`** 버튼 또는 메인 화면의 **`새 서버 추가`** 버튼을 눌러 서버 프로필을 등록합니다.
2. 이름, 호스트/IP, SSH 포트(기본 `22`), RDP 포트(기본 `3389`), 사용자 계정, 인증 방식(`비밀번호` 또는 `SSH 개인키`)을 입력합니다.
3. 서버 목록에서 항목을 클릭해 접속합니다. 연결 중에도 다른 서버를 클릭해 동시에 접속하거나, 사이드바/상단 탭의 **`×`** 버튼으로 연결 시도를 취소할 수 있습니다.

### 2. ProxyJump 설정 (Bastion / 경유 서버)
서버 등록·수정 창에서 `ProxyJump` 옵션을 선택합니다.
- **사용 안 함**: 대상 서버에 직접 SSH 연결합니다.
- **저장된 서버 선택**: 이미 등록된 서버를 경유 호스트로 선택합니다. 경유 서버가 또 다른 경유 서버를 가리키는 다중 홉 체인도 자동으로 해석됩니다.
- **직접 입력**: 경유 서버의 호스트, SSH 포트, 계정, 비밀번호 또는 개인키(파일 경로 / PEM 본문)를 직접 입력합니다.

> **참고**: 경유 서버의 SSH 데몬(`/etc/ssh/sshd_config`)에서 `AllowTcpForwarding yes`(OpenSSH 기본값)가 허용되어 있어야 합니다.

### 3. CLI · SFTP · RDP 전환 및 `lazuli-app` 연동
- 상단 탭 바의 **`CLI`**, **`RDP`**, **`SFTP`**, **`CLI+RDP` / `CLI+SFTP`**(데스크톱 분할 뷰) 버튼으로 화면을 즉시 전환할 수 있습니다.
- SFTP 화면에서는 데스크톱(Windows/macOS)의 파일을 탐색기 영역으로 드래그&드롭해 바로 업로드할 수 있습니다.
- 원격 서버에서 `lazuli-app <실행명령>` 등 OSC 777 시퀀스를 보내면 클라이언트가 감지해 내장 RDP 그래픽 탭으로 자동 전환합니다.

---

## 런처 업데이트

Lazuli Client는 이 저장소의 최신 릴리즈(`latest.json`)와 현재 앱 버전을 비교합니다.

- **자동 확인**: 앱 실행 시 **1회** 백그라운드에서 최신 버전을 확인합니다. 새 버전이 있으면 알림 토스트와 업데이트 버튼(`v<버전> 업데이트`)이 표시됩니다.
- **수동 확인**: 좌측 사이드바 하단의 **`업데이트 확인`** 버튼(또는 사이드바를 닫은 상태의 상단 바 새로고침 아이콘)을 눌러 언제든지 최신 버전을 확인할 수 있습니다.
- **플랫폼별 업데이트 동작**:
  - **Windows 설치형**: 설치 파일(`*-setup.exe`)을 다운로드하고 SHA-256 무결성을 검증한 뒤 설치 마법사를 자동 실행합니다.
  - **Windows 포터블**: 포터블 실행을 자동 감지해 최신 `lazuli-client.exe`를 내려받고, SHA-256 검증 후 현재 실행 파일을 제자리 교체 및 자동 재실행합니다.
  - **macOS**: `.dmg`를 내려받아 SHA-256 검증 후 백그라운드 마운트 → `Lazuli Client.app` 자동 교체 → `xattr -cr` 격리 해제 및 임시 서명 → 자동 재실행까지 진행합니다. *(최초 1회 설치 때만 수동 `xattr -cr`이 필요하며, 쓰기 권한이 부족한 경로에서 실행 중인 경우 `.dmg` 마운트로 폴백합니다.)*
  - **Android**: 브라우저로 최신 `.apk` 다운로드를 열어 설치합니다. *(고정 Release Keystore 서명이 적용된 빌드부터는 기존 데이터와 서버 목록을 유지한 채 바로 덮어쓰기 업데이트가 가능합니다.)*

---

## 문제 해결

- **SSH 연결 시 `SSH authentication rejected by server` 오류**: 계정명/비밀번호 오타 또는 이전에 저장된 비밀번호가 남아 있는지 확인하세요. 서버의 `sshd`에서 `PasswordAuthentication yes`(또는 개인키 인증) 설정을 확인해 주세요.
- **ProxyJump 연결 실패**: 경유 서버에서 대상 서버로의 TCP 도달 가능 여부와 `AllowTcpForwarding yes` 설정을 확인하세요.
- **버그 제보 / 문의**: 문제가 발생한 플랫폼(Windows / macOS / Android), 앱 버전(사이드바 하단 표시), 오류 메시지를 함께 정리해 관리자에게 전달해 주세요.
