# Template Alert và Runbook

Mỗi alert phải dựa trên triệu chứng người dùng hoặc SLO, không dựa trực tiếp vào tên implementation nội bộ.

## Alert 1

`api-tail-latency-slo-breach` (warning) fires when p95
`response_sent.latency_ms` is above 3,000 ms for 10 minutes. It protects the
latency SLO and is owned by `platform-oncall`.

First confirm traffic and error panels, then open a slow trace and use its
correlation ID to find the matching API log. Temporarily reduce retrieval
documents or use the local-answer fallback while the slow dependency is fixed.

- Tên:
- Severity:
- SLI/SLO liên quan:
- Điều kiện và thời gian duy trì:
- Ảnh hưởng tới người dùng:
- Ba bước kiểm tra đầu tiên:
- Mitigation tạm thời:
- Owner:

## Alert 2

`api-error-rate-slo-breach` (critical) fires when failed requests exceed 2% for
five minutes. It is owned by `platform-oncall`. Inspect the error breakdown,
open a failed trace, and search `request_failed` by correlation ID. Roll back
the recent change or disable the failing integration; the local prompt fallback
keeps the chat path available.

- Tên:
- Severity:
- SLI/SLO liên quan:
- Điều kiện và thời gian duy trì:
- Ảnh hưởng tới người dùng:
- Ba bước kiểm tra đầu tiên:
- Mitigation tạm thời:
- Owner:

## Alert 3

`answer-quality-degradation` (warning) fires when average
`response_sent.quality_score` stays below 0.75 for 15 minutes. It is owned by
`ai-product-oncall`. Compare quality by feature, inspect prompt label/version
and retrieved-document count in traces, then correlate the request log. Roll
back the prompt label to the known production version as a temporary mitigation.

- Tên:
- Severity:
- SLI/SLO liên quan:
- Điều kiện và thời gian duy trì:
- Ảnh hưởng tới người dùng:
- Ba bước kiểm tra đầu tiên:
- Mitigation tạm thời:
- Owner:
