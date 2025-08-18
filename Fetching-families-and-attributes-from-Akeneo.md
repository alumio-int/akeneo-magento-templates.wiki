# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Families and Attributes"**

We need to send attribute definitions from Akeneo into Magento 2.
We will sync this by mapping the Akeneo family into the Magento 2 attribute set, and then we map the Akeneo attribute into the Magento 2 attribute.

To do so, we use the Incoming **"Akeneo - Fetch - Families and Attributes"** to get data from the Akeneo Server. 

<img width="1069" height="660" alt="image" src="https://github.com/user-attachments/assets/a42f3ed5-d9a0-4855-86ea-fe78e6725740" />

This incoming will create a task inside Alumio with data structured as the Alumio base family.
There is a transformer inside the Incoming before processing this family:
1. Akeneo - Fetch and convert - Family attributes into Alumio Base attributes.
2. Akeneo - Filter previous - Family.

### Akeneo - Fetch and convert - Family attributes into Alumio Base attributes
* This transformer will fetch the attributes data inside a family, then convert them into Alumio Base attributes.

The step inside this transformer is as follows:
1. It is called the transformer **"Akeneo - Fetch and update storage - Family Variants - Axes"** to determine the super attribute that would translate to an attribute that is required and is filterable in Magento 2.
2. It will transform the family structure into Alumio Base by calling the transformer **"Akeneo - Prepare convert - Labels - To localizations"** and **"Akeneo - Convert - Family to Alumio Base"**.
3. After we convert the family, we need to get the attribute data that is attached to this family. We do it by:
   * **"Akeneo - Fetch - Attribute by code"** this transformer will fetch the attribute data from Akeneo.
   * **"Akeneo - Prepare convert - Labels - To localizations"** this transformer will prepare the labels in Alumio Base.
   * **"Akeneo  - Check and fetch - Attribute options"** 
      * This transformer will fetch the options from the attribute options when the attribute type is simple select or multiselect.
      * This transformer will fetch the options from the entity records when the attribute type is reference entity or reference entity collections.
   * **"Akeneo - Convert - Attribute - To Alumio Base Attribute"** this transformer will convert the attribute structure into Alumio Base.
   * **"Akeneo - Map - Type code - To Alumio Base code"** this transformer will convert the attribute code value into Alumio Base.
   * **"Akeneo - Check - Axes - Is Super Attribute"** This transformer checks the super attribute using storage Akeneo - Family Variants - Axes created earlier at **"Akeneo - Fetch and update storage - Family Variants - Axes"**.

### Akeneo - Filter previous - Family
* This transformer will filter Alumio base families with attributes from the previous iteration to avoid duplication.