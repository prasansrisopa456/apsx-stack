### DB migration

> **ไทย:** ใช้เมื่อเพิ่มหรือแก้ schema และเขียนไฟล์ migration
> ผู้ช่วยเขียนไฟล์และตรวจให้เท่านั้น **ไม่รันบน production** เว้นแต่ผู้ใช้สั่งในข้อความนั้นเอง

**You write and check the migration file. The user runs it on production.**

1. Find the current schema. The source of truth is `clinic/api/db-main/clinic_main_x.sql` plus `clinic/api/db-migrations/*.sql` in number order. Never use the `db/` folder. Read the table's wiki page under `Clinic-APP/databases/tables/`, and grep `Clinic-APP/databases/db-migrations.md` for the table name. Do not read that file whole.
   > ไทย: หา schema ปัจจุบันจากไฟล์ตัวจริง + migration ตามลำดับเลข — ห้ามใช้โฟลเดอร์ `db/` (รุ่นเก่า)
2. Pick the folder and the name. Each service has its own: `clinic/api/db-migrations/`, `apsx/api/db-migrations/`, `admin/api/migrations/`, `payroll/api/db-migrations/`, `envyz/api/migrations/`. List the folder and follow the numbering and naming of its newest files.
   > ไทย: เลือกโฟลเดอร์ของ service นั้น แล้วตั้งชื่อตามแบบไฟล์ล่าสุดในโฟลเดอร์
3. Write the file to these rules (CLAUDE.md section 2):
   - **Rerunnable.** Running it twice gives the same end state and no error.
   - **No hardcoded ids** for `menus`, `packages`, `roles`, and similar tables. Look them up by name or link. Auto-increment ids differ between dev and production.
   - **DDL** states `ALGORITHM=INSTANT` or `INPLACE`, and `LOCK=NONE`.
   - **Large UPDATEs** run in batches by primary key. No long transaction.
   - A comment at the top in Thai: what it does, why, the date, and how to check the result.
   > ไทย: กติกา — รันซ้ำได้ · ไม่ hardcode id · DDL ระบุ ALGORITHM/LOCK · UPDATE ก้อนใหญ่ทำทีละ batch · มีคำอธิบายไทยที่หัวไฟล์
4. `EXPLAIN` every statement, including the SELECTs that check the result. Use a local or dev database. If you have none, say the statements are unverified and give the user the EXPLAIN commands to run.
   > ไทย: EXPLAIN ทุกคำสั่ง — ถ้าไม่มี DB ให้ลอง ต้องบอกตรง ๆ ว่ายังไม่ได้ตรวจ
5. Decide the order against the code. Normal order is migration first, then deploy. When the code now on production uses something the migration removes, deploy first. Write the order in the work note.
   > ไทย: กำหนดลำดับ — ปกติ migration ก่อน deploy · ยกเว้นโค้ดเก่ายังใช้ของที่จะถูกลบ
6. Update the wiki: add the migration to `Clinic-APP/databases/db-migrations.md`, update each affected table page, and put the date line at the bottom.
   > ไทย: อัปเดต wiki — รายการ migration และหน้าตารางที่กระทบ
7. Stop. Do not run it on production. Run **Finish** in `SKILL.md` for any code that changed with it.

**Reply:** the file path, what it changes, the EXPLAIN results or that they are missing, the run order, and the exact command the user would run.
