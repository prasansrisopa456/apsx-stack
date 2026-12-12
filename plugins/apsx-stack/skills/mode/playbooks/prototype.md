### Prototype

> **ไทย:** ทำของทิ้งเพื่อ "ตัดสินใจ" ให้ถูกและเร็ว — โค้ดต้นแบบไม่ต้องสวย ไม่เข้า repo · ของจริงไปทำต่อด้วย playbook `feature`

**You own the design decision, not the code. The prototype is a throwaway instrument.** This is the one playbook where speed beats polish. Code quality does not matter. The rigor is in picking the right design cheaply.

1. Scope the decision the prototype exists to make: which layout, which interaction, which query shape, which approach. No decision means no prototype. Route to `feature`.
   > ไทย: บอกให้ชัดว่าต้นแบบนี้ทำเพื่อตัดสินใจเรื่องอะไร — ไม่มีเรื่องให้ตัดสินใจก็ไม่ต้องทำ
2. Build it in the session scratchpad, never in the repo. For a visual decision, plain HTML/CSS/JS or the lightest thing that renders the idea. For a behavior or timing decision, the smallest script that exercises the question. No tests, no abstractions. Use made-up data, never real customer or patient data.
   > ไทย: สร้างใน scratchpad ไม่ใช่ใน repo · ใช้ข้อมูลสมมติ ห้ามใช้ข้อมูลลูกค้าหรือผู้ป่วยจริง
3. When comparing alternatives, build 2 or 3 and label each one.
   > ไทย: ถ้าเปรียบเทียบ ให้ทำ 2–3 แบบ ติดป้ายชื่อแต่ละแบบ
4. Observe the thing you are deciding: open each variant, print the output, log the timing. The observation is the test here.
   > ไทย: ดูผลจริงของแต่ละแบบ — การสังเกตคือการทดสอบของขั้นนี้
5. Present the alternatives, the tradeoffs, and a recommendation. Hand the chosen direction to `feature` for the real build.

**Reply:** the variants, the evidence, the tradeoffs, your recommendation, and the full scratch path. Say plainly that the prototype is throwaway.
