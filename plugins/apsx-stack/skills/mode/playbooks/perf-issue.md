### Perf issue

> **ไทย:** แก้เรื่องช้า — ต้องวัดก่อนเสมอ ห้ามอ่านโค้ดแล้วเดาแทนการวัด ทุกการแก้ผูกกับตัวเลขก่อนและหลัง

**You own the measurement story. Plan, review, verify the numbers.** Tie every fix to a measurement.

1. Capture a baseline. Read each script's header before running it:
   - Slow endpoints from the nginx log: `scripts/api-slow-endpoints.sh`
   - Queries that load the database most: `scripts/db-top-queries.sh`
   - One query: `EXPLAIN` it. Reads against production go through `scripts/db-prod-sql.sh` without `--write`.
   - Earlier findings: `Clinic-APP/_meta/report-service-perf.md` and the `server-log-review` notes.

   Vet the baseline, and each later number, with the **benchmark-checklist** skill.
   > ไทย: เก็บตัวเลขตั้งต้นด้วยสคริปต์ของ repo (อ่านหัวไฟล์ก่อนรัน) · อ่าน production ได้ แต่ห้ามใช้ `--write`
2. Trace the code to ground hypotheses. Check it against the Performance rules in CLAUDE.md section 2: a function wrapped around a WHERE column, `LIKE '%x%'`, a query in a loop, a correlated subquery in a list, a missing `LIMIT`, a missing index. Then try these in order, cheapest first, and stop when one meets the target:
   1. Don't do it. Stop work whose result nothing uses.
   2. Do it, but don't do it again.
   3. Do it less.
   4. Do it later.
   5. Do it when they're not looking.
   6. Do it concurrently.
   7. Do it cheaper.
   > ไทย: ไล่โค้ดเทียบกับกฎ Performance ใน CLAUDE.md แล้วลองวิธีแก้จากถูกสุดไปแพงสุด
3. Plan the fix from the measurement. A new index goes through `playbooks/db-migration.md`. The result set must stay identical: same rows, same order, same fields.
   > ไทย: วางแผนจากตัวเลข — index ใหม่ต้องผ่าน playbook `db-migration` · ผลลัพธ์ต้องเท่าเดิม
4. Make the fix, then measure again the same way. Verify each attempt before the next.
5. Compare results old against new with `scripts/compare-builds/` when the change touches a query. "Inconclusive" is not a pass. Say so.
   > ไทย: เทียบผลรุ่นเก่ากับรุ่นใหม่บนข้อมูลจริง — ทั้งความเร็วและความถูกต้อง
6. Run **Finish** in `SKILL.md`. Put the numbers in the wiki work note.

**Reply:** the baseline number, the number after the fix, the difference, and how each was measured.
