# Luồng dữ liệu cho màn hình chi tiết bài làm của con trên EduHUB

Luồng dữ liệu kết hợp cả EventOutbox và API

- **EventOutbox**: đếm số câu hỏi/quiz đã làm theo ngày (mục tiêu, tiến độ, hoạt động gần đây) — EduHub lưu giá trị câu hỏi/quiz vào bảng `learning.activity` / `learning.progress_item`.
- **API**: phân tích nhiều chủ điểm/dạng bài/quiz category trong một exam

## Flow

```mermaid
flowchart LR
  subgraph WEB["eduhub web (Server Component + BFF)"]
    LAYOUT["Tổng hợp bài làm của từng con\nTAK12 + azVocab (theo childId)"]
    OV["Tổng hợp bài làm của các con"]
    TK["Màn hình tổng hợp bài làm TAK12"]
    AZ["Màn hình tổng hợp bài làm azVocab"]
    EX["Màn hình chi tiết một exam TAK12 \n[examId]"]
  end

  subgraph API["eduhub api /v1/guardian"]
    VIEWS["LearningViews\n(sử dụng EvenOutbox)"]
    REPORTS["ExamReports\n(Backend-to-backend API)"]
  end

  subgraph PG["Postgres/EduHUB.*"]
    ACT[("activity\n(duration_seconds)")]
    PRG[("progress_item + goal")]
  end

  subgraph TAK12["TAK12 (xác thực qua API key + GuardianLinks)"]
    T1["GET learners/{sub}/exams"]
    T2["GET learners/{sub}/attempts?from&to"]
    T3["GET …/exams/{id}/summary"]
    T3["GET …/exams/{id}/attempts"]
    T3["GET …/exams/{id}/point-prediction"]
  end

  subgraph AZV["azVocab (xác thực qua API key)"]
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
  REPORTS -->|guardianSub (useSession)| T1
  REPORTS --> T2
  REPORTS --> T3
  REPORTS --> A1

  subgraph INGEST["EduHUB Worker"]
    NATS["NATS outbox\n(quiz_attempt.completed.v1,\nazvocab day/quiz)"]
    BACKFILL["Backfill\n(Khi xem hoạt động của con gần đây)"]
  end
  NATS --> ACT
  NATS --> PRG
  BACKFILL -.-> ACT
```
