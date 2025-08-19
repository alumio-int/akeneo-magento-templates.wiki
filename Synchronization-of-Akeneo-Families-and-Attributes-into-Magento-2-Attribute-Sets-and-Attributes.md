# Description

This section describes how to sync all families and attributes from Akeneo into Magento 2 attribute sets and attributes.
Follow these steps:
1. [Fetching families and attributes from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-families-and-attributes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Families and Attributes"**.
2. [Fetching Attributes from Magento](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-product-types-from-Magento) by running the Incoming **"Magento - Fetch - Attributes"**.
2. [Sending Attribute Sets and Attributes into Magento](https://github.com/alumio-int/akeneo-magento-templates/wiki/Sending-Attribute-Sets-and-Attributes-into-Magento) by running the Route **"Synchronize Akeneo Families and Attributes to Magento Attributes Sets and Attributes"** and the Outgoing **"Magento - Send - Attribute Sets and Attributes"**.

You can make this automatically using the scheduler in [Automatic Attribute Sets and Attributes synchronization setup](https://github.com/alumio-int/akeneo-magento-templates/wiki/Automatic-Attribute-Sets-and-Attributes-synchronization-setup).

The data flow between systems is as follows:
* Create or update family, attribute and attribute options at Akeneo.
    * Family at Settings → Families.
    * Attribute at Settings → Attributes.
       (Please note that the attributes will need to be connected to the family to be sent to Magento 2).
    * Attribute options at the Attribute detail, which types have simple select and multi-select.
    * Reference entity records will also become attribute options for the attribute type Akeneo Reference Entity and Akeneo Reference Entity Collection.
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Families and Attributes"** and creates a task.
* Alumio then checks Magento 2 for already created attributes to avoid duplication.
* Alumio processed the task data to be suited to Magento 2 using the Outgoing **"Magento - Send - Attribute Sets and Attributes"**.
* You can check the sync in Magento 2 as:
    * Magento 2 Attribute Set (Store → Attributes → Attribute Set).
    * Magento 2 Attribute (Store → Attributes → Product).

An example of the family and attribute in Alumio task would look like:

<img width="485" height="787" alt="image" src="https://github.com/user-attachments/assets/1b6f9d30-6587-441a-ac55-d4fa492ddb4c" />

This will then be processed into Magento 2 Attribute set Payload like:

<img width="237" height="114" alt="image" src="https://github.com/user-attachments/assets/86bf5b84-630c-4991-ace5-bf194fc41f24" />

Magento 2 Attribute like:
 
<img width="426" height="301" alt="image" src="https://github.com/user-attachments/assets/4f5f6670-2daa-431b-8185-5889997474fd" />

And the options like: 

<img width="381" height="134" alt="image" src="https://github.com/user-attachments/assets/3e5ceba2-31e3-4454-8183-a65624cf1cc6" />
