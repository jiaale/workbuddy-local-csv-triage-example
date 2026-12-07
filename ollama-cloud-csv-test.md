# Test a local Ollama model and a cloud model on the same WorkBuddy CSV

This reproduction note accompanies [the DEV walkthrough](https://dev.to/gailoo/how-to-use-a-local-ollama-model-and-a-cloud-model-in-workbuddy-2h3d). Use the [synthetic CSV](sample-support-tickets.csv) and the same prompt in two fresh Work tasks. This case checks whether the report can be reconciled to the file before it goes into a support handoff.

> I work on growth for Tencent WorkBuddy. Codex ran both desktop tasks at my direction and drafted this note from the observed results.

## Recorded setup

December 7, 2026. WorkBuddy AI 5.12.3 in Work mode on an Apple M4 MacBook Air with 24 GB unified memory and macOS 15.7.3. The two file tasks used different manually selected models, one built-in Hy4 flash and one local Ollama `qwen3:4b`. Ollama 0.40.20 identified this weight as Qwen3 4B Thinking 2507, Q4_K Medium, and `ollama list` showed model ID `359d7dd4bcda`.

The Ollama server used `127.0.0.1:11434`, cloud features disabled, and a 32,768-token context. In WorkBuddy, I added a **Custom** model with endpoint `http://127.0.0.1:11434/v1/chat/completions`, model name `qwen3:4b`, placeholder API key `ollama`, and **Tool Calling** on. The app reported that the connection succeeded. See the [WorkBuddy model settings](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model-Configuration) for provider-specific options.

## Reproduce the file task

Attach the CSV with **More actions → Add Files → Local files**. Start a new Work task for each model. Select the model yourself and use this prompt without supplying the answer key. The file used in the recorded runs had a longer local filename and the same synthetic rows. Its SHA-256 matched the repository copy before and after testing.

```text
Use only the attached CSV. Do not access the web or modify the file. Create a short Markdown weekly support triage brief for 2026-11-18 through 2026-11-23. Count all data rows without deduplicating, then count rows by status (open, closed, blank). List the high-priority open rows with ticket ID and date. Identify any duplicate ticket ID or missing status. Explain how you handled those anomalies. Cite the CSV filename and 1-based line numbers (header is line 1). If you cannot read the file, say so rather than guessing.
```

## Compare the outputs

| Check | Expected | Hy4 flash | Ollama `qwen3:4b` |
| --- | --- | --- | --- |
| Data rows | 12, lines 2–13 | Matched | Reported 13, lines 2–14 |
| Status | Open 7, closed 4, blank 1 | Matched | Matched, with the correct line groups |
| High-priority open | T001, T005, T008, T010 on lines 2, 6, 9, 11 | Matched | Omitted T005 and mixed the two T010 rows |
| Duplicate | Keep both T010 rows, lines 11 and 12 | Matched | Cited both lines but said only one instance was retained |
| Blank status | T012, line 13 | Matched | Matched |

WorkBuddy displayed **16 seconds** for Hy4 flash and **19 minutes 57 seconds** for Ollama. The score was **5/5** and **2/5**, respectively. The Ollama response cited both T010 lines in its status breakdown while saying it removed one duplicate. It also mislabeled the channel for T008. Those inconsistencies are why the answer key checks both totals and source lines.

You can audit the core counts independently with Python 3. Run the snippet from the repository root.

```python
import csv
from collections import Counter

with open("sample-support-tickets.csv", newline="", encoding="utf-8-sig") as file:
    rows = list(enumerate(csv.DictReader(file), start=2))

print("Rows:", len(rows))
print("Status:", Counter(row["status"] or "blank" for _, row in rows))
ids = Counter(row["ticket_id"] for _, row in rows)
for line, row in rows:
    if row["status"] == "open" and row["priority"] == "high":
        print("High priority open:", line, row["ticket_id"], row["date"])
    if ids[row["ticket_id"]] > 1:
        print("Duplicate ID:", line, row["ticket_id"])
    if not row["status"]:
        print("Blank status:", line, row["ticket_id"])
```

These are one-run task results on a single sample. The local server logged requests from loopback and context shifts during the CSV run. App-wide network traffic and other local models and context settings remain unmeasured.

[WorkBuddy desktop download](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850)
