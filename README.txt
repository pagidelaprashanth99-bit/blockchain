Secure Payment Gateway - Full Project (Sepolia-ready)
----------------------------------------------------

Files & folders:
- contracts/                   Solidity smart contracts
- deploy/                      deployment scripts for localhost and Sepolia
- frontend/                    React (Vite) demo app
- test/                        Hardhat tests
- hardhat.config.js            Hardhat configuration (Sepolia network)
- .env.example                 Copy to .env and add SEPOLIA_RPC_URL, DEPLOYER_PRIVATE_KEY

Quick setup (Windows):
1) Unzip the zip and open Command Prompt in the project folder.
2) Install dependencies: npm install
3) Compile: npx hardhat compile
4) Run tests (optional): npx hardhat test
5) For local demo: npx hardhat node (new terminal); then npx hardhat run --network localhost deploy/deploy-local.js
6) Start frontend: cd frontend && npm install && npm run dev
7) For Sepolia deployment: copy .env.example to .env and fill SEPOLIA_RPC_URL and DEPLOYER_PRIVATE_KEY, then run:
   npx hardhat run --network sepolia deploy/deploy-sepolia.js

Security notes:
- Use a test wallet for Sepolia and never share your main private keys.
- This project is for educational/testing purposes only.

If you want a ZIP with merchant withdraw buttons added to the UI, tell me and I'll update it.
