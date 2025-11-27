# 🔧 Решение проблем (Troubleshooting)

## ❌ Распространенные ошибки и решения

### 1. "No files changed, compilation skipped" после обновления кода

**Проблема:** Forge кеширует результаты компиляции

**Решение:**
```bash
forge build --force
```

---

### 2. "Invalid account" или "Account not found"

**Проблема:** Кошелек не создан или имя указано неправильно

**Решение:**
```bash
# Список созданных кошельков
cast wallet list --keystore ~/.foundry/keystores/

# Создать новый кошелек
cast wallet new my-wallet --keystore ~/.foundry/keystores/

# Получить адрес кошелька
cast wallet address my-wallet --keystore ~/.foundry/keystores/
```

**Примечание:** Используйте имя **без расширения** в `--account`

---

### 3. "rpc url not provided" или "invalid rpc url"

**Проблема:** Переменные окружения не загружены

**Решение:**
```bash
# Проверить .env файл существует
ls -l .env

# Загрузить переменные
source .env

# Проверить переменные
echo $SEPOLIA_RPC_URL
echo $ARBITRUM_SEPOLIA_RPC_URL

# Если пусто, добавить в .env:
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
ARBITRUM_SEPOLIA_RPC_URL=https://arb-sepolia.g.alchemy.com/v2/YOUR_KEY
```

---

### 4. "Insufficient funds for gas * price + value"

**Проблема:** Недостаточно ETH для оплаты гаса

**Решение:**
```bash
# Проверить баланс
cast balance <your-address> --rpc-url $SEPOLIA_RPC_URL

# Если баланс 0, получить тестовые ETH:
# Sepolia: https://sepoliafaucet.com/
# Arbitrum Sepolia: https://faucets.chain.link/arbitrum-sepolia

# Проверить баланс снова (может потребоваться несколько минут)
cast balance <your-address> --rpc-url $SEPOLIA_RPC_URL
```

**Типичные затраты газа:**
- DeployToken: ~400,000-500,000 gas
- DeployPool: ~600,000-800,000 gas
- Другие операции: ~100,000-200,000 gas

**Рекомендуемый баланс:** 0.5 ETH на каждой сети

---

### 5. "ChainNotSupported" или "chain selector not defined"

**Проблема:** Пара цепей не поддерживается или неправильно настроена

**Решение:**
```bash
# Проверить config.json
cat script/config.json | jq '.remoteChains'

# Убедиться, что цепи указаны правильно:
# "11155111": 421614  - Sepolia -> Arbitrum Sepolia
# "421614": 11155111  - Arbitrum Sepolia -> Sepolia

# Проверить поддерживаемые цепи CCIP:
# https://docs.chain.link/ccip/supported-networks
```

---

### 6. "Transaction reverted"

**Проблема:** Транзакция была отклонена блокчейном

**Решение:**
```bash
# Запустить скрипт в verbose режиме для деталей ошибки
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account my-wallet \
  -vvv \
  --sender <your-address>

# Проверить требования:
# 1. Правильные адреса в config.json
# 2. Правильные цепи (chain ID)
# 3. Достаточно прав (owner/admin)
```

---

### 7. "Contract already deployed at address"

**Проблема:** Контракт с этим адресом уже существует

**Решение:**
```bash
# Опции:
# 1. Использовать другой адрес (другой кошелек)
# 2. Обновить config.json с новыми параметрами
# 3. Очистить кеш (но это не изменит на блокчейне)

# Никогда не удаляйте контракты - они постоянны на блокчейне!
# Просто развертывайте новый контракт

# Сохранить адрес старого контракта
jq . script/output/deployedToken_sepolia.json > script/output/deployedToken_sepolia_backup.json
```

---

### 8. "Prompt closed, cannot read answer"

**Проблема:** Forge не может прочитать пароль для ключа (проблема с TTY)

**Решение:**
```bash
# Убедиться, что терминал интерактивный
# Если используется в скрипте, добавить expect или передать пароль через stdin:

# Вариант 1: Через echo (менее безопасно)
echo "your-password" | forge script ... --account my-wallet ...

# Вариант 2: Использовать .env для пароля (экспериментально)
export KEYSTORE_PASSWORD="your-password"
forge script ... --account my-wallet ...

# Вариант 3: Запустить интерактивно
forge script script/DeployToken.s.sol ... --account my-wallet
# Введите пароль вручную
```

---

### 9. "error: could not compile Solidity code"

**Проблема:** Ошибка компиляции в контрактах

**Решение:**
```bash
# Проверить версию компилятора
solc --version

# Убедиться в foundry.toml
cat foundry.toml | grep solc_version

# Должна быть 0.8.24

# Полная перекомпиляция
forge clean
forge build

# Проверить синтаксис
forge build -vv
```

---

### 10. "CCIP Router not found at address"

**Проблема:** CCIP Router контракт не существует на этой цепи

**Решение:**
```bash
# Убедиться, что используется правильная цепь:
# CCIP поддерживается только на:
# - Ethereum Sepolia (11155111)
# - Arbitrum Sepolia (421614)
# - И некоторые другие (проверить: https://docs.chain.link/ccip/supported-networks)

# Проверить config.json
jq '.remoteChains' script/config.json
```

---

### 11. Скрипт зависает при отправке транзакции

**Проблема:** Forge ждет подтверждения транзакции

**Решение:**
```bash
# Это нормальное поведение - просто подождите
# Обычно требуется 20-60 секунд для подтверждения

# Если процесс завис более чем на 5 минут:
# 1. Прервать (Ctrl+C)
# 2. Проверить статус транзакции на Etherscan
# 3. Перезапустить скрипт (он обнаружит уже развернутый контракт)
```

---

### 12. "Invalid JSON RPC response"

**Проблема:** RPC сервер не отвечает или перегружен

**Решение:**
```bash
# Проверить RPC URL
curl -X POST $SEPOLIA_RPC_URL \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}'

# Если не работает:
# 1. Убедиться, что API ключ правильный
# 2. Проверить лимиты на сервисе Alchemy/Infura
# 3. Попробовать другой RPC провайдер

# Альтернативные RPC:
# Sepolia: https://rpc.sepolia.org
# Arbitrum Sepolia: https://sepolia-rollup.arbitrum.io/rpc
```

---

## 🔍 Команды диагностики

### Полная проверка окружения

```bash
#!/bin/bash
set -e

echo "=== Environment Diagnostics ==="
echo ""

echo "1. Foundry Version:"
forge --version
echo ""

echo "2. Solidity Compiler:"
solc --version
echo ""

echo "3. Environment Variables:"
echo "   SEPOLIA_RPC_URL: ${SEPOLIA_RPC_URL:0:50}..."
echo "   ARBITRUM_SEPOLIA_RPC_URL: ${ARBITRUM_SEPOLIA_RPC_URL:0:50}..."
echo "   ETHERSCAN_API_KEY: ${ETHERSCAN_API_KEY:0:10}..."
echo "   ARBISCAN_API_KEY: ${ARBISCAN_API_KEY:0:10}..."
echo ""

echo "4. RPC Connectivity:"
echo -n "   Sepolia: "
cast chain-id --rpc-url $SEPOLIA_RPC_URL && echo "✅" || echo "❌"

echo -n "   Arbitrum Sepolia: "
cast chain-id --rpc-url $ARBITRUM_SEPOLIA_RPC_URL && echo "✅" || echo "❌"
echo ""

echo "5. Keystores:"
ls ~/.foundry/keystores/ 2>/dev/null || echo "   No keystores found"
echo ""

echo "6. Project Structure:"
echo "   - src/: $(ls -1 src/ | wc -l) files"
echo "   - script/: $(ls -1 script/*.s.sol 2>/dev/null | wc -l) scripts"
echo "   - lib/: $(ls -1d lib/*/ | wc -l) libraries"
echo ""

echo "7. Compilation:"
forge build --quiet 2>&1 && echo "   ✅ Build successful" || echo "   ❌ Build failed"
echo ""

echo "=== Diagnostics Complete ==="
```

---

### Проверить последнюю развернутую транзакцию

```bash
#!/bin/bash

# Найти самый новый файл в broadcast директории
LATEST=$(find . -path "*/broadcast/DeployToken.s.sol/*/run-latest.json" -o \
               -path "*/broadcast/DeployToken.s.sol/*/*.json" | \
         xargs ls -t | head -1)

if [ -n "$LATEST" ]; then
    echo "Latest deployment transaction:"
    jq '.transactions[0] | {to, from, hash, gasUsed}' "$LATEST"
else
    echo "No deployment history found"
fi
```

---

### Проверить баланс и статус адреса

```bash
#!/bin/bash

ADDRESS="0x1234567890123456789012345678901234567890"

echo "=== Address Status on Sepolia ==="
echo "Address: $ADDRESS"
echo "Balance: $(cast balance $ADDRESS --rpc-url $SEPOLIA_RPC_URL) wei"
echo "Nonce: $(cast nonce $ADDRESS --rpc-url $SEPOLIA_RPC_URL)"
echo ""

echo "=== Address Status on Arbitrum Sepolia ==="
echo "Address: $ADDRESS"
echo "Balance: $(cast balance $ADDRESS --rpc-url $ARBITRUM_SEPOLIA_RPC_URL) wei"
echo "Nonce: $(cast nonce $ADDRESS --rpc-url $ARBITRUM_SEPOLIA_RPC_URL)"
```

---

## 📞 Получить помощь

### Проверить логи

```bash
# Последний лог скрипта
ls -t *.log 2>/dev/null | head -1 | xargs cat

# Логи компиляции
forge build 2>&1 | tee build.log

# Полные логи выполнения скрипта
forge script script/DeployToken.s.sol ... -vvvv 2>&1 | tee full.log
```

### Найти информацию онлайн

- **Foundry Docs**: https://book.getfoundry.sh/
- **Chainlink CCIP**: https://docs.chain.link/ccip
- **Etherscan (Sepolia)**: https://sepolia.etherscan.io/
- **Arbiscan (Arbitrum)**: https://sepolia.arbiscan.io/
- **Solidity Docs**: https://docs.soliditylang.org/

### Получить поддержку

1. Проверить логи ошибки
2. Запустить диагностику
3. Поискать в документации
4. Создать issue на GitHub с полными логами

---

## 🎯 Отладочный чек-лист

При возникновении ошибки проверьте:

- [ ] Проект компилируется (`forge build`)
- [ ] RPC URL правильный и работает
- [ ] .env файл загружен (`source .env`)
- [ ] Адрес имеет достаточно ETH
- [ ] Используется правильная сеть (Sepolia/Arbitrum)
- [ ] config.json содержит правильные данные
- [ ] Кошелек создан (`cast wallet list`)
- [ ] Предыдущие шаги выполнены успешно
- [ ] Логи содержат точное сообщение об ошибке
- [ ] Аккаунт не использует `--broadcast` при диагностике

---

**Помните:** Всегда читайте полное сообщение об ошибке. Часто оно содержит решение!
