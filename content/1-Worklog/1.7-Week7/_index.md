---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Acquire foundational knowledge of Artificial Intelligence, Machine Learning, Deep Learning, and Generative AI.
* Explore the AWS AI/ML service ecosystem and its practical use cases.
* Understand the functions and differences between Amazon SageMaker AI and Amazon Bedrock.
* Explore Foundation Models, Amazon Nova models, and Amazon Bedrock Runtime.
* Practice using AI models for text processing, image analysis, and image captioning.
* Learn about Multimodal AI and Prompt Engineering techniques.
* Understand Embeddings, Vector Search, and similarity measurement methods.
* Explore Amazon S3 Vectors for vector data storage and retrieval.
* Experiment with text-based and image-based search and propose workshop ideas using AWS AI services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Develop a learning and research plan for AWS AI/ML services in Week 8. <br> - Learn and differentiate between fundamental concepts: <br>&emsp; + Artificial Intelligence (AI). <br>&emsp; + Machine Learning (ML). <br>&emsp; + Deep Learning (DL). <br>&emsp; + Generative AI (GenAI). <br> - Explore Supervised Learning, Unsupervised Learning, and Reinforcement Learning. <br> - Learn the machine learning development lifecycle and differentiate between Training and Inference. <br> - Explore AI application areas, including NLP, Computer Vision, Speech Recognition, and Semantic Search. <br> - Explore AWS AI/ML services: <br>&emsp; + Amazon SageMaker AI. <br>&emsp; + Amazon Bedrock. <br>&emsp; + Amazon Rekognition. <br>&emsp; + Amazon Comprehend and Amazon Textract. <br>&emsp; + Amazon Polly, Amazon Transcribe, and Amazon Lex. <br> - Compare Amazon SageMaker AI and Amazon Bedrock in terms of customization, infrastructure management, deployment methods, and costs. <br> - Explore the Amazon Bedrock Console, Regions, IAM permissions, and model availability. | 11/16/2026 | 11/16/2026 | [Artificial Intelligence](https://aws.amazon.com/what-is/artificial-intelligence/) <br> [Amazon Bedrock vs SageMaker AI](https://aws.amazon.com/compare/bedrock-and-sagemaker/) <br> [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html) |
| 3 | - Learn about Foundation Models and Large Language Models (LLMs). <br> - Explore Prompt, Token, Context Window, Inference, Fine-tuning, and Hallucination concepts. <br> - Explore Amazon Nova model categories supporting text, images, and embeddings. <br> - Learn about Amazon Bedrock Runtime and its APIs: <br>&emsp; + InvokeModel API. <br>&emsp; + Converse API. <br>&emsp; + ConverseStream API. <br> - Explore inference parameters: Temperature, Top-p, Max Tokens, and Stop Sequences. <br> - **AI model invocation practice:** <br>&emsp; + Verify Region, Model Availability, and IAM permissions. <br>&emsp; + Prepare Python and AWS SDK (Boto3). <br>&emsp; + Initialize a Bedrock Runtime Client. <br>&emsp; + Construct prompts and invoke Amazon Nova models using the Converse API. <br>&emsp; + Experiment with text summarization, classification, information extraction, and question answering. <br>&emsp; + Request structured JSON responses. <br>&emsp; + Modify prompts and inference parameters to compare results. <br> - Review token usage, response latency, and common invocation errors. <br> - Explore cost optimization methods when using Foundation Models. | 11/17/2026 | 11/17/2026 | [Amazon Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) <br> [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| 4 | - Explore Multimodal AI and its ability to process text, images, audio, and video. <br> - Learn about image understanding tasks: <br>&emsp; + Image Classification. <br>&emsp; + Object Detection. <br>&emsp; + Image Captioning. <br>&emsp; + Visual Question Answering. <br> - Compare Amazon Rekognition with Amazon Nova image understanding and captioning capabilities. <br> - Explore image preparation methods using Bytes, Base64, and Amazon S3 references for supported models. <br> - **Image analysis and captioning practice:** <br>&emsp; + Prepare sample images of common personal belongings. <br>&emsp; + Submit images and prompts to AI models through Bedrock Runtime. <br>&emsp; + Request object names, categories, colors, and recognizable visual features. <br>&emsp; + Experiment with image classification using predefined object categories. <br> - Explore Prompt Engineering techniques, including Zero-shot, Few-shot, Role-based Prompting, and Structured Output. <br> - **Prompt optimization practice:** <br>&emsp; + Add instructions for identifying specific visual characteristics. <br>&emsp; + Restrict descriptions to observable information. <br>&emsp; + Request structured JSON outputs. <br>&emsp; + Compare output quality and consistency across prompt versions. <br> - Conduct a preliminary evaluation and identify limitations of AI image analysis. | 11/18/2026 | 11/18/2026 | [Amazon Nova Multimodal Understanding](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-nova.html) <br> [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/labels.html) <br> [Prompt Engineering](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html) |
| 5 | - Learn about Embeddings and numerical vector representations of data. <br> - Differentiate between Text Embeddings, Image Embeddings, and Multimodal Embeddings. <br> - Explore Amazon Nova Multimodal Embeddings and supported search use cases: <br>&emsp; + Text-to-Text Search. <br>&emsp; + Image-to-Image Search. <br>&emsp; + Text-to-Image Search. <br>&emsp; + Image-to-Text Search. <br> - Learn about Vector Dimensions and similarity measurement methods: <br>&emsp; + Cosine Similarity and Cosine Distance. <br>&emsp; + Euclidean Distance. <br>&emsp; + Dot Product. <br> - Differentiate between Keyword Search and Semantic Search. <br> - Explore Vector Index, Query Vector, Nearest Neighbor Search, Top-K Retrieval, and Metadata Filtering. <br> - **Embedding practice:** <br>&emsp; + Prepare sample texts and images. <br>&emsp; + Submit text inputs to Amazon Nova Multimodal Embeddings. <br>&emsp; + Inspect returned vector data types and dimensions. <br>&emsp; + Study image embedding generation and cosine similarity calculation methods. <br> - Explore Amazon S3 Vectors components: <br>&emsp; + Vector Bucket and Vector Index. <br>&emsp; + Vector Key, Vector Data, and Metadata. <br>&emsp; + Distance Metric. <br> - Study vector creation, storage, querying, and deletion operations. <br> - Outline a semantic search architecture integrating Amazon Bedrock, Amazon S3, and S3 Vectors. | 11/19/2026 | 11/19/2026 | [Amazon Nova Embeddings](https://docs.aws.amazon.com/nova/latest/userguide/nova-embeddings.html) <br> [Nova Multimodal Embeddings](https://docs.aws.amazon.com/ai/responsible-ai/nova-multimodal-embeddings/overview.html) <br> [S3 Vector Indexes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-indexes.html) |
| 6 | - Review Amazon Nova, Multimodal Embeddings, and Amazon S3 Vectors. <br> - Prepare a small experimental dataset containing images of personal belongings and corresponding textual descriptions. <br> - **Image embedding generation and storage experiments:** <br>&emsp; + Prepare images and generate embeddings for each image. <br>&emsp; + Associate identifiers and metadata with vectors. <br>&emsp; + Explore Vector Bucket and Vector Index configurations. <br>&emsp; + Select appropriate vector dimensions and Cosine Distance. <br> - **Vector Search experiments:** <br>&emsp; + Image-to-Image Search using similar images. <br>&emsp; + Text-to-Image Search using textual descriptions. <br>&emsp; + Generate query embeddings and rank results by similarity. <br>&emsp; + Evaluate whether target objects appear in Top-K results. <br>&emsp; + Experiment with different viewing angles and query expressions. <br> - Define evaluation criteria, including relevance, result ranking, Top-K Retrieval, processing time, and consistency. <br> - Analyze factors affecting search quality. <br> - Explore a serverless AI architecture integrating API Gateway, Lambda, Bedrock, S3, S3 Vectors, and DynamoDB. <br> - **Propose workshop ideas:** <br>&emsp; + Multimodal AI-powered image search and matching system. <br>&emsp; + Lost-and-found system using images and textual descriptions. <br>&emsp; + Automated image classification and labeling application. <br>&emsp; + Document information extraction and retrieval system. <br>&emsp; + Question-answering chatbot. <br> - Conduct a preliminary feasibility assessment based on practical value, implementation complexity, estimated costs, required time, and demo development potential. <br> - Review AWS resources, summarize acquired knowledge, and complete the Week 8 Worklog. | 11/20/2026 | 11/20/2026 | [Nova Multimodal Embeddings](https://docs.aws.amazon.com/ai/responsible-ai/nova-multimodal-embeddings/overview.html) <br> [S3 Vector Index](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-create-index.html) <br> [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/) |

### Week 7 Achievements:

* Acquired foundational knowledge and differentiated between Artificial Intelligence, Machine Learning, Deep Learning, and Generative AI.

* Understood the machine learning development lifecycle, from data collection and preprocessing to model training, evaluation, deployment, and inference.

* Gained an understanding of the functions and use cases of AWS AI/ML services:
    * Amazon SageMaker AI.
    * Amazon Bedrock.
    * Amazon Rekognition.
    * Amazon Comprehend.
    * Amazon Textract.
    * Amazon Polly.
    * Amazon Transcribe.
    * Amazon Lex.

* Differentiated between Amazon SageMaker AI and Amazon Bedrock and learned how to select suitable services based on application requirements.

* Understood Foundation Models, Large Language Models, and the capabilities of pretrained models.

* Became familiar with the Amazon Nova model ecosystem and its text processing, image understanding, and embedding capabilities.

* Learned how to interact with AI models using Amazon Bedrock Runtime and AWS SDK for Python (Boto3).

* Understood the request and response structures of the Converse API.

* Learned how inference parameters such as Temperature, Top-p, and Max Tokens influence generated outputs.

* Practiced common text processing tasks:
    * Text Summarization.
    * Text Classification.
    * Information Extraction.
    * Question Answering.
    * Structured JSON Output Generation.

* Understood Multimodal AI and its ability to combine textual and visual information.

* Practiced using AI models for image captioning, image classification, and visual feature extraction.

* Gained foundational knowledge of Prompt Engineering techniques:
    * Zero-shot Prompting.
    * Few-shot Prompting.
    * Role-based Prompting.
    * Structured Output.

* Learned how to design prompts according to processing requirements and control model output formats.

* Recognized limitations of Generative AI, including Hallucination, inconsistent responses, and unsupported inferences.

* Understood Embeddings and how data can be represented as numerical vectors:
    * Text Embedding.
    * Image Embedding.
    * Multimodal Embedding.

* Understood the operating principles of Semantic Search and Vector Search.

* Learned the roles of Cosine Similarity, Cosine Distance, Euclidean Distance, and Dot Product in measuring vector similarity.

* Gained an understanding of Vector Index, Query Vector, Top-K Retrieval, and Metadata Filtering concepts.

* Understood Amazon S3 Vectors and its core data organization components:
    * Vector Bucket.
    * Vector Index.
    * Vector Key.
    * Vector Data.
    * Metadata.
    * Distance Metric.

* Understood how Amazon Nova Multimodal Embeddings can be combined with S3 Vectors to support text-based and image-based retrieval.

* Conducted preliminary Image-to-Image Search and Text-to-Image Search experiments using a small dataset.

* Identified fundamental evaluation criteria for vector-based image retrieval systems, including relevance, ranking, Top-K Retrieval, and processing time.

* Recognized factors that influence embedding-based retrieval quality and performance.

* Learned how to outline a serverless AI application architecture integrating:
    * Amazon API Gateway.
    * AWS Lambda.
    * Amazon Bedrock.
    * Amazon S3.
    * Amazon S3 Vectors.
    * Amazon DynamoDB.

* Proposed several workshop ideas using AWS AI/ML services, including a multimodal AI-powered lost-and-found matching system.

* Conducted an initial feasibility assessment based on practical value, estimated costs, implementation complexity, and development time.

* Established foundational knowledge of AWS, Serverless Architecture, DevOps, and AI/ML in preparation for group workshop topic selection and implementation in Week 9.