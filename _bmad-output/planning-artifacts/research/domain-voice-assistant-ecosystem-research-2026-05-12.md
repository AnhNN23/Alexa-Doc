---
status: "complete"
created: "2026-05-12"
updated: "2026-05-12"
research_type: "domain"
research_topic: "Voice assistant and smart home companion domain"
research_goals:
  - "Hiểu domain behavior, assistant roles, user journeys và constraints theo ecosystem"
  - "Xác định lifecycle, scenarios, và domain rules quan trọng cho PRD"
confidence: "high"
---

# Domain Research: Voice Assistant Ecosystem and Companion App Domain

## Tóm Tắt Điều Hành

Domain này không phải là một domain voice duy nhất, mà là một **multi-ecosystem coordination problem**. Alexa, Google Home/Google Assistant, Gemini, Samsung Bixby và Siri/Shortcuts đều đại diện cho các lớp trải nghiệm khác nhau:

- smart speaker / smart home orchestration
- mobile AI assistant
- native phone automation
- personal shortcut systems

Người dùng cuối không nghĩ theo taxonomy platform owner. Họ nghĩ theo tình huống đời sống: "khi thức dậy", "khi rời nhà", "khi đang lái xe", "khi muốn bật đèn", "khi cần nhắc việc". Khoảng trống domain vì thế không nằm ở việc thêm nhiều command hơn, mà ở việc **mapping tình huống đời sống sang assistant phù hợp và setup path đúng**.

## Mục Tiêu Nghiên Cứu

- Xác định vai trò thực tế của từng assistant/system
- Hiểu user journey từ mua thiết bị đến dùng automation thường xuyên
- Xác định các ràng buộc theo region, device, permissions, access level
- Rút ra domain principles cho product requirements

## Cách Hiểu Domain Đúng

### 1. Voice assistant không đồng nhất

Domain này gồm nhiều "assistant surfaces":

- **Alexa**: household smart home control, Echo-centric voice experience, routines, shopping/news/music/device groups. [D1]
- **Google Home / Google Assistant**: home devices, shared household automations, Home presence sensing, Home app management. [D2][D3]
- **Gemini**: Android mobile assistant layer; có thể là primary assistant trên điện thoại nhưng vẫn dựa vào Google Assistant cho một số action, và không thay thế Assistant trên smart displays/speakers/TVs/cars. [D4]
- **Samsung Bixby + Modes and Routines**: native Galaxy orchestration cho phone/tablet/watch behaviors, triggers và actions gắn chặt với thiết bị Samsung. [D5][D6]
- **Siri + Shortcuts**: personal automation fabric của Apple, chạy qua Siri hoặc trực tiếp trong Shortcuts app. [D7]

**Hàm ý domain:** app companion phải dạy user "assistant nào giải quyết loại việc nào", chứ không chỉ dạy "nói câu gì".

### 2. User journey là journey đa ứng dụng

Không ecosystem nào cho phép mọi thứ trong một chỗ duy nhất với cùng một mental model.

Ví dụ:

- setup thiết bị thường diễn ra trong app chính thức
- tạo routine diễn ra trong app chính thức hoặc assistant-specific automation surface
- command discovery có thể đến từ support docs, app suggestions, hoặc apps bên thứ ba
- troubleshooting lại phân tán giữa account, Wi-Fi, permissions, device firmware, region/language, household access

=> Companion app đúng nghĩa phải chấp nhận reality này và thiết kế như **navigator**, không như false universal controller.

## Vai Trò Domain Của Từng Hệ Sinh Thái

### Amazon Alexa

Theo listing official app, Amazon Alexa app dùng để setup thiết bị Alexa-enabled, quản lý smart home, tạo routines, kiểm tra trạng thái lights/locks/thermostats, speaker groups, calls/messages, lists, music và Drop In. [D1]

**Domain role:** Alexa là household voice-and-home anchor. Nó phù hợp nhất với:

- smart speakers
- smart home scenes
- family/shared household routines
- ambient voice interactions trong nhà

### Google Home / Google Assistant

Google Home cho phép quản lý Home devices, automations, favorites, camera views và household logic. Routines trong Google Home có hai loại rõ ràng:

- **Personal Routines**
- **Household Routines** [D2]

Google còn nhấn mạnh automations chỉ dành cho convenience, không phải use case safety-critical, và phụ thuộc internet, Wi-Fi và third-party services. [D2]

**Domain role:** Google mạnh ở home-device layer, automations, presence sensing, household orchestration.

### Gemini

Gemini mobile app có thể là assistant chính trên Android phone. Nhưng theo Android Help:

- Gemini "still learning"
- một số action vẫn nhờ Google Assistant hỗ trợ
- smart displays, smart speakers, TVs, cars, watches và các thiết bị khác vẫn tiếp tục do Google Assistant vận hành trực tiếp [D4]

**Domain role:** Gemini là mobile AI/assistant layer, không phải replacement toàn diện cho mọi bề mặt Google ecosystem.

### Samsung Bixby + Modes and Routines

Samsung mô tả Bixby là lớp trợ giúp cho phone, voice commands, Bixby Vision, watch interactions, wallet actions và routines. Samsung cũng có `Modes and Routines`, nơi user có thể:

- chọn routine được gợi ý
- tạo routine custom
- tạo custom mode
- dùng triggers, actions, icons, colors, widgets
- bật/tắt mode qua Bixby hoặc Google Assistant [D5][D6]

**Domain role:** Samsung ecosystem rất mạnh ở device-native, life-state automation và mode-based usage trên Galaxy.

### Siri + Shortcuts

Apple Shortcuts cho phép tạo shortcuts và automation bằng nhiều action nối tiếp, chạy qua Siri, app, widget, share sheet, Apple Watch và các entry point khác. [D7]

**Domain role:** Siri/Shortcuts là personal automation engine rất mạnh trong Apple ecosystem, nhưng quản lý và authoring flow của nó nằm trong thế giới Apple.

## Domain User Journey

### Journey 1: New user activation

1. Mua điện thoại/loa/TV/smart device
2. Nghe về voice assistant nhưng không hiểu cấu trúc ecosystem
3. Cài official app hoặc cài app phụ trợ
4. Gặp setup friction
5. Nếu qua được setup, vẫn chưa biết nên dùng gì tiếp theo
6. Nếu có first useful scenario, user mới quay lại

**Kết luận domain:** activation không kết thúc ở "kết nối thành công", mà kết thúc ở "đã dùng được việc thật".

### Journey 2: Transition từ command sang routine

1. User thử các lệnh cơ bản
2. User bắt đầu thấy giá trị nhỏ
3. User muốn đỡ lặp lại thao tác
4. User cần routine/template nhưng không biết logic trigger/action
5. Nếu có template theo scenario, adoption tăng mạnh

**Kết luận domain:** template layer là cầu nối rất quan trọng giữa curiosity và habit.

### Journey 3: Ecosystem confusion

Một user có thể đồng thời có:

- Galaxy phone
- Google Home speaker
- Alexa smart plug
- iPad hoặc iPhone trong gia đình

Họ không nghĩ theo product architecture; họ chỉ thấy "mọi thứ hơi lệch nhau".

**Kết luận domain:** companion app phải có khả năng giải thích ranh giới và vai trò giữa systems.

## Domain Rules Và Constraints

### 1. Availability không đồng đều

- Gemini không có trên mọi device, language, account, location. [D4]
- Google Home routines chỉ có ở một số regions/languages. [D2]
- Bixby và Modes and Routines thay đổi theo device/software version. [D6]
- Shortcuts và app/service availability của Apple không đồng đều ở mọi quốc gia/vùng. [D7]

=> Content model phải chứa region/device caveats.

### 2. Permissions và access levels quan trọng

- Google Home phân biệt Admin, Member with Settings permission, household members và personal vs household routines. [D2]
- Samsung và Google đều yêu cầu permissions để features vận hành đúng. [D4][D6]
- Official apps giữ quyền kiểm soát account-level state.

=> Companion app cần dạy user về prerequisites và permissions chứ không thể giả vờ như mọi thứ "tap một phát là xong".

### 3. Automations không phải safety-critical

Google nói rất rõ routines/automations chỉ dành cho convenience, không phải use case liên quan an toàn/bảo mật/sức khỏe nếu fail sẽ gây hại. [D2]

=> Domain expectation cần được set đúng trong UX và documentation.

### 4. Official app handoff là bản chất của domain

Amazon, Google, Samsung và Apple đều có native surfaces cho setup/automation creation.

=> Handoff sang app chính thức không phải dấu hiệu thất bại của companion app; ngược lại, nếu làm rõ và đúng thời điểm, đó là dấu hiệu của **domain fit**.

## Taxonomy Gợi Ý Cho Sản Phẩm

### Theo scenario

- Morning / wake-up
- Bedtime / sleep
- Leave home / arrive home
- Focus / work / meeting
- Family / kids
- Entertainment / media
- Driving / commute
- Accessibility / hands-free
- Shopping / reminders / chores
- Device status / battery / do-not-disturb

### Theo assistant/system

- Alexa
- Google Home / Assistant
- Gemini
- Samsung Bixby
- Siri / Shortcuts

### Theo device class

- phone
- speaker
- smart display
- watch
- TV
- smart plug / light / thermostat / camera

### Theo user level

- beginner
- intermediate
- power user

## Domain-Level Product Requirements Implications

### Requirement 1: Assistant role clarity

PRD cần yêu cầu sản phẩm mô tả rõ:

- assistant này phù hợp với việc gì
- device nào được support
- action nào thực hiện trong companion app
- action nào phải qua official app

### Requirement 2: Scenario-first organization

Taxonomy không nên dựa thuần vào "music / weather / calls / timers" như phần lớn command apps. Nó nên đi từ life situations.

### Requirement 3: Progressive complexity

User mới cần:

- setup
- 1 command hữu ích
- 1 template hữu ích

Power users mới cần:

- packs
- advanced routines
- custom workflow combinations

### Requirement 4: Explicit caveats

App phải có metadata cho:

- regions/languages
- device compatibility
- permissions needed
- admin/member constraints
- whether setup is direct, guided, or handoff-only

## Domain Risks

- Nếu sản phẩm tự định vị sai như "universal controller", user sẽ thất vọng rất nhanh.
- Nếu sản phẩm không phân biệt Gemini với Google Home/Assistant, trải nghiệm sẽ mơ hồ.
- Nếu sản phẩm đưa Siri vào như direct Android integration, kỳ vọng sẽ sai ngay từ đầu.
- Nếu sản phẩm coi commands là end state thay vì bridge sang routines, retention sẽ yếu.

## Kết Luận

Domain này là bài toán **orchestration of understanding**, không phải orchestration of raw APIs. Người dùng cần một sản phẩm giúp họ:

- biết bắt đầu từ đâu
- biết hệ nào phù hợp với việc nào
- biết setup thế nào
- biết áp dụng routine nào theo đời sống thật

Đó là lý do product direction phù hợp nhất là một `companion platform` đa assistant với content, taxonomy, guidance và template logic mạnh, chứ không phải một assistant mới.

## Khuyến Nghị Cho PRD

- PRD nên có phần riêng mô tả roles của từng assistant.
- MVP requirements phải chứa metadata về region/device/permission caveats.
- User journeys nên được viết theo scenario, không theo feature checklist của platform owners.
- Functional requirements nên có assistant selector và scenario selector ngay từ đầu.
- Nên có explicit UX requirement cho handoff transparency.

## Sources

- [D1] Google Play: `Amazon Alexa` - https://play.google.com/store/apps/details?id=com.amazon.dee.app
- [D2] Google Nest Help: `Create and manage Routines in Google Home` - https://support.google.com/googlenest/answer/7029585
- [D3] Google Play: `Google Home` - https://play.google.com/store/apps/details?id=com.google.android.apps.chromecast.app
- [D4] Android Help: `Get started with the Gemini mobile app` - https://support.google.com/android/answer/14554984
- [D5] Samsung Support: `Bixby` - https://www.samsung.com/us/support/answer/ANS00080448/
- [D6] Samsung Support: `Use Modes and Routines on your Galaxy phone or tablet` - https://www.samsung.com/us/support/answer/ANS10002538/
- [D7] Apple Support: `Intro to Shortcuts on iPhone and iPad` - https://support.apple.com/en-euro/guide/shortcuts/apdf22b0444c/ios
