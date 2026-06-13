# SuperPaymaster Registry — 核心业务流程

> 本文档提炼自当前 registry 应用的实际实现，供在新 repo 基于 SDK 重新构建这些流程时参考。
> 网络：Sepolia 测试网（chainId 11155111）。合约地址统一从 `@aastar/shared-config` 获取。

---

## 概览：两种运营模式

| 模式 | 合约 | 特点 | GToken 质押 |
|------|------|------|------------|
| **AOA** | PaymasterV4（独立合约，每个 operator 一个） | operator 完全自主控制，自行维护 EntryPoint 余额 | 30 GT（注册社区） |
| **AOA+** | SuperPaymaster V2（共享合约，多 operator 账户） | 共享合约管理，支持信用系统，有声誉机制 | 30 GT（注册社区）+ 50 GT（注册到 SuperPaymaster） |

---

## 流程一：运营者准入（AOA 模式）

**角色**：社区运营者（首次加入）  
**目标**：成为可用的 AOA Paymaster 运营者

### 前置条件

- MetaMask 已连接，地址为 Sepolia 网络
- 至少 **60 GT**（未注册社区）或 **30 GT**（已注册社区）
- 至少 **0.05 ETH**（Gas 费用）

### 完整步骤

```
Step 0: 准备 GToken
  ├── 途径 A: Faucet 领取（测试网）
  │     GTOKEN_STAKING.faucet() → 领取测试 GT
  └── 途径 B: 购买/兑换（主网）

Step 1: 注册社区到 Registry
  ├── 调用 GTokenStaking.stake(stakeAmount) → 质押 30 GT
  ├── 调用 Registry.registerCommunity({
  │     name, ensName, mode=AOA,
  │     xPNTsToken, paymasterAddress,
  │     allowPermissionlessMint
  │   })
  └── 等待确认，记录 communityAddress（= 钱包地址）

Step 2: 部署 xPNTs 社区代币（可选但推荐）
  ├── 调用 xPNTsFactory.deployToken(
  │     name, symbol, exchangeRate
  │   )
  ├── 记录 xPNTsAddress
  └── 如已注册但未绑定 → 调用 Registry.updateCommunity(xPNTsToken=xPNTsAddress)

Step 3: 部署独立 Paymaster 合约
  ├── 前提：communityAddress 必须在 Registry 中已注册
  ├── 调用 PaymasterFactory.deployPaymaster(
  │     treasury,            // 手续费接收地址
  │     xPNTsTokenAddress,   // 从 xPNTsFactory 获取
  │     entryPointAddress    // ERC-4337 EntryPoint v0.7
  │   )
  └── 记录 paymasterAddress

Step 4: 绑定 MySBT 到 Registry（可选）
  └── 调用 Registry.updateCommunity(supportedSBTs=[MYSBT_ADDRESS])

Step 5: 向 EntryPoint 充值（使 Paymaster 可用）
  └── 调用 EntryPoint.depositTo(paymasterAddress) 附带 ETH
```

### 涉及合约

| 合约 | 操作 |
|------|------|
| `GTokenStaking` | `stake()` |
| `Registry` | `registerCommunity()`, `updateCommunity()` |
| `xPNTsFactory` | `deployToken()` |
| `PaymasterFactory` | `deployPaymaster()` |
| `EntryPoint` | `depositTo()` |

---

## 流程二：运营者准入（AOA+ 模式）

**角色**：社区运营者（接入 SuperPaymaster 共享基础设施）  
**目标**：成为 SuperPaymaster V2 的注册运营者

### 前置条件

- MetaMask 已连接，Sepolia 网络
- 至少 **80 GT**（未注册社区）或 **50 GT**（已注册社区）
- 至少 **1000 aPNTs**（SuperPaymaster 押金）
- 至少 **0.05 ETH**（Gas 费用）
- **重要**：不能同时已部署 AOA Paymaster（两种模式互斥）

### 完整步骤

```
Step 0: 准备 GToken 和 aPNTs（同 AOA 流程 Step 0）

Step 1: 注册社区到 Registry（同 AOA 流程 Step 1，但 mode=SUPER，质押 30 GT）

Step 2: 部署 xPNTs 社区代币（同 AOA 流程 Step 2）

Step 3: 注册到 SuperPaymaster V2
  ├── 调用 GTokenStaking.lockForSuperPaymaster(50 GT)
  │     → 将 50 GT 锁定为 stGToken
  ├── 调用 SuperPaymaster.registerOperator({
  │     stGTokenAmount: 50,
  │     treasury,
  │     xPNTsToken,
  │     supportedSBTs: [MYSBT_ADDRESS]
  │   })
  └── 记录 operator 账户信息（不是独立合约地址）

Step 4: 充值 aPNTs（使 Paymaster 可处理交易）
  └── 调用 SuperPaymaster.depositAPNTs(amount)
```

### SuperPaymaster 账户结构

```typescript
accounts[operatorAddress] = {
  stGTokenLocked: bigint,   // 锁定的 stGToken 数量
  stakedAt: bigint,         // 注册时间戳（非零=已注册）
  aPNTsBalance: bigint,     // 可用 aPNTs 余额
  totalSpent: bigint,       // 历史总支出
  reputationLevel: number,  // 声誉等级 0-5
  reputationScore: bigint,  // 声誉积分
}
```

---

## 流程三：xPNTs 社区代币管理

**角色**：已注册社区运营者  
**目标**：为社区部署和管理专属积分代币

### 部署新代币

```
1. 检查是否已有代币
   xPNTsFactory.hasToken(operatorAddress) → boolean

2. 如未部署，创建新代币
   xPNTsFactory.deployToken(name, symbol, exchangeRate)
   → 触发事件，记录 xPNTsAddress

3. 绑定到 Registry
   Registry.updateCommunity(xPNTsToken=xPNTsAddress)
```

### 铸造 xPNTs（向用户发放积分）

```
xPNTsToken.mint(recipientAddress, amount)
  前提：调用者是 token owner（部署者）
```

### exchangeRate 含义

`exchangeRate` 是 aPNTs → xPNTs 的换算比例（wei 单位，1:1 = `1e18`）。用户用 aPNTs 在 SuperPaymaster 支付 Gas 时，按此比例折算为社区 xPNTs 消耗。

---

## 流程四：用户领取 SBT

**角色**：普通用户（社区成员）  
**目标**：领取社区 MySBT 证明身份

### 前置条件

- MetaMask 或 Safe 多签连接
- 钱包持有至少 **0.4 GT**（其中 0.1 GT 会被扣除为铸造费）

### 步骤

```
1. 连接钱包（支持 MetaMask / Safe App 两种方式）

2. 查询已有 SBT
   MySBT.balanceOf(userAddress) → tokenId（0 表示没有）

3. 查询可加入的社区列表
   Registry.getCommunities(offset, limit)
   → 筛选出 hasMySBT=true（Registry.communities[addr].supportedSBTs 包含 MYSBT_ADDRESS）的社区

4. 选择社区，触发铸造
   GToken.approve(MySBT, 0.4 GT)
   MySBT.mintOrAddMembership(userAddress, communityAddress, metadata)
   → 扣除 0.1 GT 铸造费，剩余 0.3 GT 可退回

5. 查看 SBT 详情和声誉
   MySBT.getUserSBT(userAddress)
   MySBT.getReputation(userAddress)
   MySBT.getMemberships(userAddress) → 所在社区列表
```

### 注意点

- SBT 是灵魂绑定代币（不可转让）
- 一个地址只能有一个 MySBT tokenId，但可以绑定多个社区 membership
- `communityAddress` 必须在 Registry 中已注册且 `isActive=true`

---

## 流程五：运营者批量铸造 SBT

**角色**：已注册社区运营者（Admin 权限）  
**目标**：批量为社区成员铸造 SBT

### 前置条件

- 钱包为 Registry 中注册的社区 owner（通过 `Registry.isRegisteredCommunity()` 验证）
- 钱包持有足够 GT（每个地址需要 0.4 GT）

### 步骤

```
1. 验证 operator 权限
   Registry.isRegisteredCommunity(operatorAddress) → bool
   → 未注册则拒绝访问 Admin 界面

2. 加载社区 metadata（用于 SBT metadata 字段）
   Registry.getCommunityProfile(operatorAddress)

3. 输入批量地址列表（支持 CSV / 手动输入）

4. 预检查（PreMintCheck）
   对每个目标地址：
     a. MySBT.balanceOf(addr) → 是否已有 tokenId
     b. GToken.balanceOf(operatorAddress) → 是否有足够 GT 覆盖全批次
     c. 检查每个目标地址的 GToken 余额是否 ≥ 0.4 GT

5. 确认并执行（逐地址串行）
   对每个地址：
     a. 如目标地址 GT < 0.4 GT → 先 GToken.transfer(addr, 0.4 GT)
     b. GToken.approve(MySBT, 0.4 GT)（由目标地址发起或 operator 代为处理）
     c. MySBT.mintOrAddMembership(addr, operatorAddress, metadata)
   
   执行过程支持进度回调（BatchExecutionProgress）

6. 结果汇总
   返回每个地址的成功/失败状态、txHash、gasUsed
```

### 关键约束

- `mintOrAddMembership` 的调用者必须是 communityAddress（operator 钱包），不能由第三方代为批量铸造
- 如目标地址没有 GT，operator 需要先转账 GT，这会产生额外 Gas

---

## 流程六：Paymaster 日常运营（AOA 模式）

**角色**：已部署 AOA Paymaster 的运营者  
**目标**：维持 Paymaster 正常运行，调整配置

### 查看 Paymaster 状态

```
PaymasterV4.owner()            → operator 地址
PaymasterV4.treasury()         → 手续费地址
PaymasterV4.serviceFeeRate()   → 手续费率（basis points）
PaymasterV4.paused()           → 是否暂停
PaymasterV4.maxGasCostCap()    → 单笔最大 Gas 上限

EntryPoint.balanceOf(paymasterAddress)    → 可用余额
EntryPoint.getDepositInfo(paymasterAddress) → 质押/余额详情

GTokenStaking.getStakeInfo(paymasterAddress) → 注册质押详情
```

### 充值 EntryPoint

```
EntryPoint.depositTo(paymasterAddress) 附带 ETH
→ 增加 Paymaster 可用来 sponsor 交易的 ETH
```

### 更新配置

```
PaymasterV4.setServiceFeeRate(newRate)   → 调整手续费率
PaymasterV4.setTreasury(newAddress)     → 更改收款地址
PaymasterV4.setSupportedSBTs([...])     → 更新支持的 SBT 列表
PaymasterV4.setGasToken(address)        → 更新 Gas 代币地址
PaymasterV4.pause() / unpause()         → 暂停/恢复
```

---

## 流程七：Paymaster 日常运营（AOA+ 模式）

**角色**：已注册 SuperPaymaster 的运营者  
**目标**：维持 SuperPaymaster 账户健康，充值 aPNTs

### 查看账户状态

```
SuperPaymaster.accounts(operatorAddress) → {
  stGTokenLocked,    // 锁定的质押数量
  stakedAt,          // 注册时间
  aPNTsBalance,      // 当前可用 aPNTs
  totalSpent,        // 历史总消耗
  reputationLevel,   // 声誉等级
  reputationScore
}
```

### 充值 aPNTs

```
aPNTs.approve(SuperPaymaster, amount)
SuperPaymaster.depositAPNTs(amount)
```

### 声誉等级说明

| 等级 | 描述 | 影响 |
|------|------|------|
| 0 | 新注册 | 基础信用额度 |
| 1-2 | 活跃运营 | 信用额度提升 |
| 3-4 | 高质量运营 | 更高信用额度 |
| 5 | 顶级运营者 | 最高信用额度 |

---

## 流程八：资源状态检查（前置检查）

在进入部署向导前，系统会并发检查以下所有条件。新 SDK 实现时应封装为独立的 `checkResources(walletAddress, mode)` 函数。

### AOA 模式检查项

```typescript
{
  isCommunityRegistered: bool,     // Registry.communities(addr).registeredAt != 0
  hasXPNTs: bool,                  // xPNTsFactory.hasToken(addr)
  xPNTsAddress?: string,
  hasPaymaster: bool,              // PaymasterFactory.hasPaymaster(addr)
  paymasterAddress?: string,
  hasSBTBinding: bool,             // Registry.getCommunityProfile(addr).supportedSBTs 包含 MySBT
  gTokenBalance: string,           // GToken.balanceOf(addr)
  requiredGToken: "30" | "60",     // 已注册:30, 未注册:60
  hasEnoughGToken: bool,
  ethBalance: string,
  requiredETH: "0.05",
  hasEnoughETH: bool,
}
```

### AOA+ 模式额外检查项

```typescript
{
  hasAOAPaymaster: bool,              // 冲突检查：已有 AOA Paymaster 则不能加入 AOA+
  hasSuperPaymasterRegistered: bool,  // SuperPaymaster.accounts(addr).stakedAt > 0
  aPNTsBalance: string,               // testTokens.aPNTs.balanceOf(addr)
  requiredAPNTs: "1000",
  hasEnoughAPNTs: bool,
  requiredGToken: "50" | "80",        // 已注册:50, 未注册:80
}
```

### 缓存策略

- 检查结果缓存 60 分钟（localStorage，key 前缀 `spm_resource_*`）
- **只缓存成功结果**（余额除外）：isRegistered=true、hasToken=true 等才缓存，false 不缓存（下次仍会重新查链）
- 用户手动点击刷新 → 清除该地址所有缓存 key

---

## Token 角色总结

| Token | 符号 | 用途 |
|-------|------|------|
| GToken | GT | 治理代币，用于质押到 Registry/SuperPaymaster |
| stGToken | stGT | 质押后获得的凭证，锁定给 SuperPaymaster |
| xPNTs | 社区自定义 | 社区积分，用于 Paymaster Gas 支付 |
| aPNTs | aPNT | 测试网全局积分，SuperPaymaster 的记账单位 |
| MySBT | — | 灵魂绑定身份凭证，不可转让 |

---

## 合约依赖关系图

```
GTokenStaking ←──── GToken（质押/解锁）
      │
      ├── AOA 路径:
      │   Registry.registerCommunity()
      │       ↓
      │   PaymasterFactory.deployPaymaster()
      │       ↓
      │   PaymasterV4（独立合约）
      │       ↓
      │   EntryPoint.depositTo()
      │
      └── AOA+ 路径:
          Registry.registerCommunity()
              ↓
          GTokenStaking.lockForSuperPaymaster()
              ↓
          SuperPaymaster.registerOperator()
              ↓
          SuperPaymaster.depositAPNTs()
                            ↑
                         aPNTs Token

MySBT ←── Community Operator（mintOrAddMembership）
  ↑            ↑
用户自铸      批量铸造（Admin）
```

---

## SDK 重构建议

在新 repo 中基于 SDK 重建时，建议按以下层次封装：

### Layer 1 — 读取层（无需钱包）

```typescript
// 检查状态（只读 RPC）
sdk.registry.getCommunity(address)
sdk.registry.getCommunities(offset, limit)
sdk.paymasterFactory.hasPaymaster(address)
sdk.xPNTsFactory.hasToken(address)
sdk.superPaymaster.getAccount(address)
sdk.mySBT.getUserSBT(address)
sdk.mySBT.getMemberships(address)
```

### Layer 2 — 写入层（需要钱包签名）

```typescript
// 各流程的原子操作
sdk.gToken.stake(amount)
sdk.registry.registerCommunity(params)
sdk.registry.updateCommunity(params)
sdk.xPNTsFactory.deployToken(params)
sdk.paymasterFactory.deployPaymaster(params)
sdk.superPaymaster.registerOperator(params)
sdk.superPaymaster.depositAPNTs(amount)
sdk.mySBT.mint(communityAddress, metadata)
sdk.mySBT.mintOrAddMembership(userAddress, communityAddress, metadata)
sdk.entryPoint.depositTo(paymasterAddress, ethAmount)
```

### Layer 3 — 流程层（组合多个原子操作）

```typescript
// 端到端业务流程
sdk.flows.onboardAOA(walletAddress, params)     // 流程一
sdk.flows.onboardAOAPlus(walletAddress, params) // 流程二
sdk.flows.batchMintSBT(addresses, metadata)     // 流程五
sdk.flows.checkResources(walletAddress, mode)   // 流程八
```
