# IELTS Mock: Web thi thử Reading & Listening trên máy tính (dự án vừa làm vừa học)

## Mục tiêu

Làm một trang web mô phỏng **giao diện thi IELTS trên máy tính** cho 2 kỹ năng Reading và Listening. Ai cũng dùng được qua link công khai, không cần đăng nhập. Mọi dữ liệu (bài đang làm, lịch sử điểm) lưu **trên trình duyệt của người dùng** (`localStorage`).

Mục tiêu quan trọng không kém: qua dự án này, bạn học được **JavaScript từ đầu, Git/GitHub, test tự động, deploy tự động (CI/CD), và React**.

**Thành công nghĩa là:**
- Sau khoảng 1 tháng (5–10 giờ/tuần) có bản Reading online đầu tiên, có link để gửi bạn bè.
- Bạn **tự gõ** phần lớn code và giải thích được từng phần mình viết.
- Mỗi lần `git push`, test tự chạy rồi web tự cập nhật.

## Thông tin môi trường & lựa chọn đã chốt

| Chủ đề | Lựa chọn |
|---|---|
| Trình độ hiện tại | Biết một ít HTML/CSS, chưa học JavaScript |
| Người dùng | Bạn và người khác, không đăng nhập, lưu trên máy họ (`localStorage`) |
| Nguồn đề | Tự viết hoặc nhờ AI soạn theo format IELTS, audio tạo bằng text-to-speech |
| Giao diện | Giống thi thật: chia đôi màn hình, đồng hồ đếm ngược, thanh chuyển câu, audio chỉ nghe 1 lần không tua |
| Dạng câu hỏi (bản đầu) | Trắc nghiệm 1 đáp án · True/False/Not Given (+ Yes/No/Not Given) · Điền từ |
| Kết quả | Chấm tự động, quy ra band, xem lại từng câu, **giải thích + tô sáng vị trí đáp án** trong bài đọc/transcript, lưu lịch sử |
| Công cụ khi thi | Flag câu để xem lại · Tự lưu bài đang làm · Highlight đoạn văn |
| Reading | **Cả Academic và General Training** (mỗi đề ghi rõ loại, bảng quy đổi band riêng) |
| Cách học | AI giải thích & giao việc nhỏ kèm gợi ý, **bạn tự gõ**, AI review và sửa cùng bạn |
| Học thêm | Git & GitHub · Deploy tự động (CI/CD) · Test tự động |
| Công nghệ | **Phương án A: JS thuần trước, React sau** |
| Công cụ & thư mục | Đã cài VS Code, Git, Node.js; đã có tài khoản GitHub; thư mục dự án: `c:\Users\ADMIN\Desktop\Dự án cá nhân\ielts-mock` |

## Các phương án đã cân nhắc

- **A. JS thuần trước, React sau (đã chọn).** Học nền tảng JS bằng cách tự làm trang thi Reading. Khi app bắt đầu rối thì chuyển sang React + Vite. Dữ liệu đề (JSON) và hàm chấm điểm giữ nguyên, chỉ viết lại phần giao diện.
- B. JS thuần đến cuối: ít khái niệm, nhưng app lớn dần sẽ khó quản lý và bạn không học được framework.
- C. React ngay từ đầu: phải học JS và React cùng lúc nên dễ ngợp.

## Những quyết định kiến trúc đề xuất

1. **Không có server, không có database.** Web là các file tĩnh, đề thi lưu dạng file JSON nằm trong code. Lý do: miễn phí, deploy đơn giản, đủ cho mọi tính năng đã chọn.
2. **Deploy lên GitHub Pages bằng GitHub Actions.** Tự viết file quy trình "chạy test → build → deploy" để hiểu CI/CD thật sự thay vì để nền tảng khác làm ngầm.
3. **Audio tạo sẵn thành file mp3** (dự kiến dùng `edge-tts`, miễn phí, có giọng Anh/Úc/Mỹ) thay vì để trình duyệt tự đọc. Lý do: giọng đọc giống nhau trên mọi máy, và chặn tua được giống thi thật. Sẽ chốt lại ở Chặng 5.
4. **Test bằng Vitest**, bắt đầu với các hàm chấm điểm vì đây là phần dễ test nhất và sai thì hậu quả lớn nhất.
5. **Thêm dòng miễn trừ** "Không liên kết với IELTS / British Council / IDP" ở chân trang, vì "IELTS" là nhãn hiệu đã đăng ký. Không dùng đề Cambridge hay đề có bản quyền trên web công khai.
6. **Hạn chế của `localStorage`:** người dùng xóa dữ liệu trình duyệt hoặc đổi máy thì mất lịch sử. Bản đầu chấp nhận điều này. Sau này có thể thêm nút xuất/nhập file.

## Kiến trúc & Cấu trúc dữ liệu

### Cấu trúc dữ liệu một đề (JSON)

Đây là phần ổn định xuyên suốt dự án: giao diện đổi từ JS thuần sang React, nhưng cấu trúc này giữ nguyên.

```json
{
  "id": "academic-reading-01",
  "module": "reading",
  "variant": "academic",
  "title": "Academic Reading Practice 1",
  "durationMinutes": 60,
  "parts": [
    {
      "title": "Passage 1",
      "audio": null,
      "paragraphs": [
        { "id": "p1-A", "label": "A", "text": "The honeybee has long been..." }
      ],
      "groups": [
        {
          "type": "tfng",
          "instruction": "Do the following statements agree with the information given in the passage?",
          "questions": [
            {
              "number": 1,
              "text": "Honeybees were first domesticated in Egypt.",
              "answer": "NOT GIVEN",
              "explanation": "Đoạn A chỉ nói ong được nuôi từ lâu, không nói ở đâu.",
              "evidence": { "paragraphId": "p1-A", "quote": "has long been kept by humans" }
            }
          ]
        },
        {
          "type": "completion",
          "instruction": "Complete the sentences. Write NO MORE THAN TWO WORDS.",
          "wordLimit": 2,
          "questions": [
            {
              "number": 5,
              "text": "Bees communicate using a ____.",
              "answer": ["waggle dance", "dance"],
              "explanation": "...",
              "evidence": { "paragraphId": "p1-C", "quote": "..." }
            }
          ]
        },
        {
          "type": "mcq",
          "instruction": "Choose the correct letter, A, B, C or D.",
          "questions": [
            {
              "number": 9,
              "text": "...",
              "options": ["A ...", "B ...", "C ...", "D ..."],
              "answer": "B",
              "explanation": "...",
              "evidence": { "paragraphId": "p1-D", "quote": "..." }
            }
          ]
        }
      ]
    }
  ]
}
```

- `type`: `"mcq"` | `"tfng"` | `"ynng"` | `"completion"`.
- Câu điền từ: `answer` là một mảng các đáp án được chấp nhận. Khi chấm thì bỏ qua khác biệt chữ hoa/thường và khoảng trắng thừa, câu trả lời vượt `wordLimit` thì tính sai.
- Listening dùng cùng cấu trúc: `module: "listening"`, mỗi part có `audio: "audio/listening-01-part1.mp3"`, còn `paragraphs` chứa transcript, nên phần tô sáng vị trí đáp án dùng chung code với Reading.
- Tô sáng vị trí đáp án: tìm chuỗi `quote` trong đoạn có id `paragraphId` rồi bọc nó bằng `<mark>`.

### Bảng quy đổi band (số câu đúng trên 40 → band)

Lưu thành dữ liệu trong `scoring.js` và có test riêng.

| Band | Listening | Academic Reading | General Reading |
|---|---|---|---|
| 9 | 39–40 | 39–40 | 40 |
| 8.5 | 37–38 | 37–38 | 39 |
| 8 | 35–36 | 35–36 | 37–38 |
| 7.5 | 32–34 | 33–34 | 36 |
| 7 | 30–31 | 30–32 | 34–35 |
| 6.5 | 26–29 | 27–29 | 32–33 |
| 6 | 23–25 | 23–26 | 30–31 |
| 5.5 | 18–22 | 19–22 | 27–29 |
| 5 | 16–17 | 15–18 | 23–26 |
| 4.5 | 13–15 | 13–14 | 19–22 |
| 4 | 10–12 | 10–12 | 15–18 |

Đề ngắn (chưa đủ 40 câu, dùng khi luyện tập) chỉ hiện số câu đúng, không quy ra band.

### Cấu trúc thư mục (giai đoạn JS thuần)

```
ielts-mock/
├── index.html            # danh sách đề + lịch sử
├── exam.html             # màn hình làm bài
├── result.html           # kết quả + xem lại
├── css/style.css
├── js/
│   ├── scoring.js        # hàm thuần: chấm điểm, quy band (có test)
│   ├── storage.js        # đọc/ghi localStorage
│   ├── exam.js           # render đề, timer, flag, autosave
│   └── result.js
├── data/
│   ├── index.json        # danh sách đề
│   └── tests/*.json
├── audio/*.mp3
├── tests/scoring.test.js
├── docs/                 # thiết kế & theo dõi tiến độ
├── package.json          # thêm từ Chặng 3 (Vitest)
└── .github/workflows/deploy.yml
```

## Lộ trình (5–10 giờ/tuần)

Mỗi chặng kết thúc bằng một bản chạy được và đã deploy.

| Chặng | Thời gian | Bạn làm ra | Bạn học được |
|---|---|---|---|
| **0. Chuẩn bị & deploy "Hello"** | Tuần 1 | Repo GitHub, trang Hello online qua GitHub Pages | VS Code, Git (`add/commit/push`), Node.js, GitHub Pages |
| **1. Khung màn hình thi** | Tuần 1–2 | Giao diện chia đôi, thanh câu hỏi, đồng hồ đếm ngược chạy thật | CSS Flexbox/Grid. JS: biến, hàm, `if`, DOM, sự kiện, `setInterval` |
| **2. Hiện đề từ JSON** | Tuần 2–3 | Một đề ngắn (1 passage, ~13 câu, 3 dạng) hiện từ JSON, gom câu trả lời | Object, mảng, vòng lặp, `fetch`, `async/await`, module JS |
| **3. Chấm điểm + test** | Tuần 3 | `scoring.js` có test đầy đủ | Hàm thuần, `npm`, Vitest, viết test trước (TDD) |
| **4. Kết quả, lưu trữ, CI/CD → v1 online** | Tuần 4 | Trang kết quả có giải thích và tô sáng đáp án, flag câu, tự lưu bài, lịch sử. Push là tự test và deploy | `localStorage`, `JSON.stringify/parse`, GitHub Actions (YAML) |
| **5. Listening (JS thuần)** | Tuần 5–6 | 4 part, audio phát 1 lần không tua, transcript ở trang kết quả | Thẻ `<audio>`, sự kiện media, tạo mp3 bằng TTS |
| **6. Chuyển sang React + Vite** | Tuần 7–9 | Toàn bộ app viết lại bằng component, dùng lại JSON và `scoring.js` | Component, props, state, `useEffect`, Vite build, router |
| **7. Highlight bài đọc** | Tuần 9–10 | Bôi chọn để highlight, lưu lại khi tải lại trang | Selection/Range API, cập nhật state phức tạp |
| **8. Đề đầy đủ** | Song song từ Chặng 4 | Ít nhất 1 đề Academic Reading, 1 đề General Reading, 1 đề Listening, mỗi đề đủ 40 câu | Quy trình soạn đề bằng AI, test kiểm tra file JSON hợp lệ |

**Để sau (không làm trong bản đầu):** Matching, chọn nhiều đáp án, Map/Diagram labelling, ghi chú (notes), chỉnh cỡ chữ, thời gian chuyển đáp án cuối Listening, đăng nhập + database, TypeScript, tên miền riêng.

## Kiểm tra kết quả

### Tự động
- `npm test` (từ Chặng 3): test `scoring.js` (chuẩn hóa chữ hoa/thường, khoảng trắng, nhiều đáp án chấp nhận, vượt giới hạn số từ, TFNG/YNNG, ranh giới trong 3 bảng band).
- Test kiểm tra mọi file trong `data/tests/` đúng cấu trúc: số câu liên tục từ 1, câu nào cũng có `answer`, và `quote` thật sự có trong đoạn văn tương ứng.
- GitHub Actions: test fail thì **không deploy**.

### Thử bằng tay (mỗi chặng)
- Mở link GitHub Pages trên máy và điện thoại, làm hết một đề, rồi nộp bài.
- Đang làm thì tải lại trang: câu trả lời và thời gian vẫn còn.
- Listening: không tua hay tạm dừng được audio.
- Trang kết quả: bấm một câu sai thì thấy giải thích, và đoạn chứa đáp án được tô sáng.
