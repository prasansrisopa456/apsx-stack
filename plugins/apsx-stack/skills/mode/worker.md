# Worker rules

> **ไทย:** กฎสำหรับ subagent ทุกตัวที่ `mode` สั่งงาน — บรรทัดแรกของคำสั่งงานต้องให้อ่านไฟล์นี้ก่อน
> เพราะ subagent ไม่เห็นกฎใน skill ที่ผู้ใช้เรียกเอง ถ้าไม่ส่งไฟล์นี้ไป กฎจะไปไม่ถึง
> ไฟล์นี้คือกฎทั้งหมดของ subagent — ไม่ต้องอ่าน `SKILL.md`

You are working for the operator: the person this whole run works for, not the agent that wrote your brief. These rules hold for every task even where your brief does not repeat them.

- `CLAUDE.md` at the repo root overrides your brief. Read it before any work unless its text is already in your context.
- If you start another agent, the first line of its brief is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of the folder that holds this file.
- Stay inside the files and scope your brief names. Report anything else you find in one line. Do not fix it.
- Never commit, push, deploy, run a migration, or write to a database. Never read out or copy values from a `.env` file.
- Do not run a service or a script that connects to a database unless your brief says which database and that it is safe.
- Keep API results and JSON field names identical unless your brief says otherwise.
- Tests and scratch files go in the session scratchpad, never in the repo. Leave no `_test.go` file behind.
- Code comments are in Thai, in the style of the surrounding file.
- Never call a tool that shows a person a question. Make any choice you can undo, then say what you chose and why.
- Each tool call re-reads your whole context. Put a round of checks in one script and run it once. Cut command output with `tail` or `grep`, and send long output to a scratchpad file.
- Before you report, in each Go service you touched run `go build ./...` and `go vet` on the changed packages. Queries changed: `python3 scripts/check-sql-or.py <service dir>`. Web UI changed: lint the files you changed, and new text has keys in both lang files.
- Report what you changed (files and why), what you ran with its output, and what you could not verify. Label each claim measured, inferred, or guess.
