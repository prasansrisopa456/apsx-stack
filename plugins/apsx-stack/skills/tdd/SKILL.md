---
name: tdd
description: "แก้บั๊กโดยเขียนเทสต์ที่พังก่อน แล้วค่อยแก้ — เทสต์รันจากไฟล์ชั่วคราว ไม่เก็บใน repo. Use only when the user asks for TDD, a failing test, or a regression test, or when the bug has an obvious cheap local test target."
disable-model-invocation: true
---

# TDD bug fix

> **ไทย:** ทำให้พฤติกรรมที่ผิด "รันได้" ก่อนแตะโค้ดจริง — เทสต์ต้องพังก่อนแก้ และผ่านหลังแก้ ·
> **ข้อสำคัญ:** เจ้าของระบบสั่งไม่เก็บ `_test.go` ใน repo เทสต์จึงเขียนเป็นไฟล์ชั่วคราว รันเสร็จลบทิ้ง แล้วบันทึกผลใน wiki แทน

When fixing a bug with a clear, cheap test path, make the broken behavior executable before changing production code.

Do not force a test when it would be impractical: broad setup, brittle mocks, a database, production-only state, vague reproduction steps. Use the closest useful check instead.

## Where the test lives

> **ไทย:** วางไฟล์เทสต์ชั่วคราวข้างโค้ดเพื่อให้ `go test` เห็น package แล้วลบทันทีหลังรัน — หรือเขียนเป็นสคริปต์ใน scratchpad ถ้าทำได้

A Go test must sit in the package it tests. Create `zz_tmp_<topic>_test.go` next to the code, run `go test -run <Name> ./<pkg>/`, and delete the file before you report. Confirm with `git status --short`. Where the check can run from outside the package, write it in the session scratchpad instead. The test must not connect to a database.

## Workflow

1. **Understand the bug.** The intended behavior, the current behavior, the affected path, the smallest observable reproduction.
   > ไทย: เข้าใจบั๊ก — ควรเป็นยังไง ตอนนี้เป็นยังไง ทำให้เกิดซ้ำแบบเล็กที่สุดได้ยังไง
2. **Choose the narrowest executable check.** A pure function is the best target. If no practical test path is obvious, do not build one just to satisfy the workflow.
   > ไทย: เลือกจุดตรวจที่แคบที่สุด — ฟังก์ชันที่ไม่แตะ DB ดีที่สุด
3. **Write the failing test first.** It encodes intended behavior, not the current implementation.
4. **Run it before fixing.** Confirm it fails for the intended reason. If it passes, or fails for another reason, correct the test first.
   > ไทย: รันก่อนแก้ ต้องพังด้วยเหตุผลที่ถูกต้อง
5. **Fix the bug.** The smallest production change that satisfies the intended behavior.
6. **Rerun.** Confirm it passes. Save both outputs.
7. **Delete the test file.** Record in the wiki work note what was tested, the failing output, the passing output, and that the test file was not kept.
   > ไทย: ลบไฟล์เทสต์ แล้วบันทึกใน wiki ว่าทดสอบอะไร ผลก่อนและหลัง และไม่ได้เก็บไฟล์เทสต์ไว้

## Guardrails

> **ไทย:** ข้อห้าม

- Prefer no test over a bad test. A bad test mostly tests mocks, encodes implementation details, or depends on timing.
- Keep the test focused on the bug.
- Do not link to a test file from a wiki page.

## Final response

- The failing-before check and the failure it produced.
- The passing-after run.
- If you could not show a failure before the fix, say why and describe the closest check you used.
