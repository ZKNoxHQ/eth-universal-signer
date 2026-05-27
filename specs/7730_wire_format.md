ERC-7730 : Wire Format
=======================
v 27.05.26-1

# About 

This specification describes a wire format for [ERC-7730](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7730.md) descriptors.

Hardware signers have limited memory and processing capabilities, might not support JSON paths, or calldata parsing according to the ABI - therefore a standard portable binary format can provide better interoperability between vendors.

New hardware signer vendors are encouraged to use the Wire Format "as is" to implement ERC-7730 on their device

Bitcoiners can loosely see this as [PSBT](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki) for Ethereum

# Description of the Wire Format

## Introduction

The Wire Format is written in Concise Data Definition Language [`CDDL`](https://datatracker.ietf.org/doc/html/rfc8610)

It extends [ERC-4527](https://github.com/ethereum/ERCs/blob/master/ERCS/erc-4527.md) `eth-sign-request` to provide ERC-7730 descriptors and the necessary additional information to handle it.

The encoding logic is derived from [Ledger Generic Parser](https://github.com/LedgerHQ/app-ethereum/blob/develop/doc/tlv_structs.md#transaction_info)

## common data CDDL

The following data is used by the different elements

```
; ---------- shared leaf types ----------
address       = bstr .size 20
func-selector = bstr .size 4
u256          = uint / biguint     ; uint256: plain uint up to 64-bit, CBOR tag-2 bignum beyond

; ---------- enums ----------
type-family          = 1 / 2 / 3 / 4 / 5 / 6 / 7 / 8  ; UINT INT UFIXED FIXED ADDRESS BOOL BYTES STRING
container-path       = 0 / 1 / 2 / 3                  ; FROM TO VALUE CHAIN_ID
path-leaf-type       = 1 / 2 / 3 / 4                  ; ARRAY TUPLE STATIC DYNAMIC
datetime-type        = 0 / 1                          ; timestamp blockheight
group-iteration-type = 0 / 1                          ; bundled sequential
trusted-name-value-t = 0 / 1                          ; standard interoperable (EIP-7930)
trusted-name-type    = 1 / 2 / 3 / 4 / 5 / 6          ; eoa sc collection token wallet context-address
vis-mode             = 1 / 2                          ; MUST_BE / IF_NOT_IN

``` 

## transaction-info CDDL

`transaction-info` describes an ERC-7730 descriptor

```
transaction-info = [
  version: 0,
  chain-id: uint,                   ; $.context.contract.deployments.[<deployment id>].chainId
  contract: address,                ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,               ; $.display.formats.<format id>
  operation-type: tstr,             ; $.display.formats.<selector>.intent
  creator-name:       tstr / null,  ; $.metadata.owner
  creator-legal-name: tstr / null,  ; $.metadata.info.legalName
  creator-url:        tstr / null,  ; $.metadata.info.url
  contract-name:      tstr / null,  ; $.metadata.info.$id
  deploy-date:        uint / null,  ; $.metadata.info.lastUpdate
  fields: [+ field],                ; list of fields
  signature: bstr,                  ; over all preceding elements
]

; ---------- FIELD ----------
field = [
  label: tstr,
  param,
  visible: visibility / null,       ; null = ALWAYS (default)
  separator: tstr / null,           ; $.display.formats.<format id>.fields.[<field id>].separator
]

visibility = [
  mode: vis-mode,                   ; $.display.formats.<format id>.fields.[<field id>].visible
  constraints: [1*5 bstr],          ; OR semantics, max 5
]

; ---------- PARAM_* (discriminated by leading int = ParamType) ----------
param = param-raw / param-amount / param-token-amount / param-nft
      / param-datetime / param-duration / param-unit / param-enum
      / param-trusted-name / param-calldata / param-token
      / param-network / param-group

param-raw          = [0, value]
param-amount       = [1, value]
param-token-amount = [2, value,
                         token: value / null, ; $.display.formats.<format id>.fields.[<field id>].params.tokenPath
                         native-currency: [* address],
                         threshold: u256 / null, 
                         above-threshold-msg: tstr / null]
param-nft          = [3, value, collection: value] ; .collectionPath
param-datetime     = [4, value, datetime-type] ; .encoding
param-duration     = [5, value] ;
param-unit         = [6, value, base: tstr,
                         decimals: uint / null,        ; default 0
                         prefix: bool / null]          ; default false
param-enum         = [7, enum-id: uint, value] 
param-trusted-name = [8, value,
                         types:   [+ trusted-name-type],
                         sources: [+ uint],
                         sender-address: [* address],
                         value-type: trusted-name-value-t / null] ; default STANDARD
param-calldata     = [9, value,
                         callee:   value,
                         chain-id: value / null,
                         selector: value / null,
                         amount:   value / null,
                         spender:  value / null]
param-token        = [10, token-address: value, native-currency: [* address]]
param-network      = [11, value]
param-group        = [12, iteration: group-iteration-type / null, ; default BUNDLED
                          fields: [+ field]]

; ---------- VALUE ----------
value = [
  type-family,
  type-size: uint / null,          ; size in bytes
  source,                          
]

source = src-data-path / src-container / src-constant / src-map-ref
src-data-path = [0, [+ path-element]]
src-container = [1, container-path]
src-constant  = [2, bstr]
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
  version: 0,
  chain-id: uint, ; $.context.contract.deployments.[<deployment id>].chainId
  contract: address, ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,
  enum-id: uint,
  entry-value: uint, ; $.metadata.enums.<enum id>.<enum entry>.value
  name: tstr, ; $.metadata.enums.<enum id>.<enum entry>.name
  signature: bstr,
]
```

## map-entry CDDL

`map-entry` describes an entry in an ERC-7730 map

```
map-entry = [
  version: 0,
  chain-id: uint, ; $.context.contract.deployments.[<deployment id>].chainId
  contract: address, ; $.context.contract.deployments.[<deployment id>].address
  sel: func-selector,
  map-id: uint,
  key: bstr, ; $.metadata.maps.<map id>.<key>
  map-value: bstr, ; $.metadata.maps.<map id>.<key>.value
  signature: bstr,
]
```

## trusted-name CDDL

`trusted-name` provides additional information for the signer to resolve an ERC-7730 trusted name

```
trusted-name = [
	version: 0,
	source: uint,
	chain-id: uint,       
	addr: address,
	name: tstr,
	signature: bstr,
]
```

## token-information CDDL

`token-information` provides additional information for the signer to display a token ticker and amount

```
token-information = [
	version: 0,
	chain-id: uint,       
	contract: address,
	decimals: uint,
	signature: bstr,	
]
```

## nft-collection-information CDDL

`nft-collection-information` provides additional information for the signer to display an operation involving a NFT

```
nft-collection-information = [
	version: 0,
	chain-id: uint,       
	contract: address,
	collection-name: tstr,
	signature: bstr,	
]
```

## modified eth-sign-request CDDL

`eth-sign-request` from ERC-4527 is modified as follows, following the `origin` field

```
; Metadata for the signing request for Ethereum.
; 
sign-data-type = {
    type: int .default 1 transaction data; the unsigned data type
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
    sign-data: sign-data-bytes, ; sign-data is the data to be signed by offline signer, currently it can be unsigned transaction or typed data
    data-type: #3.401(sign-data-type),
    chain-id: int .default 1,
    derivation-path: #5.304(crypto-keypath), ;the key path for signing this request
    ?request-id: uuid, ; the uuid for this signing request
    ?address: eth-address-bytes,            ;verification purpose for the address of the signing key
    ?origin: text  ;the origin of this sign request, like wallet name    
    ?token-information: [+ token-information] ;token-information structures for clear signing
    ?nft-collection-information: [+ nft-collection-information] ;nft-collection-information structures for clear signing
    ?trusted-name: [+ trusted-name] ;trusted-name structures for clear signing
    ?enum-value: [+ enum-value] ; enums for clear signing
    ?map-entry: [+ map-entry] ; maps for clear signing
    ?transaction-info: [+ transaction-info] ; descriptors for clear signing

)
request-id = 1
sign-data = 2
data-type = 3
chain-id = 4 ;it will be the chain id of ethereum related blockchain
derivation-path = 5
address = 6
origin = 7
token-information = 8
nft-collection-information = 9
trusted-name = 10
enum-value = 11
map-entry = 12
transaction-info = 13
eth-address-bytes = bytes .size 20
sign-data-bytes = bytes ; for unsigned transactions it will be the rlp encoding for unsigned transaction data and ERC 712 typed data it will be the bytes of json string.
```

# Wallet integration

## Signer communication

Animated QR codes are used to communicate with airgapped signers as defined in ERC-4527

For connected signers (USB, BLE, NFC) the `eth-signed-request` structure is passed to a signer vendor library in charge of formatting it to be transmitted to the signer, and return an `eth-signature` structure as defined in ERC-4527

## Signed structures interoperability

The Wire Format version of the ERC-7730 descriptors (`transaction-info`), maps (`map-entry`) and enums (`enum-value`) are signed, and can be automatically converted from the JSON descriptor format.

The list of trusted tokens (`token-information`) and NFTs (`nft-collection-information`) are signed, and can be obtained from different sources (such as [ethereum-lists](https://github.com/ethereum-lists))

The list of trusted names (`trusted-name`) is signed, and vendor proprietary as defined in ERC-7730 specification. It can also be dynamically generated, for example when mapping an ENS, which wouldn't be suitable for interoperability without connecting to the vendor infrastructure.

This creates issues similar to the signing of ERC-7730 descriptors (but with more structures)

It's recommended for hardware signers to : 
   * Provide their own root of trust and signed dataset in a static way (such as IPFS) to be consumed by wallets integrating the signer without involving the signer infrastructure
   * Let the user import a new root of trust on the device 

It's recommended for wallets to :
   * Cache the dataset from hardware signers, and verify the freshness of this dataset compared to the ERC-7730 descriptors
   * Allow the user to provide a custom dataset

# TODO 

  * add conversion details to the documentation (path / map / enum)
  * trusted name type context-address is Ledger proprietary
  * see if an optional hash of fields is necessary in transaction-info for Ledger compatibility
  * EIP-712 handling - use a new path-element to point to a parameter, assuming that the signer handles JSON parsing (if not, introduce a new signing mechanism similar to Ledger struct definition / struct implementation) 
  * link to a modified version of Ledger converter to produce the Wire Format version of ERC-7730 descriptors
  * link to a default embedded parser
  * share on eth-magicians for comments
