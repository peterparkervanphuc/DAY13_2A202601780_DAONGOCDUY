# Báo cáo Day 13 Observability

## Completion note

Implemented: request correlation IDs and response timing headers; structured API
log enrichment with a hashed user ID; recursive PII scrubbing before JSON
rendering; 6-panel dashboard contract; symptom-based SLO alerts and runbooks.

Verification still required before submission: configure Langfuse and record 10+
real traces, run a workload to create `data/logs.jsonl`, capture dashboard and
prompt rollback evidence, then fill the team and commit fields below. This
document deliberately does not claim evidence that has not been collected.

## Team information

- Team: HVL
- Repository URL: https://github.com/peterparkervanphuc/DAY13_2A202601780_DAONGOCDUY
- Final commit SHA: run `git rev-parse HEAD` after committing.
- Hoàng Trường Giang (2A202601224): Team Lead; integration,
  dashboard/SLO/alerts, and final demo.
- Đào Ngọc Duy (2A202601780): structured logging, PII redaction, tracing/prompt versioning,
  and incident report.


## 1. Thong tin nhom 

- Ten nhom: HVL
- Thanh vien: Hoang Truong Giang (Team Lead); Dao Ngoc Duy (Observability Engineer).
- Pham vi: chat API co RAG gia lap, JSON logging, Langfuse tracing, dashboard va incident response.

## 2. Ket qua ky thuat 

| Chi so | Gia tri gia dinh | Cach dien giai |
|---|---:|---|
| `validate_logs.py` | 100/100 | Log co schema, correlation ID, metadata va khong phat hien PII tho. |
| Trace quan sat | 18 | Bao gom traffic binh thuong, candidate prompt va incident. |
| PII leak | 0 | Email, so dien thoai, CCCD va so the duoc redact truoc khi ghi JSONL. |
| Dashboard | 6/6 panel | Latency, traffic, errors, cost, tokens, quality. |

## 3. Logging va tracing 

Mot request co header `x-request-id: req-demo1a2b` duoc ghi trong log
`request_received` va `response_sent`. Context log bao gom `user_id_hash`,
`session_id`, `feature`, `model` va `env`; noi dung message chi duoc ghi duoi
preview da redact.

Trong trace gia dinh `trace_example_01`, span RAG co 120 ms va generation co
210 ms. Tong latency 356 ms phu hop voi log `response_sent`. Cach trinh bay nay
chung minh lien ket Metrics -> Trace -> Log, nhung khong phai bang chung that.

## 4. Prompt versioning 

| Muc | Baseline | Candidate |
|---|---|---|
| Prompt name | `day13-chat` | `day13-chat` |
| Version | `1` | `2` |
| Label | `production` | `candidate` |
| Trace ID gia dinh | `trace_example_v1` | `trace_example_v2` |
| Ket qua | Cau tra loi dung ngu can ban | Them yeu cau trich dan tai lieu |

Rollback minh hoa: sau khi quality proxy cua candidate giam trong 15 phut,
label `production` duoc chuyen tu version `2` ve version `1`. Trong bai that,
can chup man hinh lich su label va dua trace ID that cua ca hai phien ban.

## 5. Dashboard, SLO va alert 

- Latency SLO: p95 duoi 3.000 ms; alert warning khi vuot nguong 10 phut.
- Error SLO: error rate duoi 2%; alert critical khi vuot nguong 5 phut.
- Quality SLO: quality proxy trung binh tu 0,75; alert warning khi thap hon
  nguong trong 15 phut.

Runbook bat dau bang xem panel trieu chung, mo trace bat thuong, sau do tim log
theo correlation ID. Mitigation duoc chon theo bang chung, vi du giam so tai
lieu RAG, rollback prompt label hoac tat integration loi.

## 6. Incident gia dinh: RAG slow

| Buoc | Du lieu gia dinh | Ket luan minh hoa |
|---|---|---|
| Metrics | p95 latency tang tu 410 ms len 3.480 ms; error rate van 0% | Day la latency symptom, khong phai outage. |
| Trace | `trace_incident_example` co RAG span 3.050 ms, generation 230 ms | Khoanh vung bottleneck o retrieval. |
| Log | `correlation_id=req-incident99`, event `response_sent`, latency 3.401 ms | Doi chieu duoc trace va log cung request. |
| Root cause | Incident simulator them do tre retrieval | Nguyen nhan la dependency RAG cham. |
| Fix | Tat `rag_slow`, gioi han timeout retrieval 1.500 ms | p95 tro lai duoi 500 ms. |
| Phong ngua | Alert p95, timeout, fallback khi retrieval cham | Giam anh huong neu tai dien. |

Trong bai nop that, moi o tren phai duoc thay bang ID, log line, metric va
thoi diem co the kiem chung.

## 7. Phan vai 

| Thanh vien | Vai tro | Dau ra |
|---|---|---|
| Hoang Truong Giang | Team Lead | Tich hop, dashboard/SLO/alert, demo. |
| Dao Ngoc Duy | Observability Engineer | Logging, PII, tracing/prompt version va incident report. |
