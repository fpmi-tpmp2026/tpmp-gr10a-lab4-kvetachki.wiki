<img width="880" height="702" alt="use-case-l4 drawio" src="https://github.com/user-attachments/assets/7b699ad5-3168-4e6f-862d-d88c4720fcd9" />

## Use Case: Add a patient using a transaction
### Actor: Healthcare professional

The main scenario:
1. The user opens the patient accounting system.
2. Selects the “2.Insert data (transaction)” function.
3. The system starts a transaction in the database (BEGIN TRANSACTION).
4. The system receives the patient's data (inserted automatically) and prepares it for insertion.
5. The system generates an INSERT SQL query and executes it.
6. If the insertion is successful, → COMMIT.
7. If an error occurs → ROLLBACK and a message to the user.
8. The system confirms to the user that the patient has been added.

Alternative scenarios:
- Some fields are not filled in or there is an error in the database → the transaction is rolled back, the user receives an error message.
- Add a photo of the patient → the system includes in the transaction.