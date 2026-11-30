# DeepAgentHarness Demo

Tài liệu và notebook thực hành các tính năng cốt lõi của framework **LangChain `deepagents`**.

## Cấu trúc thư mục

```text
DeepAgentHarness/
├── DemoDeepAgent.ipynb          # Notebook demo các tính năng của Deep Agent
├── memories/
│   └── AGENTS.md                # File lưu memory dài hạn cho Agent
├── skills/
│   └── findleader/
│       └── SKILL.md             # Skill mẫu hướng dẫn tìm trưởng phòng Ban AI
├── test_ban_ai.txt              # Dữ liệu mẫu dùng cho skill findleader
├── test.txt                     # File mẫu dùng để test đọc/ghi của Backend & Subagent
└── .env                         # Biến môi trường cấu hình LLM (không push lên Git)
```

## Nội dung chính trong `DemoDeepAgent.ipynb`

1. **Tạo Agent cơ bản:** Khởi tạo `ChatOpenAI` từ biến môi trường và tạo agent bằng `create_deep_agent`.
2. **Execution Environment (Môi trường thực thi):**
   - **Backend & Custom Tool:** Dùng `LocalShellBackend` kết hợp custom tool `search_weather` để gọi hàm ngoài và thao tác tệp.
   - **Permission:** Dùng `FilesystemPermission` để chặn thao tác ghi (`mode="deny"`) trên đường dẫn chỉ định.
   - **Code Interpreter:** Tích hợp `CodeInterpreterMiddleware` (`langchain_quickjs`) để chạy code JavaScript trong sandbox.
3. **Context (Ngữ cảnh):**
   - **Skills:** Nạp thư mục `skills/` để agent thực hiện tác vụ theo hướng dẫn trong `SKILL.md`.
   - **Memory:** Cấu hình `memory` trỏ tới `memories/AGENTS.md` để agent chủ động ghi nhớ thông tin người dùng.
4. **Delegation (Ủy quyền Subagent):**
   - Khai báo subagent dạng `dict` trực tiếp trong `subagents=[...]`.
   - Đóng gói một agent độc lập có backend riêng thành `CompiledSubAgent`.

## Cài đặt & Chạy thử

### 1. Cài thư viện cần thiết

```bash
pip install deepagents langchain-openai langchain-quickjs python-dotenv
```

### 2. Tạo file `.env`

Tạo file `.env` ở thư mục gốc của project (không commit file này lên Git):

```env
OPENAI_MODEL=your-model-name
OPENAI_API_KEY=your-api-key
OPENAI_BASE_URL=https://your-base-url/v1
```

### 3. Chạy Notebook

Mở `DemoDeepAgent.ipynb` và chạy tuần tự từng cell.

> **Lưu ý:** Tham số `root_dir` trong các `LocalShellBackend` / `FilesystemBackend` đang trỏ tới đường dẫn cục bộ (`C:\Users\Admin\Documents\BkavIntern`). Hãy cập nhật lại đường dẫn này nếu bạn chạy trên máy khác.
