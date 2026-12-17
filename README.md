# Smart Contract Security Lab

[![Solidity](https://img.shields.io/badge/Solidity-0.8.24-363636?logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C?logo=ethereum&logoColor=black)](https://book.getfoundry.sh/)
[![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-Contracts-4E5EE4?logo=openzeppelin&logoColor=white)](https://openzeppelin.com/contracts/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

> **Production-grade Foundry security suite detailing real-world DeFi exploits (Cross-Function Reentrancy, OWASP SC10 Uninitialized Proxies) with executable PoCs, invariant tests, and patched implementations.**

---

## Repository Architecture

``text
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
 


Module 1: Cross-Function / Callback Reentrancy (Double-Minting)
Vulnerability Overview

In vaults that accept ERC-721 / semi-fungible collateral and mint ERC-20 shares during deposit execution, guarding only the primary entry point (mint()) is not enough when transferring collateral invokes a receiver hook (onERC721Received) before accounting state is finalized.
Attack Flow

    Deposit Call: A depositor invokes mint(tokenId) on SolvVaultVulnerable.

    Receiver Hook Trigger: safeTransferFrom transfers the NFT and executes onERC721Received on the vault contract.

    Callback Share Minting: Because onERC721Received lacks a nonReentrant guard and state validation, extra shares are minted during the callback hook.

    Duplicate Minting Completion: Control returns to mint(), which mints another share allocation for the same tokenId, resulting in Double-Minting.

Security Hardening

    Guard both mint() and onERC721Received with nonReentrant.

    Enforce Checks-Effects-Interactions (CEI) by recording depositedBy[tokenId] and reverting duplicate deposits before external calls.

    Mint vault shares strictly once per valid collateral deposit.

Artifacts & Verification

    Vulnerable Contract: src/vulnerable/SolvVaultVulnerable.sol

    Patched Contract: src/patched/SolvVaultPatched.sol

    Exploit & Mitigation PoC: test/poc/SolvReentrancyPoC.t.sol
forge test --match-contract SolvReentrancyPoC -vvv

Module 2: Uninitialized Proxy — OWASP SC10
Vulnerability Overview

Upgradeable proxy architectures (such as UUPS / ERC-1967) separate initialization logic from the constructor. When an implementation contract omits _disableInitializers() in its constructor or when a proxy is deployed without atomic initialization calldata, attackers can take over uninitialized state.
Attack Flow

    Target Discovery: Attackers scan for newly deployed proxies lacking initialization or implementation contracts with active initializers.

    Ownership Takeover: The attacker calls initialize(attacker) to claim owner privileges and upgrade authorization (_authorizeUpgrade).

    Fund Extraction & Backdoors: The attacker can drain contract funds via privileged functions (such as emergencyDrain) or upgrade to malicious logic.

Security Hardening

    Call _disableInitializers() inside the implementation contract's constructor.

    Deploy ERC1967Proxy atomically with encoded initialize(...) calldata through a hardened factory (AtomicProxyFactory).

    Reject zero addresses with explicit custom errors (ZeroAddress).

Artifacts & Verification

    Vulnerable Implementation & Factory: src/vulnerable/UninitializedProxyVulnerable.sol
Patched Implementation & Factory: src/patched/SafeProxyImplementation.sol

Exploit & Mitigation PoC: test/poc/ProxyInitializationPoC.t.sol
forge test --match-contract ProxyInitializationPoC -vvv

Author & Attribution

Parsa Abolhasani Rad — Senior Blockchain & Full-Stack Engineer | Member of the Iran Blockchain Association

    GitHub: github.com/ParsaAbolhasani

    LinkedIn: linkedin.com/in/parsa-abolhasani-rad-

License

This project is released under the MIT License.
  
