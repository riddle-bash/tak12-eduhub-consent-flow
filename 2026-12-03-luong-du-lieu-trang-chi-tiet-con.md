# Luồng dữ liệu trang chi tiết con (gd3-05e1): nội bộ vs đọc xuyên

*03/12/2026 — mô tả hiện trạng sau đợt cài PRD `gd3-05e1` (chi tiết báo cáo tài khoản con). Trang
`/app/hoc-tap/{childId}` gồm 3 tab: Tổng quan · TAK12 · azVocab. Tài liệu này vẽ rõ khối nào dùng
**read model nội bộ** (Postgres `learning.*`, nuôi bằng sự kiện NATS) và khối nào **đọc xuyên**
(API kéo của TAK12 / azVocab, phân tích sâu tính tại sản phẩm).*

Nguyên tắc chống chồng lấn (spec `2026-12-02-trang-exam-tak12-cua-con` §2):

- **Nội bộ**: đếm nhẹ theo ngày (mục tiêu, tiến độ, hoạt động gần đây) — EduHub chiếu sự kiện outbox
  xuống `learning.activity` / `learning.progress_item`, không tự tính mastery/điểm.
- **Đọc xuyên**: phân tích sâu (tiến độ quiz, 4 chỉ số kết quả, chuyên đề/dự đoán, tổng hợp từ vựng)
  — API kéo đồng bộ, `guardianSub` lấy từ phiên server (TAK12 kiểm lại `GuardianLinks`).

## 1. Bản đồ nguồn dữ liệu

```mermaid
flowchart LR
  subgraph WEB["eduhub web (Server Component + BFF)"]
    LAYOUT["Layout [childId]\n(tab + chấm dữ liệu)"]
    OV["Tab Tổng quan"]
    TK["Tab TAK12"]
    AZ["Tab azVocab"]
    EX["Trang 1 exam\n/tak12/[examId]"]
  end

  subgraph API["eduhub api /v1/guardian (cờ dashboard + examDetail)"]
    VIEWS["LearningViews\n(read model nội bộ)"]
    REPORTS["ExamReports\n(đọc xuyên)"]
  end

  subgraph PG["Postgres learning.*"]
    ACT[("activity\n(duration_seconds)")]
    PRG[("progress_item + goal")]
  end

  subgraph TAK12["TAK12 (API key + GuardianLinks)"]
    T1["GET learners/{sub}/exams"]
    T2["GET learners/{sub}/attempts?from&to"]
    T3["GET …/exams/{id}/summary · attempts · point-prediction"]
  end

  subgraph AZV["azVocab (API key)"]
    A1["GET learners/{sub}/summary?range"]
  end

  LAYOUT -->|"children/{id}/learning-apps"| VIEWS
  OV -->|"children/{id}/progress?week\nchildren/{id}/goals"| VIEWS
  OV -->|"children/{id}/activities?range"| VIEWS
  TK -->|"children/{id}/tak12-exams"| REPORTS
  TK -->|"children/{id}/tak12-results?range"| REPORTS
  EX -->|"children/{id}/tak12-exams/{examId}/…"| REPORTS
  AZ -->|"children/{id}/azvocab/summary?range"| REPORTS

  VIEWS --> ACT
  VIEWS --> PRG
  REPORTS -->|guardianSub từ phiên| T1
  REPORTS --> T2
  REPORTS --> T3
  REPORTS --> A1

  subgraph INGEST["Nuôi read model (nền)"]
    NATS["NATS outbox\nquiz_attempt.completed.v1\nazvocab day/quiz"]
    BACKFILL["Lấy bù (History API)\nkích hoạt khi đọc activities"]
  end
  NATS --> ACT
  NATS --> PRG
  BACKFILL -.-> ACT
```

Điểm neo mã nguồn: web loader `apps/web/lib/server/dashboard/load-exam-report.ts`, client api
`dashboard-api.ts`; api `modules/learning/interface/guardian-learning.controller.ts`,
`application/learning-views.ts` (nội bộ), `application/exam-reports.ts` (đọc xuyên); adapter
`modules/integration/infrastructure/tak12/http-tak12-exam-report-api.ts`, `…/azvocab/http-azvocab-learning-api.ts`.

## 2. Tab Tổng quan — toàn bộ NỘI BỘ

```mermaid
flowchart TD
  P["/app/hoc-tap/{childId}?range="] --> G["ChildGoalsCard (client)"]
  P --> R["ChildRecentActivityBlock (server)"]

  G -->|"BFF GET progress?week=current|previous"| PRGAPI["api progress:\ngoal versions theo effective_from\n+ sum(progress_item) theo ngày VN"]
  G -->|"BFF GET goals / PUT goals/{app}"| GOALS["api goals (GoalsDialog)"]
  PRGAPI --> VIEW["days[7].cells{app, done, target, status}\n+ summary[] (Tổng hợp tuần)"]
  VIEW --> WG["Xem theo tuần (WeekGrid)"]
  VIEW --> DV["Xem theo ngày (DayView)\nchỉ báo ngày xanh/vàng/đỏ/xám"]

  R -->|"loadChildActivities(30, range)"| ACTAPI["api children/{id}/activities\nrange d7|month|d30 thắng days\n(month = 00:00 ngày 1 giờ VN)"]
  ACTAPI --> ROWS["Gộp MỖI ỨNG DỤNG một dòng:\nTAK12 = số lượt nộp + Σ duration_seconds\nazVocab = Σ wordCount (azvocab_day) + Σ duration"]
  ROWS --> CTA["Có/Không hoạt động + «Xem chi tiết →» mở tab"]
```

Không có lời gọi TAK12/azVocab nào ở tab này — đổi tuần/kỳ chỉ chạm Postgres.

## 3. Tab TAK12 — toàn bộ ĐỌC XUYÊN TAK12

```mermaid
flowchart TD
  P["/app/hoc-tap/{childId}/tak12?range="] --> L["loadChildTak12Tab(childId, range)"]
  L -->|song song| F["GET /family (tên con)"]
  L -->|song song| E["api children/{id}/tak12-exams"]
  L -->|song song| K["api children/{id}/tak12-results?range"]

  E --> TE["TAK12 GET learners/{sub}/exams\n→ items: doneQuizCount/totalQuizCount,\nsubscription{type,endAt,isActive}, imagePath"]
  TE --> CARDS["«Chương trình đang ôn luyện»\nsort compareChildExams → top 4\n(ôn gần nhất → nộp nhiều hơn → PRO trước)\nthanh tiến độ + HSD/«Nâng cấp»"]

  K --> WIN["activityRangeWindow(range)\nd7/d30 = cửa sổ trượt\nmonth = từ 00:00 ngày 1 giờ VN"]
  WIN --> TA["TAK12 GET learners/{sub}/attempts?from&to\nstats tính TRÊN CẢ CỬA SỔ, items cắt 100"]
  TA --> KPI["4 ô chỉ số: Bài đã làm · Thời gian luyện tập ·\nĐiểm TB · Bài chờ chấm (ẩn khi 0)"]
  TA --> LIST["«Chi tiết bài làm»: tên + Lần n + chip\nHoàn thành/Chờ chấm/Đang làm + Đúng x/y + điểm"]

  CARDS -->|bấm thẻ| D["/tak12/[examId]: summary + attempts?days\n+ point-prediction (3 lệnh TAK12 song song)"]
```

Lỗi từng nhánh: `exams` lỗi → cả tab báo lỗi; `tak12-results` lỗi → chỉ khối «Kết quả học tập» báo
(`results: null`). TAK12 403 `link_not_found` → 404/403 của api; lỗi mạng/hợp đồng → 503
`exam_report_unavailable` (kèm warn `tak12_*` ở log api ngay trước ProblemDetails).

## 4. Tab azVocab — ĐỌC XUYÊN azVocab, gộp biểu đồ phía client

```mermaid
flowchart TD
  P["/app/hoc-tap/{childId}/azvocab?range="] --> L["loadChildAzvocabSummary(childId, range)\nphụ huynh chỉ phát week|month"]
  L --> A["api children/{id}/azvocab/summary?range"]
  A --> AZ["azVocab GET learners/{sub}/summary?range\n(không guardianSub — azVocab không giữ liên kết)"]

  AZ --> KPI["3 thẻ: Từ mới thêm (period.wordAdded) ·\nThời gian học (timeLearnedSeconds) ·\nTừ đã học (wordsLearned)"]
  AZ --> SER["period.series — bucket NGÀY"]
  SER --> AGG["toChartBuckets (client):\nweek → nhãn T2…CN giờ VN\nmonth → gộp 7 ngày thành «Tuần N»"]
  AGG --> CHART["Biểu đồ 2 trục: cột = số từ, đường = phút"]

  AZ --> WORDS["words.added / words.learned (cắt 100, score 0-100)"]
  WORDS --> GROUPS["Chip 3 nhóm: Mới thêm (thêm trong kỳ, không lặp) ·\nĐang học (score < 80) · Đã nhớ (score ≥ 80)\nnhóm rỗng ẩn; rỗng cả kỳ → «Không có từ nào được học.»"]
```

## 5. Bảng tra nhanh khối → nguồn

| Tab | Khối | Route api | Nguồn |
| :-- | :-- | :-- | :-- |
| (layout) | Chấm «có dữ liệu» trên tab | `children/{id}/learning-apps` | Nội bộ `activity` |
| Tổng quan | Mục tiêu học tập (tuần/ngày) | `children/{id}/progress?week` + `goals` | Nội bộ `goal` + `progress_item` |
| Tổng quan | Hoạt động gần đây (dòng/ứng dụng) | `children/{id}/activities?range` | Nội bộ `activity` (+`duration_seconds`) |
| TAK12 | Chương trình đang ôn luyện | `children/{id}/tak12-exams` | TAK12 `learners/{sub}/exams` |
| TAK12 | Kết quả học tập (4 chỉ số + bài làm) | `children/{id}/tak12-results?range` | TAK12 `learners/{sub}/attempts?from&to` |
| TAK12 | Trang 1 exam (tiến trình/chuyên đề/dự đoán) | `…/tak12-exams/{examId}/*` | TAK12 summary/attempts/point-prediction |
| azVocab | Tiến độ học + biểu đồ + nhóm từ | `children/{id}/azvocab/summary?range` | azVocab `learners/{sub}/summary` |

Ghi chú vận hành: chưa có cache ở api cho các lệnh đọc xuyên (mỗi lần tải trang chạm TAK12/azVocab,
trần 50 s); kế hoạch cache Valkey + xoá theo sự kiện vẫn ở mục «còn thiếu» của spec
`2026-12-02-trang-exam-tak12-cua-con`.
