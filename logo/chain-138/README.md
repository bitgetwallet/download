# Chain 138 logo and metadata staging

Target repo: `bitgetwallet/download`

This directory is a Chain 138 staging note for the Bitget Wallet logo repository.

Use the following canonical references when adding actual token assets:

- chain name: `DeFi Oracle Meta Mainnet`
- chain ID: `138`
- CAIP-2: `eip155:138`
- canonical token list: `https://tokens.d-bis.org/lists/dbis-138.tokenlist.json`
- explorer cross-check: `https://github.com/intlc/projects/proxmox/blob/main/docs/11-references/EXPLORER_TOKEN_LIST_CROSSCHECK.md`

Asset expectations:

- preserve canonical symbol casing
- keep token decimals aligned with the token list
- avoid duplicate non-canonical contracts
- use stable HTTPS URLs for image assets

Suggested next assets:

- token logo files for the canonical Chain 138 token set
- a metadata manifest that maps token contract addresses to logo filenames

