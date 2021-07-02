### What are these setting for
This settings control accommodation search and booking. They are different for each agent, agency and counterparty.
The instance contains following settings:

- `EnabledConnectors`. When searching, only results from this connectors will be seen to the user.
- `PassedDeadlineOffersMode`. Tells whether the user can see and book accommodations with passed deadline date. 

<details>
  <summary>Possible enum values</summary>
  
  | Enum value | Displayed in search | Possible to book |
  | --- | --- | --- |
  | Hide | No | No |
  | DisplayOnly | Yes | No |
  | CardPurchasesOnly | Yes | Only with credit card |
  | CardAndAccountPurchases | Yes | With credit card or with virtual account |
</details>

- `AprMode`. Tells whether the user can see and book accommodations with _advanced purchase flag_. 

<details>
  <summary>Possible enum values</summary>
  
  | Enum value | Displayed in search | Possible to book |
  | --- | --- | --- |
  | Hide | No | No |
  | DisplayOnly | Yes | No |
  | CardPurchasesOnly | Yes | Only with credit card |
  | CardAndAccountPurchases | Yes | With credit card or with virtual account |
</details>

- `IsMarkupDisabled`. Markups will not be applied to booking costs if this setting is set to `true`.
**Warning:** all the markups are not applied, including global. Need to be very careful with this setting.
- `IsSupplierVisible`. The user will see suppliers in search UI if this setting is set to `true`.
- `CancellationPolicyProcessSettings`. Currently this tells how many days deadline dates are shifted towards the past for bookings.
- `IsDirectContractFlagVisible`. The user will see the _DirectContractFlag_ if this setting is set to `true`.
- `AdditionalSearchFilters`. Contains such flags as "AvailableOnly", "ExcludeNonRefundable", "DirectContractsOnly", etc. 
These filters apply to existing search filters during availability search. Mostly it is used to add additional filter "DirectContractsOnly".
Multiple flags may be set simultaneously.

### Where are this settings stored
There are three places. `AgentSystemSettings`, `AgencySystemSettings` and `CounterpartySystemSettings`. If no source contains a value for a given setting, there may be a default value.

The only setting taken from `CounterpartySystemSettings` is `CancellationPolicyProcessSettings`. There is an option to override this with `AgentSystemSettings`'s value, but this should be used only as an exception.

Other settings are taken from `AgentSystemSettings` and `AgencySystemSettings`, both of which may or may not contain different values for the same setting. Therefore, they are merged together with priority to `AgentSystemSettings` for non-boolean settings and with disjunction (logic "or") for boolean settings.

### Details on how settings are merged
To simplify, all settings can be divided to following groups:

1.  With priority.
Settings are `EnabledConnectors`, `AprMode`, `PassedDeadlineOffersMode`.
Value is taken from the **first place** where the value is set for the setting in the following order: `AgentSystemSettings`, `AgencySystemSettings`, Default value.

2. Boolean.
Settings are `IsMarkupDisabled`, `IsSupplierVisible`, `IsDirectContractFlagVisible`.
If the setting is `true` in `AgentSystemSettings` or in `AgencySystemSettings`, then the value merges as `true`.
If both sources either have `false` value, of have no value, then the value merges as `false`.

3. Others
`AdditionalSearchFilters` are taken from `AgentSystemSettings`. If there is no value, then Default.
`CancellationPolicyProcessSettings` are meant to be taken from `CounterpartySystemSettings`, but if there is value for this setting in `AgencySystemSettings` (which is for exceptional cases only), then it will be taken instead.

### Merge tables for each setting
<details>
  <summary>EnabledConnectors, AprMode, PassedDeadlineOffersMode</summary>
  
  | AgentSystemSettings | AgencySystemSettings | Merge result |
  | --- | --- | --- |
  | Has value | Has value | AgentSystemSettings value |
  | Has value | - | AgentSystemSettings value |
  | - | Has value | AgencySystemSettings value |
  | - | - | Default value |
</details>
<details>
  <summary>IsMarkupDisabled, IsSupplierVisible, IsDirectContractFlagVisible</summary>
  
  | AgentSystemSettings | AgencySystemSettings | Merge result |
  | --- | --- | --- |
  | true | true | true |
  | true | false or no value | true |
  | false or no value | true | true |
  | false or no value | false or no value | false |
</details>
<details>
  <summary>AdditionalSearchFilters</summary>
  
  | AgentSystemSettings | Merge result |
  | --- | --- |
  | Has value | AgentSystemSettings value |
  | - | Default value |
</details>
<details>
  <summary>CancellationPolicyProcessSettings</summary>
  
  | AgencySystemSettings | CounterpartySystemSettings | Merge result |
  | --- | --- | --- |
  | Has value | Has value | AgencySystemSettings value |
  | - | Has value | CounterpartySystemSettings value |

  The case where `CounterpartySystemSettings` has no value is impossible, `CounterpartySystemSettings` will always have value for this setting, the field is not nullable.
</details>