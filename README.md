# BD2 Mobile Repacker (Beta)

<p align="center">
  <strong><a href="#한국어">한국어</a></strong> ·
  <strong><a href="#english">English</a></strong>
</p>

<p align="center">
  <a href="https://github.com/Luvencia-dev/BD2-Mobile-Repacker/releases/latest"><strong>Download Latest Version</strong></a>
</p>

---

## 한국어

PC 에서 쓰는 브라운더스트2 Spine 모드를 **안드로이드 폰**의 브라운더스트2에 넣고 빼는 윈도우 프로그램입니다.\
폰과는 USB 케이블(adb)로 연결하고, 언제든 **모드 끄기**로 게임 원본으로 되돌릴 수 있습니다.\
비공식 팬 메이드 도구이며 게임사와 관계가 없습니다.\
설치하면 아래 [안내 · 면책](#disclaimer-ko)에 동의한 것으로 봅니다.

**최근 변경** — [자세히](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/releases/latest)
- **v1.0.3 (베타):** 12월 31일 업데이트에 대응

### 주요 기능

| 버튼 | 기능 |
|---|---|
| **모드 적용** | PC 모드 폴더의 모드를 폰 게임 파일에 맞게 바꿔 넣음 · 다음부터는 바뀐 모드만 다시 |
| **모드 끄기 (게임 원본으로)** | 넣은 모드를 모두 빼고 원본으로 되돌림 · 폰에 모드 파일을 남겨 두거나 지울 수 있음 |
| **모드 다시 켜기** | 남겨 둔 모드 파일로 준비 작업 없이 바로 다시 켬 |
| **버전 · 폰 고르기** | 한 폰에 구글 플레이 · 원스토어 버전이 모두 있거나 폰이 여러 대일 때 고름 |

- 설치가 필요 없는 포터블 ZIP 입니다(윈도우 10 · 11, 64비트).
- 인터넷(게임 서버 포함)에 접속하지 않습니다. 폰에 받아 둔 게임 파일을 그대로 씁니다.
- PC 의 모드 폴더는 읽기만 하고 바꾸지 않습니다.
- Spine 4.2 용 모드만 넣습니다(4.1 용 등은 '건너뛴 모드'에 까닭과 함께 나옵니다).
- 모드의 음성 파일과, 새 도구 · 새 단계처럼 PC 에서만 되는 기능은 넣지 않습니다.
- 스토어 버전에 따라 달라지는 그림(V1 · V2 · V3)이 함께 든 모드는 어느 스토어 버전에서나 V3 그림이 나오게 넣습니다(V1 만 고친 모드는 V1 그림으로).

### 준비물
1. 윈도우 10 · 11 (64비트) PC
2. 안드로이드 폰과 **데이터 전송이 되는** USB 케이블
3. 폰의 **USB 디버깅** 켜기 — 설정 → 휴대전화 정보 → 소프트웨어 정보 → '빌드번호' 7번 누름 → 설정 맨 아래 '개발자 옵션' → 'USB 디버깅'
4. 구글 **adb**(Android SDK Platform-Tools) — 프로그램에 들어 있지 않습니다. 프로그램 창의 '구글 adb 공식 다운로드'에서 받아 바탕 화면 · 다운로드 · 문서 폴더에 풀면 저절로 찾습니다.
5. 폰에서 게임을 한 번 켜 다운로드를 끝내 두기(폰에 받아진 게임 파일에만 모드를 넣을 수 있습니다)

### 설치 · 실행
1. [Releases](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/releases/latest) 에서 `BD2_Mobile_Repacker_….zip` 을 받습니다.
2. ZIP 을 마우스 오른쪽 단추로 누름 → **속성** → 아래쪽 **차단 해제**에 체크 → 확인.
3. 바탕 화면 · 다운로드 · 문서 폴더 등 원하는 곳에 풉니다.\
   *('C:\Program Files' 같은 곳에 풀면 작업 파일을 만들 수 없어 켜지지 않습니다)*
4. 풀린 폴더의 `BD2 Mobile Repacker.bat` 을 더블클릭합니다.
5. 창이 **1 폰 연결 → 2 모드 폴더 → 3 모드 적용** 순서로 안내합니다.

켤 때 'C++ 런타임이 필요합니다' 창이 뜨면, 창의 버튼으로 마이크로소프트 공식 페이지를 열어 Visual C++ 재배포 패키지 X64 버전을 설치한 뒤 다시 켜 주세요.\
자세한 사용법은 ZIP 안의 `README.txt` 에 있습니다.

### 모드 더하기 · 빼기
- **더하기:** **모드 적용**은 지정한 폴더의 모드를 폰에 더합니다. 폴더에 없는 모드는 폰에 그대로 남습니다.
- **빼기:** PC 의 모드 폴더에서 지운 뒤 **모드 적용**을 누르고, 확인 창에서 **폴더에 없는 모드 빼기**를 고릅니다. 모두 빼려면 **모드 끄기**를 누릅니다.

### 업데이트 · 제거
- **업데이트:** 새 ZIP 을 풀고 모드 폴더를 지정한 뒤 **모드 적용**을 누릅니다(쓰던 버전에서 모드를 끄지 않아도 됩니다).\
  게임이 업데이트되면 바뀐 파일의 모드는 꺼집니다('N개 다시 적용 필요'). 그때는 **모드 적용**을 한 번 더 누르세요.
- **제거:** '모드를 끌 때 폰에 모드 파일을' **지우기**를 고르고 **모드 끄기**로 폰을 게임 원본으로 되돌린 뒤 프로그램 폴더를 지웁니다.\
  *(처음 값인 **남겨 두기**로 껐다면 **남긴 모드 파일 지우기**를 한 번 눌러 폰에 남은 모드 파일을 지워 주세요)*\
  PC 작업 파일은 프로그램 폴더 안 `data` 폴더에만 있습니다.

### 문의
- 질문 · 제안은 [Discussions](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/discussions), 버그는 [Issues](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/issues) 에 남겨 주세요.\
  창 아래 **기록 복사**를 누르면 프로그램 · 폰 정보와 기록이 복사되니 그대로 붙여 주시면 도움이 됩니다(올리기 전에 `C:\Users\이름` 같은 경로가 있으면 지워 주세요).

<a id="disclaimer-ko"></a>
### 안내 · 면책

설치하거나 사용하면 아래 내용에 동의한 것으로 봅니다.
- 개인이 만든 **비공식 팬 메이드 도구**(베타)입니다.\
  게임사(**NEOWIZ · GAMFSN**)와 관계가 없고 승인 · 지원을 받지 않습니다.
- 폰에 저장된 게임 파일을 바꾸는 외부 도구라 게임 이용약관과 맞지 않을 수 있으니, 사용은 본인 판단으로 해 주세요.\
  게임사의 요청이 있으면 기능을 빼거나 배포를 멈출 수 있습니다.
- **이 도구로 생긴 문제(계정 · 게임 자료 · 폰 · 컴퓨터 등)는 제작자가 책임지거나 보상하지 않습니다.**\
  있는 그대로(AS IS) 제공되며 어떤 보증도 하지 않습니다.
- 업데이트 · 지원 · 배포는 개발자 사정에 따라 예고 없이 멈출 수 있습니다.
- 공식 배포처는 이 저장소의 Releases 하나뿐입니다.\
  다른 곳에 올라온 파일은 변조되었을 수 있습니다.
- 다른 사람이 만든 모드 파일의 내용과 권리는 그 제작자에게 있습니다.
- 이 안내는 예고 없이 바뀔 수 있으며, 이 저장소의 최신 README 를 기준으로 합니다(번역이 다르면 한국어 우선).

**저작권:** © 2026 Luvencia-dev — 개인 · 비상업적 사용만 허용, 재배포 · 수정판 배포 · 판매 금지([LICENSE](LICENSE)).\
Brown Dust 2 의 모든 권리는 **NEOWIZ / GAMFSN** 에 있으며, 배포 파일에 게임 파일과 adb 는 들어 있지 않습니다(함께 든 라이브러리의 고지는 ZIP 안 `LICENSES` 폴더에 있습니다).

---

## English

A Windows program that puts the Spine mods you use on PC into Brown Dust 2 on your **Android phone**, and takes them out again.\
It talks to the phone over a USB cable (adb), and **Turn Mods Off** brings the game back to its original files at any time.\
An unofficial fan-made tool, not affiliated with the game company.\
By installing it, you agree to the [Notice & Disclaimer](#disclaimer-en) below.

**Recent changes** — [details](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/releases/latest)
- **v1.0.3 (Beta):** Updated for the December 31 game update

### Features

| Button | What it does |
|---|---|
| **Apply Mods** (모드 적용) | Converts the mods in your PC mods folder to the phone's game files and puts them in · later runs redo only changed mods |
| **Turn Mods Off** (모드 끄기 (게임 원본으로)) | Takes every mod out and restores the original files · mod files can be kept on the phone or removed |
| **Turn Mods Back On** (모드 다시 켜기) | Turns kept mod files back on right away, with no preparation |
| **Version · phone choice** | Pick the Google Play or ONE store version when a phone has both, or a phone when several are connected |

- A portable ZIP, no installation (Windows 10 · 11, 64-bit).
- It does not connect to the internet (the game's servers included); it uses the game files already downloaded on your phone.
- Your PC mods folder is only read, never changed.
- Only Spine 4.2 mods go in (others, such as 4.1, are listed under 'Skipped mods' with the reason).
- Voice files, and features that work only on PC such as new tools or stages, are not put in.
- Mods that hold the art of several store versions (V1 · V2 · V3) go in so that the V3 art shows on any of them (the V1 art, when only that was changed).

The program window is in Korean only for now; Korean button names are given in brackets.

### What you need
1. A Windows 10 · 11 (64-bit) PC
2. An Android phone and a USB cable **that carries data**
3. **USB debugging** on the phone — Settings → About phone → Software information → tap 'Build number' 7 times → 'Developer options' at the bottom of Settings → 'USB debugging'
4. Google **adb** (Android SDK Platform-Tools) — not included. Download it from the button in the program window and unzip it on the Desktop, in Downloads or in Documents; the program finds it there.
5. Start the game on the phone once and let its download finish (mods can only go into game files that are on the phone)

### Install · run
1. Download `BD2_Mobile_Repacker_….zip` from [Releases](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/releases/latest).
2. Right-click the ZIP → **Properties** → tick **Unblock** at the bottom → OK.
3. Unzip it wherever you like, such as the Desktop, Downloads or Documents.\
   *(In a place such as 'C:\Program Files' it cannot create its work files and will not start.)*
4. Double-click `BD2 Mobile Repacker.bat` in the unzipped folder.
5. The window guides you through **1 Phone → 2 Mods folder → 3 Apply mods**.

If a window says the C++ runtime is needed, use its button to open Microsoft's official page, install the Visual C++ Redistributable X64, and start the program again.\
Full instructions (Korean) are in `README.txt` inside the ZIP.

### Adding · removing mods
- **Add:** **Apply Mods** adds the mods in the chosen folder. Mods that are not in it stay on the phone.
- **Remove:** Delete the mod from your PC mods folder, press **Apply Mods** and choose **폴더에 없는 모드 빼기** (take out mods not in the folder) in the question window. To remove them all, use **Turn Mods Off**.

### Update · Uninstall
- **Update:** Unzip the new ZIP, choose your mods folder and press **Apply Mods** (no need to turn mods off in the old version first).\
  After a game update, mods in changed files are switched off ('N need re-applying'); press **Apply Mods** once more.
- **Uninstall:** Choose **지우기** (remove) for the mod files and use **Turn Mods Off** to restore the phone's original game files, then delete the program folder.\
  *(If you turned mods off with the default **남겨 두기** (keep), press **남긴 모드 파일 지우기** (remove kept mod files) once to clear them from the phone.)*\
  The PC work files live only in the `data` folder inside the program folder.

### Contact
- Questions and ideas go to [Discussions](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/discussions), bugs to [Issues](https://github.com/Luvencia-dev/BD2-Mobile-Repacker/issues).\
  The **Copy log** button at the bottom of the window copies the program and phone details with the log — pasting that helps a lot (before posting, remove paths like `C:\Users\YourName`).

<a id="disclaimer-en"></a>
### Notice & Disclaimer

By installing or using this tool, you agree to the following.
- This is an **unofficial fan-made tool** (beta) made by an individual.\
  It is not affiliated with, endorsed by or supported by the game company (**NEOWIZ · GAMFSN**).
- It changes game files stored on your phone; as an external tool, it may not be in line with the game's Terms of Service, so please use it at your own discretion.\
  If the game company asks, features may be removed or distribution may stop.
- **The author is not responsible for, and does not compensate for, problems caused by this tool (account, game data, phone, computer and so on).**\
  It is provided "AS IS", without any warranty.
- Updates, support and distribution may stop without notice depending on the developer's circumstances.
- The only official download is this repository's Releases.\
  Files uploaded elsewhere may have been modified.
- Mod files made by other people belong to their makers, including their content and rights.
- This notice may change without notice; the latest README in this repository applies (if translations differ, the Korean text prevails).

**Copyright:** © 2026 Luvencia-dev — personal, non-commercial use only; no redistribution, modified versions or selling ([LICENSE](LICENSE)).\
All rights to Brown Dust 2 belong to **NEOWIZ / GAMFSN**; the release includes no game files and no adb (notices for the bundled libraries are in the `LICENSES` folder inside the ZIP).
