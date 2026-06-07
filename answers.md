# KẾT QUẢ PHIẾU BÀI TẬP 04

## PHẦN A — KIỂM TRA ĐỌC HIỂU

### Câu A1 — 5 Loại Positioning

| Position | Vẫn chiếm chỗ trong flow? | Tham chiếu vị trí | Cuộn theo trang? | Use case |
|----------|---------------------------|-------------------|------------------|----------|
| `static` | Có | Theo luồng mặc định (normal flow) của HTML | Có | Mặc định cho mọi phần tử |
| `relative`| Có | Vị trí gốc của chính nó | Có | Tinh chỉnh vị trí nhỏ, làm mốc cho absolute |
| `absolute`| Không | Tổ tiên gần nhất có position (khác static) | Có | Badge, Tooltip, Popup, Modal |
| `fixed`  | Không | Viewport (Cửa sổ trình duyệt) | Không | Header cố định, Nút back-to-top |
| `sticky` | Có | Viewport (khi cuộn đến ngưỡng cài đặt) | Có / Không (Dính lại) | Sidebar dính, Header của bảng |

**Câu hỏi thêm:** - `absolute` tham chiếu `body` (hoặc document) khi nó không có bất kỳ phần tử cha/tổ tiên nào được thiết lập thuộc tính `position` (như `relative`, `absolute`, `fixed`, hoặc `sticky`).
- Nếu có, nó sẽ tham chiếu parent. Khái niệm "nearest positioned ancestor" nghĩa là trình duyệt sẽ dò ngược lên cây DOM từ phần tử hiện tại, phần tử cha/ông nào đầu tiên có `position` khác `static` thì nó sẽ lấy đó làm gốc tọa độ.

### Câu A2 — Flexbox vs Grid (Dự đoán)

1. **Trường hợp 1:** 1 hàng ngang, 4 cột bằng nhau hoàn toàn (chia đều không gian).
2. **Trường hợp 2:** 3 hàng, 2 cột. Mỗi hàng chứa 2 items (do width 45% + margin 5% = 50%), các item dư sẽ rớt xuống hàng dưới.
3. **Trường hợp 3:** 1 hàng ngang, 3 items cách xa nhau hết mức có thể (trái, giữa, phải) và được căn giữa theo chiều dọc.
4. **Trường hợp 4:** 1 hàng ngang, 3 cột. Cột trái 200px, cột giữa chiếm toàn bộ khoảng trống còn lại, cột phải 200px.
5. **Trường hợp 5:** 3 cột bằng nhau. Sẽ có 3 hàng (hàng 1 có 3 items, hàng 2 có 3 items, hàng 3 có 1 item nằm ở cột đầu tiên bên trái).

---

## PHẦN C — SUY LUẬN

### Câu C1 — Flexbox vs Grid: Khi nào dùng gì?

1. **Navigation bar ngang:** Dùng **Flexbox**. Vì đây là layout 1 chiều (1D) theo chiều ngang, cần phân phối khoảng cách và căn giữa dọc dễ dàng.
2. **Lưới ảnh Instagram:** Dùng **Grid**. Đây là layout 2 chiều (2D), cần các ô vuông vức và quản lý hàng/cột nghiêm ngặt, tự động lấp đầy.
3. **Layout blog (main + sidebar):** Dùng **Grid**. Phù hợp để thiết lập cấu trúc tổng thể (macro-layout) của trang web một cách nhanh chóng và chính xác.
4. **Footer với 4 cột:** **Grid** là tốt nhất. Giúp chia 4 cột bằng nhau và duy trì chiều rộng cột độc lập với nội dung bên trong. (Flexbox cũng làm được nhưng Grid tường minh hơn).
5. **Card sản phẩm:** Dùng **Flexbox** (với `flex-direction: column`). Giúp quản lý cấu trúc 1 chiều dọc, và kết hợp `margin-top: auto` để đẩy nút "Mua" xuống đáy card cực kỳ tiện lợi.

### Câu C2 — Debug Flexbox

**Lỗi 1: Cards không đều chiều cao — nút "Mua" bị nhảy**
- *Nguyên nhân:* Mặc định flex item có `align-items: stretch` nên các card cao bằng nhau, nhưng nội dung bên trong card chưa dùng flex nên không đẩy nút xuống được.
- *Cách sửa:*
  .card { 
      width: 30%; margin: 1.5%; 
      display: flex; flex-direction: column; 
  }
  .card .btn { padding: 10px; margin-top: auto; }

**Lỗi 2: Item vẫn dính góc trái trên (100vh)**
- *Nguyên nhân:* Container có `display: flex` nhưng chưa khai báo cách căn chỉnh ngang và dọc.
- *Cách sửa:*
  .hero { height: 100vh; display: flex; justify-content: center; align-items: center; }

**Lỗi 3: Sidebar bị co lại khi content dài**
- *Nguyên nhân:* Mặc định của flexbox là `flex-shrink: 1`, cho phép các phần tử tự động co lại để vừa với container.
- *Cách sửa:*
  .sidebar { width: 250px; flex-shrink: 0; }