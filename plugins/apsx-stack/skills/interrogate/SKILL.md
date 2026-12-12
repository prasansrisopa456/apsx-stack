---
name: interrogate
description: "ให้ผู้ตรวจหลายตัวพยายามทำให้การแก้พัง เก็บเฉพาะข้อที่พิสูจน์ได้ด้วยการรันจริง. Use for 'interrogate', 'adversarial review', 'challenge this', 'stress test this code', 'find blind spots'."
disable-model-invocation: true
---

# Interrogate

> **ไทย:** ตรวจแบบ "จับผิด" — ส่งผู้ตรวจ 3 ตัวไปหาทางทำให้การแก้พัง ข้อที่จะนับต้องพิสูจน์ด้วยการรันจริงเท่านั้น รายงานผลอย่างเดียว ไม่แก้ให้ ·
> ผู้ตรวจแต่ละตัวรับผิดชอบคนละ "มุมที่ตรวจ" · ใช้ token มาก ควรใช้กับงานที่แตะเงิน สิทธิ์ หรือข้อมูลผู้ป่วย

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

> **ไทย:** กำหนดขอบเขตและเจตนาของการแก้ก่อน — ถ้าเจตนาไม่ชัดให้ถามผู้ใช้

The scope is what the user names. Otherwise it is the uncommitted changes plus the commits since the last deploy the user mentions. State the intent in your own words, from the user's message, the commits, and the work note. Ask the user when the intent is unclear.

## Fan out

> **ไทย:** ส่งผู้ตรวจ 3 ตัวพร้อมกัน คนละมุม ทุกตัวได้คำสั่งเดียวกัน

Spawn three `general-purpose` subagents in one message. The first line of each brief is `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of `../mode/`. Give each the scope, the intent, one angle, and the brief below.

| มุม | ตรวจอะไร |
|---|---|
| Security and tenancy | `shop_id` scope, raw `OR` without brackets, id checked against the shop, input types, permission gates, secrets or PII in logs |
| Data correctness | GORM traps in CLAUDE.md section 2 (zero values in `Updates`, `DATE` into `string`, `Create(map)` ids), state conditions in the WHERE with `RowsAffected`, retries and double submits, the twin in `shopapiv2` |
| Contract and UI | response fields and names unchanged, callers in every frontend, `status:false` handling, status codes, language keys, deploy order |

> Break this change from your angle. Prove each finding with a run against the real code: a scratch test, a repro script, or command output that shows the wrong behavior. Keep every repro file in the session scratchpad and delete it when done. Do not edit the repo. Do not connect to any database unless the brief names a safe one. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

> **ไทย:** ผู้สั่งงานรันคำสั่งของแต่ละข้อซ้ำเอง — ข้อที่ไม่เกิดซ้ำหรือไม่ขัดกับเจตนา ตัดทิ้ง

Rerun each finding's command yourself. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Check `git status` shows nothing the adversaries left behind.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and which angle found it. Say "no verified findings" when none survive.
- **Dropped**: for each angle, the count of dropped findings and why.
