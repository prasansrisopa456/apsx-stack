### Multi-phase plan

> **ไทย:** งานใหญ่หลายขั้น — ผลงานคือ "แผน" ที่เป็นรายการติ๊กได้ ยังไม่ลงมือทำจนกว่าผู้ใช้สั่ง ·
> แผนแบ่งเป็น "เฟส" ที่แต่ละเฟส commit และ deploy แยกได้

**You own the plan, not the code.** The plan is the deliverable. Do not implement.

1. When the change is one or two files with an obvious approach, skip the plan. Say so and stop.
   > ไทย: งานเล็กไม่ต้องมีแผน บอกผู้ใช้แล้วจบ
2. Settle open questions by prototype first, per `playbooks/prototype.md`. Ask the user only about a product or preference call that no run can settle.
   > ไทย: คำถามที่ลองรันแล้วตอบได้ ให้ลองเอง — ถามผู้ใช้เฉพาะเรื่องที่เป็นการตัดสินใจทางธุรกิจ
3. Write the plan as a wiki note at `Clinic-APP/_meta/<topic>-plan-<YYYY-MM-DD>.md`. Open with what changes, the phases in order, and which phase waits for which. Then one section per phase. One phase is one change that works on production by itself. Each section has checkboxes for:
   - what it depends on
   - the files it edits, twins included
   - the migration, if any, and whether it runs before or after the deploy
   - the services to deploy and their order
   - how to verify it, with a concrete scenario and what counts as a pass
   - how to roll it back
   > ไทย: เขียนแผนเป็นบันทึกใน wiki — แต่ละเฟสต้องใช้งานได้เองบน production และมีวิธีตรวจกับวิธีถอยกลับ
4. Keep every intermediate state compatible. Services deploy one at a time, so old code and new code run side by side between phases.
   > ไทย: ทุกสถานะกลางต้องเข้ากันได้ เพราะ deploy ทีละ service โค้ดเก่ากับใหม่จะรันพร้อมกันช่วงหนึ่ง
5. Hand back the plan path and stop. Execution starts when the user says go.

**Reply:** the plan path, the phases with their dependencies, the decisions that wait for the user, and what stays unproven.
