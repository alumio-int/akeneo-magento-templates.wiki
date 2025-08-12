# Description 

In Alumio, go to **"Integrations → Route → Synchronize Akeneo Families and Attributes to Magento Attributes Sets and Attributes"**
Then go to the outgoing **"Magento - Send - Attribute Sets and Attributes"**.

This Outgoing will transform the Alumio base families and attributes into Magento attribute sets, attribute groups and attributes. I will also check the previous iteration to determine whether to create or update.

There some transformer inside this outgoing to send:
1. Magento - Convert - Attributes from Alumio Base Family
2. Magento - Check and Send - Attributes from family with separate Options Send
3. Magento - Convert - Attribute set from Alumio family
4. Magento - Check and send - Attribute set
5. Magento - Prepare send - Attribute Set Group
6. Magento - Send - Attribute Set Group
7. Magento - Prepare send - Attributes Assign to Attribute Set
8. Magento - Send - Attributes Assign to Attribute Set

### Magento - Convert - Attributes from Alumio Base Family

Convert attribute and attribute options inside the Alumio Base into Magento Attribute payload.

<img width="1079" height="820" alt="image" src="https://github.com/user-attachments/assets/2ef5e028-ed36-47ad-b536-8d5f0f4c06f8" />

### Magento - Check and Send - Attributes from family with separate Options Send

This will sync the attribute and each attribute options.

Example of Magento attribute payload looks like this

<img width="426" height="301" alt="image" src="https://github.com/user-attachments/assets/4f5f6670-2daa-431b-8185-5889997474fd" />

Example of Magento attribute option payload looks like this

<img width="381" height="134" alt="image" src="https://github.com/user-attachments/assets/3e5ceba2-31e3-4454-8183-a65624cf1cc6" />

### Magento - Convert - Attribute set from Alumio family
### Magento - Check and send - Attribute set
### Magento - Prepare send - Attribute Set Group
### Magento - Send - Attribute Set Group
### Magento - Prepare send - Attributes Assign to Attribute Set
### Magento - Send - Attributes Assign to Attribute Set