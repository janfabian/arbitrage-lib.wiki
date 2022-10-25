[@janfabian/arbitrage-lib](../README.md) / [Exports](../modules.md) / [types](types.md) / cosm

# Namespace: cosm

[types](types.md).cosm

## Table of contents

### Type Aliases

- [Asset](types.cosm.md#asset)
- [AssetInfo](types.cosm.md#assetinfo)
- [AssetInfoNative](types.cosm.md#assetinfonative)
- [AssetInfoRaw](types.cosm.md#assetinforaw)
- [AssetInfoToken](types.cosm.md#assetinfotoken)
- [AssetRaw](types.cosm.md#assetraw)
- [DEX](types.cosm.md#dex)
- [ExecuteMessage](types.cosm.md#executemessage)
- [ExecuteSwapOperation](types.cosm.md#executeswapoperation)
- [FlashLoanMessage](types.cosm.md#flashloanmessage)
- [NativeToken](types.cosm.md#nativetoken)
- [Pair](types.cosm.md#pair)
- [PairType](types.cosm.md#pairtype)
- [PairTypeRaw](types.cosm.md#pairtyperaw)
- [PairTypeStable](types.cosm.md#pairtypestable)
- [PairTypeXyk](types.cosm.md#pairtypexyk)
- [SimulateSwapResponse](types.cosm.md#simulateswapresponse)
- [SwapOperation](types.cosm.md#swapoperation)
- [SwapOperationRaw](types.cosm.md#swapoperationraw)
- [Token](types.cosm.md#token)
- [WasmMessage](types.cosm.md#wasmmessage)

## Type Aliases

### Asset

Ƭ **Asset**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `amount` | `string` |
| `assetInfo` | [`AssetInfo`](types.cosm.md#assetinfo) |

#### Defined in

[types/cosm.ts:67](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L67)

___

### AssetInfo

Ƭ **AssetInfo**: [`AssetInfoToken`](types.cosm.md#assetinfotoken) \| [`AssetInfoNative`](types.cosm.md#assetinfonative)

#### Defined in

[types/cosm.ts:78](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L78)

___

### AssetInfoNative

Ƭ **AssetInfoNative**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `kind` | ``"native"`` |
| `native_token` | [`NativeToken`](types.cosm.md#nativetoken) |

#### Defined in

[types/cosm.ts:85](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L85)

___

### AssetInfoRaw

Ƭ **AssetInfoRaw**: `Omit`<[`AssetInfo`](types.cosm.md#assetinfo), ``"kind"``\>

#### Defined in

[types/cosm.ts:77](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L77)

___

### AssetInfoToken

Ƭ **AssetInfoToken**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `kind` | ``"token"`` |
| `token` | [`Token`](types.cosm.md#token) |

#### Defined in

[types/cosm.ts:80](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L80)

___

### AssetRaw

Ƭ **AssetRaw**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `amount` | `string` |
| `info` | [`AssetInfoRaw`](types.cosm.md#assetinforaw) |

#### Defined in

[types/cosm.ts:72](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L72)

___

### DEX

Ƭ **DEX**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `factory` | `string` |
| `id` | `string` |
| `label?` | `string` |
| `router` | `string` |
| `swapName` | `string` |

#### Defined in

[types/cosm.ts:98](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L98)

___

### ExecuteMessage

Ƭ **ExecuteMessage**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `execute` | { `contract_addr`: `string` ; `funds`: { `amount`: `string` ; `denom`: `string`  }[] ; `msg`: `string`  } |
| `execute.contract_addr` | `string` |
| `execute.funds` | { `amount`: `string` ; `denom`: `string`  }[] |
| `execute.msg` | `string` |

#### Defined in

[types/cosm.ts:23](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L23)

___

### ExecuteSwapOperation

Ƭ **ExecuteSwapOperation**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `execute_swap_operations` | { `max_spread`: `undefined` \| `string` ; `minimum_receive`: `undefined` \| `string` ; `operations`: [`SwapOperationRaw`](types.cosm.md#swapoperationraw)[] ; `to`: `undefined` \| `string`  } |
| `execute_swap_operations.max_spread` | `undefined` \| `string` |
| `execute_swap_operations.minimum_receive` | `undefined` \| `string` |
| `execute_swap_operations.operations` | [`SwapOperationRaw`](types.cosm.md#swapoperationraw)[] |
| `execute_swap_operations.to` | `undefined` \| `string` |

#### Defined in

[types/cosm.ts:10](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L10)

___

### FlashLoanMessage

Ƭ **FlashLoanMessage**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `flash_loan` | { `assets`: [`AssetRaw`](types.cosm.md#assetraw)[] ; `msgs`: [`WasmMessage`](types.cosm.md#wasmmessage)[]  } |
| `flash_loan.assets` | [`AssetRaw`](types.cosm.md#assetraw)[] |
| `flash_loan.msgs` | [`WasmMessage`](types.cosm.md#wasmmessage)[] |

#### Defined in

[types/cosm.ts:34](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L34)

___

### NativeToken

Ƭ **NativeToken**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `denom` | `string` |

#### Defined in

[types/cosm.ts:94](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L94)

___

### Pair

Ƭ **Pair**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `asset_infos` | [`AssetInfoRaw`](types.cosm.md#assetinforaw)[] |
| `contract_addr` | `string` |
| `liquidity_token` | `string` |
| `pair_type` | [`PairTypeRaw`](types.cosm.md#pairtyperaw) |

#### Defined in

[types/cosm.ts:3](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L3)

___

### PairType

Ƭ **PairType**: [`PairTypeXyk`](types.cosm.md#pairtypexyk) \| [`PairTypeStable`](types.cosm.md#pairtypestable)

#### Defined in

[types/cosm.ts:55](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L55)

___

### PairTypeRaw

Ƭ **PairTypeRaw**: `Omit`<[`PairType`](types.cosm.md#pairtype), ``"kind"``\>

#### Defined in

[types/cosm.ts:54](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L54)

___

### PairTypeStable

Ƭ **PairTypeStable**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `kind` | ``"stable"`` |
| `stable` | `Record`<`string`, `unknown`\> |

#### Defined in

[types/cosm.ts:62](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L62)

___

### PairTypeXyk

Ƭ **PairTypeXyk**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `kind` | ``"xyk"`` |
| `xyk` | `Record`<`string`, `unknown`\> |

#### Defined in

[types/cosm.ts:57](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L57)

___

### SimulateSwapResponse

Ƭ **SimulateSwapResponse**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `amount` | `string` |

#### Defined in

[types/cosm.ts:19](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L19)

___

### SwapOperation

Ƭ **SwapOperation**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ask` | [`GraphAssetNode`](types.graph.md#graphassetnode) |
| `offer` | [`GraphAssetNode`](types.graph.md#graphassetnode) |
| `to?` | [`DEX`](types.cosm.md#dex)[``"router"``] |

#### Defined in

[types/cosm.ts:48](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L48)

___

### SwapOperationRaw

Ƭ **SwapOperationRaw**: `Object`

#### Index signature

▪ [k: `string`]: { `ask_asset_info`: [`AssetInfoRaw`](types.cosm.md#assetinforaw) ; `offer_asset_info`: [`AssetInfoRaw`](types.cosm.md#assetinforaw)  }

#### Defined in

[types/cosm.ts:41](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L41)

___

### Token

Ƭ **Token**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `contract_addr` | `string` |

#### Defined in

[types/cosm.ts:90](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L90)

___

### WasmMessage

Ƭ **WasmMessage**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `wasm` | [`ExecuteMessage`](types.cosm.md#executemessage) |

#### Defined in

[types/cosm.ts:30](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/cosm.ts#L30)
