# Description

In Alumio, go to **"Integrations → Incoming → Magento 2 - Fetch - Attributes"**

Magento 2 stores have default attributes that can cause issues during attribute synchronization.
To prevent duplication of attributes with the same code, we first fetch the existing attributes from the Magento 2 system.
This Incoming directly stores the attribute data in Alumio, allowing us to update them during synchronization from Akeneo.

<img width="1069" height="655" alt="image" src="https://github.com/user-attachments/assets/69daa918-bc53-4e23-bdb0-8892feb2438a" />

### Magento - Save - Attribute Id

Save the Magento 2 Id based on the attribute code to make it possible to update data from Akeneo.