---
title: Derivation paths
sidebar_position: 3
---

A **derivation path** tells a wallet which keys and addresses to generate from a seed phrase. AdGuard Wallet uses these paths when you import a wallet with a seed phrase or restore it from a backup.

## How to read derivation paths

One seed phrase can give access to many accounts and addresses. Three Bitcoin Improvement Proposals (BIPs) describe the main parts of this process: BIP-39 converts the phrase into a seed, BIP-32 derives a tree of keys from that seed, and BIP-44 organizes paths by coin, account, and address.

For example, `m/44'/60'/0'/0/0` identifies the first receiving address of the first Ethereum account in the BIP-44 structure:

| Part                         | Meaning                           |
| ---------------------------- | --------------------------------- |
| `m`                          | Master key, derived from the seed |
| `44'`                        | BIP-44 path structure             |
| `60'`                        | Ethereum coin type                |
| `0'`                         | First account, numbered from zero |
| First `/0` after the account | Receiving-address branch          |
| Final `/0`                   | First address in that branch      |

The apostrophe (`'`) marks **hardened derivation**, a form of key generation designed to protect parent keys if a derived private key is exposed. It is part of the path: `0` and `0'` are different steps.

## Paths used by AdGuard Wallet

AdGuard Wallet uses predefined paths. You can choose between supported options when the app offers them during import, but you can’t enter a custom path manually.

The full paths below are examples for the first account. The Bitcoin row lists address types instead of full paths. Additional accounts can use different indexes.

| Network                                    | Path or address type                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Ethereum and other EVM-compatible networks | `m/44'/60'/0'/0/0`                                                                                |
| Tron                                       | `m/44'/195'/0'/0/0`                                                                               |
| Bitcoin                                    | BIP-84 (Native Segregated Witness, or Native SegWit), BIP-49 (Nested SegWit), and BIP-44 (Legacy) |
| Solana, standard                           | `m/44'/501'/0'/0'`                                                                                |
| Solana, legacy                             | `m/44'/501'/0'`                                                                                   |

:::note

AdGuard Wallet does not support Taproot derivation (BIP-86). If your original Bitcoin wallet used a Taproot path (`m/86'/0'/0'/0/0`), those addresses won’t be generated in AdGuard Wallet.

:::

### Solana path selection

When importing an existing wallet (either manually using a seed phrase or from a cloud backup), AdGuard Wallet checks for Solana balances. If funds are found on more than one derivation path, or if network issues prevent checking balances, the app asks you to choose between **Standard** and **Legacy**:

- Compare the addresses shown in AdGuard Wallet with the address in your original wallet app.
- Choose the option with the matching address rather than relying solely on the name.

The selected Solana path can’t be changed later in settings.

:::warning

To switch paths, first make sure you have a secure backup of your seed phrase. Then go to _Settings_ → _Wallets_ to remove the wallet and import it again manually with your seed phrase, selecting the other option. If you delete a wallet without having its seed phrase, or if you remove its cloud backup during deletion, you may lose access to your funds permanently. See [How to manage multiple wallets](/guides/manage-wallets#removing-a-wallet).

:::

## Why wallet apps show different addresses

Wallet apps can use different default paths, including different ways to number additional accounts. For example, the second Ethereum account may use `m/44'/60'/1'/0/0` in one app and `m/44'/60'/0'/0/1` in another. These paths lead to different addresses even with the same seed phrase.

A matching seed phrase alone does not mean that two apps display the same accounts. The paths must match too. An optional **BIP-39 passphrase** — an extra password used with the seed phrase — also affects the resulting addresses.

## If your balance is missing after import

A zero balance does not by itself mean that funds are lost. A different path can make the app display a different address, while the funds remain at the original address on the blockchain.

- **Check the network and address**: Confirm which address holds the funds and verify that you’re viewing the same network in AdGuard Wallet.
- **Check additional accounts**: If your original wallet contains several accounts, make sure you added the account that holds the funds. See [How to manage accounts](/guides/manage-accounts).
- **Check the original wallet’s settings**: In your original wallet, check its settings or documentation to see which derivation path it uses. For Bitcoin, check whether it uses Legacy, Nested SegWit, Native SegWit, or Taproot. A Bitcoin account can contain multiple addresses, so a different receiving address alone does not always mean a path mismatch.

If the required path is not available, your original wallet used a BIP-39 passphrase, or the expected account still shows no balance, contact AdGuard support. We never ask for your seed phrase.

## Related articles

- [What is a seed phrase](/general/seed-phrase)
- [How to import an existing wallet](/guides/import-wallet)
