# C1. Việc đến hạn hôm nay — Phân tích lỗi của diff

Diff của agent:

```diff
+function dueToday(tasks, now) {
+  const today = now.toISOString().slice(0, 10);
+  return tasks.filter(t => t.due === today);
+}
```

## Từng dòng sai và hậu quả

1. **Dòng `+  const today = now.toISOString().slice(0, 10);`**
   Dòng này dùng `toISOString()` nên lấy ngày theo giờ **UTC** thay vì ngày theo **giờ máy** (không dùng hàm `todayLocal(now)` đã có sẵn trong mã nền). Hậu quả là khi ngày theo UTC lệch với ngày giờ máy — như lúc 00:00–06:59 ở Việt Nam (UTC+7), ví dụ `06:30 ngày 08/12` hay `00:00 ngày 01/01/2027`, hoặc buổi tối ở múi giờ âm như New York (UTC-5) — hàm lấy sai ngày sang hôm qua hoặc hôm sau nên trả về nhầm việc hoặc bỏ sót việc hôm nay (`T4, T6`, `T7`).

2. **Dòng `+  return tasks.filter(t => t.due === today);`**
   Dòng này thiếu điều kiện kiểm tra việc chưa hoàn thành (`!t.done`) theo đúng định nghĩa. Hậu quả là các việc đã xong (`done: true`) có hạn đúng bằng hôm nay vẫn bị đưa vào danh sách "Hôm nay cần xong", ví dụ lúc `09:00 ngày 07/12` bị thừa `T5` (ra `T2, T5` thay vì `T2`) và lúc `23:30 ngày 06/12` bị thừa `T3`.
