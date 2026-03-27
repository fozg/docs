# Đề Xuất Tính Năng: AI Gợi Ý Tên Món Ăn

## 1. Tổng Quan

### 1.1 Mục Đích

Phát triển tính năng AI thông minh giúp gợi ý tên món ăn phù hợp dựa trên:

- **Nguyên liệu** (ingredients)
- **Công thức nấu ăn** (recipes/cooking methods)
- **Tone giọng mong muốn** (expected tone - được chọn từ UI)

### 1.2 Giá Trị Mang Lại

- Tiết kiệm thời gian sáng tạo tên món cho nhà hàng
- Tạo tên món hấp dẫn, phù hợp với phong cách thương hiệu
- Đa dạng hóa cách đặt tên món ăn với nhiều phong cách khác nhau

---

## 2. Yêu Cầu Chức Năng

### 2.1 Input (Đầu Vào)

Hệ thống hỗ trợ **2 chế độ nhập liệu**:

#### **Mode 1: Nhập Đơn Lẻ (Single Input)**

##### A. Nguyên Liệu (Ingredients)

```
- Danh sách nguyên liệu chính: ["tôm", "bơ", "tỏi", "ớt"]
- Nguyên liệu phụ (optional): ["húng quế", "chanh"]
- Định dạng: text input hoặc multi-select
```

##### B. Công Thức Nấu Ăn (Recipe/Method)

```
- Phương pháp chế biến: "chiên", "nướng", "hấp", "xào"
- Mô tả ngắn gọn: "Tôm xào bơ tỏi với ớt và húng quế"
- Định dạng: textarea hoặc select + text
```

##### C. Tone Giọng (Expected Tone)

Người dùng chọn từ dropdown/radio buttons:

| Tone                    | Mô Tả                         | Ví Dụ Tên Món                 |
| ----------------------- | ----------------------------- | ----------------------------- |
| **Truyền Thống**        | Tên gọi cổ điển, gần gũi      | "Tôm Rang Bơ Tỏi"             |
| **Hiện Đại/Trendy**     | Phong cách trẻ trung, thu hút | "Golden Garlic Butter Shrimp" |
| **Cao Cấp/Fine Dining** | Sang trọng, tinh tế           | "Prawn à la Provence"         |
| **Vui Tươi/Playful**    | Sáng tạo, hài hước            | "Tôm Bơ Đột Phá"              |
| **Miêu Tả**             | Tập trung vào cảm giác        | "Tôm Bơ Tỏi Thơm Lừng"        |
| **Tối Giản**            | Ngắn gọn, đơn giản            | "Butter Shrimp"               |

#### **Mode 2: Nhập Hàng Loạt (Batch Input)**

##### D. Upload File Excel/CSV

**Định dạng file được chấp nhận:**
- `.xlsx` (Excel 2007+)
- `.csv` (UTF-8 encoding)

**Cấu trúc file template:**

| Column A          | Column B             | Column C         |
| ----------------- | -------------------- | ---------------- |
| **ingredients**   | **recipe**           | **tone**         |
| tôm, bơ, tỏi, ớt | Xào bơ tỏi          | fine-dining      |
| gà, nấm, kem      | Hầm kem nấm          | traditional      |
| bò, rượu vang     | Hầm rượu vang đỏ    | modern           |
| ...               | ...                  | ...              |

**Giới hạn:**
- Tối đa: 100 món/file
- Dung lượng: Max 5MB
- Mỗi row = 1 món ăn

**Xử lý lỗi:**
- Nếu row nào thiếu dữ liệu → Skip và ghi log
- Nếu tone không hợp lệ → Sử dụng "modern" làm default
- File sai format → Hiển thị lỗi chi tiết

### 2.2 Output (Đầu Ra)

#### **Single Mode Output:**

AI sẽ trả về **5-8 tên món** được sắp xếp theo độ phù hợp:

```json
{
  "status": "success",
  "suggestions": [
    {
      "name": "Tôm Bơ Tỏi Provence",
      "confidence": 0.95,
      "explanation": "Kết hợp yếu tố truyền thống VN và tinh tế Pháp",
      "language": "vi-fr",
      "style": "fine-dining"
    },
    {
      "name": "Garlic Butter Prawns",
      "confidence": 0.92,
      "explanation": "Tên quốc tế, dễ hiểu, phổ biến",
      "language": "en",
      "style": "modern"
    }
  ]
}
```

#### **Batch Mode Output:**

##### Option 1: Synchronous (< 20 món)
Trả về ngay kết quả đầy đủ:

```json
{
  "status": "success",
  "total": 3,
  "processed": 3,
  "failed": 0,
  "processing_time_ms": 8450,
  "results": [
    {
      "row_id": 1,
      "input": {
        "ingredients": "tôm, bơ, tỏi, ớt",
        "recipe": "Xào bơ tỏi",
        "tone": "fine-dining"
      },
      "suggestions": [
        {"name": "Prawn à la Provence", "confidence": 0.96},
        {"name": "Crevettes Butter Garlic", "confidence": 0.93}
      ]
    }
  ]
}
```

##### Option 2: Asynchronous (> 20 món)
Trả về job_id để polling:

```json
{
  "status": "processing",
  "job_id": "batch_abc123xyz",
  "total": 100,
  "estimated_time_seconds": 180,
  "status_url": "/api/batch/status/batch_abc123xyz"
}
```

User sẽ poll status endpoint để nhận kết quả:

```json
{
  "job_id": "batch_abc123xyz",
  "status": "completed",
  "progress": {
    "total": 100,
    "processed": 100,
    "failed": 2
  },
  "download_url": "/api/batch/download/batch_abc123xyz.xlsx"
}
```

---

## 3. Kiến Trúc Hệ Thống

### 3.1 Luồng Hoạt Động (Flow)

#### **Single Mode Flow:**

```mermaid
graph TD
    A[User Input] --> B{Validate Input}
    B -->|Invalid| C[Show Error Message]
    B -->|Valid| D[Prepare Prompt]

    D --> E[AI Processing]
    E --> F[GPT-4/Claude API]

    F --> G[Parse Response]
    G --> H{Quality Check}

    H -->|Low Quality| I[Retry with Adjusted Prompt]
    I --> F

    H -->|Good Quality| J[Format Results]
    J --> K[Cache Results]
    K --> L[Display to User]

    L --> M{User Action}
    M -->|Select Name| N[Save Selected]
    M -->|Regenerate| D
    M -->|Edit Tone| D
```

#### **Batch Mode Flow:**

```mermaid
graph TD
    A[Upload Excel/CSV] --> B[Parse File]
    B --> C{Validate File}
    C -->|Invalid Format| D[Show Error]
    C -->|Valid| E{Check Row Count}

    E -->|< 20 rows| F[Synchronous Processing]
    E -->|> 20 rows| G[Asynchronous Processing]

    F --> H[Loop Through Rows]
    H --> I[Process Row 1..N]
    I --> J[AI Call for Each Row]
    J --> K[Collect Results]
    K --> L[Generate Excel Output]
    L --> M[Return Results]

    G --> N[Create Job ID]
    N --> O[Queue Processing]
    O --> P[Return Job ID]
    P --> Q[Background Worker]
    Q --> R[Process Rows in Parallel]
    R --> S[Store Results in DB]
    S --> T[Generate Excel File]
    T --> U[User Polls Status]
    U --> V{Job Complete?}
    V -->|No| U
    V -->|Yes| W[Download Excel]

    M --> X[User Reviews]
    W --> X
    X --> Y{User Action}
    Y -->|Edit Row| Z[Regenerate Single Row]
    Y -->|Download| AA[Export to Excel]
    Y -->|Upload New File| A
```

### 3.2 Prompt Engineering Strategy

#### Template Cơ Bản:

```
Bạn là chuyên gia đặt tên món ăn sáng tạo.

NGUYÊN LIỆU: {ingredients}
CÔNG THỨC: {recipe_description}
TONE MONG MUỐN: {selected_tone}

Yêu cầu:
1. Đề xuất 8 tên món ăn phù hợp với tone "{selected_tone}"
2. Mỗi tên phải:
   - Phản ánh chính xác nguyên liệu chính
   - Phù hợp với phương pháp chế biến
   - Có tính độc đáo và thu hút
3. Đa dạng về ngôn ngữ (Tiếng Việt, English, kết hợp)
4. Sắp xếp theo độ phù hợp giảm dần

Output format: JSON với structure đã định nghĩa
```

### 3.3 Tech Stack Đề Xuất

#### Backend:

- **AI Model**:
  - Primary: OpenAI GPT-4 Turbo / Claude 4.5 Sonnet
  - Fallback: GPT-3.5 Turbo (cost optimization)
- **API Framework**: Node.js/Express hoặc Python/FastAPI
- **Cache**: Redis (cache kết quả 24h + batch job status)
- **Database**: PostgreSQL (lưu history + analytics + batch jobs)
- **File Processing**:
  - Excel: `xlsx` / `openpyxl` library
  - CSV: Native parser với UTF-8 encoding
  - File storage: AWS S3 / Azure Blob / Local storage
- **Batch Processing**:
  - Message Queue: Redis Queue (Bull/BullMQ) hoặc RabbitMQ
  - Background Workers: Node.js workers hoặc Celery (Python)
  - Job monitoring: Bull Board dashboard
  - Concurrent processing: 5-10 parallel AI calls
- **Rate Limiting**:
  - Per-user: 100 requests/hour (single), 5 batch jobs/hour
  - Global: 1000 AI calls/minute

#### Frontend:

- **UI Components**:
  - Ingredient input: Multi-select với autocomplete
  - Tone selector: Card-based selection với preview
  - Results display: Card grid với copy-to-clipboard
  - File upload: Drag-and-drop zone (react-dropzone)
  - Progress tracking: Real-time progress bar với polling
  - Excel export: SheetJS (xlsx) library
- **State Management**: React + Context API hoặc Zustand
- **File Handling**:
  - Upload validation client-side
  - Progress indicators cho batch processing
  - Download manager cho results

---

## 4. UI/UX Flow

### 4.1 Mode Selection

```
┌─────────────────────────────────────────┐
│  🍽️  AI Gợi Ý Tên Món Ăn               │
├─────────────────────────────────────────┤
│                                         │
│  Chọn chế độ làm việc:                 │
│                                         │
│  ┌─────────────┐  ┌─────────────┐     │
│  │  📝 Đơn Lẻ  │  │ 📊 Hàng Loạt│     │
│  │             │  │             │     │
│  │ Tạo tên cho │  │ Upload file │     │
│  │  1 món ăn   │  │ Excel/CSV   │     │
│  └─────────────┘  └─────────────┘     │
│                                         │
└─────────────────────────────────────────┘
```

### 4.2 Màn Hình Nhập Đơn Lẻ (Single Mode)

```
┌─────────────────────────────────────────┐
│  🍽️  AI Gợi Ý Tên Món Ăn               │
│  [📝 Đơn Lẻ] [📊 Hàng Loạt]           │
├─────────────────────────────────────────┤
│                                         │
│  1️⃣  NGUYÊN LIỆU                        │
│  ┌───────────────────────────────────┐ │
│  │ 🔍 Nhập nguyên liệu...            │ │
│  └───────────────────────────────────┘ │
│  [Tôm] [Bơ] [Tỏi] [Ớt] [+ Thêm]      │
│                                         │
│  2️⃣  CÔNG THỨC                          │
│  ┌───────────────────────────────────┐ │
│  │ Mô tả ngắn cách chế biến...       │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  3️⃣  CHỌN PHONG CÁCH                    │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐          │
│  │ 🏛️ │ │ ✨ │ │ 🎭 │ │ 😊 │          │
│  │Truyền│ │Hiện│ │Cao │ │Vui │          │
│  │Thống│ │Đại │ │Cấp │ │Tươi│          │
│  └────┘ └────┘ └────┘ └────┘          │
│                                         │
│       [🎯 Tạo Tên Món]                 │
└─────────────────────────────────────────┘
```

### 4.3 Màn Hình Upload File (Batch Mode)

```
┌─────────────────────────────────────────┐
│  🍽️  AI Gợi Ý Tên Món Ăn               │
│  [📝 Đơn Lẻ] [📊 Hàng Loạt]           │
├─────────────────────────────────────────┤
│                                         │
│  📊 XỬ LÝ HÀNG LOẠT                    │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │    📁 Kéo thả file vào đây        │ │
│  │        hoặc click để chọn         │ │
│  │                                   │ │
│  │  Định dạng: .xlsx, .csv           │ │
│  │  Dung lượng tối đa: 5MB           │ │
│  │  Tối đa: 100 món/file             │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  📥 [Tải Template Mẫu]                 │
│                                         │
│  ℹ️  Format file yêu cầu:              │
│  • Cột A: Nguyên liệu (VD: tôm, bơ)   │
│  • Cột B: Công thức (VD: xào bơ tỏi)  │
│  • Cột C: Tone (VD: fine-dining)      │
│                                         │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                         │
│  📄 File đã chọn:                      │
│  ✓ menu_mon_an.xlsx (23 món)          │
│     [❌ Xóa]                           │
│                                         │
│       [🚀 Bắt Đầu Xử Lý]              │
└─────────────────────────────────────────┘
```

### 4.4 Màn Hình Đang Xử Lý Batch

```
┌─────────────────────────────────────────┐
│  🍽️  AI Gợi Ý Tên Món Ăn               │
├─────────────────────────────────────────┤
│                                         │
│  ⚙️  ĐANG XỬ LÝ...                     │
│                                         │
│  ████████████░░░░░░░░  15/23 món       │
│                                         │
│  ✅ Đã hoàn thành: 15 món              │
│  ⏳ Đang xử lý: Món #16                │
│  ⏸️  Chờ xử lý: 8 món                  │
│                                         │
│  Thời gian ước tính: ~45 giây         │
│                                         │
│  [⏸️  Tạm Dừng] [❌ Hủy Bỏ]           │
└─────────────────────────────────────────┘
```

### 4.5 Màn Hình Kết Quả Đơn Lẻ

```
┌─────────────────────────────────────────┐
│  ✨ Gợi Ý Tên Món (8 kết quả)          │
├─────────────────────────────────────────┤
│                                         │
│  1. Tôm Bơ Tỏi Provence  ⭐⭐⭐⭐⭐     │
│     "Kết hợp tinh tế VN-Pháp"          │
│     [📋 Copy] [❤️ Save]                │
│                                         │
│  2. Golden Garlic Butter Shrimp  ⭐⭐⭐⭐│
│     "Tên quốc tế, thu hút"             │
│     [📋 Copy] [❤️ Save]                │
│                                         │
│  3. Tôm Rang Bơ Tỏi Ớt Hiểm  ⭐⭐⭐⭐    │
│     "Truyền thống với twist mới"       │
│     [📋 Copy] [❤️ Save]                │
│                                         │
│  ... (5 kết quả khác)                  │
│                                         │
│  [🔄 Tạo Lại] [⚙️ Điều Chỉnh]         │
└─────────────────────────────────────────┘
```

### 4.6 Màn Hình Kết Quả Batch

```
┌─────────────────────────────────────────────────────────────┐
│  ✨ Kết Quả Xử Lý Hàng Loạt                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📊 Tổng Quan: 23/23 món đã xử lý thành công              │
│  ⏱️  Thời gian: 1 phút 23 giây                            │
│                                                             │
│  [📥 Tải Xuống Excel] [📋 Copy All] [🔄 Xử Lý Lại]       │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                             │
│  #  Nguyên Liệu        Gợi Ý #1           Actions         │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│  1  Tôm, bơ, tỏi      Prawn à la Provence  [👁️] [✏️] [❤️] │
│  2  Gà, nấm, kem      Chicken Forestière   [👁️] [✏️] [❤️] │
│  3  Bò, rượu vang     Beef Bourguignon     [👁️] [✏️] [❤️] │
│  ... (20 món khác)                                         │
│                                                             │
│  [1] [2] [3] ... [5] →  (Pagination)                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘

* Click [👁️] để xem 8 gợi ý đầy đủ cho món đó
* Click [✏️] để chỉnh sửa/regenerate
* Click [❤️] để lưu vào favorites
```

### 4.7 Chi Tiết Một Món Trong Batch

```
┌─────────────────────────────────────────┐
│  📋 Chi Tiết Món #1                     │
│  ← Quay lại                             │
├─────────────────────────────────────────┤
│                                         │
│  Input:                                 │
│  • Nguyên liệu: Tôm, bơ, tỏi, ớt      │
│  • Công thức: Xào bơ tỏi              │
│  • Tone: Fine Dining                   │
│                                         │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                         │
│  8 Gợi Ý Tên Món:                      │
│                                         │
│  1. Prawn à la Provence  ⭐⭐⭐⭐⭐     │
│     [📋 Copy] [✅ Chọn]                │
│                                         │
│  2. Crevettes Butter Garlic  ⭐⭐⭐⭐   │
│     [📋 Copy] [✅ Chọn]                │
│                                         │
│  ... (6 gợi ý khác)                    │
│                                         │
│  [🔄 Tạo Lại Món Này]                  │
└─────────────────────────────────────────┘
```

---

## 5. Xử Lý Edge Cases

### 5.1 Nguyên Liệu Hiếm/Không Phổ Biến

```javascript
if (ingredient.isRare()) {
  prompt += `
  LƯU Ý: ${ingredient.name} là nguyên liệu đặc biệt.
  - Ưu tiên tên có yếu tố giải thích hoặc miêu tả
  - Tạo sự tò mò cho thực khách
  `;
}
```

### 5.2 Xung Đột Tone vs Recipe

```
Ví dụ: Tone "Cao Cấp" nhưng món "Mì Tôm Trứng"
→ AI sẽ elevate: "Ramen Garni aux Œufs et Crevettes"
```

### 5.3 Multi-language Support

- Tự động detect ngôn ngữ input
- Đề xuất tên theo tỉ lệ: 50% tiếng gốc, 30% English, 20% mix

---

## 6. Đánh Giá Chất Lượng

### 6.1 Metrics

| Metric                | Target | Measurement             |
| --------------------- | ------ | ----------------------- |
| **Response Time**     | < 3s   | API latency             |
| **Relevance Score**   | > 85%  | User feedback           |
| **Selection Rate**    | > 60%  | User chọn ít nhất 1 tên |
| **Regeneration Rate** | < 30%  | User click "Tạo Lại"    |

### 6.2 A/B Testing Plan

- **Test A**: GPT-4 với prompt engineering tối ưu
- **Test B**: Fine-tuned model trên dataset món ăn VN
- **Metric**: Selection rate + User satisfaction score

---

## 7. Risks & Mitigations

| Risk                             | Impact | Mitigation                                |
| -------------------------------- | ------ | ----------------------------------------- |
| AI generates inappropriate names | High   | Content filter + human review queue       |
| API rate limits exceeded         | Medium | Request throttling + fallback model       |
| Poor quality for rare cuisines   | Medium | Expand training data + user feedback loop |
| High cost overrun                | Medium | Aggressive caching + usage caps           |

---

## Phụ Lục A: Sample API Request/Response

### A.1 Single Mode API

**Endpoint:** `POST /api/v1/suggest/single`

**Request:**

```json
{
  "ingredients": ["tôm", "bơ", "tỏi", "ớt"],
  "recipe": "Tôm xào với bơ tỏi, thêm ớt và húng quế",
  "tone": "fine-dining",
  "language_preference": "mixed",
  "count": 8
}
```

**Response:**

```json
{
  "status": "success",
  "processing_time_ms": 2340,
  "suggestions": [
    {
      "id": "sugg_001",
      "name": "Crevettes à la Butter Garlic",
      "name_local": "Tôm Bơ Tỏi Kiểu Pháp",
      "confidence": 0.96,
      "explanation": "Tên kết hợp tinh tế giữa French fine dining và hương vị Việt",
      "language": "fr-vi",
      "style": "fine-dining",
      "tags": ["elegant", "international", "upscale"]
    },
    {
      "id": "sugg_002",
      "name": "Garlic Butter Prawn Delight",
      "confidence": 0.93,
      "explanation": "Tên hiện đại, dễ nhớ, phù hợp menu quốc tế",
      "language": "en",
      "style": "modern-casual",
      "tags": ["descriptive", "appetizing"]
    }
  ],
  "metadata": {
    "model_used": "gpt-4-turbo",
    "cached": false,
    "tokens_used": 450
  }
}
```

---

### A.2 Batch Mode API - Upload File

**Endpoint:** `POST /api/v1/suggest/batch`

**Request:** (multipart/form-data)

```
Content-Type: multipart/form-data

file: menu_dishes.xlsx
language_preference: mixed
suggestions_per_dish: 5
```

**Response (Synchronous - < 20 dishes):**

```json
{
  "status": "success",
  "mode": "sync",
  "total": 3,
  "processed": 3,
  "failed": 0,
  "processing_time_ms": 8450,
  "results": [
    {
      "row_id": 1,
      "input": {
        "ingredients": "tôm, bơ, tỏi, ớt",
        "recipe": "Xào bơ tỏi",
        "tone": "fine-dining"
      },
      "status": "success",
      "suggestions": [
        {
          "name": "Prawn à la Provence",
          "confidence": 0.96,
          "explanation": "Sang trọng, phong cách Pháp"
        },
        {
          "name": "Crevettes Butter Garlic",
          "confidence": 0.93,
          "explanation": "Tinh tế, quốc tế"
        }
      ]
    },
    {
      "row_id": 2,
      "input": {
        "ingredients": "gà, nấm, kem",
        "recipe": "Hầm kem nấm",
        "tone": "traditional"
      },
      "status": "success",
      "suggestions": [
        {
          "name": "Gà Hầm Nấm Kem",
          "confidence": 0.94
        }
      ]
    }
  ],
  "download_excel_url": "/api/v1/batch/download/batch_xyz123.xlsx"
}
```

**Response (Asynchronous - > 20 dishes):**

```json
{
  "status": "processing",
  "mode": "async",
  "job_id": "batch_abc123xyz",
  "total_dishes": 85,
  "estimated_time_seconds": 180,
  "status_url": "/api/v1/batch/status/batch_abc123xyz",
  "created_at": "2026-03-27T10:30:00Z"
}
```

---

### A.3 Batch Status Check

**Endpoint:** `GET /api/v1/batch/status/{job_id}`

**Response (Processing):**

```json
{
  "job_id": "batch_abc123xyz",
  "status": "processing",
  "progress": {
    "total": 85,
    "processed": 42,
    "failed": 1,
    "percent": 49.4
  },
  "estimated_remaining_seconds": 90,
  "updated_at": "2026-03-27T10:32:15Z"
}
```

**Response (Completed):**

```json
{
  "job_id": "batch_abc123xyz",
  "status": "completed",
  "progress": {
    "total": 85,
    "processed": 83,
    "failed": 2,
    "percent": 100
  },
  "processing_time_seconds": 172,
  "download_url": "/api/v1/batch/download/batch_abc123xyz.xlsx",
  "download_json_url": "/api/v1/batch/download/batch_abc123xyz.json",
  "expires_at": "2026-03-28T10:30:00Z",
  "completed_at": "2026-03-27T10:32:52Z"
}
```

---

### A.4 Download Batch Results

**Endpoint:** `GET /api/v1/batch/download/{job_id}.xlsx`

Trả về file Excel với cấu trúc:

| Row | Ingredients       | Recipe        | Tone        | Suggestion 1              | Confidence 1 | Suggestion 2        | Confidence 2 | ... |
| --- | ----------------- | ------------- | ----------- | ------------------------- | ------------ | ------------------- | ------------ | --- |
| 1   | tôm, bơ, tỏi, ớt | Xào bơ tỏi   | fine-dining | Prawn à la Provence       | 0.96         | Crevettes B. Garlic | 0.93         | ... |
| 2   | gà, nấm, kem      | Hầm kem nấm   | traditional | Gà Hầm Nấm Kem           | 0.94         | Chicken Forestière  | 0.91         | ... |
| 3   | bò, rượu vang     | Hầm rượu vang | modern      | Beef Bourguignon Moderne  | 0.95         | Bò Hầm Vang Modern  | 0.92         | ... |

---

### A.5 Template Download

**Endpoint:** `GET /api/v1/batch/template`

**Response:** File Excel template với:
- Header row: `ingredients | recipe | tone`
- 3 sample rows với data mẫu
- Data validation cho cột `tone`

