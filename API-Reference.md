# TROT Token API Reference

## Core Configuration

```javascript
const TROT_CONFIG = {
    // Token Configuration
    ISSUER: 'rakCekSaQvVjQbcQdbUjXNixSFV2U7vB3u',
    CURRENCY_CODE: 'TROT',
    CURRENCY_HEX: '54524F5400000000000000000000000000000000',
    DOMAIN: 'timerouteoptimizationtrends.com',
    
    // Network Configuration
    NETWORK: 'wss://xrplcluster.com',
    EXPLORER_URL: 'https://xrpscan.com/token/54524F5400000000000000000000000000000000.rakCekSaQvVjQbcQdbUjXNixSFV2U7vB3u',
    
    // Contact Information
    CONTACT_EMAIL: 'trot_token@timerouteoptimizationtrends.com'
};
```

## Account Management

### Get Account Info
```javascript
async function getAccountInfo(client, address) {
    return await client.request({
        command: "account_info",
        account: address,
        ledger_index: "validated"
    });
}
```

### Check Trust Line
```javascript
async function checkTrustLine(client, address) {
    return await client.request({
        command: "account_lines",
        account: address,
        peer: TROT_CONFIG.ISSUER,
        ledger_index: "validated"
    });
}
```

## Token Operations

### Setup Trust Line
```javascript
async function setupTrustLine(client, wallet, limit) {
    const trustSet = {
        TransactionType: "TrustSet",
        Account: wallet.address,
        LimitAmount: {
            currency: TROT_CONFIG.CURRENCY_CODE,
            issuer: TROT_CONFIG.ISSUER,
            value: limit
        }
    };
    
    return await submitTransaction(client, trustSet, wallet);
}
```

### Send TROT
```javascript
async function sendTROT(client, wallet, destination, amount) {
    const payment = {
        TransactionType: "Payment",
        Account: wallet.address,
        Destination: destination,
        Amount: {
            currency: TROT_CONFIG.CURRENCY_CODE,
            issuer: TROT_CONFIG.ISSUER,
            value: amount.toString()
        }
    };
    
    return await submitTransaction(client, payment, wallet);
}
```

## Trading Functions

### Create Buy Order
```javascript
async function createBuyOrder(client, wallet, trotAmount, xrpAmount) {
    const offer = {
        TransactionType: "OfferCreate",
        Account: wallet.address,
        TakerGets: {
            currency: TROT_CONFIG.CURRENCY_CODE,
            issuer: TROT_CONFIG.ISSUER,
            value: trotAmount.toString()
        },
        TakerPays: xrpl.xrpToDrops(xrpAmount.toString())
    };
    
    return await submitTransaction(client, offer, wallet);
}
```

### Create Sell Order
```javascript
async function createSellOrder(client, wallet, trotAmount, xrpAmount) {
    const offer = {
        TransactionType: "OfferCreate",
        Account: wallet.address,
        TakerPays: {
            currency: TROT_CONFIG.CURRENCY_CODE,
            issuer: TROT_CONFIG.ISSUER,
            value: trotAmount.toString()
        },
        TakerGets: xrpl.xrpToDrops(xrpAmount.toString())
    };
    
    return await submitTransaction(client, offer, wallet);
}
```

## Utility Functions

### Submit Transaction
```javascript
async function submitTransaction(client, transaction, wallet) {
    const prepared = await client.autofill(transaction);
    const signed = wallet.sign(prepared);
    return await client.submitAndWait(signed.tx_blob);
}
```

### Get Order Book
```javascript
async function getOrderBook(client, taker_pays = {}, taker_gets = {}) {
    return await client.request({
        command: "book_offers",
        taker_pays: taker_pays,
        taker_gets: taker_gets,
        ledger_index: "validated"
    });
}
```

### Monitor Account
```javascript
async function monitorAccount(client, address) {
    return await client.request({
        command: "subscribe",
        accounts: [address]
    });
}
```

## Event Handling

### Transaction Events
```javascript
client.on('transaction', (tx) => {
    if (tx.transaction.TransactionType === "Payment") {
        handlePayment(tx);
    } else if (tx.transaction.TransactionType === "OfferCreate") {
        handleOffer(tx);
    }
});
```

### Ledger Events
```javascript
client.on('ledgerClosed', (ledger) => {
    console.log("Ledger closed:", ledger.ledger_index);
});
```

## Error Handling

### Transaction Error Handler
```javascript
function handleTransactionError(error) {
    const errorCodes = {
        tecNO_LINE: "Trust line not established",
        tecINSUF_RESERVE_LINE: "Insufficient reserve for trust line",
        tecUNFUNDED_OFFER: "Insufficient balance for offer",
        tecPATH_DRY: "No path found for payment",
        tecNO_PERMISSION: "No permission for operation"
    };
    
    return errorCodes[error.code] || `Unknown error: ${error.message}`;
}
```

## Response Types

### Account Info Response
```typescript
interface AccountInfoResponse {
    account_data: {
        Account: string;
        Balance: string;
        Flags: number;
        LedgerEntryType: string;
        OwnerCount: number;
        Sequence: number;
    };
    ledger_current_index: number;
    validated: boolean;
}
```

### Trust Line Response
```typescript
interface TrustLineResponse {
    account: string;
    lines: Array<{
        account: string;
        balance: string;
        currency: string;
        limit: string;
        limit_peer: string;
        quality_in: number;
        quality_out: number;
    }>;
}
```

## Rate Limits

- Maximum 2 requests per second per IP
- Burst limit: 5 requests
- Websocket connections: Maximum 100 concurrent connections

## Best Practices

1. **Connection Management**
   ```javascript
   // Reuse client connection
   const client = new xrpl.Client(TROT_CONFIG.NETWORK);
   await client.connect();
   
   // Handle multiple operations
   try {
       // Your operations here
   } finally {
       await client.disconnect();
   }
   ```

2. **Transaction Submission**
   ```javascript
   // Always use submitAndWait
   const result = await client.submitAndWait(signed.tx_blob);
   
   // Check transaction result
   if (result.result.meta.TransactionResult === "tesSUCCESS") {
       // Handle success
   }
   ```

3. **Error Recovery**
   ```javascript
   try {
       await operation();
   } catch (error) {
       if (error.code === "tecNO_LINE") {
           await setupTrustLine(client, wallet);
           await operation();
       }
   }
   ```

## Support

For API support:
- Email: trot_token@timerouteoptimizationtrends.com
- XRPL Messaging: Send memo to `rakCekSaQvVjQbcQdbUjXNixSFV2U7vB3u`

---

*Last Updated: March 10, 2025*
