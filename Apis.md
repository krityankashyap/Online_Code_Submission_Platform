# LeetCode Judge — API Reference (copy-paste ready)

Base URLs
- Problem Service    → `http://localhost:3000/api/v1`
- Submission Service → `http://localhost:3001/api/v1`
- Evaluator Service  → `http://localhost:3002/api/v1`

> Tip: run these top-to-bottom during the demo. Steps that need an id are marked.
> Health checks use `/ping/health` (plain `/ping` is intentionally skipped — it has a known validation bug).

---

## Pre-flight check — are all three services up? (run this FIRST)

```bash
for p in 3000 3001 3002; do nc -z localhost $p 2>/dev/null && echo "port $p: UP" || echo "port $p: DOWN  <-- start this service"; done
```

Expected: all three `UP`. If any is `DOWN`, open a terminal in that service's folder and run `npm run dev` before demoing.
- 3000 = ProblemService · 3001 = SubmissionService · 3002 = EvaluatorService

---

## 0) Health check — all three services

```bash
curl -s http://localhost:3000/api/v1/ping/health   # Problem Service   -> OK
curl -s http://localhost:3001/api/v1/ping/health   # Submission Service -> OK
curl -s http://localhost:3002/api/v1/ping/health   # Evaluator Service  -> OK
```

---

## 1) Problem Service (port 3000)

### Create a problem  ➜ copy the returned `id`
```bash
curl -s -X POST http://localhost:3000/api/v1/problems \
  -H 'Content-Type: application/json' \
  -d '{
    "title":"Square a Number",
    "description":"Read an integer n and print n*n.",
    "difficulty":"easy",
    "testcases":[{"input":"6","output":"36"},{"input":"5","output":"25"}]
  }'
```

### List all problems
```bash
curl -s http://localhost:3000/api/v1/problems
```

### Get one problem by id  (replace <PROBLEM_ID>)
```bash
curl -s http://localhost:3000/api/v1/problems/<PROBLEM_ID>
```

### Filter by difficulty  (easy | medium | hard)
```bash
curl -s http://localhost:3000/api/v1/problems/difficulty/easy
```

### Update a problem  (replace <PROBLEM_ID>)
```bash
curl -s -X PUT http://localhost:3000/api/v1/problems/<PROBLEM_ID> \
  -H 'Content-Type: application/json' \
  -d '{ "difficulty":"medium" }'
```

### Delete a problem  (replace <PROBLEM_ID>)
```bash
curl -s -X DELETE http://localhost:3000/api/v1/problems/<PROBLEM_ID>
```

---

## 2) Submission Service (port 3001)

### Submit a CORRECT Python solution  ➜ copy the returned `id`
```bash
curl -s -X POST http://localhost:3001/api/v1/submissions \
  -H 'Content-Type: application/json' \
  -d '{
    "problemId":"<PROBLEM_ID>",
    "language":"python",
    "code":"n=int(input())\nprint(n*n)"
  }'
```

### Submit a WRONG Python solution  (will come back WA)
```bash
curl -s -X POST http://localhost:3001/api/v1/submissions \
  -H 'Content-Type: application/json' \
  -d '{
    "problemId":"<PROBLEM_ID>",
    "language":"python",
    "code":"n=int(input())\nprint(n+n)"
  }'
```

### Submit a CORRECT C++ solution
```bash
curl -s -X POST http://localhost:3001/api/v1/submissions \
  -H 'Content-Type: application/json' \
  -d '{
    "problemId":"<PROBLEM_ID>",
    "language":"cpp",
    "code":"#include <iostream>\nusing namespace std;\nint main(){int n;cin>>n;cout<<n*n<<endl;return 0;}"
  }'
```

### Poll a submission for its verdict  (replace <SUBMISSION_ID>)
Run a few times — status flips pending -> completed, verdicts appear in submissionData.
```bash
curl -s http://localhost:3001/api/v1/submissions/<SUBMISSION_ID>
```

### All submissions for a problem  (replace <PROBLEM_ID>)
```bash
curl -s http://localhost:3001/api/v1/submissions/problem/<PROBLEM_ID>
```

### Delete a submission  (replace <SUBMISSION_ID>)
```bash
curl -s -X DELETE http://localhost:3001/api/v1/submissions/<SUBMISSION_ID>
```

### (Internal) Update status — called by the Evaluator, shown for reference only
```bash
curl -s -X PATCH http://localhost:3001/api/v1/submissions/<SUBMISSION_ID>/status \
  -H 'Content-Type: application/json' \
  -d '{ "status":"completed", "submissionData":{"<testcaseId>":"AC"} }'
```

---

## 3) Evaluator Service (port 3002)

No business REST API — it is a background BullMQ worker. It pulls jobs off the
Redis `submission` queue, runs code inside locked-down Docker containers, and
calls the Submission Service back with the verdicts. Only surface is health:

```bash
curl -s http://localhost:3002/api/v1/ping/health   # -> OK
```

---

## Verdict legend
- `AC`    → Accepted (output matched)
- `WA`    → Wrong Answer
- `TLE`   → Time Limit Exceeded
- `Error` → Compilation / runtime error

## Suggested demo flow
1. Health check all three services (Section 0)
2. Create a problem (Section 1) — copy its id
3. Submit correct Python (Section 2) — copy its id
4. Poll the submission until it is `completed` with `AC`
5. Submit the wrong solution — poll until `WA`
6. List all submissions for the problem
