## Fellowship Project Database

The **Fellowship Project Database** is a MySQL database designed to manage and track battle outcomes for characters in a fantasy-themed application. Below is a detailed description of its configuration, structure, and usage.

---

### **Database Configuration**

The database is configured using Django's ORM (Object-Relational Mapping) and relies on the following settings:

- **ENGINE**: `django.db.backends.mysql`  
  Specifies the use of MySQL as the database backend.
  
- **NAME**: `fellowship_db`  
  The name of the database.

- **USER**: `vs3kulic`  
  The username for connecting to the database.

- **PASSWORD**: `mysql`  
  The password for authentication.

- **HOST**: `localhost`  
  Indicates that the database server is hosted locally.

- **PORT**: `3306`  
  The default port for MySQL connections.

- **OPTIONS**:  
  Includes the initialization command `SET sql_mode='STRICT_TRANS_TABLES'`, which enforces strict SQL mode for better data integrity.

---

### **Database Schema**

The database contains several tables, but the primary focus is on the `app_battleoutcome` table, which tracks battle results. Below is an overview of its structure:

#### **Table: app_battleoutcome**
This table records individual battles, including details about the player, opponent, outcome, and timestamp.

- **Columns**:
  - `id`: Primary key (unique identifier for each record).
  - `player`: Name of the character participating in the battle.
  - `opponent`: Name of the opposing character.
  - `outcome`: Result of the battle (`Win` or `Loss`).
  - `timestamp`: Date and time when the battle occurred.

- **Example Query**:
  ```sql
  SELECT * 
  FROM fellowship_db.app_battleoutcome
  ORDER BY timestamp DESC;
  ```
  This query retrieves all battle records ordered by their timestamps in descending order (most recent first).

---

### **Sample Data**

The table currently includes data such as:

| ID   | Player   | Opponent | Outcome | Timestamp                  |
|------|----------|----------|---------|----------------------------|
| 112  | Legolas  | Lurtz    | Win     | 2025-02-20 09:29:21.731793 |
| 111  | Gimli    | Sauron   | Win     | 2025-02-20 09:29:10.603229 |
| ...  | ...      | ...      | ...     | ...                        |

This data shows that Legolas won a battle against Lurtz at a specific timestamp, followed by Gimli defeating Sauron shortly thereafter.

---

### **Usage**

The database is used to:
1. Track battles between characters in real-time.
2. Analyze player performance over time.
3. Provide insights into win/loss ratios for specific characters or opponents.

---

### **Current Status**

As of Thursday, February 20, 2025, at 11:29 AM CET:
- The database is actively recording battles.
- Recent battles include victories by Legolas and Gimli against their respective opponents.

This setup ensures structured and efficient management of battle data for the Fellowship project.

Quellen
[1] image.jpg https://pplx-res.cloudinary.com/image/upload/v1740047360/user_uploads/jihAknxXGOByOqB/image.jpg
