git log --oneline
git status
git restore src/tasks.js test/filters.test.js
git restore -p src/app.js
git add .
git commit -m "In thời điểm cập nhật"  
git log --oneline
fc6af50 (HEAD -> main) In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
git status --short
npm test

> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.6832ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.3481ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (2.3076ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.4586ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 169.7682


không dùng git restore . vì thế sẽ quay lại toàn bộ code, bao gồm cả code của Nam. Vì vậy nên phải dùng git restore từng file riêng để sửa lại code agent và commit code của nam riêng