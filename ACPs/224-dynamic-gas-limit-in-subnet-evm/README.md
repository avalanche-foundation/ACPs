| ACP | 224 |
| :--- | :--- |
| **Title** | Introduce ACP-176-Based Dynamic Gas Limits and Gas Price Manager Precompile for EVM L1s |
| **Author(s)** | Ceyhun Onur ([@ceyonur](https://github.com/ceyonur)), Michael Kaplan ([@michaelkaplan13](https://github.com/michaelkaplan13)) |
| **Status** | Implementable ([Discussion](https://github.com/avalanche-foundation/ACPs/discussions/230)) |
| **Track** | Standards |

## Abstract

Proposes implementing [ACP-176](https://github.com/avalanche-foundation/ACPs/blob/aa3bea24431b2fdf1c79f35a3fd7cc57eeb33108/ACPs/176-dynamic-evm-gas-limit-and-price-discovery-updates/README.md) on EVM L1s, and replacing the optional `FeeManagerPrecompile` with a `GasPriceManagerPrecompile` at the same address. Chains can use the new precompile to configure fee parameters on-chain dynamically after activation, in the same way that they can use the `FeeManagerPrecompile` prior to ACP-176. Existing fee configurations are migrated automatically.

## Motivation

ACP-176 updated the EVM dynamic fee mechanism to more accurately achieve the target gas consumption on-chain. It also added a mechanism for the target gas consumption rate to be dynamically updated. Until now, ACP-176 was only added to the C-Chain, primarily because most L1s prefer to control their fees and gas targets through the `FeeManagerPrecompile` and `FeeConfig` in genesis chain configuration, and the existing `FeeManagerPrecompile` is not compatible with the ACP-176 fee mechanism.

[ACP-194](../194-continuous-execution/README.md) (Continuous Execution) depends on having a gas target and capacity mechanism aligned with ACP-176. Specifically, there must be a known gas capacity added per second, and maximum gas capacity. The existing windower fee mechanism employed by EVM L1s does not provide these properties because it does not have a fixed capacity rate, making it difficult to calculate worst-case bounds for gas prices. As such, adding ACP-176 to EVM L1s is a functional requirement for them to be able to use Continuous Execution in the future. Adding ACP-176 fee dynamics to EVM L1s also has the added benefit of aligning with the C-Chain such that only a single mechanism needs to be maintained on a go-forwards basis.

While both ACP-176 and ACP-194 will be required upgrades for L1s, this ACP aims to provide similar controls for chains with a new precompile. A new dynamic fee configuration and gas price manager precompile that maps well into the ACP-176 mechanism will replace the existing ones, optionally allowing admins to adjust fee parameters dynamically.

## Specification

### ACP-176 Parameters

This ACP uses the same parameters as in the [ACP-176 specification](https://github.com/avalanche-foundation/ACPs/blob/main/ACPs/176-dynamic-evm-gas-limit-and-price-discovery-updates/README.md#configuration-parameters), and allows their values to be configured on a chain-by-chain basis. The parameters and their current values used by the C-Chain are as follows:

| Parameter | Description | C-Chain Configuration |
| :--- | :--- | :--- |
| $T$ | target gas consumed per second | dynamic |
| $R$ | gas capacity added per second | 2*T |
| $C$ | maximum gas capacity | 20*T |
| $P$ | minimum target gas consumption per second | 1,000,000 |
| $D$ | target gas consumption rate update constant | 2^25 |
| $Q$ | target gas consumption rate update factor change limit | 2^15 |
| $M$ | minimum gas price | dynamic, at least 1 Wei (10^-18 AVAX) |
| $K$ | gas price update constant ($KMult * T$) | 87*T |

### Prior Fee Configuration Parameters

Prior to this ACP, the fee configuration and fee manager precompile of EVM L1s used the following parameters to control the fee mechanism:

**GasLimit**:
  Sets the max amount of gas consumed per block.

**TargetBlockRate**:
  Sets the target rate of block production in seconds used for fee adjustments. If the actual block rate is faster than this target, block gas cost will be increased, and vice versa.

**MinBaseFee**:
  The minimum base fee sets a lower bound on the EIP-1559 base fee of a block. Since the block's base fee sets the minimum gas price for any transaction included in that block, this effectively sets a minimum gas price for any transaction.

**TargetGas**:
  Specifies the targeted amount of gas (including block gas cost) to consume within a rolling 10s window. When the dynamic fee algorithm observes that network activity is above/below the `TargetGas`, it increases/decreases the base fee proportionally to how far above/below the target actual network activity is.

**BaseFeeChangeDenominator**:
  Divides the difference between actual and target utilization to determine how much to increase/decrease the base fee. A larger denominator indicates a slower changing, stickier base fee, while a lower denominator allows the base fee to adjust more quickly.

**MinBlockGasCost**:
  Sets the minimum amount of gas to charge for the production of a block.

**MaxBlockGasCost**:
  Sets the maximum amount of gas to charge for the production of a block.

**BlockGasCostStep**:
  Determines how much to increase/decrease the block gas cost depending on the amount of time elapsed since the previous block. If the block is produced at the target rate, the block gas cost will stay the same as the block gas cost for the parent block. If it is produced faster/slower, the block gas cost will be increased/decreased by the step value for each second faster/slower than the target block rate accordingly.
  Note: if the `BlockGasCostStep` is set to a very large number, it effectively requires block production to go no faster than the `TargetBlockRate`.
  Ex: if a block is produced two seconds faster than the target block rate, the block gas cost will increase by `2 * BlockGasCostStep`.

### ACP-176 Parameters on EVM L1s

ACP-176 will make `GasLimit` and `BaseFeeChangeDenominator` configurations obsolete.

`TargetBlockRate`, `MinBlockGasCost`, `MaxBlockGasCost`, and `BlockGasCostStep` will be also removed by [ACP-226](https://github.com/avalanche-foundation/ACPs/tree/ce51dfab/ACPs/226-dynamic-minimum-block-times).

`MinGasPrice` is equivalent to `M` in ACP-176 and will be used to set the minimum gas price for ACP-176. This is similar to `MinBaseFee` in the prior fee configuration, and roughly gives the same effect. Currently the default value is `25 * 10^-9 AVAX` (25 nAVAX / 25 Gwei). This default will be changed to the minimum possible denomination of the native EVM asset (1 Wei), which is aligned with the C-Chain.

`TargetGas` is equivalent to `T` (target gas consumed per second) in ACP-176 and will be used to set the target gas consumed per second for ACP-176. Unlike the prior `TargetGas`, it is a rate per second rather than per rolling 10s window.

The speed of the fee adjustment is not configurable. In ACP-176, the gas price update constant $K$ is defined as $K = KMult \cdot T$, where $T$ is the target gas per second and $KMult$ is a multiplier. EVM L1s use $KMult = 87$, as the C-Chain does, so the gas price doubles approximately every 60 seconds at sustained maximum capacity ($2T$ gas/second).

As a result parameters will be set as follows:

| Parameter | Description | Default Value | Is Configurable |
| :--- | :--- | :--- | :--- |
| $T$ | target gas consumed per second | 1,000,000 | :white_check_mark: |
| $R$ | gas capacity added per second | 2*T | :x:
| $C$ | maximum gas capacity | 20*T | :x:
| $P$ | minimum target gas consumption per second | 1,000,000 | :x:
| $T_{max}$ | maximum target gas consumption per second | 12,500,000 | :x:
| $D$ | target gas consumption rate update constant | 2^25 | :x:
| $M$ | minimum gas price | 1 Wei | :white_check_mark:
| $K$ | gas price update constant ($KMult \cdot T$) | 87*T | :x:

The gas capacity added per second (`R`) always being equal to `2*T` keeps it such that the gas price is capable of increase and decrease at the same rate. The value of `D` affects the granularity at which the target gas consumption rate can be updated, and matches the C-Chain. `Q` only limits validator votes on the gas target, so it does not apply to L1s.

1,000,000 gas/second should be a low enough minimum target gas consumption for any EVM L1. The maximum of 12,500,000 gas/second limits the maximum gas capacity to 250,000,000. This leaves room for simple transfers: nodes require a minimum gas limit per byte of transaction size, which increases with the maximum gas capacity. A typical 119 byte transfer with a 21,000 gas limit would be rejected above approximately 277,600,000.

#### Max Capacity Factor (C) Design Rationale

The maximum gas capacity (`C`) is intentionally not configurable for L1s. [ACP-194 (Continuous Execution)](../194-continuous-execution/README.md#block-size) defines it as $2 \cdot T \cdot \tau \cdot \lambda = 20 \cdot T$, where $\tau$ is the constant delay and $\lambda$ is the inverse of the minimum percentage of the gas limit charged. This ensures that the transaction queue can always be fully saturated, and there is little benefit to a higher value. Chains can still adjust `C` by changing `T`.

### No Validator Voting on Fee Parameters

Unlike on the C-Chain, validators do not vote on the gas target or minimum gas price. Both are set by the `GasPriceManagerPrecompile` or, if it is not enabled, by the chain's [initial configuration](#initial-gas-price-configuration). Validators continue to vote on the minimum block delay, as specified in [ACP-226](../226-dynamic-minimum-block-times/README.md).

### GasPriceManagerPrecompile

#### Address

The `GasPriceManagerPrecompile` replaces the `FeeManagerPrecompile` at `0x0200000000000000000000000000000000000003` when ACP-224 activates. Allowlist roles are stored under this address and cannot be enumerated, so moving the precompile would lose them.

After activation, calls to functions that only exist in the `FeeManagerPrecompile` interface MUST revert. If the precompile is disabled, all calls to its address MUST revert.

#### Solidity Interface

The `GasPriceManagerPrecompile` provides an on-chain interface for managing fee parameters dynamically. The `GasPriceConfig` struct contains all configuration parameters. All changes are made through a single `setGasPriceConfig` call, keeping the interface minimal and straightforward. This design ensures configurations are applied atomically and consistently.

The precompile offers similar controls as the prior `FeeManagerPrecompile`, implemented in Subnet-EVM [here](https://github.com/ava-labs/subnet-evm/tree/53f5305/precompile/contracts/feemanager). The solidity interface is as follows:

```solidity
//SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;
import "./IAllowList.sol";

/// @title Gas Price Manager Interface
/// @notice Interface for managing dynamic gas limit and gas price parameters
/// @dev Inherits from IAllowList for access control
interface IGasPriceManager is IAllowList {
    /// @notice Configuration parameters for the dynamic gas price mechanism
    struct GasPriceConfig {
        uint64 targetGas;     // Target gas consumption per second (T)
        bool   staticPricing; // When true, gas price is always minGasPrice
        uint64 minGasPrice;   // Minimum gas price in wei (M)
    }

    /// @notice Emitted when the gas price configuration is updated
    /// @param sender Address that triggered the update
    /// @param oldGasPriceConfig Previous configuration
    /// @param newGasPriceConfig New configuration
    event GasPriceConfigUpdated(
        address indexed sender,
        GasPriceConfig oldGasPriceConfig,
        GasPriceConfig newGasPriceConfig
    );

    /// @notice Set the gas price configuration
    /// @param config New gas price configuration parameters
    function setGasPriceConfig(GasPriceConfig calldata config) external;

    /// @notice Get the current gas price configuration
    /// @return config Current gas price configuration
    function getGasPriceConfig() external view returns (GasPriceConfig memory config);

    /// @notice Get the block number when the gas price config was last changed
    /// @return blockNumber Block number of last configuration change
    function getGasPriceConfigLastChangedAt() external view returns (uint256 blockNumber);
}
```

For chains with the precompile activated, `setGasPriceConfig` can be used to dynamically change all fee configuration parameters, including `staticPricing`. Importantly, any updates made via calls to `setGasPriceConfig` in a transaction will take effect only as of _settlement_ of the transaction, not as of _acceptance_ or _execution_ (for transaction life cycles/status, refer to ACP-194 [here](../194-continuous-execution/README.md#description)). This ensures that all nodes apply the same worst-case bounds validation on transactions being accepted into the queue, since the worst-case bounds are affected by changes to the fee configuration.

#### GasPriceConfig Fields

The `GasPriceConfig` struct fields are shared by both `setGasPriceConfig` and `initialGasPriceConfig`:

- `targetGas` (uint64): Target gas consumption per second ($T$). Must be at least 1,000,000 ($P$) and at most 12,500,000 ($T_{max}$).
- `staticPricing` (bool): When `true`, the gas price is always `minGasPrice`, bypassing the ACP-176 dynamic fee mechanism entirely.
- `minGasPrice` (uint64): Minimum gas price in wei ($M$). Must be greater than `0`. When `staticPricing` is `true`, this is the fixed gas price.

#### Migration of Prior Fee Configurations

If the `FeeManagerPrecompile` is enabled when ACP-224 activates, its stored `FeeConfig` is converted to a `GasPriceConfig`. The `feeConfig` in the genesis chain configuration is converted in the same way, and applies while the precompile is not enabled.

| `GasPriceConfig` | Value |
| :--- | :--- |
| `targetGas` | `gasLimit / 20`, rounded down and clamped to between 1,000,000 and 12,500,000 |
| `staticPricing` | `true` if `gasLimit * ceil(10,000 / minBlockDelay)` does not exceed the prior `targetGas` |
| `minGasPrice` | `minBaseFee`, clamped to between 1 and $2^{64} - 1$ |

Under ACP-194, the block gas limit is always $20 \cdot T$. Dividing the old `gasLimit` by 20 therefore keeps a chain's block gas limit the same, as long as it is between 20,000,000 and 250,000,000. Chains below or above that range move to the nearest limit.

Throughput may still change. After activation, a chain can sustain at most $2 \cdot T$ gas/second, or a tenth of its block gas limit. Chains that previously ran faster than this can raise `targetGas` after activation.

Some chains set a `targetGas` that they cannot exceed in order to keep the base fee at `minBaseFee`. The prior `targetGas` applies to a 10s window, which contains at most `ceil(10,000 / minBlockDelay)` blocks, where `minBlockDelay` is the chain's [ACP-226](../226-dynamic-minimum-block-times/README.md) minimum block delay in milliseconds, as of the last block before activation. `targetBlockRate` is not used because it no longer limits block production. Enabling `staticPricing` for these chains preserves this behavior.

At activation, the gas price starts from the base fee of the last block before activation, or `minGasPrice` if that is higher. If `staticPricing` is `true`, it starts at `minGasPrice`.

#### Initial Gas Price Configuration

New fee configurations are only set through the `GasPriceManagerPrecompile`. If the precompile is not enabled, or is enabled without an `initialGasPriceConfig`, the converted genesis `feeConfig` is used. Chains that have ACP-224 active at genesis use default values aligned with the C-Chain instead.

Chains without the `FeeManagerPrecompile` can enable the `GasPriceManagerPrecompile` once ACP-224 activates, but not before. It can be enabled with an `initialGasPriceConfig` to set the initial fee parameters at the activation timestamp. This follows the established pattern for [initial precompile configurations](https://build.avax.network/docs/avalanche-l1s/evm-configuration/customize-avalanche-l1#initial-precompile-configurations). If no admin, manager, or enabled addresses are provided, the precompile becomes **read-only**: `getGasPriceConfig` and `getGasPriceConfigLastChangedAt` remain callable, but `setGasPriceConfig` reverts. In this case the precompile has to be disabled and re-enabled with the desired admin, manager, or enabled addresses to change the configuration.

When `initialGasPriceConfig` is present, `targetGas` and `minGasPrice` are **required**. This prevents silent misconfiguration from typos (e.g., a misspelled `"minGasprice"` would otherwise silently fall back to a default, potentially making the chain near-free to spam). `staticPricing` defaults to `false` when omitted.

The precompile configuration will look like the following:

```json
{
  "gasPriceManagerConfig": {
    "blockTimestamp": <activation_timestamp>,
    "adminAddresses": ["0x..."],
    "managerAddresses": ["0x..."],
    "enabledAddresses": ["0x..."],
    "initialGasPriceConfig": {
      "targetGas": 5000000,
      "staticPricing": false,
      "minGasPrice": 25000000000
    }
  }
}
```

For example, the following read-only configuration fixes the gas price at 25 gwei. `targetGas` still determines the block gas capacity:

```json
{
  "gasPriceManagerConfig": {
    "blockTimestamp": <activation_timestamp>,
    "initialGasPriceConfig": {
      "targetGas": 10000000,
      "staticPricing": true,
      "minGasPrice": 25000000000
    }
  }
}
```

#### Internal State

In addition to storing the latest configuration to be returned by `getGasPriceConfig`, the precompile will also maintain state storing the latest value of $q$ (the target excess). It is derived from `targetGas` using binary search, as the C-Chain does to calculate a node's [desired target excess](https://github.com/ava-labs/avalanchego/blob/6ff34e93b6/vms/evm/imp/dynamic/target.go#L46-L53). All blocks accepted after the settlement of a `setGasPriceConfig` call must have the resulting target excess value.

#### Adjustment to ACP-176 calculations for price discovery

ACP-176 defines the gas price for a block as:

$$p = M \cdot e^{\frac{x}{K}}$$

Now, whenever $M$ (`minGasPrice`) or $K$ (derived from `targetGas`) are changed via the `GasPriceManagerPrecompile`, $x$ must also be updated.

Specifically, when $M$ is updated from $M_0$ to $M_1$, $x$ must also be updated from $x_0$ (the current excess) to $x_1$. $x_1$ theoretically could be calculated directly as:

$$x_1 = ln(\frac{M_0}{M_1}) \cdot K + x_0$$

However, this would introduce floating point inaccuracies. Instead $x_1$ can be approximated using binary search to find the minimum non-negative integer such that the resulting gas price calculated using $M_1$ is greater than or equal to the current gas price prior to the change in $M$. In effect, this means that both reducing the minimum gas price and increasing the minimum gas price to a value less than the current gas price have no immediate effect on the current gas price. However, increasing the minimum gas price to value greater than the current gas price will cause the gas price to immediately step up to the new minimum value.

Similarly, when $K$ is updated from $K_0$ to $K_1$, $x$ must also be updated from $x_0$ (the current excess) to $x_1$, where $x_1$ is calculated as:

$$x_1 = x_0 \cdot \frac{K_1}{K_0}$$

This makes it such that the current gas price stays the same when $K$ is changed. Changes to $K$ only impact how quickly or slowly the gas price can change going forward based on usage.

When `staticPricing` is set to `true`, $x$ is reset so that the gas price is `minGasPrice`. When it is set to `false`, the gas price starts from the prior fixed price, or the new `minGasPrice` if that is higher, and then adjusts dynamically.

## Backwards Compatibility

ACP-224 will require a network update in order to activate the new fee mechanism. Activation deactivates the prior fee mechanism, so there is no ambiguity or overlap between legacy and new pricing logic.

Chains with the `FeeManagerPrecompile` enabled do not need to schedule a precompile upgrade. Admins can call `setFeeConfig` before activation to control the [converted values](#migration-of-prior-fee-configurations), or `setGasPriceConfig` afterwards. Contracts and tools that call the `FeeManagerPrecompile` must switch to the new interface.

ACP-224 will be activated at the same time as ACP-194 (Continuous Execution) in the same network upgrade (Igloo). This coordinated activation is required because ACP-194 depends on the gas target and capacity mechanism defined by ACP-176, which this ACP introduces to EVM L1s. Networks that do not activate ACP-224 will not be able to use ACP-194.

## Reference Implementation

A reference implementation is in progress in AvalancheGo, including the [precompile](https://github.com/ava-labs/avalanchego/tree/6ff34e93b6/graft/subnet-evm/precompile/contracts/gaspricemanager).

## Security Considerations

Generally, this has the same security considerations as ACP-176. However, due to the dynamic nature of parameters exposed in the `GasPriceManagerPrecompile` there is an additional risk of misconfiguration.  Misconfiguration of parameters could leave the network vulnerable to a DoS attack or result in higher transaction fees than necessary.

## Acknowledgements

- [Stephen Buttolph](https://github.com/StephenButtolph)
- [Arran Schlosberg](https://github.com/ARR4N)
- [Austin Larson](https://github.com/alarso16)

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
