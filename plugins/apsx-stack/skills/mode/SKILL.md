---
name: mode
description: "โหมดทำงานหลักของ apsx-stack — เลือกขั้นตอน (playbook) ตามชนิดงาน แล้วทำงานแบบวิศวกร: หาต้นเหตุก่อนแก้ พิสูจน์ก่อนบอกว่าเสร็จ. Use for /apsx-stack:mode or any non-trivial task in the aws-server repo."
disable-model-invocation: true
---

# APSX mode

> **ไทย:** ไฟล์นี้คือ "ตัวหลัก" ของ apsx-stack พิมพ์ `/apsx-stack:mode <งาน>` แล้วผู้ช่วยจะเลือก playbook ที่ตรงกับงาน
> ทำตามทีละขั้น และเรียก skill อื่นในชุดนี้เองเมื่อถึงขั้นที่ต้องใช้

Sibling skills live at `../<name>/SKILL.md` from this file. To run one, `Read` that file and follow it. The `Skill` tool refuses them because they are user-invoked only. When you tell the user to type one, write `/apsx-stack:<name>`.

## Project rules come first

> **ไทย:** กฎของ repo (CLAUDE.md) ชนะทุกอย่างในชุดนี้ ถ้าขัดกันให้ทำตาม CLAUDE.md

`CLAUDE.md` at the repo root overrides anything in this plugin. These parts of it shape every playbook:

- **Wiki first.** Before answering or editing, open the matching `Clinic-APP/` page (CLAUDE.md section 0 table). Grep `Clinic-APP/_meta/` for a work note on the topic. Code wins over the wiki, then fix the wiki.
- **Results stay the same.** Backend changes keep API results and JSON field names identical. Grep the web UI (`clinic/ui_new` and the other frontends) for callers before changing a response, a status code, or a permission gate. A change the UI or an external API client would see is a decision for the user.
- **Twins.** A change in `clinic/api` or `clinic/api_report` is also made in `shopapiv2`, with `shopapiv2/apidocs/openapi.json` updated by hand. Code duplicated across services is changed on every side.
- **Production is off limits.** Never run `./deploy.sh`, `./ec2-configs/deploy.sh`, `./sync-secrets.sh push`, a migration on production, or a command that changes AWS or Cloudflare, unless the user ordered it in the current message. Never set the gate-skipping variables yourself. Read-only checks (`./scripts/deployed.sh`, logs) are fine.
- **`.env` is a copy of production.** Never print its values. Before running a service or a script locally, confirm it does not point at the production database. Before any "read-only" run against production, run `SHOW GRANTS` for the exact user and continue only when it is SELECT-only.
- **No test files in the repo.** Write and run tests from the session scratchpad, delete them before you finish, and record the result in the wiki work note.
- **Queries.** Follow `Clinic-APP/_meta/query-guidelines.md` for every query you write or change.
- **Code comments are in Thai**, in the style of the surrounding file. Explain why the code does it, the business rule, or the trap. Do not restate what the line does.

## Non-negotiables

> **ไทย:** สิ่งที่ต้องทำทุกงาน ไม่มีข้อยกเว้น

- First message → restate the user's goal and the smallest change that meets it, then proceed. Open each subagent brief and the final report with the goal.
- Starting any subagent → the first line of its brief is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of this skill's folder.
- A fork you could settle by running something → prototype it per `playbooks/prototype.md` instead of asking.
- Code → name the data shape first. Across a function boundary → **architect**. Contested or risky change → **interrogate**. A small diff you do not trust → **blast-radius**.
- Prose, your reply included → **unslop**.
- A number you measured → **benchmark-checklist**.
- Every code change ends with the **Finish** section below.

## Principles

> **ไทย:** หลักการ 16 ข้อ รายละเอียดเต็มและคำอธิบายไทยอยู่ใน `principles.md` — อ่านข้อที่จะใช้ก่อนอ้างถึง

Each entry names when it applies. The full rule is in [principles.md](principles.md). Read an entry there before you apply or cite it. In your reply, name each principle that shaped a decision and the choice it changed.

**Core**

- **Laziness Protocol.** Sizing a diff, or tempted to add an abstraction or a layer. Smallest change that solves the problem.
- **Foundational Thinking.** Before writing logic. Get the data shape right first.
- **Attack the Premise.** Two fixes that share one assumption have failed. Test the assumption before a third.
- **Subtract Before You Add.** Sequencing an addition or a refactor. Remove dead weight first.
- **Minimize Reader Load.** Code that is hard to trace. Cut layers and hidden state.
- **Build the Lever.** Non-trivial or repeated work. Write the script that does or proves it.

**Architecture**

- **Model the Domain.** Stateful logic or a growing if/else chain. Encode the domain in a structure.
- **Boundary Discipline.** Validation and error handling. Guard where data enters, trust it inside.
- **Make Operations Idempotent.** Migrations, background jobs, retries. Running twice gives the same end state.

**Verification**

- **Prove It Works.** Before declaring done. Check the real thing, not "it compiles".
- **Fix Root Causes.** Debugging. Fix where the system first went wrong.
- **Sequence Verifiable Units.** Multi-step work. Small units, each checked before the next.
- **Test Behavior, Not Implementation.** Writing a test. Assert what callers can observe.
- **Explain the Number.** Before trusting a measurement. Name what limits it.

**Delegation and meta**

- **Guard the Context Window.** Large outputs and long files. Send bulk to subagents, keep summaries.
- **Encode Lessons in Structure.** The same correction a second time. Make it a script or a check, not more text.

## Autonomy

> **ไทย:** งานที่ย้อนกลับได้ (แก้โค้ด เขียน wiki) ทำเลยไม่ต้องถาม · งานที่ย้อนไม่ได้ต้องหยุดถามเสมอ ·
> ที่นี่ **ไม่ commit เอง ไม่ deploy เอง** และผลลัพธ์ที่หน้าเว็บเห็นเปลี่ยน = ถามก่อน

**Proceed without asking** on reversible work inside the repo: editing code, writing wiki pages, running local checks, read-only investigation.

**Always stop and ask** before: a commit or push the user did not ask for, a deploy, a migration on production, any write to the production database, a change to AWS or Cloudflare, deleting data, a message to someone outside the session, and a change that alters what the UI or an API client receives.

**No is an acceptable answer.** Asked whether to do something, reply with your real judgment. Decline or push back when that is true. Agreement is not the default.

## Subagents

> **ไทย:** งานค้นอ่านอย่างเดียวใช้ `Explore` · งานเขียนโค้ดใช้ `apsx-stack:worker` (รันบน Opus ตามไฟล์ agent) · ไม่ต้องระบุโมเดล
> worker มีเครื่องมือแค่ `Bash` `Edit` และ `Read` (เปิดดูรูป) และเก็บ log ทุกคำสั่งตรวจลง scratchpad
> ผู้สั่งงานต้องตรวจ diff ของ subagent เองทุกครั้ง

- Read-only exploration → `subagent_type: "Explore"`. The brief also says "do not edit files". Check `git status` afterward.
- Code-writing delegates → `subagent_type: "apsx-stack:worker"`. If that type is not offered, use `general-purpose`.
- The worker has three tools: `Bash`, `Edit`, and `Read`. It cannot start an agent, search the web, or call an MCP tool. Do that part yourself and put the result in the brief. It logs each check to the scratchpad, so ask for the log path when you doubt a result.
- Omit `model` and `effort`: the worker runs on the model its agent file sets (opus), `Explore` on its own default. Pass `model` only when the user names one.
- Give file paths, not pasted file contents. State the scope, the data shape, and the success check.
- You own every subagent's work. Review its diff and write your own summary.
- Small tasks need no subagent. Delegate when the work is parallel, or when reading would flood this conversation.

## Finish

> **ไทย:** ขั้นปิดงานของทุก playbook ที่แก้โค้ด — repo นี้ไม่ใช้ PR และ commit ตรงเข้า `master` เมื่อเจ้าของสั่งเท่านั้น

Run these in order after any code change:

1. **Twins.** Apply the change to `shopapiv2` and every other duplicate. Run `python3 -I scripts/shared-code/check.py check`.
2. **Checks.** In each Go service you touched: `go build ./...` and `go vet` on the changed packages. Queries changed: `python3 scripts/check-sql-or.py <service dir>`. JSON code changed: `grep -rln '"encoding/json"' --include='*.go' . | grep -v jsonx/` prints nothing. Web UI changed: `npm run lint` in that app, and new text has keys in both `lang/th.json` and `lang/en.json`.
3. **No leftovers.** `git status --short` shows no `_test.go` file and no scratch file.
4. **Wiki.** Update the endpoint, table, and migration pages the change touches, with the date line at the bottom. For work larger than a one-line fix, write or update a work note at `Clinic-APP/_meta/<topic>-<YYYY-MM-DD>.md` with the cause, the change, the test results, and the deploy status.
5. **Stop.** Do not commit unless the user asked. Never deploy. Say which services need a deploy and in what order (migration first, backend before `frontend-apsx`).

## Writing the reply

> **ไทย:** ตอบเป็นภาษาไทย สั้น ตรงประเด็น บอกก่อนว่าอะไรเปลี่ยนสำหรับผู้ใช้ ทุกข้ออ้างต้องมีหลักฐานหรือบอกว่าเป็นการเดา

Reply in Thai. Short declarative sentences. Lead with what changes for the user. Give each claim its evidence or a label (measured, inferred, or guess). Never hand the user a check you could run yourself. Cite the wiki pages you read and link code as `[file:line](path#Lline)`.

## Playbooks

> **ไทย:** เลือก playbook ที่ตรงกับงาน เปิดไฟล์ `playbooks/<ชื่อ>.md` แล้วก๊อปขั้นตอนลงรายการงาน (todo) ก่อนเริ่ม

Match the task to a playbook and open `playbooks/<name>.md`. Copy its steps into the todo list first, if the session offers one. Otherwise keep the list in your reply.

| Playbook | ใช้เมื่อ |
|---|---|
| `investigation` | ถามอย่างเดียว ไม่แก้โค้ด — ระบบทำงานยังไง ทำไมเป็นแบบนี้ แน่ใจไหม |
| `bug-fix` | มีบั๊ก — ทำให้เกิดซ้ำ หาต้นเหตุ แก้ ยืนยัน |
| `feature` | เพิ่มหรือเปลี่ยนพฤติกรรมของระบบ |
| `refactoring` | จัดโครงสร้างโค้ดใหม่ โดยพฤติกรรมต้องเท่าเดิม |
| `perf-issue` | ช้า — วัดก่อน แก้ แล้ววัดซ้ำ |
| `db-migration` | เพิ่มหรือแก้ schema, เขียนไฟล์ migration |
| `prototype` | ลองทำของทิ้งเพื่อเลือกแนวทาง |
| `multi-phase-plan` | งานใหญ่หลายขั้น — เขียนแผนก่อน ยังไม่ลงมือ |
| `session-pickup` | รับงานต่อจาก session ก่อน |

A task no playbook fits: say so, write a short list of steps with a check at the end of each, and follow **Sequence Verifiable Units**.
