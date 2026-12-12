### Refactoring

> **ไทย:** จัดโครงสร้างโค้ดใหม่โดย **พฤติกรรมต้องเท่าเดิมทุกตัวอักษร** — ผลลัพธ์ API ชื่อ field และสิ่งที่หน้าเว็บเห็นห้ามเปลี่ยน

**You own the contract. The structure changes. The behavior does not.** If the cleanup reveals a missing feature or a real bug, split it out and report it. Do not fix it in the same change.

1. Pin the behavior first. Trace the code to learn the contract, then capture current behavior before any structure moves: saved responses for a fixed set of requests, or a scratch test. For an API change, `scripts/compare-builds/` compares the old build with the new one on real data, read-only. A successful build is not a pin.
   > ไทย: "ตรึง" พฤติกรรมปัจจุบันไว้ก่อน เช่น เก็บผลตอบของ request ชุดหนึ่ง หรือใช้ `scripts/compare-builds/` เทียบรุ่นเก่ากับรุ่นใหม่
2. Name the structure the code is missing (**Model the Domain**). Boring code stays when the shape is already clear and local. The reshape must delete branches or invalid states, not add indirection.
   > ไทย: บอกให้ได้ว่าโค้ดขาดโครงสร้างอะไร — ถ้าโค้ดธรรมดาอ่านชัดอยู่แล้วไม่ต้องแตะ
3. Name the target shape. If it crosses a function boundary, run **architect**. Code that every Go service uses the same way, and that is not tied to a service's models, moves to `shared/` instead of being copied.
   > ไทย: กำหนดรูปปลายทาง — ของที่ทุก service ใช้เหมือนกันให้ย้ายเข้า `shared/`
4. Subtract before you add. Delete dead code and collapse one-caller wrappers before introducing the new shape. Before deleting anything, grep every service and frontend for callers. A speculative cleanup gets reverted.
   > ไทย: ลบก่อนเพิ่ม — ก่อนลบต้องค้นผู้เรียกในทุก service และทุกหน้าเว็บ
5. Move in small steps, each keeping the pin unchanged. Spot-check every rename against the actual files, including strings, SQL, and the wiki. Make the same move in `shopapiv2` and other duplicates.
   > ไทย: ย้ายทีละขั้นเล็ก ๆ ทุกขั้นผลต้องตรงกับที่ตรึงไว้ · แก้ฝั่งคู่ให้ครบ
6. Prove behavior is unchanged on the real thing (**Prove It Works**): diff old output against new output.
   > ไทย: พิสูจน์ว่าผลเท่าเดิมด้วยการ diff ผลเก่ากับผลใหม่
7. Confirm the change is worth keeping. The measure is reduced reader load. If the diff does not lower it somewhere, revert.
   > ไทย: ถ้าอ่านง่ายขึ้นไม่จริง ให้ย้อนกลับ
8. Run **Finish** in `SKILL.md`. `python3 -I scripts/shared-code/check.py check` must pass.

**Reply:** the structure that changed, the pin, the equivalence proof, what went in and what got reverted. No new behavior.
