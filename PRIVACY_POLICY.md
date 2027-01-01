> 이 문서는 [GwithUS 워치페이스 공통 개인정보처리방침](https://github.com/digeloper/gwithus-watchfaces/blob/main/PRIVACY_POLICY.md)과 같습니다. 원본은 그 저장소에서 관리합니다.
> This is a copy of the [GwithUS Watch Faces Privacy Policy](https://github.com/digeloper/gwithus-watchfaces/blob/main/PRIVACY_POLICY.md), which is maintained there.

# GwithUS 워치페이스 개인정보처리방침

시행일: 2027-01-01 (처음 시행 2026-12-05)

이 방침은 GwithUS가 Google Play에 내는 모든 Wear OS 워치페이스(이하 "워치페이스")에 함께 적용됩니다.
적용되는 워치페이스는 아래 [적용 대상](#4-적용-대상)에 있으며, 새 워치페이스를 낼 때마다 목록에 더합니다.

## 요약: 워치페이스는 개인정보를 수집하지 않습니다

GwithUS 워치페이스는 Wear OS의 Watch Face Format으로 만든 디자인 리소스만 담고 있습니다.
실행 코드, 권한, 인터넷 연결 없이 동작하며, 어떠한 개인정보도 수집·저장·전송하지 않습니다.

## 1. 수집하는 개인정보

없습니다. 회원가입이 없고, 개발자나 제3자에게 어떤 데이터도 전송하지 않습니다.

## 2. 기기 안에서만 쓰는 정보

워치페이스는 화면을 그리는 데 필요한 값을 Wear OS에게서 받아 시계 안에서 표시만 합니다.
어떤 값도 저장하거나 전송하지 않습니다. 워치페이스마다 쓰는 값은 다음과 같습니다.

- **시각·날짜**: 시계의 시스템 시각. 모든 워치페이스가 씁니다.
- **달의 위상**: 시계의 시스템 시각으로 계산하거나(Starry Tourbillon), Wear OS가 넘겨 주는 달 위상 값을
  화면에 표시만 합니다(자개 / 참빛은 1.0.0만 사용).
- **기울기**: Wear OS가 넘겨 주는 기울기 각도를 화면의 빛·무늬·별하늘·자개 빛깔·야광과 플랑크톤·색유리
  반짝임·빛의 틈·둥근 창 색유리와 바늘 그림자·하늘과 비둘기·나무를 움직이는 순간에만 씁니다. (윤슬, 별자리, 자개, 심해, 빛창, 장미창, 감람 새 잎사귀, 겨자씨 한 알 / 참빛은 1.0.0만 사용)
- **심박·걸음 수**: Wear OS가 넘겨 주는 지금 심박수, 오늘 걸음 수(및 걸음 목표 진행)를 화면에 표시만 합니다.
  워치페이스는 건강 데이터 권한(신체 센서, 활동 인식 등)이 없고, 센서나 건강 기록을 직접 읽지 않으며,
  값을 기록·저장하지 않습니다. (길잡이, 별자리, 자개, 심해 / 빛창·장미창·양 세기·겨자씨 한 알은 걸음 수만 사용, 참빛은 걸음 수와 걸음 목표 진행만 사용)
- **배터리**: Wear OS가 넘겨 주는 배터리 잔량과 충전 상태를 화면에 표시만 합니다. (길잡이 / 겨자씨 한 알은 배터리 잔량만 사용, 참빛은 1.1.0부터 날씨를 쓸 수 없을 때 배터리 잔량만 사용)
- **날씨**: Wear OS가 넘겨 주는 지금 날씨 상태, 기온, 낮·밤 여부를 화면에 표시만 합니다. 날씨는 시계의
  날씨 서비스가 마련하며, 워치페이스는 위치 정보에 접근하지 않습니다. 날씨를 불러오기 위해 워치 시스템이
  위치 사용 허용을 요청할 수 있으며, 허용 여부는 워치의 시스템 설정에서 언제든 바꿀 수 있습니다.
  (길잡이 / 양 세기와 1.1.0부터의 참빛은 날씨 상태와 기온만 사용)
- **컴플리케이션**: 사용자가 고른 제공자(예: 시계의 기본 걸음 수, 일출·일몰)가 Wear OS를 통해 보내 주는
  글자·아이콘·값을 화면에 표시만 합니다. 워치페이스는 건강 데이터 권한이 없고, 걸음 수 같은 값을
  직접 읽거나 저장하지 않습니다. 워치페이스 편집 화면에서 제공자를 바꾸거나 끌 수 있습니다. (윤슬, 길잡이)

워치페이스는 위치, 연락처, 건강 기록 같은 기기의 다른 정보에 접근할 수 없습니다.

## 3. 외부 전송

없습니다. 워치페이스는 인터넷 권한이 없고 광고·분석·추적 도구를 쓰지 않습니다.

## 4. 적용 대상

| 워치페이스 | 패키지 이름 |
|---|---|
| Starry Tourbillon | `com.gwithus.starrytourbillon` |
| 윤슬 (Yunseul) | `com.gwithus.yunseul` |
| 길잡이 (Wayfinder) | `com.gwithus.wayfinder` |
| 별자리 (Asterism) | `com.gwithus.asterism` |
| 자개 (Jagae) | `com.gwithus.jagae` |
| 심해 (Abyss) | `com.gwithus.abyss` |
| 빛창 (Lumen) | `com.gwithus.lumen` |
| 참빛 (True Light) | `com.gwithus.chambit` |
| 장미창 (Rose Window) | `com.gwithus.rosewindow` |
| 장과 절 (Chapter & Verse) | `com.gwithus.chapterverse` |
| 양 세기 (Counting Sheep) | `com.gwithus.countingsheep` |
| 등불 (Lamp Unto My Feet) | `com.gwithus.lampuntomyfeet` |
| 시와 찬송 (Psalms & Hymns) | `com.gwithus.psalmsandhymns` |
| 일곱 날 (Seven Days of Creation) | `com.gwithus.sevendaysofcreation` |
| 산을 향하여 (Lift Up Mine Eyes) | `com.gwithus.liftupmineeyes` |
| 시냇가에 심은 나무 (Like a Tree Planted) | `com.gwithus.likeatreeplanted` |
| 바다 가운데 길 (A Way in the Sea) | `com.gwithus.wayinthesea` |
| 때를 따라 아름답게 (Beautiful in His Time) | `com.gwithus.beautifulinhistime` |
| 감람 새 잎사귀 (An Olive Leaf) | `com.gwithus.anoliveleaf` |
| 별을 보고 (When They Saw the Star) | `com.gwithus.whentheysawthestar` |
| 사슴과 시냇물 (The Water Brooks) | `com.gwithus.thewaterbrooks` |
| 겨자씨 한 알 (A Mustard Seed) | `com.gwithus.amustardseed` |
| 다윗의 수금 (David's Harp) | `com.gwithus.davidsharp` |
| 그물을 내리리이다 (Let Down the Net) | `com.gwithus.letdownthenet` |

## 5. 방침의 변경

방침을 바꾸면 이 문서의 시행일을 고치고, 변경 내용은 이 저장소의 기록에 남습니다.

## 6. 문의

- GitHub Issues: https://github.com/digeloper/gwithus-watchfaces/issues

---

# GwithUS Watch Faces Privacy Policy

Effective date: 2027-01-01 (first effective 2026-12-05)

This policy applies to every Wear OS watch face that GwithUS publishes on Google Play ("the watch
faces"). The watch faces it covers are listed under [Covered watch faces](#4-covered-watch-faces),
and each new watch face is added to that list when it is released.

## Summary: the watch faces collect no personal information

GwithUS watch faces contain only design resources built with the Wear OS Watch Face Format. They run
without executable code, permissions or an internet connection, and do not collect, store or transmit
any personal information.

## 1. Personal information collected

None. There is no sign-up, and no data is sent to the developer or any third party.

## 2. Information used only on the device

The watch faces receive the values they need to draw the screen from Wear OS and only display them on
the watch. No value is stored or transmitted. The values each watch face uses are:

- **Time and date** from the watch's system clock. Used by every watch face.
- **Moon phase**: computed on the watch from the system clock (Starry Tourbillon), or received from
  Wear OS and only displayed (Jagae; True Light 1.0.0 only).
- **Tilt**: the tilt angle that Wear OS passes to the watch face, used only while drawing to move the
  light, patterns, starfield, nacre sheen, lume and plankton layers, stained-glass sparkles, slit-wall
  light, colored roundel glass, hand shadows, the sky and dove, or the tree on the dial. (Yunseul,
  Asterism, Jagae, Abyss, Lumen, Rose Window, An Olive Leaf, A Mustard Seed; True Light 1.0.0 only)
- **Heart rate and steps**: the current heart rate and today's step count (and step goal progress
  where shown) that Wear OS passes to the watch face are only displayed. The watch faces have no
  health permissions (such as body sensors or activity recognition), never read sensors or health
  records themselves, and do not record or store these values. (Wayfinder, Asterism, Jagae, Abyss;
  Lumen, Rose Window, Counting Sheep and A Mustard Seed display steps only; True Light displays steps
  and step goal progress only)
- **Battery**: the battery level and charging state that Wear OS passes to the watch face are only
  displayed. (Wayfinder; A Mustard Seed displays battery level only; True Light 1.1.0 and later
  displays battery level only when weather is unavailable)
- **Weather**: the current weather condition, temperature and whether it is day or night, as passed by
  Wear OS, are only displayed. The weather comes from the watch's own weather service; the watch faces
  do not access your location. Your watch system may ask for location permission to fetch weather, and
  you can change that setting at any time in your watch's system settings. (Wayfinder; Counting Sheep
  and True Light 1.1.0 and later use weather condition and temperature only)
- **Complications**: the text, icon and value that the data source you choose (for example the watch's
  built-in step count or sunrise/sunset) sends through Wear OS are only displayed. The watch faces have
  no health permissions and never read or store values such as your step count themselves. You can
  change the source or turn it off in the watch face editor. (Yunseul, Wayfinder)

The watch faces cannot access any other information on the device, such as location, contacts or
health records.

## 3. Transfers to third parties

None. The watch faces have no internet permission and use no advertising, analytics or tracking tools.

## 4. Covered watch faces

| Watch face | Package name |
|---|---|
| Starry Tourbillon | `com.gwithus.starrytourbillon` |
| Yunseul | `com.gwithus.yunseul` |
| Wayfinder | `com.gwithus.wayfinder` |
| Asterism | `com.gwithus.asterism` |
| Jagae | `com.gwithus.jagae` |
| Abyss | `com.gwithus.abyss` |
| Lumen | `com.gwithus.lumen` |
| True Light | `com.gwithus.chambit` |
| Rose Window | `com.gwithus.rosewindow` |
| Chapter & Verse | `com.gwithus.chapterverse` |
| Counting Sheep | `com.gwithus.countingsheep` |
| Lamp Unto My Feet | `com.gwithus.lampuntomyfeet` |
| Psalms & Hymns | `com.gwithus.psalmsandhymns` |
| Seven Days of Creation | `com.gwithus.sevendaysofcreation` |
| Lift Up Mine Eyes | `com.gwithus.liftupmineeyes` |
| Like a Tree Planted | `com.gwithus.likeatreeplanted` |
| A Way in the Sea | `com.gwithus.wayinthesea` |
| Beautiful in His Time | `com.gwithus.beautifulinhistime` |
| An Olive Leaf | `com.gwithus.anoliveleaf` |
| When They Saw the Star | `com.gwithus.whentheysawthestar` |
| The Water Brooks | `com.gwithus.thewaterbrooks` |
| A Mustard Seed | `com.gwithus.amustardseed` |
| David's Harp | `com.gwithus.davidsharp` |
| Let Down the Net | `com.gwithus.letdownthenet` |

## 5. Changes to this policy

When this policy changes, its effective date is updated, and the change is kept in this repository's
history.

## 6. Contact

- GitHub Issues: https://github.com/digeloper/gwithus-watchfaces/issues
