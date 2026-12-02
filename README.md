# Turn a local support CSV into an auditable weekly brief with WorkBuddy

This small example tests a practical desktop AI task: can an assistant read an attached CSV, count every row, and flag data problems before drafting a weekly support brief?

The sample has 12 fictional ticket rows. One ticket ID appears twice and one status is blank. You can use the [sample CSV](sample-support-tickets.csv), the exact prompt, and the answer key below to check the output yourself.

> **Disclosure:** I work on growth for Tencent WorkBuddy. This is a single-task example, not an independent product benchmark.

## Run the task

1. Open WorkBuddy AI on desktop and create a task in **Work**.
2. Choose an available built-in model. The recorded run used **Hy4 flash**, then **Hy4** in a separate new task. Model availability may vary by account and version.
3. Use **More actions → Add Files → Local files** to attach `sample-support-tickets.csv`.
4. Paste the prompt below. Start a fresh task if you want to try another model with the same file and prompt.
5. Check the response against the answer key. Keep the original CSV unchanged.

```text
Use only the attached CSV. Do not access the web or modify the file. Create a short Markdown weekly support triage brief for 2026-11-18 through 2026-11-23. Count all data rows without deduplicating, then count rows by status (open, closed, blank). List the high-priority open rows with ticket ID and date. Identify any duplicate ticket ID or missing status. Explain how you handled those anomalies. Cite the CSV filename and 1-based line numbers (header is line 1). If you cannot read the file, say so rather than guessing.
```

## Answer key

| Check | Expected result |
| --- | --- |
| Data rows | 12, on CSV lines 2–13; do not deduplicate |
| Status | 7 open, 4 closed, 1 blank |
| High-priority open | T001 on 2026-11-18 (line 2); T005 on 2026-11-20 (line 6); T008 on 2026-11-21 (line 9); T010 on 2026-11-22 (line 11) |
| Duplicate ID | T010 appears on lines 11 and 12; retain both rows in the counts |
| Missing status | T012 on line 13; count as blank, without guessing open or closed |

The ID sequence also skips T011. That is visible in the file, but the file alone cannot explain why.

## What happened in the recorded run

On **2026-11-26**, I ran the same prompt once with each built-in model in WorkBuddy AI **5.11.4 for macOS**. Both responses matched all five checks above. The client displayed **42 seconds** for Hy4 flash and **1 minute 7 seconds** for Hy4. These are two observed task times, not a speed comparison or a performance guarantee. The Hy4 flash run used a local Python tool to check the CSV, so the result does not isolate model-only calculation ability.

This record covers one synthetic, 12-row file and one run per model. It does not establish accuracy for larger files, other models, private customer data, or offline operation. The recorded output was a Markdown response; this example does **not** claim that the app saved a report file to disk.

## Why the checks matter

A fluent summary could still be wrong if it silently merges duplicate IDs or turns an empty status into a guess. The prompt therefore asks for row counts, anomaly handling, and line references. Review the answer key before using any generated report for real operations.

For current model selection and capability boundaries, see [WorkBuddy's model configuration documentation](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model-Configuration). The [WorkBuddy product page](https://www.tencentcloud.com/products/workbuddy) describes file operations within directories authorized by the user; this example only tested an attached local CSV.

[Get WorkBuddy](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850)
