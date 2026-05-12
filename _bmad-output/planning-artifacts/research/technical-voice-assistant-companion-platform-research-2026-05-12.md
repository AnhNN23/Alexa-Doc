---
status: "complete"
created: "2026-05-12"
updated: "2026-05-12"
research_type: "technical"
research_topic: "Technical constraints and architecture for a multi-assistant companion platform"
research_goals:
  - "Xác định đâu là capability thật, đâu là constraint của từng platform"
  - "Rút ra technical direction và architecture implication cho PRD"
confidence: "high"
---

# Technical Research: Multi-Assistant Companion Platform

## Tóm Tắt Điều Hành

Kết luận kỹ thuật quan trọng nhất là: sản phẩm này **không nên được thiết kế như một integration-heavy universal controller**. Hướng kỹ thuật phù hợp hơn là:

- content-driven companion app
- assistant-aware onboarding and guidance layer
- template-driven automation walkthroughs
- explicit handoff/deep-link/external-navigation sang official ecosystem apps khi cần

Lý do là vì capability thực tế của từng platform rất khác nhau. Google tách Gemini mobile assistant khỏi Google Assistant trên nhiều thiết bị khác. Samsung có Bixby và Modes and Routines gắn sâu vào Galaxy. Apple Shortcuts là native automation engine riêng. Amazon có Alexa app và các setup/routine surfaces riêng; đồng thời một số hướng mở rộng như `Alexa Routines Kit` sẽ bị ngừng từ **May 13, 2026**. [T1][T2][T3][T4][T5][T6]

**Suy luận kỹ thuật:** sản phẩm nên tối ưu cho độ rõ, độ đúng, tính maintainable và khả năng scale nội dung, thay vì chạy theo API surface không bền hoặc permission model khó kiểm soát.

## Mục Tiêu Nghiên Cứu

- Hiểu các capability/constraint quan trọng của Alexa, Google Home/Assistant, Gemini, Bixby/Modes and Routines và Siri/Shortcuts
- Xác định kiến trúc kỹ thuật phù hợp cho một companion app
- Đưa ra guidance cho PRD về functional và non-functional requirements

## Nguyên Tắc Kỹ Thuật Cốt Lõi

### 1. Đây là bài toán orchestration của content và user flow

Từ dữ liệu chính thức, không platform nào ngụ ý rằng một app bên thứ ba có thể thay thế trọn vẹn setup + device management + routines + assistant authoring của tất cả hệ sinh thái. [T1][T3][T4][T5][T6]

=> Technical center of gravity nên là:

- structured content
- guided flows
- navigation/handoff
- saved templates
- analytics
- content metadata

Không phải:

- proprietary voice engine
- direct device control across ecosystems
- custom automation execution runtime

### 2. Companion app phải biết giới hạn của chính nó

Về kỹ thuật, sản phẩm sẽ mạnh nếu nó nói thật:

- bước nào làm trong app
- bước nào app chỉ giải thích
- bước nào user phải làm trong official app
- bước nào khả năng phụ thuộc device, region, permission, language

Đây là yêu cầu kỹ thuật lẫn UX requirement.

## Platform Capability Analysis

### Amazon Alexa

Official Alexa app trên Play Store hỗ trợ:

- setup Alexa-enabled devices
- create routines
- manage compatible smart lights/locks/thermostats
- speaker groups
- Drop In / calling / messaging
- lists, alarms, media [T1]

Với Alexa device setup, Amazon tài liệu hóa nhiều setup path qua Alexa ecosystem như `Frustration-Free Setup`, barcode setup và user-guided setup. ACK docs còn nêu rõ FFS giúp user không phải chuyển qua nhiều app, đồng thời nhà sản xuất không cần tạo app setup riêng. [T2]

**Hàm ý kỹ thuật:**

- App companion không nên cố tái tạo device setup engine.
- App companion nên hướng dẫn, phát hiện loại thiết bị/use case, rồi handoff user sang official flow phù hợp.
- Nếu có deep link hợp lệ hoặc link store/support surface phù hợp thì dùng; nếu không, dùng step-by-step navigation guidance.

#### Alexa Routines Kit risk

Amazon ghi rõ `Alexa Routines Kit (ARK)` sẽ bị ngừng vào **May 13, 2026**; kỹ năng đang dùng ARK sẽ ngừng hoạt động, và Amazon khuyến nghị dùng custom tasks / custom triggers / other skill options. [T3]

**Hàm ý kỹ thuật rất quan trọng:**

- Không dựa roadmap sản phẩm vào ARK.
- Không viết PRD giả định app sẽ dùng ARK làm automation backbone.

### Google Home / Google Assistant

Google Nest docs mô tả `Routines` là chuỗi action cho home devices, có:

- `Personal Routines`
- `Household Routines`
- starters đa dạng như voice command, time, sunrise/sunset, device event, presence sensing
- actions như adjust home devices, play media, reminders, announcements, phone settings
- script editor cho advanced automations [T4]

Google cũng nêu rõ:

- routine availability phụ thuộc region/language
- automations chỉ dành cho convenience
- household permissions có giới hạn
- third-party app automations có thể được xem/chạy trong Google Home app nhưng không thể chỉnh sửa ở mọi nơi [T4]

**Hàm ý kỹ thuật:**

- Companion app nên tổ chức templates tương thích với structure của Google Home routines.
- Nên lưu metadata như `starter_type`, `action_type`, `requires_personal_results`, `household_only`, `presence_based`, `requires_admin`.
- Nên support "open in official app" hoặc hướng dẫn từng bước theo đúng surface `Automations`.

### Gemini

Theo Android Help, Gemini có thể là `primary mobile assistant` trên Android, nhưng:

- vẫn nhờ Google Assistant cho một số action như `Hey Google`, Voice Match và các feature khác
- các thiết bị khác như smart displays, speakers, TVs, cars, watches vẫn do Google Assistant vận hành trực tiếp [T5]

**Hàm ý kỹ thuật:**

- Không gộp Gemini và Google Home thành một module duy nhất.
- Nên có tách bạch giữa:
  - mobile assistant workflows
  - home-device automation workflows
- Template engine cần biết một use case là `Gemini mobile`, `Google Home`, hay `hybrid`.

### Samsung Bixby / Modes and Routines

Samsung Support mô tả:

- Bixby là assistant cho Galaxy devices, voice commands, vision, wallet, routines, watch interactions [T6]
- Modes and Routines hỗ trợ suggested routines, custom routines, modes, triggers, actions, widgets, app-screen icon, lock-screen access; một số modes/routines có thể bật qua Bixby hoặc Google Assistant [T7]

**Hàm ý kỹ thuật:**

- Samsung module nên coi `Modes and Routines` là một system đặc thù với logic riêng.
- Data model cần hỗ trợ:
  - triggers
  - actions
  - mode vs routine
  - difficulty
  - whether command is `voice`, `settings-path`, or `hybrid`
- Content có thể giá trị rất cao nếu dùng step-by-step mapping tới Settings UI của Galaxy.

### Apple Siri + Shortcuts

Apple mô tả Shortcuts như một cơ chế kết hợp nhiều action để tạo automation, có thể chạy qua Siri, app, widget, share sheet, Home Screen và Apple Watch. [T8]

**Hàm ý kỹ thuật:**

- Với Android-first app, Siri module nên là `guide/content/template`, không phải live integration.
- Template content cho Siri nên tập trung vào:
  - shortcut idea
  - action chain
  - use case
  - where to run
  - prerequisite app/services

## Technical Product Direction

### Recommended architecture direction

Phần này là **suy luận kỹ thuật từ các nguồn chính thức ở trên**, không phải capability được platform đảm bảo trực tiếp.

#### A. Content-centric architecture

App nên được xây quanh một content model chuẩn hóa, ví dụ:

- `assistant`
- `device_class`
- `scenario`
- `difficulty`
- `prerequisites`
- `region_limitations`
- `language_limitations`
- `permission_requirements`
- `setup_steps`
- `expected_outcome`
- `troubleshooting_steps`
- `source_links`
- `monetization_tier`

#### B. Module-based experience

Entry point nên cho user chọn:

- assistant
- loại thiết bị
- mục tiêu / scenario

Sau đó app route sang nội dung phù hợp.

#### C. Walkthrough engine

Mỗi guide/template nên có state machine tối thiểu:

- intro / prerequisites
- step sequence
- expected result
- next step
- if failed / troubleshooting
- save / favorite / revisit

#### D. Handoff layer

Vì nhiều action phải hoàn tất trong official apps, cần có:

- external links khi có thể
- plain-language handoff instructions khi deep link không ổn định
- note rõ user đang "rời" companion app để hoàn tất bước chính thức

## Data And Content Model Requirements

### Core content entities

- `AssistantProfile`
- `DeviceProfile`
- `Scenario`
- `Guide`
- `Template`
- `TroubleshootingItem`
- `RegionConstraint`
- `PermissionConstraint`
- `TemplatePack`

### Example Guide fields

- guide id
- title
- assistant
- device class
- user level
- scenario tags
- prerequisites
- step list
- source links
- estimated time
- direct_control_supported = false/true/partial
- official_app_required = yes/no
- handoff_stage = before/during/after

### Example Template fields

- template id
- template type = command / routine / shortcut / mode
- assistant
- starter type
- action categories
- required devices
- customizability level
- region caveats
- monetization flag

## Analytics Requirements

Vì sản phẩm là guidance layer, analytics là kỹ thuật sống còn.

Nên có event schema cho:

- assistant selected
- scenario selected
- guide opened
- guide completed
- guide abandoned at step N
- troubleshooting opened
- template saved
- template re-opened
- premium pack viewed
- premium pack purchased
- official-app handoff initiated
- official-app handoff returned

**Suy luận:** metric tốt nhất để đo product value là `time to first successful outcome`, `guide completion`, `template save/apply`, và `repeat usage`, không phải raw session count.

## Non-Functional Requirements Implications

### Reliability

- guide data phải offline-cache được ít nhất phần đã mở gần đây
- content updates nên có versioning
- external link/handoff failures phải có fallback text guidance

### Localization

Do commands, setup terms và labels khác nhau theo ecosystem/language/region, content pipeline phải localization-ready từ đầu.

### Maintainability

- content nên tách khỏi hardcoded UI càng nhiều càng tốt
- taxonomy nên được quản lý tập trung
- source link verification nên kiểm tra định kỳ

### Privacy

- tránh yêu cầu user cung cấp official account credentials
- tránh position app như nơi nhập login của Alexa/Google/Samsung/Apple
- analytics cần minh bạch

### Legal / trust

- mô tả sản phẩm cần rõ `not affiliated / not endorsed`, nếu applicable
- không được tuyên bố control capability vượt quá thực tế

## Technical Risks

### Risk 1: Scope explosion

Nếu cố hỗ trợ quá sâu mọi ecosystem, sản phẩm sẽ sớm thành một matrix rất khó maintain.

**Mitigation:** rollout theo tier, content-first, module-first.

### Risk 2: Platform behavior changes

Gemini/Assistant split đang thay đổi. Alexa ARK bị ngừng. Samsung và Google thay đổi UX định kỳ. [T3][T5][T7]

**Mitigation:** tránh phụ thuộc vào brittle automation APIs; ưu tiên content systems và official surface mapping.

### Risk 3: User expectation mismatch

Người dùng có thể nghĩ companion app trực tiếp điều khiển mọi thứ.

**Mitigation:** technical UX phải nêu rõ `guided`, `official app required`, `supported by`, `not direct control`.

### Risk 4: Content entropy

Nếu data model yếu, app sẽ biến thành tập hợp article rời rạc.

**Mitigation:** normalized content schema + scenario taxonomy + tagging discipline.

## Recommended Technical Strategy For PRD

### Phase 1

- củng cố nội dung Alexa
- xây shared content model
- assistant/device/scenario selector
- save/favorite/history
- analytics baseline

### Phase 2

- thêm Google Home / Assistant / Gemini
- tách rõ mobile assistant vs home automation content

### Phase 3

- thêm Samsung Bixby / Modes and Routines
- thêm Galaxy-specific packs

### Phase 4

- thêm Siri/Shortcuts content module
- đánh giá khả năng có iOS companion app

## Kết Luận

Từ góc nhìn kỹ thuật, sản phẩm tốt nhất không phải sản phẩm "nắm quyền" trên tất cả ecosystems. Nó là sản phẩm **mô hình hóa đúng domain**, **giải thích đúng capability**, và **dẫn user đi qua official flows với friction thấp nhất**.

PRD vì thế nên ép sản phẩm đi theo hướng:

- content-driven
- assistant-aware
- template-centric
- analytics-led
- handoff-transparent

Đó là hướng bền nhất về mặt kỹ thuật và ít rủi ro nhất trước sự thay đổi liên tục của các nền tảng voice assistant.

## Sources

- [T1] Google Play: `Amazon Alexa` - https://play.google.com/store/apps/details?id=com.amazon.dee.app
- [T2] Alexa Connect Kit: `User-Initiated Triggers` / setup modes and Frustration-Free Setup - https://developer.amazon.com/en-US/docs/alexa/ack/user-initiated-triggers.html
- [T3] Alexa Skills Kit: `Offer Pre-Built Routines from Your Skill` - https://developer.amazon.com/en-US/docs/alexa/custom-skills/offer-pre-built-routines.html
- [T4] Google Nest Help: `Create and manage Routines in Google Home` - https://support.google.com/googlenest/answer/7029585
- [T5] Android Help: `Get started with the Gemini mobile app` - https://support.google.com/android/answer/14554984
- [T6] Samsung Support: `Bixby` - https://www.samsung.com/us/support/answer/ANS00080448/
- [T7] Samsung Support: `Use Modes and Routines on your Galaxy phone or tablet` - https://www.samsung.com/us/support/answer/ANS10002538/
- [T8] Apple Support: `Intro to Shortcuts on iPhone and iPad` - https://support.apple.com/en-euro/guide/shortcuts/apdf22b0444c/ios
