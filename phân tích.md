Đáp án: Phương án B
Vì sao phương án B là lựa chọn tối ưu nhất?

Phương án B là một ví dụ điển hình của Iterative Prompting (Prompt lặp) hiệu quả vì nó phản hồi trực tiếp vào kết quả AI đã sinh ra trước đó và chỉ rõ:

Vấn đề hiện tại
Nguyên nhân kỹ thuật
Mục tiêu tối ưu
Thuật toán mong muốn
Ràng buộc đầu ra

Prompt:

"Hàm fib đệ quy trên có độ phức tạp O(2N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

Phân tích theo các thành phần Prompt
1. Xác định rõ vấn đề

Prompt chỉ rõ:

Hàm fib đệ quy gây treo hệ thống khi n = 50

AI hiểu rằng vấn đề cần xử lý là:

Hiệu năng
Không phải lỗi cú pháp
Không phải lỗi logic
2. Chỉ rõ nguyên nhân kỹ thuật

Prompt nêu:

Độ phức tạp O(2N)

(Về mặt học thuật, Fibonacci đệ quy cổ điển có độ phức tạp gần O(2ⁿ), nhưng ý của đề là thuật toán tăng theo hàm mũ.)

Điều này giúp AI biết chính xác:

Đang tối ưu thuật toán
Không phải chỉ refactor code
3. Chỉ định thuật toán cần dùng

Prompt yêu cầu:

Dynamic Programming
- Tabulation
  hoặc
- Memoization

AI không cần đoán:

Có dùng vòng lặp không?
Có dùng cache không?
Có dùng công thức khác không?
4. Đưa ra mục tiêu định lượng

Prompt quy định:

Time Complexity: O(N)
Space Complexity: O(1) hoặc O(N)

Đây là mục tiêu đo được và kiểm chứng được.

5. Có ràng buộc bảo toàn API

Prompt yêu cầu:

Giữ nguyên kiểu trả về long

Giúp tránh trường hợp AI đổi sang:

BigInteger
double
int

làm ảnh hưởng code hiện có.

Vì sao phương án A chưa đạt yêu cầu?
Prompt A

"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Ưu điểm
Có phản hồi cho AI.
Có đề cập tới vấn đề hiệu năng.
Nhược điểm
Không chỉ rõ nguyên nhân

AI không biết:

Chậm do đệ quy?
Chậm do I/O?
Chậm do bộ nhớ?
Chậm do database?
Không chỉ định thuật toán

AI có thể chọn:

Dynamic Programming
Matrix Exponentiation
Fast Doubling
Parallel Computing

Kết quả khó kiểm soát.

Không có mục tiêu độ phức tạp

AI có thể tối ưu từ:

O(2ⁿ)
↓
O(n²)

và vẫn cho rằng đã "tối ưu".

Không có ràng buộc kỹ thuật

AI có thể đổi:

long

sang:

BigInteger

hoặc thay đổi API.

Kết luận

Prompt A quá mơ hồ, kết quả phụ thuộc vào suy đoán của AI.

Vì sao phương án C chưa đạt yêu cầu?
Prompt C

"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Sai hướng tối ưu

Vấn đề cốt lõi là:

Thuật toán đệ quy có độ phức tạp hàm mũ

Không phải:

Thiếu đa luồng
Parallel không giải quyết được độ phức tạp

Ví dụ:

Fib(50)

vẫn phải tính hàng triệu lời gọi hàm lặp lại.

Cho dù:

parallelStream()
ForkJoinPool

thì bản chất thuật toán vẫn gần:

O(2ⁿ)
Stream API không phù hợp

Fibonacci là bài toán:

Dynamic Programming

không phải:

Collection Processing

Việc ép dùng Stream API thường:

Khó đọc hơn
Tốn overhead
Không tối ưu bằng DP
Có thể còn chậm hơn

Với các giá trị n không quá lớn:

Parallel overhead > lợi ích thu được

nên chương trình có thể chậm hơn phiên bản vòng lặp thông thường.

So sánh ba phương án
Tiêu chí	A	B	C
Xác định đúng nguyên nhân	
Chỉ rõ thuật toán cần dùng
Có mục tiêu độ phức tạp	
Có ràng buộc kỹ thuật	
Giải quyết tận gốc vấn đề	
Phù hợp Iterative Prompting	
Kết luận

Đáp án đúng: B

Vì đây là phương án duy nhất:

Phân tích đúng nguyên nhân hiệu năng.
Chỉ định rõ kỹ thuật Dynamic Programming (Tabulation/Memoization).
Đặt mục tiêu độ phức tạp O(N).
Có ràng buộc kỹ thuật cụ thể (giữ nguyên kiểu trả về long).
Thể hiện đúng tinh thần Iterative Prompting: dựa trên kết quả trước đó để hướng AI cải tiến từng bước thay vì yêu cầu mơ hồ.