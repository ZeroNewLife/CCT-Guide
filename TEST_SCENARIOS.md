# 🧪 Тестовые сценарии и примеры

## Сценарий 1: Простое развертывание и минтинг (Локальное тестирование)

Этот сценарий тестирует развертывание контракта и минтинг без отправки в сеть.

### Команды:

```bash
cd /home/zero/ccip-cct-starter
source .env

# 1. Компиляция
forge build

# 2. Просмотр скрипта без отправки (dry-run)
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account my-wallet \
  --sender 0x1234... \
  2>&1 | grep -E "Script|Deploying|address"
```

### Ожидаемый результат:

```
[⠊] Compiling...
No files changed, compilation skipped

Script started...
Deployed BurnMintERC677 at: 0xabcd...
Granted mint and burn roles to: 0x1234...
```

### Что происходит:

1. Forge компилирует скрипт
2. Подключается к Sepolia RPC
3. Симулирует развертывание контракта
4. **НЕ** отправляет транзакцию (нет `--broadcast`)

---

## Сценарий 2: Развертывание на Sepolia (С отправкой)

### Команды:

```bash
#!/bin/bash
cd /home/zero/ccip-cct-starter
source .env

KEYSTORE_NAME="my-wallet"
MY_ADDRESS="0x1234567890123456789012345678901234567890"

# Шаг 1: Развертывание токена
echo "📦 Deploying token on Sepolia..."
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account $KEYSTORE_NAME \
  --broadcast \
  --sender $MY_ADDRESS 2>&1 | tee sepolia_token_deploy.log

# Извлечь адрес токена
TOKEN_ADDRESS=$(jq -r '.deployedToken_sepolia' script/output/deployedToken_sepolia.json)
echo "✅ Token deployed at: $TOKEN_ADDRESS"

# Шаг 2: Проверить баланс
echo "🔍 Checking token balance..."
cast call $TOKEN_ADDRESS "balanceOf(address)(uint256)" $MY_ADDRESS \
  --rpc-url $SEPOLIA_RPC_URL
```

### Ожидаемый результат:

```
...
================================================================================
Chain 11155111
Estimated gas price: 1.5 gwei
Sending transactions... ▓▓▓▓▓▓▓▓▓▓ (1/1)

Waiting for receipts... ▓▓▓▓▓▓▓▓▓▓ (1/1)

        blockHash: 0xabcd...
        blockNumber: 6123456
        transactionHash: 0xdef0...
        gasUsed: 450000
        status: 1 (success)
================================================================================

✅ Token deployed at: 0xabcd1234...
```

---

## Сценарий 3: Полный цикл кросс-чейн

### Этап 1: Подготовка (один раз)

```bash
#!/bin/bash
set -e  # Остановиться при ошибке

cd /home/zero/ccip-cct-starter
source .env

# Конфигурация
KEYSTORE_NAME="my-wallet"
MY_ADDRESS="0x..." # Ваш адрес

echo "========================================="
echo "     CCIP Cross-Chain Token Setup"
echo "========================================="

# Убедиться в компиляции
echo "1️⃣  Compiling..."
forge build --quiet

# Получить адреса
echo "2️⃣  Reading addresses..."
cast wallet list --keystore ~/.foundry/keystores/
```

### Этап 2: Развертывание на обеих сетях

```bash
#!/bin/bash

deploy_to_network() {
    local network=$1
    local rpc_url=$2
    
    echo "🚀 Deploying to $network..."
    
    # Deploy Token
    forge script script/DeployToken.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS \
        --gas-limit 10000000
    
    # Deploy Pool
    forge script script/DeployBurnMintTokenPool.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS \
        --gas-limit 10000000
    
    # Claim Admin
    forge script script/ClaimAdmin.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS
    
    # Accept Admin
    forge script script/AcceptAdminRole.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS
    
    # Set Pool
    forge script script/SetPool.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS
    
    # Apply Chain Updates
    forge script script/ApplyChainUpdates.s.sol \
        --rpc-url $rpc_url \
        --account $KEYSTORE_NAME \
        --broadcast \
        --sender $MY_ADDRESS
}

# Deploy на Sepolia
deploy_to_network "Sepolia" "$SEPOLIA_RPC_URL"

# Deploy на Arbitrum Sepolia
deploy_to_network "Arbitrum Sepolia" "$ARBITRUM_SEPOLIA_RPC_URL"

echo "✅ Deployment complete!"
```

### Этап 3: Использование (на Sepolia)

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter
source .env

KEYSTORE_NAME="my-wallet"
MY_ADDRESS="0x..."

echo "💰 Minting tokens..."
forge script script/MintTokens.s.sol \
    --rpc-url $SEPOLIA_RPC_URL \
    --account $KEYSTORE_NAME \
    --broadcast \
    --sender $MY_ADDRESS

echo "⏳ Waiting 30 seconds for confirmations..."
sleep 30

echo "🔄 Transferring cross-chain (Sepolia -> Arbitrum)..."
forge script script/TransferTokens.s.sol \
    --rpc-url $SEPOLIA_RPC_URL \
    --account $KEYSTORE_NAME \
    --broadcast \
    --sender $MY_ADDRESS

echo "✅ Transfer initiated! Check the other chain in 5-10 minutes."
```

---

## Сценарий 4: Проверка и верификация

### Проверить информацию о токене

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter
source .env

# Получить адрес токена
TOKEN_ADDRESS=$(jq -r '.deployedToken_sepolia' script/output/deployedToken_sepolia.json)

echo "🔍 Token Information (Sepolia)"
echo "================================"

echo "Token Address: $TOKEN_ADDRESS"

echo -n "Name: "
cast call $TOKEN_ADDRESS "name()(string)" --rpc-url $SEPOLIA_RPC_URL

echo -n "Symbol: "
cast call $TOKEN_ADDRESS "symbol()(string)" --rpc-url $SEPOLIA_RPC_URL

echo -n "Decimals: "
cast call $TOKEN_ADDRESS "decimals()(uint8)" --rpc-url $SEPOLIA_RPC_URL

echo -n "Total Supply: "
cast call $TOKEN_ADDRESS "totalSupply()(uint256)" --rpc-url $SEPOLIA_RPC_URL | \
    xargs -I {} printf "%d\n" {}

echo -n "Owner: "
cast call $TOKEN_ADDRESS "owner()(address)" --rpc-url $SEPOLIA_RPC_URL

MY_ADDRESS="0x..."
echo -n "Your Balance: "
cast call $TOKEN_ADDRESS "balanceOf(address)(uint256)" $MY_ADDRESS \
    --rpc-url $SEPOLIA_RPC_URL | xargs -I {} printf "%d\n" {}
```

### Проверить статус админа

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter
source .env

TOKEN_ADDRESS=$(jq -r '.deployedToken_sepolia' script/output/deployedToken_sepolia.json)

echo "🔐 Admin Status"
echo "==============="

# Если контракт имеет getCCIPAdmin()
echo -n "CCIP Admin: "
cast call $TOKEN_ADDRESS "getCCIPAdmin()(address)" --rpc-url $SEPOLIA_RPC_URL 2>/dev/null || \
    echo "N/A (standard token)"

# Получить владельца
echo -n "Owner: "
cast call $TOKEN_ADDRESS "owner()(address)" --rpc-url $SEPOLIA_RPC_URL
```

---

## Сценарий 5: Отладка и диагностика

### Проверить последнюю развернутую транзакцию

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter

# Найти последний лог скрипта
LATEST_LOG=$(find . -name "*.json" -path "*/broadcast/*" -type f -exec ls -t {} + | head -1)

echo "Latest deployment:"
cat "$LATEST_LOG" | jq '.transactions[] | {to, from, hash}'
```

### Просмотреть историю развертывания

```bash
# Список всех адресов развернутых контрактов
echo "Sepolia:"
jq . script/output/deployedToken_sepolia.json 2>/dev/null || echo "Not deployed yet"

echo ""
echo "Arbitrum Sepolia:"
jq . script/output/deployedToken_arbitrumSepolia.json 2>/dev/null || echo "Not deployed yet"
```

### Проверить RPC соединение

```bash
#!/bin/bash
source .env

echo "Testing RPC connections..."

echo -n "Sepolia: "
cast chain-id --rpc-url $SEPOLIA_RPC_URL 2>/dev/null && echo "✅" || echo "❌"

echo -n "Arbitrum Sepolia: "
cast chain-id --rpc-url $ARBITRUM_SEPOLIA_RPC_URL 2>/dev/null && echo "✅" || echo "❌"
```

---

## Сценарий 6: Тестирование на локальной вилке (Fork Testing)

Используйте Foundry's fork feature для тестирования без отправки в сеть:

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter
source .env

# Создать локальный форк Sepolia
echo "Creating local fork of Sepolia..."
anvil --fork-url $SEPOLIA_RPC_URL --chain-id 11155111 &
ANVIL_PID=$!

sleep 2

echo "Running deployment script against local fork..."
forge script script/DeployToken.s.sol \
  --rpc-url http://127.0.0.1:8545 \
  --account local \
  --broadcast \
  --sender 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266

# Убить anvil
kill $ANVIL_PID
```

---

## Сценарий 7: Обновление конфигурации и переразвертывание

```bash
#!/bin/bash

cd /home/zero/ccip-cct-starter

# Отредактировать конфиг
echo "Current config:"
jq '.BnMToken' script/config.json

echo ""
echo "Updating config..."

# Обновить название и символ токена
jq '.BnMToken.name = "My New Token" | .BnMToken.symbol = "MNT"' \
    script/config.json > script/config.json.tmp && \
    mv script/config.json.tmp script/config.json

echo "New config:"
jq '.BnMToken' script/config.json

source .env
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account my-wallet \
  --broadcast \
  --sender 0x...
```

---

## Сценарий 8: Обработка ошибок

### Недостаточно средств

```bash
# Получить текущий баланс
cast balance $MY_ADDRESS --rpc-url $SEPOLIA_RPC_URL

# Получить из faucet
# https://sepoliafaucet.com/
```

### RPC недоступен

```bash
# Проверить RPC
curl -X POST https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}'

# Если ошибка, проверить API ключ в .env
```

### Транзакция отклонена

```bash
# Симулировать без отправки
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account my-wallet \
  --sender 0x... \
  -vvv  # Verbose mode для деталей ошибки
```

---

## ✅ Чек-лист для полного тестирования

- [ ] `forge build` успешно компилируется
- [ ] Переменные окружения загружены (`source .env`)
- [ ] RPC соединения работают (`cast chain-id`)
- [ ] Есть тестовые ETH на обеих сетях
- [ ] Развертывание токена успешно
- [ ] Развертывание пула успешно
- [ ] Admin roles успешно установлены
- [ ] Минтинг работает
- [ ] Баланс верный
- [ ] Кросс-чейн передача инициирована
- [ ] Токены появляются на удаленной цепи (5-10 минут)

---

## 📊 Типичные времена выполнения

| Операция | Sepolia | Arbitrum |
|----------|---------|----------|
| Deploy Token | 20-40 сек | 10-20 сек |
| Deploy Pool | 30-60 сек | 20-40 сек |
| Claim Admin | 10-20 сек | 5-15 сек |
| Accept Admin | 10-20 сек | 5-15 сек |
| Set Pool | 15-30 сек | 10-20 сек |
| Apply Updates | 20-40 сек | 10-20 сек |
| Mint Tokens | 15-30 сек | N/A |
| Transfer (CCIP) | 20-40 сек | Получение: 5-10 мин |

---

**Всегда выполняйте сценарии в порядке, указанном в документации!**
