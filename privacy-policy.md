---
title: "Privacy Policy — Local LLM Tycoon"
---

> Other languages: [日本語](ja/privacy-policy) · [繁體中文](zh-tw/privacy-policy) · [Deutsch](de/privacy-policy) · [Français](fr/privacy-policy) · [Español](es/privacy-policy)

# Privacy Policy — Local LLM Tycoon

**Publisher:** One More Box ("we", "us")
**Effective date:** December 27, 2026
**Contact:** onemoreboxplz@gmail.com · 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea

This policy explains what happens to your data when you play "Local LLM Tycoon", an online idle/tycoon game for Android (Google Play) and iPhone (test version on Apple TestFlight). We keep it short and plain.

## 1. The short version
- You sign in with Google Play Games or with your Google account. If you use your Google account, Google also sends a sign-in token that contains your email address, name and profile picture link. It is used only to check the sign-in; the game does not store those details. Our game server (Unity Gaming Services) gives your account a player ID.
- You can also sign in with Apple. On iPhone this is the only way. We do not ask Apple for your name or email address. We receive only a user number that stands for your Apple account and a token for ending the connection. Of the number, our server keeps just part of a one-way hash.
- The game needs an internet connection. Your progress is kept on your device and on our game server, so it can be restored on a new device and checked for cheating.
- Our server checks uploaded progress for cheating. If something looks wrong, your progress goes back to the last checked save and you see a warning. No account is suspended automatically: a person looks at the record first and decides. You can appeal by email with the case number shown in the notice.
- Purchases are handled by Google Play. We check each purchase with Google and keep order records. We never see your card details.
- Ads are served by Google AdMob, which may collect device data (section 5).
- We use no analytics SDK and we do not sell personal data.
- Rankings are optional. If you join, other players see the name you picked and your score. You can leave at any time.
- You can delete your account in the game: More > Settings > Delete account.

## 2. Data we process

| Data | Why | Where it is kept |
|---|---|---|
| Google Play Games or Google account identifier, received at sign-in, and the Unity player ID linked to it | Sign-in, restoring your progress, support (the player ID is shown in Settings) | Unity Authentication |
| Sign in with Apple, only if you use it: part of a one-way hash of your Apple user number | Open the same game for the same Apple account | Unity Authentication |
| Sign in with Apple, only if you use it: a token from Apple | End the connection with Apple when you delete your account | Unity Cloud Save (an area only our server can read) |
| Sign in with Apple, on iPhone only: your Apple user number | Check at the start of the game that you have not ended the connection | Your device only |
| Game save: progress, in-game currencies, items, purchase entitlements, a log of chip grants, play-time and clock checks | Cloud save and restore, cheat detection | Your device and Unity Cloud Save (an area players cannot write to directly) |
| Device check: whether you play on Android or iPhone and, on Android only, the fingerprint (SHA-256) of the app's signing certificate and the name of the app store that installed the game | Detect modified or unofficial copies of the game | Inside the game save |
| Device session: an app install ID (a random value created when the game is installed, not a hardware ID) and the device model name | Let one account play on one device at a time and tell you which device it is playing on (app functionality, security) | Your device (the install ID only) and Unity Cloud Save (an area players cannot write to directly) |
| Cheat-check records: type and time of detected violations, warning count, suspension status, highest income rate seen, key figures of your last 20 uploads (money, chips, play time) | Fair play, account suspension | Unity Cloud Save |
| Cheat-check case, only when a save looks wrong: the player ID, key figures of about 20 uploads before it and up to 10 after it, the chip entries of that upload, purchases and claimed rewards of the 48 hours before (product and time), app version, installer, signing certificate prefix, device model and part of the session ID, our decision and a note | So that a person can check what happened before deciding, and correct mistakes | Unity Cloud Save (an area only our server can read) |
| Purchase records: product, order ID, purchase time, a one-way hash of the purchase token, verification result | Deliver purchases once, prevent fraud, handle refunds | Unity Cloud Save and Cloud Code. The purchase token is sent to Google Play only to verify the purchase; we keep only its hash. |
| Live-ops records: redeemed coupons, mail and event rewards you claimed | Deliver rewards once | Unity Cloud Save |
| Rankings, only if you join: the name you pick (it does not have to be your real name), your daily and weekly scores, your places and prizes | Show the rankings, deliver prizes, check scores for cheating. **Other players can see your name and your score.** They never see your account or player ID | Unity Cloud Save (an area only our server can write to) |
| Settings: language, volume, vibration, frame rate | Remember your settings | Your device only |
| iPhone test version (TestFlight): crash logs, how often you use the test version, device model and iOS version, and the feedback and screenshots you send | Find and fix problems | Apple collects this and shows it to us in App Store Connect |

**What we do not collect:** your phone number, contacts, precise location, photos, or microphone or camera data. Your name and email address are not kept in the game or in your save; they only pass through, inside the sign-in token, when you use your Google account (section 1). We do not ask Apple for them. If you join the iPhone test through the public TestFlight link, we do not see your name or email address, unless you enter your email address when you send feedback.

Pictures you take with the photo button in the game are made on your device and saved in its gallery (the Photos app on iPhone). They leave your device only when you press Share, and they go to the app you choose; we do not receive them.

## 3. Service providers
- **Unity Technologies** (Unity Gaming Services: Authentication, Cloud Save, Cloud Code) runs our game server and stores the data in section 2 on our behalf.
- **Google** provides Google Play Games and Google account sign-in, Google Play Billing and purchase verification (Google Play Developer API), and AdMob ads.
- **Apple** provides Sign in with Apple and, for the iPhone test version, TestFlight. In TestFlight, Apple collects crash logs, usage information and your feedback and passes them on to us. Details: [TestFlight & Privacy](https://www.apple.com/legal/privacy/data/en/test-flight/).
- **GitHub** (GitHub Pages) hosts our web pages. One of them takes you back to the game after you sign in with Apple on Android. Like any web request, this shows GitHub your IP address. The sign-in code from Apple is not sent to GitHub, and the page stores nothing.
- **Google Firebase Cloud Messaging** (Android only) delivers notices from the developer, only if you turned on news notifications. Your phone gets a Firebase registration token and joins a topic for your language; Google keeps this token to deliver the notices. We do not receive it and nothing else about you is sent. Turning the notifications off leaves the topic.
- **Time check:** to stop clock cheating, the game reads the current time from the response header of a Google or Cloudflare web address. Like any web request this shows them your IP address; no game data is sent and we receive nothing from it.

Each provider processes data under its own privacy policy and terms. We share data with them only as needed for the purposes above.

## 4. Payments
In-app purchases are processed by Google Play Billing under Google's privacy policy. We never receive your card or payment details. The iPhone version has no purchases at the moment. Virtual currency ("Chips") and in-game cash have no real-world value and cannot be exchanged for money. If a purchase is refunded or cancelled, the items it delivered may be removed from the game.

## 5. Ads
**Right now ads are closed:** since version 1.1.0 (build 17) the game does not start the ad service, so this section applies only to older versions and after we reopen ads. We will say so in the game or on the store page before that.

We show rewarded ads through Google AdMob. Google may collect, under its own policies: your device advertising ID, device and OS information, IP address, approximate location, and ad interaction data. The "ad-free" purchases let you get ad rewards without watching ads.

**Your choices:**
- **Android:** Settings > Google > Ads (or Settings > Privacy > Ads): reset or delete your advertising ID and opt out of ad personalization.
- **EEA/UK:** we show a consent form (Google UMP) where required. You can change your choice at any time in More > Settings > "Privacy / Ad consent", or by contacting us.

## 6. Retention and deletion
- **Account, save and cheat-check records:** kept while your account exists. When you delete your account (More > Settings > Delete account, or by emailing us), your Unity account is deleted and Unity deletes the data linked to it, including your cloud save, following Unity's deletion process. The game also removes its copy from your device. Deletion is permanent: chips, pets and other items in that account cannot be restored.
- **Sign in with Apple:** the hash and the token are kept while your account exists. When you delete your account in the game, we ask Apple to end the connection and delete the token. If that does not work, or if you asked us by email, end it yourself: account.apple.com > Sign-In & Security > Sign in with Apple. You can also end it there at any time.
- **TestFlight (iPhone test version):** Apple keeps your feedback for one year, and crash logs and usage information until problems are solved, under its own privacy terms.
- **Rankings:** if you leave the ranking or delete your account, your name and your scores of the open days and weeks are taken out of the tables. Your own records are cleared when your ranking is next opened or updated: daily scores after about 3 weeks, results after 30 days, weekly totals after about 5 weeks. The tables of a week are deleted about 4 weeks later. A name that breaks our rules may be removed by us.
- **Cheat-check cases:** once 90 days have passed since the last entry, they are deleted the next time our case list is opened or updated. They are stored apart from your account, so deleting the account does not remove them at once; you can ask us to delete them.
- **Purchase records** (order ID, product, time, refund status): kept for 5 years, even after account deletion, as required for records of contracts, payment and supply under Korea's Act on Consumer Protection in Electronic Commerce. Records of consumer complaints or disputes are kept for 3 years. After that they are deleted.
- **Settings on your device:** removed when you uninstall the game.

## 7. Your rights
Depending on where you live, you may have rights to access, correct, delete, restrict or port your personal data, to object to processing, and to withdraw consent:
- **EU/UK (GDPR):** the rights above, plus the right to complain to your data protection authority. We process game and account data to provide the game you asked for (contract), and cheat-check and purchase records for fair play, fraud prevention and legal record keeping (legitimate interests and legal obligation).
- **California (CCPA/CPRA):** the right to know, delete, correct, and opt out of "sale" or "sharing" of personal information. We do not sell personal data; our ad provider may "share" advertising data, and you can opt out as described in section 5.
- **Korea (PIPA):** the right to access, correct, delete and suspend processing of your personal information.

You can delete your account yourself in Settings. For anything else, contact us at onemoreboxplz@gmail.com and include the player ID shown in Settings. We will respond within the time required by law.

## 8. International transfers
Unity, Google, Apple and GitHub may process data in countries other than yours (for example the United States or EU countries). They provide safeguards under their own terms, such as standard contractual clauses.

## 9. Security
Data travels to Unity's servers over encrypted connections. Saves are sealed against tampering, and the server keeps the authoritative copy in an area players cannot write to. No method is 100% secure, so we cannot guarantee absolute security.

## 10. Children
This game is for a general audience and is not directed to children under 13 (COPPA) or under 14 in Korea. We do not knowingly collect personal data from them. If you believe a child's data has reached us, contact onemoreboxplz@gmail.com and we will delete it.

## 11. Changes to this policy
We may update this policy. We will change the effective date and, for significant changes, post a notice in the game or on the store page.

## 12. Contact
One More Box — onemoreboxplz@gmail.com — 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea

---

# 개인정보 처리방침 — Local LLM Tycoon

**배포사:** One More Box ("당사")
**시행일:** 2026년 12월 27일
**문의:** onemoreboxplz@gmail.com · 부산광역시 사상구 가야대로284번길 12, 3-105

이 방침은 안드로이드(Google Play)와 iPhone(Apple TestFlight 테스트 버전)용 온라인 방치형/타이쿤 게임 "Local LLM Tycoon"을 플레이할 때 데이터가 어떻게 다뤄지는지 설명합니다. 쉽고 짧게 작성했습니다.

## 1. 요약
- Google Play 게임즈 또는 Google 계정으로 로그인합니다. Google 계정을 쓰면 이메일 주소, 이름, 프로필 사진 주소가 든 로그인 확인 정보도 Google에서 받습니다. 이 정보는 로그인을 확인하는 데만 쓰며, 게임은 저장하지 않습니다. 당사의 게임 서버(Unity Gaming Services)가 계정에 플레이어 ID를 부여합니다.
- Apple 계정으로도 로그인할 수 있습니다. iPhone에서는 이 방법만 씁니다. Apple에 이름과 이메일 주소를 요청하지 않습니다. 받는 것은 Apple 계정을 나타내는 사용자 번호와 연결을 끊을 때 쓰는 토큰뿐입니다. 당사 서버에는 사용자 번호를 되돌릴 수 없게 바꾼 값의 일부만 저장합니다.
- 게임은 인터넷 연결이 필요합니다. 진행 상황은 기기와 당사 게임 서버에 함께 저장되어, 새 기기에서 복원하고 부정행위를 확인하는 데 쓰입니다.
- 서버는 업로드된 진행 상황에서 부정행위를 검사합니다. 이상한 점이 있으면 마지막으로 확인된 저장으로 되돌리고 경고를 보여 줍니다. 계정을 자동으로 정지하지 않으며, 담당자가 기록을 직접 확인한 뒤 결정합니다. 안내에 적힌 사건 번호로 이메일 이의 제기를 할 수 있습니다.
- 결제는 Google Play가 처리합니다. 당사는 결제마다 Google에 확인하고 주문 기록을 보관하며, 카드 정보는 받지 않습니다.
- 광고는 Google AdMob이 제공하며, 기기 정보를 수집할 수 있습니다(5항).
- 분석(애널리틱스) SDK는 사용하지 않으며, 개인정보를 판매하지 않습니다.
- 순위 참가는 선택입니다. 참가하면 직접 정한 이름과 점수가 다른 이용자에게 보입니다. 언제든 나갈 수 있습니다.
- 게임 안에서 계정을 삭제할 수 있습니다: 더보기 > 환경설정 > 계정 삭제.

## 2. 처리하는 정보

| 정보 | 목적 | 보관 위치 |
|---|---|---|
| 로그인 때 받는 Google Play 게임즈 또는 Google 계정 식별자와 이에 연결된 Unity 플레이어 ID | 로그인, 진행 상황 복원, 고객 지원(플레이어 ID는 환경설정에 표시) | Unity Authentication |
| Apple 로그인(쓰는 경우만): Apple 사용자 번호를 되돌릴 수 없게 바꾼 값(해시)의 일부 | 같은 Apple 계정이면 같은 게임을 열기 | Unity Authentication |
| Apple 로그인(쓰는 경우만): Apple이 준 토큰 | 계정을 삭제할 때 Apple과의 연결 끊기 | Unity Cloud Save(당사 서버만 읽을 수 있는 영역) |
| Apple 로그인(iPhone만): Apple 사용자 번호 | 게임을 켤 때 연결을 끊지 않았는지 확인 | 기기에만 저장 |
| 게임 세이브: 진행 상황, 게임 내 재화, 아이템, 구매 권리, 칩 지급 기록, 플레이 시간과 시계 검사 값 | 클라우드 저장·복원, 부정행위 검사 | 기기와 Unity Cloud Save(플레이어가 직접 쓸 수 없는 영역) |
| 기기 검사 정보: 안드로이드인지 iPhone인지, 그리고 안드로이드에서만 앱 서명 인증서의 지문(SHA-256)과 게임을 설치한 앱 스토어 이름 | 변조되었거나 비공식 경로로 배포된 게임 확인 | 게임 세이브 안 |
| 기기 세션 정보: 앱 설치 ID(게임 설치 때 만든 무작위 값, 하드웨어 ID 아님), 기기 모델명 | 한 계정이 한 번에 한 기기에서만 플레이하도록 관리하고, 어느 기기에서 플레이 중인지 안내(앱 기능, 보안) | 기기(설치 ID만)와 Unity Cloud Save(플레이어가 직접 쓸 수 없는 영역) |
| 부정행위 검사 기록: 확인된 위반의 종류와 시각, 경고 횟수, 정지 여부, 관측된 최고 수익 속도, 최근 저장 20회의 주요 수치(돈, 칩, 플레이 시간) | 공정한 플레이, 계정 정지 | Unity Cloud Save |
| 부정행위 확인 사건(저장이 이상해 보일 때만): 플레이어 ID, 직전 저장 약 20회와 직후 저장 최대 10회의 주요 수치, 그 저장의 칩 내역, 직전 48시간의 구매와 받은 보상(상품과 시각), 앱 버전, 설치 경로, 서명 인증서 앞부분, 기기 모델명과 세션 ID 일부, 당사의 결정과 메모 | 담당자가 상황을 확인한 뒤 결정하고, 잘못된 경고를 바로잡기 위함 | Unity Cloud Save(당사 서버만 읽을 수 있는 영역) |
| 구매 기록: 상품, 주문 ID, 구매 시각, 구매 토큰의 단방향 해시, 검증 결과 | 구매 상품을 한 번만 지급, 부정 결제 방지, 환불 처리 | Unity Cloud Save와 Cloud Code. 구매 토큰은 결제 확인을 위해 Google Play에만 보내며, 당사는 해시만 보관합니다. |
| 운영 기록: 사용한 쿠폰, 받은 우편·이벤트 보상 | 보상을 한 번만 지급 | Unity Cloud Save |
| 순위(참가한 경우만): 직접 정한 이름(실명이 아니어도 됩니다), 매일·매주 점수, 등수와 보상 | 순위 표시, 보상 지급, 점수 부정행위 확인. **이름과 점수는 다른 이용자에게 보입니다.** 계정과 플레이어 ID는 보이지 않습니다 | Unity Cloud Save(당사 서버만 쓸 수 있는 영역) |
| 설정: 언어, 음량, 진동, 프레임 레이트 | 설정 기억 | 기기에만 저장 |
| iPhone 테스트 버전(TestFlight): 오류 기록, 테스트 버전을 쓴 횟수, 기기 모델과 iOS 버전, 보내 주신 의견과 스크린샷 | 문제를 찾아 고치기 | Apple이 모아 App Store Connect에서 당사에 보여 줍니다 |

**수집하지 않는 정보:** 전화번호, 연락처, 정밀 위치, 사진, 마이크·카메라 데이터. 이름과 이메일 주소는 게임이나 세이브에 저장하지 않으며, Google 계정으로 로그인할 때 로그인 확인 정보에 담겨 전달되기만 합니다(1항). Apple에는 요청하지 않습니다. 공개 TestFlight 링크로 iPhone 테스트에 참여하면 이름과 이메일 주소가 당사에 보이지 않습니다. 의견을 보낼 때 이메일 주소를 직접 적은 경우만 보입니다.

게임의 사진 버튼으로 찍은 그림은 기기에서 만들어져 기기의 갤러리(iPhone은 사진 앱)에 저장됩니다. 공유 버튼을 누를 때만 기기 밖으로 나가며, 이용자가 고른 앱으로 전달됩니다. 당사는 받지 않습니다.

## 3. 수탁·제공 업체
- **Unity Technologies**(Unity Gaming Services: Authentication, Cloud Save, Cloud Code)가 당사의 게임 서버를 운영하며, 2항의 정보를 당사를 대신해 보관합니다.
- **Google**은 Google Play 게임즈와 Google 계정 로그인, Google Play 결제와 결제 확인(Google Play Developer API), AdMob 광고를 제공합니다.
- **Apple**은 Apple 로그인과, iPhone 테스트 버전을 위한 TestFlight를 제공합니다. TestFlight에서는 Apple이 오류 기록, 사용 정보, 보내 주신 의견을 모아 당사에 전달합니다. 자세한 내용: [TestFlight 및 개인정보 보호(영어)](https://www.apple.com/legal/privacy/data/en/test-flight/).
- **GitHub**(GitHub Pages)는 당사의 웹페이지를 운영합니다. 안드로이드에서 Apple로 로그인한 뒤 게임으로 돌려보내는 페이지도 여기에 있습니다. 일반 웹 요청처럼 IP 주소가 GitHub에 전달됩니다. Apple이 준 로그인 코드는 GitHub에 보내지 않으며, 이 페이지는 아무것도 저장하지 않습니다.
- **Google Firebase 클라우드 메시징**(안드로이드만)은 소식 알림을 켠 경우에만 개발자 공지를 전달합니다. 폰은 Firebase 등록 토큰을 받고 내 언어의 공지 주제에 가입하며, Google이 공지 전달을 위해 이 토큰을 보관합니다. 당사는 토큰을 받지 않고 다른 정보도 보내지 않습니다. 알림을 끄면 주제에서 빠집니다.
- **시간 확인:** 시계 조작을 막기 위해 게임은 Google 또는 Cloudflare 웹 주소의 응답 헤더에서 현재 시각을 읽습니다. 일반 웹 요청처럼 IP 주소가 해당 업체에 전달되며, 게임 정보는 보내지 않고 당사가 받는 정보도 없습니다.

각 업체는 자체 개인정보 처리방침과 약관에 따라 정보를 처리합니다. 당사는 위 목적에 필요한 범위에서만 정보를 제공합니다.

## 4. 결제
인앱 결제는 Google Play 결제가 Google의 개인정보 처리방침에 따라 처리합니다. 당사는 카드 및 결제 정보를 받지 않습니다. iPhone 버전에는 지금 결제가 없습니다. 가상 화폐("칩")와 게임 내 현금은 현실 가치가 없으며 현금으로 교환할 수 없습니다. 결제가 환불되거나 취소되면 그 결제로 지급된 아이템이 게임에서 회수될 수 있습니다.

## 5. 광고
**지금은 광고를 닫아 두었습니다.** 버전 1.1.0(빌드 17)부터 게임은 광고 서비스를 시작하지 않으므로, 이 항은 이전 버전과 광고를 다시 연 뒤에만 적용됩니다. 다시 열기 전에 게임 또는 스토어 페이지에 알립니다.

당사는 Google AdMob을 통해 보상형 광고를 표시합니다. Google은 자체 정책에 따라 기기 광고 ID, 기기·OS 정보, IP 주소, 대략적인 위치, 광고 상호작용 데이터를 수집할 수 있습니다. "광고 제거" 상품을 구매하면 광고를 보지 않고 광고 보상을 받을 수 있습니다.

**선택 방법:**
- **안드로이드:** 설정 > Google > 광고(또는 설정 > 개인정보 보호 > 광고)에서 광고 ID를 재설정·삭제하고 맞춤 광고를 거부할 수 있습니다.
- **EEA/영국:** 필요한 경우 동의 양식(Google UMP)을 표시합니다. 더보기 > 환경설정 > "개인정보·광고 동의"에서 언제든 선택을 바꿀 수 있고, 당사에 문의하셔도 됩니다.

## 6. 보관 및 삭제
- **계정, 세이브, 부정행위 검사 기록:** 계정이 있는 동안 보관합니다. 계정을 삭제하면(더보기 > 환경설정 > 계정 삭제, 또는 이메일 요청) Unity 계정이 삭제되고, Unity는 삭제 절차에 따라 클라우드 세이브를 포함해 그 계정에 연결된 정보를 삭제합니다. 게임은 기기에 있는 사본도 지웁니다. 삭제는 영구적이며, 그 계정의 칩·반려동물·아이템은 복구할 수 없습니다.
- **Apple 로그인:** 바꾼 값과 토큰은 계정이 있는 동안 보관합니다. 게임에서 계정을 삭제하면 당사가 Apple에 연결을 끊어 달라고 요청하고 토큰을 삭제합니다. 연결이 끊기지 않았거나 이메일로 삭제를 요청하셨다면 직접 끊어 주세요: account.apple.com > 로그인 및 보안 > Apple로 로그인. 이곳에서 언제든 끊을 수도 있습니다.
- **TestFlight(iPhone 테스트 버전):** Apple이 자체 방침에 따라 의견은 1년, 오류 기록과 사용 정보는 문제가 해결될 때까지 보관합니다.
- **순위:** 순위에서 나가거나 계정을 삭제하면 아직 열려 있는 날과 주의 순위표에서 이름과 점수를 뺍니다. 본인의 기록은 다음에 순위를 열거나 갱신할 때 정리됩니다: 매일 점수는 약 3주, 결과는 30일, 주간 합계는 약 5주 뒤. 한 주의 순위표는 약 4주 뒤에 삭제합니다. 규칙에 어긋나는 이름은 당사가 지울 수 있습니다.
- **부정행위 확인 사건:** 마지막 기록 후 90일이 지나면, 당사가 사건 목록을 다음에 열거나 갱신할 때 삭제합니다. 계정과 따로 보관하므로 계정을 삭제해도 바로 지워지지 않으며, 삭제를 요청할 수 있습니다.
- **구매 기록**(주문 ID, 상품, 시각, 환불 상태): 「전자상거래 등에서의 소비자보호에 관한 법률」에 따른 계약·결제·공급 기록 보존 의무에 따라 계정을 삭제한 뒤에도 5년간 보관하고, 소비자 불만 또는 분쟁 처리 기록은 3년간 보관한 후 삭제합니다.
- **기기의 설정:** 게임을 삭제하면 함께 삭제됩니다.

## 7. 이용자의 권리
거주 지역에 따라 개인정보의 열람, 정정, 삭제, 처리 제한, 이동을 요구하거나 처리에 반대하고 동의를 철회할 권리가 있을 수 있습니다.
- **EU/영국(GDPR):** 위 권리 및 관할 개인정보 감독기관에 민원을 제기할 권리. 당사는 이용자가 요청한 게임을 제공하기 위해(계약) 게임·계정 정보를, 공정한 플레이·부정 결제 방지·법정 기록 보존을 위해(정당한 이익, 법적 의무) 부정행위 검사 기록과 구매 기록을 처리합니다.
- **캘리포니아(CCPA/CPRA):** 알 권리, 삭제·정정 권리, 개인정보의 "판매" 또는 "공유" 거부권. 당사는 개인정보를 판매하지 않으며, 광고 업체의 광고 데이터 "공유"는 5항에 따라 거부할 수 있습니다.
- **한국(개인정보 보호법):** 개인정보의 열람, 정정, 삭제, 처리정지를 요구할 권리

계정 삭제는 환경설정에서 직접 할 수 있습니다. 그 밖의 요청은 환경설정에 표시된 플레이어 ID와 함께 onemoreboxplz@gmail.com으로 보내 주세요. 법에서 정한 기간 내에 답변드립니다.

## 8. 국외 이전
Unity, Google, Apple, GitHub은 이용자의 국가 밖(예: 미국, EU 국가)에서 정보를 처리할 수 있습니다. 각 업체는 표준계약조항 등 자체 약관에 따른 보호 조치를 제공합니다.

## 9. 보안
정보는 암호화된 연결로 Unity 서버에 전송됩니다. 세이브는 변조 방지 처리가 되어 있고, 서버는 기준이 되는 사본을 플레이어가 직접 쓸 수 없는 영역에 보관합니다. 완벽한 보안은 존재하지 않으므로 절대적인 안전을 보장할 수는 없습니다.

## 10. 아동
이 게임은 일반 이용자를 대상으로 하며, 만 13세 미만(COPPA) 또는 한국 기준 만 14세 미만 아동을 대상으로 하지 않습니다. 당사는 아동의 개인정보를 알면서 수집하지 않습니다. 아동의 정보가 당사에 전달되었다고 생각되면 onemoreboxplz@gmail.com으로 연락해 주세요. 삭제하겠습니다.

## 11. 방침의 변경
당사는 이 방침을 변경할 수 있으며, 시행일을 갱신하고 중요한 변경은 게임 내 또는 스토어 페이지에 공지합니다.

## 12. 문의
One More Box — onemoreboxplz@gmail.com — 부산광역시 사상구 가야대로284번길 12, 3-105
