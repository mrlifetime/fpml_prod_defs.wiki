There are various rederences and ids available within the definitions document each of them have their on use case.

* ProductDefinition `id` attribute - This id is used for referencing this product definition from other parts of the document. Particularly, it is used to describe component definitions by referring to existing definitions already described within the document. 
* `productId` element within standard FpML `Product` (such as `Swap`) - This element is used to record standard product ids associated with the product (if any). 
* ComponentProduct `productId` element - The presence of this component means that the component is not defined in this document and is meant to refer to a component definition by a standard identifier (such as ISIN or CUSIP). This element is mutually exclusive with `productDefinitionReference`. If the product is defined in the document then the `productId` should be put on the underlying product definition itself.
* ComponentProduct `productDefinitionReference` element - The presence of this element means that there is a product definition elsewhere in the document that defines this component. The href refers to this definition.
* ComponentProduct `componentId` - Is an internal reference id that is used to refer to a component within a `StandardPackage`.
* StandardPackage `tradeSideRelativeToComponent` - Refers to a component within this package identified by `componentId` attribute, and describes relationship between the side of the whole package and its legs (for more information about encoding trade sides please see [Encoding trade sides](trade sides)).
* ProductDefinition `tradeSideRelativeToSwapStream` - Refers to a `swapStream` id defined within the swap definition for a given product, and describes relationship between the trade side of the product and its swap streams (for more information about encoding trade sides please see [Encoding trade sides](Encoding trade sides)).

## How do I identify all product ids in the package definition?

1. The id of the package itself is defined by `productId` element inside the package definition.
2. Iterate over package components. For each component:
  1. If component is defined within the scope of the document (`isDefinedWithinDocument`). Find this component definition by looking for its href. Within the product definition of the component, look for the `productId` element. Note that `productId` may not exist if the component happens to be a variation of the standard contract (for example, maturity matched).
  2. If component is NOT defined within the scope of the document (`isDefinedWithinDocument`). The product id of the component is defined inline within the component complex type.

## Example

[[https://github.com/mrlifetime/fpml_prod_defs/blob/wiki-imgs/prod_defs_ids.png|alt=Prod defs ids]]

In this example we have a package with id attribute `PROD_1`, it has 2 components. The package also has a standard client-facing identifier `EXTERNAL_ID`. One component `XYZ_1` is defined in scope of the document and its definition can be found within the document by looking for a definition with id `PROD_2`. The second component is not defined, and instead only a standard product id is provided (`EXTERNAL_ID2`, i.e. received must extract information about this product elsewhere).
Finally, there is another product in the document with id attribute `PROD_2`. It is a single FpML product (which is also being referred to from a package `PROD_1`. This FpML product also has an external client-facing product id `EXTERNAL_ID3` but note that some FpML products might not have any external ids associated with them.
