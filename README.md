# 🚀 Web3.0 Smart Contract Project

This project demonstrates a **basic Hardhat use case** for Ethereum smart contract development.  
It includes a sample contract, testing script, and deployment — ideal for developers exploring blockchain technology.

---

## 📦 Project Structure

```
project_web3.0/
│
├── client/               # Frontend (React )
├── smart_contract/       # Solidity smart contracts and scripts
├── .gitignore
├── README.md
└── package.json
```

---

## ⚙️ Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/DammyTechh/web3.0.git
cd web3.0
```

### 2️⃣ Install Dependencies
Make sure you have **Node.js** and **npm/yarn** installed.

```bash
npm install
# or
yarn install
```

### 3️⃣ Compile Smart Contracts
```bash
npx hardhat compile
```

### 4️⃣ Run Local Blockchain Node
Start a local Ethereum network using Hardhat:
```bash
npx hardhat node
```

### 5️⃣ Deploy Contracts
In a new terminal:
```bash
npx hardhat run scripts/sample-script.js --network localhost
```

---

## 🧪 Test the Contract
Run automated tests included in the project:
```bash
npx hardhat test
```

---

## 🧰 Useful Hardhat Commands

```bash
npx hardhat accounts
npx hardhat compile
npx hardhat clean
npx hardhat test
npx hardhat node
node scripts/sample-script.js
npx hardhat help
```

---

## 🌐 Connect to a Network
You can deploy to other networks (like Sepolia or Mainnet) by updating the `hardhat.config.js` file with your **Alchemy** or **Infura** API key and wallet private key.

Example:
```js
networks: {
  sepolia: {
    url: "https://eth-sepolia.alchemyapi.io/v2/YOUR_API_KEY",
    accounts: ["YOUR_PRIVATE_KEY"]
  }
}
```

---

## 💡 Technologies Used

- **Hardhat** – Ethereum development environment  
- **Solidity** – Smart contract language  
- **Ethers.js** – Interacting with Ethereum  
- **Node.js** – JavaScript runtime  
- **VS Code** – Development IDE  

---

## 👨‍💻 Author

**Peter Damilare**  
📧 Email: [petersdamilare5@gmail.com](mailto:petersdamilare5@gmail.com)  
🌍 GitHub: [https://github.com/DammyTechh](https://github.com/DammyTechh)

---

## 🪪 License

This project is open-source and available under the **MIT License**.  
Feel free to use and modify it for your own projects.

---

### ⭐ If you find this helpful, please star the repo on GitHub!
[https://github.com/DammyTechh/web3.0](https://github.com/DammyTechh/web3.0)
