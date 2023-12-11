Welcome to the dusk-wallet-js wiki!

This is a guide on how to use the wallet-js library. Read this and you will understand how to use this library and what it does.

This wallet library is calling functions written in rust, we have to load the wasm library which have those callable rust functions, 
first we load the wasm file which is just [Wallet-core](https://github.com/dusk-network/wallet-core)


```js
const { instance } = await WebAssembly.instantiateStreaming(
  fetch("../assets/dusk-wallet-core-0.21.0.wasm")
);

let wasmExports = instance.exports;
```

# Loading the wasm 

example package.json
```json
{
  "name": "vite-project",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "postinstall": "cp ./node_modules/@dusk-network/dusk-wallet-core/dusk_wallet_core_bg.wasm ./assets/dusk_wallet_core_bg.wasm"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "@dusk-network/dusk-wallet-js": "0.1.2",
    "@dusk-network/dusk-wallet-core": "0.21.0"
  }
}
```

Note the postinstall script, we are treating the wasm as any regular asset, this will make sure you are always using the latest wasm

Import it like
```js
import { Wallet } from "@dusk-network/dusk-wallet-js";
import wasm from "./assets/dusk_wallet_core_bg.wasm?init";
```
You should see this in your console

<img width="780" alt="Screenshot 2023-11-22 at 3 39 04 pm" src="https://github.com/dusk-network/dusk-wallet-js/assets/41485688/4bb7e28e-f1b4-432b-a44b-e9583fd04503">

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

```

Using the fetch api, if the above doesn't work, use the fetch api with the following import

```js
const importObject = {
  env: {
    panic: function () {
      console.log("panic detected, not good");
    },
  },
};

fetch("./assets/dusk_wallet_core_bg.wasm?init")
  .then((response) => response.arrayBuffer())
  .then((bytes) => WebAssembly.instantiate(bytes, importObject))
  .then((results) => {
    console.log("loaded");
  });
```

# Mnemonic phrase

The user of the library only need to pass strings and the library will handle it for them, they don't need to use any crypto primitives

The mnemonic phrase is a unique list of words that identifies a wallet, eg. `cat dog mountain tree ..`. A user will enter 
a mnemonic phrase if they want to load an existing wallet or they will be assigned one (randomly generated mnemonic) when they 
create a wallet.

### Random mnemonic

To generate a random mnemonic when a user wants to create a new wallet call the exported function [`generateRandomMnemonic`](https://dusk-network.github.io/dusk-wallet-js/global.html#generateRandomMnemonic)

```js
import { generateRandomMnemonic } from "../dist/wallet.js"; // import our library and the function

let mnemonic = generateRandomMnemonic(wasmExports); 

console.log(mnemonic); // "shadow believe property scissors enjoy camera..."
```

### Seed generation (Unlock the wallet)

Ask for a **strong** passphrase/password then pass the string to the [`getSeedFromMnemonic`](https://dusk-network.github.io/dusk-wallet-js/global.html#getSeedFromMnemonic) function with the mnemonic string.

```js
import { getSeedFromMnemonic } from "../dist/wallet.js"; // import our library and the function

let seed = getSeedFromMnemonic(wasmExports, mnemonic, password);

console.log(seed); // Uint8Array(64)
```

The `seed` is **the wallet**. It allows us to identify the wallet. Its the first step in creating the wallet.

### Restore old wallet

To restore an existing wallet with the mnemonic phrase input, perform basic sanitizing on the input string.

Then take the sanitized input and ask for the password and just call the function you called for [seed generation](#seed-generation)

# Creating the [`Wallet` instance](https://dusk-network.github.io/dusk-wallet-js/Wallet.html)

To create the wallet instance, we need the `wasmExport` and the `seed`

```js
import { Wallet } from "../dist/wallet.js";

let wallet = new Wallet(wasmExports, seed);
```

# Syncing

Syncing is easy, to sync just call `wallet.sync()` and it will sync and take care of the database. There's two ways we can call this function.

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
      await wallet.history(psks[0], (history) => {
           console.log(history); // [{ amount: -4000.001, block_height: 15, direction: "Out", fee: 1000000, id: "0x08f51398ac5abcfd1cb2ee32c9f67d77e3b22c942fa46e1fcc4c69193dd987f3" }, ...]
      });
});
```

