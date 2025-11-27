# Руководство по запуску и тестированию проекта CCIP Self-Serve Tokens

## 📋 Обзор проекта

Этот проект содержит набор Foundry скриптов для взаимодействия с контрактами CCIP 1.5 (Chainlink Cross-Chain Interoperability Protocol). Проект позволяет развертывать токены ERC677 с поддержкой кросс-чейна и передавать их между различными блокчейнами.

### ✅ Статус проекта

- **Компиляция**: ✅ Успешно
- **Тесты**: Проект не содержит автоматических тестов (используются Foundry скрипты вместо test-контрактов)
- **Зависимости**: ✅ Все установлены

---

## 🔧 Настройка окружения

### Необходимые переменные окружения (.env)

Ваш файл `.env` уже настроен со следующими переменными:

```bash
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/aLvmPif8ZOONxI-gvjWkx
ARBITRUM_SEPOLIA_RPC_URL=https://arb-sepolia.g.alchemy.com/v2/aLvmPif8ZOONxI-gvjWkx
ETHERSCAN_API_KEY=U25MSC4HZR7EQEE9SS2VZKF2YHJQEHUZY4
ARBISCAN_API_KEY=9IK9TWAFP8BIKTKQ8RBFDIKGTZUHH8FPQR%
```

### Загрузка переменных окружения

Перед запуском любых скриптов загрузите переменные окружения:

```bash
cd /home/zero/ccip-cct-starter
source .env
```

---

## 📁 Структура проекта

```
ccip-cct-starter/
├── script/                    # Foundry скрипты для развертывания и управления
│   ├── config.json           # Основной конфиг с параметрами токена и чейнов
│   ├── DeployToken.s.sol     # Развертывание токена
│   ├── DeployBurnMintTokenPool.s.sol  # Развертывание пула токенов
│   ├── MintTokens.s.sol      # Минтинг токенов
│   ├── TransferTokens.s.sol  # Кросс-чейн передача токенов
│   ├── ClaimAdmin.s.sol      # Получение роли администратора
│   ├── AcceptAdminRole.s.sol # Принятие роли администратора
│   ├── SetPool.s.sol         # Установка пула для токена
│   ├── ApplyChainUpdates.s.sol # Добавление поддержки удаленного чейна
│   └── utils/                # Вспомогательные утилиты
├── src/                       # Исходные контракты
│   └── BurnMintERC677WithCCIPAdmin.sol  # Кастомный ERC677 с CCIP администратором
├── lib/                       # Зависимости (CCIP, forge-std)
├── foundry.toml              # Конфиг Foundry
└── package.json              # npm зависимости
```

---

## ⚙️ Конфигурация (script/config.json)

Основной файл конфигурации содержит:

```json
{
  "BnMToken": {
    "name": "BnM KH",              // Название токена
    "symbol": "BnMkh",              // Символ токена
    "decimals": 18,                 // Количество десятичных знаков
    "maxSupply": 0,                 // Максимальное предложение (0 = неограниченный)
    "withGetCCIPAdmin": false,      // Использование getCCIPAdmin() функции
    "ccipAdminAddress": "0x0000..." // Адрес CCIP администратора
  },
  "tokenAmountToMint": 1000000000000000000000,    // Количество токенов для минтинга (в wei)
  "tokenAmountToTransfer": 10000,                  // Количество для кросс-чейн передачи
  "feeType": "link",                               // Тип платежей: "link" или "native"
  "remoteChains": {
    "11155111": 421614,    // Sepolia -> Arbitrum Sepolia
    "421614": 11155111     // Arbitrum Sepolia -> Sepolia
  }
}
```

**Важные цепи:**
- `11155111` - Ethereum Sepolia (тестовая сеть)
- `421614` - Arbitrum Sepolia (тестовая сеть)

---

## 🚀 Пошаговый процесс развертывания

### Шаг 1: Компиляция проекта

```bash
forge build
```

**Ожидаемый результат:**
```
Compiling 1 files with 0.8.24
...
Finished in XX.XXXs
```

### Шаг 2: Развертывание токена на Sepolia

```bash
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

**Параметры:**
- `--rpc-url` - RPC URL цепи (используем переменную окружения)
- `--account` - Имя сохраненного ключа (создается через `cast wallet`)
- `--broadcast` - Фактически отправить транзакцию в сеть
- `--sender` - Адрес отправителя транзакции

**Вывод:**
- Адрес развернутого токена сохраняется в `script/output/deployedToken_sepolia.json`

### Шаг 3: Развертывание токена на Arbitrum Sepolia

```bash
forge script script/DeployToken.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

**Результат:**
- Адрес сохраняется в `script/output/deployedToken_arbitrumSepolia.json`

### Шаг 4: Развертывание пула токенов на Sepolia

```bash
forge script script/DeployBurnMintTokenPool.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 5: Развертывание пула токенов на Arbitrum Sepolia

```bash
forge script script/DeployBurnMintTokenPool.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 6: Получение роли администратора (Claim Admin) на Sepolia

```bash
forge script script/ClaimAdmin.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 7: Получение роли администратора на Arbitrum Sepolia

```bash
forge script script/ClaimAdmin.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 8: Принятие роли администратора (Accept Admin) на Sepolia

```bash
forge script script/AcceptAdminRole.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 9: Принятие роли администратора на Arbitrum Sepolia

```bash
forge script script/AcceptAdminRole.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 10: Установка пула для токена на Sepolia

```bash
forge script script/SetPool.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 11: Установка пула для токена на Arbitrum Sepolia

```bash
forge script script/SetPool.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 12: Добавление удаленного чейна на Sepolia

```bash
forge script script/ApplyChainUpdates.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 13: Добавление удаленного чейна на Arbitrum Sepolia

```bash
forge script script/ApplyChainUpdates.s.sol \
  --rpc-url $ARBITRUM_SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

### Шаг 14: Минтинг токенов на Sepolia

```bash
forge script script/MintTokens.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

**Результат:** На вашем адресе появится `tokenAmountToMint` токенов

### Шаг 15: Кросс-чейн передача токенов (Sepolia → Arbitrum Sepolia)

```bash
forge script script/TransferTokens.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name> \
  --broadcast \
  --sender <your-address>
```

**Что происходит:**
1. Блокирует/сжигает токены на Sepolia
2. Передает через CCIP на Arbitrum Sepolia
3. Минтит токены на целевой цепи

---

## 🔐 Управление приватными ключами

### Создание нового кошелька (если его нет)

```bash
cast wallet new <keystore-name> --keystore ~/.foundry/keystores/
```

Это создаст зашифрованный ключ и попросит пароль.

### Просмотр существующих ключей

```bash
ls ~/.foundry/keystores/
```

---

## 📊 Проверка статуса

### Проверить баланс токенов

```bash
# Читаем адрес токена из JSON файла
TOKEN_ADDRESS=$(jq -r '.deployedToken_sepolia' script/output/deployedToken_sepolia.json)

# Проверяем баланс
cast call $TOKEN_ADDRESS "balanceOf(address)" <your-address> --rpc-url $SEPOLIA_RPC_URL
```

### Проверить метаданные токена

```bash
TOKEN_ADDRESS=$(jq -r '.deployedToken_sepolia' script/output/deployedToken_sepolia.json)

# Название
cast call $TOKEN_ADDRESS "name()" --rpc-url $SEPOLIA_RPC_URL

# Символ
cast call $TOKEN_ADDRESS "symbol()" --rpc-url $SEPOLIA_RPC_URL

# Общее предложение
cast call $TOKEN_ADDRESS "totalSupply()" --rpc-url $SEPOLIA_RPC_URL
```

---

## 🧪 Локальное тестирование (без broadcast)

Чтобы протестировать скрипт без отправки в сеть, используйте флаг `--skip-simulation`:

```bash
forge script script/DeployToken.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --account <your-keystore-name>
```

Без флага `--broadcast` скрипт только симулирует выполнение.

---

## ⚠️ Важные замечания

1. **Тестовые сети:** Используются только тестовые сети (Sepolia, Arbitrum Sepolia). Убедитесь, что у вас есть тестовые токены:
   - [Sepolia Faucet](https://sepoliafaucet.com/)
   - [Arbitrum Faucet](https://faucets.chain.link/arbitrum-sepolia)

2. **Гас**: Убедитесь, что у вас достаточно ETH для оплаты гаса на обеих сетях.

3. **Пароль ключа**: При использовании `--account` вам будет предложено ввести пароль для расшифровки приватного ключа.

4. **Последовательность**: Следуйте шагам в порядке, указанном выше. Каждый шаг зависит от предыдущего.

5. **Время подтверждения**: После отправки транзакции (`--broadcast`), подождите несколько минут, чтобы она была включена в блок.

---

## 📝 Основные контракты

### BurnMintERC677WithCCIPAdmin.sol

Кастомный токен, расширяющий `BurnMintERC677` с функциональностью CCIP администратора:

```solidity
contract BurnMintERC677WithCCIPAdmin is IGetCCIPAdmin, BurnMintERC677 {
    function setCCIPAdmin(address ccipAdmin) external onlyOwner
    function getCCIPAdmin() external view returns (address)
}
```

---

## 🛠️ Полезные команды

```bash
# Компиляция
forge build

# Форматирование кода
forge fmt

# Проверка на ошибки компиляции
forge build --force

# Просмотр информации о сети
cast chain-id                    # ID текущей цепи
cast block-number                # Номер последнего блока

# Проверка статуса транзакции
cast tx <tx-hash> --rpc-url $SEPOLIA_RPC_URL
```

---

## 📚 Дополнительные ресурсы

- [Foundry Documentation](https://book.getfoundry.sh/)
- [Chainlink CCIP Docs](https://docs.chain.link/ccip)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)

---

## ✨ Резюме

Проект успешно скомпилирован и готов к использованию. Основной рабочий процесс:

1. ✅ **Компиляция** - `forge build`
2. 🚀 **Развертывание токена** - `DeployToken.s.sol`
3. 🏊 **Развертывание пула** - `DeployBurnMintTokenPool.s.sol`
4. 👑 **Управление ролями** - `ClaimAdmin.sol` → `AcceptAdminRole.sol`
5. 📌 **Конфигурация** - `SetPool.sol` → `ApplyChainUpdates.sol`
6. 🪙 **Использование** - `MintTokens.sol` → `TransferTokens.sol`

Все переменные окружения уже настроены, поэтому вы можете сразу переходить к развертыванию на тестовых сетях!
