The **Fellowship Project Database** is a MySQL database designed to manage and track battle outcomes for characters in a fantasy-themed application. It also maintains detailed information about the characters, including their attributes and abilities. Below is a detailed description of its configuration, structure, and usage.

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

The database contains two primary tables: `app_battleoutcome` and `app_character`. Below is an overview of their structures:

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

#### **Table: app_character**
This table stores detailed information about each character in the application, including their attributes, abilities, and quotes.

- **Columns**:
  - `id`: Primary key (unique identifier for each character).
  - `name`: Name of the character (e.g., Aragorn, Frodo).
  - `is_main_character`: Boolean flag indicating if this character is a main protagonist.
  - `is_antagonist`: Boolean flag indicating if this character is an antagonist.
  - `attacks`: Number of attack points for this character.
  - `life_points`: Total life points of the character.
  - `defense`: Defense points of the character.
  - `quotes`: List of quotes associated with this character.
  - `race`: Race or species of the character (e.g., Human, Elf, Dwarf).
  - `secret_weapon`: Any special weapon associated with this character.
  - `special_ability`: Any unique ability possessed by this character.

- **Example Query**:
  ```sql
  SELECT name, race, life_points, defense 
  FROM fellowship_db.app_character
  WHERE is_main_character = 1;
  ```
  This query retrieves information about all main characters in the database.

---

### **Sample Data**

#### app_battleoutcome Table:

| ID   | Player   | Opponent | Outcome | Timestamp                  |
|------|----------|----------|---------|----------------------------|
| 112  | Legolas  | Lurtz    | Win     | 2025-02-20 09:29:21.731793 |
| 111  | Gimli    | Sauron   | Win     | 2025-02-20 09:29:10.603229 |
| ...  | ...      | ...      | ...     | ...                        |

#### app_character Table:

| ID   | Name      | Race     | Life Points | Defense | Quotes                                  |
|------|-----------|----------|-------------|---------|-----------------------------------------|
| 59   | Aragorn   | Human    | 98          | 5       | []                                      |
| 60   | Frodo     | Hobbit   | 113         | 5       | ["I think we should get off the road."] |
| ...  | ...       | ...      | ...         | ...     | ...                                     |

---

### **Usage**

The database is used to:
1. Track battles between characters in real-time via the `app_battleoutcome` table.
2. Maintain detailed information about each character's attributes and abilities via the `app_character` table.
3. Analyze player performance over time using battle outcomes.
4. Provide insights into win/loss ratios for specific characters or opponents.
5. Display relevant quotes or abilities for characters in-game.

---

### **Current Status**

As of Thursday, February 20, 2025:
- The database is actively recording battles and storing character data.
- Recent battles include victories by Legolas and Gimli against their respective opponents.
- The database contains detailed information about various characters' attributes and abilities.

This setup ensures structured and efficient management of both battle data and character properties for the Fellowship project.

Quellen
[1] image.jpg https://pplx-res.cloudinary.com/image/upload/v1740047360/user_uploads/jihAknxXGOByOqB/image.jpg
[2] image.jpg https://pplx-res.cloudinary.com/image/upload/v1740059580/user_uploads/TLoLeZECKToQBbU/image.jpg
[3] image.jpg https://pplx-res.cloudinary.com/image/upload/v1740050260/user_uploads/tLfbSvXDpAvWvNO/image.jpg
