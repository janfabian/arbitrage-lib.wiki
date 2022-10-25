[@janfabian/arbitrage-lib](../README.md) / [Exports](../modules.md) / graph

# Namespace: graph

## Table of contents

### Functions

- [createGraph](graph.md#creategraph)
- [decodeGraphNodeId](graph.md#decodegraphnodeid)
- [encodeGraphEdge](graph.md#encodegraphedge)
- [encodeGraphNodeId](graph.md#encodegraphnodeid)
- [findPaths](graph.md#findpaths)
- [generateGraphNodeId](graph.md#generategraphnodeid)
- [getPathLength](graph.md#getpathlength)

## Functions

### createGraph

▸ **createGraph**(`pairs`): [`Graph`](types.graph.md#graph)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pairs` | [[`GraphAssetNode`](types.graph.md#graphassetnode), [`GraphAssetNode`](types.graph.md#graphassetnode)][] |

#### Returns

[`Graph`](types.graph.md#graph)

#### Defined in

[graph/graph.ts:23](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L23)

___

### decodeGraphNodeId

▸ **decodeGraphNodeId**(`graphNodeId`): `string`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `graphNodeId` | `string` |

#### Returns

`string`[]

#### Defined in

[graph/graph.ts:5](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L5)

___

### encodeGraphEdge

▸ **encodeGraphEdge**(`previous`, `current`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `previous` | `string` |
| `current` | `string` |

#### Returns

`string`

#### Defined in

[graph/graph.ts:74](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L74)

___

### encodeGraphNodeId

▸ **encodeGraphNodeId**(`dexId`, `denom`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dexId` | `string` |
| `denom` | `string` |

#### Returns

`string`

#### Defined in

[graph/graph.ts:15](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L15)

___

### findPaths

▸ **findPaths**(`graph`, `from`, `to`, `maxHops`, `whitelisted?`, `blacklisted?`): `Generator`<`string`[], `void`, `unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `graph` | [`Graph`](types.graph.md#graph) |
| `from` | `Set`<`string`\> |
| `to` | `Set`<`string`\> |
| `maxHops` | `number` |
| `whitelisted?` | `Set`<`string`\> |
| `blacklisted?` | `Set`<`string`\> |

#### Returns

`Generator`<`string`[], `void`, `unknown`\>

#### Defined in

[graph/graph.ts:96](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L96)

___

### generateGraphNodeId

▸ **generateGraphNodeId**(`node`): [`GraphAssetNodeId`](types.graph.md#graphassetnodeid)

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`GraphAssetNode`](types.graph.md#graphassetnode) |

#### Returns

[`GraphAssetNodeId`](types.graph.md#graphassetnodeid)

#### Defined in

[graph/graph.ts:19](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L19)

___

### getPathLength

▸ **getPathLength**(`path`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string`[] |

#### Returns

`number`

#### Defined in

[graph/graph.ts:81](https://github.com/janfabian/arbitrage-lib/blob/5638642/src/graph/graph.ts#L81)
