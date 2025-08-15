# Description
In the Incoming section of data synchronization from the Alumio schema to the Magento 2 system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage is empty inside this "Akeneo to Magento 2 - Products - Filter By Previous storage entities" transformer.

* Navigate to Incoming and locate the  **“Synchronize Products - Akeneo to Magento 2 - Fetch Storage Product Model Alumio Base”** configuration.

* Open the transformer inside the incoming configurations "Akeneo to Magento - Products - Filter By Previous storage entities".

<img width="1234" height="730" alt="image" src="https://github.com/user-attachments/assets/8f6430be-b426-4a58-a3f6-a6c9dc047237" />

* Go to the storage “Akeneo to Magento 2 - Products - Delta Storage”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to Magento 2.