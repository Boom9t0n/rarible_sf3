Предварительные требованияУстановка зависимостей: Установите SDK и библиотеку для кошелька (например, ethers.js для Ethereum).

npm install @rarible/sdk ethers

API-ключ: Получите бесплатный API-ключ на rarible.com (раздел Developer).
Кошелёк: Подключите Ethereum-кошелёк (например, MetaMask) с достаточным балансом ETH для газа и оплаты NFT.
Блокчейн: Скрипт ориентирован на Ethereum, но SDK поддерживает multi-chain (ETHEREUM, TEZOS и т.д.).

Пример скрипта (Node.js)Вот простой асинхронный скрипт для покупки одного NFT по лучшему (самому дешёвому) ордеру на продажу. Замените placeholders на реальные значения.javascript

const { createRaribleSdk } = require("@rarible/sdk");
const { EthereumWallet } = require("@rarible/sdk-wallet");
const { toItemId, toOrderId } = require("@rarible/types");
const { ethers } = require("ethers");

// Ваш приватный ключ от кошелька (НИКОГДА не храните в коде в продакшене! Используйте .env)
const PRIVATE_KEY = "0xYOUR_PRIVATE_KEY_HERE"; // Пример: 0x123...

// API-ключ от Rarible
const API_KEY = "YOUR_RARIBLE_API_KEY";

// ID NFT: формат "ETHEREUM:CONTRACT_ADDRESS:TOKEN_ID"
const NFT_ITEM_ID = toItemId("ETHEREUM:0xCONTRACT_ADDRESS:123"); // Замените на реальный ID NFT

async function buyNft() {
  // Подключение провайдера и кошелька (Ethereum)
  const provider = new ethers.providers.JsonRpcProvider("https://eth-mainnet.alchemyapi.io/v2/YOUR_ALCHEMY_KEY"); // Или Infura
  const wallet = new ethers.Wallet(PRIVATE_KEY, provider);
  const ethWallet = new EthereumWallet(wallet);

  // Инициализация SDK
  const sdk = createRaribleSdk(API_KEY, "dev", { // "dev" для тестнета, "prod" для mainnet
    wallets: [ethWallet],
    providers: {
      ethereum: undefined // Автоматически использует ethers
    }
  });

  try {
    // Получаем информацию об NFT (включая лучший ордер на продажу)
    console.log("Загрузка информации об NFT...");
    const item = await sdk.apis.item.getItemById({ itemId: NFT_ITEM_ID });
    
    if (!item.bestSellOrder) {
      throw new Error("Нет доступных ордеров на продажу для этого NFT");
    }

    console.log(`Лучшая цена: ${item.bestSellOrder.makePrice} ETH`);

    // Покупка NFT (amount: 1 для ERC-721, для ERC-1155 укажите количество)
    console.log("Выполнение покупки...");
    const buyResponse = await sdk.order.buy({
      orderId: toOrderId(item.bestSellOrder.id), // ID ордера на продажу
      amount: 1, // Количество NFT (1 для уникального)
      wallet: ethWallet // Ваш кошелёк
    });

    console.log("Транзакция отправлена! Хэш:", buyResponse.txHash);
    console.log("Подробности:", buyResponse);

    // Ждём подтверждения (опционально)
    const receipt = await provider.waitForTransaction(buyResponse.txHash);
    console.log("Транзакция подтверждена в блоке:", receipt.blockNumber);

  } catch (error) {
    console.error("Ошибка при покупке:", error.message);
  }
}

// Запуск скрипта
buyNft();

