---
name: why
description: "ตอบว่าทำไมโค้ดถึงเป็นแบบนี้ จากประวัติ commit และบันทึกงานใน wiki ไม่ใช่เดาจากโค้ด. Use for 'why does X work this way', design rationale, regressions, postmortems. Use how for runtime behavior."
disable-model-invocation: true
---

# Why

> **ไทย:** ตอบคำถาม "ทำไมถึงทำแบบนี้" จาก **บันทึก** ไม่ใช่จากโค้ด ·
> repo นี้ไม่ใช้ PR เหตุผลจึงอยู่ในข้อความ commit และบันทึกงานใน `Clinic-APP/_meta/`

Answer from the record, not the code. Read, in this order:

1. The commits that introduced the target and each later change: `git log -S '<text>' -- <path>`, `git log --follow -- <file>`, `git blame`. Commit messages here are long and state the reason.
2. The work notes: grep `Clinic-APP/_meta/` for the function, endpoint, table, or commit hash.
3. Thai comments next to the code. They often carry the date and the reason.

Cite what the authors wrote, with the commit hash or the note path. Mark your own inferences as inferences. Say what the record does not answer.

> **ไทย:** อ้างสิ่งที่ผู้เขียนเขียนไว้จริง (hash ของ commit หรือ path ของบันทึก) · สิ่งที่อนุมานเองต้องบอกว่าเป็นการอนุมาน · บอกด้วยว่าบันทึกไม่ได้ตอบเรื่องใด
