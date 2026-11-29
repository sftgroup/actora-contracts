# Actora Contracts — Deployment & Reference

> Last updated: 2026-07-21 (full L1 6-contract suite) ｜ 费率说明对齐：2026-10-04

---

## Deployed Contracts

### Sepolia Testnet — All Contracts

| # | Contract | Solc | Address | Source |
|---|----------|------|---------|--------|
| 1 | IdentityRegistry | 0.8.24 | `0xe94ad380d3F8d08a7590eda0C84f354a93F96e5F` | `contracts/legacy/src/IdentityRegistry.sol` |
| 2 | SubscriptionManager v3 | 0.8.24 | `0xC15fE80b9d800abb72121F353a6ae6d6E9077E63` | `contracts/legacy/src/SubscriptionManager.sol` |
| 3 | PaymentGateway | 0.8.20 | `0x59eA58c0089314C0fCc86A4ff646fb6dAE571C96` | `contracts/legacy/src/erc8004-extensions/PaymentGateway.sol` |
| 4 | AgentFactory | 0.8.20 | `0xc93eCc808583dd7700bD85D5a7Ad91D54EDbdE7D` | `contracts/legacy/src/erc8004-extensions/AgentFactory.sol` |
| 5 | ReputationRegistry | 0.8.20 | `0xeb6B410ea71b8d9dA0c96f6A91d35027CE143DC9` | `contracts/legacy/src/erc8004-core/ReputationRegistry.sol` |
| 6 | ConfigurationRegistry | 0.8.20 | `0x68DcE00e4C9077c94BC68016cD14B09557faEA6c` | `contracts/src/erc8004-extensions/ConfigurationRegistry.sol` |
| 7 | MultiEndpointRegistry | 0.8.20 | `0xEB5e866f186d4B73F97aa0d70B86f2C6e2e21Cb7` | `contracts/src/erc8004-extensions/MultiEndpointRegistry.sol` |
| 8 | A2AProtocolRegistry | 0.8.20 | `0xEdb0022c250B38e281B3EF1418037889fC5C6092` | `contracts/src/erc8004-extensions/A2AProtocolRegistry.sol` |

> Sources verified on Sepolia Blockscout. All 8 contracts open-source.
>
> **2026-10-27 归档**：`IdentityRegistry`、`SubscriptionManager`、`PaymentGateway`、`AgentFactory`、`ReputationRegistry` 已从 `contracts/src/` 迁至 `contracts/legacy/`（不再参与新部署，仅保留源码与历史地址记录）；`AgentWallet` / `AgentMigrator` 同步归档。
>
> **2026-11-10 退役**：`ConfigurationRegistry` / `MultiEndpointRegistry` 已停止使用（链上零写入；网关的 agent 配置与端点改读平台 DB `agent_specs` / `agent_endpoints`）。两个合约源码保留作 ERC-8004 参考实现，**不再部署、不再回填地址**；部署脚本 `DeployCanonicalExtensions.s.sol` 的 `DEPLOY_CONFIG` / `DEPLOY_ENDPOINTS` 保持默认 `false`。下列地址仅作历史记录。

### OxaChain L1 (19505) — 已下线（2026-10-20）

> OxaChain 已从平台移除，下列地址仅作历史记录，**不再使用**。现行市场链为 BSC / Ethereum / Base，完整地址表见 [`DEPLOYMENT.md §4.2`](../DEPLOYMENT.md)。

| Contract | Version | Address | Owner |
|----------|---------|---------|-------|
| IdentityRegistry | v1 | `0xbf5F9db266c8c97E3334466C88597Eb758AfE212` | `0x8E86...60ba` |
| SubscriptionManager | v3 | `0x019AC9d945467478Dd371CDbD70cb2f325800E6B` | `0x8E86...60ba` |
| ReputationRegistry | v1 | `0x6a18C2664E1b42063860d864b6448b824d7B843F` | `0x8E86...60ba` |
| ConfigurationRegistry | v1 | `0x07280674ccc2898Fd038A9e3C22005CA83ffD2F8` | `0x8E86...60ba` |
| A2AProtocolRegistry | v2 | `0x7F42a7dC4A0F3C107664C3750bE1B5B6fa6BEb86` | `0x8E86...60ba` |
| MultiEndpointRegistry | v1 | `0xB361d04F49000013FC131D3C59C41c8486C64f8c` | `0x8E86...60ba` |

> Deployed 2026-07-21. Full 6-contract suite deployed on L1. A2AProtocolRegistry v2 deployed via forge create from `contracts/src/erc8004-extensions/A2AProtocolRegistry.sol`.

### RPC Endpoints

| Chain | Chain ID | RPC |
|-------|----------|-----|
| BSC（默认） | 56 | `https://bsc-rpc.publicnode.com` |
| Ethereum | 1 | `https://ethereum-rpc.publicnode.com` |
| Base | 8453 | `https://base-rpc.publicnode.com` |
| Sepolia | 11155111 | `https://ethereum-sepolia-rpc.publicnode.com` |

### Deployers

| Chain | Address |
|-------|---------|
| BSC | `0x8017925F7eEcA3713F03983113788321891F7D1f` |
| Ethereum | `0xBDc6E9a23705D6De23e324A6b4a386dDB254F287` |
| Base | `0x978e92477ff613c307e25Bf0ed1D50E9483782C4`（原部署者，**私钥已泄露、已弃用**） |
| Sepolia | `0x4F7744F97AaC9Ad7f0a67de75b149aDb87464103` |

### Owners & 收款地址（2026-11-01 轮换）

> 2026-11-01：Base 部署者 EOA `0x978e…2C4` 私钥确认泄露。三链 **27 个合约**（每链 9 个）的 `owner` 已全部转出，`platformFeeCollector` 与 `SettlementRegistry` 的 writer 同步更换。全部合约均为**非代理**（`ADMIN_SLOT` / `IMPL_SLOT` 为空），权限面只有各合约 `onlyOwner`。
>
> 每链 9 个 = `SubscriptionManager`、`A2AProtocolRegistry`、`TokenPriceOracle`、`ValidationRegistry`、`SettlementRegistry`、`PaymentReputationOracle`、`PaymentReputationOracleV2`、`ConfigurationRegistry`、`MultiEndpointRegistry`。分三轮完成：① 主合约 14 个；② 扩展合约 9 个（V1/V2 oracle + settlement，原属泄露地址）；③ `ConfigurationRegistry` / `MultiEndpointRegistry` 6 个（BSC 属部署者 `0x8017…7D1f`、ETH 属 `0xBDc6…F287`、Base 属泄露地址）。

| 项 | 值 |
|---|---|
| 新 owner（冷钱包） | `0xfab6e886cf64b13991ade48a2e7d6aecd1b7ef0a`（27/27 已复验，2026-11-01） |
| 新 `platformFeeCollector` | `0x1663ed8ebd398aead19fea2ee676fad4bfffbdcb`（三链） |
| 新 settlement writer（热钱包） | `0x76749c66DBc3B6450b587898ba0046bef93b10d2`（三链 `writers=true`；泄露地址 `writers=false` 已撤销） |
| 原 owner（已失效） | `0x978e92477ff613c307e25Bf0ed1D50E9483782C4` |
| 原 collector | `0xA5e36e1D04bA9AE91C17EF01997C89322D5AE6ff`（非泄露，余额已清） |
| 未纳入轮换 | 三链 X402 Escrow 属 `0xff92…464a`，由 **Keel** 侧控制，**不属我方资产**；三链 `IdentityRegistry` / `ReputationRegistry` 指向官方 ERC-8004 canonical 单例（`0x8004A169…` / `0x8004BAa1…`），非自建、无 owner 权限 |
| 轮换脚本 | `script/RotateOwnership.s.sol`（9 个扩展合约目标，幂等）、`script/RotateSettlementWriter.s.sol`（`ACTION=grant\|revoke`）、`script/rotate-owner.sh`（三链封装，`DRY_RUN=1` 预演，前置校验 `owner == signer`） |

---

## SubscriptionManager v3

> **现行 v3 口径（2026-11-06 校正）**：`subscribe` 当场分账（creator + `platformFeeCollector`），合约**不托管资金**；**没有 `trialDays` / escrow / `releaseFunds` / `TrialRefunded`**。`cancelSubscription` 只置 `Cancelled` + `endDate = now`，**不退已付费用**。
> 下方「V2 New Features」与旧 ABI/Structs 为历史存档；现行接口以 [`src/erc8004-extensions/SubscriptionManager.sol`](src/erc8004-extensions/SubscriptionManager.sol) 为准。

### Deployment

| Parameter | Value |
|-----------|-------|
| Constructor arg（历史，非现行费率） | `500`（部署时命令记录，见下方「费率说明」） |
| Compiler | solc 0.8.24 |
| EvmVersion | cancun |
| Optimizer | on, 200 runs |
| Tx Hash | `0x3dbf09f83e7064b5f53dc7f279049be5c13ffe69e602de6550887d3718830537` |
| Command | `forge create --legacy --constructor-args 500` |

### 费率说明（平台费率 · 单一来源，2026-11-01 三链清零）

> **现行平台费率 = `0` bps（全链路零抽成）。** 以链上 `defaultPlatformFee()` 读数为**唯一真值**。

| 事项 | 值 | 依据 |
|---|---|---|
| **现行费率** | **0 bps** | 2026-11-01 三链实测：BSC / Ethereum `defaultPlatformFee()` = `0`；Base `defaultPlatformFee()` = `0`，且 3 个存量 plan 的 `platformFeePercentage` 均为 `0` |
| 清零执行 | `script/ZeroPlatformFee.s.sol` | BSC 由轮换前 owner 执行；Ethereum / Base 在 owner 转移后由新 owner `0xfab6…EF0a` 执行 |
| 部署时构造参数（历史） | 本文件下方记录为 `500` | 旧 v3 部署命令 `--constructor-args 500`；部署后曾被改为 `250` |
| 生产链（2026-10-31 实测，已被上方覆盖） | 250 bps | 旧读数，仅作历史对照 |
| 允许范围 | 0–2000 bps（0–20%） | `setPlatformFee` / `setDefaultPlatformFee` 约束 |

- **结论**：对外材料、计费、SDK 一律按 **0 抽成**（按次收款直达 `agents.payout_address`）；`0` 是可变配置，owner 可随时调回。
- 生产链完整地址表（含 BSC/ETH/Base）见 [`DEPLOYMENT.md §4.2`](../DEPLOYMENT.md)。

### V3 Audit Fixes (from v2 at `0x04CACa...`)

| Fix | What |
|-----|------|
| Reentrancy Guard | Added OpenZeppelin `ReentrancyGuard`, `nonReentrant` on subscribe/cancel/processPayment/recordUsage/import |
| State-before-call | subscribe(): ERC20 transferFrom moved AFTER all state writes（原生币无退款分支，金额必须精确） |
| State-before-call | cancelSubscription(): status / endDate 先写后发事件（无外部转账） |
| Precision Loss | Confirmed correct: `(amount * bps) / 10000` |
| Selfdestruct | Confirmed absent (false positive) |

### V3 New Features (from v2)

ETH + ERC20 多币种 / `subscribe` 即时分账 / 平台费（当前 0 bps）/ 按次与混合计费；**v3 无试用托管、无 `releaseFunds`、无退款**

| Parameter | Value |
|-----------|-------|
| Constructor arg（历史，非现行费率） | `500`（部署时命令记录，见下方「费率说明」） |
| Compiler | solc 0.8.24 |
| EvmVersion | cancun |
| Optimizer | on, 200 runs |
| Tx Hash | `0x31b4224758f65789a8dd953759294cf974ead3ca49f26a59bebcbc95172ca90f` |
| Gas Used | ~2,260,000 |
| Command | `forge create --legacy --constructor-args 500` |

### V2 New Features (vs v1 at `0x62AB37...`) — 历史存档

| Feature | Method | Description |
|---------|--------|-------------|
| Platform Fee | `platformFeeBps()` / `setPlatformFee(bps)` | 0-2000 bps (0-20%), deducted from each payment |
| Fee Withdrawal | `withdrawPlatformFees(token, to)` | Owner withdraws collected fees |
| Multi-Currency | `payToken` in `createPlan` | `address(0)` = ETH, else ERC20 |
| Token Whitelist | `setTokenWhitelist(token, allowed)` / `tokenWhitelist(token)` | Gate which ERC20 tokens can be used |
| Trial Escrow | `trialDays` in `createPlan` | Funds held in contract during trial |
| Fund Release | `releaseFunds(subscriptionId)` | Creator releases escrowed funds after trial |
| Trial Refund | automatic on `cancelSubscription` during trial | 100% refund (including platform fee) |
| Detailed Query | `getSubscriptionDetail(subscriptionId)` | 12 fields including trial/escrow/payToken |

> ⚠️ 上表是 **v2** 的能力。现行 v3（`ERC8004SubscriptionManager`）已移除 trial / escrow / `releaseFunds` / `TrialRefunded` / `getSubscriptionDetail`：订阅付款在 `subscribe` 时即时分账，取消不退。

### State Machine（v3，现行）

```
subscribe(planId)
  ├─ 校验 plan.isActive / planType / 价格
  ├─ _processPayment：即时分账
  │   ├─ agentAmount  → agent owner（identityRegistry.ownerOf）
  │   └─ platformFee  → platformFeeCollector（当前 0 bps）
  ├─ nextBillingDate = now + billingPeriod
  └─ 无 escrow / 无 trial / 无 releaseFunds

cancelSubscription(subscriptionId) — 仅订阅者
  ├─ status = Cancelled
  ├─ endDate = now
  └─ 无退款（已付当期费用不退）

到期 → SubscriptionExpired
```

### Full ABI（v3，现行）

```solidity
// ── Read ──
function getPlan(uint256 planId) external view returns (SubscriptionPlan memory);
function getAgentPlans(uint256 agentId) external view returns (SubscriptionPlan[] memory);
function getSubscription(uint256 subscriptionId) external view returns (Subscription memory);
function getUserSubscriptions(address user) external view returns (Subscription[] memory);
function hasActiveSubscription(address subscriber, uint256 agentId) external view returns (bool);
function isSubscriptionActive(uint256 subscriptionId) external view returns (bool);
function getSubscriptionUsage(uint256 subscriptionId) external view returns (
    uint256 currentPeriodUsage, uint256 totalUsage, uint256 remainingUsage,
    uint256 maxUsage, uint256 totalUsageLimit
);
function defaultPlatformFee() external view returns (uint256);
function platformFeeCollector() external view returns (address);
function gracePeriod() external view returns (uint256);

// ── Write ──
function createPlan(
    uint256 agentId, string name, string description, PlanType planType,
    address token, uint256 subscriptionPrice, uint256 usagePrice,
    BillingPeriod billingPeriod, uint256 maxUsage, uint256 totalUsageLimit
) external returns (uint256);
function updatePlan(
    uint256 planId, string name, string description, uint256 subscriptionPrice,
    uint256 usagePrice, BillingPeriod billingPeriod, uint256 maxUsage, uint256 totalUsageLimit
) external;
function deactivatePlan(uint256 planId) external;
function subscribe(uint256 planId) external payable returns (uint256);
function processPayment(uint256 subscriptionId) external payable;   // 手动续费
function recordUsage(uint256 subscriptionId, uint256 usage, string description) external;
function cancelSubscription(uint256 subscriptionId) external;     // 无退款

// ── Admin ──
function setDefaultPlatformFee(uint256 newFee) external onlyOwner;
function setAgentPlatformFee(uint256 agentId, uint256 feePercentage) external onlyOwner;
function setPlatformFeeCollector(address newCollector) external onlyOwner;
function setGracePeriod(uint256 newGracePeriod) external onlyOwner;

// ── Events ──
event PlanCreated(uint256 indexed planId, uint256 indexed agentId, string name, PlanType planType,
    address token, uint256 subscriptionPrice, uint256 usagePrice, BillingPeriod billingPeriod,
    uint256 platformFeePercentage);
event SubscriptionCreated(uint256 indexed subscriptionId, uint256 indexed planId,
    uint256 indexed agentId, address subscriber, PlanType planType, uint256 startDate,
    uint256 nextBillingDate);
event SubscriptionRenewed(uint256 indexed subscriptionId, uint256 indexed planId,
    address subscriber, uint256 amount, uint256 nextBillingDate);
event SubscriptionCancelled(uint256 indexed subscriptionId, uint256 indexed planId,
    address subscriber, uint256 cancelledAt);
event PaymentProcessed(uint256 indexed subscriptionId, uint256 indexed planId,
    address subscriber, address token, uint256 amount, uint256 platformFee,
    uint256 agentAmount, uint256 processedAt);
event UsageRecorded(uint256 indexed subscriptionId, uint256 indexed planId,
    address subscriber, uint256 usage, uint256 remainingUsage, uint256 amount,
    uint256 recordedAt);
```

### Structs（v3，现行）

```solidity
enum PlanType { Subscription, UsageBased, Hybrid }        // 0 / 1 / 2
enum BillingPeriod { Daily, Weekly, Monthly, Quarterly, Yearly }
enum SubscriptionStatus { Active, Cancelled, Expired, PaymentFailed, Suspended }

struct SubscriptionPlan {
    uint256 planId;
    uint256 agentId;
    string name;
    string description;
    PlanType planType;
    address token;                  // address(0) = 原生币
    uint256 subscriptionPrice;      // 周期订阅价
    uint256 usagePrice;             // 按次单价（UsageBased / Hybrid）
    BillingPeriod billingPeriod;
    uint256 maxUsage;               // 每周期上限（0 = 不限）
    uint256 totalUsageLimit;
    bool isActive;
    uint256 createdAt;
    uint256 platformFeePercentage;  // bps，100 = 1%
}

struct Subscription {
    uint256 subscriptionId;
    uint256 planId;
    uint256 agentId;
    address subscriber;
    SubscriptionStatus status;
    PlanType planType;
    uint256 startDate;
    uint256 nextBillingDate;
    uint256 endDate;
    uint256 currentPeriodUsage;
    uint256 totalUsage;
    uint256 remainingUsage;
    uint256 totalPaid;
    uint256 createdAt;
    uint256 lastPaymentDate;
    address paymentToken;
}
```

---

## IdentityRegistry v1

### Deployment

| Parameter | Value |
|-----------|-------|
| Tx Hash | `0x2907e643479c78066c8024a956e6f9b26d3c846d07d42e60f7f0003e74c0f82b` |
| Gas Used | ~925,000 |

### ABI

```solidity
function isRegistered(uint256 agentId) external view returns (bool);
function getAgent(uint256 agentId) external view returns (address owner, string metaUri, bytes data, bool active, bool locked, uint256 createdAt);
function getAgentsByOwner(address owner) external view returns (uint256[] memory);
```

---

## How to Deploy (Contract Upgrade)

### Prerequisites

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Set env vars (copy the template first: cp .env.example .env)
export SEPOLIA_RPC_URL="https://ethereum-sepolia-rpc.publicnode.com"
export PRIVATE_KEY="<deployer-private-key>"
```

### Build & Test

```bash
cd contracts
forge build
forge test -vvv
```

### Deploy

```bash
# SubscriptionManager
forge create \
  --rpc-url "$SEPOLIA_RPC_URL" \
  --private-key "$PRIVATE_KEY" \
  --legacy \
  --broadcast \
  legacy/src/SubscriptionManager.sol:SubscriptionManager \
  --constructor-args <initialFeeBps>

# IdentityRegistry (no constructor args)
forge create \
  --rpc-url "$SEPOLIA_RPC_URL" \
  --private-key "$PRIVATE_KEY" \
  --legacy \
  --broadcast \
  legacy/src/IdentityRegistry.sol:IdentityRegistry
```

### Verify

```bash
forge verify-contract \
  --rpc-url "$SEPOLIA_RPC_URL" \
  --etherscan-api-key "$ETHERSCAN_API_KEY" \
  <address> \
  legacy/src/SubscriptionManager.sol:SubscriptionManager
```

**主网验证状态（2026-11-05，三链 40 个地址全部 `Pass - Verified`）**

Ethereum（chainId 1）：

| 合约 | 地址 |
|---|---|
| ERC8004SubscriptionManager | `0xF3D14ac4D51BC4B7354838af3137248476D540BD` |
| A2AProtocolRegistry | `0x5a36150C5865B4dA16218724a1c5668561E4d981` |
| TokenPriceOracle | `0xaD710A1fdF77A09e12e6e140Ad30e11cCb8Cb557` |
| SettlementRegistry | `0xca738863ec4015a4cde94408dc6b15f0463cf0a7` |
| SettlementRegistry（备用实例） | `0x26352a7d74c1fc890eb985ebe58671c241ebb2ae` |
| SettlementRegistryVerifier | `0xf5776cd1c856b4517c1ccba7cb8a21966e53c33a` |
| PaymentReputationOracle (V1) | `0x072f387799e329e36131f0422bb406f33975b6d9` |
| PaymentReputationOracleV2 | `0xc1964fd80Da1c924F0fe5380D26C266CE33d398F` |
| ValidationRegistryUpgradeable（实现） | `0x816f55ed43bae6ce0fa73c3f28af898d14ee70fd` |
| ERC1967Proxy（Validation 代理） | `0x7d81Cf6b7cFa21675aFB604C8E6451F5565cAB5e` |
| ERC8004Bootstrap | `0xf85eb9883dba8a088050686c11b94aaa68f83901` |
| ConfigurationRegistry（旧） | `0x2Bf6962301164A301e4fEC9036aB97edcBcE1bCa` |
| MultiEndpointRegistry（旧） | `0xE93fbED3Df2a5D357856f2f2712B3c1Ebb8d026f` |

BNB Smart Chain（chainId 56）：

| 合约 | 地址 |
|---|---|
| ERC8004SubscriptionManager | `0x5a36150C5865B4dA16218724a1c5668561E4d981` |
| A2AProtocolRegistry | `0x97cad48D250C00A394449A5E613773e82b20089D` |
| TokenPriceOracle | `0x328125d56E1A84FcCc5fdF363Ac3F62Fb576fA48` |
| SettlementRegistry | `0x4f623c3DB52cE8b617d96eAed267452a796D03Fa` |
| SettlementRegistry（备用实例） | `0x277f47a2b8aab8328465cf8e14461f1a19a8f681` |
| SettlementRegistryVerifier | `0x4e74d14487adf86c19e14a8da58320bc45e28291` |
| Erc8183Verifier | `0xb3bcf65714c618bd9712d026475498ccf388a6c9` |
| PaymentReputationOracle (V1) | `0x7aef91EE08ceFc3020783D547362c6Fe411943f7` |
| PaymentReputationOracleV2 | `0x16782b8911DbCe39D8841A767417Fd24934C2C13` |
| ValidationRegistryUpgradeable（实现） | `0x259a4ad0d13458d9f82091188082cd81c837aa9c` |
| ERC1967Proxy（Validation 代理） | `0x3d430c9188bBb8Cfac84024449821F92Ee7C1C76` |
| ERC8004Bootstrap | `0x4bc9d83507c02da9b60e435784f90512fdaacbe1` |
| ConfigurationRegistry（旧） | `0xd9B984cF591dc1C3663991e7D75c44C2bDE1a9BB` |
| MultiEndpointRegistry（旧） | `0x80Bc36634693d7935109f5cdbc95E64a9c1bdA6a` |

Base（chainId 8453）：

| 合约 | 地址 |
|---|---|
| ERC8004SubscriptionManager | `0x41A42cDe1bd7AA39a9beB3745Ae08f50e8656B36` |
| A2AProtocolRegistry | `0x88cce24854505e2d3DC8625a0Bf27Cca10f901C1` |
| TokenPriceOracle | `0x97cad48D250C00A394449A5E613773e82b20089D` |
| SettlementRegistry | `0xAA9AD3f55BcbAEFeB3Ba3dE8FD6cC640632fA3fb` |
| SettlementRegistry（备用实例） | `0x517c4735d44ff729c705f07dbc1af5a893106360` |
| SettlementRegistryVerifier | `0xf281926a04a3976e62c441d2ae39a9e506302217` |
| PaymentReputationOracle (V1) | `0x4b9cdbefb6d57b44566c8a0a176836e75650b490` |
| PaymentReputationOracleV2 | `0x7aef91EE08ceFc3020783D547362c6Fe411943f7` |
| ValidationRegistryUpgradeable（实现） | `0x7ea168e7c67cde43589d0bdce7d56858344f464e` |
| ERC1967Proxy（Validation 代理） | `0x17507588a0DacCBa4c30411D4b98F6507C475ae9` |
| ERC8004Bootstrap | `0x4fc8c015f6569006f1d0ced3897b75698595f57d` |
| ConfigurationRegistry（旧） | `0x5EF8c35738311B971A64de64487E1E304Ae53993` |
| MultiEndpointRegistry（旧） | `0xB8065829dBb450B8fC7375D910521EA641EC6Ee5` |

注意：

- `ConfigurationRegistry` / `MultiEndpointRegistry` 是 2026-09 部署的旧版，**当前源码已变更**，必须用部署时的源码（`91de617^`）编译才能匹配；其余合约用当前 `src/` 即可。
- `IdentityRegistry` / `ReputationRegistry` 三链均为 ERC-8004 官方 canonical 单例（`0x8004A169…` / `0x8004BAa1…`），不属本项目部署，验证状态归上游。
- 构造参数取自 `broadcast/<Script>/<chainId>/run-latest.json`，不要手填。
- 编译设置必须与部署时一致：`solc 0.8.24` / `evm cancun` / `optimizer 200` / `via_ir = true`。
- Etherscan V2 单个 key 即可查/验三条链（`chainid=56 / 8453`）；免费档对部分统计类模块（如 `stats`）限链，但 `contract` 模块可用。

### Post-Deploy Checklist

1. Update contract address in `sdk/src/config/config.ts`
2. Update the deployment environment (`NEXT_PUBLIC_SUBSCRIPTION_MANAGER_ADDRESS`, see `frontend/.env.example`)
3. Update this file (`contracts/CONTRACTS.md`)
4. Rebuild SDK dist: `cd sdk && npm run build`
5. Push all changes to GitHub
6. Deploy frontend build to the target server

---

## Version History

| Date | Contract | Version | Address | Changes |
|------|----------|---------|---------|---------|
| 2026-07-13 | IdentityRegistry | v1 | `0xe94ad3...` | Initial deployment |
| 2026-07-13 | SubscriptionManager | v1 | `0x62AB37...` | Initial: subscribe, cancel, verify |
| 2026-07-13 | SubscriptionManager | v2 | `0x04CACa...` | +platform fee, +ERC20, +trial escrow, +releaseFunds |
| 2026-07-13 | SubscriptionManager | v3 | `0xC15fE8...` | Audit fixes: reentrancy guard, state-before-call, fund lock |
