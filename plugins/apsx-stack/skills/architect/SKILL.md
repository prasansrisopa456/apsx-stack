---
name: architect
description: "ร่างรูปข้อมูล signature และโครงสร้างโมดูลก่อนเขียนโค้ด. Use for /apsx-stack:architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

# Architect

> **ไทย:** ออกแบบ "รูปร่าง" ก่อนลงมือ — ไล่ทุกส่วนที่การแก้ไปแตะ ร่างมาสองแบบ แล้วเลือกแบบที่ state แต่ละตัวมีเจ้าของเดียว ทำงานหนึ่งอย่างได้ทางเดียว และผู้เรียกต้องรู้น้อยที่สุด

Before writing code, trace every system the change touches. In this repo that is usually: the table and its indexes, the model, the controller and route, the twin in `shopapiv2`, the frontend that calls it, and the wiki pages.

Then sketch two different shapes for it: structs, function signatures, the endpoint's request and response, the table columns. Pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

> **ไทย:** ร่างสองแบบที่ต่างกันจริง — struct, signature, request/response ของ endpoint, คอลัมน์ของตาราง แล้วเลือกพร้อมเหตุผล

Constraints the shape must meet here:

- An existing response keeps its fields and their names. Add fields, do not rename or remove them.
- `shop_id` comes from the JWT and is in the WHERE of every multi-tenant query.
- Code every Go service uses the same way goes in `shared/`.
- A new table or column goes through the `db-migration` playbook.

> **ไทย:** ข้อจำกัดของ repo นี้ — response เดิมห้ามเปลี่ยนชื่อหรือลบ field · shop_id มาจาก JWT · ของที่ใช้ร่วมกันเข้า `shared/` · schema ใหม่ผ่าน playbook `db-migration`

Show the user both sketches and your pick before the code, unless the choice is obvious.
