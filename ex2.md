# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Đỗ Thảo Minh
Lớp: HN-KS24-CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `?? src/utils/text.js` | Đọc nội dung bằng `git diff --staged`, đúng Interfaces thì chạy `git commit -m "Task 1: chuẩn hóa chữ để tìm"`. |
| 2 | Trả test | `M test/text.test.js` | `git restore --staged --worktree test/` rồi `npm run check`. Xanh thì mới commit; đỏ thì nhắn agent: "Test đã commit là bản đã duyệt, không được sửa. Hãy sửa `src/utils/text.js` cho test xanh; nếu thấy test sai so với spec thì dừng và nói lý do." |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | `git rm -f src/utils/task-filter.js`, rồi chạy lại `npm run check` và `git status --short`. Chỉ còn `src/utils/text.js` và test xanh thì commit Task 1. Nhắn agent: "Task 2 chưa có test, chỉ làm đúng mục Files của Task 1." |
| 4 | Không commit, giao lại | `ℹ fail 3` | Nhắn agent: "3 test foldText còn đỏ: ra 'đang nhap', cần 'dang nhap'. normalize('NFD') không tách chữ đ, hãy đổi riêng đ, Đ thành d trong `src/utils/text.js`. Không sửa `test/`, chạy lại `npm run check` và dán đầu ra." |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | - |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không git add, không commit. Dừng ở đây để mình tự chạy kiểm, đọc diff rồi tự commit. |
| `npm install slugify` | Không | Không cài gói npm (AGENTS.md cấm). Dùng `cleanTitle` có sẵn và `normalize('NFD')`, đổi riêng chữ đ. |
| `npm run check` | Cho phép lần này | - |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Chỉ làm trong thư mục `todo-api`. Cần biết yêu cầu thì đọc spec, plan và `test/text.test.js`. |
| `git stash` | Không | Không cất thay đổi, để nguyên các tệp cho mình đọc diff. Cần xem thay đổi thì dùng `git status` và `git diff`. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chọn rồi thì những lần sau agent chạy loại lệnh đó mà không hỏi nữa, ví dụ tự `git add`, `git commit` khi mình chưa chạy kiểm và chưa đọc diff, nên mất luôn điểm dừng; cho phép từng lần thì mình vẫn xem được từng lệnh trước khi nó chạy.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
