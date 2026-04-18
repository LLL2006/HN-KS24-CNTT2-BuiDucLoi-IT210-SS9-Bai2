Lý do đoạn code if (guestName == null) không bao giờ được chạy tới là vì cơ chế kiểm duyệt tham số của Spring MVC xảy ra TRƯỚC khi vào thân hàm.

Khi khách hàng mới truy cập, trình duyệt không gửi kèm Cookie guest_name. Lúc này, Spring MVC kiểm tra thấy thiếu Cookie bắt buộc, nên lập tức ném ra ngoại lệ MissingRequestCookieException và trả về lỗi 400 Bad Request.