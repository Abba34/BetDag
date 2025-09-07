🚀 DAGBet – Hackathon Meme Prediction Market
📌 Overview

DAGBet is a decentralized prediction market built on BlockDAG Layer 1, where participants can bet on fun meme markets about the hackathon itself.
Example markets:

“Will our team place top 3?”

“Will the hackathon finish on time?”

By making prediction markets fun, interactive, and on-chain, DAGBet keeps judges, participants, and the audience engaged in real-time.

🎯 Problem Statement

Hackathons often lack engagement tools that keep participants and spectators actively involved.

Traditional betting platforms are centralized and don’t fit the hackathon theme.

No easy way to gamify hackathon participation using blockchain.

💡 Our Solution

DAGBet provides:

Meme Markets → Fun, hackathon-themed predictions.

On-Chain Transparency → Smart contracts handle bets and payouts.

Gamification → Keeps participants entertained during breaks or waiting times.

Decentralized Oracles → Judges/admins resolve outcomes fairly.

⚙️ How It Works

Create Market → Admin sets up a hackathon question.

Place Bet → Users bet YES/NO using crypto.

Resolve Market → Admin declares the outcome.

Redeem Winnings → Winners claim their share of the prize pool.

🛠️ Tech Stack

Smart Contract: Solidity (DAGBet.sol) deployed on BlockDAG L1.

Frontend: React (ethers.js for wallet & contract interaction).

Wallet: MetaMask or BlockDAG Wallet.

📂 Project Structure
dagbet-frontend/
│── src/
│   ├── pages/
│   │   ├── Home.js         # List of meme markets
│   │   ├── MarketDetails.js # Bet on YES/NO
│   │   ├── MyBets.js       # User’s active bets
│   │   └── Admin.js        # Resolve markets
│   ├── components/
│   │   ├── MarketCard.js
│   │   └── BetForm.js
│   ├── DAGBet.json         # ABI from smart contract
│   └── App.js
│── contracts/
│   └── DAGBet.sol          # Smart contract

🔧 Setup Instructions
1. Clone Repo
git clone https://github.com/your-team/dagbet.git
cd dagbet-frontend

2. Install Dependencies
npm install

3. Start React App
npm start

4. Deploy Smart Contract

Open BlockDAG IDE

Compile and deploy DAGBet.sol

Copy the contract address and paste it in Home.js:

const CONTRACT_ADDRESS = "YOUR_DEPLOYED_ADDRESS";

🎮 Demo Flow

Connect wallet

View hackathon meme markets

Place a YES/NO bet

Admin resolves market

Winner redeems payout 🎉

📢 Why DAGBet Can Win

Fun + Engaging: Judges will actually bet during the event.

On Theme: Built 100% on BlockDAG.

Interactive Demo: Live betting and redeeming in front of judges.

👥 Team

Smart Contract Lead → (Your name)

Frontend Lead → (Your name)

Pitch & Docs → (Your name)

🔥 DAGBet makes hackathons more fun, transparent, and engaging — one meme market at a time!
