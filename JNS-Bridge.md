## Usage

JNS api for resolving names and addresses

## Installation

```bash
yarn install
```

### Endpoints

- `/get-address/:name` (GET): Converts a name into an address (forward resolution).
- `/get-name/:address` (GET): Converts an address back into a name (backward resolution).
- `/get-names` (POST): Batch request to get names from addresses.
- `/get-addresses` (POST): Batch request to get addresses from names.

- `/resolve/:identifier` (GET): Get text records from an identifier (can be name or address)
- `/resolves` (POST): Batch request to get text records from identifiers

### Configuration

Ensure you have the following environment variables set:

- `RPC_URL`: URL of the RPC endpoint.
- `EXPLORER_URL`: URL of the block explorer.
- `MULTICALL_ADDRESS`: Address of the Multicall contract.
- `MULTICALL_BLOCK`: Block number when the Multicall contract was created.
- `UNIVERSAL_RESOLVER_ADDRESS`: Address of the Universal Resolver contract.
- `UNIVERSAL_RESOLVER_BLOCK`: Block number when the Universal Resolver contract was created.
- `REGISTRY_ADDRESS`: Address of the ENS Registry contract.
- `REGISTRY_BLOCK`: Block number when the ENS Registry contract was created.

### Manual Resolution

#### Address to JNS Name

This can be achieved using the Universal contract.

**Method name:** `reverse`

**Input:** `reverseNode`

**Input type:** `bytes`

**Preparing input data:**

- The reverse node can be derived from the address by using this format: `${address.toLowerCase().substring(2)}.addr.reverse`
- Then, the result shall be encoded using the below format: `toHex(packetToBytes(reverseNode))`
- toHex (viem) and packetToBytes (dns-packet)

**Response example:**

```json
[
	{
		"name": "anish.jfin",
		"address": "0x791810586be89cf00c137a11ca8d03f3dd6384cd",  // the corresponding address
		"address": "0xad9da8192b750ad7eff975ec00bd94783fbc2c53",  // public resolver address
		"address": "0xad9da8192b750ad7eff975ec00bd94783fbc2c53"  // public resolver address
	}
]
```

#### Name to JNS Address

This can be done by utilizing the Universal contract.

**Method name:** `resolve`

**Input:** `name` and `data`

**Input type:** `bytes`

**Preparing input data:**

- The name will need to be processed using the following functions:

```javascript
const nameWithSizedLabels = name
	.split('.')
	.map(label => {
		const labelLength = toBytes(label).byteLength;
		if (labelLength > 255) {
			return encodeLabelhash(labelhash(label));
		}
		return label;
	})
	.join('.');
```

Where toBytes and labelhash can be imported from viem.
The encodeLabelhash is given below.

```javascript
export function encodeLabelhash(hash: string) {
	if (!hash.startsWith('0x'))
		throw new InvalidLabelhashError({
			labelhash: hash,
			details: 'Expected labelhash to start with 0x',
		});

	if (hash.length !== 66)
		throw new InvalidLabelhashError({
			labelhash: hash,
			details: 'Expected labelhash to have a length of 66',
		});

	return `[${hash.slice(2)}]`;
}
```

- Then, the result shall be encoded using the below format: `toHex(packetToBytes(nameWithSizedLabels))`
- toHex (viem) and packetToBytes (dns-packet)

- For the data input argument, the encode function from ensjs/getAddr is needed.
  It accepts a name, coin type, and format option. It chooses the appropriate encoding based on the coin type (default 60) and format preference. Then, it generates transaction data for address resolution, utilizing ENS resolver snippets. Finally, it returns the transaction request object with the address to send the transaction and the encoded function data.

**Response example:**

```json
[
	{
  "bytes": "0x000000000000000000000000791810586be89cf00c137a11ca8d03f3dd6384cd",
  "address": "0xad9da8192b750ad7eff975ec00bd94783fbc2c53"
	}
]
```