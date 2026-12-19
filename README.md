# clone-lin-morpho-authsig

Experimental **LIN** clone of Morpho Blue `setAuthorizationWithSig` leftover
(uint64-scale deadline leftover of `now <= deadline` `SIGNATURE_EXPIRED`;
nonce leftover of `nexp == nact` then `nact+1` `INVALID_NONCE`;
sig leftover of `signatory != 0 && authorizer == signatory` `INVALID_SIGNATURE`;
already leftover of **no** `ALREADY_SET` unlike `setAuthorization`, because
the nonce increment is a desired side effect;
anyone leftover of a third-party submitter unlike `setAuthorization`
authorizer-is-caller).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_authsig.lin`](src/lin_morpho_authsig.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_authsig_c11.c`](test/oracles/morpho_authsig_c11.c)
- **Transpitable kernel:** [`test/oracles/morpho_authsig_kernel.c`](test/oracles/morpho_authsig_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_authsig/` and `make morpho-authsig-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit/bytes32/EIP-712. Not a production Morpho Blue authorization path.

Named goldens (uint64-scale leftover of `setAuthorizationWithSig`):

| id | leftover of | result |
|---|---|---|
| deadline_ok(1000,1000) | inclusive now<=deadline | **1** |
| deadline_ok(1001,1000) | SIGNATURE_EXPIRED | **0** |
| nonce_ok(0,0) | first nonce | **1** |
| nonce_ok(1,0) | INVALID_NONCE | **0** |
| sig_ok(1,1) | authorizer==signatory | **1** |
| sig_ok(1,2) | INVALID_SIGNATURE | **0** |
| sig_ok(1,0) | ecrecover address(0) | **0** |
| already(1,1) | NO ALREADY_SET unlike setAuthorization | **0** |
| owner_ok() | no onlyOwner | **0** |
| anyone_ok() | third-party submitter | **1** |
| sender_is_authorizer() | authorizer is not caller | **0** |
| zero_ok(0) | authorized may be 0 | **1** |
| ok grant | first grant | **1** |
| ok rewrite | already-set rewrite (nonce side effect) | **1** |
| next_auth grant | write 0→1 | **1** |
| next_nonce 0→1 | nonce++ | **1** |
| next_nonce 5→6 | increment even if already set | **6** |
| is_auth(1) | mapping write | **1** |
| host I64MIN | uint256/address | **ok=0** |

now, deadline, nonce, authorizer, signatory, authorized and neu are function arguments
(Solidity uses `block.timestamp`, `nonce[authorizer]++`, `ecrecover`, `keccak256`, `DOMAIN_SEPARATOR`, `address`, `bool`, and `emit`).
Distinct from `setAuthorization` leftover of ALREADY_SET nested mapping
(`clone-lin-morpho-setauth`),
`setOwner` leftover of constructor ZERO vs ALREADY_SET
(`clone-lin-morpho-setowner`),
and `enableIrm` leftover of ALREADY_SET one-way latch
(`clone-lin-morpho-enableirm`).

## Reproduce proofs (in lin-open)

```
make morpho-authsig-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `bytes32` / EIP-712
`DOMAIN_SEPARATOR` / `AUTHORIZATION_TYPEHASH`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
