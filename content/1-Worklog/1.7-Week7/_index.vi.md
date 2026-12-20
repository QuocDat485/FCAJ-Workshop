---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Nắm được kiến thức nền tảng về Artificial Intelligence, Machine Learning, Deep Learning và Generative AI.
* Tìm hiểu hệ sinh thái dịch vụ AI/ML trên AWS và các trường hợp ứng dụng thực tế.
* Hiểu được chức năng và sự khác biệt giữa Amazon SageMaker AI và Amazon Bedrock.
* Tìm hiểu Foundation Model, các mô hình Amazon Nova và Amazon Bedrock Runtime.
* Thực hành sử dụng mô hình AI để xử lý văn bản, phân tích và mô tả hình ảnh.
* Tìm hiểu Multimodal AI và các phương pháp Prompt Engineering.
* Nắm được kiến thức về Embedding, Vector Search và các phương pháp đo lường độ tương đồng.
* Nghiên cứu Amazon S3 Vectors trong việc lưu trữ và truy vấn dữ liệu vector.
* Thực nghiệm khả năng tìm kiếm bằng văn bản và hình ảnh, từ đó đề xuất các ý tưởng Workshop ứng dụng AI trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên kế hoạch học tập và nghiên cứu các dịch vụ AI/ML trong tuần 7. <br> - Tìm hiểu và phân biệt các khái niệm: <br>&emsp; + Artificial Intelligence (AI). <br>&emsp; + Machine Learning (ML). <br>&emsp; + Deep Learning (DL). <br>&emsp; + Generative AI (GenAI). <br> - Tìm hiểu Supervised Learning, Unsupervised Learning và Reinforcement Learning. <br> - Tìm hiểu quy trình phát triển mô hình Machine Learning và phân biệt Training với Inference. <br> - Khảo sát các lĩnh vực ứng dụng AI: NLP, Computer Vision, Speech Recognition và Semantic Search. <br> - Tìm hiểu các dịch vụ AI/ML trên AWS: <br>&emsp; + Amazon SageMaker AI. <br>&emsp; + Amazon Bedrock. <br>&emsp; + Amazon Rekognition. <br>&emsp; + Amazon Comprehend và Amazon Textract. <br>&emsp; + Amazon Polly, Amazon Transcribe và Amazon Lex. <br> - So sánh Amazon SageMaker AI và Amazon Bedrock về khả năng tùy chỉnh, quản lý hạ tầng, phương thức triển khai và chi phí. <br> - Khảo sát Amazon Bedrock Console, Region, quyền IAM và khả năng truy cập mô hình. | 16/11/2026 | 16/11/2026 | [Artificial Intelligence](https://aws.amazon.com/what-is/artificial-intelligence/) <br> [Amazon Bedrock vs SageMaker AI](https://aws.amazon.com/compare/bedrock-and-sagemaker/) <br> [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html) |
| 3 | - Tìm hiểu Foundation Model và Large Language Model (LLM). <br> - Tìm hiểu các khái niệm Prompt, Token, Context Window, Inference, Fine-tuning và Hallucination. <br> - Khảo sát các nhóm mô hình Amazon Nova hỗ trợ xử lý văn bản, hình ảnh và Embedding. <br> - Tìm hiểu Amazon Bedrock Runtime và các API: <br>&emsp; + InvokeModel API. <br>&emsp; + Converse API. <br>&emsp; + ConverseStream API. <br> - Tìm hiểu các thông số Inference: Temperature, Top-p, Max Tokens và Stop Sequences. <br> - **Thực hành gọi mô hình AI:** <br>&emsp; + Kiểm tra Region, Model Availability và quyền IAM. <br>&emsp; + Chuẩn bị Python và AWS SDK (Boto3). <br>&emsp; + Khởi tạo Bedrock Runtime Client. <br>&emsp; + Xây dựng Prompt và gọi mô hình Amazon Nova bằng Converse API. <br>&emsp; + Thực nghiệm tóm tắt, phân loại văn bản, trích xuất thông tin và trả lời câu hỏi. <br>&emsp; + Yêu cầu mô hình trả về kết quả JSON. <br>&emsp; + Thay đổi Prompt và các thông số Inference để so sánh kết quả. <br> - Kiểm tra số lượng Token, thời gian phản hồi và tìm hiểu các lỗi thường gặp. <br> - Tìm hiểu phương pháp kiểm soát chi phí khi sử dụng Foundation Model. | 17/11/2026 | 17/11/2026 | [Amazon Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) <br> [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| 4 | - Tìm hiểu Multimodal AI và khả năng xử lý văn bản, hình ảnh, âm thanh và video. <br> - Tìm hiểu các nhiệm vụ xử lý hình ảnh: <br>&emsp; + Image Classification. <br>&emsp; + Object Detection. <br>&emsp; + Image Captioning. <br>&emsp; + Visual Question Answering. <br> - So sánh Amazon Rekognition với khả năng phân tích và mô tả hình ảnh của Amazon Nova. <br> - Tìm hiểu cách chuẩn bị dữ liệu hình ảnh dưới dạng Bytes, Base64 hoặc tham chiếu Amazon S3 đối với mô hình hỗ trợ. <br> - **Thực hành phân tích và mô tả hình ảnh:** <br>&emsp; + Chuẩn bị hình ảnh mẫu về các vật dụng thông thường. <br>&emsp; + Gửi hình ảnh và Prompt đến mô hình thông qua Bedrock Runtime. <br>&emsp; + Yêu cầu mô hình xác định tên vật dụng, danh mục, màu sắc và đặc điểm nhận diện. <br>&emsp; + Thử nghiệm phân loại hình ảnh theo các nhóm đối tượng. <br> - Tìm hiểu Prompt Engineering và các phương pháp Zero-shot, Few-shot, Role-based Prompting và Structured Output. <br> - **Thực hành tối ưu Prompt:** <br>&emsp; + Bổ sung yêu cầu nhận diện các đặc điểm cụ thể. <br>&emsp; + Giới hạn mô tả dựa trên thông tin có thể quan sát được. <br>&emsp; + Yêu cầu đầu ra có cấu trúc JSON. <br>&emsp; + So sánh chất lượng và tính nhất quán giữa các phiên bản Prompt. <br> - Đánh giá sơ bộ kết quả và tìm hiểu hạn chế của mô hình khi phân tích hình ảnh. | 18/11/2026 | 18/11/2026 | [Amazon Nova Multimodal Understanding](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/labels.html) <br> [Prompt Engineering](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html) |
| 5 | - Tìm hiểu Embedding và phương thức biểu diễn dữ liệu dưới dạng vector. <br> - Phân biệt Text Embedding, Image Embedding và Multimodal Embedding. <br> - Tìm hiểu Amazon Nova Multimodal Embeddings và các trường hợp sử dụng: <br>&emsp; + Text-to-Text Search. <br>&emsp; + Image-to-Image Search. <br>&emsp; + Text-to-Image Search. <br>&emsp; + Image-to-Text Search. <br> - Tìm hiểu Vector Dimension và các phương pháp đo lường độ tương đồng: <br>&emsp; + Cosine Similarity và Cosine Distance. <br>&emsp; + Euclidean Distance. <br>&emsp; + Dot Product. <br> - Phân biệt Keyword Search và Semantic Search. <br> - Tìm hiểu Vector Index, Query Vector, Nearest Neighbor Search, Top-K Retrieval và Metadata Filtering. <br> - **Thực hành làm quen với Embedding:** <br>&emsp; + Chuẩn bị văn bản và hình ảnh thử nghiệm. <br>&emsp; + Gửi văn bản đến mô hình Amazon Nova Multimodal Embeddings. <br>&emsp; + Kiểm tra kiểu dữ liệu và số chiều vector trả về. <br>&emsp; + Nghiên cứu phương thức tạo Image Embedding và tính Cosine Similarity. <br> - Tìm hiểu Amazon S3 Vectors: <br>&emsp; + Vector Bucket và Vector Index. <br>&emsp; + Vector Key, Vector Data và Metadata. <br>&emsp; + Distance Metric. <br> - Nghiên cứu các thao tác tạo, lưu trữ, truy vấn và xóa vector. <br> - Phác thảo kiến trúc Semantic Search kết hợp Amazon Bedrock, Amazon S3 và S3 Vectors. | 19/11/2026 | 19/11/2026 | [Amazon Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Nova Multimodal Embeddings](https://docs.aws.amazon.com/ai/responsible-ai/nova-multimodal-embeddings/overview.html) <br> [S3 Vector Indexes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 6 | - Tổng hợp kiến thức về Amazon Nova, Multimodal Embeddings và Amazon S3 Vectors. <br> - Chuẩn bị tập dữ liệu thử nghiệm quy mô nhỏ gồm hình ảnh vật dụng và câu mô tả tương ứng. <br> - **Thực nghiệm tạo và lưu trữ Image Embedding:** <br>&emsp; + Chuẩn bị hình ảnh và tạo Embedding cho từng hình ảnh. <br>&emsp; + Gắn mã định danh và Metadata cho vector. <br>&emsp; + Khảo sát cấu hình Vector Bucket và Vector Index. <br>&emsp; + Lựa chọn số chiều vector phù hợp và Cosine Distance. <br> - **Thực nghiệm Vector Search:** <br>&emsp; + Image-to-Image Search: tìm kiếm hình ảnh bằng hình ảnh tương tự. <br>&emsp; + Text-to-Image Search: tìm kiếm hình ảnh bằng mô tả văn bản. <br>&emsp; + Tạo Query Embedding và xếp hạng kết quả theo độ tương đồng. <br>&emsp; + Kiểm tra khả năng truy xuất đối tượng mong muốn trong Top-K. <br>&emsp; + Thử nghiệm thay đổi góc chụp và cách diễn đạt truy vấn. <br> - Xác định các tiêu chí đánh giá: độ phù hợp, thứ hạng kết quả, Top-K Retrieval, thời gian xử lý và tính ổn định. <br> - Phân tích các yếu tố ảnh hưởng đến chất lượng tìm kiếm. <br> - Nghiên cứu kiến trúc Serverless tích hợp API Gateway, Lambda, Bedrock, S3, S3 Vectors và DynamoDB. <br> - **Đề xuất ý tưởng Workshop:** <br>&emsp; + Hệ thống tìm kiếm và đối sánh hình ảnh bằng Multimodal AI. <br>&emsp; + Hệ thống tìm kiếm đồ vật thất lạc bằng hình ảnh và mô tả văn bản. <br>&emsp; + Ứng dụng tự động phân loại và gắn nhãn hình ảnh. <br>&emsp; + Hệ thống trích xuất và tìm kiếm thông tin tài liệu. <br>&emsp; + Chatbot hỗ trợ giải đáp câu hỏi. <br> - Đánh giá sơ bộ tính thực tiễn, khả năng triển khai, chi phí, thời gian và khả năng xây dựng Demo của các ý tưởng. <br> - Kiểm tra tài nguyên AWS, tổng hợp kiến thức và hoàn thiện Worklog tuần 7. | 20/11/2026 | 20/11/2026 | [Nova Multimodal Embeddings](https://docs.aws.amazon.com/ai/responsible-ai/nova-multimodal-embeddings/overview.html) <br> [S3 Vector Index](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-create-index.html) <br> [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) |

### Kết quả đạt được tuần 7:

* Nắm được kiến thức nền tảng và phân biệt được Artificial Intelligence, Machine Learning, Deep Learning và Generative AI.

* Hiểu được quy trình phát triển mô hình Machine Learning từ thu thập, tiền xử lý dữ liệu, huấn luyện, đánh giá đến triển khai và Inference.

* Nắm được chức năng và các trường hợp sử dụng của các dịch vụ AI/ML trên AWS:
    * Amazon SageMaker AI.
    * Amazon Bedrock.
    * Amazon Rekognition.
    * Amazon Comprehend.
    * Amazon Textract.
    * Amazon Polly.
    * Amazon Transcribe.
    * Amazon Lex.

* Phân biệt được Amazon SageMaker AI và Amazon Bedrock, từ đó biết cách lựa chọn dịch vụ phù hợp với yêu cầu của ứng dụng.

* Hiểu được khái niệm Foundation Model, Large Language Model và khả năng sử dụng mô hình đã được huấn luyện trước.

* Làm quen với hệ sinh thái mô hình Amazon Nova và chức năng xử lý văn bản, hình ảnh và Embedding.

* Biết cách tương tác với mô hình AI thông qua Amazon Bedrock Runtime và AWS SDK for Python (Boto3).

* Nắm được cấu trúc yêu cầu và phản hồi của Converse API.

* Hiểu được ảnh hưởng của các thông số Inference như Temperature, Top-p và Max Tokens đến kết quả sinh nội dung.

* Thực hành các nhiệm vụ xử lý văn bản:
    * Tóm tắt nội dung.
    * Phân loại văn bản.
    * Trích xuất thông tin.
    * Trả lời câu hỏi.
    * Sinh dữ liệu có cấu trúc JSON.

* Hiểu được khái niệm Multimodal AI và khả năng kết hợp dữ liệu văn bản với hình ảnh.

* Thực hành sử dụng mô hình AI để mô tả, phân loại và trích xuất đặc điểm của đối tượng trong hình ảnh.

* Nắm được các phương pháp Prompt Engineering cơ bản:
    * Zero-shot Prompting.
    * Few-shot Prompting.
    * Role-based Prompting.
    * Structured Output.

* Biết cách thiết kế Prompt phù hợp với yêu cầu xử lý và kiểm soát định dạng đầu ra của mô hình.

* Nhận biết được một số hạn chế của Generative AI như Hallucination, thiếu nhất quán và suy diễn ngoài dữ liệu đầu vào.

* Hiểu được khái niệm Embedding và phương thức biểu diễn dữ liệu dưới dạng vector:
    * Text Embedding.
    * Image Embedding.
    * Multimodal Embedding.

* Nắm được nguyên lý hoạt động của Semantic Search và Vector Search.

* Hiểu được vai trò của Cosine Similarity, Cosine Distance, Euclidean Distance và Dot Product trong việc đo lường độ tương đồng giữa các vector.

* Nắm được các khái niệm Vector Index, Query Vector, Top-K Retrieval và Metadata Filtering.

* Hiểu được chức năng của Amazon S3 Vectors và cách tổ chức dữ liệu:
    * Vector Bucket.
    * Vector Index.
    * Vector Key.
    * Vector Data.
    * Metadata.
    * Distance Metric.

* Hiểu được phương thức kết hợp Amazon Nova Multimodal Embeddings với S3 Vectors để hỗ trợ tìm kiếm dữ liệu bằng văn bản và hình ảnh.

* Bước đầu thực nghiệm Image-to-Image Search và Text-to-Image Search trên tập dữ liệu nhỏ.

* Xác định được các tiêu chí đánh giá cơ bản đối với hệ thống tìm kiếm hình ảnh dựa trên vector, bao gồm độ phù hợp, thứ hạng, Top-K Retrieval và thời gian xử lý.

* Nhận biết được những yếu tố ảnh hưởng đến chất lượng và hiệu năng tìm kiếm thông qua Embedding.

* Biết cách phác thảo kiến trúc tích hợp AI vào ứng dụng Serverless sử dụng:
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon Bedrock.
    * Amazon S3.
    * Amazon S3 Vectors.
    * Amazon DynamoDB.

* Đề xuất được một số ý tưởng Workshop ứng dụng AI/ML trên AWS, trong đó có hệ thống tìm kiếm và đối sánh đồ vật thất lạc bằng AI đa phương thức.

* Bước đầu đánh giá tính khả thi của các ý tưởng dựa trên tính thực tiễn, chi phí, độ phức tạp và thời gian triển khai.

* Hoàn thiện nền tảng kiến thức về AWS, Serverless, DevOps và AI/ML để chuẩn bị cho giai đoạn lựa chọn đề tài và triển khai Workshop nhóm trong tuần 8.