---
name: yt-truyen-vn
description: Phát triển và sản xuất truyện hoạt hình Việt Nam cho YouTube, từ ý tưởng, kịch bản dài, chia cảnh, dựng thử đến chuẩn bị tiêu đề và ảnh thu nhỏ.
---

# Truyện hoạt hình Việt Nam cho YouTube

Dùng skill này khi xây dựng kênh hoặc tập phim hoạt hình về đời sống người Việt. Bắt đầu bằng việc đọc README.md và SKILL.md ở gốc repo; cặp tin/mau_cho-noi.json và tin/mau_cho-noi.js là mẫu kỹ thuật. Giữ giấy phép và ghi công của bộ dựng.

## Quy trình

1. Xác định khán giả, thời lượng, bối cảnh, nhân vật, giọng kể và nội dung người dùng đã có. Nếu thiếu những chi tiết không ngăn công việc, nêu giả định và tiếp tục.
2. Xây dựng câu chuyện có nhân vật, mục tiêu, trở ngại, diễn biến và kết thúc; ưu tiên sinh hoạt Việt Nam cụ thể, hài ấm áp, tránh định kiến. Với tập khoảng 10 phút, viết kịch bản đầy đủ, chia cảnh, lời thoại và hành động; ước lượng thời gian từng cảnh, sau đó xác nhận bằng giọng thu và bản dựng. Không coi số chữ hoặc thời lượng dự kiến là phép đo thực tế.
3. Khi plugin youtube-agent có sẵn, sử dụng skill phù hợp: `youtube-agent:yt-script` để phát triển kịch bản, `youtube-agent:yt-retention` để rà nhịp kể, `youtube-agent:yt-package` cho tiêu đề và hình thu nhỏ, `youtube-agent:yt-seo` cho metadata. Tuân theo hướng dẫn và dùng công cụ của từng skill khi thực sự có thể truy cập. Nếu không có plugin hoặc công cụ, thực hiện thủ công và ghi rõ; không báo đã chạy chấm điểm hay có dữ liệu phân tích khi chưa có.
4. Chia tác phẩm thành các phân đoạn vừa sức dựng. Với mỗi phân đoạn, tạo cặp JSON/JS theo mẫu, bảo đảm số hàm diễn xuất tương ứng với số cảnh `vui`, các mốc lời có thật và nhân vật nhất quán. Đọc SKILL.md gốc để biết tọa độ, nhân vật, âm thanh và cách soát mốc. Viết nội dung gốc; chỉ dùng giọng có quyền sử dụng.
5. Dùng giọng giả và ảnh xem trước để kiểm tra bố cục. Thu, chọn giọng và dựng theo README.md; nghe và xem toàn bộ từng đoạn, sau đó ghép các đoạn theo thứ tự và kiểm tra âm thanh, phụ đề, thời lượng và điểm nối. Bộ dựng gốc thiết kế cho 1080x1920, 30 fps và clip ngắn; không mặc định đã hỗ trợ video ngang hoặc toàn bộ tập 10 phút trong một lần dựng.
6. Chuẩn bị tiêu đề, mô tả, ý tưởng ảnh thu nhỏ và chương dựa trên nội dung thật. Chỉ đưa mốc thời gian sau khi đã đo bản dựng cuối. Không tự tạo số liệu kênh, nguồn hay kết quả phân tích. Việc đăng tải cần chỉ dẫn rõ ràng của người dùng và công cụ có quyền phù hợp.

## Đầu ra

Giao kịch bản và các tệp dựng đã tạo, nêu phiên bản, những gì đã kiểm tra và phần nào còn phải làm. Nếu chưa tạo được video hoàn chỉnh, không mô tả bản thảo là video đã hoàn thành.
