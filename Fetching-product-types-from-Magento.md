# Description

In Alumio, go to **"Integrations → Incoming → Magento - Fetch - Attributes"**

Magento store has defaults attributes that can cause problem during the attribute sync.
So, we fetch the current attributes in Magento system to avoid duplication attributes of the same code.
This Incoming will directly save the attributes data inside Alumio so, we can update them inside our sync from Akeneo.

<img width="1069" height="655" alt="image" src="https://github.com/user-attachments/assets/69daa918-bc53-4e23-bdb0-8892feb2438a" />

### Magento - Save - Attribute Id

Save the Magento Id base on the attribute code to make it possible updating data from Akeneo.