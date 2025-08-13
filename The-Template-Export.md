# Description
This guide provides step-by-step instructions on exporting the Akeneo to Magento 2 Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up the Scheduler for export. Currently, 8 Schedulers can be exported, as displayed below.

<img width="1927" height="857" alt="image" src="https://github.com/user-attachments/assets/3b6d33ed-3d89-4a74-b0d8-52103e503944" />

* You can export a single or multiple schedulers. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark the checkbox **Scheduler > Export (top right).**

<img width="679" height="720" alt="image" src="https://github.com/user-attachments/assets/5389352c-82e7-4a44-8403-a25c5f85c9b3" />

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

<img width="700" height="293" alt="image" src="https://github.com/user-attachments/assets/aa029578-8448-4178-a17b-db96d94f8d33" />

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

<img width="637" height="778" alt="image" src="https://github.com/user-attachments/assets/13b0cb57-2ba4-4834-b333-88cba72ef3ca" />
