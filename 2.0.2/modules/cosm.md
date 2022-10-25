[@janfabian/arbitrage-lib](../README.md) / [Exports](../modules.md) / cosm

# Namespace: cosm

## Table of contents

### Functions

- [getExecuteSwapMsg](cosm.md#getexecuteswapmsg)
- [simulateSwap](cosm.md#simulateswap)
- [swapOpsFromPath](cosm.md#swapopsfrompath)
- [toBinary](cosm.md#tobinary)
- [toKindAssetInto](cosm.md#tokindassetinto)
- [toKindPairType](cosm.md#tokindpairtype)
- [toRaw](cosm.md#toraw)
- [toSwapOpsRaw](cosm.md#toswapopsraw)

## Functions

### getExecuteSwapMsg

▸ **getExecuteSwapMsg**(`flashLoanAddr`, `flashLoanAsset`, `sender`, `minimumReceives`, `swapOps`, `max_spread?`): `EncodeObject`[]

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `flashLoanAddr` | `string` | `undefined` |
| `flashLoanAsset` | [`Asset`](types.cosm.md#asset) | `undefined` |
| `sender` | `string` | `undefined` |
| `minimumReceives` | `string`[] | `undefined` |
| `swapOps` | [`SwapOperation`](types.cosm.md#swapoperation)[] | `undefined` |
| `max_spread` | `string` | `'0.005'` |

#### Returns

`EncodeObject`[]

#### Defined in

[cosm/cosm.ts:171](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L171)

___

### simulateSwap

▸ **simulateSwap**(`amount`, `swapOps`, `client`): `Promise`<[`string`, `string`[]]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `amount` | `string` |
| `swapOps` | [`SwapOperation`](types.cosm.md#swapoperation)[] |
| `client` | `SigningCosmWasmClient` |

#### Returns

`Promise`<[`string`, `string`[]]\>

#### Defined in

[cosm/cosm.ts:144](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L144)

___

### swapOpsFromPath

▸ **swapOpsFromPath**(`path`, `assetMap`): [`SwapOperation`](types.cosm.md#swapoperation)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string`[] |
| `assetMap` | [`GraphAssetNodeMap`](types.graph.md#graphassetnodemap) |

#### Returns

[`SwapOperation`](types.cosm.md#swapoperation)[]

#### Defined in

[cosm/cosm.ts:67](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L67)

___

### toBinary

▸ **toBinary**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | `any` |

#### Returns

`string`

#### Defined in

[cosm/cosm.ts:114](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L114)

___

### toKindAssetInto

▸ **toKindAssetInto**(`assetInfo`): `undefined` \| [`AssetInfoToken`](types.cosm.md#assetinfotoken) \| [`AssetInfoNative`](types.cosm.md#assetinfonative)

#### Parameters

| Name | Type |
| :------ | :------ |
| `assetInfo` | `any` |

#### Returns

`undefined` \| [`AssetInfoToken`](types.cosm.md#assetinfotoken) \| [`AssetInfoNative`](types.cosm.md#assetinfonative)

#### Defined in

[cosm/cosm.ts:51](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L51)

___

### toKindPairType

▸ **toKindPairType**(`pairTypeRaw`): `undefined` \| [`PairTypeXyk`](types.cosm.md#pairtypexyk) \| [`PairTypeStable`](types.cosm.md#pairtypestable)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pairTypeRaw` | `any` |

#### Returns

`undefined` \| [`PairTypeXyk`](types.cosm.md#pairtypexyk) \| [`PairTypeStable`](types.cosm.md#pairtypestable)

#### Defined in

[cosm/cosm.ts:35](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L35)

___

### toRaw

▸ **toRaw**<`K`\>(`obj`): `K`

Helper function, exports custom typed object to raw object by deleting `kind` attr

#### Type parameters

| Name |
| :------ |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `any` |

#### Returns

`K`

#### Defined in

[cosm/cosm.ts:28](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L28)

___

### toSwapOpsRaw

▸ **toSwapOpsRaw**(`swapOps`): [[`SwapOperationRaw`](types.cosm.md#swapoperationraw)[][], `string`[], (`string` \| `undefined`)[]]

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapOps` | [`SwapOperation`](types.cosm.md#swapoperation)[] |

#### Returns

[[`SwapOperationRaw`](types.cosm.md#swapoperationraw)[][], `string`[], (`string` \| `undefined`)[]]

#### Defined in

[cosm/cosm.ts:118](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/cosm/cosm.ts#L118)
