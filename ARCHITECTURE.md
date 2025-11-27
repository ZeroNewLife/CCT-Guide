# 📊 Архитектура и визуальное отображение проекта

## 🏗️ Структура компонентов

```
┌─────────────────────────────────────────────────────────────┐
│                    CCIP Self-Serve Tokens                    │
└─────────────────────────────────────────────────────────────┘

                          config.json
                              ▲
                              │
                    ┌─────────┴─────────┐
                    │                   │
            ┌───────▼────────┐   ┌──────▼──────────┐
            │  DeployToken   │   │  DeployPooling │
            │    Scripts     │   │    Scripts     │
            └───────┬────────┘   └──────┬──────────┘
                    │                   │
            ┌───────▼──────────────────▼────────┐
            │    Smart Contracts (src/)          │
            │  - BurnMintERC677WithCCIPAdmin   │
            │  - Standard ERC677                │
            └───────┬──────────────────┬────────┘
                    │                  │
         ┌──────────▼────┐   ┌────────▼─────────┐
         │  CCIP Router  │   │  Token Pool      │
         │  (on-chain)   │   │  (on-chain)      │
         └──────┬────────┘   └────────┬─────────┘
                │                    │
     ┌──────────▼────────────────────▼──────────┐
     │    Chainlink CCIP Network                 │
     │   (Cross-Chain Messaging)                 │
     └──────────┬────────────────────┬──────────┘
                │                    │
        ┌───────▼──────┐      ┌──────▼────────┐
        │  Sepolia     │      │  Arbitrum     │
        │  (11155111)  │      │  (421614)     │
        │              │      │               │
        │  ┌────────┐  │      │  ┌──────────┐ │
        │  │ Token  │  │      │  │  Token   │ │
        │  │ Pool   │  │      │  │  Pool    │ │
        │  └────────┘  │      │  └──────────┘ │
        └──────────────┘      └────────────────┘
```

## 🔄 Процесс кросс-чейн передачи

```
User на Sepolia                     User на Arbitrum
        │                                    │
        │ 1. Approve & Transfer             │
        │ (tokenAmountToTransfer)            │
        ▼                                    │
┌──────────────────┐                        │
│ Burn/Lock Tokens │                        │
│ на Sepolia       │                        │
└──────────┬───────┘                        │
           │                                │
           │ 2. CCIP Message                │
           │    (через Chainlink Network)   │
           │                                │
           └───────────────────────┬────────▼
                                   │
                          ┌────────▼──────────┐
                          │ Release/Mint      │
                          │ токены на        │
                          │ Arbitrum          │
                          └───────────────────┘
                                   │
                                   ▼
                          User получает токены
                          на Arbitrum Sepolia
```

## 📋 Порядок выполнения скриптов

```
Для каждого чейна (Sepolia & Arbitrum Sepolia):

1. DeployToken.s.sol
   └─> Развертывает BurnMintERC677 или BurnMintERC677WithCCIPAdmin

2. DeployBurnMintTokenPool.s.sol
   └─> Создает пул для управления токенами

3. ClaimAdmin.s.sol
   └─> Запрашивает роль администратора CCIP

4. AcceptAdminRole.s.sol
   └─> Принимает роль администратора CCIP

5. SetPool.s.sol
   └─> Связывает токен с пулом

6. ApplyChainUpdates.s.sol
   └─> Добавляет поддержку удаленной цепи

На Sepolia:

7. MintTokens.s.sol
   └─> Минтит tokenAmountToMint токенов

8. TransferTokens.s.sol
   └─> Отправляет tokenAmountToTransfer на Arbitrum
```

## 🎯 Структура контрактов

```
BurnMintERC677WithCCIPAdmin
│
├─ Наследуется от:
│  └─ IGetCCIPAdmin (интерфейс)
│  └─ BurnMintERC677 (из CCIP lib)
│
├─ Основные функции:
│  ├─ constructor()
│  ├─ setCCIPAdmin(address)
│  ├─ getCCIPAdmin() -> address
│  ├─ mint(address, uint256)
│  ├─ burn(uint256)
│  └─ grantMintAndBurnRoles(address)
│
├─ События:
│  ├─ CCIPAdminSet(address, address)
│  ├─ Transfer(address, address, uint256)
│  └─ Approval(address, address, uint256)
│
└─ Состояние:
   └─ s_ccipAdmin (address)
```

## 📂 Файловая структура

```
script/
├── config.json                          # Конфигурация ⚙️
├── output/
│   ├── deployedToken_sepolia.json       # Результаты Sepolia
│   ├── deployedToken_arbitrumSepolia.json # Результаты Arbitrum
│   ├── deployedTokenPool_sepolia.json
│   └── deployedTokenPool_arbitrumSepolia.json
├── utils/
│   ├── HelperUtils.s.sol                # JSON parsing, chain names
│   └── HelperConfig.s.sol               # Network configuration
├── DeployToken.s.sol                    # 1️⃣
├── DeployBurnMintTokenPool.s.sol        # 2️⃣
├── ClaimAdmin.s.sol                     # 3️⃣
├── AcceptAdminRole.s.sol                # 4️⃣
├── SetPool.s.sol                        # 5️⃣
├── ApplyChainUpdates.s.sol              # 6️⃣
├── MintTokens.s.sol                     # 7️⃣
├── TransferTokens.s.sol                 # 8️⃣
├── AcceptTokenAdminRole.s.sol
├── AddRemotePool.s.sol
├── GetCurrentRateLimits.s.sol
├── GetPoolConfig.s.sol
├── RemoveRemotePool.s.sol
├── SetRateLimitAdmin.s.sol
├── TransferTokenAdminRole.s.sol
├── UpdateAllowList.s.sol
└── UpdateRateLimiters.s.sol

src/
├── BurnMintERC677WithCCIPAdmin.sol     # Основной контракт 🎯
├── Dependencies.sol                     # Импорты

lib/
├── ccip/                                # Chainlink CCIP контракты
│   └── contracts/
│       ├── src/v0.8/ccip/
│       │   ├── interfaces/IGetCCIPAdmin.sol
│       │   ├── libraries/Client.sol
│       │   └── ...
│       └── src/v0.8/shared/token/ERC677/
│           └── BurnMintERC677.sol
└── forge-std/                           # Foundry стандартная библиотека
    └── src/Script.sol

.env                                     # Переменные окружения 🔑
foundry.toml                             # Конфигурация Foundry
package.json                             # npm зависимости
README.md                                # Оригинальная документация
QUICK_START.md                           # Быстрый старт
RUNNING_GUIDE.md                         # Подробная инструкция
```

## 🔐 Ключевые переменные окружения

```bash
SEPOLIA_RPC_URL
    └─> Для подключения к Ethereum Sepolia
        Source: Alchemy или Infura
        Format: https://eth-sepolia.g.alchemy.com/v2/...

ARBITRUM_SEPOLIA_RPC_URL
    └─> Для подключения к Arbitrum Sepolia
        Source: Alchemy или Infura
        Format: https://arb-sepolia.g.alchemy.com/v2/...

ETHERSCAN_API_KEY
    └─> Для верификации контрактов на Etherscan
        Source: https://etherscan.io/apis

ARBISCAN_API_KEY
    └─> Для верификации контрактов на Arbiscan
        Source: https://arbiscan.io/apis
```

## 💾 Состояние после развертывания

```
После успешного выполнения всех шагов:

Sepolia (11155111)
├─ Token Contract
│  └─ address: 0x... (из deployedToken_sepolia.json)
├─ Token Pool
│  └─ address: 0x... (из deployedTokenPool_sepolia.json)
├─ Admin Role: ✅ Claimed & Accepted
├─ Pool configured: ✅
└─ Remote chain support: ✅ Arbitrum (421614)

Arbitrum Sepolia (421614)
├─ Token Contract
│  └─ address: 0x... (из deployedToken_arbitrumSepolia.json)
├─ Token Pool
│  └─ address: 0x... (из deployedTokenPool_arbitrumSepolia.json)
├─ Admin Role: ✅ Claimed & Accepted
├─ Pool configured: ✅
└─ Remote chain support: ✅ Sepolia (11155111)

User Account (на Sepolia)
└─ Balance: tokenAmountToMint токенов 🪙
```

## 🔗 Зависимости между скриптами

```
                   config.json
                        │
          ┌─────────────┼─────────────┐
          │             │             │
     Token Deploy    Pool Deploy   Other Scripts
          │             │
          ├────────┬────┤
          │        │    │
      Claim    SetPool  Apply
      Admin     Config  Updates
          │        │    │
          ├────────┼────┤
          │        │    │
      Accept     Mint/Transfer
      Admin      Tokens
```

## 📊 Сетевые параметры

```
Chain ID | Name              | Символ | RPC Переменная
---------|-------------------|--------|----------------
11155111 | Ethereum Sepolia  | SepoliaETH | SEPOLIA_RPC_URL
421614   | Arbitrum Sepolia  | ArbETH | ARBITRUM_SEPOLIA_RPC_URL

Поддерживаемые пары CCIP:
Sepolia (11155111) <---> Arbitrum Sepolia (421614)
```

## ⚡ Поток выполнения скрипта

```
forge script <Script> --rpc-url <URL> --account <KEY> --broadcast
       │
       ├─> 1. Загрузить скрипт
       │       └─> Прочитать конфигурацию из config.json
       │
       ├─> 2. Подключиться к RPC
       │       └─> Установить соединение с блокчейном
       │
       ├─> 3. Загрузить аккаунт
       │       └─> Расшифровать приватный ключ (prompts для пароля)
       │
       ├─> 4. Симулировать транзакции
       │       └─> Проверить на ошибки
       │
       ├─> 5. Отправить транзакции (--broadcast)
       │       └─> Ждать подтверждения
       │
       ├─> 6. Сохранить результаты
       │       └─> JSON файлы в output/
       │
       └─> 7. Вывести логи
               └─> console.log() в скриптах
```

---

**Общая архитектура:** Decentralized, Cross-Chain, ERC677-based Token System с CCIP интеграцией
