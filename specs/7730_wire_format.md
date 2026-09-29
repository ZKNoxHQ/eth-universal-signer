ERC-7730 : Wire Format
=======================
v 29.09.26-1

# About 

This specification describes a wire format for [ERC-7730](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7730.md) descriptors.

Hardware signers have limited memory and processing capabilities, might not support JSON paths, or calldata parsing according to the ABI - therefore a standard portable binary format can provide better interoperability between vendors.

New hardware signer vendors are encouraged to use the Wire Format "as is" to implement ERC-7730 on their device

Bitcoiners can loosely see this as [PSBT](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki) for Ethereum

## Structure of this document

Three hardware signers already ship a proprietary binary encoding of ERC-7730 descriptors: Ledger (TLV over APDU), Trezor (Protobuf inside a signed blob) and PQ1 (binary IR authenticated by a Merkle root compiled in the firmware). This document :

  * documents the proprietary encodings ([Existing implementations](#existing-implementations)) - informative
  * compares them ([Comparison](#comparison)) - informative
  * defines an encoding-independent **common data model** that both can support ([Common data model](#common-data-model)) - normative
  * defines the **CBOR binding** of this data model in CDDL ([CBOR binding](#cbor-binding-cddl)) - normative
  * describes how the data model maps to the **Ledger TLV**, **Trezor Protobuf** and **PQ1 IR** bindings, and which extensions each would need ([Vendor bindings](#vendor-bindings))

The encoding of each individual structure is binding-specific (TLV, Protobuf, CBOR). What is standardized is the set of structures, their fields, their semantics, and the minimum capabilities a signer supports.

## Terminology

| Term | Meaning |
|------|---------|
| Descriptor | Wire version of one `display.formats` entry of an ERC-7730 file, bound to one `(chain id, contract address, selector)` deployment. Called `TRANSACTION_INFO` by Ledger, `EthereumDisplayFormatInfo` by Trezor, a format entry of an IR by PQ1, `transaction-info` here |
| Field | One line to display: label + formatter (param) + value(s) |
| Value | A typed reference to data: calldata path, container value, or constant |
| Path | Wire encoding of an ERC-7730 `#.` path, resolved to positions in the ABI-encoded calldata |
| Container | The structure wrapping the calldata (the transaction): `@.from`, `@.to`, `@.value`, `@.chainId` |
| Signed structure | A structure carrying its own authentication (descriptor, enum value, trusted name, token, ...) |
| Binding | A concrete byte encoding of the data model (CBOR, TLV, Protobuf) |

# Existing implementations

This section is informative. It describes the implementations as found in :

  * Ledger `app-ethereum` 1.22.4 (commit `5a489407`)
  * Trezor `trezor-firmware` (commit `3227ea8110`)
  * PQ1 (commit `3cb1e804`)

Where the vendor documentation and the code disagree, the code is described and the difference is noted.

## Ledger : Generic Clear Signing (TLV)

References : `doc/tlv_structs.md`, `doc/gcs.md`, `doc/ethapp.adoc`, `src/features/generic_tx_parser/`, `src/features/provide_*/`, `src/tlv_apdu.c`, `src/ledger_pki.c`

### Overview

The host does not send the ERC-7730 JSON. A converter produces, for each transaction to sign :

  * a signed `TRANSACTION_INFO` structure (the descriptor header), which commits to the list of fields through a hash
  * one unsigned `FIELD` structure per displayed field, authenticated by the hash in `TRANSACTION_INFO`
  * the auxiliary signed structures the fields depend on (tokens, NFT collections, enum values, trusted names, networks, proxies), sent **before** the fields using them

The device does **not** decode the ABI. Paths are small programs that walk the ABI encoding in 32-byte slots (see [DATA_PATH](#data_path)).

### TLV encoding

  * Each element is `Tag || Length || Value`. Tag and Length use a DER-like variable encoding : values < 0x80 on one byte, otherwise `0x80|n` followed by n big-endian bytes (so tag `0xFF` is sent as `81 FF`)
  * Integers are big-endian, leading zero bytes stripped (at least 1 byte)
  * Strings are ASCII, not NUL-terminated
  * Nested structures (PARAM, VALUE, DATA_PATH, ...) are a complete TLV sequence inside the parent Value
  * Unless noted otherwise tags are unique (a repeated tag is rejected)

### Transport (APDU)

All TLV payloads use the same chunking (`src/tlv_apdu.c`) :

  * CLA `E0`, P1 `01` for the first chunk, `00` for the following chunks, P2 ignored
  * the first chunk starts with a `u16` big-endian total payload length, followed by the first TLV bytes
  * each APDU carries at most 255 bytes, a payload at most 65535 bytes
  * the payload is parsed once fully received

| INS | Command | Payload |
|-----|---------|---------|
| `04` | SIGN | P2 `00` : normal flow. P2 `01` : store the transaction (RLP) only, no UI. P2 `02` : start the clear signing flow (empty payload) once all metadata is received |
| `0A` | PROVIDE ERC-20 TOKEN INFORMATION | legacy binary format |
| `14` | PROVIDE NFT INFORMATION | legacy binary format |
| `1E` | EIP-712 FILTERING | binary, P2 selects the filter type |
| `20` | GET CHALLENGE | returns a `u32` challenge, used by some signed structures |
| `22` | PROVIDE TRUSTED NAME | TLV `TRUSTED_NAME` |
| `24` | PROVIDE ENUM VALUE | TLV `ENUM_VALUE` |
| `26` | TRANSACTION INFO | TLV `TRANSACTION_INFO` |
| `28` | TRANSACTION FIELD | TLV `FIELD` |
| `2A` | PROVIDE PROXY INFO | TLV `PROXY_INFO` |
| `30` | PROVIDE NETWORK CONFIGURATION | TLV `NETWORK_INFO` (P2 `00`) |

A clear signed transaction is sent in this order : SIGN (P2 `01`), then for each (nested) call its `TRANSACTION_INFO` followed by its auxiliary structures and `FIELD`s, then SIGN (P2 `02`).

### TRANSACTION_INFO

Sent with INS `26`. Parser : `gtp_tx_info.c`.

| Tag | Name | Type | Required | Semantics |
|-----|------|------|----------|-----------|
| `0x00` | VERSION | uint8 | yes | must be `1` (documentation says 0) |
| `0x01` | CHAIN_ID | uint64 | yes | deployment chain id, used for matching |
| `0x02` | CONTRACT_ADDR | 20 bytes | yes | deployment address, used for matching |
| `0x03` | SELECTOR | 4 bytes | yes | function selector, used for matching |
| `0x04` | FIELDS_HASH | 32 bytes | yes | SHA3-256 (FIPS-202, not Keccak) over the concatenation of all following `FIELD` payloads, in order |
| `0x05` | OPERATION_TYPE | string | yes | `intent`, displayed as "Review transaction to <intent>" (30 chars max, truncated) |
| `0x06` | CREATOR_NAME | string | no | `metadata.owner` (22 chars max) |
| `0x07` | CREATOR_LEGAL_NAME | string | no | legal name of the owner, `metadata.info.legalName` in ERC-7730 v1 (30 chars max) |
| `0x08` | CREATOR_URL | string | no | `metadata.info.url` (26 chars max) |
| `0x09` | CONTRACT_NAME | string | no | contract name (30 chars max) |
| `0x0A` | DEPLOY_DATE | uint32 | no | unix timestamp, `metadata.info.deploymentDate` |
| `0xFF` | SIGNATURE | DER | yes | see [Trust model](#ledger-trust-model) |

Tags `0x06`-`0x0A` may be repeated (the last value wins). Strings are truncated, not rejected.

### FIELD

Sent with INS `28`, after the `TRANSACTION_INFO` it belongs to. A `FIELD` is not signed : its whole TLV payload is hashed into the running SHA3-256 of the current transaction context, which is compared to `FIELDS_HASH`. Each field is formatted as soon as it is received. Parser : `gtp_field.c`.

| Tag | Name | Type | Required | Semantics |
|-----|------|------|----------|-----------|
| `0x00` | VERSION | uint8 | yes, first TLV | must be `1` (documentation says 0) |
| `0x01` | NAME | string | yes | label (20 chars max, truncated) |
| `0x02` | PARAM_TYPE | uint8 | yes, before PARAM | see below |
| `0x03` | PARAM | PARAM_* | yes | formatter parameters |
| `0x04` | VISIBLE | uint8 | no | `0` ALWAYS (default), `1` MUST_BE, `2` IF_NOT_IN |
| `0x05` | CONSTRAINT | bytes (1..255) | no, repeated | OR list of values for MUST_BE / IF_NOT_IN |

| PARAM_TYPE | Formatter | ERC-7730 format |
|------------|-----------|-----------------|
| `0x00` | RAW | `raw` |
| `0x01` | AMOUNT | `amount` |
| `0x02` | TOKEN_AMOUNT | `tokenAmount` |
| `0x03` | NFT | `nftName` |
| `0x04` | DATETIME | `date` |
| `0x05` | DURATION | `duration` |
| `0x06` | UNIT | `unit` |
| `0x07` | ENUM | `enum` |
| `0x08` | TRUSTED_NAME | `addressName` |
| `0x09` | CALLDATA | `calldata` |
| `0x0A` | TOKEN | `tokenTicker` |
| `0x0B` | NETWORK | `chainId` |

Notes :

  * VISIBLE / CONSTRAINT are only enforced by the RAW and TRUSTED_NAME formatters, other formatters ignore them
  * the documented limit of 5 constraints is not enforced
  * RAW constraints are compared numerically for UINT, as right-aligned 20 bytes for ADDRESS, zero / non-zero for BOOL, byte-exact for BYTES / STRING

### PARAM_*

All PARAM structures start with `0x00` VERSION (uint8, not validated). VALUE is a nested [VALUE](#value) structure.

| Param | Tag | Name | Type | Required | Notes |
|-------|-----|------|------|----------|-------|
| RAW | `0x01` | VALUE | VALUE | yes | UINT / INT as decimal, ADDRESS checksummed, BOOL, BYTES as hex, STRING |
| AMOUNT | `0x01` | VALUE | VALUE | yes | native currency, 18 decimals, ticker of the chain |
| TOKEN_AMOUNT | `0x01` | VALUE | VALUE | yes | |
| | `0x02` | TOKEN | VALUE | no | token address (`tokenPath` / `token`) |
| | `0x03` | NATIVE_CURRENCY | address | no, repeated (max 4) | `nativeCurrencyAddress` |
| | `0x04` | THRESHOLD | uint256 | no | `threshold` |
| | `0x05` | ABOVE_THRESHOLD_MSG | string (max 20) | no | `message`, default "Unlimited" |
| NFT | `0x01` | ID | VALUE | yes | token id |
| | `0x02` | COLLECTION | VALUE | yes | `collectionPath` / `collection`, collection must be provided with INS `14` |
| DATETIME | `0x01` | VALUE | VALUE | yes | |
| | `0x02` | TYPE | uint8 | yes | `0` unix timestamp, `1` block height |
| DURATION | `0x01` | VALUE | VALUE | yes | seconds, displayed as `Nd HHh MMm SSs` |
| UNIT | `0x01` | VALUE | VALUE | yes | |
| | `0x02` | BASE | string (max 10) | yes | `base` |
| | `0x03` | DECIMALS | uint8 | yes (documentation says optional) | `decimals` |
| | `0x04` | PREFIX | bool | no | `prefix`, parsed but ignored |
| ENUM | `0x01` | ID | uint8 | yes | enum id, resolved against `ENUM_VALUE` structures |
| | `0x02` | VALUE | VALUE | yes | must be UINT of size 1 |
| TRUSTED_NAME | `0x01` | VALUE | VALUE | yes | |
| | `0x02` | TYPES | uint8[] | no (documentation says required) | `types`, see [Trusted names](#ledger-trusted-name) |
| | `0x03` | SOURCES | uint8[] | no (documentation says required) | `sources` |
| | `0x04` | SENDER_ADDRESS | address | no, repeated (max 3) | `senderAddress`, replaced by the signer address |
| CALLDATA | `0x01` | VALUE | VALUE | yes | inner calldata (`bytes` or `bytes[]`) |
| | `0x02` | CALLEE | VALUE | yes | `calleePath` / `callee` |
| | `0x03` | CHAIN_ID | VALUE | no | `chainIdPath` / `chainId` |
| | `0x04` | SELECTOR | VALUE | no | `selectorPath` / `selector` |
| | `0x05` | AMOUNT | VALUE | no | `amountPath` / `amount`, becomes the inner `@.value` |
| | `0x06` | SPENDER | VALUE | no | `spenderPath` / `spender`, becomes the inner `@.from` |
| TOKEN | `0x01` | ADDRESS | VALUE | yes | |
| | `0x02` | NATIVE_CURRENCY | address | no, repeated (max 4) | |
| NETWORK | `0x01` | VALUE | VALUE | yes | UINT, exactly 8 bytes (use a slice or `CHAIN_ID` container path) |

There is no GROUP parameter : groups are flattened by the converter.

### VALUE

| Tag | Name | Type | Notes |
|-----|------|------|-------|
| `0x00` | VERSION | uint8 | |
| `0x01` | TYPE_FAMILY | uint8 | `1` UINT, `2` INT, `3` UFIXED, `4` FIXED, `5` ADDRESS, `6` BOOL, `7` BYTES, `8` STRING |
| `0x02` | TYPE_SIZE | uint8 | 1..32 bytes |
| `0x03` | DATA_PATH | DATA_PATH | source : calldata |
| `0x04` | CONTAINER_PATH | uint8 | source : container. `0` FROM, `1` TO, `2` VALUE, `3` CHAIN_ID |
| `0x05` | CONSTANT | bytes (max 32) | source : constant |

Exactly one source is expected (not enforced by the parser). A VALUE yields at most 16 values (a path can iterate arrays).

### DATA_PATH

A DATA_PATH is an ordered list of elements (max 16), applied to the calldata **without** the selector, addressed in 32-byte slots. The evaluator keeps a current `offset` and a reference offset `ref_offset` (both in slots, starting at 0).

| Tag | Element | Payload | Evaluation |
|-----|---------|---------|------------|
| `0x00` | VERSION | uint8 | |
| `0x01` | TUPLE | uint16 | `ref_offset = offset; offset += n` |
| `0x02` | ARRAY | ARRAY_ELEMENT | read the array length at `offset`; `offset += 1; ref_offset = offset`; then for each selected index `i` : `offset += i * weight` and evaluate the rest of the path |
| `0x03` | REF | empty | read the slot at `offset` as a byte offset `o` (multiple of 32); `offset = ref_offset + o / 32` |
| `0x04` | LEAF | uint8 | `1` ARRAY, `2` TUPLE (not implemented), `3` STATIC (32 bytes at `offset`), `4` DYNAMIC (length at `offset`, data after) |
| `0x05` | SLICE | SLICE_ELEMENT | keep `[start:end)` of the leaf bytes |

ARRAY_ELEMENT : `0x01` WEIGHT (uint8, element size in slots), `0x02` START (int16, optional), `0x03` END (int16, exclusive, optional). Negative indexes count from the end; no START / END iterates the whole array. Up to 8 nested arrays and 255 iterations per level.

SLICE_ELEMENT : `0x01` START (int16, optional), `0x02` END (int16, exclusive, optional).

### Auxiliary structures

#### ENUM_VALUE

Sent with INS `24`, signed.

| Tag | Name | Type |
|-----|------|------|
| `0x00` | VERSION | uint8, must be `1` |
| `0x01` | CHAIN_ID | uint64 |
| `0x02` | CONTRACT_ADDR | 20 bytes |
| `0x03` | SELECTOR | 4 bytes |
| `0x04` | ID | uint8 |
| `0x05` | VALUE | uint8 |
| `0x06` | NAME | string (1..20) |
| `0xFF` | SIGNATURE | DER |

An enum entry is matched on `(chain id, contract address, selector, id, value)`. Enum keys are limited to 8 bits.

#### <a name="ledger-trusted-name"></a>TRUSTED_NAME

Sent with INS `22`, signed. Generic Ledger "struct" format.

| Tag | Name | Type / notes |
|-----|------|------|
| `0x01` | STRUCT_TYPE | `0x03` |
| `0x02` | STRUCT_VERSION | `1` or `2` |
| `0x10` | NOT_VALID_AFTER | app version (3 bytes) |
| `0x12` | CHALLENGE | uint32, from GET CHALLENGE, required for account names |
| `0x13` | SIGNER_KEY_ID | uint16 |
| `0x14` | SIGNER_ALGO | `1` (secp256k1) |
| `0x20` | NAME | string (max 30) |
| `0x21` | COIN_TYPE | `60` |
| `0x22` | ADDRESS | 20 bytes |
| `0x23` | CHAIN_ID | uint64 |
| `0x70` | NAME_TYPE | `1` ACCOUNT, `2` CONTRACT, `3` NFT_COLLECTION, `4` TOKEN, `5` WALLET, `6` CONTEXT_ADDRESS |
| `0x71` | NAME_SOURCE | `0` LAB (local address book), `1` CAL, `2` ENS, `3` UD, `4` FREENAME, `5` DNS, `6` DYNAMIC_RESOLVER, `7` MAB (multisig address book) |
| `0x72` | NFT_ID | bytes |
| `0x74` | OWNER | address |
| `0x75` | OWNER_DERIV_PATH | BIP-32 path |
| `0x15` | SIGNATURE | DER |

#### PROXY_INFO

Sent with INS `2A`, signed. Lets the device substitute a proxy address by its implementation when matching descriptors, enums and trusted names.

| Tag | Name | Type / notes |
|-----|------|------|
| `0x01` | STRUCT_TYPE | `0x26` |
| `0x02` | STRUCT_VERSION | `1` |
| `0x12` | CHALLENGE | uint32 |
| `0x22` | ADDRESS | proxy address |
| `0x23` | CHAIN_ID | uint64 |
| `0x41` | SELECTOR | 4 bytes, optional |
| `0x42` | IMPL_ADDRESS | implementation address |
| `0x43` | DELEGATION_TYPE | `0` PROXY, `1` ISSUED_FROM_FACTORY, `2` DELEGATOR (documentation says 1-3) |
| `0x15` | SIGNATURE | DER |

Only one proxy is kept at a time.

#### NETWORK_INFO

Sent with INS `30`, signed : `0x01` STRUCT_TYPE (`0x08`), `0x02` STRUCT_VERSION (`1`), `0x51` BLOCKCHAIN_FAMILY (`1` Ethereum), `0x23` CHAIN_ID, `0x52` NETWORK_NAME, `0x24` TICKER, `0x53` ICON_HASH (optional, 32 bytes), `0x15` SIGNATURE.

#### Tokens and NFT collections (legacy binary)

  * ERC-20 (INS `0A`) : `ticker_len(1) || ticker || address(20) || decimals(u32) || chain_id(u32) || DER signature`. At most 5 assets are kept; a GET PUBLIC KEY clears them
  * NFT (INS `14`) : `type(1)=1 || version(1)=1 || name_len(1) || collection name || address(20) || chain_id(u64) || key_id(1) || algo_id(1)=1 || sig_len(1) || DER signature`

### <a name="ledger-trust-model"></a>Trust model

  * ECDSA over secp256k1, DER-encoded signature, over a SHA-256 digest
  * for TLV structures, the digest covers the raw bytes of every TLV element (tag, length, value) in wire order, except the signature element
  * the verification key is taken from a certificate loaded through the device PKI, selected by key usage : `CALLDATA` (TRANSACTION_INFO, ENUM_VALUE), `TRUSTED_NAME` (TRUSTED_NAME, PROXY_INFO), `COIN_META` (ERC-20, EIP-712 filters), `NFT_METADATA`, `NETWORK`
  * TRANSACTION_INFO and ENUM_VALUE carry no freshness or expiry information; TRUSTED_NAME and PROXY_INFO can be bound to a device challenge

### Matching and nesting

  * the root transaction context is created from the RLP : `to`, `value`, `chain id`, `from` (derived from the signing path), calldata and selector
  * a TRANSACTION_INFO is matched against the **first** context that has calldata and no descriptor yet : `CONTRACT_ADDR` must equal `to` (or the implementation address given by a matching PROXY_INFO), `SELECTOR` the calldata selector, `CHAIN_ID` the context chain id
  * a CALLDATA field creates one child context per inner call (arrays of calls are supported, giving batches). Children are described by their own TRANSACTION_INFO + FIELDs, sent right after the CALLDATA field; the parent's fields resume once the child's fields hash matches
  * the nesting depth is not limited by the format

### EIP-712

EIP-712 messages are handled by a separate filtering protocol (INS `1E`), signed per field. Calldata embedded in a message is described with dedicated filters (`FA` CALLDATA_INFO, `F9` VALUE, `F8` CALLEE, `F7` CHAIN_ID, `F6` SELECTOR, `F5` AMOUNT, `F4` SPENDER). Once the embedded calldata is known the host sends TRANSACTION_INFO and FIELDs as for a transaction.

### Limits

| Item | Limit |
|------|-------|
| TLV payload | 65535 bytes |
| Path elements | 16 |
| Nested arrays in a path | 8 |
| Iterations per array | 255 |
| Values per VALUE | 16 |
| TYPE_SIZE / CONSTANT | 32 bytes |
| Label | 20 chars |
| Intent, legal name, contract name | 30 chars |
| Creator name / URL | 22 / 26 chars |
| Threshold message / unit base | 20 / 10 bytes |
| Native currency addresses / sender addresses | 4 / 3 |
| Enum id / enum key | 8 bits / 8 bits |
| Tokens kept | 5 |

## Trezor : display formats (Protobuf)

References : `common/protob/messages-definitions.proto`, `common/protob/messages-ethereum.proto`, `docs/common/external-definitions.md`, `core/src/apps/ethereum/clear_signing.py`, `core/src/apps/ethereum/README.md`, `core/embed/rust/src/definitions/`

### Overview

The host does not send the ERC-7730 JSON. Each descriptor (one function of one contract on one chain) is converted to an `EthereumDisplayFormatInfo` Protobuf message, wrapped in a signed `trzd` blob. The same container format is used for network and token definitions.

The device **decodes the ABI** : the descriptor carries the function parameter types, and paths are lists of parameter / component indexes.

### Signed blob

All integers are little-endian.

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `trzd` |
| 4 | 1 | format version, ASCII `'1'` or `'2'` |
| 5 | 1 | definition type : `0` network, `1` token, `2` Solana token, `3` display format |
| 6 | 4 | data version (unix timestamp) |
| 10 | 2 | payload length N |
| 12 | N | Protobuf payload |
| 12+N | 1 | number of Merkle proof entries P |
| 13+N | 32·P | Merkle proof |
| ... | 1 | CoSi signature mask |
| ... | 64 | Ed25519 (CoSi) signature |

Trust model :

  * leaf : `SHA-256(0x00 || header || payload)` (bytes 0 to 12+N)
  * each proof step : `h = SHA-256(0x01 || min(h, p) || max(h, p))`
  * the Merkle root is signed with a CoSi aggregated Ed25519 signature by a subset of 3 keys (2 of 3 for format version `'1'`, 1 of 3 for format version `'2'`)
  * the device rejects blobs older than a minimum timestamp set at firmware build time. There is no expiry

A single signature can therefore cover a whole release of descriptors, tokens and networks.

### EthereumDisplayFormatInfo

```proto
message EthereumDisplayFormatInfo {
    required uint64 chain_id = 1;
    required bytes address = 2;
    required bytes func_sig = 3;
    required string intent = 4;
    repeated EthereumABIValueInfo parameter_definitions = 5;
    repeated EthereumERC7730FieldInfo field_definitions = 6;
    optional string provider_name = 7;
}
```

| # | Field | Semantics |
|---|-------|-----------|
| 1 | chain_id | deployment chain id |
| 2 | address | deployment address (20 bytes) |
| 3 | func_sig | selector (4 bytes) |
| 4 | intent | `intent` |
| 5 | parameter_definitions | ABI types of the function parameters, in order (no names) |
| 6 | field_definitions | fields, in display order |
| 7 | provider_name | displayed provider name (`metadata.owner`) |

### Fields

```proto
message EthereumERC7730FieldInfo {
    required EthereumERC7730Path path = 1;
    required string label = 2;
    required EthereumERC7730FieldFormatterType formatter = 3;
    // TokenAmountFormatter params
    optional EthereumERC7730Path token_path = 4;
    optional bytes threshold = 5;
    optional string threshold_message = 13;
    repeated bytes native_currency_address = 14;
    // UnitFormatter params
    optional uint32 decimals = 6;
    optional string base = 7;
    optional bool prefix = 8;
    // Constant token address
    optional bytes const_token_address = 9;
    // CalldataFormatter params
    optional EthereumERC7730Path callee_path = 10;
    optional bytes selector = 11;
    // EnumFormatter params
    repeated EthereumERC7730EnumEntry enum_values = 12;
}

message EthereumERC7730EnumEntry {
    required uint32 key = 1;
    required string value = 2;
}
```

| Formatter | Value | ERC-7730 format | Parameters used |
|-----------|-------|-----------------|-----------------|
| FORMATTER_ADDRESS_NAME | 0 | `addressName` | none (no trusted name resolution, checksummed address) |
| FORMATTER_AMOUNT | 1 | `amount` | none |
| FORMATTER_TOKEN_AMOUNT | 2 | `tokenAmount` | `token_path` or `const_token_address`, `threshold` (big-endian), `threshold_message`, `native_currency_address` |
| FORMATTER_UNIT | 3 | `unit` | `decimals`, `base`, `prefix` |
| FORMATTER_RAW | 4 | `raw` | none |
| FORMATTER_DATE | 5 | `date` | none (timestamp only) |
| FORMATTER_CALLDATA | 6 | `calldata` | `callee_path`, `selector` (constant) |
| FORMATTER_ENUM | 7 | `enum` | `enum_values`, inline |

There is no visibility, separator or group information : every field is displayed, in order. A path resolving to an array is formatted element by element.

### Paths

```proto
enum EthereumERC7730ContainerPath {
    FROM = 1;
    VALUE = 2;
    TO = 3;
}

message EthereumERC7730Path {
    // Exactly one of the following should be set:
    repeated sint32 path = 1;
    optional EthereumERC7730ContainerPath container_path = 2;
    optional string const_value = 3;
    optional sint32 slice_start = 4;
    optional sint32 slice_end = 5;
}
```

  * `path` is a list of indexes : parameter index, then tuple component index or array index. Negative array indexes count from the end. A path ending on an array selects all its elements; there is no wildcard in the middle of a path
  * `slice_start` / `slice_end` apply to the last step only (bytes, strings, arrays, or the 32-byte encoding of an integer)
  * `const_value` is a string constant (the host resolves `$.metadata.constants`)
  * there is no `@.chainId` container path
  * the device evaluates `container_path`, then `const_value`, then `path` (the "exactly one" rule is not enforced)

### ABI definitions

```proto
message EthereumABITupleInfo {
    repeated EthereumABIValueInfo fields = 1;
    required bool is_dynamic = 2;
}
message EthereumABIValueInfo {
    // Exactly one of the following should be set:
    optional EthereumABIType atomic = 1;
    optional EthereumABIType dynamic = 2;
    optional EthereumABITupleInfo tuple = 3;
    optional EthereumABIValueInfo array = 4;
}
```

`EthereumABIType` enumerates the supported leaf types : `0` address, `1`-`15` uint256 down to uint8 (256, 248, 160, 128, 120, 112, 96, 72, 64, 48, 40, 32, 24, 16, 8), `16` bool, `17` int160, `20`-`24` bytes32, bytes16, bytes8, bytes4, bytes20, `30` bytes (dynamic), `31` string (dynamic).

The device validates the encoding strictly (zero high bytes for addresses and small integers, bool in {0, 1}, zero padding for `bytesN`). Tuples may only contain leaves; arrays may contain leaves, tuples of leaves or arrays of leaves. `is_dynamic` is ignored.

### Auxiliary definitions

```proto
message EthereumNetworkInfo {
    required uint64 chain_id = 1;
    required string symbol = 2;
    required uint32 slip44 = 3;
    required string name = 4;
}
message EthereumTokenInfo {
    required bytes address = 1;
    required uint64 chain_id = 2;
    required string symbol = 3;
    required uint32 decimals = 4;
    required string name = 5;
}
```

There is no equivalent of trusted names, NFT collections, enum values (they are inline), maps or proxies.

### Transport and matching

  * `EthereumSignTx` / `EthereumSignTxEIP1559` carry `definitions` (field 12, `EthereumDefinitions { encoded_network = 1; encoded_token = 2; encoded_display_format = 3; }`) and `supports_definition_request` (field 15)
  * during signing, the device can ask the host for a descriptor or a token with `EthereumDefinitionRequest` (message 471 : `chain_id`, `token_address`, optional `func_sig`), answered by `EthereumDefinitionAck` (472)
  * a descriptor matches when `func_sig` equals the selector and `(chain_id, address)` equals `(chain id, to)` of the transaction. Built-in descriptors are tried first (ERC-20 `approve` / `transfer` on any contract, WETH), then the blob attached to the request, then a definition request
  * nested `calldata` : the inner descriptor is obtained by a definition request on `(chain id, callee, selector)`; `bytes[]` inner calldata is supported; nesting depth is 1; inside a sub-call `@.to` is the callee and `@.from` / `@.value` are not available
  * any formatting error falls back to blind signing; an invalid signed blob aborts signing
  * blobs are published at `https://data.trezor.io/firmware/definitions/` (`eth/chain-id/<id>/display-format/<address>-<selector>.dat`)

### Limits and unsupported features

  * calldata larger than 6144 bytes is never clear signed; a whole message is limited to 8 KiB
  * no EIP-712 clear signing
  * formats not supported : `nftName`, `duration`, `chainId`, `tokenTicker`, `interoperableAddressName`, `date` with block height encoding, `addressName` types / sources / sender address, `calldata` chain id / amount / spender
  * no visibility rules, separators, groups, maps, `interpolatedIntent`
  * enum keys limited to 32 bits
  * one deployment per blob

## PQ1 : compiled descriptors (IR + Merkle root in firmware)

References : `pqsigner-erc7730/src/ir.rs`, `pqsigner-erc7730/src/render/`, `pqsigner-erc7730/src/bundle.rs`, `pqsigner-erc7730/src/proof_set.rs`, `dbgen/src/erc7730.rs`, `secure/src/tx/erc7730.rs`, `secure/src/db_roots.rs`, `proto/src/lib.rs`, `docs/companion/companion-erc7730-implementation-guide.md`

### Overview

PQ1 is a post-quantum smart-account signer (ERC-4337 UserOperations signed with SPHINCS+). The host does not send the ERC-7730 JSON. At build time the `dbgen` tool compiles the ERC-7730 registry into one binary **IR** (intermediate representation) per `(chain id, contract)` deployment, containing all its formats. The IRs are the leaves of a SHA-256 Merkle tree whose root is **compiled into the firmware**. At signing time the companion application sends the IR of the called contract with its Merkle proof.

Like Ledger, the device does not decode the ABI : paths are programs walking the ABI encoding in 32-byte words. Unlike Ledger and Trezor, descriptors are not signed individually and cannot be updated without a firmware update.

### IR layout

All integers are big-endian. Header (134 bytes, `SCHEMA_VER = 0x06`) :

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| 0 | 1 | schema_ver | must be `0x06` |
| 1 | 1 | context_kind | `0x01` contract calldata, `0x02` EIP-712 |
| 2 | 8 | chain_id | EIP-712 : `domain.chainId` |
| 10 | 20 | contract | EIP-712 : `verifyingContract` |
| 30 | 32 | descriptor_hash | SHA-256 of the canonical (JCS) resolved ERC-7730 JSON |
| 62 | 32 | domain_separator | EIP-712 only, zero otherwise |
| 94 | 16 | owner | `metadata.owner`, ASCII, max 15 chars, NUL padded |
| 110 | 16 | contract_name | `metadata.contractName`, same rules |
| 126 | 2 | metadata_off | must be 134 |
| 128 | 2 | formats_off | `metadata_off + pool_len` |
| 130 | 2 | pool_len | size of the pool (paths, parameter blobs, enum tables) |
| 132 | 2 | formats_len | |

The formats section is a count (max 32) followed by format entries :

```
format = selector[4] | field_count u8 (max 24) | intent_len u8 | static_head_words u16
       | nested_descent_count u8 | string_preimage_count u8 | intent
       | type_hash[32]            ; EIP-712 only, selector = type_hash[0..4]
       | field * field_count
field  = format_op u8 | label_len u8 | label | path_off u16 | param_off u16   ; pool offsets, 0 = none
```

| format_op | ERC-7730 format |
|-----------|-----------------|
| `0x01` | `raw` |
| `0x02` | `amount` |
| `0x03` | `tokenAmount` |
| `0x04` | `nftName` |
| `0x05` | `date` |
| `0x06` | `duration` |
| `0x07` | `addressName` |
| `0x08` | `enum` |
| `0x09` | `unit` |
| `0x0A` | `calldata` |
| `0x0B` | `chainId` |
| `0x0C` | `tokenTicker` |
| `0x0D` | `interoperableAddressName` |
| `0x0E` | encrypted (always refused) |
| `0x0F` | Uniswap V3 packed path (PQ1 extension) |

### Paths

A pool entry `[len][opcodes]` :

| Opcode | Code | Argument | Meaning |
|--------|------|----------|---------|
| RootStructured | `0x10` | — | `#` : calldata (after the selector) or EIP-712 `encodeData` |
| RootContainer | `0x11` | — | `@` : followed by FieldIdx carrying a container code |
| RootMetadata | `0x12` | — | `$` : rejected by the renderer (resolved at build time) |
| FieldIdx | `0x20` | u16 | add N words to the current position (like Ledger TUPLE) |
| ArrayIdx | `0x21` | u16 | array index (tokenPath only) |
| ArraySlice | `0x22` | u16 start, u16 len, u8 from_end | 20-byte slice (tokenPath only) |
| ArrayLast | `0x23` | — | last element (tokenPath only) |
| ArrayAll | `0x24` | — | every element of a single top-level static `T[]` (max 8) |
| FollowOffset | `0x25` | — | follow an ABI offset word (like Ledger REF) |

Container codes are the first 2 bytes of `keccak256(name)` : `@.value` `0x81AF`, `@.to` `0x1B56`, `@.from` `0x45A9`, `@.chainId` `0x8ED9`, `@.nonce` `0x7AB1` (PQ1 addition, UserOperation nonce).

There is no explicit leaf element : the value type is given by a `terminal_kind` parameter (`0x01` unsigned, `0x02` signed, `0x03` address, `0x04` bool, `0x05` fixed bytes, `0x06` dynamic string, `0x07` dynamic bytes, `0x08` constant text, `0x09` nested struct, `0x0A` EIP-712 string hash) and an `integer_width` parameter (1..32 bytes), which play the role of `type-family` / `type-size`.

### Field parameters

Each field has a parameter blob `[u8 len]` followed by `[tag][len][payload]` entries (tags `0x30`-`0x4D`, unique) :

| Tag | Parameter | Tag | Parameter |
|-----|-----------|-----|-----------|
| `0x30` | token path | `0x3F` | visibility |
| `0x31` | token (constant address) | `0x40` | constant value (text) |
| `0x32` | threshold (32 bytes) | `0x41` | nested EIP-712 struct |
| `0x33` | threshold message (max 16) | `0x42` | native currency addresses (1-2) |
| `0x34` | address types (bitset) | `0x43` | dynamic kind |
| `0x35` | address sources (bitset) | `0x44` | NFT collection (constant) |
| `0x36` | date encoding (`0` timestamp, `1` blockheight) | `0x45` | NFT collection path (`@.to` only) |
| `0x37` | enum table (pool offset) | `0x46` | interpolated intent program |
| `0x38` | decimals | `0x47` | terminal kind |
| `0x39` | unit base | `0x48` | integer width |
| `0x3A` | prefix (only `0`) | `0x49` | sender addresses (1-2) |
| `0x3B` | suffix | `0x4A` | word guard (EQ / NE on a 32-byte word) |
| `0x3C` | nested selector | `0x4B` | exact empty bytes |
| `0x3D` | nested callee (4-byte path) | `0x4C` | EIP-712 string preimage |
| `0x3E` | fallback label | `0x4D` | dynamic tail topology |

Visibility values : `0x00` always, `0x01` never, `0x02` optional, `0x03` ifNotIn, `0x04` mustMatch. Constraint lists cannot be encoded today : `ifNotIn` fields are always displayed and `mustMatch` makes the device refuse the format.

Enum tables are inline in the pool : `count u8`, then `key u64 | len u8 | label` (max 255 entries, labels max 48 chars).

The allowed terminal kinds and parameters of each format are checked by a policy table shared by `dbgen` and the firmware.

### Transport and matching

The IR travels in a bundle : `ir_len u16 | IR | leaf_index u32 | proof_depth u32 | proof[depth][32]`. For a nested call, a proof set carries two bundles (outer call and child) : `0xE773 | version 1 | count 2 | (len u16 | bundle) * 2`.

  * USB HID transport (APDU-like framing), no QR codes. The bundle is a trailer of `CMD_SIGN_USEROP` (7), a TLV record (kind 7) per inner call of `CMD_SIGN_USEROP_BATCH` (30, up to 4 calls), or the last element of `CMD_SIGN_OFFCHAIN` (16) for EIP-712
  * the descriptor applies to the **inner call** of the UserOperation (`to`, `value`, `data`), not to the smart account `execute` wrapper. `@.from` is the smart account address, derived by the device
  * the companion looks up the IR by `(chain, to)` (or `(chain, verifyingContract, domain separator, type hash)` for EIP-712) in a host catalogue. The device selects the format by the calldata selector (or the full 32-byte type hash) and checks `(chain id, contract)` (and the domain separator for EIP-712) against the call
  * no proxy support : a proxy must be listed in the descriptor deployments
  * nested calldata : one level, restricted to call shapes enabled by a firmware policy table (empty in production); callee and selector only

### Auxiliary data

Tokens (chain, address, decimals, name, symbol) and trusted names (chain, address, name) are separate Merkle-proven bundles (little-endian) against their own firmware roots, sent as trailers of the same request (up to 4 names). Trusted names have no type or source : an `addressName` field declaring types or sources is displayed as a raw address. Network names and native tickers are hardcoded. There are no NFT collection, enum-value, map or proxy structures.

### Trust model

  * leaf = `SHA-256(0x00 || IR)`, node = `SHA-256(0x01 || left || right)`, the last leaf is duplicated to fill a level, the leaf index selects left / right at each level, depth max 32
  * the root (`ERC7730_DESCRIPTORS_ROOT`, 365 descriptors) and the descriptor count are compiled into the secure firmware image, signed with SPHINCS+ : this is what makes descriptor authentication post-quantum. The leaf index must be lower than the descriptor count
  * no per-descriptor signature, key id, issue date or expiry : freshness is the firmware version
  * provenance of the registry (ERC-8176 attestations) is checked by `dbgen` on the host only; the current catalogue is marked development-unattested
  * the firmware also embeds a Bloom filter of every `(chain, contract, selector)` of the registry : a call known to the registry sent without its descriptor is refused instead of being blind signed. Any rendering error on a verified descriptor is also a refusal

### EIP-712

Supported natively (context kind `0x02`) : the IR binds the chain, verifying contract, domain separator and the full primary type hash. Nested structs (depth max 8, 32 members, arrays max 6 elements) are supplied by the host as an extra blob checked against the signed hashes.

### Limits

| Item | Limit |
|------|-------|
| IR | 4096 bytes |
| Formats per IR / fields per format | 32 / 24 |
| Path steps | 8 |
| Parameter entry | 254 bytes |
| Owner, contract name | 15 chars |
| Label | 16 display columns (truncated) |
| Intent | 254 bytes (2 display lines, truncated) |
| Threshold message | 16 chars |
| Native currency / sender addresses | 2 / 2 |
| Enum entries | 255 |
| Rendered array elements | 8 |
| Calldata | 4096 bytes |

### Unsupported features and notes

  * formats : encryption, `calldata` amount / spender / chain id, `unit` prefix; `nftName` shows the token id and collection address (no NFT collection data); `interoperableAddressName` takes a 20-byte address and prefixes the chain, it does not decode ERC-7930 bytes
  * no maps, no visibility constraint lists, no `iteration`, separators ignored; array indexes and slices only in token paths; dynamic data limited to top-level arguments (with an authenticated layout for 2-4 dynamic arguments)
  * `interpolatedIntent` : one substitution of an amount / tokenAmount field, contract context only
  * PQ1 extensions : `@.nonce`, word guards, Uniswap V3 packed path
  * some source comments are outdated (e.g. ArrayIdx / ArraySlice argument sizes in `ir.rs`, "1 today" for the schema version in `proto/src/lib.rs`, a reference to an ABI decoder in `lib.rs`); the code is described above

# Comparison

## Architecture

| Topic | Ledger | Trezor | PQ1 | Draft CBOR (previous version) |
|-------|--------|--------|-----|-------------------------------|
| Descriptor granularity | one `(chain, address, selector)` | one `(chain, address, selector)` | one `(chain, address)` with up to 32 selectors | one `(chain, address, selector)` |
| Encoding | TLV | Protobuf in a `trzd` blob | custom binary IR + TLV parameters | CBOR arrays |
| Fields | separate unsigned messages, committed by a SHA3-256 hash in the descriptor | inline, covered by the blob signature | inline, covered by the Merkle proof | inline, covered by the descriptor signature |
| Signature | ECDSA secp256k1 over SHA-256, per structure | CoSi Ed25519 over a Merkle root, one signature per release | none per descriptor : Merkle proof to a root in the SPHINCS+-signed firmware | unspecified `bstr` |
| Freshness | none for descriptors, device challenge for trusted names / proxies | minimum timestamp in firmware | firmware version | none |
| ABI | not needed on device | parameter types sent, decoded on device | not needed on device | not needed on device |
| Path model | slot program (tuple offset, array, ref, leaf, slice) | index path + final slice | word program (field index, follow offset, array all), no leaf element | slot program |
| Container paths | `0` FROM `1` TO `2` VALUE `3` CHAIN_ID | `1` FROM `2` VALUE `3` TO | keccak prefixes : `0x45A9` FROM `0x1B56` TO `0x81AF` VALUE `0x8ED9` CHAIN_ID `0x7AB1` NONCE | same as Ledger |
| Constants | bytes (max 32), typed by the VALUE | string | resolved at build time into typed parameters | bytes |
| Enums | separate signed entries, id + value (8 bits) | inline in the field, uint32 keys | inline in the pool, u64 keys | separate signed entries |
| Maps | no | no | no | separate signed entries |
| Visibility | MUST_BE / IF_NOT_IN (+ constraints) | no | always / never / optional; ifNotIn shown, mustMatch refused (no constraints) | MUST_BE / IF_NOT_IN |
| Groups | flattened | flattened | flattened | GROUP param |
| Metadata | owner, legal name, URL, contract name, deploy date | provider name | owner, contract name (15 chars) | same as Ledger |
| Tokens | legacy signed structure (ticker, decimals) | signed definition (symbol, decimals, name) | Merkle-proven bundle (symbol, decimals, name) | signed structure (decimals only) |
| NFT collections | legacy signed structure | no | no | signed structure |
| Trusted names | signed structure, types and sources | no | Merkle-proven bundle, no types or sources | signed structure |
| Networks | signed structure | signed definition | hardcoded | no |
| Proxies | signed structure | no | no | no |
| Nested calldata | callee, selector, chain id, amount, spender, unlimited depth | callee, constant selector, depth 1 | callee, selector, depth 1, allow-listed shapes only | same as Ledger |
| EIP-712 | yes, separate filtering protocol | no | yes, native (domain separator + type hash binding) | TODO |
| Delivery | host pushes everything before signing | host attaches the descriptor, device can pull more | trailer of the sign request (ERC-4337 UserOperation inner call) | inside `eth-sign-request` |

## Format support

| ERC-7730 v2 feature | Ledger | Trezor | PQ1 | Common data model |
|---------------------|--------|--------|-----|-------------------|
| `raw` | yes | yes | yes | yes |
| `amount` | yes | yes | yes | yes |
| `tokenAmount` (token, native currency, threshold, message) | yes | yes | yes (max 2 native currency addresses) | yes |
| `tokenAmount` `chainId` / `chainIdPath` | no | no | no | optional |
| `nftName` | yes | no | token id + collection address only | yes |
| `date` timestamp / blockheight | yes / yes | yes / no | yes / yes | yes / yes |
| `duration` | yes | no | yes | yes |
| `unit` (`base`, `decimals`) / `prefix` | yes / ignored | yes / yes | yes / no | yes / yes |
| `enum` | yes (signed entries) | yes (inline) | yes (inline) | yes (both) |
| `chainId` | yes | no | yes | yes |
| `addressName` / `types`, `sources` / `senderAddress` | yes / yes / yes | address only / no / no | yes / raw address if set / yes (UserOperation sender) | yes / yes / yes |
| `interoperableAddressName` | no | no | partial (20-byte address + chain) | optional |
| `tokenTicker` / `chainId` | yes / no | no / no | yes / no | yes / optional |
| `calldata` callee, selector | yes | yes (selector constant only) | allow-listed shapes only | yes |
| `calldata` chainId, amount, spender | yes | no | no | yes |
| Nested calldata depth > 1 | yes | no | no | optional |
| Groups, `iteration` | flattened | flattened | flattened / no | optional |
| `separator` | no | no | ignored | optional |
| `visible` : `always`, `never` | yes | always only | yes | yes |
| `visible` : `optional` | no | no | yes | optional |
| `visible` : `ifNotIn`, `mustMatch` | yes | no | always shown / refused | yes |
| `interpolatedIntent` | no | no | partial (one amount substitution) | optional |
| `encryption` | no | no | no (refused) | optional |
| `metadata.maps` | no | no | no | optional |
| `metadata.constants` | yes (constant VALUE) | yes (string constant) | yes (build time) | yes |
| EIP-712 messages | yes | no | yes | TODO |

# Common data model

This section is normative. The requirement levels "MUST", "SHOULD" and "MAY" follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

Each structure is given as a table of logical fields. For each field :

  * *ERC-7730* gives where the value comes from in the ERC-7730 file (paths relative to the selected `display.formats.<format id>.fields.[<field id>]` entry unless absolute)
  * *CBOR* gives the position in the [CBOR binding](#cbor-binding-cddl) array
  * *Ledger* gives the TLV tag in the corresponding Ledger structure
  * *Trezor* gives the Protobuf field number in the corresponding Trezor message

"—" means the binding cannot carry the field today; [Vendor bindings](#vendor-bindings) lists the proposed extensions.

The PQ1 mapping, which groups all descriptors of a contract in one IR, is given separately in [PQ1 IR binding](#pq1-ir-binding).

## Design choices

  * **Paths are slot programs.** The normative path is the Ledger-style program walking the ABI encoding (tuple offset, array, ref, leaf, slice). It does not require an ABI decoder on the device and is strictly more expressive than index paths (wildcards in the middle of a path, nested arrays). A host converts an ERC-7730 path to a slot program using the function ABI ([conversion](#converting-erc-7730-paths)). The same conversion turns Trezor index paths into slot programs
  * **The ABI is optional.** A descriptor MAY carry the function parameter types (`abi`). Signers that validate the ABI encoding strictly (as Trezor does) or evaluate index paths use it; others ignore it
  * **Container paths keep the current numbering** (`0` FROM, `1` TO, `2` VALUE, `3` CHAIN_ID). Trezor uses different numbers, the binding maps them
  * **Enums can be inline or external.** An enum parameter either carries its entries (covered by the descriptor signature, as Trezor) or refers to separately signed `enum-value` structures (as Ledger). Keys are unsigned integers of any size
  * **Fields can be inline or streamed.** A descriptor either contains its fields (default) or a SHA3-256 hash committing to fields sent separately (as Ledger, for signers that cannot hold a whole descriptor in memory)
  * **Signatures are binding-specific.** A signature covers the bytes of one binding; a registry signs each binding it publishes. What is portable is the data model and the conversion from ERC-7730 JSON. Each signed structure carries a signature envelope identifying the algorithm and key, and an issue date that signers can use to reject outdated data
  * **One descriptor per selector.** Ledger and Trezor authenticate one `(chain, contract, selector)` at a time; PQ1 groups all the formats of a contract in one IR. A binding MAY group descriptors, but each descriptor keeps its own selector binding
  * **Everything a signer resolves is a separate signed structure** : tokens, NFT collections, networks, trusted names, enum values, map entries, proxies. They can be published and signed independently from descriptors

## Descriptor (`transaction-info`)

| Field | Type | Required | ERC-7730 | CBOR | Ledger `TRANSACTION_INFO` | Trezor `EthereumDisplayFormatInfo` |
|-------|------|----------|----------|------|-------------------------|-------------------------------------|
| version | uint | yes | — | 0 | `0x00` | blob format version |
| chain-id | uint64 | yes | `$.context.contract.deployments.[<i>].chainId` | 1 | `0x01` | 1 |
| contract | address | yes | `$.context.contract.deployments.[<i>].address` | 2 | `0x02` | 2 |
| selector | 4 bytes | yes | selector of `$.display.formats.<format id>` | 3 | `0x03` | 3 |
| intent | text | yes | `$.display.formats.<format id>.intent` | 4 | `0x05` | 4 |
| creator-name | text | no | `$.metadata.owner` | 5 | `0x06` | 7 |
| creator-legal-name | text | no | `$.metadata.info.legalName` (ERC-7730 v1 only) | 6 | `0x07` | — |
| creator-url | text | no | `$.metadata.info.url` | 7 | `0x08` | — |
| contract-name | text | no | `$.metadata.contractName` or `$.context.$id` | 8 | `0x09` | — |
| deploy-date | uint (unix) | no | `$.metadata.info.deploymentDate` | 9 | `0x0A` | — |
| fields | list of [field](#field) | one of fields / fields-hash | `$.display.formats.<format id>.fields` (flattened) | 10 | separate `FIELD` messages | 6 |
| fields-hash | 32 bytes | one of fields / fields-hash | SHA3-256 of the encoded fields | 10 | `0x04` | — |
| interpolated-intent | text | no | `$.display.formats.<format id>.interpolatedIntent` | 11 {1} | — | — |
| abi | list of [abi-type](#abi-type) | no | parameter types of the format key | 11 {2} | — | 5 |
| signature | [signature envelope](#signature-envelope) | yes | — | 12 | `0xFF` | blob trailer |

Rules :

  * a descriptor is produced for each deployment of the ERC-7730 file
  * a signer MUST use a descriptor only if `(chain-id, contract, selector)` equals the chain id, destination (or proxy implementation, see [proxy-information](#proxy-information)) and selector of the call being displayed
  * `intent` MUST be displayed. When `interpolated-intent` is present, a signer MAY display it instead, and MUST fall back to `intent` if any interpolation fails
  * `fields` are displayed in order. Fields with an `excluded` path or `visible: never` without constraints are not encoded
  * with `fields-hash`, the fields are sent after the descriptor; the signer MUST reject the descriptor if SHA3-256 over the concatenated encoded fields does not equal `fields-hash` before signing

## Field

| Field | Type | Required | ERC-7730 | CBOR | Ledger `FIELD` | Trezor `EthereumERC7730FieldInfo` |
|-------|------|----------|----------|------|----------------|-----------------------------------|
| label | text | yes | `.label` | 0 | `0x01` | 2 |
| param | [param](#params) | yes | `.format` + `.params` + `.path` | 1 | `0x02` + `0x03` | 3 + parameters |
| visibility | [visibility](#visibility) | no (default always) | `.visible` | 2 | `0x04` + `0x05` | — |
| separator | text | no | `.separator` | 3 | — | — |
| encryption | [encryption](#encryption) | no | `.encryption` | 4 | — | — |

## Visibility

| Mode | Value | ERC-7730 | Constraints | Signer behaviour |
|------|-------|----------|-------------|------------------|
| always | absent | `"always"` or no `visible` | — | display |
| must-be | 1 | `{"mustMatch": [...]}` | 1 or more | do not display; reject if the value is not in the constraints |
| if-not-in | 2 | `{"ifNotIn": [...]}` | 1 or more | display only if the value is not in the constraints |
| optional | 3 | `"optional"` | none | MAY display |

Constraints are compared to the value according to its type family (numeric for UINT / INT, 20-byte right-aligned for ADDRESS, zero / non-zero for BOOL, exact bytes for BYTES / STRING). A signer MUST apply visibility rules to every param type.

## Params

Every param has a type (the discriminant) and a main `value`. The *Ledger* column is the PARAM_TYPE, the *Trezor* column the formatter.

| Param | Type | ERC-7730 format | Ledger | Trezor |
|-------|------|-----------------|--------|--------|
| raw | 0 | `raw` | `0x00` | 4 |
| amount | 1 | `amount` | `0x01` | 1 |
| token-amount | 2 | `tokenAmount` | `0x02` | 2 |
| nft | 3 | `nftName` | `0x03` | — |
| datetime | 4 | `date` | `0x04` | 5 (timestamp only) |
| duration | 5 | `duration` | `0x05` | — |
| unit | 6 | `unit` | `0x06` | 3 |
| enum | 7 | `enum` | `0x07` | 7 |
| trusted-name | 8 | `addressName`, `interoperableAddressName` | `0x08` | 0 (without parameters) |
| calldata | 9 | `calldata` | `0x09` | 6 |
| token | 10 | `tokenTicker` | `0x0A` | — |
| network | 11 | `chainId` | `0x0B` | — |
| group | 12 | nested `fields` with `iteration` | — | — |

Parameters :

| Param | Parameter | Type | Required | ERC-7730 | Ledger tag | Trezor field |
|-------|-----------|------|----------|----------|------------|--------------|
| all but group | value | [value](#value) | yes | `.path` / `.value` | `0x01` | `path` (1) |
| token-amount | token | value | no | `.params.tokenPath` / `.params.token` | `0x02` | `token_path` (4) / `const_token_address` (9) |
| | native-currency | list of addresses (max 4) | no | `.params.nativeCurrencyAddress` | `0x03` | 14 |
| | threshold | uint256 | no | `.params.threshold` | `0x04` | 5 |
| | above-threshold-msg | text | no | `.params.message` | `0x05` | 13 |
| | chain-id | value | no | `.params.chainIdPath` / `.params.chainId` | — | — |
| nft | collection | value | yes | `.params.collectionPath` / `.params.collection` | `0x02` | — |
| datetime | encoding | `0` timestamp, `1` block height | yes | `.params.encoding` | `0x02` | — |
| unit | base | text | yes | `.params.base` | `0x02` | 7 |
| | decimals | uint | no (default 0) | `.params.decimals` | `0x03` | 6 |
| | prefix | bool | no (default false) | `.params.prefix` | `0x04` | 8 |
| enum | enum | enum id, or inline list of (key, name) | yes | `.params.$ref` → `$.metadata.enums.<id>` | `0x01` (id) | `enum_values` (12) |
| trusted-name | types | list of [trusted-name-type](#enumerations) | no (any) | `.params.types` | `0x02` | — |
| | sources | list of uint | no (any) | `.params.sources` | `0x03` | — |
| | sender-address | list of addresses (max 3) | no | `.params.senderAddress` | `0x04` | — |
| | value-type | `0` address, `1` ERC-7930 interoperable address | no (default 0) | format name | — | — |
| calldata | callee | value | yes | `.params.calleePath` / `.params.callee` | `0x02` | `callee_path` (10) |
| | chain-id | value | no | `.params.chainIdPath` / `.params.chainId` | `0x03` | — |
| | selector | value | no | `.params.selectorPath` / `.params.selector` | `0x04` | `selector` (11, constant only) |
| | amount | value | no | `.params.amountPath` / `.params.amount` | `0x05` | — |
| | spender | value | no | `.params.spenderPath` / `.params.spender` | `0x06` | — |
| token | native-currency | list of addresses | no | — | `0x02` | — |
| | chain-id | value | no | `.params.chainIdPath` / `.params.chainId` | — | — |
| group | label | text | no | `.label` of the group | — | — |
| | iteration | `0` bundled, `1` sequential | no (default bundled) | `.iteration` | — | — |
| | fields | list of fields | yes | `.fields` | — | — |

Semantics follow the ERC-7730 format definitions. In addition :

  * token-amount : the token decimals and ticker come from a [token-information](#token-information) structure matching `(chain-id, token)`; `chain-id` defaults to the descriptor chain id. If the token is in `native-currency`, the chain native currency is used ([network-information](#network-information)). An unknown token MUST be shown as a raw value with a warning
  * enum : an inline list takes precedence. With an enum id the signer looks up an [enum-value](#enum-value) matching `(chain-id, contract, selector, enum-id, key)`. A value without a matching entry MUST make the field fail
  * trusted-name : the signer resolves the address with [trusted-name](#trusted-name) structures matching the requested types and sources, and displays the checksummed address when none matches. An address in `sender-address` is replaced by the signer address
  * calldata : the signer creates a nested call `(to = callee, from = spender or current from, value = amount or 0, chain id = chain-id or current)` and looks for a descriptor for it. If the value yields N inner calldata, callee (and the other values) yield either 1 or N values. When no descriptor is found the signer SHOULD display the callee and a hash of the inner calldata
  * group : the fields of a group are displayed in the given `iteration` order; array values of the group fields iterate together (bundled) or one after the other (sequential)

## Value

| Field | Type | Required | CBOR | Ledger `VALUE` | Trezor |
|-------|------|----------|------|----------------|--------|
| type-family | [type-family](#enumerations) | yes | 0 | `0x01` | implied by the ABI |
| type-size | uint (bytes, 1..32) | no | 1 | `0x02` | implied by the ABI |
| source | data path / container / constant / map reference | yes | 2 | `0x03` / `0x04` / `0x05` / — | `path` / `container_path` / `const_value` |

Sources :

| Source | Content | ERC-7730 | Ledger | Trezor |
|--------|---------|----------|--------|--------|
| data path | list of [path elements](#path-elements) | `#.` or relative path | DATA_PATH (`0x03`) | `path` + `slice_start` / `slice_end` |
| container | `0` FROM, `1` TO, `2` VALUE, `3` CHAIN_ID | `@.from`, `@.to`, `@.value`, `@.chainId` | CONTAINER_PATH (`0x04`), same numbers | `container_path` : FROM `1`, TO `3`, VALUE `2`, no CHAIN_ID |
| constant | bytes (max 32) | `value`, `$.metadata.constants.*`, constant params | CONSTANT (`0x05`) | `const_value` (string), `const_token_address` |
| map reference | map id + key value | `$.metadata.maps.<id>` | — | — |

A value yields one or more values when the path iterates arrays. A signer MUST support at least 16 values per value.

## Path elements

| Element | Id | Content | ERC-7730 | Ledger DATA_PATH |
|---------|----|---------|----------|------------------|
| tuple | 0 | slot offset (uint16) | named component | `0x01` |
| array | 1 | weight (element size in slots), start, end (int16, optional) | `.[i]`, `.[a:b]`, `.[]` | `0x02` |
| ref | 2 | — | (implied by dynamic types) | `0x03` |
| leaf | 3 | `1` array, `2` tuple, `3` static, `4` dynamic | (implied by the type) | `0x04` |
| slice | 4 | start, end (int16, optional) | `.[a:b]` on bytes, string or integer | `0x05` |

Evaluation is described in [DATA_PATH](#data_path). A signer MUST support at least 16 elements per path and 2 nested arrays, and SHOULD support 8 nested arrays.

### Converting ERC-7730 paths

Given the function ABI, a host converts a path by walking the types from the top-level parameter tuple :

  * component `k` of a tuple : emit `tuple(n)` where `n` is the sum of the head sizes of components `0..k-1` (a dynamic type takes 1 slot, a static tuple or fixed array the sum of its components). If component `k` is dynamic, emit `ref`
  * element `[i]`, `[a:b]` or `[]` of a dynamic array : emit `array(weight, start, end)` where `weight` is the head size of the element type. If the element type is dynamic, emit `ref`
  * element of a fixed array `T[n]` : emit `tuple(i * head size of T)` (or expand into an array iteration for slices)
  * at the end, emit `leaf(static)` for a static type or `leaf(dynamic)` for `bytes` / `string`, then `slice(a, b)` if the path ends with a slice

The same algorithm converts a Trezor index path (which is an ERC-7730 path with names replaced by indexes).

## Abi type

| Kind | Id | Content | Trezor `EthereumABIValueInfo` |
|------|----|---------|-------------------------------|
| leaf | 0 | type-family, type-size (null for `bytes` / `string`) | `atomic` (1) / `dynamic` (2) |
| tuple | 1 | list of abi types | `tuple` (3) |
| array | 2 | element abi type, length (null for dynamic arrays) | `array` (4) |

## Encryption

| Field | Type | Required | ERC-7730 |
|-------|------|----------|----------|
| scheme | text | yes | `.encryption.scheme` |
| plaintext-type | abi type | no | `.encryption.plaintextType` |
| fallback-label | text | no | `.encryption.fallbackLabel` |

A signer that cannot decrypt displays `fallback-label` (or a generic placeholder) followed by the raw value.

## Auxiliary signed structures

All structures below carry a `version` and a [signature envelope](#signature-envelope).

### enum-value

| Field | Type | ERC-7730 | Ledger `ENUM_VALUE` |
|-------|------|----------|---------------------|
| chain-id | uint64 | `$.context.contract.deployments.[<i>].chainId` | `0x01` |
| contract | address | `$.context.contract.deployments.[<i>].address` | `0x02` |
| selector | 4 bytes | selector using the enum | `0x03` |
| enum-id | uint | index of `$.metadata.enums.<id>` in the file | `0x04` |
| key | uint | `$.metadata.enums.<id>` key | `0x05` |
| name | text | `$.metadata.enums.<id>.<key>` | `0x06` |

Trezor carries enums inline only.

### map-entry

| Field | Type | ERC-7730 |
|-------|------|----------|
| chain-id | uint64 | `$.context.contract.deployments.[<i>].chainId` |
| contract | address | `$.context.contract.deployments.[<i>].address` |
| selector | 4 bytes | selector using the map |
| map-id | uint | index of `$.metadata.maps.<id>` in the file |
| key | bytes | key of `$.metadata.maps.<id>.values` |
| value | bytes | value associated with the key |

Neither Ledger nor Trezor supports maps.

### trusted-name

| Field | Type | Ledger `TRUSTED_NAME` |
|-------|------|------------------------|
| type | [trusted-name-type](#enumerations) | `0x70` |
| source | uint (vendor specific) | `0x71` |
| chain-id | uint64 | `0x23` |
| address | address | `0x22` |
| name | text | `0x20` |
| challenge | uint32, optional | `0x12` |

Sources are vendor specific (see ERC-7730 "Address types and sources"). A signer MAY require a challenge it generated for names of type `eoa` or `wallet`, since these names are usually produced dynamically (ENS resolution, address book).

### token-information

| Field | Type | Ledger ERC-20 | Trezor `EthereumTokenInfo` |
|-------|------|---------------|----------------------------|
| chain-id | uint64 | `chain_id` (u32) | 2 |
| contract | address | `address` | 1 |
| ticker | text | `ticker` | 3 |
| decimals | uint | `decimals` | 4 |
| name | text, optional | — | 5 |

### nft-collection-information

| Field | Type | Ledger NFT |
|-------|------|------------|
| chain-id | uint64 | `chain_id` |
| contract | address | `address` |
| collection-name | text | `collection name` |

### network-information

| Field | Type | Ledger `NETWORK_INFO` | Trezor `EthereumNetworkInfo` |
|-------|------|-----------------------|------------------------------|
| chain-id | uint64 | `0x23` | 1 |
| name | text | `0x52` | 4 |
| ticker | text | `0x24` | 2 |
| slip44 | uint, optional | — | 3 |
| icon-hash | 32 bytes, optional | `0x53` | — |

### proxy-information

| Field | Type | Ledger `PROXY_INFO` |
|-------|------|---------------------|
| chain-id | uint64 | `0x23` |
| proxy | address | `0x22` |
| selector | 4 bytes, optional | `0x41` |
| implementation | address | `0x42` |
| delegation-type | `0` proxy, `1` issued from factory, `2` delegator | `0x43` |

When a proxy-information matches `(chain id, to [, selector])`, the signer uses `implementation` instead of `to` to match descriptors, enum values and map entries.

## Signature envelope

| Field | Type | Content |
|-------|------|---------|
| algorithm | uint | `1` ECDSA secp256k1 over SHA-256, DER signature. `2` Ed25519. `3` Ed25519 CoSi over a Merkle root. `4` Merkle membership in a root embedded in the signer (no signature) |
| key-id | bytes or uint | identifies the signing key (key id, certificate id, or CoSi signature mask) |
| issued-at | uint (unix timestamp), optional | issue date of the signed data |
| signature | bytes | the signature |
| merkle-proof | list of 32 byte hashes | for algorithms `3` and `4`, empty otherwise |

The signed message is the binding encoding of the structure where the envelope only contains `algorithm`, `key-id` and `issued-at` (see the [CBOR binding](#signed-structures) for the exact rule). For algorithm `3` the signed message is the Merkle root computed from the leaf `SHA-256(0x00 || message)` and the proof, as in the Trezor blob format. For algorithm `4` (PQ1) there is no signature : `signature` is empty, `key-id` is the leaf index, and the root computed from the leaf `SHA-256(0x00 || message)` and `merkle-proof` MUST equal a root embedded in the signer, which is authenticated by the firmware signature.

A signer SHOULD reject signed data whose `issued-at` is older than a minimum value it knows (for example set at firmware build time).

## Enumerations

```
type-family          : 1 UINT, 2 INT, 3 UFIXED, 4 FIXED, 5 ADDRESS, 6 BOOL, 7 BYTES, 8 STRING
container-path       : 0 FROM, 1 TO, 2 VALUE, 3 CHAIN_ID
path-leaf-type       : 1 ARRAY, 2 TUPLE, 3 STATIC, 4 DYNAMIC
datetime-type        : 0 timestamp, 1 blockheight
group-iteration-type : 0 bundled, 1 sequential
trusted-name-value-t : 0 address, 1 interoperable address (ERC-7930)
trusted-name-type    : 1 eoa, 2 contract, 3 collection, 4 token, 5 wallet, 6 context-address
vis-mode             : 1 MUST_BE, 2 IF_NOT_IN, 3 OPTIONAL
delegation-type      : 0 proxy, 1 issued from factory, 2 delegator
signature-algorithm  : 1 ECDSA secp256k1 SHA-256, 2 Ed25519, 3 Ed25519 CoSi Merkle, 4 embedded Merkle root
```

`context-address` (a Ledger-specific trusted name type) is kept for compatibility; it is not an ERC-7730 address type.

## Minimum capabilities

A conforming signer MUST support at least the following. The minimum is the lowest value supported by the existing implementations, except for visibility constraints (see below).

| Item | Ledger | Trezor | PQ1 | Minimum |
|------|--------|--------|-----|---------|
| Label | 20 chars | message size | 16 columns | 16 characters |
| Intent | 30 chars | message size | 254 bytes | 30 characters |
| Creator name, contract name | 22, 30 chars | message size, — | 15, 15 chars | 15 characters |
| Legal name, URL (when displayed) | 30, 26 chars | — | — | 26 characters |
| Threshold message | 20 chars | message size | 16 chars | 16 characters |
| Unit base | 10 chars | message size | pool entry | 10 characters |
| Path elements | 16 | not applicable | 8 | 8 |
| Nested arrays in a path | 8 | 2 | 1 (top level) | 1 |
| Values per value | 16 | not limited | 8 | 8 |
| Native currency addresses | 4 | not limited | 2 | 2 |
| Sender addresses | 3 | — | 2 | 2 |
| Visibility constraints | not limited | — | — | 5 |
| Nested calldata depth | not limited | 1 | 1 (allow-listed) | 1 |
| Calldata size | APDU buffer | 6144 bytes | 4096 bytes | 4096 bytes |
| Encoded descriptor | 65535 bytes | 65535 bytes | 4096 bytes (all formats of a contract) | 4096 bytes |

Visibility constraints are kept at 5 because `mustMatch` is a safety check : a signer that cannot evaluate constraints (Trezor, PQ1 today) MUST refuse descriptors carrying them rather than display them without the check.

Longer strings MAY be truncated with a visible marker. A signer that cannot process a descriptor (unknown param, limit exceeded, missing auxiliary structure) MUST NOT display a partial clear signing screen; it MUST either reject the transaction or fall back to blind signing with the user's consent.

# CBOR binding (CDDL)

The CBOR binding is written in Concise Data Definition Language [`CDDL`](https://datatracker.ietf.org/doc/html/rfc8610). It extends [ERC-4527](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-4527.md) `eth-sign-request` to provide ERC-7730 descriptors and the necessary additional information to handle it.

The encoding logic is derived from [Ledger Generic Parser](https://github.com/LedgerHQ/app-ethereum/blob/develop/doc/tlv_structs.md#transaction_info)

Encoders MUST use the deterministic encoding of [RFC 8949 section 4.2.1](https://www.rfc-editor.org/rfc/rfc8949#section-4.2.1).

## common data CDDL

The following data is used by the different elements

```
; ---------- shared leaf types ----------
evm-address   = bstr .size 20
func-selector = bstr .size 4
hash32        = bstr .size 32
u256          = uint / biguint     ; uint256: plain uint up to 64-bit, CBOR tag-2 bignum beyond

; ---------- enums ----------
type-family          = 1 / 2 / 3 / 4 / 5 / 6 / 7 / 8  ; UINT INT UFIXED FIXED ADDRESS BOOL BYTES STRING
container-path       = 0 / 1 / 2 / 3                  ; FROM TO VALUE CHAIN_ID
path-leaf-type       = 1 / 2 / 3 / 4                  ; ARRAY TUPLE STATIC DYNAMIC
datetime-type        = 0 / 1                          ; timestamp blockheight
group-iteration-type = 0 / 1                          ; bundled sequential
trusted-name-value-t = 0 / 1                          ; standard interoperable (EIP-7930)
trusted-name-type    = 1 / 2 / 3 / 4 / 5 / 6          ; eoa sc collection token wallet context-address
vis-mode             = 1 / 2 / 3                      ; MUST_BE / IF_NOT_IN / OPTIONAL
delegation-type      = 0 / 1 / 2                      ; proxy issued-from-factory delegator
sig-algorithm        = 1 / 2 / 3 / 4                  ; ECDSA-secp256k1-SHA256 Ed25519 Ed25519-CoSi-Merkle embedded-Merkle-root

; ---------- signature envelope ----------
signature-envelope = [
  algorithm: sig-algorithm,
  key-id: bstr / uint,
  issued-at: uint / null,           ; unix timestamp
  signature: bstr,
  merkle-proof: [* hash32],         ; algorithms 3 and 4, empty otherwise
]
``` 

## Signed structures

Every signed structure is a CBOR array whose last element is a `signature-envelope`.

The message to sign is the deterministic CBOR encoding of the same array where the envelope is truncated to its first three elements `[algorithm, key-id, issued-at]`.

Absent optional elements of positional arrays are encoded as `null`; arrays always have all their elements.

## transaction-info CDDL

`transaction-info` describes an ERC-7730 descriptor

```
transaction-info = [
  version: 1,
  chain-id: uint,                   ; $.context.contract.deployments.[<deployment id>].chainId
  contract: evm-address,                ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,               ; $.display.formats.<format id>
  operation-type: tstr,             ; $.display.formats.<format id>.intent
  creator-name:       tstr / null,  ; $.metadata.owner
  creator-legal-name: tstr / null,  ; $.metadata.info.legalName (v1 only)
  creator-url:        tstr / null,  ; $.metadata.info.url
  contract-name:      tstr / null,  ; $.metadata.contractName
  deploy-date:        uint / null,  ; $.metadata.info.deploymentDate
  fields: [+ field] / fields-hash,  ; inline fields, or hash of streamed fields
  extensions: descriptor-ext / null,
  signature: signature-envelope,
]

fields-hash = hash32                ; SHA3-256 over the concatenated CBOR encodings of the fields

descriptor-ext = {
  ? 1 => tstr,                      ; interpolated-intent : $.display.formats.<format id>.interpolatedIntent
  ? 2 => [* abi-type],              ; abi : parameter types of the format id
}

abi-type = abi-leaf / abi-tuple / abi-array
abi-leaf  = [0, type-family, type-size: uint / null]  ; null = dynamic (bytes / string)
abi-tuple = [1, [+ abi-type]]
abi-array = [2, abi-type, length: uint / null]         ; null = dynamic array

; ---------- FIELD ----------
field = [
  label: tstr,                      ; $.display.formats.<format id>.fields.[<field id>].label
  param,
  visible: visibility / null,       ; null = ALWAYS (default)
  separator: tstr / null,           ; $.display.formats.<format id>.fields.[<field id>].separator
  encryption: encryption / null,    ; $.display.formats.<format id>.fields.[<field id>].encryption
]

visibility = [
  mode: vis-mode,                   ; $.display.formats.<format id>.fields.[<field id>].visible
  constraints: [* bstr],            ; OR semantics, 1 or more for MUST_BE / IF_NOT_IN, empty for OPTIONAL
]

encryption = [
  scheme: tstr,
  plaintext-type: abi-type / null,
  fallback-label: tstr / null,
]

; ---------- PARAM_* (discriminated by leading int = ParamType) ----------
param = param-raw / param-amount / param-token-amount / param-nft
      / param-datetime / param-duration / param-unit / param-enum
      / param-trusted-name / param-calldata / param-token
      / param-network / param-group

param-raw          = [0, value]
param-amount       = [1, value]
param-token-amount = [2, value,
                         token: value / null,          ; .params.tokenPath / .params.token
                         native-currency: [* evm-address], ; .params.nativeCurrencyAddress
                         threshold: u256 / null,       ; .params.threshold
                         above-threshold-msg: tstr / null, ; .params.message
                         chain-id: value / null]       ; .params.chainIdPath / .params.chainId
param-nft          = [3, value, collection: value]     ; .params.collectionPath / .params.collection
param-datetime     = [4, value, datetime-type]         ; .params.encoding
param-duration     = [5, value]
param-unit         = [6, value, base: tstr,
                         decimals: uint / null,        ; default 0
                         prefix: bool / null]          ; default false
param-enum         = [7, value, enum: enum-id / [+ enum-entry]]
param-trusted-name = [8, value,
                         types:   [* trusted-name-type], ; empty = any
                         sources: [* uint],              ; empty = any
                         sender-address: [* evm-address],
                         value-type: trusted-name-value-t / null] ; default STANDARD
param-calldata     = [9, value,
                         callee:   value,
                         chain-id: value / null,
                         selector: value / null,
                         amount:   value / null,
                         spender:  value / null]
param-token        = [10, token-address: value, native-currency: [* evm-address],
                          chain-id: value / null]
param-network      = [11, value]
param-group        = [12, iteration: group-iteration-type / null, ; default BUNDLED
                          fields: [+ field],
                          label: tstr / null]

enum-id    = uint                   ; index of $.metadata.enums.<enum id>, resolved with enum-value
enum-entry = [key: uint, name: tstr]

; ---------- VALUE ----------
value = [
  type-family,
  type-size: uint / null,          ; size in bytes
  source,                          
]

source = src-data-path / src-container / src-constant / src-map-ref
src-data-path = [0, [+ path-element]]
src-container = [1, container-path]
src-constant  = [2, bstr .size (0..32)]
src-map-ref   = [3, map-id: uint, key: value]   ; MAP_REF (id + key VALUE)

; ---------- DATA_PATH elements (ordered) ----------
path-element = pe-tuple / pe-array / pe-ref / pe-leaf / pe-slice
pe-tuple = [0, uint]                        ; move N slots
pe-array = [1, array-element / null]        ; null = iterate whole array
pe-ref   = [2]                              ; read slot, apply as offset
pe-leaf  = [3, path-leaf-type]
pe-slice = [4, slice-element]

array-element = [weight: uint, start: int / null, end: int / null]
slice-element = [start: int / null, end: int / null]
```

## enum-value CDDL

`enum-value` describes an entry in an ERC-7730 enum

```
enum-value = [
  version: 1,
  chain-id: uint, ; $.context.contract.deployments.[<deployment id>].chainId
  contract: evm-address, ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,
  enum-id: uint,
  entry-value: uint, ; $.metadata.enums.<enum id>.<enum entry>.value
  name: tstr, ; $.metadata.enums.<enum id>.<enum entry>.name
  signature: signature-envelope,
]
```

## map-entry CDDL

`map-entry` describes an entry in an ERC-7730 map

```
map-entry = [
  version: 1,
  chain-id: uint, ; $.context.contract.deployments.[<deployment id>].chainId
  contract: evm-address, ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,
  map-id: uint,
  key: bstr, ; key of $.metadata.maps.<map id>.values
  map-value: bstr, ; $.metadata.maps.<map id>.values.<key>
  signature: signature-envelope,
]
```

## trusted-name CDDL

`trusted-name` provides additional information for the signer to resolve an ERC-7730 trusted name

```
trusted-name = [
  version: 1,
  type: trusted-name-type,
  source: uint,
  chain-id: uint,
  addr: evm-address,
  name: tstr,
  challenge: uint / null,
  signature: signature-envelope,
]
```

## token-information CDDL

`token-information` provides additional information for the signer to display a token ticker and amount

```
token-information = [
  version: 1,
  chain-id: uint,
  contract: evm-address,
  ticker: tstr,
  decimals: uint,
  name: tstr / null,
  signature: signature-envelope,
]
```

## nft-collection-information CDDL

`nft-collection-information` provides additional information for the signer to display an operation involving a NFT

```
nft-collection-information = [
  version: 1,
  chain-id: uint,
  contract: evm-address,
  collection-name: tstr,
  signature: signature-envelope,
]
```

## network-information CDDL

`network-information` provides the name and native currency of a chain

```
network-information = [
  version: 1,
  chain-id: uint,
  name: tstr,
  ticker: tstr,
  slip44: uint / null,
  icon-hash: hash32 / null,
  signature: signature-envelope,
]
```

## proxy-information CDDL

`proxy-information` lets the signer match descriptors of a proxy implementation

```
proxy-information = [
  version: 1,
  chain-id: uint,
  proxy: evm-address,
  sel: func-selector / null,
  implementation: evm-address,
  delegation: delegation-type,
  signature: signature-envelope,
]
```

## modified eth-sign-request CDDL

`eth-sign-request` from ERC-4527 is modified as follows, following the `origin` field

```
; Metadata for the signing request for Ethereum.
; 
sign-data-type = {
    type: int .default 1 ; transaction data, the unsigned data type
}

eth-transaction-data = 1; legacy transaction rlp encoding of unsigned transaction data
eth-typed-data = 2; EIP-712 typed signing data
eth-raw-bytes=3;   for signing message usage, like EIP-191 personal_sign data
eth-typed-transaction=4; EIP-2718 typed transaction of unsigned transaction data

; Metadata for the signing request for Ethereum.
; request-id: the identifier for this signing request.
; sign-data: the unsigned data
; data-type: see sign-data-type definition
; chain-id: chain id definition see https://github.com/ethereum-lists/chains for detail
; derivation-path: the key path of the private key to sign the data
; address: Ethereum address of the signing type for verification purposes which is optional

eth-sign-request = (
    sign-data => sign-data-bytes, ; sign-data is the data to be signed by offline signer, currently it can be unsigned transaction or typed data
    data-type => #6.401(sign-data-type),
    chain-id => int .default 1,
    derivation-path => #6.304(crypto-keypath), ;the key path for signing this request
    ? request-id => uuid, ; the uuid for this signing request
    ? address => eth-address-bytes,            ;verification purpose for the address of the signing key
    ? origin => text  ;the origin of this sign request, like wallet name    
    ? tokens => [+ token-information] ;token-information structures for clear signing
    ? nft-collections => [+ nft-collection-information] ;nft-collection-information structures for clear signing
    ? trusted-names => [+ trusted-name] ;trusted-name structures for clear signing
    ? enum-values => [+ enum-value] ; enums for clear signing
    ? map-entries => [+ map-entry] ; maps for clear signing
    ? descriptors => [+ transaction-info] ; descriptors for clear signing
    ? networks => [+ network-information] ; networks for clear signing
    ? proxies => [+ proxy-information] ; proxies for clear signing
    ? streamed-fields => [+ field] ; streamed fields for descriptors using fields-hash, in order
)
request-id = 1
sign-data = 2
data-type = 3
chain-id = 4 ;it will be the chain id of ethereum related blockchain
derivation-path = 5
address = 6
origin = 7
tokens = 8
nft-collections = 9
trusted-names = 10
enum-values = 11
map-entries = 12
descriptors = 13
networks = 14
proxies = 15
streamed-fields = 16
eth-address-bytes = bytes .size 20
sign-data-bytes = bytes ; for unsigned transactions it will be the rlp encoding for unsigned transaction data and ERC 712 typed data it will be the bytes of json string.
```

`descriptors` entries are ordered as the calls are executed : the root call first, then nested calls in the order the calldata fields reference them. When `streamed-fields` is used, fields are listed in the same order as the descriptors using `fields-hash`.

## Changes from the previous draft

  * `version` is `1` for all structures
  * `signature` is a `signature-envelope` instead of a `bstr`
  * `transaction-info` : `fields` can be replaced by `fields-hash`, new `extensions` element (interpolated intent, ABI)
  * `field` : optional `encryption`
  * `visibility` : new `OPTIONAL` mode, constraints no longer limited to 5 in the encoding
  * `param-enum` : value moved to second position like the other params, inline entries allowed
  * `param-token-amount`, `param-token` : optional `chain-id`
  * `param-trusted-name` : `types` and `sources` can be empty
  * `param-group` : optional `label`
  * `trusted-name` : new `type` and `challenge`
  * `token-information` : new `ticker` and `name`
  * new `network-information`, `proxy-information`
  * `eth-sign-request` : the members added by this specification are renamed (`tokens`, `nft-collections`, `trusted-names`, `enum-values`, `map-entries`, `descriptors`) and new members `networks`, `proxies`, `streamed-fields` are added, so that key rules do not collide with the structure rules
  * the 20-byte address type is named `evm-address`, as `address` is an ERC-4527 key
  * signature algorithm `4` (Merkle root embedded in the signer, PQ1)

# Vendor bindings

## Ledger TLV binding

The data model is a superset of the Ledger generic parser; the mapping columns of the [Common data model](#common-data-model) give the TLV tags. Conversion notes :

  * descriptors use `fields-hash`; fields are sent with INS `28` and hashed on their TLV encoding. Consequently a Ledger signature covers the TLV encoding, not the CBOR one
  * inline enum entries are converted to `ENUM_VALUE` structures signed by the registry. Enum keys above 255 cannot be represented
  * `trusted-name`, `token-information`, `nft-collection-information`, `network-information` and `proxy-information` map to the existing Ledger structures; tokens and NFT collections use the legacy binary formats
  * the signature envelope maps to the `SIGNATURE` tag (algorithm `1`); the key is selected by the PKI key usage of the structure. `issued-at` has no equivalent

Suggested extensions (not implemented by Ledger) :

| Structure | Suggested tag | Content |
|-----------|---------------|---------|
| TRANSACTION_INFO | `0x0B` | INTERPOLATED_INTENT (string) |
| FIELD | `0x06` | SEPARATOR (string) |
| FIELD | VISIBLE `3` | OPTIONAL |
| PARAM_TOKEN_AMOUNT | `0x06` | CHAIN_ID (VALUE) |
| PARAM_TOKEN | `0x03` | CHAIN_ID (VALUE) |
| PARAM_TRUSTED_NAME | `0x05` | VALUE_TYPE (uint8) |
| PARAM_TYPE | `0x0D` | GROUP (`0x0C` is used internally) |
| VALUE | `0x06` | MAP_REF |

## Trezor Protobuf binding

The Trezor binding covers a subset of the data model. Conversion notes :

  * descriptors use inline `fields`; `abi` is required (it becomes `parameter_definitions`)
  * data paths must be converted back to index paths using `abi`. This is only possible for paths produced by the [conversion](#converting-erc-7730-paths) algorithm, with no wildcard in the middle of the path and a slice only at the end. Alternatively Trezor can implement the slot program evaluator, which is independent from its ABI decoder
  * container paths are renumbered (FROM `0`→`1`, TO `1`→`3`, VALUE `2`→`2`); CHAIN_ID has no equivalent
  * constants are converted to `const_value` strings (checksummed address for ADDRESS, decimal for UINT) or `const_token_address`
  * enums are inlined into `enum_values` (keys must fit in 32 bits)
  * token-amount `token` constants use `const_token_address`, calldata `selector` must be a constant
  * `creator-name` maps to `provider_name`; other metadata is dropped
  * the signature envelope maps to the `trzd` trailer (algorithm `3`, `key-id` = signature mask, `merkle-proof`); `issued-at` maps to the blob data version
  * descriptors using a param, a visibility rule or a container path Trezor does not support cannot be converted : the registry does not publish them and the device blind signs

Suggested extensions (not implemented by Trezor) :

| Message | Suggested field | Content |
|---------|-----------------|---------|
| `EthereumERC7730ContainerPath` | `CHAIN_ID = 4` | `@.chainId` |
| `EthereumERC7730FieldFormatterType` | `8` NFT, `9` DATETIME_BLOCKHEIGHT, `10` DURATION, `11` TOKEN, `12` NETWORK | missing formatters |
| `EthereumERC7730FieldInfo` | `15` visibility mode, `16` constraints, `17` sender addresses, `18` chain id path, `19` calldata amount / spender paths | missing parameters |
| `EthereumDisplayFormatInfo` | `8` legal name, `9` URL, `10` contract name, `11` deploy date, `12` interpolated intent | missing metadata |

## PQ1 IR binding

PQ1 already follows the data model closely at the semantic level (slot-like paths, no ABI decoder, inline enums, inline fields). Conversion notes :

  * one IR groups the `transaction-info` descriptors of a `(chain id, contract)`; the format entries carry `selector`, `intent` and the fields
  * data paths map to PQ1 opcodes : `tuple(n)` → FieldIdx `n`, `ref` → FollowOffset, `array` over the whole array → ArrayAll, leaf types → `terminal_kind` + `integer_width`. Array indexes and slices only map inside token paths
  * container paths are renumbered to keccak prefixes (FROM `0x45A9`, TO `0x1B56`, VALUE `0x81AF`, CHAIN_ID `0x8ED9`)
  * constants become typed parameters (`0x31` token, `0x32` threshold, `0x40` constant text, `0x44` NFT collection)
  * trusted-name types and sources are bitsets; token and trusted-name structures map to the PQ1 ERC-20 and names bundles (without type, source or challenge)
  * the signature envelope maps to algorithm `4` : the bundle `leaf_index` and proof. `issued-at` has no equivalent
  * `creator-legal-name`, `creator-url` and `deploy-date` are dropped; owner and contract name are cut to 15 characters

Suggested extensions (not implemented by PQ1) :

| Structure | Suggested change | Content |
|-----------|------------------|---------|
| visibility (`0x3F`) | value list | constraints for `ifNotIn` / `mustMatch` |
| parameters | new tags `0x4E`-`0x50` | calldata amount / spender / chain id paths |
| parameters | new tag | token-amount / token chain id |
| auxiliary data | signed or Merkle-proven NFT collection structure | `nftName` collection names |
| auxiliary data | per-structure SPHINCS+ / SLH-DSA signature (new algorithm id) | update descriptors without a firmware update while staying post-quantum |

# Wallet integration

## Signer communication

Animated QR codes are used to communicate with airgapped signers as defined in ERC-4527

For connected signers (USB, BLE, NFC) the `eth-signed-request` structure is passed to a signer vendor library in charge of formatting it to be transmitted to the signer, and return an `eth-signature` structure as defined in ERC-4527

The vendor library converts the request to the vendor transport :

  * Ledger : SIGN (store) APDU, then for each call TRANSACTION_INFO, auxiliary structures and FIELD APDUs, then SIGN (start flow)
  * Trezor : `EthereumSignTx` with the root descriptor attached, then answers to `EthereumDefinitionRequest` for tokens and nested descriptors
  * PQ1 : the IR bundle (and token / name bundles) as trailers of the UserOperation or off-chain sign command

## Signed structures interoperability

The Wire Format version of the ERC-7730 descriptors (`transaction-info`), maps (`map-entry`) and enums (`enum-value`) are signed, and can be automatically converted from the JSON descriptor format.

The list of trusted tokens (`token-information`), NFTs (`nft-collection-information`) and networks (`network-information`) are signed, and can be obtained from different sources (such as [ethereum-lists](https://github.com/ethereum-lists))

The list of trusted names (`trusted-name`) is signed, and vendor proprietary as defined in ERC-7730 specification. It can also be dynamically generated, for example when mapping an ENS, which wouldn't be suitable for interoperability without connecting to the vendor infrastructure.

This creates issues similar to the signing of ERC-7730 descriptors (but with more structures)

It's recommended for hardware signers to : 
   * Provide their own root of trust and signed dataset in a static way (such as IPFS) to be consumed by wallets integrating the signer without involving the signer infrastructure
   * Let the user import a new root of trust on the device 

It's recommended for wallets to :
   * Cache the dataset from hardware signers, and verify the freshness of this dataset compared to the ERC-7730 descriptors
   * Allow the user to provide a custom dataset

# TODO 

  * add conversion details to the documentation (map / enum ids)
  * EIP-712 handling - use a new path-element to point to a parameter, assuming that the signer handles JSON parsing (if not, introduce a new signing mechanism similar to Ledger struct definition / struct implementation) 
  * link to a modified version of Ledger converter to produce the Wire Format version of ERC-7730 descriptors
  * link to a default embedded parser
  * share on eth-magicians for comments
