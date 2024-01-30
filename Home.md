Welcome to the dusk-wallet-js wiki!

This is a guide on how to use the wallet-js library. Read this and you will understand how to use this library and what it does.
This project has the web assembly attached with it.

```

Import it like
```js
import { Wallet } from "@dusk-network/dusk-wallet-js";
```

Define env variables with a vite.config.ts file

```ts
import { defineConfig } from "vite";
// ...
export default defineConfig({
  // ...
  define: {
    "process.env": {},
  },
});


# Syncing

Syncing is easy, to sync just call `wallet.sync()` and it will sync and take care of the database. There's two ways we can call this function. It persists the state in the indexedDB

- Call it periodically in the background every 2-3 minute and have this kind of this "live update" to the balance
- Call it every time you do a transfer/stake/unstake/withdraw/stake-allow request.

And have a refresh button for the user to click it for syncing. 

***You need to be synced before calling `balance/transfer/stake/unstake/withdraw/stake-allow` to have the latest data in the database.***

# Public spend keys 

Right now wallet-core can only generate up to [24 spend keys for a seed](https://github.com/dusk-network/wallet-core/blob/main/src/lib.rs#L21) 

To generate them call

```js

let wallet = new Wallet(wasmExports, seed);
let psks = wallet.getPsks(); 

console.log(psks); // ["4ZH3oyfTuMHyWD1Rp4e7QKp5yK6wLrWvxHneufAiYBAjvereFvfjtDvTbBcZN5ZCsaoMo49s1LKPTwGpowik6QJG", "4K28gq2ZqwqvHkpvNMKET6NycFXcJcqscSYhnBV6iJZcx4qW3LUyXhNKM8KUEMQfFUKsQVDVJL8uGEg4Q7be1465", .. 22 more keys]
```

**It's the job of the user of the library to display those public spend keys clearly to the user. Each public spend key has its own balance.**

Once you have a way to keep track of these keys, and want to calculate balance of those public spend keys or transfer/stake/unstake/withdraw with them then keep reading.

# [`balance`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#getBalance)

To calculate the balance of a public spend key, make sure you are synced first by calling `Wallet.sync()` then



```js
let wallet = new Wallet(wasmExports, seed); // construct the wallet instance
let psk = wallet.getPsks()[0]; // get the first psk 

// sync the wallet with the notes
await wallet.sync().then(() => {
   const bal = await wallet.getBalance(psk);
   console.log(bal) // { maximum 10000, value: 10000 } 
});
```
# [`transfer`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#transfer)

To transfer dusk from one public spend key to another public spend key, you have to keep track of two public spend keys

1. The public spend key you are sending the money from.
2. The public spend key you are sending the money to.

and the amount user wants to send.

```js

let from = wallet.getPsks()[0]; // The sender is the first public spend key
let to = wallet.getPsks()[1]; // The receiver is the second public spend key so we are send dusk to the second address from the first address

await wallet.sync().then(() => {
   await wallet.transfer(from, to, amount).then(() => {
      console.log("transfer completed");
   ));
});
```

# [`stake`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#stake)

Before staking, the user should have balance above 1000+ so you must transfer before

```
await wallet.sync().then(() => {
   await wallet.stake(psks[1], 2000).then(() => {
      console.log("stake completed");
   ));
});
```

# [`stake-allow`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#stakeAllow)

If you want a key to be allowed to be staked then before staking with the key, this transction needs to be executed

**NOTE: You don't need to add support for stake-allow as it will be removed in mainnet**

```js
await wallet.sync().then(() => {
   await wallet.stakeAllow(psks[2]).then(() => {
      console.log("Stake allowed");
   });
});
````

# unstake 
Undo the stake operation

```js
await wallet.sync().then(() => {
   wallet.unstake(psks[2]).then(() => { console.log("Stake allowed") });
});
```

# stake info

Get the info if the user has staked or not or if they are allowed to stake at all
```js
console.log(await wallet.stakeInfo(psks[2])); // { has_key: true, has_staked: false ... } 
```

if `has_key` is true and `has_staked` is false then they are allowed to stake but haven't staked yet
if `has_key` is false then they are not allowed to stake

# [`withdraw-reward`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#withdrawReward)

```js
await wallet.sync().then(() => {
   await wallet.withdrawReward(psks[0]);
});
```

# [`Transaction history`](https://dusk-network.github.io/dusk-wallet-js/Wallet.html#history)

To obtain transaction history for a given public spend key, call `wallet.history(psk[0])` 

```js
await wallet.sync().then(async () => {
      await wallet.history(psks[0]).then((history) => {
           console.log(history); // [{ amount: -4000.001, block_height: 15, direction: "Out", fee: 1000000, id: "0x08f51398ac5abcfd1cb2ee32c9f67d77e3b22c942fa46e1fcc4c69193dd987f3" }, ...]
      });
});
```

