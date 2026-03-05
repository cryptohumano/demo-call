# demo-call
Details

We propose building the Stylus vs Solidity Benchmark Suite, a comprehensive performance comparison framework that quantifies the gas savings and execution efficiency of Rust-based Stylus contracts versus their Solidity equivalents on Arbitrum.
This benchmarking suite will measure 12 industry-standard contract primitives across both implementations:
Access Control: Ownable, Role-Based Access Control
Token Standards: ERC-20, ERC-721, ERC-1155, ERC-6909, ERC-2981 (royalties)
Proxy Patterns: ERC-1967 (UUPS/Transparent), Beacon Proxy
Crypto Utilities: EIP-712 (typed signatures), ECDSA verification
Economic Primitives: Token Vesting
For each contract, we measure:
Gas consumption
Execution time (computational efficiency)
Code size
Target outcome: Provide data-driven evidence for when to use Stylus vs Solidity, accelerating Arbitrum developer adoption by removing uncertainty.
Telegram

@ @

Twitter

@ @

What innovation or value will your project bring to Arbitrum? What previously unaddressed problems is it solving? Is the project introducing genuinely new mechanisms.

The Problem: Stylus Adoption Hindered by Lack of Data
Arbitrum Stylus launched in September 2024 with a bold promise: "Write smart contracts in Rust, get 10x gas savings." However, developers face a critical decision-making gap:
Fragmented Anecdotal Evidence:

No benchmarks on production-grade contracts (ERC-20, proxies, access control)
Community reports conflicting results: "I saved 80%" vs "I saw no difference"
No standardized methodology for measuring performance Migration Risk Aversion:
Teams must rewrite Solidity contracts in Rust (significant engineering cost)
No ROI calculator to estimate gas savings
Fear of unknown unknowns: "Will my specific use case benefit?"
Executives need data to approve migration budgets Missed Ecosystem Opportunity:
If Stylus truly offers 5-10x gas savings, Arbitrum has a major competitive advantage vs other L2s
Developers choosing between Arbitrum vs Optimism/Base don't see Stylus as differentiator
Research papers and academic citations require reproducible benchmarks
Our Solution: Trusted Performance Benchmarks
Stylus vs Solidity Benchmark Suite provides the definitive, data-driven answer to "Should I use Stylus?"
Core Innovation 1: Industry-Standard Contract Coverage
We're NOT benchmarking toy examples. We benchmark the 12 contracts every developer actually uses:
Access Control (2 contracts):

Ownable: Single owner with transfer/renounce
AccessControl: Role-based permissions (admin, minter, burner roles) Token Standards (5 contracts): 3. ERC-20: Fungible token (transfer, approve, transferFrom, mint, burn) 4. ERC-721: NFT standard (safeMint, transferFrom, approve, setApprovalForAll) 5. ERC-1155: Multi-token (safeTransferFrom, safeBatchTransferFrom, setApprovalForAll) 6. ERC-6909: Minimal multi-token (transfer, approve, transferFrom) 7. ERC-2981: NFT royalty standard (royaltyInfo calculation) Proxy Patterns (2 contracts): 8. ERC-1967 Proxy: UUPS + Transparent proxy (upgrade, implementation management) 9. Beacon Proxy: Upgradeable proxy with beacon pattern Cryptographic Utilities (2 contracts): 10. EIP-712: Typed structured data hashing (permit signatures, meta-transactions) 11. ECDSA: Signature verification (ecrecover, signature validation) Economic Primitives (1 contract): 12. Token Vesting: Linear/cliff vesting schedules (release, withdraw) Why These 12:
Cover 95% of developer needs (building blocks for DeFi, NFTs, DAOs)
Based on OpenZeppelin download statistics (most-used contracts)
Represent diverse computational patterns (loops, storage-heavy, compute-heavy, crypto operations)
Enable extrapolation to custom contracts
Core Innovation 2: Multi-Dimensional Performance Analysis
We don't just measure "gas." We measure 3 performance dimensions:

Gas Consumption (Primary Metric) Measured for each operation:
Contract deployment (one-time cost)
Write operations (mint, transfer, approve)
Read operations (balanceOf, ownerOf, allowance)
Complex operations (batch transfers, proxy upgrades)
Example ERC-20 Operations:
├─ deployment (Solidity vs Stylus)
├─ mint(address, uint256)
├─ transfer(address, uint256)
├─ approve(address, uint256)
├─ transferFrom(address, address, uint256)
└─ burn(uint256)

Output: Gas savings % per operation
2. Execution Time (Computational Efficiency)
Measured in microseconds:

Wall-clock time for operation execution
Critical for time-sensitive applications (MEV, auctions)
Reveals WASM compute advantage vs EVM
Example: 1,000 ERC-20 transfers
├─ Solidity: 45ms average
├─ Stylus: 12ms average
└─ Speedup: 3.75x
3. Code Size (Deployment Overhead)
Measured in bytes:

Contract bytecode size
Deployment gas = code_size * 200 gas/byte
Affects initial deployment cost
Example ERC-20:
├─ Solidity (OpenZeppelin): 2,400 bytes
├─ Stylus (optimized): 1,800 bytes
└─ Deployment savings: 25%
Core Innovation 3: Real-World Usage Scenarios
We benchmark realistic usage patterns, not isolated functions:
Scenario 1: NFT Minting Campaign
Operation: Mint 100 NFTs sequentially
├─ Measure: Total gas, avg gas per mint, gas variance
├─ Solidity: OpenZeppelin ERC-721
├─ Stylus: Rust ERC-721
└─ Result: "Stylus saves $X on 100-NFT drop"
Scenario 2: DeFi Token Launch
Operation: Deploy ERC-20 + add liquidity + 50 user swaps
├─ Measure: End-to-end gas cost
├─ Simulates: Realistic token launch sequence
└─ Result: "Stylus reduces launch costs by Y%"
Scenario 3: DAO Governance Vote
Operation: 200 users vote using EIP-712 signatures
├─ Measure: Gas per vote, total cost for governance round
├─ Includes: Signature verification (ECDSA)
└─ Result: "Stylus makes on-chain voting Z% cheaper"
Scenario 4: Proxy Upgrade
Operation: UUPS proxy upgrade + 10 post-upgrade calls
├─ Measure: Upgrade gas + proxy call overhead
├─ Critical for: Upgradeable protocols
└─ Result: "Stylus proxy overhead is W% lower"
Scenario 5: Batch Airdrop
Operation: ERC-1155 batch mint to 500 addresses
├─ Measure: Gas scaling (linear? sublinear?)
├─ Tests: Stylus efficiency with loops
└─ Result: "Stylus airdrop costs 1/X of Solidity"

What Makes This Genuinely New
No Existing Benchmarking Suite:

Stylus documentation: Shows only examples (counter++, hello world)
Arbitrum blog posts: Anecdotal "up to 10x" claims without methodology
Community efforts: Ad-hoc tests on specific contracts, not systematic
Academic research: None published yet (Stylus too new) Our Unique Value:
Comprehensive Coverage: 12 industry-standard contracts (not cherry-picked examples)
Multi-Dimensional Analysis: 3 metrics (gas, time, size)
Real-World Scenarios: Usage patterns developers actually care about
Public Dataset: Researchers can analyze and extend our findings
What is the current stage of your project.

✅ Preliminary Research Complete
We have validated the technical feasibility and identified the methodology to use.
