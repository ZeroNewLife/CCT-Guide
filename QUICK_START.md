# 🚀 Быстрая шпаргалка по запуску

## Предварительная подготовка (один раз)

```bash
cd /home/zero/ccip-cct-starter
source .env

# Создать новый кошелек (если нет)
# cast wallet new my-wallet --keystore ~/.foundry/keystores/

# Получить адрес своего кошелька
cast wallet list --keystore ~/.foundry/keystores/
```

## Полный цикл развертывания (копипаст)

```bash
#!/bin/bash
set -e

cd /home/zero/ccip-cct-starter
source .env

# Замените на свои значения
KEYSTORE_NAME="my-wallet"
MY_ADDRESS="0x..." # Ваш адрес

# Компиляция
echo "=== Building project ==="
forge build

# SEPOLIA: Развертывание и конфигурация
echo "=== Deploying on Sepolia ==="
forge script script/DeployToken.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/DeployBurnMintTokenPool.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/ClaimAdmin.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/AcceptAdminRole.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/SetPool.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/ApplyChainUpdates.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS

# ARBITRUM: Развертывание и конфигурация
echo "=== Deploying on Arbitrum Sepolia ==="
forge script script/DeployToken.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/DeployBurnMintTokenPool.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/ClaimAdmin.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/AcceptAdminRole.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/SetPool.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS
forge script script/ApplyChainUpdates.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS

# Использование
echo "=== Minting tokens on Sepolia ==="
forge script script/MintTokens.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS

echo "=== Transferring tokens cross-chain ==="
forge script script/TransferTokens.s.sol --rpc-url $SEPOLIA_RPC_URL --account $KEYSTORE_NAME --broadcast --sender $MY_ADDRESS

echo "=== All done! ==="
```

## Отдельные команды

```bash
# Компиляция
forge build

# Просмотр без отправки (dry-run)
forge script script/DeployToken.s.sol --rpc-url $SEPOLIA_RPC_URL --account my-wallet --sender 0x...

# Развертывание с отправкой
forge script script/DeployToken.s.sol --rpc-url $SEPOLIA_RPC_URL --account my-wallet --broadcast --sender 0x...

# На Arbitrum вместо Sepolia
forge script script/DeployToken.s.sol --rpc-url $ARBITRUM_SEPOLIA_RPC_URL --account my-wallet --broadcast --sender 0x...

# Проверка баланса
cast balance 0x... --rpc-url $SEPOLIA_RPC_URL

# Информация о сети
cast chain-id --rpc-url $SEPOLIA_RPC_URL
```

## Настройка токена (script/config.json)

```json
{
  "BnMToken": {
    "name": "My Token",           // Измените название
    "symbol": "MTK",              // Измените символ
    "decimals": 18,
    "maxSupply": 0,               // 0 = неограниченный
    "withGetCCIPAdmin": false,
    "ccipAdminAddress": "0x0000000000000000000000000000000000000000"
  },
  "tokenAmountToMint": 1000000000000000000000,  // 1000 токенов с 18 decimals
  "tokenAmountToTransfer": 10000,               // Для кросс-чейна
  "feeType": "link",                            // или "native"
  "remoteChains": {
    "11155111": 421614,  // Sepolia -> Arbitrum Sepolia
    "421614": 11155111   // Arbitrum Sepolia -> Sepolia
  }
}
```

## Переменные окружения (.env)

```bash
# Уже настроены:
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/...
ARBITRUM_SEPOLIA_RPC_URL=https://arb-sepolia.g.alchemy.com/v2/...
ETHERSCAN_API_KEY=...
ARBISCAN_API_KEY=...

# Загружение:
source .env
```

## Чек-лист перед запуском

- [ ] `source .env` - загружены переменные окружения
- [ ] `forge build` успешно - проект компилируется
- [ ] У вас есть тестовые ETH на обоих сетях (Sepolia, Arbitrum Sepolia)
- [ ] Создан кошелек `cast wallet new my-wallet`
- [ ] Вы знаете свой адрес из кошелька
- [ ] Отредактирован `script/config.json` (если нужно)

## Сетевые параметры

| Сеть | Chain ID | RPC | Экспторер |
|------|----------|-----|-----------|
| Ethereum Sepolia | 11155111 | $SEPOLIA_RPC_URL | https://sepolia.etherscan.io |
| Arbitrum Sepolia | 421614 | $ARBITRUM_SEPOLIA_RPC_URL | https://sepolia.arbiscan.io |

## Типичные ошибки и решения

| Ошибка | Решение |
|--------|---------|
| "Invalid account" | Создайте кошелек: `cast wallet new my-wallet` |
| "Insufficient funds" | Получите тестовые токены с faucet |
| "RPC URL not set" | Выполните `source .env` |
| "Transaction reverted" | Проверьте конфигурацию в `script/config.json` |
| "Chain selector not defined" | Проверьте `remoteChains` в config.json |

## Получение тестовых токенов

- **Sepolia ETH**: https://sepoliafaucet.com/
- **Arbitrum Sepolia ETH**: https://faucets.chain.link/arbitrum-sepolia
- **LINK токены**: https://faucets.chain.link/

---

**Статус проекта:** ✅ Готов к запуску
