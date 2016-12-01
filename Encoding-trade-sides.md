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

## Encoding the trade side

FpML provides `PayerReceiver.model` and `BuyerSeller.model` and different products use this model to define trade sides.
For example, a `Swap` uses `PayerReceiver.model` on the `SwapStream` complex type to define who pays and who receives. Similarly, a `Swaption` uses `BuyerSeller.model` to define who is buying and who is selling.

In the context of product definitions, this is not sufficient because receiver of the document can be on either side of the trade and this will vary from trade to trade.

Because of this product definitions view defines additional reference types:

* `tradeSideRelativeToSwapStream` - Used within a single-leg product definition. Defines which `SwapStream` governs the side of the trade. This reference refers to the swap stream that acts to define the side of the contract. For example, Fixed-Float swaps typically use the Fixed swap stream for this.
This element is also used for single swaptions to define which leg determines "receiver" or "payer". For swaption straddles this field is not used.
* `tradeSideRelativeToComponent` - Used within the package product definition. Defines which `ProductComponent` governs the side of the trade. This reference refers to the component defined within the package. For example, 2yr swap leg in a 2y3y5y butterfly. To understand how the side affects the component leg itself, receiver needs to traverse the underlying product definition of the component in question.

### Examples

[[https://github.com/mrlifetime/fpml_prod_defs/blob/wiki-imgs/trade_side_resolution.png|alt=Trade side resolution diagram]]