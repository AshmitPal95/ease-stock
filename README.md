# ease-stock
> A lightweight, easy to use, desktop-based Inventory Management System (IMS) designed for speed, simplicity and operational efficiency 

## Overview:
ease-stock was initially developed as a school project but quickly scaled into a real-world solution to handle stock tracking for my family business. It has a minimalist design  with a  fast, simple and clean Tkinter-based Graphical User Interface(GUI) interface that solves genuine business bottlenecks which prioritizes quick data entry and access as well as smooth and reliable operation.

##  Specifications:
*   **Language:** Python 3.13
*   **Database:** MySQL
*   
## Technologies used:
* **MySQL**
* **Database Abstraction Layer(DAL)**
* **Tkinter**
* **Modal Windows**
* **Automatic Logging**
* **bcrypt Hashing**
* **Regular Expression (Regex)**
 
## Key Features:
*   **Streamlined UI:** A clean, easy-to-use menu system  built with Tkinter for rapid and easy operations with a minimal learning curve.
*   **Core Stock Management:** Fast, efficient and reliable CRUD operations (Create, Read, Update, Delete) for  addition, modification, and withdrawal of inventory items.
*   **Automatic Logging:** History of all the actions performed every 14 days are stored in .csv file which can be opened with Excel
*   **Double-layer Authentication:** Users have to enter the user password as well as the database password in order to access the system.
*   **Secure Password Storage:** User Passwords are securely stored with the help of bcrypt hashing.
*   **Stock Valuation:** Automatically calculates the total worth of each category, vendor and godown based on rate, unit weight and number of units

## Screenshots
* **DB Password Box:**
<img width="610" height="497" alt="image" src="https://github.com/user-attachments/assets/4e87cf37-a51f-407c-bc98-bb0e215e3342" />

* **User Password Box:**
<img width="605" height="498" alt="image" src="https://github.com/user-attachments/assets/1a1da9da-29ae-4c40-8da4-be6715f5e63b" />


* **Main Menu:**
<img width="606" height="496" alt="image" src="https://github.com/user-attachments/assets/6868d037-9855-4765-ae46-2ad1272a1e9b" />


*  **Add/Withdraw Menu:**
<img width="604" height="800" alt="image" src="https://github.com/user-attachments/assets/2ce181ce-3c22-44e3-85f9-1783c439376d" />

* **View Menu:**
<img width="603" height="801" alt="image" src="https://github.com/user-attachments/assets/8658b3ce-0082-4abf-acc3-1f7fa0a0becd" />

* **Change Password Box:**
<img width="751" height="931" alt="image" src="https://github.com/user-attachments/assets/24bd3435-e8c5-4d05-911d-e49b038f7d0e" />

* **Add Entry Box:**
<img width="832" height="649" alt="image" src="https://github.com/user-attachments/assets/eddc2802-5da1-4af3-8e31-4d7bba42611d" />

* **Make Withdrawal Box:**
<img width="1885" height="808" alt="image" src="https://github.com/user-attachments/assets/10be31f9-bf90-4224-84d7-d6135f960649" />

* **Add Category Box:**
<img width="607" height="503" alt="image" src="https://github.com/user-attachments/assets/a784f6bf-6cf3-4877-8935-7ec007b72e47" />

* **Add Vendor Box:**
<img width="759" height="580" alt="image" src="https://github.com/user-attachments/assets/dceb2124-e878-4d7c-b711-f7dbeed9c0be" />

* **Add Godown Box:**
<img width="607" height="501" alt="image" src="https://github.com/user-attachments/assets/79290b26-78bb-4bc5-ac51-7ee100d9b910" />

* **View Inventory Box:**
<img width="1661" height="809" alt="image" src="https://github.com/user-attachments/assets/892d846c-40f4-457b-9b19-94ad51c992f3" />

* **View Categories Box:**
<img width="687" height="724" alt="image" src="https://github.com/user-attachments/assets/6645a8e2-5e22-426f-8cc7-65b2ca668e7d" />

* **View Vendors Box:**
<img width="1210" height="803" alt="image" src="https://github.com/user-attachments/assets/0378ff36-8758-4279-a056-d1cd73ddbba8" />

* **View Godown Box:**
<img width="683" height="726" alt="image" src="https://github.com/user-attachments/assets/93f22835-2817-4fc6-972b-cbb165f4ddc7" />

* **View History Box:**
<img width="1884" height="885" alt="image" src="https://github.com/user-attachments/assets/fd099fe3-da3b-4e16-953b-e5d1b51fbd11" />

## Before you setup:
* **1) Please ensure that MySQL has been installed on the system on which ease-stock will be used**
* **2) The following files must be in the folder db-**
*  **i) category_repo.py**
*  **ii) vendor_repo.py**
*  **iii) inventory_repo.py**
*  **iv) godown_repo.py**
*  **v) history_repo.py**
*  **vi) date_repo.py**
*  **In certain versions, the folder db is not present due to uploading issues.**
*  **Users are advised to create the aforementioned  folder and move the above files into it before using the application in order to ensure smooth and reliable operations.**
*  **(If you are using the .exe, then the folder need not be created)** 
* **3) Default Password:** easestock@1234 (It is advised that the password be changed after logging in for the first time for greater security)
  
## Roadmap:
*  Development of this software is actively ongoing. In order to optimize performance and improve the quality of the code:
*  **1)** Add keyboard shortcuts for greater ease of operation and faster navigation
*  **2)** Remove unused imports from all modules to maintain clean and efficient code.

## Acknowledgments
*   **Mentorship & QA:** Special thanks to my father for introducing me to industry-standard practices, providing meticulous architectural supervision, and conducting rigorous Quality Assurance (QA) testing on the software.
*   **Development Tools:** Microsoft Copilot and Google Gemini were utilized as productivity tools strictly for minor syntax debugging and code suggestions.
