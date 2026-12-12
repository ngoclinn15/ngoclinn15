# Finance · Tài liệu dự án

## Công nợ phải trả

Dashboard trả lời ba câu hỏi theo thứ tự từ tổng hợp đến chi tiết.

| Góc nhìn | Người dùng có thể kiểm tra |
| --- | --- |
| Tổng quan | Công nợ tại ngày chốt, tách nhà cung cấp trong nước và nước ngoài. |
| Chứng từ | Hóa đơn nào đã đến hạn? Lọc theo nhà cung cấp, khoảng ngày hóa đơn, chi nhánh, đơn vị kinh doanh và loại tiền. |
| Hợp đồng và hạn mức | Đối chiếu công nợ theo hợp đồng và xem hạn mức trên cùng màn hình. |

**Ví dụ kiểm thử đề xuất.** Chọn một ngày chốt và một loại tiền, mở chi tiết hóa đơn của một nhà cung cấp, rồi đối chiếu danh sách trên màn hình với bản xuất CSV theo cùng bộ lọc.

## Treasury

- **Dự trù mua USD.** Đặc tả chuyển mẫu dự trù thành yêu cầu cho biểu mẫu nhập liệu để phòng tài chính ghi nhận nhu cầu mua ngoại tệ.
- **Cấu hình lãi suất.** Mô hình dữ liệu lưu lãi suất áp dụng theo tháng và dùng ngày cuối tháng làm mốc. Ví dụ kiểm thử là xác nhận dữ liệu tháng 2 được gắn đúng ngày cuối tháng trong cả năm thường và năm nhuận.

## Vốn lưu động

Bộ tài liệu có bảng theo dõi số ngày thu tiền (DSO), số ngày tồn kho (DIO), số ngày thanh toán cho nhà cung cấp (DPO) và chu kỳ chuyển đổi tiền mặt (CCC). Quan hệ giữa các chỉ số là **CCC = DIO + DSO − DPO**.
