# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Trần Mạnh Hoa
Lớp: CNTT1

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Thẻ h2 "Câu hỏi thường gặp" | Giữ | Cùng cấp với "Đăng ký", nằm sau mục đó, trước hr | Script 35/35 đạt, có mục "Dàn ý của trang khớp với đề" |
| Ba thẻ h3 là 3 câu hỏi | Giữ | Mỗi câu hỏi là một mục con nằm dưới h2, không nhảy cấp | W3C: không lỗi, không cảnh báo. Elements: chỉ có h1, h2, h3 |
| Ba thẻ p trả lời | Giữ | Nội dung lấy từ trang có sẵn (hạn 20/12, cổ vũ không cần đăng ký, mưa thì lùi sang Chủ nhật tuần sau), AI không bịa thêm | Mình đọc lại và so với câu giới thiệu, bảng 2, ghi chú cuối trang: khớp |

## Câu lệnh đã gửi cho AI
```text
mình đang làm bài html môn IT104, cần thêm 1 mục "Câu hỏi thường gặp" vào trang giải chạy của mình. đặt sau mục Đăng ký, trước thẻ hr cuối trang. 3 câu hỏi thôi, mỗi câu là 1 tiêu đề h3 rồi 1 đoạn p trả lời, cả mục là h2. chỉ dùng html cơ bản thôi nha, không css, không js, không section hay details gì hết. thụt lề 2 dấu cách. câu trả lời lấy từ nội dung trang, đừng bịa thêm. chỉ gửi đoạn code của mục mới thôi.

đây là trang của mình:
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Giải chạy Một Vòng Sân Trường</title>
  </head>
  <body>
    <h1>Giải chạy Một Vòng Sân Trường</h1>
    <img src="images/ap-phich.png" alt="Áp phích giải chạy Một Vòng Sân Trường" width="320" height="192"/>
    <p>Giải chạy gây quỹ mua sách cho thư viện ký túc xá, do Liên chi đoàn khoa Công nghệ tổ chức. <strong>Hạn đăng ký: hết ngày 20 tháng 12.</strong></p>

    <h2>Thông tin chung</h2>
    <table>
      <tbody>
        <tr>
          <th>Ngày chạy</th>
          <td>Chủ nhật, ngày 27 tháng 12</td>
        </tr>
        <tr>
          <th>Giờ xuất phát</th>
          <td>6 giờ 30</td>
        </tr>
        <tr>
          <th>Nơi xuất phát</th>
          <td>Cổng sân vận động của trường</td>
        </tr>
      </tbody>
    </table>

    <h2>Cự ly và lệ phí</h2>
    <table>
      <thead>
        <tr>
          <th>Cự ly</th>
          <th>Hình thức</th>
          <th>Lệ phí</th>
          <th>Quà khi về đích</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>2 km</td>
          <td>Cá nhân</td>
          <td>20.000 đồng</td>
          <td rowspan="2">Vòng tay của giải</td>
        </tr>
        <tr>
          <td>5 km</td>
          <td>Cá nhân</td>
          <td>30.000 đồng</td>
        </tr>
        <tr>
          <td>Tiếp sức 4 km</td>
          <td>Đội bốn người</td>
          <td>80.000 đồng mỗi đội</td>
          <td>Cúp luân lưu cho đội về nhất</td>
        </tr>
        <tr>
          <td>Cổ vũ</td>
          <td colspan="3">Không thu phí, không cần đăng ký</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="4">Toàn bộ lệ phí dùng để mua sách cho thư viện ký túc xá.</td>
        </tr>
      </tfoot>
    </table>

    <h2>Chuẩn bị</h2>
    <h3>Cần mang theo</h3>
    <ul>
      <li>Giày chạy đã đi quen chân</li>
      <li>Bình nước cá nhân</li>
      <li>Thẻ sinh viên</li>
    </ul>

    <h3>Các bước đăng ký</h3>
    <ol>
      <li>Chọn cự ly trong bảng lệ phí.</li>
      <li>Điền phiếu đăng ký, ghi mã giải <b>MV26</b>.</li>
      <li>Nộp lệ phí cho lớp trưởng và nhận số báo danh.</li>
    </ol>

    <h2>Lời nhắn của ban tổ chức</h2>
    <p>Trưởng ban tổ chức viết trong thư mời:</p>
    <blockquote>
      <p>Chạy chậm cũng được, miễn là về tới đích cùng nhau.</p>
    </blockquote>

    <h2>Đăng ký</h2>
    <p><a href="https://example.com/mot-vong-san-truong/dang-ky" target="_blank" rel="noopener">Mở phiếu đăng ký</a></p>
    <p><a href="https://example.com/mot-vong-san-truong/so-do" target="_blank" rel="noopener">Xem sơ đồ đường chạy</a></p>

    <hr />
    <p>Trời mưa to, giải lùi sang Chủ nhật tuần kế tiếp.</p>
  </body>
</html>
```
