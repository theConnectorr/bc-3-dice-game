# 🎲 Dice Game Challenge - Speedrun Ethereum

Bài tập môn Blockchain: Xây dựng và khai thác lỗ hổng Smart Contract Dice Game.

**Sinh viên:** 22120165 - Lê Anh Khôi

## 🛠 Tech Stack

- **Framework:** Scaffold-ETH 2
- **Blockchain:** Optimism Sepolia (Testnet)
- **Frontend:** Next.js
- **Contract:** Solidity

## 🚀 Hướng dẫn chạy chương trình (How to run)

### 1. Cài đặt thư viện

Yêu cầu: Node.js (>= 20.17.0) và Yarn.

```bash
git clone https://github.com/theConnectorr/bc-3-dice-game.git
cd bc-3-dice-game
yarn install
```

### 2. Cấu hình môi trường

Tạo file `.env` trong thư mục `packages/nextjs/` và điền Alchemy API Key (nếu chạy local):

```env
NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_api_key
```

### 3. Deploy Smart Contract

Để deploy contract `RiggedRoll` lên mạng Optimism Sepolia:

```bash
# 1. Tạo ví deployer (nếu chưa có)
yarn generate

# 2. Nạp ETH Sepolia vào ví deployer (đã thực hiện qua Faucet/Bridge)

# 3. Deploy contract
yarn deploy --network optimismSepolia
```

### 4. Chạy Frontend

```bash
yarn start
```

Truy cập `http://localhost:3000` để xem giao diện.

### 5. Verify Contract (Optional)

```bash
yarn verify --network optimismSepolia
```

## 🧪 Kết quả (Live Demo)

- **Live Website:** https://challlenge-3-dice-game-rfve4s687-theconnectors-projects.vercel.app
- **Smart Contract (RiggedRoll):** https://sepolia-optimism.etherscan.io/address/0xf7792317F660e08085d1E12668Fae962835eaA84
