# QA & SDET Mentor Kit (`qa-sdet-kit`) — Hướng dẫn Tiếng Việt

> English documentation: [README.md](./README.md)

Plugin dành cho **Antigravity**, giúp bạn có **một bộ tiêu chuẩn duy nhất** để xây dựng, học hiểu từ con số 0, review code, xuất báo cáo (HTML / Allure) và gắn CI/CD cho các dự án QA Automation / SDET — đồng bộ được qua mọi máy tính khi đẩy lên GitHub.

## Trong Plugin này có gì? (v2.1.0 — Full Bộ QA Senior / Lead)

```text
qa-sdet-kit/
├── plugin.json                        # File khai báo plugin cho Antigravity
├── README.md                          # Tài liệu tiếng Anh
├── README.vi.md                       # Tài liệu tiếng Việt (file bạn đang đọc)
├── .gitignore                         # Chặn file rác khi push GitHub
└── skills/
    ├── qa-req-analyzer/
    │   ├── SKILL.md                   # Mode A (PRD/Spec) + Mode B (soi app/code không docs) + Hybrid, 9 lăng kính & .req.md
    │   └── references/
    │       ├── question-bank.md       # Ngân hàng câu hỏi nghiệp vụ (Auth, Checkout, CRUD, Search/TZ, CSV, Webhook, Migration, Observability)
    │       └── no-spec-discovery.md   # Quy trình Read-Only khảo sát app chạy sẵn / Figma / code không có PRD
    ├── qa-testcase-design/
    │   ├── SKILL.md                   # Chuẩn ISTQB v4.0 + ISO 29119-3 Traceability Matrix, chống sót/cắt ngắn, Mode A/B
    │   └── references/
    │       ├── design-techniques.md   # Tiêu chí phủ ISTQB BVA/EP/Decision/State, Pairwise, OWASP Security
    │       └── exploratory-and-bugs.md # Khung Exploratory Charter (SBTM) & Bug Report chuẩn dev đọc là fix được
    ├── qa-strategy-and-release/
    │   ├── SKILL.md                   # Test Strategy, Risk Matrix, Scorecard Go/No-Go, Quality Post-mortem
    │   └── references/
    │       └── risk-and-release-gates.md # Chấm điểm rủi ro Impact × Probability, Entry/Exit, Go/No-Go & 5 Whys
    ├── qa-framework-mentor/
    │   ├── SKILL.md                   # Bộ điều phối Automation (HARD STOP từng mốc, cấm đoán mù locator, đọc .req.md/.tc.md, Audit)
    │   ├── references/
    │   │   ├── sdet-standards.md           # Chuẩn chung: Locator, Wait, tsconfig theo runtime, Machine Matrix, Audit
    │   │   ├── playwright-ts.md            # Chuẩn Playwright + TypeScript (tách project E2E/API, Fixtures, ESLint v9, Allure)
    │   │   ├── cypress-ts.md               # Chuẩn Cypress + TypeScript (POM, cy.session, cy.intercept, ESLint v9 flat, Allure)
    │   │   ├── mobile-appium.md            # Chuẩn Mobile App: Appium 3.x + WebdriverIO (TypeScript + WDIO/BaseScreen)
    │   │   ├── api-postman-playwright.md   # Chuẩn API: Postman/Newman & Playwright APIRequestContext + teardown
    │   │   └── ci-cd-pipelines.md          # Chuẩn CI/CD: GitHub Actions (shard matrix, cache, setup-java, Allure) & Docker Jenkinsfile
    │   └── templates/
    │       ├── README.template.md          # Khuôn README.md chuẩn (hỗ trợ cả PowerShell + Bash)
    │       ├── AGENTS.template.md          # Khuôn AGENTS.md khóa chuẩn cho AI trên từng repo dự án
    │       ├── qa-project-context.template.md # Khuôn lưu ngữ cảnh dự án (.agents/qa-project-context.md)
    │       ├── package-scripts.template.json  # Khuôn npm scripts & Node >=20 thống nhất
    │       ├── .gitignore.template         # Khuôn .gitignore chuẩn cho mọi repo test mới
    │       ├── .env.example.template       # Khuôn biến .env đồng bộ cho cả Web UI & API
    │       ├── .prettierrc.json            # Chuẩn format đồng bộ Win/Mac (endOfLine: lf)
    │       └── .nvmrc                      # Ghim Node 22 LTS
    └── qa-lead-ops/
        ├── SKILL.md                   # QA Metrics báo cáo Sếp, Onboarding Junior 30 ngày, Checklist Team & Export Jira/Confluence
        └── references/
            └── metrics-and-onboarding.md # Công thức KPI, chống game KPI, lộ trình 4 tuần & chuẩn xuất Doc
```

### Điểm nổi bật của bộ chuẩn này
* **Trọn vòng đời QA Lead (5 Skill nối mạch qua `.agents/qa-handoff/`):** Phân tích Req (`.req.md`) → Thiết kế Test Case & Exploratory (`.tc.md`) → Chiến lược & Go/No-Go (`.strategy.md`) → Code Automation & CI/CD (`qa-framework-mentor`) → Báo cáo Metrics, Mentor & Sync Doc (`.ops.md`).
* **Cấm bịa số liệu & cấm đoán mò:** Khóa chặt quy tắc Read-only trên Staging, không tự chế `Metrics` hay bịa locator DOM; mọi chỗ thiếu dữ liệu phải gắn rõ `<NEEDS_INPUT>` hoặc `TODO`.
* **Kế thừa từ các nguồn QA top đầu:** Chắt lọc từ `microsoft/playwright-cli`, `petrkindlmann/qa-skills`, và `PramodDutta/qaskills`.
* **Khóa ngôn ngữ TypeScript & Khuôn mẫu cố định:** Mặc định 100% **TypeScript (`strict: true`)** cho Automation; dùng `templates/` + **HARD STOP** từng mốc để chạy 10 lần trên 10 máy vẫn ra một chuẩn sạch.
* **Playwright HTML + Cypress Allure:** Playwright ưu tiên HTML Report + Trace Viewer sẵn có (Allure tùy chọn); riêng **Cypress chọn mặc định Allure Report (`allure-cypress`)**.
* **Mentor Song Ngữ:** Lõi kỹ thuật viết tiếng Anh gọn chuẩn; lúc tương tác AI **giải thích và dẫn dắt bằng tiếng Việt dễ hiểu** (`English mode` bất cứ lúc nào nếu cần 100% tiếng Anh).

## Cách sử dụng hàng ngày

1. Mở thư mục dự án (hoặc sandbox tài liệu QA) và tạo **Conversation mới**.
2. Gọi đúng Skill theo từng chặng công việc:
   * `/qa-req-analyzer Phân tích PRD/Spec hoặc app đang chạy, chỉ ra lỗ hổng Clear Req và xuất .req.md`
   * `/qa-testcase-design Đọc .agents/qa-handoff/*.req.md, thiết kế Test Case (BVA/EP/Decision/State) & Exploratory Charter`
   * `/qa-strategy-and-release Lập Risk Matrix và chấm Scorecard Go/No-Go cho đợt release này`
   * `/qa-framework-mentor Build framework Playwright + TypeScript từ đầu với saucedemo.com`
   * `/qa-framework-mentor Review toàn bộ code test hiện tại và chỉ chỗ cần sửa`
   * `/qa-lead-ops Tổng hợp QA Metrics tuần này hoặc lập lộ trình Onboarding Junior 30 ngày`

## Cách đồng bộ sang máy khác (sau khi bạn đẩy lên GitHub)

Khi bạn đẩy thư mục `qa-sdet-kit` này lên GitHub, sang máy mới chỉ cần chạy 1 trong 2 cách:
* **Cách 1 (Antigravity CLI):**
  ```bash
  agy plugin install https://github.com/<ten-github-cua-ban>/<ten-repo>
  ```
* **Cách 2 (Clone trực tiếp):**
  ```bash
  git clone https://github.com/<ten-github-cua-ban>/<ten-repo> ~/.gemini/config/plugins/qa-sdet-kit
  ```

## Lịch sử phiên bản & Lộ trình
* `v1.0–v1.3`: Hoàn thiện `qa-framework-mentor` (PW/Cypress/Appium/API/CI, `templates/`, Allure, ESLint v9) & `qa-req-analyzer` (Mode A/B/Hybrid, `.req.md`)
* `v2.0`: Đủ bộ 5 Skill chuẩn QA Senior/Lead (`qa-testcase-design`, `qa-strategy-and-release`, `qa-lead-ops`) nối thông từ Req → Test Case → Strategy → Auto → Lead Ops
* Tùy chọn mở rộng sau này: thêm `references/performance-k6.md` vào `qa-framework-mentor` nếu làm Load Testing bằng `k6`
