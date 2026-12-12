### Bug fix

> **ไทย:** แก้บั๊กแบบวิทยาศาสตร์ — ทุกบรรทัดที่แก้ต้องมีหลักฐานจากการรันจริง โค้ดที่ใส่เพราะ "น่าจะช่วย" ไม่ผ่าน

**You own this task. Plan, review, verify.** Every changed line traces to runtime evidence. A guard that "might help" is a hypothesis, not a fix. When evidence refutes a hypothesis, revert what it motivated. The smallest change the evidence justifies goes in, nothing more.

1. Read the wiki page for the endpoint or table, and grep `Clinic-APP/_meta/` for an earlier note on the same symptom.
   > ไทย: อ่าน wiki ของ endpoint/ตารางนั้น และค้นบันทึกงานเก่าที่เคยเจออาการเดียวกัน
2. Reproduce it yourself. Use the narrowest thing that shows the fault: a scratch script that calls the function, a request against a local run, or a read-only comparison on real data with `scripts/compare-builds/` (read `run-readonly.sh` first, it checks the database grants). Confirm the local run does not point at the production database. Ask the user to reproduce only when you cannot reach the target, and say why.
   > ไทย: ทำให้บั๊กเกิดซ้ำเองก่อน — สคริปต์ชั่วคราว, รันในเครื่อง หรือเทียบผลบนข้อมูลจริงแบบอ่านอย่างเดียว · ต้องแน่ใจว่าไม่ได้ชี้ DB production
3. Binary-search the cause. List the candidate causes, then rule them out until one survives. Use the **why** skill for regression history. When state is unclear, add logging and read it as the code runs. Do not guess. Confirm the surviving mechanism with a run before planning the fix.
   > ไทย: ไล่ตัดสาเหตุที่เป็นไปได้ทีละครึ่งจนเหลือข้อเดียว — ไม่เดา ถ้าไม่ชัดให้ใส่ log แล้วอ่านค่าจริง
4. Plan the fix. If it crosses a function boundary, run **architect** first. Check that the fix keeps the API result and field names the UI expects. Find every place with the same fault, including the twin in `shopapiv2`.
   > ไทย: วางแผนแก้ — ผลลัพธ์และชื่อ field ต้องเท่าเดิม และหาทุกที่ที่มีข้อผิดพลาดแบบเดียวกัน รวมถึงฝั่ง `shopapiv2`
5. Make the fix, or delegate it with a specific scope.
6. Verify the same way you reproduced. The original repro now passes. "Inconclusive" or a different surface is not a pass. Say so. If the bug has a cheap test path, follow the **tdd** skill, with the test in the scratchpad.
   > ไทย: ยืนยันด้วยวิธีเดียวกับตอนทำให้เกิดซ้ำ — ก่อนแก้พัง หลังแก้ผ่าน · ผลไม่ชัดเจนไม่นับว่าผ่าน
7. Run **Finish** in `SKILL.md`.

**Reply:** what was broken, the root cause, the fix, how you verified. Paste the failing-then-passing output.
