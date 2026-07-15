Analyze the Apache-style access log located at `/app/access.log` and create a JSON report at `/app/report.json`.

The report must be a JSON object containing exactly these keys: `total_requests`, `unique_ips`, and `top_path`.

Success criteria:

1. `/app/report.json` exists, contains valid JSON, and has exactly the keys `total_requests`, `unique_ips`, and `top_path`.
2. `total_requests` is the number of nonempty access-log entries.
3. `unique_ips` is the number of distinct client IP addresses in the log.
4. `top_path` is the request path that occurs most frequently in the log.