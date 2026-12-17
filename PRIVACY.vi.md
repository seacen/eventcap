# Chính sách quyền riêng tư của EventCap

Bản tiếng Việt này được dịch từ bản tiếng Trung. Trường hợp có sự khác biệt giữa hai bản, bản tiếng Trung được ưu tiên áp dụng.

Cập nhật lần cuối: ngày 16 tháng 12 năm 2026

Ngày có hiệu lực: ngày 16 tháng 12 năm 2026

**Tóm tắt:** EventCap không gửi bất kỳ thông tin nào cho chúng tôi. Chúng tôi không vận hành máy chủ nào cho EventCap; EventCap không có tài khoản, không thu thập số liệu sử dụng và không gửi báo cáo sự cố. EventCap chỉ thu âm thanh sau khi bạn bắt đầu. Âm thanh của diễn giả và bảng thuật ngữ của bạn được gửi trực tiếp từ máy tính tại hội trường tới tài khoản Alibaba Cloud Model Studio của chính bạn; mọi thông tin khác đều được lưu trên máy tính đó. Trang web của chúng tôi có thống kê lượt truy cập, không dùng cookie (xem Điều 6).

## 1. Chúng tôi là ai

EventCap do Seacen Zhao, một nhà phát triển cá nhân (“chúng tôi”), cung cấp. Chính sách này áp dụng cho ứng dụng EventCap, công cụ dòng lệnh `eventcap` và skill dành cho agent đi kèm (sau đây gọi chung là “EventCap”) trên Mac và Windows, cùng trang web eventcap.seacen.dev.

## 2. Thông tin được lưu trên máy tính của bạn

EventCap lưu trong thư mục dữ liệu của mình (`~/Library/Application Support/EventCap/data/` trên Mac, `%APPDATA%\EventCap\data\` trên Windows): bản ghi âm của từng phiên (bạn có thể tắt ghi âm trước khi bắt đầu); bản ghi phụ đề (văn bản gốc, bản dịch, thời gian, trạng thái kết nối và lượng sử dụng); bảng thuật ngữ, có thể chứa tên người và tên của những đồng nghiệp đã xác nhận bản dịch; tệp thương hiệu, logo và phông chữ; các cài đặt; và địa chỉ không gian làm việc của bạn.

Khóa API của bạn được hệ điều hành mã hóa (Keychain trên Mac, DPAPI trên Windows), và cả dòng lệnh lẫn agent đều không đọc được khóa này. Bản ghi âm và bản ghi phụ đề không được mã hóa riêng, vì vậy hãy đặt mật khẩu cho máy tính.

## 3. Thông tin được gửi tới Model Studio

Trong khi phụ đề đang chạy, EventCap gửi âm thanh và bảng thuật ngữ qua các kết nối được mã hóa, trực tiếp từ máy tính tại hội trường tới không gian làm việc Model Studio mà bạn đã nhập cùng khóa API của mình, và nhận về văn bản gốc và bản dịch. EventCap chỉ chấp nhận địa chỉ của Model Studio. EventCap cũng kết nối một lần khi bạn lưu khóa API, để kiểm tra khóa, và gửi lại bản ghi âm của một phiên khi bạn dịch lại phiên đó. EventCap không kết nối tới bất kỳ nơi nào khác.

Model Studio xử lý các thông tin này theo thỏa thuận giữa bạn và Alibaba Cloud và chính sách quyền riêng tư của Alibaba Cloud, và lượng sử dụng được tính phí vào tài khoản Model Studio của bạn. Chúng tôi không nhận và không thể truy cập các thông tin này. Dịch vụ dịch thuật chạy tại khu vực của không gian làm việc của bạn (ví dụ khu vực Bắc Kinh, tại Trung Quốc đại lục); nếu máy tính tại hội trường đặt ở quốc gia hoặc vùng lãnh thổ khác, âm thanh và bảng thuật ngữ sẽ được chuyển qua biên giới.

## 4. Diễn giả và khán giả

**Trước sự kiện, hãy thông báo cho diễn giả rằng bài nói của họ sẽ được ghi âm, được dịch trên đám mây và hiển thị trên các màn hình tại hội trường, và xin mọi sự đồng ý mà pháp luật nơi bạn ở yêu cầu** (xem Điều 5 của [Điều khoản sử dụng](./TERMS.vi.md)).

EventCap chỉ dùng âm thanh từ micrô hoặc card âm thanh, không bao giờ dùng camera. Để thu âm thanh đang phát trên máy Mac, macOS yêu cầu quyền Bản ghi âm thanh hệ thống & màn hình; EventCap chỉ dùng quyền này cho âm thanh và không ghi lại màn hình của bạn.

## 5. Các bên thứ ba khác

- **Microsoft Store:** phiên bản Windows được cài đặt, cập nhật và cấp phép qua Microsoft Store, theo tuyên bố về quyền riêng tư của Microsoft.
- **GitHub:** khi bạn tải EventCap từ GitHub hoặc từ trang web của chúng tôi, GitHub có thể ghi lại địa chỉ IP của bạn theo tuyên bố về quyền riêng tư của GitHub.
- **Agent:** EventCap đặt skill của mình vào thư mục skill của các agent đã cài trên máy tính (như Claude Code hoặc Codex). Khi bạn dùng EventCap thông qua một agent, agent đó có thể đọc và thay đổi bảng thuật ngữ, tệp thương hiệu và bản ghi các phiên của bạn, và có thể gửi chúng tới dịch vụ mô hình mà agent sử dụng, theo điều khoản của nhà cung cấp agent đó.

## 6. Thông tin chúng tôi nhận được

Chúng tôi chỉ nhận thông tin khi:

- **Bạn gửi email cho chúng tôi:** chúng tôi nhận địa chỉ email và nội dung thư của bạn, và chỉ dùng chúng để trả lời.
- **Bạn truy cập trang web của chúng tôi:** để biết trang web được sử dụng như thế nào, chúng tôi thống kê lượt truy cập trên máy chủ của chính chúng tôi. Chúng tôi ghi lại các trang bạn truy cập, trang web đã dẫn bạn tới đây, các nút tải xuống bạn nhấp vào, cùng trình duyệt, thiết bị, ngôn ngữ và vị trí gần đúng của bạn. Việc thống kê lượt truy cập không dùng cookie và không lưu địa chỉ IP của bạn; trình duyệt gửi tín hiệu Do Not Track (Không theo dõi) sẽ không được tính. Trang web chỉ đặt một cookie khi bạn đổi ngôn ngữ, để ghi nhớ lựa chọn của bạn, và không dùng cookie này cho việc thống kê.

Nếu luật bảo vệ dữ liệu của EU hoặc Vương quốc Anh (GDPR) áp dụng đối với bạn, căn cứ pháp lý của chúng tôi như sau: việc trả lời email của bạn là cần thiết để giải quyết yêu cầu của bạn và thuộc lợi ích hợp pháp của chúng tôi trong việc trả lời người dùng; việc sử dụng địa chỉ IP của bạn trong thời gian ngắn khi trang web gửi trang tới bạn, và việc lưu cookie ngôn ngữ, thuộc lợi ích hợp pháp của chúng tôi trong việc vận hành trang web và ghi nhớ ngôn ngữ bạn đã chọn; việc thống kê lượt truy cập thuộc lợi ích hợp pháp của chúng tôi trong việc hiểu trang web được sử dụng như thế nào.

Chúng tôi không bán, cho thuê hay chia sẻ thông tin của bạn với bất kỳ ai.

## 7. Lưu giữ và xóa

Bản ghi âm, bản ghi phụ đề (có thể chứa tên thật) và bảng thuật ngữ nằm trên máy tính của bạn cho đến khi bạn xóa; EventCap không bao giờ tự xóa bất kỳ thứ gì. Khi bạn xóa một phiên trong EventCap, bản ghi âm và bản ghi phụ đề của phiên đó bị xóa cùng lúc và không thể khôi phục. Gỡ ứng dụng EventCap không xóa thư mục dữ liệu hay khóa API đã lưu; để xóa toàn bộ, xem [Gỡ EventCap và dữ liệu](https://eventcap.seacen.dev/docs/uninstall/). Thông tin đã gửi tới Model Studio chịu sự điều chỉnh của các chính sách của Alibaba Cloud. Số liệu thống kê lượt truy cập trang web được lưu trên máy chủ của chúng tôi trong 25 tháng.

## 8. Quyền của bạn

Thông tin của bạn trong EventCap nằm trên máy tính của bạn, và bạn có thể xem, sao chép, thay đổi và xóa thông tin đó bất cứ lúc nào. Đối với email bạn gửi cho chúng tôi, bạn có thể yêu cầu truy cập, chỉnh sửa hoặc xóa, và chúng tôi sẽ phản hồi trong vòng 15 ngày làm việc. Nếu luật bảo vệ dữ liệu của EU hoặc Vương quốc Anh áp dụng đối với bạn, bạn còn có quyền hạn chế hoặc phản đối việc chúng tôi xử lý thông tin của bạn, quyền nhận thông tin đó ở định dạng thông dụng, và quyền khiếu nại tới cơ quan bảo vệ dữ liệu nơi bạn sinh sống.

## 9. Trẻ em

EventCap được làm cho các tổ chức tổ chức sự kiện và không dành cho trẻ em dưới 14 tuổi.

## 10. Thay đổi Chính sách này

Chúng tôi sẽ công bố các phiên bản cập nhật trên trang web của chúng tôi, kèm ngày của từng phiên bản, và công bố các thay đổi quan trọng ít nhất bảy ngày trước khi có hiệu lực. Trước khi EventCap gửi thông tin tới bất kỳ nơi mới nào, chúng tôi sẽ nêu rõ trong Chính sách này. Chúng tôi sẽ không thu hẹp quyền của bạn theo Chính sách này khi chưa có sự đồng ý rõ ràng của bạn.

## 11. Liên hệ

- Email: mail@seacen.dev
- Trang web: [eventcap.seacen.dev](https://eventcap.seacen.dev)
