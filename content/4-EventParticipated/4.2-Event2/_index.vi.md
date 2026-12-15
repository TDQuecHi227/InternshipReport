---
title: "Event 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài Thu Hoạch Sự Kiện: "AWS re:Invent Watch and Build Party 2026"

### 1. Thông tin chung

* **Tên sự kiện:** AWS re:Invent Watch and Build Party
* **Đơn vị tổ chức:** AWS Study Group (TP. Hồ Chí Minh)
* **Hình thức:** Offline (tổ chức trực tiếp theo nhóm, quét mã QR nhận đề bài, thực hành mini hackathon và trao quà tại sự kiện)
* **Ngày & Thời gian:** 05/12/2026 | 09:00 – 12:00
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Vai trò trong sự kiện:** Người tham dự / Thành viên nhóm thi

---

### 2. Mục đích của sự kiện

* Giới thiệu nhanh về công cụ **Kiro** (và Kiro CLI) cùng các cập nhật mới tại AWS re:Invent để người tham gia nắm bắt và áp dụng ngay trong buổi sự kiện.
* Phổ biến tư duy phát triển phần mềm mới với AI (**AI-DLC** – AI-Driven Development Lifecycle) nhằm rút ngắn thời gian và công sức xây dựng sản phẩm so với quy trình truyền thống.
* Tổ chức mini hackathon thực chiến trong giới hạn tài nguyên (**50 credit miễn phí** khi đăng nhập bằng Google) để rèn luyện chiến thuật chọn model và tối ưu chi phí khi xây dựng ứng dụng hoàn chỉnh (frontend, backend, API đơn giản triển khai trên tài khoản AWS Free Tier).
* Khuyến khích làm việc nhóm (tối thiểu 2 người/nhóm) để tạo ra sản phẩm có giá trị thực tế, đóng gói thành artifact trên **GitHub** và chia sẻ lên **LinkedIn** hoặc **AWS Builder Center**.

---

### 3. Danh sách diễn giả

* **Anh Tịnh** – AWS Community Builder *(Diễn giả chia sẻ và demo về Kiro, Kiro CLI và AI-DLC)*

---

### 4. Nội dung nổi bật

#### Phần 1: Chia sẻ & Demo về Kiro, Kiro CLI và AI-DLC (Diễn giả: Anh Tịnh)
* **Từ SDLC truyền thống đến AI-DLC:** Ôn lại quy trình phát triển phần mềm truyền thống (planning, requirement analysis, design, implementation, testing, deployment, maintenance) vốn đòi hỏi đội ngũ lớn và thời gian dài. Mô hình **AI-DLC** của AWS vận hành theo vòng lặp: AI đề xuất kế hoạch hoặc tác vụ, con người phê duyệt (approve) hoặc phản hồi để AI điều chỉnh và thực thi tiếp cho đến khi đạt kết quả.
* **Tổng quan về Kiro & Kiro CLI:** Kiro tích hợp nhiều mô hình AI (Claude, ChatGPT và các model của Amazon) và hỗ trợ kết nối từ xa—có thể để máy tính chạy ở nhà 24/7 và dùng điện thoại kết nối vào Kiro CLI để giao việc mọi lúc.
* **Cơ chế Harness & Chuyển đổi công cụ linh hoạt:** **Harness** là lớp công cụ và môi trường điều phối model AI làm việc hiệu quả hơn. Tính năng Harness trong Kiro cho phép chuyển đổi giữa các công cụ hoặc tài khoản khác nhau (ví dụ khi hết 50 credit có thể chuyển sang Claude Code hoặc local model qua OpenCode) mà vẫn giữ nguyên phiên làm việc (session) hiện tại, đồng thời hỗ trợ thiết lập kết nối MCP (như Figma) ngay trong khung chat.
* **Kirobot (Personal Digital Assistant – PDA) và Quản lý Context / Memory:** Khi chat quá dài trên một session đơn lẻ, *context window* dễ bị nén (khoảng 70%) gây mất thông tin hoặc tốn token. **Kirobot** đóng vai trò như Project Manager (PDA), tự động tạo nhiều session con độc lập để xử lý song song việc research, clone code hay viết bài mà không làm nhiễu ngữ cảnh chính, đồng thời lưu **Memory (Lesson Learned / Experience)** với độ tin cậy 50%–100% cho các dự án sau.

#### Phần 2: Mini Hackathon – Thực hành "Build" với 50 Credit
* **Chuẩn bị & Thiết lập:** Người tham gia quét 3 mã QR trên màn chiếu gồm: (1) GitHub repository chuẩn bị sẵn file Markdown, skill (như vẽ sơ đồ kiến trúc) và quy trình cho Kiro; (2) Quy tắc hackathon; (3) Form nộp bài, kèm hướng dẫn chọn *workspace* và các chế độ chạy Normal, Read-only hoặc YOLO.
* **Thử thách giới hạn tài nguyên:** Các nhóm xây dựng ứng dụng full-stack (frontend, backend, API đơn giản, có thể deploy lên tài khoản AWS miễn phí) trong giới hạn **50 credit**, mô phỏng bài toán thực tế khi ngân sách tài nguyên có hạn.
* **Demo thực chiến:** Ban tổ chức demo trực tiếp kịch bản giao toàn bộ tác vụ đọc đề, clone repository, khởi tạo dự án và soạn bài đăng LinkedIn cho Kirobot tự động điều phối các session con chạy song song.

#### Phần 3: Nộp bài, Đánh giá & Quay số may mắn (Lucky Draw)
* **Yêu cầu đầu ra (Artifacts):** Mỗi nhóm nộp một form gồm link GitHub repository (mã nguồn frontend, backend, hạ tầng) và link bài viết trên LinkedIn (hoặc AWS Builder Center) kèm ảnh selfie hoặc sơ đồ kiến trúc cùng hashtag `AWS reinvent 2026 watch and build party Hồ Chí Minh City`.
* **Tổng kết & Trao thưởng:** Chương trình ghi nhận **51 bài nộp** trước khi chốt danh sách quay thưởng; ban tổ chức chạy trò chơi đua vịt trao quà (bình nước, áo, nón, túi) cho các nhóm trúng giải, còn kết quả chấm điểm chuyên môn được thông báo qua email sau sự kiện.

---

### 5. Bài học rút ra & Ứng dụng thực tế

1. **Áp dụng quy trình AI-DLC (Human-in-the-loop):** Thiết lập vòng lặp để AI đề xuất kế hoạch, con người kiểm duyệt từng bước rồi mới triển khai giúp đảm bảo chất lượng và rút ngắn thời gian phát triển sản phẩm trên AWS.
2. **Tối ưu Context Window và chi phí vận hành AI:** Tách các tác vụ độc lập (tìm hiểu tài liệu, viết code, soạn báo cáo) ra các session riêng biệt như Kirobot giúp tránh tràn ngữ cảnh, giảm lượng token tiêu thụ và tận dụng tốt ngân sách credit giới hạn.
3. **Tận dụng Harness và MCP để linh hoạt công cụ:** Kết hợp công cụ ngoài (như Figma qua MCP) cùng khả năng chuyển đổi model/môi trường giữ nguyên phiên giúp cả nhóm nhanh chóng hiện thực hóa ý tưởng thành sản phẩm chạy trên AWS.
4. **Chuẩn hóa cách đóng gói dự án và chia sẻ cộng đồng:** Mọi dự án thực hành trên AWS nên được đóng gói đầy đủ mã nguồn frontend, backend và hạ tầng trên GitHub, kèm sơ đồ kiến trúc và bài viết giới thiệu trên LinkedIn hoặc AWS Builder Center.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in sự kiện AWS re:Invent Watch and Build Party](/images/4-EventParticipated/event2-checkin.png)
