# Donation Box

## Project Description
The Donation Box contract provides a simple and transparent way to manage donations on the Stellar blockchain. It allows addresses to make donations and track their total donation amount, creating an immutable record of all contributions. This blockchain-based approach ensures that donation records cannot be tampered with and provides complete transparency for donors and recipients. The contract is ideal for fundraising campaigns, charity organizations, or any application that needs to track and verify donations permanently.

This contract revolutionizes how donations are tracked and verified. By storing all donation records on the blockchain, donors can verify that their contributions were received, and recipients can demonstrate transparency to their supporters. This builds trust and accountability in the donation process, making it ideal for charities, non-profits, crowdfunding campaigns, or any organization that relies on donations. The immutable nature of blockchain records ensures that donation history cannot be altered or falsified.

**Key Benefits:**
- **Complete Transparency**: All donations are publicly verifiable on the blockchain
- **Trust Building**: Donors can verify their contributions were received
- **Accountability**: Recipients can demonstrate transparent fund management
- **Immutable Records**: Donation history cannot be altered or deleted
- **Global Access**: Donations can be made and verified from anywhere
- **Low Fees**: Minimal transaction costs compared to traditional payment processors

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CC33AIQWIEFHBK4I5KJFCVAPAHO5P27ZZGKH6FQTO2PV3KYLHT25JDVM`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CC33AIQWIEFHBK4I5KJFCVAPAHO5P27ZZGKH6FQTO2PV3KYLHT25JDVM](https://stellar.expert/explorer/testnet/contract/CC33AIQWIEFHBK4I5KJFCVAPAHO5P27ZZGKH6FQTO2PV3KYLHT25JDVM)

## Features
- Simple getter function to retrieve donation totals
- Simple setter function to record donations
- Basic storage model using address-to-donation mapping
- Minimal, gas-efficient logic

## Functions
- `donate(address, amount)` - Records a donation from an address
- `get_donation(address)` - Returns the total donation amount from an address

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-10.wasm \
  --source-account alice \
  --network testnet \
  --alias project-10
```


