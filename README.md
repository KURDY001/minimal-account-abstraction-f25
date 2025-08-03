Account Abstraction

aa

What is Account Abstraction?
EoAs are now smart contracts. That's all account abstraction is.

But what does that mean?

Right now, every single transaction in web3 stems from a single private key.

account abstraction means that not only the execution of a transaction can be arbitrarily complex computation logic as specified by the EVM, but also the authorization logic.

🧾 MinimalAccount Overview
This project implements a minimal smart contract wallet compliant with ERC-4337, using the IAccount interface. The wallet supports basic AA functionality such as:

Signature validation with ECDSA (single owner)

Execution of arbitrary contract calls

Prefunding gas to the bundler (_payPrefund)

Restricted access logic via EntryPoint or wallet owner

Compatibility with bundlers via validateUserOp

📌 Contract Summary

contract MinimalAccount is IAccount, Ownable
Inherits:

Ownable: for owner-based access control

IAccount: ERC-4337-compliant wallet interface

Core Fields:

i_entryPoint: Immutable address of the ERC-4337 EntryPoint contract

owner(): Address of the wallet signer

Key Methods:

validateUserOp(...): Verifies the ECDSA signature against the owner

execute(...): Enables owner or EntryPoint to perform low-level calls

getEntryPoint(): Returns the stored EntryPoint address

✍️ Signature Validation
Signature logic uses the EIP-191 format:

bytes32 ethSignedMessageHash = MessageHashUtils.toEthSignedMessageHash(userOpHash);
address signer = ECDSA.recover(ethSignedMessageHash, userOp.signature);
Only the wallet owner can sign valid UserOperations. If the recovered signer doesn't match, the operation fails.

🔐 Access Control
The contract uses two modifiers:

requireFromEntryPoint(): Restricts function calls to only the EntryPoint

requireFromEntryPointOrOwner(): Used for execute, allowing the owner to interact directly

This prevents unauthorized execution or validation.

💸 Prefunding Logic
Bundlers may require the account to deposit gas up front. This is handled in _payPrefund:

if (missingAccountFunds != 0) {
    payable(msg.sender).call{value: missingAccountFunds}("");
}
This sends ETH to the EntryPoint if needed.

🧪 Example Flow
Deploy the MinimalAccount with the EntryPoint address

Sign a UserOperation using the wallet owner's key

Send the UserOperation to a bundler or EntryPoint simulator

EntryPoint invokes validateUserOp, then execute

🧱 Extending This Wallet
This is a minimal implementation, but it can be extended to include:

Nonce management

Session keys

Multisig logic

Social recovery

ERC-1271 support

Paymaster integrations

📘 References
ERC-4337 Spec

IAccount Interface

OpenZeppelin ECDSA Docs