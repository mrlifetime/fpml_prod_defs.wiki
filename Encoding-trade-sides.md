Product definitions schema aims to provide a way to define a trade side for a contract.

The schema assumes that there is a:

1. Sender - I.e. a platform that provides trading of contracts
2. Receiver - Platform's client

Because product definitions are not actually real trades, the trade side is not known therefore trade side is defined as a relationship of 2 counterparties. 
In order to be able to do this, the schema requires the sender to specify 2 counterparties. These counterparties don't have to be real they just define the relationship. In addition to this, sender defines the "default" **hypotherical** side as part of the protocol. For example, "in all messages we send we assume that payer/buyer is always party1". The actual side doesn't matter, it is just used to express the relationship.

For example, let's say we have 2 parties: `party1` and `party2`. The sender then provides the following annotation:

1. `party1` is defined as `PRICE TAKER`
2. `party2` is defined as `PRICE MAKER`

**It is upto the receiver (client) to decide which party they want to be for the purpose of parsing the document**

Now that we have 2 parties. The sender can start defining trade side relationships.

## Trade side of a single FpML product

FpML provides `PayerReceiver.model` and `BuyerSeller.model` and different products use this model to define trade sides.
For example, a `Swap` uses `PayerReceiver.model` on the `SwapStream` complex type to define who pays and who receives. Similarly, a `Swaption` uses `BuyerSeller.model` to define who is buying and who is selling.

In the context of product definitions, this is not sufficient because receiver of the document can be on either side of the trade and this will vary from trade to trade.

Because of this product definitions view defines additional reference types:

* `tradeSideRelativeToSwapStream` - Defines which `swapStream` governs the side of the trade. This reference refers to the swap stream that acts to define the side of the contract. For example, Fixed-Float swaps typically use the Fixed swap stream for this.

### Example fixed-float swap
`tradeSideRelativeToSwapStream` - will refer to the fixed swap stream.
Let's assume sender decides to use party1 as payer in all cases for the purpose of defining trade side relationships.
In this case, `payerPartyReference` will be set to `party1`. 
Let's say, receiver of the document decides they are `party2`. Receiver can then make following conclusions based on this:

* The side of the contract is defined as pay or receive and is based on the side of the fixed leg
* `payerPartyReference` is `party1`. Hence: because I am `party2`, **when** I trade this contract, **if** `party1` picks Pay, I will be the Receiver and **if** `party1` picks Receiver, I will be the Payer. If the receiver decides they are `party1`, the roles are reversed.

**Assumptions**
1. Sender always sends `party1` as Payer/Buyer
2. Receiver decided that they will act as `party2` for the sake of parsing the document

| Product side defined as     | Payer party reference |  Receiver conclusion |
| ------------- | ------------- | ----- |
| tradeSideRelativeToSwapStream element referring to `fixedLeg` swapStream | party1 | Product is pay/receive fixed, if counterparty pays fixed, I receive |

### Example float-float 1M v 3M LIBOR swap

**Assumptions**
Same as above

| Product side defined as     | Payer party reference |  Receiver conclusion |
| ------------- | ------------- | ----- |
| tradeSideRelativeToSwapStream element referring to 1M LIBOR `floatingLeg` swapStream | party1 | Product is pay/receive on 1M LIBOR leg, if counterparty pays fixed 1M, I receive 1M |

### Example butterfly swap 2Yv3Yv5Y

For packages similar idea is used but instead trade side is encoded as a reference to the side of a given component. `tradeSideRelativeToComponent` is used for this. Also each component has sides defined.

| Product side defined as     | Payer party on the legs |  Receiver conclusion |
| ------------- | ------------- | ----- |
| tradeSideRelativeToComponent element referring to 3Y component | 2Y leg: party2, 3Y leg: party1, 5Y leg: party2 | Product is pay/receive on the 3Y leg and opposite on the other legs. In order to know what it means to "pay on 3Y leg", receiver needs to look at the leg definitions. |

### Example swap versus 5Y bond

In this example, the situation is similar except that swap component will use `PayerReceiver.model` while the bond will use `BuyerSeller.model`. 

| Product side defined as     | Payer party on the legs |  Receiver conclusion |
| ------------- | ------------- | ----- |
| tradeSideRelativeToComponent element referring to the swap | swap party1 is payer while 5Y bond party1 is buyer | Product is pay/receive on the swap leg and buy/sell on the bond leg. In order to know what it means to "pay on 5Y swap leg", receiver needs to look at the leg definition. |

