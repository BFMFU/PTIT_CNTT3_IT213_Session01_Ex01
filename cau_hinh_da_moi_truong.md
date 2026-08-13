# Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

Dựa trên yêu cầu của bài toán (chuyển đổi linh hoạt giữa Ollama ở local và Gemini qua OpenRouter ở cloud mà không sửa mã nguồn Java), **Phương án B** là phương án tối ưu và chính xác nhất.

Dưới đây là chi tiết phân tích.

---

## 1. Phương án tối ưu: Phương án B

**Lý do lựa chọn (Dựa trên cơ chế Spring Profiles, tính đóng gói và dễ bảo trì):**

*   **Tận dụng chuẩn cơ chế Spring Profiles:** Spring Boot sử dụng cơ chế Profile (`application-{profile}.properties`) để cô lập và thay đổi cấu hình dựa trên môi trường chạy ứng dụng. Phương án B thực hiện đúng triết lý này bằng cách tách biệt cấu hình thành `application-local.properties` (dành cho Development/Testing) và `application-cloud.properties` (dành cho Staging/Production).
*   **Tránh xung đột Bean (NoUniqueBeanDefinitionException):** Khi dùng cấu hình tách rời như vậy, tại một thời điểm hệ thống chỉ load cấu hình của Profile được kích hoạt (`local` hoặc `cloud`). Do đó, tính năng auto-configuration của Spring AI sẽ chỉ khởi tạo **duy nhất một bean `ChatModel`** (hoặc `OllamaChatModel` hoặc `OpenAiChatModel`). Trong mã nguồn Java, lập trình viên có thể `@Autowired ChatModel` một cách dễ dàng và an toàn mà không lo lỗi nạp chồng hay xung đột Bean.
*   **Tính đóng gói và bảo mật cao:** Các biến môi trường nhạy cảm như `OPENROUTER_API_KEY` chỉ được load khi ở môi trường `cloud`, không xuất hiện trong profile `local`. Điều này giảm thiểu nguy cơ rò rỉ cấu hình hệ thống thật (Production) khi đang phát triển (Development).
*   **Dễ bảo trì và mở rộng:** Sau này, nếu có thêm các môi trường khác (như `test`, `qa`), nhà phát triển chỉ cần tạo thêm các file properties tương ứng mà hoàn toàn không cần tác động vào mã nguồn Java.

---

## 2. Phân tích các hạn chế và lỗi kỹ thuật của các phương án còn lại

### Phương án A (Gộp chung cấu hình)
*   **Lỗi kỹ thuật - Xung đột Bean (Nạp chồng ChatModel):** Khi tất cả cấu hình của cả `Ollama` và `OpenAI` được đặt trong cùng file `application.properties`, Spring AI auto-configuration sẽ đọc thấy cả 2 cấu hình này đều hợp lệ. Kết quả là nó sẽ cố gắng khởi tạo cùng lúc 2 Bean: `OllamaChatModel` và `OpenAiChatModel`. Nếu mã nguồn của bạn có đoạn `@Autowired ChatModel chatModel`, Spring sẽ văng lỗi `NoUniqueBeanDefinitionException` vì tìm thấy nhiều hơn 1 Bean phù hợp mà không biết nên tiêm (inject) Bean nào.
*   **Kém bảo mật và dư thừa kết nối:** Ở môi trường local, ứng dụng vẫn nạp các thuộc tính cấu hình của môi trường Cloud (API key, base URL), đôi khi có thể dẫn đến việc ứng dụng khởi tạo ngầm các connection pool hoặc check API key lãng phí tài nguyên và tiềm ẩn nguy cơ bảo mật.

### Phương án C (Tự thiết lập key cấu hình riêng)
*   **Lỗi kỹ thuật - Sai key cấu hình chuẩn:** Các Starter của Spring AI (`spring-ai-ollama-spring-boot-starter`, `spring-ai-openai-spring-boot-starter`) hoạt động theo nguyên tắc *Convention over Configuration*, nghĩa là chúng lắng nghe các properties key có sẵn như `spring.ai.ollama.base-url` hay `spring.ai.openai.base-url`. Ở phương án C, cấu hình sử dụng các key sai chuẩn như `spring.ai.ollama.url`, `spring.ai.openai.url`. Do sai key, auto-configuration của Spring AI sẽ không nhận diện được và không thể khởi tạo được Bean tương ứng.
*   **Vi phạm yêu cầu "Không sửa đổi mã nguồn Java":** Phương án C sử dụng key tự chế là `spring.ai.active-model-type=ollama`. Spring Boot mặc định không hiểu property này dùng để làm gì. Để property này hoạt động, lập trình viên bắt buộc phải tự viết thêm các class Java đánh dấu `@ConditionalOnProperty(name = "spring.ai.active-model-type", havingValue = "ollama")` hoặc phải viết thêm code để đọc giá trị này nhằm quyết định inject mô hình nào. Điều này trực tiếp đi ngược lại yêu cầu của đề bài là **không cần sửa đổi bất kỳ dòng mã nguồn Java nào**.
