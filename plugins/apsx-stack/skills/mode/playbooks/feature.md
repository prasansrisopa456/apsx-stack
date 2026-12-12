### Feature

> **ไทย:** เพิ่มหรือเปลี่ยนพฤติกรรมของระบบ — ออกแบบรูปข้อมูลก่อน แล้วทำเป็นก้อนเล็กที่ตรวจได้ทีละก้อน

**You own the design. Plan, review, verify.**

1. Read the wiki pages for the endpoints, tables, and flow the feature touches, then trace the code. For UI work, read the relevant part of `Clinic-APP/_meta/ui-style-guide.md` by grep, not whole.
   > ไทย: อ่าน wiki และไล่โค้ดส่วนที่เกี่ยวข้อง · งานหน้าตาให้ค้นเฉพาะส่วนที่ใช้ใน ui-style-guide
2. Run **architect** for the shape: the data, the endpoint contract, the tables, the layers that change.
   > ไทย: ใช้ skill `architect` กำหนดรูปข้อมูล สัญญาของ endpoint และตารางก่อนเขียนโค้ด
3. Write the work order as todo items:
   - **Schema first.** A new table, column, or index goes through `playbooks/db-migration.md`. A new WHERE column needs an index check.
   - **Backend.** Routes, controllers, models. Queries follow `Clinic-APP/_meta/query-guidelines.md`: `shop_id` from the JWT, `?` placeholders, a `LIMIT` on every list.
   - **Twins.** The same change in `shopapiv2` and `openapi.json`, if the service has a twin.
   - **Web UI.** Check `status` in every response (business errors return HTTP 200 with `status:false`). Text goes through `t(key, 'default')` with keys in both language files.
   > ไทย: เรียงงาน — schema → backend → ฝั่งคู่ (shopapiv2) → หน้าเว็บ
4. Build each item and check it before the next (**Sequence Verifiable Units**). Delegate with a specific scope when items are independent: file paths, the named data shape, the success check.
   > ไทย: ทำทีละก้อน ตรวจผ่านแล้วค่อยไปก้อนถัดไป
5. Verify on the real thing: call the endpoint, read the rows, open the page. "Inconclusive" is not a pass. Say so.
   > ไทย: ยืนยันกับของจริง — เรียก endpoint ดูข้อมูลใน DB เปิดหน้าเว็บ
6. If the design is contested or touches money, permissions, or patient data, run **interrogate** before you finish.
   > ไทย: งานที่แตะเงิน สิทธิ์ หรือข้อมูลผู้ป่วย ให้ใช้ `interrogate` หาจุดพังก่อนปิดงาน
7. Run **Finish** in `SKILL.md`.

**Reply:** what you built, what you chose and why, open decisions, and the deploy order. Use a table for design alternatives.
