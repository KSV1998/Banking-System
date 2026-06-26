# Mini Project – Banking Management System using Python File Handling

## Objective

Develop a **Banking Management System** using **Python File Handling** without using any database.

The project should expose REST APIs to manage:

* Roles
* Staff
* Customers
* Accounts
* Transactions

---

# Files to Maintain

## 1. role.txt

**Purpose:** Store role information.

**Fields**

```
role_id, designation, reporting_role_id, salary
```

**Example**

```
1,Bank CEO,0,200000
2,CTO,1,150000
```

---

## 2. staff.txt

**Purpose:** Store staff information.

**Fields**

```
staff_id, name, mobile, email, dob, doj, role_id
```

**Example**

```
1001,Sai,9491251412,sai@gmail.com,17/07/1998,26/06/2026,2
```

---

## 3. customer.txt

**Purpose:** Store customer information.

**Fields**

```
customer_id, name, mobile, email, dob, doj
```

**Example**

```
10000001,Sai,9491251412,sai@gmail.com,17/07/1998,26/06/2026
```

---

## 4. account.txt

**Purpose:** Store account information.

**Fields**

```
account_no, account_type, balance, customer_id
```

**Example**

```
123456789012,SB,1000,10000001
```

---

## 5. statement_<account_no>.txt

**Purpose:** Maintain transaction history for each account. One statement file should be created per account.

**Fields**

```
date, previous_balance, deposit, withdraw, remaining_balance
```

**Example**

```
26/06/2026,0,1000,0,1000
```

---

## 6. dump.txt

**Purpose:** Maintain an audit log for deleted records.

**Fields**

```
event, deleted_on, deleted_data
```

**Example**

```
DeleteCustomer,26/06/2026,{...}
```

---

# Part A – Server Side

## Expected Project Structure

```text
BankingSystem/
│── main.py
│── staff.py
│── role.py
│── customer.py
│── account.py
│── utils.py
│
├── data/
│   ├── role.txt
│   ├── staff.txt
│   ├── customer.txt
│   ├── account.txt
│   ├── dump.txt
│   ├── removed_customers/
│   └── statements/
│       └── statement_<account_no>.txt
```

---

# Scope 1 – Staff APIs

## 1. POST /staff/create

### Request

```json
{
    "name": "Sai",
    "mobile": "9491251412",
    "email": "sai.venkatesh@g10x.com",
    "role": "Banking Manager",
    "dob": "17/07/1998"
}
```

### Requirements

* Create a new entry in `staff.txt`.
* Generate a unique Staff ID.
* Set the Date of Joining (DOJ) to the current date.
* Staff Name, Mobile Number, and Email Address must be unique.
* Retrieve the Role ID from `role.txt` based on the Role provided in the request. Role matching should be case-insensitive and ignore extra whitespaces.
* Store the Role ID instead of the Role Name.
* If the role does not exist, return:

```
Role not found
```

---

## 2. PUT /staff/update

### Request

```json
{
    "name": "Sai Venkatesh",
    "mobile": "9491251413",
    "email": "sai.venkatesh@g10x.com",
    "role": "Banking Manager"
}
```

### Requirements

* Update staff details using the Name.
* Name comparison should be case-insensitive and ignore extra whitespaces.
* Name is mandatory.
* At least one of the following fields should be updated:

  * Mobile
  * Email
  * Role
* Duplicate Mobile Numbers and Email Addresses are not allowed.
* If the staff member does not exist, return:

```
Staff not found
```

* If no fields are provided for update, return:

```
No fields to update
```

---

## 3. DELETE /staff/delete

### Request

```json
{
    "name": "Sai Venkatesh"
}
```

### Requirements

* Delete the staff member using the Name.
* Name comparison should be case-insensitive and ignore extra whitespaces.
* Append the deleted staff details to `dump.txt` along with the deletion timestamp.

Example:

```json
{
    "name": "Sai Venkatesh",
    "mobile": "9491251413",
    "email": "sai.venkatesh@g10x.com",
    "doj": "2023-10-10",
    "role": "Banking Manager",
    "deleted_on": "2023-10-15"
}
```

---

## 4. GET /staff/fetch/{staff_name}

Fetch complete staff details using the staff name.

Return **"Staff not found"** if no matching record exists.

---

# Scope 2 – Role APIs

## 1. POST /role/create

```json
{
    "designation": "Banking Manager",
    "reporting_designation": "CTO",
    "salary": 50000
}
```

### Requirements

* Create a new role with a unique Role ID.
* Designation must be unique.
* If a reporting designation is provided, it must already exist.
* The highest role in the hierarchy should have a reporting role ID of **0**.

---

## 2. PUT /role/update

Update Role details using the Designation.

Return **"Role not found"** if the designation does not exist.

---

## 3. DELETE /role/delete

If a role is deleted:

* Delete all staff associated with that role.
* Update child roles to report to the deleted role's reporting manager.
* Append all deleted role and staff details to `dump.txt` in JSON format.

---

## 4. GET /role/fetch/{designation}

Fetch complete role details.

Return **"Role not found"** if the designation does not exist.

---

# Scope 3 – Customer APIs

## 1. POST /customer/create

```json
{
    "name": "Sai Venkatesh",
    "mobile": "9491251412",
    "email": "sai.venkatesh@g10x.com",
    "dob": "17/07/1998"
}
```

### Requirements

* Generate a unique 8-digit Customer ID.
* Set DOJ to the current date.
* Store the customer details in `customer.txt`.

---

## 2. PUT /customer/update

Update customer details using the Name.

The following fields **cannot** be modified:

* Customer ID
* Date of Birth (DOB)

---

## 3. DELETE /customer/delete

* Create a folder named `removed_customers` if it does not already exist.
* Move the deleted customer's file into this folder.

---

## 4. GET /customer/fetch/{customer_name}

Return:

* Customer details
* All associated bank accounts
* Account details

Return **"Customer not found"** if no matching record exists.

---

# Scope 4 – Account APIs

## 1. POST /account/create

```json
{
    "name": "Sai Venkatesh",
    "acc_type": "SB",
    "initial_deposit": 1000
}
```

### Requirements

* Generate a unique 12-digit Account Number.
* Retrieve the Customer ID using the customer's Name.
* Create an entry in `account.txt`.
* Create `statement_<account_no>.txt`.
* Record the initial deposit as the first transaction.
* A customer may have multiple accounts, but only one account of each account type.

Example:

✔ SB + Current + Zero Balance

✘ Two SB accounts

If an account of the requested type already exists:

* Do not create a new account.
* Deposit the specified amount into the existing account.
* Record the transaction in the statement file.

---

## 2. DELETE /account/delete

Request can be made using:

```json
{
    "name": "Sai Venkatesh",
    "acc_type": "SB"
}
```

or

```json
{
    "acc_no": "123456789012"
}
```

### Requirements

* Delete the account.
* Return the refundable balance.

Example:

```json
{
    "refund_amount": 5000
}
```

* Append deleted account details to `dump.txt`.

---

## 3. POST /account/deposit

Deposit can be performed using:

* Account Number

OR

* Name + Account Type

### Requirements

* Record the transaction in the statement file.
* Return the updated account balance.
* Validate that the deposit amount is greater than zero.

---

## 4. POST /account/withdraw

Withdrawal can be performed using:

* Account Number

OR

* Name + Account Type

### Requirements

* Record the transaction in the statement file.
* Return the updated account balance.
* Validate that the withdrawal amount is greater than zero.
* Ensure sufficient balance is available before processing the withdrawal.

---

# Part B – Client Side

Develop a Python console application that interacts only with the REST APIs created in Part A.

The application should display the following menu:

```
Welcome to G10X Banking System

Choose your category:

1. Staff
2. Role
3. Customer
```

### Staff Module

```
1. Get Staff Details
2. Add Staff
3. Update Staff
4. Delete Staff
```

**Get Staff Details** should display:

* Complete Staff Information
* Reporting Manager
* Staff Members Reporting to the Employee
* Salary

---

### Role Module

```
1. Get Role Details
2. Add Role
3. Update Role
4. Delete Role
```

---

### Customer Module

```
1. Get Customer Details
2. Add Customer
3. Update Customer
4. Delete Customer
5. Deposit
6. Withdraw
```

> **Important:** The client application should **not access any files directly**. All operations must be performed by invoking the APIs developed in **Part A**.

---

Please read the requirements carefully before starting the implementation. Feel free to ask if you have any questions regarding the project requirements.

Good luck!
