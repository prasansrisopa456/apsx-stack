---
name: blast-radius
description: "หาว่าการแก้นี้จะทำอะไรพังที่อื่นได้บ้าง ก่อนขึ้น production และพิสูจน์ข้อเท็จจริงที่ทำให้มันปลอดภัยด้วยการรันโค้ดจริง. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust."
disable-model-invocation: true
---

# Blast radius

> **ไทย:** หา "รัศมีความเสียหาย" ของการแก้ — สิ่งที่จะพังที่อื่นซึ่ง grep มองไม่เห็น ·
> `how` บอกว่าโค้ดทำอะไร · `why` บอกว่าทำไมเป็นแบบนี้ · `blast-radius` บอกว่าแก้แล้วอะไรพัง

Find what a change breaks somewhere else, before it ships. Listing the callers is not the job. The job is the breakage grep won't show you.

## Don't trust your own writeup

> **ไทย:** คำอธิบายที่ฟังดูดีไม่มีค่า — ต้องหาข้อเท็จจริง 1–2 ข้อที่ความปลอดภัยทั้งหมดขึ้นอยู่กับมัน แล้วพิสูจน์ด้วยการรัน

A writeup that sounds right reads as convincing whether or not it is true. Find the one or two facts the whole thing depends on and prove them by running code.

For each fact the change's safety depends on, get it as far down this list as is cheap, and say where it stopped.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test, in the scratchpad, that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out.
   > ไทย: อ่านการแก้ให้ครบ รวมถึงสิ่งที่ diff ไม่ได้บอกตรง ๆ
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
   > ไทย: หาข้อเท็จจริงข้อเดียวที่ทำให้การแก้นี้ปลอดภัย แล้วทุ่มเวลากับข้อนั้น
3. Look where grep stops. In this repo that means:
   - **The twins.** `shopapiv2` and `shopapi` copy `clinic/api`. `apsx`, `admin`, and `clinic` share code. A fix on one side leaves the other broken.
   - **The JSON an API returns.** Every frontend that reads the field: `clinic/ui_new`, `apsx/ui_new`, `admin/ui_new`, `linecrmapi/ui`, `payroll/frontend`, `envyz`. External clients read `shopapiv2` through API keys and the MCP tools in `searchtools/`.
   - **A database column.** Other services, report queries in `clinic/api_report`, and migrations read the same column. `DATE` columns scanned into `string` come back as RFC3339.
   - **Tenant scope.** A changed WHERE that loses `shop_id`, or a raw `OR` without brackets.
   - **Deploy order.** Old code still running on production while the new schema or the new API is live, and the reverse.
   - **Status codes.** The UI logs out only on 401. Business errors are HTTP 200 with `status:false`.
   - **Shared code.** A change in `shared/` reaches every Go service.
   - **Background jobs and caches.** Scheduler jobs in `admin/api` and `apsx/api`, Redis keys, the websocket server.
   > ไทย: ดูจุดที่ grep ไม่ถึง — ฝั่งคู่ของโค้ด · JSON ที่หน้าเว็บอ่าน · คอลัมน์ที่ service อื่นใช้ · ขอบเขต shop_id · ลำดับ deploy · รหัสสถานะ · โค้ดกลาง · งานเบื้องหลัง
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`. A search that finds nothing is still an answer. Never make up a caller.
   > ไทย: ประเมินแต่ละความเสี่ยงตามจริง — โอกาสเกิดและความเสียหาย · ห้ามแต่งผู้เรียกขึ้นมาเอง
5. Prove the one fact. Write a script in the scratchpad that runs the real code, run it, and paste what happened. It must not write to a database. Delete it when done.
   > ไทย: พิสูจน์ข้อเท็จจริงนั้นด้วยสคริปต์ชั่วคราว (ห้ามเขียน DB) แล้วแปะผลที่ได้

## What to hand back

> **ไทย:** สิ่งที่ต้องรายงาน

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which level you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Each names how it breaks, the `file:line`, how likely and how bad, and how to check.
- **Cleared.** What you checked and why it's fine.
- **Before deploy.** The cheapest check that catches the real bug, and the deploy order.

Write it through **unslop**, in Thai.
