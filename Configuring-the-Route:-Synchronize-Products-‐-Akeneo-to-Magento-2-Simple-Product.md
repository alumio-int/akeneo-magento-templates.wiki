# Description

In the Route "Synchronize Products ‐ Akeneo to Magento 2 Simple Product", there is nothing to set up for the Route. Everything will be automatically converted from the Alumio Base Product schema to the Magento 2 Product schema.

## List of Transformers

There is a list of transformers that are used for the Incoming and Outgoing parts. You can check the table below to see the descriptions and the purpose of the described transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo - Prepare convert - Values - To localizations and custom attributes | This transformer will convert localization data from Akeneo. |
| Transformer: Akeneo - Prepare Convert - Localizations filter | We use this transformer to only allow any localization with channel code in "eCommerce", if it has a channel code. |
| Transformer: Akeneo - Prepare convert - Product and product model - Categories to Alumio Base | Akeneo - Prepare convert - Product and product model - Categories to Alumio Base. |
| Transformer: Akeneo - Prepare convert - Product and product model - Prices to Alumio Base | Akeneo - Prepare convert - Product and product model - Prices to Alumio Base. |
| Transformer: Akeneo - Convert - Product - To Alumio Base product | This transformer will convert Akeneo product data into Alumio base product data. |
| Transformer: Akeneo - Filter - Simple Product | We use this transformer to filter previously created into the task simple product to avoid duplication. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Magento 2 - Product - Convert from Alumio Base Product - Conditional  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| Magento 2 - Send - Products (Wrapper)  | Send the Products into Magento 2 (Wrapper) when there are children in the Akeneo product |
