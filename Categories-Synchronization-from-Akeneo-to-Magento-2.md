# Description

This section will explain how to properly sync all categories from Akeneo into Magento 2 System.
Follow these steps to make a sync of all categories:
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-magento-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Sending category into Magento 2](https://github.com/alumio-int/akeneo-magento-templates/wiki/Sending-categories-to-Magento - 2) by running the Route **"Synchronize Categories - From Akeneo into Magento 2"** and the Outgoing **"Magento 2 - Send - Category"**.

You can make this automatically using the scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-magento-templates/wiki/Automatic-categories-synchronization-setup).

The data flow between systems is as follows:
* A category created or updated inside the  Akeneo system. (Settings -> Categories).
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Categories"** and creates a task.
* Alumio processed the task data to be suited to Magento 2 using the Outgoing **"Magento 2 - Send - Category"**.
* The data is further sent into Magento 2 as a category. (Catalog -> Categories).

An example of the payload to Magento 2 looks like this:

<img width="479" height="268" alt="image" src="https://github.com/user-attachments/assets/1d0b52e9-ed75-46d9-8228-96ef8a8b6038" />

