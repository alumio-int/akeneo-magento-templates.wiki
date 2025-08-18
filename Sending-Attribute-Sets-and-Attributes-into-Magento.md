# Description 

In Alumio, go to **"Integrations → Route → Synchronize Akeneo Families and Attributes to Magento Attributes Sets and Attributes"**.
Then go to the outgoing **"Magento - Send - Attribute Sets and Attributes"**.

This Outgoing will transform the Alumio base families and attributes into Magento 2 attribute sets, attribute groups and attributes. It will also check the previous iteration to determine whether to create or update.

Here is a list of transformers inside the described Outgoing to send:
1. Magento - Convert - Attributes from Alumio Base Family
2. Magento - Check and Send - Attributes from family with separate Options Send
3. Magento - Convert - Attribute set from Alumio family
4. Magento - Check and send - Attribute set
5. Magento - Prepare send - Attribute Set Group
6. Magento - Send - Attribute Set Group
7. Magento - Prepare send - Attributes Assign to Attribute Set
8. Magento - Send - Attributes Assign to Attribute Set.

### Magento - Convert - Attributes from Alumio Base Family

Convert attributes and attribute options inside the Alumio Base into the Magento 2 Attribute payload.

<img width="1079" height="820" alt="image" src="https://github.com/user-attachments/assets/2ef5e028-ed36-47ad-b536-8d5f0f4c06f8" />

### Magento - Check and Send - Attributes from family with separate Options Send

This will sync the attribute and each attribute option.

An example of the Magento 2 attribute payload looks as follows:

<img width="426" height="301" alt="image" src="https://github.com/user-attachments/assets/4f5f6670-2daa-431b-8185-5889997474fd" />

An example of the Magento 2 attribute option payload looks as follows:

<img width="381" height="134" alt="image" src="https://github.com/user-attachments/assets/3e5ceba2-31e3-4454-8183-a65624cf1cc6" />

### Magento - Convert - Attribute set from Alumio family

This transformer will convert the Alumio family into the Magento 2 attribute set payload.
We set the entity type id and skeleton id to the default 4.

<img width="1093" height="1003" alt="image" src="https://github.com/user-attachments/assets/c16ac042-eb98-471f-92a3-4937f00c7870" />

### Magento - Check and send - Attribute set

This transformer will create or update the attribute set.

<img width="1093" height="1003" alt="image" src="https://github.com/user-attachments/assets/e8c42749-ebd2-48d9-8728-912b577fa44a" />

### Magento - Prepare send - Attribute Set Group

This transformer will prepare the attribute set group payload based on the attribute set.

<img width="1058" height="870" alt="image" src="https://github.com/user-attachments/assets/70f4e0eb-5687-4467-922e-f7a76c3b6089" />

### Magento - Send - Attribute Set Group

This transformer will create the attribute set group if none is created.

<img width="1003" height="957" alt="image" src="https://github.com/user-attachments/assets/13ba7089-7800-462e-b737-ae3468ab5367" />

### Magento - Prepare send - Attributes Assign to Attribute Set

This transformer will create the payload to assign attributes to the attribute set and attribute set group.

<img width="1047" height="986" alt="image" src="https://github.com/user-attachments/assets/003c02bd-c054-4a9d-9820-938845e1a8be" />

### Magento - Send - Attributes Assign to Attribute Set

This transformer will assign the attribute to the attribute set and the attribute set group.

<img width="1047" height="986" alt="image" src="https://github.com/user-attachments/assets/5072c5e9-35be-4333-a269-a34046b34cd3" />
