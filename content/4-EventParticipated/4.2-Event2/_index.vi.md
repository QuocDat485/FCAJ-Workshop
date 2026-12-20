
---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# AWS CLOUD AND AI DAY HANOI 2026 – HO CHI MINH CITY WATCH PARTY

## Thông tin sự kiện

- **Tên sự kiện:** AWS Cloud and AI Day Hanoi 2026 – Ho Chi Minh City Watch Party.
- **Thời gian:** Ngày 29/09/2026.
- **Địa điểm:** Văn phòng AWS, Bitexco Financial Tower, TP. Hồ Chí Minh.
- **Đơn vị tổ chức:** Amazon Web Services (AWS).
- **Vai trò tham gia:** Người tham dự (Attendee).

## Mục đích của sự kiện

Sự kiện là dịp tìm hiểu cách các công nghệ nền tảng của AWS được hình thành và cải tiến để đáp ứng những yêu cầu ngày càng phức tạp của người sử dụng. Thông qua các phiên trình bày được truyền từ Hà Nội đến địa điểm Watch Party tại TP. Hồ Chí Minh, em có cơ hội tiếp cận những vấn đề kỹ thuật ít được đề cập khi chỉ học cách sử dụng dịch vụ Cloud.

Những nội dung em hướng đến khi tham gia gồm:

- Tìm hiểu các cơ chế bên dưới dịch vụ điện toán đám mây và serverless.
- Nhận diện những giới hạn về hiệu năng, khả năng cô lập và xử lý sự kiện trong hệ thống phân tán.
- Khám phá cách doanh nghiệp kiểm chứng chất lượng phần mềm khi sử dụng AI để tăng tốc độ phát triển.
- Liên hệ những vấn đề kỹ thuật được chia sẻ với quá trình xây dựng và vận hành hệ thống dữ liệu.

## Danh sách diễn giả tiêu biểu

| Diễn giả | Vai trò |
| --- | --- |
| Dr. Werner Vogels | Chief Technology Officer, Amazon.com |
| Eric Yeo | Country General Manager, Malaysia, Vietnam and Indochina, AWS |
| Mai Le | Director of Product Management, Katalon |
| Dr. Jens Lottner | Chief Executive Officer, Techcombank |

Trong số các nội dung keynote, phần chia sẻ của Dr. Werner Vogels về đổi mới hạ tầng và phần trình bày của Mai Le về chất lượng phần mềm trong thời đại AI là hai nội dung em đặc biệt quan tâm.

## Nội dung và hoạt động nổi bật

### Invisible Engineering – Đổi mới từ những thành phần người dùng không nhìn thấy

Dr. Werner Vogels giới thiệu khái niệm Invisible Engineering để mô tả những cải tiến diễn ra ở bên dưới các dịch vụ Cloud. Khách hàng có thể dễ dàng khởi tạo tài nguyên thông qua API hoặc giao diện quản lý, nhưng để cung cấp trải nghiệm đó, AWS phải liên tục giải quyết những vấn đề về hiệu năng, bảo mật và sử dụng tài nguyên.

Một điểm đáng chú ý là cách AWS phát triển các dịch vụ thành những building blocks độc lập. Thay vì cung cấp một nền tảng cố định, cách tiếp cận này cho phép khách hàng kết hợp các thành phần theo bài toán cụ thể. Sự linh hoạt ở tầng dịch vụ phụ thuộc rất lớn vào các cải tiến kỹ thuật ở tầng hạ tầng.

### AWS Nitro và chi phí của quá trình ảo hóa

Trong môi trường ảo hóa truyền thống, hypervisor không chỉ quản lý máy ảo mà còn tham gia xử lý các hoạt động truy cập mạng và lưu trữ. Khi nhiều workload cạnh tranh tài nguyên, lớp trung gian này có thể trở thành nút thắt hiệu năng và tiêu tốn năng lực xử lý của máy chủ.

AWS Nitro giải quyết vấn đề bằng cách chuyển nhiều tác vụ I/O và quản lý hạ tầng sang phần cứng chuyên dụng, kết hợp với một hypervisor tinh gọn. Điều này giúp giảm overhead, cải thiện tính ổn định của hiệu năng và tăng khả năng cô lập workload. Qua ví dụ này, em hiểu rằng việc nâng cấp CPU hoặc bộ nhớ chưa chắc đã giải quyết được vấn đề nếu giới hạn thực sự nằm ở kiến trúc xử lý.

### Firecracker và quá trình khởi tạo Lambda function

AWS Lambda giúp người phát triển tập trung vào logic xử lý mà không phải trực tiếp vận hành máy chủ. Tuy nhiên, cung cấp tính linh hoạt đó đòi hỏi hạ tầng phải thực thi nhiều function độc lập một cách hiệu quả. Firecracker sử dụng các microVM tinh gọn để hỗ trợ đồng thời khả năng cô lập và hiệu suất sử dụng tài nguyên.

Diễn giả cũng đề cập đến cold start, xảy ra khi môi trường thực thi mới cần được khởi tạo trước lúc xử lý yêu cầu. Cơ chế snapshot trạng thái đã khởi tạo và khôi phục trạng thái này khi cần, được ứng dụng trong Lambda SnapStart, giúp giảm chi phí thời gian của bước khởi tạo đối với các function tương thích.

Nội dung này giúp em hiểu rõ hơn những yếu tố cần xem xét khi lựa chọn Lambda cho các tác vụ xử lý dữ liệu theo sự kiện, đặc biệt là sự khác biệt giữa thời gian khởi động và thời gian thực thi logic.

### Thứ tự sự kiện trong hệ thống phân tán

Một nội dung có liên hệ trực tiếp với chuyên ngành của em là việc xác định thứ tự của các sự kiện phát sinh trên nhiều máy tính. Do sự chênh lệch đồng hồ và độ trễ truyền thông, timestamp từ các máy khác nhau không phải lúc nào cũng phản ánh chính xác quan hệ giữa các sự kiện.

Phần chia sẻ về logical clocks của Leslie Lamport giúp giải thích cách hệ thống biểu diễn quan hệ trước – sau dựa trên sự tương tác giữa các tiến trình. Diễn giả cũng đề cập đến CAP và những thách thức về tính nhất quán, tính sẵn sàng khi mạng xảy ra phân vùng.

Đối với xử lý dữ liệu streaming, nội dung này gợi mở bài toán phân biệt thời điểm sự kiện thực sự phát sinh với thời điểm hệ thống nhận được dữ liệu, từ đó xây dựng cơ chế xử lý sự kiện đến muộn và tránh làm sai lệch kết quả tổng hợp.

### Katalon và khoảng cách giữa phát triển với kiểm định phần mềm

Phần trình bày của Mai Le đặt ra một vấn đề mới khi AI có thể tạo mã nguồn nhanh hơn tốc độ mà đội ngũ có thể kiểm tra chất lượng. Khoảng cách này được gọi là Validation Gap. Nếu không được xử lý, việc tăng tốc phát triển có thể làm gia tăng số lượng lỗi và chuyển rủi ro sang phía khách hàng.

Katalon tiếp cận vấn đề bằng cách kết nối thông tin về thay đổi mã nguồn, yêu cầu, kết quả kiểm thử và dữ liệu vận hành. AI hỗ trợ xác định phạm vi cần kiểm thử, thực thi tác vụ và thu thập bằng chứng. Quyết định cuối cùng về việc phát hành phần mềm vẫn thuộc về con người.

Trong kiến trúc được chia sẻ, các dịch vụ như Amazon S3, Amazon RDS và Amazon ECS hỗ trợ nền tảng ứng dụng, trong khi Amazon Bedrock cung cấp khả năng sử dụng các mô hình AI. Amazon Bedrock AgentCore hỗ trợ môi trường thực thi agent với những công cụ và quyền được kiểm soát. Điều quan trọng là kết luận của AI cần được đối chiếu với bằng chứng từ các lần chạy kiểm thử, chẳng hạn log, assertion và telemetry thực tế.

### Theo dõi các phiên kỹ thuật tại Watch Party

Bên cạnh keynote, chương trình Watch Party còn có các phiên thuộc track Builders x AI, trong đó lịch trình AWS giới thiệu chủ đề phát triển phần mềm với agentic AI. Các nội dung này bổ sung góc nhìn về cách tích hợp công cụ AI vào quá trình phát triển, đặt ra yêu cầu về ngữ cảnh, kiểm chứng kết quả và khả năng theo dõi những thay đổi do công cụ tạo ra.

## Kiến thức và kinh nghiệm thu nhận

Qua sự kiện, em hiểu rõ hơn sự khác biệt giữa sử dụng một dịch vụ Cloud và hiểu những vấn đề mà dịch vụ đó giải quyết. Chẳng hạn, Lambda không đơn thuần là một môi trường chạy code mà còn liên quan đến việc phân bổ tài nguyên, cô lập môi trường thực thi và tối ưu thời gian khởi tạo.

Những kiến thức em có thể vận dụng vào công việc Data Engineering gồm:

- Phân tích nút thắt I/O và đặc điểm workload trước khi lựa chọn tài nguyên tính toán.
- Xem xét chi phí khởi tạo và tần suất phát sinh sự kiện khi thiết kế các tác vụ serverless.
- Phân biệt event time và processing time khi xây dựng luồng xử lý streaming.
- Thiết kế cơ chế kiểm tra dữ liệu và thu thập thông tin thực thi để đánh giá chất lượng pipeline.
- Sử dụng bằng chứng từ hệ thống thay vì chỉ dựa vào kết luận do công cụ AI tạo ra.

Đối với các dự án Lakehouse, em nhận thấy tư duy Invisible Engineering có thể áp dụng cho những thành phần như cơ chế kiểm tra schema, ghi nhận data lineage, xử lý dữ liệu đến sai thứ tự và giám sát trạng thái pipeline. Mặc dù người dùng cuối không trực tiếp nhìn thấy các thành phần này trên dashboard, chúng ảnh hưởng đến tính chính xác và độ tin cậy của dữ liệu được cung cấp.

## Học hỏi từ các diễn giả và chuyên gia

Điều em ấn tượng trong phần keynote của Dr. Werner Vogels là cách những giới hạn kỹ thuật tưởng chừng khó thay đổi đã trở thành động lực để phát triển các kiến trúc mới. Các ví dụ về Nitro và Firecracker cho thấy một kỹ sư cần hiểu nguyên nhân của vấn đề trước khi tìm cách tối ưu, thay vì chỉ tăng cấu hình tài nguyên hoặc bổ sung công cụ.

Phần chia sẻ của Katalon lại giúp em nhìn nhận AI từ góc độ quy trình quản lý chất lượng. Tốc độ sinh mã nguồn không tự chứng minh chất lượng sản phẩm. Dữ liệu về những gì đã được triển khai, kiểm tra và thực thi mới là cơ sở để đánh giá kết quả một cách có trách nhiệm.

## Bài học rút ra

Sau khi tham gia sự kiện, em rút ra các bài học:

- Cần đầu tư vào những thành phần hạ tầng và chất lượng dữ liệu ngay cả khi người dùng không trực tiếp nhìn thấy chúng.
- Tối ưu hệ thống nên bắt đầu từ việc xác định chính xác nút thắt kỹ thuật.
- Kiến trúc xử lý dữ liệu cần tính đến sự không đồng bộ và sai lệch thứ tự của các sự kiện.
- Tự động hóa càng nhiều thì quy trình kiểm chứng và khả năng truy vết càng cần được xây dựng chặt chẽ.
- Giá trị của người kỹ sư không chỉ nằm ở số lượng tính năng được triển khai mà còn ở độ tin cậy của hệ thống.

Sự kiện giúp em có thêm động lực nghiên cứu các cơ chế hoạt động bên dưới dịch vụ AWS, đồng thời chú trọng hơn đến chất lượng, khả năng quan sát và tính chính xác khi phát triển các hệ thống dữ liệu trong chương trình First Cloud Journey.

## Hình ảnh minh chứng

![Event 2](/images/4-EventParticipated/event_2_1.jpg)

*Hình 1. Theo dõi phiên keynote tại Watch Party.*

![Event 2](/images/4-EventParticipated/event_2_2.jpg)

*Hình 2. Hình ảnh lưu niệm tại sự kiện.*

![Event 2](/images/4-EventParticipated/event_2_3.jpg)

*Hình 3. Theo dõi phần chia sẻ của diễn giả về công nghệ và chuyển đổi số tại AWS Cloud and AI Day Hanoi 2026.*