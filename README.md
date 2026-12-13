<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullychain.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/kernel-7579-plugins-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/kernel-7579-plugins-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/kernel-7579-plugins-dark.svg">
    <img alt="Gully Chain: kernel-7579-plugins. Plugins for smart accounts. Validators, executors and hooks for Kernel smart accounts on Gully Chain." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/kernel-7579-plugins-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-dark.svg"><img alt="Website: gullychain.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-dark.svg"><img alt="Docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-light.svg" height="40"></picture></a>
  <a href="https://testnet.gullyscan.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-dark.svg"><img alt="Gully Chain Testnet explorer" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-light.svg" height="40"></picture></a>
  <a href="https://x.com/Gully_Chain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-dark.svg"><img alt="Gully Chain on X" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-light.svg" height="40"></picture></a>
  <a href="https://t.me/GullyChain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-dark.svg"><img alt="Gully Chain news on Telegram" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-light.svg" height="40"></picture></a>
  <a href="https://discord.com/invite/tY2ErsNNBp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-dark.svg"><img alt="Gully Chain on Discord" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-light.svg" height="40"></picture></a>
</p>

<p align="center"><sub>A Gully Chain fork of <a href="https://github.com/zerodevapp/kernel-7579-plugins">zerodevapp/kernel-7579-plugins</a>, maintained by <a href="https://gullylabs.xyz">Gully Labs</a>. Used under its MIT licence; the upstream LICENSE, copyright and attribution notices are kept unchanged. The upstream README follows below as published. Not affiliated with or endorsed by zerodevapp.</sub></p>

---
<!-- gully-header:end -->

# Kernel 7579 Plugins

ERC-7579 modules for [Kernel](https://github.com/zerodevapp/kernel).

## Modules

| Module | Type(s) | Purpose |
|---|---|---|
| [`ECDSAValidator`](src/validators/ECDSAValidator.sol) | 1 / 4 / 7 / 10 | Single-owner ECDSA validator with owner-only `preCheck` |
| [`WebAuthnValidator`](src/validators/WebAuthnValidator.sol) | 1 | P256/WebAuthn validator |
| [`CallerPolicy`](src/policies/CallerPolicy.sol) | 5 / 10 | Per-`(id, wallet)` caller allowlist |
| [`TimelockPolicy`](src/policies/TimelockPolicy.sol) | 5 / 7 / 10 | Proposal → delay → execute flow with expiry |
| [`ECDSASigner`](src/signers/ECDSASigner.sol) | 6 / 7 / 10 | Single ECDSA signer per `(id, wallet)` |
| [`WeightedECDSASigner`](src/signers/WeightedECDSASigner.sol) | 6 / 7 / 10 | Weighted guardians with threshold |
| [`WebAuthnSigner`](src/signers/WebAuthnSigner.sol) | 6 | P256/WebAuthn signer |

Module type IDs follow ERC-7579: `1` validator, `4` hook, `5` policy, `6` signer, `7` stateless validator, `10` stateless validator with sender.

## Build & Test

```bash
forge build
forge test
```

## License

MIT


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->
