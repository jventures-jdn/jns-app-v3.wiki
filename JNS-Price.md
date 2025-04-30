The price of JNS can be retrieved either through the jns-bridge endpoint or by directly interacting with the admin contracts. Additionally, the price for registering a JNS name can be updated by calling the changeRentPrice method, which accepts an array of prices corresponding to different name lengths.

JNS Bridge
Endpoint: /get-rent-price
`https://jns-bridge-testnet.jfin.workers.dev/get-rent-prices` 
`https://jns-bridge.jfin.workers.dev/get-rent-prices`

JNS Admin Contract (testnet): 0xe3931c3d7f0bec38da27f47dff076ba4b534c182 

### 🧱 Mainnet Contracts
- **ENSRegistry**: `0x75b8e9cA8991A390720488d80AA6789D048485E5`
- **BaseRegistrarImplementation**: `0x84Beb45902A88dB6c9EB5fdaE69398EDc9aFA861`
- **ETHRegistrarController**: `0x5708c6b662c00d7666198D555CfFBf10b7C7d898`
- **NameWrapper**: `0xF67dEc1b1f85aA3ac77Db6215271305979f51613`
- **PublicResolver**: `0x0292DC69f99b90d97aDD773cC2A0c1b251D0e235`
- **ReverseRegistrar**: `0xFA89729a07eda608E8D828eE0f587A68b983F171`

### 🧾 Legacy ENS Contracts
- **LegacyENSRegistry**: `0xF2c345cbB4Df7a06d0260A57d7268D60A9EA9046`
- **LegacyETHRegistrarController**: `0xA04B2e58F136b02fB658D68d92dF2d2a21b0859b`

### 🛠 Utility Contracts
- **Multicall**: `0xcA11bde05977b3631167028862bE2a173976CA11`
- **UniversalResolver**: `0x606ccc2fd102035d3844eCFb44277D6625404499`
- **StaticBulkRenewal**: `0x0C9F777a70FEA1f8Bb914C8aBc2D5399E2E00113`

### 🔧 JNS-Specific Contracts
- **JNSAdminContract**: `0x59614e4eE21281769B7307Bf1B2C275E94F7f2f8`
- **NameManager**: `0x0E4b491aAcDFa3ed64e79Fa18f1513eEdE380aB6`
- **NameManagerDataStore**: `0x05A634E26509649F8a3EDeFE12d5426c39676b7B`