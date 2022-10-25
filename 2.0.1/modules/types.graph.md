[@janfabian/arbitrage-lib](../README.md) / [Exports](../modules.md) / [types](types.md) / graph

# Namespace: graph

[types](types.md).graph

## Table of contents

### Type Aliases

- [Graph](types.graph.md#graph)
- [GraphAssetNode](types.graph.md#graphassetnode)
- [GraphAssetNodeId](types.graph.md#graphassetnodeid)
- [GraphAssetNodeMap](types.graph.md#graphassetnodemap)

## Type Aliases

### Graph

Ƭ **Graph**: `Map`<[`GraphAssetNodeId`](types.graph.md#graphassetnodeid), `Set`<[`GraphAssetNodeId`](types.graph.md#graphassetnodeid)\>\>

#### Defined in

[types/graph.ts:13](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/graph.ts#L13)

___

### GraphAssetNode

Ƭ **GraphAssetNode**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `assetInfo` | [`AssetInfo`](types.cosm.md#assetinfo) |
| `dex` | [`DEX`](types.cosm.md#dex) |

#### Defined in

[types/graph.ts:7](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/graph.ts#L7)

___

### GraphAssetNodeId

Ƭ **GraphAssetNodeId**: `string`

#### Defined in

[types/graph.ts:12](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/graph.ts#L12)

___

### GraphAssetNodeMap

Ƭ **GraphAssetNodeMap**: `Object`

#### Index signature

▪ [key: [`GraphAssetNodeId`](types.graph.md#graphassetnodeid)]: [`GraphAssetNode`](types.graph.md#graphassetnode)

#### Defined in

[types/graph.ts:3](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/types/graph.ts#L3)
