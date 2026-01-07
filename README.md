# SmartGuard AI 🛡️

**SmartGuard AI** là một ứng dụng quản lý tài chính thông minh sử dụng AI để phân loại giao dịch, phát hiện mua sắm bốc đồng và tự động khóa tiền vào kho bảo vệ (vault) để giúp bạn tiết kiệm hiệu quả hơn.

## ✨ Tính năng

- **Phân loại giao dịch thông minh**: AI tự động phân loại mỗi giao dịch thành "Need" (Nhu cầu thiết yếu) hoặc "Want" (Mong muốn)
- **Phát hiện mua sắm bốc đồng**: Hệ thống sử dụng AI để nhận diện các giao dịch bốc đồng
- **Tự động khóa tiền**: Khi phát hiện mua sắm bốc đồng, hệ thống tự động khóa số tiền tương ứng vào SmartGuard Vault
- **Dashboard trực quan**: Theo dõi chi tiêu, số dư vault và thống kê chi tiết
- **Phân tích giá cả**: So sánh giá thị trường để phát hiện chênh lệch giá
- **Xác thực người dùng**: Hệ thống xác thực an toàn với Replit Auth

## 🛠️ Công nghệ sử dụng

### Frontend
- **React 18** - Thư viện UI
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool và dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Component library
- **shadcn/ui** - UI components
- **Framer Motion** - Animations
- **React Query** - Data fetching và state management
- **Wouter** - Lightweight routing
- **Recharts** - Chart library

### Backend
- **Express.js** - Web framework
- **TypeScript** - Type-safe JavaScript
- **Drizzle ORM** - Type-safe ORM
- **PostgreSQL** - Database
- **OpenAI API** - AI phân tích giao dịch
- **Passport.js** - Authentication
- **Replit Auth** - Authentication integration

### Database
- **PostgreSQL** - Relational database
- **Drizzle Kit** - Database migrations

## 📋 Yêu cầu hệ thống

- **Node.js** >= 18.x
- **PostgreSQL** >= 12.x
- **npm** hoặc **yarn** hoặc **pnpm**

## 🚀 Cài đặt

### 1. Clone repository

```bash
git clone <repository-url>
cd SmartGuard-AI-1
```

### 2. Cài đặt dependencies

```bash
npm install
```

### 3. Cấu hình môi trường

Tạo file `.env` trong thư mục gốc với các biến môi trường sau:

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/smartguard

# Server
PORT=5000
NODE_ENV=development

# OpenAI (cho phân tích giao dịch)
OPENAI_API_KEY=your_openai_api_key_here

# Replit Auth (nếu sử dụng)
REPLIT_CLIENT_ID=your_client_id
REPLIT_CLIENT_SECRET=your_client_secret
REPLIT_REDIRECT_URI=your_redirect_uri
```

### 4. Thiết lập database

Tạo database PostgreSQL:

```bash
createdb smartguard
```

Chạy migrations:

```bash
npm run db:push
```

## 💻 Sử dụng

### Development mode

Chạy server ở chế độ development:

```bash
npm run dev
```

Ứng dụng sẽ chạy tại `http://localhost:5000`

### Production build

Build ứng dụng cho production:

```bash
npm run build
```

Chạy ứng dụng production:

```bash
npm start
```

### Type checking

Kiểm tra TypeScript:

```bash
npm run check
```

## 📁 Cấu trúc dự án

```
SmartGuard-AI-1/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # React components
│   │   │   ├── ui/         # shadcn/ui components
│   │   │   ├── VaultCard.tsx
│   │   │   ├── TransactionList.tsx
│   │   │   └── AddTransactionModal.tsx
│   │   ├── hooks/          # Custom React hooks
│   │   ├── lib/            # Utility functions
│   │   ├── pages/          # Page components
│   │   └── main.tsx        # Entry point
│   └── index.html
├── server/                 # Backend Express application
│   ├── index.ts           # Server entry point
│   ├── routes.ts          # API routes
│   ├── db.ts              # Database connection
│   ├── storage.ts         # Storage utilities
│   └── replit_integrations/  # Replit integrations
│       ├── auth/          # Authentication
│       ├── chat/          # Chat functionality
│       ├── image/         # Image processing
│       └── batch/         # Batch operations
├── shared/                # Shared code between client/server
│   ├── schema.ts          # Database schema
│   ├── models/            # Data models
│   └── routes.ts          # Shared route definitions
├── script/                # Build scripts
├── package.json
├── vite.config.ts         # Vite configuration
├── drizzle.config.ts      # Drizzle ORM configuration
└── tsconfig.json          # TypeScript configuration
```

## 🗄️ Database Schema

### Vaults (Kho bảo vệ)
- `id`: ID duy nhất
- `userId`: ID người dùng sở hữu vault
- `balance`: Số tiền hiện tại đang bị khóa (cents)
- `totalSaved`: Tổng số tiền đã tiết kiệm trong đời (cents)
- `wantBudget`: Ngân sách tối đa cho chi tiêu "Want" (cents)
- `currentWantSpending`: Chi tiêu "Want" hiện tại trong kỳ (cents)
- `lastUpdated`: Thời gian cập nhật cuối

### Transactions (Giao dịch)
- `id`: ID duy nhất
- `userId`: ID người dùng
- `description`: Mô tả giao dịch
- `amount`: Số tiền (cents)
- `category`: Loại ("need" hoặc "want") - được AI xác định
- `isImpulsive`: Có phải mua sắm bốc đồng không - được AI xác định
- `lockedAmount`: Số tiền bị khóa vào vault (cents)
- `marketPrice`: Giá thị trường để so sánh (cents)
- `createdAt`: Thời gian tạo

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/login` - Đăng nhập
- `POST /api/auth/logout` - Đăng xuất
- `GET /api/auth/me` - Lấy thông tin user hiện tại

### Transactions
- `GET /api/transactions` - Lấy danh sách giao dịch
- `POST /api/transactions` - Tạo giao dịch mới
- `GET /api/transactions/:id` - Lấy chi tiết giao dịch

### Vault
- `GET /api/vault` - Lấy thông tin vault
- `PUT /api/vault` - Cập nhật vault (ngân sách)

## 🤖 Cách hoạt động của AI

1. **Phân loại giao dịch**: Khi người dùng thêm giao dịch mới, hệ thống sử dụng OpenAI để phân tích mô tả và phân loại thành "Need" hoặc "Want"

2. **Phát hiện bốc đồng**: AI đánh giá xem giao dịch có phải là mua sắm bốc đồng dựa trên:
   - Mô tả giao dịch
   - Giá trị giao dịch
   - Lịch sử giao dịch
   - So sánh với giá thị trường

3. **Tự động khóa tiền**: Nếu giao dịch được xác định là bốc đồng, hệ thống tự động khóa số tiền tương ứng vào vault để bảo vệ tài chính

## 🎨 UI/UX Features

- **Dark/Light mode**: Hỗ trợ chế độ sáng/tối
- **Responsive design**: Tối ưu cho mọi thiết bị
- **Smooth animations**: Sử dụng Framer Motion
- **Real-time updates**: Cập nhật dữ liệu theo thời gian thực
- **Interactive charts**: Biểu đồ trực quan với Recharts

## 📝 Scripts

- `npm run dev` - Chạy development server
- `npm run build` - Build cho production
- `npm start` - Chạy production server
- `npm run check` - Kiểm tra TypeScript
- `npm run db:push` - Đẩy schema lên database

## 🔒 Bảo mật

- Xác thực người dùng với session-based auth
- Bảo vệ API routes với middleware authentication
- Validated input với Zod schemas
- SQL injection protection với Drizzle ORM

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Vui lòng:

1. Fork repository
2. Tạo feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

## 👥 Tác giả

SmartGuard AI Team

## 🙏 Lời cảm ơn

- OpenAI cho API mạnh mẽ
- Replit cho infrastructure và auth integration
- Cộng đồng open source cho các thư viện tuyệt vời

---

**Lưu ý**: Đảm bảo bạn đã cấu hình đúng các biến môi trường, đặc biệt là `DATABASE_URL` và `OPENAI_API_KEY` trước khi chạy ứng dụng.

