# Description

In the Route "Synchronize Products - Akeneo to Magento", there is nothing to set up for the Route. Everything will be automatically converted from the Alumio Base Product schema to the Magento 2 Product schema.

## List of Transformers

There is a list of transformers that are used for the Incoming and Outgoing parts. You can check the table below to see the descriptions and the purpose of the described transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo to Magento - Products - Filter By Previous storage entities | Transformer to filter the previous stored entities Akeneo Products. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Akeneo to Magento Products - Build variants for Alumio Base Simple Product  | Transformer to build variants for simple products |
| Transformers: Magento - Product - Convert from Alumio Base Product - Conditional  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| Magento - Send - Poducts (Wrapper)  | Pupulate the required payload (Enrichments & restructure) Send the Products into Magento 2 |