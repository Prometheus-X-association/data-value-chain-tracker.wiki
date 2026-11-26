# Benefits

This page sums up why it is worth adding DVCT to a Prometheus-X use case. It looks at two roles: the **use case owner** (the orchestrator who sets up the ecosystem contract and service chain) and the **data provider** (an organization whose data is shared in the chain).

## For the use case owner

### 1. One view of the whole data value chain

Every data exchange in the use case is recorded as nodes in a [traceability graph](./Traceability-Graph). It shows which organizations took part, in what order, and which steps used whose data. The owner gets this from the existing connector flow and does not have to build tracking or reporting of their own.

### 2. Rewards that follow the contract, with no manual payouts

The owner sets the reward pool (`dvctRewardPool`) and weights (`dvctWeights`) once as [reward parameters](./Data-Exchange-Integration#reward-parameters-dvctrewardpool-and-dvctweights). For each exchange, DVCT then:

- checks that the ecosystem contract is signed and that every participant in the chain is a signed member,
- turns the weights into shares,
- funds an on-chain use case,
- pushes PTX to every participant's wallet once the lock period ends.

The owner does no manual payout calculations, sends no invoices and has nothing to reconcile. Participants and weights come from the Contract Manager and the Catalog, not from the caller, so nobody can add themselves to a payout or change its terms.

### 3. Incentives that are transparent and easy to tune

Each payout is recorded on chain (`RewardsClaimed` events), listed in the job result and shown in the [incentive frontend](./Incentive-Distribution#checking-a-payout). That gives the owner an audit trail they can show to participants. Weights are relative points, not percentages, so the owner can reward a provider, processor or consumer more or less by changing one parameter. This helps the owner attract and keep the participants the use case needs.

## For the data provider

### 1. Fair payment they can verify

Each provider gets PTX in proportion to the weight given to them in the contract, for every exchange their data takes part in. A smart contract makes the payment and records it on chain. The provider can check what they received against the rules they signed, without having to trust one intermediary.

### 2. Proof of contribution, without exposing others

The graph records where the provider's data went and which downstream services used it. This is evidence of the provider's part in the value created, useful for recognition, negotiation and compliance. Each organization sees only the chains it takes part in (see [Security Model](./Security-Model)), so the provider's own flows stay private from competitors.

### 3. Little effort, and a reason to share

Tracking and payouts run automatically from the connector the provider already uses. Tokens are pushed to the provider's wallet, so they do not have to claim anything. DVCT never holds the provider's private keys. Data sharing becomes a source of measurable rewards rather than a cost, which makes it easier to justify bringing more data into the data space.
