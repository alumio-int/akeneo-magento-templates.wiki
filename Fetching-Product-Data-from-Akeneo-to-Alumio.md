## Description

Akeneo has a different structure than CommerceTools regarding the product data structure. There is some relation between products and product models, which will be transformed into configurable products and simple products in Magento 2.
We make an Alumio base product model to accommodate this.

An example of this structure is as follows:

![image](https://github.com/user-attachments/assets/d7bfa468-8033-4a17-9884-cf9c0501c3fe)

Please note that a product model in Alumio base can have children, which is different from the Alumio product model and can also have a variant, which is the product of that product model.

This section will explain how to properly fetch all product data from Akeneo. 
The steps to do this are as follows:
1. [Fetch variants of Product from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-variants-of-Product-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Products with parent"**.
2. [Fetch parent Product Model from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-parent-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Product Models without parent"**.
3. [Fetch children Product Model from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-children-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Product Models with parent"**.
4. [Fetching Simple Products from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-Simple-Products-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Simple products or products without parent"**.

You can make this at once using the scheduler in [Automatic fetch complex product data from Akeneo to Alumio](https://github.com/alumio-int/akeneo-magento-templates/wiki/Automatic-fetching-complex-product-data-from-Akeneo-to-Alumio).