# ZeroGasX

A Web3/DeFi hackathon project built with Next.js and Solidity, featuring OKX DEX API integration and Account Abstraction (ERC-4337).

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- pnpm (recommended package manager)
- Git

### Installation
```bash
# Clone the repository
git clone https://github.com/harshakp06/ZeroGasX.git
cd ZeroGasX

# Install dependencies
pnpm install

# Start development servers
pnpm dev:frontend  # Frontend Next.js app
pnpm dev:backend   # Hardhat node
```

## 📁 Project Structure

```
ZeroGasX/
├── packages/
│   ├── frontend/          # Next.js React app
│   ├── contracts/         # Solidity smart contracts
│   ├── shared/           # Shared utilities and types
│   ├── ignition/         # Hardhat Ignition deployment modules
│   ├── scripts/          # Deployment and utility scripts
│   └── test/             # Smart contract tests
├── package.json          # Root workspace configuration
└── pnpm-workspace.yaml   # pnpm workspace setup
```

## 🛠 Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling framework

### Smart Contracts
- **Solidity ^0.8.28** - Smart contract language
- **Hardhat** - Development framework
- **Viem** - TypeScript Ethereum library
- **Foundry** - Testing framework

### Integration
- **OKX DEX API** - DEX integration (mandatory requirement)
- **ERC-4337** - Account Abstraction support

## 📜 Available Scripts

### Development
```bash
pnpm dev:frontend    # Start Next.js dev server
pnpm dev:backend     # Start Hardhat node
```

### Testing & Quality
```bash
pnpm test           # Run all tests
pnpm lint           # Run linting across packages
```

### Smart Contracts
```bash
# From packages/ directory
npx hardhat compile          # Compile contracts
npx hardhat test            # Run contract tests
npx hardhat node            # Start local node
```

## 🎯 Hackathon Context

**Timeline**: 4-day hackathon (Deadline: July 26)
**Key Requirements**:
- ✅ OKX DEX API integration (mandatory)
- ✅ Working MVP prioritized over perfect code
- ✅ Git workflow discipline

## 🔧 Development Workflow

### Git Workflow (Mandatory)
- Never work directly on `main` branch
- Create feature branches: `git checkout -b feature/[task-name]`
- Commit format: `feat/fix/docs: [description] - [file(s)]`
- Example: `feat: add OKX price quote integration - api/quote.ts`

### Smart Contract Development
1. Write contracts in `packages/contracts/`
2. Add tests in `packages/test/`
3. Use Hardhat Ignition for deployment
4. Test on testnet before mainnet

## 🔐 Security Considerations

- ✅ Reentrancy protection
- ✅ Overflow/underflow checks
- ✅ Access control implementation
- ✅ Gas optimization
- ✅ Testnet validation before mainnet

## 🚀 Deployment

1. **Smart Contracts**: Deploy using Hardhat Ignition modules
2. **Frontend**: Deploy to Vercel/Netlify
3. **Integration**: Configure OKX DEX API endpoints

## 🤝 Contributing

1. Fork the repository
2. Create feature branch following naming convention
3. Make minimal, contained changes
4. Test thoroughly on testnet
5. Submit PR with clear description

## 📝 License

This project is licensed under the ISC License.

---

**Built for Web3 Hackathon** 🏆