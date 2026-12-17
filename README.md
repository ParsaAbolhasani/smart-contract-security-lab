# Smart Contract Security Lab

[![Solidity](https://img.shields.io/badge/Solidity-0.8.24-363636?logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C?logo=ethereum&logoColor=black)](https://book.getfoundry.sh/)
[![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-Contracts-4E5EE4?logo=openzeppelin&logoColor=white)](https://openzeppelin.com/contracts/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

> **Production-grade Foundry security suite detailing real-world DeFi exploits (Cross-Function Reentrancy, OWASP SC10 Uninitialized Proxies) with executable PoCs, invariant tests, and patched implementations.**

---

## Repository Architecture

```text
smart-contract-security-lab/
├── .github/
│   └── workflows/
│       └── test.yml
├── src/
│   ├── vulnerable/
│   │   ├── SolvVaultVulnerable.sol
│   │   └── UninitializedProxyVulnerable.sol
│   └── patched/
│       ├── SolvVaultPatched.sol
│       └── SafeProxyImplementation.sol
├── test/
│   ├── poc/
│   │   ├── SolvReentrancyPoC.t.sol
│   │   └── ProxyInitializationPoC.t.sol
│   └── invariants/
│       ├── VaultInvariant.t.sol
│       └── handlers/
│           └── VaultHandler.sol
├── foundry.toml
└── README.md
