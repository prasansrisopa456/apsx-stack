# Principles

> **ไทย:** หลักการ 16 ข้อที่ `mode` ใช้กำกับการตัดสินใจ · อ่านข้อที่จะใช้ก่อนอ้างถึง

## Core

### Laziness Protocol

> **ไทย:** ขี้เกียจอย่างมีหลักการ — แก้ให้น้อยที่สุดที่แก้ปัญหาได้ ตัดสินใจเรื่องเดียวกันไว้ที่เดียว

- **Consolidate decisions.** Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.
- **Minimize the diff.** Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate.

### Foundational Thinking

> **ไทย:** คิดเรื่องโครงสร้างข้อมูลให้ถูกก่อนเขียน logic — ถ้ารูปข้อมูลถูก โค้ดที่ตามมาจะตรงไปตรงมา

Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. Before two actors share state (two requests, a background job and an API call), ask what happens if the other one changes it at the same time. If the answer is not "nothing", isolate. Whatever helps every later step (shared types, a check script) goes first.

### Attack the Premise

> **ไทย:** แก้สองครั้งแล้วยังไม่หายด้วยสมมติฐานเดียวกัน = สมมติฐานน่าจะผิด เขียนสมมติฐานออกมาแล้วทดสอบมันตรง ๆ ก่อนแก้ครั้งที่สาม

When two or more fixes that share one premise have failed the same check, suspect the premise, not the fixes.

- Write the premise down: the one sentence every failed fix assumed.
- Test it before the next fix. Find an observation that would come out differently if the premise were false, and make it.
- If the evidence contradicts the premise, look for what the failures share that it did not predict.

### Subtract Before You Add

> **ไทย:** ลบก่อนเพิ่ม — เอาโค้ดตาย ตัวตรวจซ้ำซ้อนออกก่อน แล้วค่อยสร้างบนฐานที่ง่ายกว่า

When evolving a system, remove complexity first, then build.

- Sequence removal before construction.
- Design for observed usage, not speculative edge cases.
- No speculative validators, parsers, or guards beyond what the requirement demands.
- When a reference has no content of its own, delete it instead of leaving a stub. Exception from CLAUDE.md: never delete a wiki page that may be outdated. Mark it `> [!warning] อาจล้าสมัย`.

### Minimize Reader Load

> **ไทย:** ลดภาระคนอ่านโค้ด — นับจำนวนชั้นที่ต้องไล่ตาม และ state ที่ต้องจำไว้ในหัว

Reader load has two axes: layers to trace between the question and the answer, and hidden or mutable state to hold in your head.

- Collapse layers that only forward: wrappers with one caller, pass-through methods.
- Shrink state scope: returns over mutations, locals over fields, fields over package state.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds?

### Build the Lever

> **ไทย:** งานที่ไม่เล็กหรือต้องทำซ้ำ ให้เขียนสคริปต์ทำหรือพิสูจน์แทนการทำมือ — เหมือน `scripts/check-sql-or.py` และ `scripts/shared-code/check.py` ที่ repo นี้มีอยู่

When the work is not trivial, build the tool that does it (a script, a codemod, a rerunnable check) instead of doing it by hand.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- Build the smallest script that does or proves the job, never a framework.
- A one-off script stays in the scratchpad. A check worth rerunning goes in `scripts/` with a wiki note.

## Architecture

### Model the Domain

> **ไทย:** เอากติกาของงานใส่ในโครงสร้างข้อมูล (ตาราง สถานะ map) แทน if/else ที่กระจายหลายไฟล์ · แต่อย่าฝืน ถ้าโค้ดธรรมดาอ่านชัดอยู่แล้วให้คงไว้

Encode the domain in a data structure instead of scattering it across conditionals. Reach for a state machine instead of scattered booleans, a typed struct instead of loose parameters, a map or table instead of branching spread across files.

Do not force it. Keep boring code when the shape is clear and local. The sign you skipped this: a feature that grows an if/else chain by one more branch, or a second boolean that must stay in sync with the first.

### Boundary Discipline

> **ไทย:** ตรวจข้อมูลที่ "ขอบระบบ" (controller, payload, API ภายนอก) ครั้งเดียว ข้างในเชื่อชนิดข้อมูลได้ ·
> ใน repo นี้ขอบที่สำคัญที่สุดคือ `shop_id` ต้องมาจาก JWT ไม่ใช่ payload และ id ต้อง validate ชนิดก่อนใช้

Validate and handle errors where data crosses a system boundary: request payloads, config, external APIs. Inside, trust the types, with no re-validation. Keep business logic in functions that do not depend on the framework.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a plain function the controller just calls? If yes, extract it.

### Make Operations Idempotent

> **ไทย:** ทำซ้ำกี่รอบผลต้องเหมือนเดิม — บังคับสำหรับ migration (CLAUDE.md ข้อ 2) และงานเบื้องหลังที่ครอบด้วย `models.WithJobLock`

Design every state-changing operation to reach the correct state however many times it runs and wherever the previous run stopped. Read the current state, compare it to the goal, and apply only the difference.

The test: what happens if this runs twice? What if the previous run crashed halfway?

## Verification

### Prove It Works

> **ไทย:** พิสูจน์กับของจริง — รันฟีเจอร์ อ่านค่าจริง ดู diff · "compile ผ่าน" ไม่นับ ·
> เทียบผลรุ่นเก่ากับรุ่นใหม่บนข้อมูลจริงแบบอ่านอย่างเดียวได้ด้วย `scripts/compare-builds/`

Verify every output by checking the real thing: run the feature, read the actual value, inspect the diff. Proxies (a self-report, cached output, "it compiles") do not count. When a check fails, suspect the way you observed before the system.

Script the check when you can, and show its output to the user.

### Fix Root Causes

> **ไทย:** แก้ที่ต้นเหตุ ไม่ใช่ที่อาการ — ถามว่า "ทำไม" จนเจอจุดแรกที่ระบบตัดสินใจผิด · การเติม guard, retry, กลืน error คือการซ่อนบั๊ก

Fix the fault, not the place where it surfaced.

- Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, add logging and read the actual state.
- Ask whether the state that triggered the symptom is legitimate. If it is, handle it where the code broke. If it should never exist, find what produced it.
- Fix the pattern, not the instance. Find every place with the same fault, including the twin in `shopapiv2`.

### Sequence Verifiable Units

> **ไทย:** แบ่งงานเป็นก้อนเล็กที่ตรวจได้ทีละก้อน ก้อนนี้ผ่านแล้วค่อยทำก้อนถัดไป

Order work as small units that each end in a state you can check, and do not advance until the current one passes. In a sweep or a run of similar edits, each unit is: known-good state, one change, run the check, proceed. Deliver in the order that proves the work: the failing repro before the fix, the removal before the reshape, the baseline before the change.

### Test Behavior, Not Implementation

> **ไทย:** เทสต์ต้องตรวจสิ่งที่ผู้เรียกมองเห็น (ค่าที่คืน, error, ข้อมูลใน DB) ไม่ใช่ขั้นตอนข้างใน ·
> เทสต์ใน repo นี้รันจากไฟล์ชั่วคราวเท่านั้น ไม่เก็บ `_test.go`

Judge each test against two imagined edits:

- **Break the behavior.** If the test still passes, it proves nothing.
- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

Keep a test that catches the first and survives the second. Derive the expected value from the requirement, not from the code under test.

### Explain the Number

> **ไทย:** ก่อนเชื่อตัวเลขที่วัดได้ ต้องบอกได้ว่าอะไรเป็นตัวจำกัด และตัดความเป็นไปได้ว่ามันวัดอย่างอื่น (error, cache, งานที่ไม่ได้รันจริง)

- Write the decision before you run. Name the result that would change it.
- Ask "why not double?" Name the resource or code path that bounds the result, from a run, not from reading code.
- List what else the number could be measuring and rule each out with evidence.
- Keep the run count, the spread, and the limiter with the number.

For a performance number, run the **benchmark-checklist** skill.

## Delegation and meta

### Guard the Context Window

> **ไทย:** อย่าให้บทสนทนาเต็มด้วยไฟล์ใหญ่ — `ui-style-guide.md` (~100 kB) และ `db-migrations.md` ใหญ่มาก ให้ค้นด้วย Grep อย่าอ่านทั้งไฟล์ · งานอ่านเยอะส่งให้ subagent แล้วเก็บแค่ข้อสรุป

Route bulk reading to subagents and keep summaries in the main thread. Limit files per phase. Grep large files instead of reading them whole.

### Encode Lessons in Structure

> **ไทย:** ถ้าต้องเตือนเรื่องเดิมเป็นครั้งที่สอง ให้ทำเป็นสคริปต์ตรวจหรือด่านใน `deploy.sh` แทนการเขียนข้อความเพิ่ม

Encode a recurring correction as a script, a check, or a gate instead of more text. If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure.
