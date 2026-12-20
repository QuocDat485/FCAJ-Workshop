
---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# FIRESIDE CHAT WITH DR. WERNER VOGELS – NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

## Thông tin sự kiện

- **Tên sự kiện:** Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam.
- **Thời gian:** 08:30 – 12:00, ngày 02/10/2026.
- **Địa điểm:** Văn phòng AWS, Bitexco Financial Tower, TP. Hồ Chí Minh.
- **Đơn vị tổ chức:** AWS First Cloud Journey (FCAJ), phối hợp cùng Amazon.
- **Vai trò tham gia:** Người tham dự (Attendee).

## Mục đích của sự kiện

Buổi tọa đàm tạo cơ hội tiếp cận những kinh nghiệm thực tế của Dr. Werner Vogels trong quá trình phát triển hệ thống tại Amazon và hình thành nền tảng AWS. Bên cạnh các vấn đề về kiến trúc và vận hành, cuộc trò chuyện tập trung vào sự thay đổi vai trò của kỹ sư khi AI tham gia ngày càng sâu vào quá trình phát triển phần mềm.

Các mục tiêu chính của sự kiện bao gồm:

- Tìm hiểu bối cảnh ra đời của các công nghệ lưu trữ phân tán và mô hình điện toán đám mây tại Amazon.
- Tiếp cận kinh nghiệm thiết kế, đo lường và kiểm chứng độ tin cậy của hệ thống ở quy mô lớn.
- Khám phá những phẩm chất của một Renaissance Developer trong thời đại AI.
- Hiểu cách lựa chọn công nghệ dựa trên bài toán của khách hàng và các đánh đổi về kỹ thuật, chi phí.
- Tìm hiểu sự thay đổi của quy trình phát triển sản phẩm khi AI rút ngắn thời gian xây dựng nguyên mẫu.

## Danh sách diễn giả

| Diễn giả | Vai trò |
| --- | --- |
| Dr. Werner Vogels | Vice President & Chief Technology Officer (CTO), Amazon |

Dr. Werner Vogels chia sẻ những trải nghiệm từ thời kỳ Amazon phải tự phát triển nhiều thành phần hạ tầng để đáp ứng tốc độ tăng trưởng của hoạt động thương mại điện tử, qua đó kết nối các bài học kỹ thuật trong quá khứ với những thách thức mới của ngành Cloud và AI.

## Nội dung và hoạt động nổi bật

### Từ giới hạn của cơ sở dữ liệu quan hệ đến sự ra đời của Dynamo

Dr. Werner Vogels kể lại quá trình Amazon phát triển khi những phần mềm thương mại sẵn có không còn đáp ứng được quy mô vận hành. Một sự cố cơ sở dữ liệu trong mùa mua sắm Giáng sinh, gắn với chương trình miễn phí vận chuyển cho đơn hàng từ 25 USD, cho thấy rủi ro của việc sử dụng công nghệ vượt quá giới hạn thiết kế.

Sau khi phân tích cách các ứng dụng thực sự truy cập dữ liệu, Amazon nhận thấy nhiều workload chủ yếu sử dụng các thao tác truy xuất theo khóa và không cần đầy đủ các đặc tính của cơ sở dữ liệu quan hệ. Điều này thúc đẩy sự phát triển của Dynamo, một hệ thống lưu trữ key-value phân tán đặt nền tảng cho những giải pháp như Amazon DynamoDB sau này. Câu chuyện cho thấy mô hình dữ liệu và công nghệ lưu trữ cần được lựa chọn dựa trên access pattern thay vì áp dụng một loại cơ sở dữ liệu cho mọi nhu cầu.

### Reliability, Tail Latency và Game Day

Một nội dung kỹ thuật đáng chú ý là cách đánh giá hiệu năng thông qua các chỉ số phân vị độ trễ cao, chẳng hạn P99.9, thay vì chỉ quan sát latency trung bình. Giá trị trung bình có thể che khuất những request phản hồi rất chậm, trong khi chính những request này vẫn ảnh hưởng đến trải nghiệm của người dùng.

Diễn giả cũng chia sẻ về Game Day, hoạt động chủ động mô phỏng mất một data center để kiểm tra khả năng chịu lỗi. Các thử nghiệm không chỉ giúp phát hiện những điểm lỗi đơn lẻ và quy trình failover còn phụ thuộc vào thao tác thủ công, mà còn đặt ra bài toán phục hồi và đồng bộ dữ liệu khi thành phần gặp sự cố hoạt động trở lại.

### AWS và mô hình kinh tế lấy khách hàng làm trung tâm

Một góc nhìn khác về sự ra đời của AWS là thay đổi cách doanh nghiệp tiếp cận tài nguyên công nghệ. Trước đây, các hợp đồng phần mềm dài hạn thường buộc doanh nghiệp dự đoán trước nhu cầu trong nhiều năm, dẫn đến việc mua dư năng lực và mất tính linh hoạt.

Mô hình Pay-as-you-go giúp khách hàng sử dụng tài nguyên theo nhu cầu và điều chỉnh mức đầu tư khi hệ thống thay đổi. Theo chia sẻ của diễn giả, giá trị của Cloud không chỉ nằm ở khả năng mở rộng về mặt kỹ thuật, mà còn ở việc chuyển quyền chủ động về phía khách hàng và tạo động lực để nhà cung cấp liên tục nâng cao chất lượng dịch vụ.

### Renaissance Developer – Năng lực của người kỹ sư trong thời đại AI

Cuộc trò chuyện đề cập đến năm phẩm chất của một Renaissance Developer:

- **Curiosity:** Sự tò mò và tinh thần học tập liên tục.
- **Systems Thinking:** Khả năng nhìn nhận mối quan hệ giữa các thành phần trong toàn bộ hệ thống.
- **Communication:** Khả năng giao tiếp và truyền đạt các vấn đề kỹ thuật.
- **Ownership:** Tinh thần chịu trách nhiệm đối với sản phẩm và hệ thống được xây dựng.
- **Polymath:** Khả năng phát triển chuyên môn sâu kết hợp với hiểu biết đa lĩnh vực.

Trong đó, giao tiếp được Dr. Werner Vogels xem là năng lực chưa được đánh giá đúng mức. Người kỹ sư cần có khả năng tìm hiểu vấn đề thực sự của khách hàng, trình bày các lựa chọn kỹ thuật và giải thích vì sao một giải pháp phù hợp hơn giải pháp khác. Việc phát triển chuyên môn sâu vẫn quan trọng, nhưng cần đi cùng khả năng hiểu các thành phần liên quan và phối hợp với những người có chuyên môn khác.

### Lựa chọn công nghệ và đánh đổi trong thiết kế hệ thống

Diễn giả đưa ra ví dụ về các chức năng của một nền tảng thương mại điện tử. Những chức năng cốt lõi như tìm kiếm, giỏ hàng và thanh toán có thể cần mục tiêu availability 99,99%, trong khi chức năng đề xuất sản phẩm có thể chấp nhận mức 99,9%. Các mục tiêu này kéo theo chi phí và độ phức tạp kiến trúc khác nhau.

Tương tự, khi lựa chọn AI, không phải mọi bài toán đều cần một mô hình ngôn ngữ lớn. Một công cụ nhận dạng chuyên dụng có thể đã đủ cho một tác vụ cụ thể. Điều quan trọng là đánh giá giải pháp bằng kết quả, chi phí và nhu cầu thực tế, thay vì lựa chọn công nghệ chỉ vì mức độ phổ biến của nó.

### Ownership, Formal Verification và kiểm soát hệ thống AI

Khi sử dụng AI để tạo mã nguồn hoặc triển khai AI Agent, người kỹ sư vẫn phải chịu trách nhiệm về chất lượng và hành vi của hệ thống. Việc giao một phần công việc cho AI không đồng nghĩa với việc chuyển giao trách nhiệm.

Dr. Werner Vogels đề cập đến vai trò của Automated Reasoning, Formal Verification và các cơ chế kiểm soát trong việc kiểm chứng những thuộc tính quan trọng của phần mềm. Đối với AI Agent, đây là một hướng tiếp cận nhằm xác minh các ràng buộc về quyền truy cập và phạm vi hoạt động, thay vì chỉ kỳ vọng mô hình sẽ tự tuân thủ hướng dẫn.

### Working Backwards và quá trình phát triển sản phẩm với AI

Phần cuối cuộc trò chuyện giới thiệu phương pháp Working Backwards của Amazon. Thay vì bắt đầu từ công nghệ, nhóm phát triển xác định giá trị sản phẩm mang lại cho khách hàng thông qua Press Release và Frequently Asked Questions (PRFAQ), đồng thời mô tả cách người dùng tương tác với sản phẩm trước khi hoàn thiện quá trình triển khai.

Các công cụ AI giúp việc xây dựng prototype trở nên nhanh hơn, cho phép nhóm thử nghiệm ý tưởng sớm để hiểu rõ vấn đề. Tuy nhiên, việc có một prototype hoạt động được không thay thế cho quá trình xác định yêu cầu, đánh giá kiến trúc và chuẩn bị đưa sản phẩm vào môi trường vận hành thực tế.

## Kiến thức và kinh nghiệm thu nhận

Điều em ấn tượng nhất là cách Dr. Werner Vogels sử dụng những câu chuyện về cơ sở dữ liệu, sự cố hệ thống và phát triển sản phẩm để giải thích rằng các quyết định kỹ thuật luôn gắn liền với nhu cầu thực tế. Một kiến trúc tốt không nhất thiết là kiến trúc sử dụng nhiều công nghệ nhất, mà là kiến trúc đáp ứng được đặc điểm workload và có thể vận hành phù hợp với yêu cầu.

Những kiến thức và kinh nghiệm nổi bật bao gồm:

- Phân tích access pattern trước khi lựa chọn mô hình dữ liệu, cơ sở dữ liệu và kiến trúc lưu trữ.
- Sử dụng các chỉ số phân phối độ trễ để phát hiện vấn đề bị che khuất bởi số liệu trung bình.
- Kiểm thử khả năng chịu lỗi và phục hồi dữ liệu, thay vì chỉ kiểm tra hoạt động trong điều kiện bình thường.
- Xác định mục tiêu độ tin cậy theo mức độ quan trọng của từng chức năng và cân đối với chi phí vận hành.
- Kiểm chứng kết quả do AI tạo ra và duy trì trách nhiệm đối với hệ thống được triển khai.

Từ góc độ Data Engineering, em đặc biệt quan tâm đến ví dụ về sự phối hợp giữa database engineer và những kỹ sư phụ trách business logic. Hiểu cách dữ liệu được truy vấn và sử dụng giúp người thiết kế dữ liệu nhận diện những vấn đề như table scan không cần thiết hoặc schema chưa phù hợp với workload. Trong các dự án dữ liệu của mình, em có thể vận dụng tư duy này khi thiết kế bảng, tổ chức phân vùng, xây dựng pipeline và tối ưu truy vấn phục vụ ứng dụng phân tích.

Bên cạnh việc hoàn thành luồng xử lý dữ liệu, em cũng cần chú trọng đến các chỉ số về độ trễ pipeline, chất lượng dữ liệu, khả năng chạy lại và phục hồi khi tác vụ thất bại. Đây là những yếu tố giúp kết nối các kiến thức về Reliability và Operational Excellence trong AWS Well-Architected Framework với công việc của một Data Engineer.

## Học hỏi từ các diễn giả và chuyên gia

Qua những nội dung trao đổi về Renaissance Developer, em nhận thấy một kỹ sư cần phát triển năng lực chuyên môn theo chiều sâu nhưng không nên giới hạn sự hiểu biết trong phạm vi một công cụ hoặc một thành phần của hệ thống. Một Data Engineer có thể làm việc hiệu quả hơn khi hiểu mục đích sử dụng dữ liệu của các nhóm ứng dụng, phân tích và AI.

Cuộc trò chuyện cũng đề cập đến văn hóa làm việc tại Amazon thông qua các Leadership Principles như Customer Obsession, Invent and Simplify và tinh thần Disagree and Commit. Những nội dung này giúp em hiểu rằng khả năng trình bày quyết định kỹ thuật, phản biện có cơ sở và phối hợp sau khi nhóm thống nhất phương án cũng là những năng lực quan trọng trong môi trường làm việc thực tế.

Đặc biệt, góc nhìn về quá trình phát triển từ Junior Engineer đến Senior Engineer giúp em nhận thức rõ hơn giá trị của việc tích lũy kinh nghiệm thông qua các dự án thực tế. Công cụ AI có thể hỗ trợ tăng tốc công việc, nhưng không thay thế cho sự hiểu biết về hệ thống, khả năng xử lý vấn đề và những bài học từ quá trình trực tiếp xây dựng sản phẩm.

## Bài học rút ra

Sau khi tham gia sự kiện, em rút ra những bài học sau:

- Bắt đầu từ vấn đề của người dùng và đặc điểm dữ liệu trước khi quyết định sử dụng dịch vụ hay công nghệ nào.
- Đánh giá kiến trúc không chỉ qua chức năng mà còn qua hiệu năng, khả năng phục hồi và chi phí tương ứng với yêu cầu.
- Chủ động hiểu các hệ thống tiêu thụ dữ liệu để thiết kế pipeline và mô hình lưu trữ phù hợp hơn.
- Sử dụng AI để hỗ trợ thử nghiệm và phát triển, đồng thời kiểm tra kết quả và chịu trách nhiệm đối với sản phẩm.
- Duy trì thói quen tự học, giao tiếp rõ ràng và phát triển khả năng phối hợp giữa các lĩnh vực chuyên môn.

Buổi tọa đàm giúp em định hình rõ hơn mục tiêu phát triển trong lĩnh vực Data Engineering: không chỉ xây dựng luồng dữ liệu hoạt động được, mà còn hiểu cách dữ liệu phục vụ người sử dụng, đánh giá chất lượng vận hành và đưa ra các quyết định kiến trúc có cơ sở. Đây là những định hướng em có thể áp dụng vào các bài Lab và dự án trong chương trình First Cloud Journey.

### Hình ảnh minh chứng

![Vé tham dự sự kiện](/images/4-EventParticipated/event_3_1.jpg?width=25pc)

*Hình 1. Vé và mã QR check-in tại sự kiện.*

![Hình ảnh cá nhân khi tham dự](/images/4-EventParticipated/event_3_2.jpg?width=25pc)

*Hình 2. Hình ảnh cá nhân trong quá trình tham dự sự kiện.*

![Không gian tổ chức sự kiện](/images/4-EventParticipated/event_3_3.jpg?width=25pc)

*Hình 3. Không gian tổ chức và hoạt động chia sẻ tại sự kiện.*
