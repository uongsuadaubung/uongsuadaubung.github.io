---
title: "Tạm biệt Gistwarden, mình quay lại với Bitwarden"
date: "2026-12-02"
tags: ["Chuyện nghề & Chia sẻ", "Tool & Projects"]
description: "Sau vài tháng phát triển Gistwarden, mình quyết định quay lại dùng Bitwarden self-hosted cùng NodeWarden trên Cloudflare Workers: bớt phải chạy đua làm bản sao, vẫn chủ động nơi lưu dữ liệu."
published: true
---

Vài tháng trước, mình viết bài giới thiệu **Gistwarden** — trình quản lý mật khẩu cá nhân do mình tự làm, có mã hóa phía client, lưu két sắt offline hoặc đồng bộ qua GitHub Gist. Lúc bắt đầu dự án, trong đầu mình có một mục tiêu khá rõ: làm ra một phiên bản giống Bitwarden nhất có thể, nhưng hợp với cách mình muốn lưu dữ liệu.

Nghe thì có vẻ là một bài tập kỹ thuật thú vị. Và đúng là mình học được rất nhiều thứ trong lúc làm. Nhưng sau một thời gian, mình nhận ra mục tiêu “giống Bitwarden nhất có thể” cũng là thứ khiến mình mệt nhất.

## 1. Càng làm, càng bị cuốn vào chuyện so sánh

Bitwarden không chỉ là một cái giao diện quản lý mật khẩu. Đằng sau nó là cả một hệ sinh thái: ứng dụng trên nhiều nền tảng, extension trình duyệt, đồng bộ, autofill, nhập xuất dữ liệu, các luồng xác thực và đủ thứ góc cạnh chỉ lòi ra khi mình dùng hằng ngày.

Mình cứ nhìn Bitwarden có tính năng gì rồi tự hỏi Gistwarden đã có chưa, hoạt động có giống không, còn thiếu tình huống nào. Mỗi lần Bitwarden cập nhật hay mình phát hiện ra thêm một chi tiết nhỏ, danh sách việc cần làm lại dài thêm một đoạn. Thay vì tập trung làm một công cụ theo nhu cầu của mình, mình vô tình biến nó thành cuộc đua đuổi theo một sản phẩm đã trưởng thành hơn rất nhiều.

Chuyện đó vốn không cân sức. Bitwarden là dự án mã nguồn mở được phát triển bởi một công ty và có cộng đồng đóng góp tích cực. Còn Gistwarden là dự án cá nhân, thời gian và sức lực của mình có hạn. Muốn theo kịp một hệ sinh thái như vậy thì gần như phải xem việc làm password manager là công việc chính mất rồi.

Mình vẫn tự hào vì đã làm ra Gistwarden và những gì học được từ nó. Chỉ là mình không muốn dành thêm thời gian để liên tục so sánh rồi cố làm cho giống một sản phẩm đã có sẵn.

## 2. Quay lại Bitwarden, nhưng tự quản lý máy chủ

Giải pháp mình chọn là quay lại dùng ứng dụng Bitwarden chính thức, nhưng kết nối nó tới một máy chủ tự host. Như vậy, mình vẫn được dùng các client quen thuộc của Bitwarden, còn dữ liệu đồng bộ được lưu ở hạ tầng mình tự triển khai và quản lý.

Phần backend mình chọn là [NodeWarden](https://github.com/shuaiplus/nodewarden). Đây là một máy chủ tương thích với API của Bitwarden, được thiết kế để chạy trên **Cloudflare Workers**. Mình có thể triển khai bản fork của dự án vào tài khoản Cloudflare của mình, rồi trỏ app Bitwarden trên máy tính, điện thoại và trình duyệt về địa chỉ máy chủ đó.

NodeWarden không phải bản sao đầy đủ của máy chủ Bitwarden chính thức. Nó tập trung vào việc cung cấp các API cần thiết để client Bitwarden đăng nhập, đồng bộ vault và làm việc với dữ liệu. Dự án cũng có Web Vault riêng, hỗ trợ nhập/xuất dữ liệu, tệp đính kèm, Send và công cụ sao lưu. Một số tính năng dành cho tổ chức như collections, phân quyền tổ chức, SSO hay SCIM hiện không nằm trong phạm vi hỗ trợ; với nhu cầu cá nhân của mình thì những thứ đó không phải điều kiện bắt buộc. [Tài liệu NodeWarden](https://nodewarden.app/guide/overview)

Ở lớp hạ tầng, Worker nhận request và chạy API; **D1** lưu dữ liệu có cấu trúc như tài khoản và vault; **R2** (hoặc tùy chọn KV) lưu tệp đính kèm và file gửi qua Send; **Durable Objects** hỗ trợ các tác vụ như thông báo đồng bộ thời gian thực. Nói nôm na, NodeWarden lo phần “máy chủ Bitwarden”, còn Cloudflare cung cấp các mảnh hạ tầng để nó chạy mà mình không phải thuê và chăm một VPS riêng. [Chi tiết triển khai trên Cloudflare](https://nodewarden.app/guide/deployment/cloudflare)

## 3. Vẫn tự chủ, nhưng không phải tự làm mọi thứ

Điều mình muốn ngay từ đầu là biết dữ liệu đang được lưu ở đâu và có quyền kiểm soát nơi lưu đó. Với cách triển khai này, mã nguồn NodeWarden nằm trong repository mình fork, Worker và các tài nguyên lưu trữ nằm trong tài khoản Cloudflare của mình. Mình chủ động cấu hình, cập nhật, sao lưu và chọn nơi dữ liệu được lưu.

Đây không có nghĩa là Cloudflare biến mất khỏi bức tranh — Worker vẫn chạy trên hạ tầng của họ. Nhưng cách này cho mình một ranh giới quản lý rõ ràng hơn: mình không giao vault cho một dịch vụ password manager của bên thứ ba quản lý hộ, và mình biết mình cần sao lưu những gì, ở đâu. Dù dùng giải pháp nào, mình vẫn cần giữ bản sao lưu và kiểm tra khả năng khôi phục định kỳ.

Điểm mình thích nhất là giờ có thể dựa vào hai nguồn công sức khác nhau: Bitwarden tiếp tục phát triển các ứng dụng client và hệ sinh thái của họ; NodeWarden được duy trì riêng cho nhu cầu backend chạy trên Cloudflare. Còn mình tập trung cấu hình, cập nhật và sử dụng, thay vì tự xây lại từng màn hình và từng luồng đồng bộ.

## 4. Gistwarden vẫn là một chặng đường đáng nhớ

Mình không xem Gistwarden là một dự án thất bại. Nó giúp mình hiểu rõ hơn về mã hóa phía client, đồng bộ dữ liệu, extension trình duyệt và những chi tiết khó thấy khi chỉ đứng ở phía người dùng. Quan trọng hơn, dự án giúp mình nhận ra có những thứ làm được không đồng nghĩa với việc mình cần tiếp tục tự làm tất cả.

Thế nên mình chọn khép lại chặng phát triển Gistwarden để quay về Bitwarden, kết hợp với NodeWarden trên Cloudflare Workers. Mình vẫn có ứng dụng quen thuộc, vẫn tự quản lý nơi lưu dữ liệu, mà đầu óc không còn phải canh xem Bitwarden vừa thêm tính năng nào để chạy theo nữa.

> Hãy chọn cách làm việc thông minh, thay vì chỉ cố làm việc chăm chỉ.

Cảm ơn Gistwarden vì đã là một dự án thú vị trong vài tháng vừa rồi. Còn giờ thì mình quay lại dùng công cụ đã làm tốt việc đó — và dành thời gian cho những thứ khác. 🙂
