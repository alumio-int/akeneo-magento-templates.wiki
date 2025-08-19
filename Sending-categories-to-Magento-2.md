# Description 

The task that is created through Incoming "Akeneo - Fetch - Categories" should be processed further by the Route "Synchronize Categories - From Akeneo into Magento 2" and will be sent using this Outgoing.

This Outgoing transforms Alumio Base Categories into Magento 2 categories and checks whether to create or update each category using data from the previous iteration of this Outgoing.

The sending in the Outgoing will be processed by the transformer:
1. Magento 2 - Prepare convert - Category - Parent from Alumio Base Category.
2. Magento 2 - Convert - Category - from Alumio Base Category.
3. Magento 2 - Check and send - Category.

### Magento 2 - Prepare convert - Category - Parent id from Alumio Base Category.
  * This transformer will check the parent and map it into the Magento 2 id.

### Magento 2 - Convert - Category - from Alumio Base Category.
  * This transformer will finally convert the Category from Alumio Base into Magento 2.

### Magento 2 - Check and send - Category.
  * This transformer will check the current Magento 2 id from the previous iteration of this transformer to determine whether we need to create or update the category in the Magento 2 System.
  * Example of creation payload will look like this:

<img width="479" height="268" alt="image" src="https://github.com/user-attachments/assets/1d0b52e9-ed75-46d9-8228-96ef8a8b6038" />
