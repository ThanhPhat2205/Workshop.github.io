---

title: "AgentForge Deep Dive – Day 1"
date: 2026-07-21
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
----------------------

# AgentForge Deep Dive – Day 1

## 1. Giới thiệu về sự kiện

**AgentForge Deep Dive** là chương trình workshop tập trung vào việc tìm hiểu và xây dựng các hệ thống **Agentic AI** có khả năng ứng dụng trong các môi trường thực tế. Nội dung của chương trình xoay quanh **Amazon Bedrock AgentCore**, đồng thời kết hợp giữa kiến thức nền tảng và các bài thực hành trực tiếp.

![Tổng quan sự kiện](/images/4-EventParticipated/4.1-Event1/02_event.jpg)

*Poster sự kiện AgentForge Deep Dive*

Điểm khác biệt giữa một chatbot thông thường và AI Agent nằm ở khả năng thực hiện nhiệm vụ. Chatbot chủ yếu tiếp nhận câu hỏi và đưa ra câu trả lời dựa trên nội dung được cung cấp, trong khi Agent có thể phân tích mục tiêu, xây dựng kế hoạch, lựa chọn công cụ, truy xuất thông tin và thực hiện các hành động cần thiết để hoàn thành nhiệm vụ.

![Giới thiệu sự kiện AgentForge Deep Dive](/images/4-EventParticipated/4.1-Event1/01-agentforge-introduction.png)

*Các diễn giả giới thiệu nội dung của AgentForge Deep Dive*

Chương trình được xây dựng theo hướng học kết hợp giữa **lý thuyết và thực hành**. Người tham dự được giới thiệu các khái niệm quan trọng về Agentic AI, sau đó trực tiếp chuẩn bị môi trường, xây dựng Agent và tìm hiểu cách triển khai Agent trên nền tảng AWS.

## 2. Nội dung tổng thể của chương trình

AgentForge Deep Dive được triển khai trong ba ngày, với nội dung được mở rộng dần từ kiến thức nền tảng đến triển khai, tối ưu hóa và bảo mật hệ thống Agent.

### Day 1 – Làm quen với Agentic AI

Ngày đầu tiên tập trung vào những kiến thức nền tảng và các thành phần cốt lõi của Amazon Bedrock AgentCore, bao gồm:

* Tổng quan về Agentic AI và cách một AI Agent hoạt động.
* Làm quen với Amazon Bedrock AgentCore.
* Tìm hiểu AgentCore Runtime, Gateway và Identity.
* Xây dựng một AI Agent đơn giản.
* Kết nối Agent với công cụ và các nguồn dữ liệu bên ngoài.
* Làm quen với quy trình triển khai Agent trên AWS.

### Day 2 – Bổ sung khả năng cho Agent

Theo chương trình được giới thiệu, ngày thứ hai tập trung vào các thành phần giúp Agent hoạt động hiệu quả hơn trong môi trường thực tế:

* AgentCore Memory.
* AgentCore Evaluations.
* AgentCore Observability.
* AgentCore Registry.
* AgentCore Tools.
* Theo dõi và đánh giá hiệu suất Agent.
* Sử dụng bộ nhớ để cải thiện khả năng cá nhân hóa.

### Day 3 – DevOps và bảo mật

Ngày cuối cùng mở rộng sang các vấn đề liên quan đến vận hành và bảo vệ hệ thống Agent:

* Ứng dụng AgentCore trong các quy trình DevOps.
* Thiết kế và xây dựng Agentic System.
* Sử dụng AgentCore Policy để kiểm soát việc gọi công cụ.
* Thực hiện các bài lab nâng cao.

Trong thời gian tham gia chương trình, em tập trung hoàn thành **Day 1**. Vì vậy, các nội dung của Day 2 và Day 3 chủ yếu được ghi nhận thông qua phần giới thiệu về roadmap của chương trình và chưa được em thực hành trực tiếp.

# 3. Kiến thức nền tảng về Agentic AI

## 3.1. Khái niệm Agentic AI

Agentic AI có thể được hiểu là một hệ thống sử dụng trí tuệ nhân tạo để thực hiện nhiệm vụ với một mức độ tự chủ nhất định. Thay vì chỉ tạo ra câu trả lời cho một prompt, Agent có thể phân tích yêu cầu, xác định các bước cần thực hiện, sử dụng công cụ và tiếp tục xử lý cho đến khi đạt được mục tiêu.

Một quy trình điển hình có thể bắt đầu từ việc người dùng cung cấp mục tiêu. Agent sau đó phân tích yêu cầu, xác định thông tin cần thiết, lựa chọn công cụ phù hợp và thực hiện từng bước để tạo ra kết quả cuối cùng.

Tuy nhiên, mức độ tự chủ của Agent cần được cân nhắc dựa trên từng bài toán. Đối với các tác vụ đơn giản, việc sử dụng một Agent hoàn toàn tự chủ có thể không cần thiết. Ngược lại, với những nhiệm vụ phức tạp, khả năng lập kế hoạch và sử dụng nhiều công cụ sẽ mang lại nhiều lợi ích hơn.

## 3.2. Cấu trúc cơ bản của một AI Agent

Một AI Agent thường được xây dựng từ nhiều thành phần phối hợp với nhau:

* **Goal:** Xác định nhiệm vụ hoặc mục tiêu cần hoàn thành.
* **LLM:** Đóng vai trò xử lý ngôn ngữ, suy luận và đưa ra quyết định.
* **Tools:** Cung cấp khả năng tương tác với API, dịch vụ hoặc hệ thống khác.
* **Memory:** Lưu trữ thông tin và ngữ cảnh cần thiết.
* **Data:** Cung cấp dữ liệu phục vụ quá trình xử lý.
* **Actions:** Các thao tác mà Agent được phép thực hiện.
* **Observability:** Theo dõi hoạt động và trạng thái của hệ thống.
* **Guardrails:** Đặt ra giới hạn nhằm kiểm soát hành vi của Agent.
* **User Interaction:** Cung cấp phương thức để người dùng giao tiếp với Agent.

Qua nội dung này, em nhận thấy một mô hình ngôn ngữ chỉ là một phần trong toàn bộ hệ thống AI Agent. Để một Agent có thể được triển khai trong thực tế, cần kết hợp thêm nhiều thành phần khác như công cụ, dữ liệu, bộ nhớ, quyền truy cập và các cơ chế giám sát.

## 3.3. Các mức độ tự chủ của AI

Một nội dung đáng chú ý trong buổi workshop là việc phân chia hệ thống AI theo mức độ tự chủ:

1. **Simple Assistants:** Thực hiện các yêu cầu đơn giản, thường chỉ cần một bước xử lý.
2. **Deterministic Agents:** Hoạt động dựa trên quy trình hoặc kế hoạch đã được định nghĩa.
3. **Autonomous Agents:** Có khả năng tự xây dựng kế hoạch và xử lý các nhiệm vụ gồm nhiều bước.
4. **Agentic Virtual Workers:** Có khả năng phối hợp giữa nhiều Agent và thực hiện các nhiệm vụ trong thời gian dài.

Việc lựa chọn mức độ tự chủ không nên chỉ dựa vào khả năng công nghệ. Yêu cầu nghiệp vụ, mức độ quan trọng của tác vụ, rủi ro và khả năng kiểm soát cũng là những yếu tố cần được xem xét.

## 3.4. Agent Loop

Một Agent thường hoạt động theo một vòng lặp thay vì chỉ thực hiện một lần suy luận.

Với **Strands Agents**, quy trình cơ bản có thể được mô tả như sau:

1. Người dùng cung cấp yêu cầu cho Agent.
2. Agent chuyển thông tin cần thiết đến mô hình.
3. Mô hình phân tích yêu cầu và xác định hành động cần thực hiện.
4. Nếu cần, mô hình lựa chọn một công cụ phù hợp.
5. Agent thực thi công cụ.
6. Kết quả được trả lại cho mô hình để tiếp tục xử lý.
7. Agent lặp lại quá trình nếu cần thêm thông tin hoặc hành động.
8. Khi nhiệm vụ hoàn thành, Agent tạo kết quả cuối cùng cho người dùng.

Điều này giúp em hiểu rõ hơn về sự khác biệt giữa AI Agent và một chatbot đơn giản. Agent có thể thực hiện nhiều vòng xử lý, sử dụng công cụ và dựa vào kết quả của các bước trước để quyết định bước tiếp theo.

# 4. Amazon Bedrock AgentCore

## 4.1. Vai trò của môi trường vận hành Agent

Một AI Agent khi chỉ chạy trong môi trường phát triển vẫn chưa đáp ứng được đầy đủ các yêu cầu của một hệ thống thực tế. Khi triển khai cho người dùng, Agent cần có khả năng:

* Thực thi mã nguồn.
* Kết nối với mô hình AI.
* Gọi API và các công cụ bên ngoài.
* Truy cập dữ liệu hoặc Knowledge Base.
* Quản lý ngữ cảnh và bộ nhớ.
* Kiểm soát quyền truy cập.
* Theo dõi hoạt động và lỗi.
* Đáp ứng khi số lượng yêu cầu tăng.

**Amazon Bedrock AgentCore** cung cấp một tập hợp các thành phần giúp giải quyết những nhu cầu trên, từ việc chạy Agent đến quản lý danh tính, công cụ, bộ nhớ và khả năng quan sát.

![Amazon Bedrock AgentCore](/images/4-EventParticipated/4.1-Event1/agentcore.png)

*Các thành phần chính của Amazon Bedrock AgentCore*

Một số thành phần được giới thiệu trong workshop gồm:

* **AgentCore Runtime:** Cung cấp môi trường để triển khai và chạy Agent.
* **AgentCore Gateway:** Kết nối Agent với API và các công cụ bên ngoài.
* **AgentCore Identity:** Quản lý danh tính và xác thực.
* **AgentCore Memory:** Hỗ trợ lưu trữ và sử dụng ngữ cảnh.
* **AgentCore Observability:** Theo dõi hoạt động của Agent.
* **AgentCore Evaluations:** Đánh giá chất lượng và hiệu quả của Agent.
* **AgentCore Registry:** Quản lý các Agent và tài nguyên liên quan.
* **AgentCore Policy:** Kiểm soát các quyền và hành động của Agent.
* **Browser và Code Interpreter:** Cung cấp thêm khả năng tương tác với trình duyệt và thực thi mã.

## 4.2. AgentCore Runtime

AgentCore Runtime là thành phần cung cấp môi trường để triển khai và vận hành mã nguồn của Agent.

Agent có thể được đóng gói và triển khai vào Runtime, sau đó nhận yêu cầu và xử lý trong môi trường được quản lý. Điều này giúp tách phần logic của Agent khỏi cơ sở hạ tầng cần thiết để vận hành nó.

Runtime hỗ trợ nhiều phương thức giao tiếp như:

* **HTTP:** Phù hợp với mô hình request/response truyền thống.
* **MCP:** Cho phép Agent tương tác với các công cụ thông qua Model Context Protocol.
* **A2A:** Hỗ trợ giao tiếp giữa các Agent.
* **AG-UI:** Hỗ trợ kết nối giữa Agent và giao diện người dùng.

Việc hỗ trợ nhiều giao thức giúp Runtime có thể được sử dụng trong nhiều kiến trúc khác nhau, từ một Agent đơn lẻ cho đến các hệ thống gồm nhiều Agent và nhiều công cụ.

## 4.3. AgentCore Identity

Khi một Agent cần truy cập tài nguyên bên ngoài, vấn đề xác thực và phân quyền trở nên rất quan trọng. AgentCore Identity hỗ trợ xác định danh tính mà Agent sử dụng khi truy cập các tài nguyên đó.

Trong workshop, em được giới thiệu một số phương thức xác thực như:

* AWS Credentials và chữ ký SigV4.
* OAuth 2.0 giữa các dịch vụ.
* OAuth 2.0 khi Agent hoạt động thay mặt người dùng.
* Amazon Cognito cho quá trình xác thực người dùng.

Cách tiếp cận này giúp hạn chế việc lưu trực tiếp thông tin đăng nhập trong mã nguồn và cho phép kiểm soát quyền truy cập của Agent một cách rõ ràng hơn.

## 4.4. AgentCore Gateway

AgentCore Gateway đóng vai trò trung gian giữa Agent và các công cụ hoặc API mà Agent cần sử dụng.

Gateway có thể kết nối với nhiều loại tài nguyên, chẳng hạn:

* REST API được mô tả bằng OpenAPI.
* AWS Lambda.
* MCP Server.
* Công cụ nội bộ.
* API bên ngoài sử dụng API Key hoặc OAuth.

Gateway kết hợp với AgentCore Identity để xử lý thông tin xác thực và quyền truy cập. Nhờ đó, Agent có thể sử dụng các dịch vụ bên ngoài mà không cần đưa trực tiếp thông tin nhạy cảm vào mã nguồn.

# 5. Thực hành Hands-on Lab

Sau phần lý thuyết, em được chuyển sang phần **Hands-on Lab** để áp dụng những kiến thức vừa học vào một bài toán cụ thể.

Bài thực hành sử dụng **Kiro** để hỗ trợ quá trình phát triển và áp dụng phương pháp **vibe coding**, trong đó người phát triển mô tả yêu cầu bằng ngôn ngữ tự nhiên và sử dụng AI để hỗ trợ tạo mã nguồn, giải thích cấu trúc cũng như xử lý các vấn đề phát sinh.

Mục tiêu chính của bài lab là xây dựng một **Returns & Refunds Assistant** sử dụng **Strands Agents** kết hợp với **Amazon Bedrock AgentCore**.

## 5.1. Chuẩn bị môi trường

Trước khi bắt đầu, môi trường phát triển cần được cài đặt và cấu hình một số công cụ:

| Công cụ       | Phiên bản tối thiểu | Vai trò                                |
| ------------- | ------------------: | -------------------------------------- |
| Node.js       |                 20+ | Chạy CLI và các công cụ sử dụng npm    |
| Python        |               3.12+ | Phát triển Agent và Lambda handler     |
| AgentCore CLI |            Mới nhất | Khởi tạo, kiểm thử và triển khai Agent |
| AWS CDK       |                  V2 | Khai báo và triển khai hạ tầng         |
| uv            |            Mới nhất | Quản lý package và môi trường Python   |
| AWS CLI       |                  V2 | Làm việc với tài nguyên AWS            |
| Kiro          |             Phù hợp | Hỗ trợ lập trình bằng AI               |

Sau khi cài đặt, người tham dự cần kiểm tra phiên bản của các công cụ để bảo đảm môi trường đáp ứng yêu cầu của bài lab.

Thông tin xác thực AWS cũng được cấu hình để Agent có thể tương tác với các dịch vụ cần thiết. Trong quá trình thực hành, các thông tin như Access Key, Secret Access Key và Session Token cần được bảo vệ, không đưa trực tiếp vào mã nguồn hoặc repository.

## 5.2. Kiro và phương pháp vibe coding

Kiro được sử dụng như một công cụ hỗ trợ trong quá trình xây dựng ứng dụng. Thay vì phải bắt đầu toàn bộ dự án bằng cách viết từng phần mã nguồn thủ công, người dùng có thể mô tả yêu cầu và để AI hỗ trợ triển khai các bước ban đầu.

Một số công việc Kiro có thể hỗ trợ gồm:

* Tạo cấu trúc project.
* Sinh mã nguồn ban đầu.
* Đề xuất package cần sử dụng.
* Giải thích chức năng của mã nguồn.
* Hỗ trợ tìm và sửa lỗi.
* Đề xuất prompt cho Agent.
* Hướng dẫn cách chạy và kiểm thử ứng dụng.

Qua thực hành, em nhận thấy phương pháp này có thể rút ngắn đáng kể thời gian tạo prototype. Tuy nhiên, mã nguồn do AI sinh ra vẫn cần được kiểm tra trước khi sử dụng. Người phát triển phải hiểu được logic, kiểm tra các dependency, xác nhận quyền truy cập và đặc biệt tránh đưa thông tin nhạy cảm vào prompt hoặc repository.

## 5.3. Xây dựng Returns & Refunds Assistant

Sau khi hoàn thành bước chuẩn bị, em tiến hành xây dựng một AI Assistant có nhiệm vụ hỗ trợ các tình huống liên quan đến **trả hàng và hoàn tiền**.

Luồng xử lý cơ bản gồm:

1. Người dùng gửi câu hỏi hoặc mô tả trường hợp cần hỗ trợ.
2. Ứng dụng chuyển nội dung đến Agent.
3. Agent sử dụng mô hình thông qua Amazon Bedrock.
4. Mô hình phân tích yêu cầu và xác định cách phản hồi.
5. Agent trả kết quả về giao diện hoặc terminal.
6. Người dùng có thể tiếp tục đặt câu hỏi để duy trì phiên tương tác.

Ví dụ, người dùng có thể mô tả một sản phẩm muốn trả lại hoặc yêu cầu tìm hiểu điều kiện hoàn tiền. Agent sẽ phân tích nội dung dựa trên hướng dẫn đã được cấu hình và đưa ra phản hồi tương ứng.

Qua bài thực hành, em có cơ hội quan sát rõ hơn cách một Agent nhận yêu cầu, xử lý thông tin và tạo phản hồi thay vì chỉ sử dụng mô hình ngôn ngữ theo cách truyền thống.

# 6. Những nhận thức về việc sử dụng AI trong phát triển phần mềm

Một trong những nội dung em thấy có tính ứng dụng cao là việc sử dụng AI để hỗ trợ lập trình.

Trong quá trình thực hành, AI có thể hỗ trợ nhiều công việc khác nhau như:

* Sinh mã nguồn mẫu.
* Giải thích những đoạn code chưa quen thuộc.
* Đề xuất cấu trúc project.
* Tìm nguyên nhân của lỗi.
* Hỗ trợ viết tài liệu.
* Đề xuất các bước triển khai.
* Chuyển yêu cầu tự nhiên thành các tác vụ kỹ thuật.

Điều này cho thấy AI có thể trở thành một công cụ hỗ trợ hiệu quả trong quá trình phát triển phần mềm, đặc biệt ở giai đoạn xây dựng prototype hoặc xử lý những công việc lặp lại.

Tuy nhiên, em cũng nhận thấy việc phụ thuộc hoàn toàn vào AI có thể dẫn đến những vấn đề nếu người phát triển không kiểm tra kết quả. Vì vậy, AI nên được xem là **công cụ hỗ trợ**, còn việc đánh giá kiến trúc, kiểm tra mã nguồn, bảo mật và quyết định cuối cùng vẫn cần do người phát triển thực hiện.

# 7. Kết quả đạt được

Sau khi hoàn thành nội dung **Day 1 – AgentForge Deep Dive**, em đã đạt được một số kết quả sau:

* Nắm được khái niệm và đặc điểm cơ bản của Agentic AI.
* Hiểu sự khác nhau giữa chatbot truyền thống và AI Agent.
* Biết các thành phần thường có trong một hệ thống Agent.
* Hiểu các mức độ tự chủ của Agent và cách lựa chọn mức độ phù hợp.
* Hiểu được Agent Loop và quá trình Agent phối hợp với mô hình và công cụ.
* Làm quen với Amazon Bedrock AgentCore.
* Hiểu vai trò của Runtime, Gateway và Identity.
* Biết cách Agent có thể kết nối với API và các công cụ bên ngoài.
* Làm quen với Strands Agents và AgentCore CLI.
* Hoàn thành việc chuẩn bị môi trường phát triển cho bài lab.
* Sử dụng Kiro để hỗ trợ quá trình xây dựng ứng dụng.
* Thực hành xây dựng Returns & Refunds Assistant.
* Có thêm kinh nghiệm trong việc sử dụng AI để hỗ trợ phát triển phần mềm.
* Nhận thức rõ hơn về tầm quan trọng của việc kiểm tra mã nguồn và bảo mật khi sử dụng các công cụ AI.

Nhìn chung, Day 1 của AgentForge Deep Dive giúp em có cái nhìn thực tế hơn về cách xây dựng một hệ thống AI Agent thay vì chỉ sử dụng mô hình ngôn ngữ để tạo câu trả lời. Đặc biệt, việc kết hợp giữa **Strands Agents**, **Amazon Bedrock AgentCore** và các công cụ hỗ trợ lập trình bằng AI giúp em hiểu rõ hơn về quy trình từ xây dựng Agent đến chuẩn bị cho việc triển khai trong môi trường thực tế.
