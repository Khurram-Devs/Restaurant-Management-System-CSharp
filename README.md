# Restaurant Management System

A Windows Forms-based Restaurant Management System built with C# and .NET Framework 4.7.2. The system provides both admin and user interfaces for managing and viewing restaurant food items.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technologies](#technologies)
4. [Prerequisites](#prerequisites)
5. [Installation & Setup](#installation--setup)
6. [Configuration](#configuration)
7. [Usage](#usage)
8. [Available Forms](#available-forms)
9. [Database Schema](#database-schema)
10. [License](#license)

---

## Project Overview

This application is a desktop restaurant management system with two primary interfaces:

- **Admin Panel**: Full CRUD (Create, Read, Update, Delete) operations for managing food items
- **User Panel**: Read-only view of the food menu
- **Welcome Screen**: Entry point with navigation to either interface

The system is designed as a standalone Windows application using the .NET Framework, connecting to a SQL Server database for data persistence.

---

## Architecture

The project follows a typical 3-tier Windows Forms architecture:

### Layers

| Layer | Components | Description |
|-------|-----------|-------------|
| **Presentation** | `Form1.cs`, `Admin_Panel.cs`, `User_Panel.cs` | UI forms with data binding and user interactions |
| **Data Access** | `foodpandaDataSet`, `foodpandaDataSet1`, `foodpandaDataSet2`, TableAdapters | Strongly-typed datasets with TableAdapters for database operations |
| **Helper** | `PlaceholderHelper.cs` | Provides placeholder/watermark behavior for TextBox controls |

### Form Flow

```
Form1 (Welcome) → User_Panel (Menu View) / Admin_Panel (Admin Menu)
```

- **Form1**: Welcome screen with "RESTAURANT MENU" and "ADMIN PORTAL" buttons
- **User_Panel**: Displays food list; supports navigation back to Form1
- **Admin_Panel**: Full management interface with insert/update/delete operations

### Data Flow

1. **Fetch Data**: `SELECT * FROM foodList` → populated into DataGridView via BindingSource
2. **Insert Row**: Validates input, checks for duplicates, INSERT INTO foodList, refreshes data
3. **Update Row**: Validates input, checks for duplicates (excluding current ID), UPDATE foodList, refreshes data
4. **Delete Row**: Deletes by food_ID, refreshes data

---

## Technologies

- **Runtime**: .NET Framework 4.7.2
- **UI Framework**: Windows Forms (System.Windows.Forms)
- **Language**: C#
- **Database**: SQL Server
- **Data Provider**: System.Data.SqlClient
- **Data Sets**: Custom typed datasets (foodpandaDataSet, foodpandaDataSet1, foodpandaDataSet2)

---

## Prerequisites

### Software Requirements

- **Microsoft .NET Framework 4.7.2** or later
- **SQL Server** (express or full edition) with the `foodpanda` database
- **Text Editor** or **Visual Studio 2017+/2022** for development

### Database Requirements

The application requires a SQL Server database named `foodpanda` with a table structure matching the `foodlist` table. The connection string references:

```
Data Source=DESKTOP-T1L3Q7N;Initial Catalog=foodpanda;Integrated Security=True
```

> **Note**: The `Data Source` and `Initial Catalog` values may need to be modified to match your local SQL Server instance.

---

## Installation & Setup

### Option 1: Running from Source (Visual Studio)

1. **Clone or download** the repository
2. **Open** `Admin Panel Assignment.sln` in Visual Studio 2017 or later
3. **Verify** the target framework is set to .NET Framework 4.7.2
4. **Update the connection string** in `App.config` if your SQL Server instance differs from `DESKTOP-T1L3Q7N`
5. **Build** the solution (F6 or Build → Build Solution)
6. **Run** the application (F5 or Debug → Start Debugging)

### Option 2: Running the Executable

1. **Build** the project to generate the executable in `bin\Debug\` or `bin\Release\`
2. **Ensure** `foodpandaDataSet.xsd`, `foodpandaDataSet1.xsd`, `foodpandaDataSet2.xsd` are deployed with the application
3. **Run** `Admin Panel Assignment.exe`
4. **Configure** the database connection if needed (see Configuration section)

### Database Initialization

The application expects a SQL Server database with the following structure:

```sql
CREATE TABLE foodlist (
    food_ID INT PRIMARY KEY IDENTITY(1,1),
    food_name NVARCHAR(100),
    food_price INT,
    food_quantity INT
);
```

> **Important**: The `food_ID` column uses `IDENTITY(1,1)` for auto-increment. Ensure the database table matches this schema.

---

## Configuration

### Connection String

The connection string is stored in `App.config`:

```xml
<connectionStrings>
    <add name="Admin_Panel_Assignment.Properties.Settings.foodpandaConnectionString"
        connectionString="Data Source=DESKTOP-T1L3Q7N;Initial Catalog=foodpanda;Integrated Security=True;TrustServerCertificate=True"
        providerName="System.Data.SqlClient" />
</connectionStrings>
```

#### To modify for your environment:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `Data Source` | SQL Server instance name | `.\SQLEXPRESS` or `localhost` |
| `Initial Catalog` | Database name | `foodpanda` |
| `Integrated Security` | Authentication mode | `True` (Windows Auth) or `False` (SQL Auth) |

### Dataset Files

The project includes three `.xsd` schema files:

- `FoodpandaDataList.xsd`
- `foodpandaDataSet.xsd`
- `foodpandaDataSet1.xsd`
- `foodpandaDataSet2.xsd`

These define the structure of the `foodlist` table and are used by the TableAdapters for data operations. Do not modify these files unless you understand the xsd schema generation.

---

## Usage

### Welcome Screen (Form1)

Upon launching the application, the welcome form displays:

- Application title: **"KABABJEES"**
- Large logo/image
- Two action buttons:
  - **"RESTAURANT MENU"** → Opens the User Panel (read-only menu view)
  - **"ADMIN PORTAL"** → Opens the Admin Panel (full management)

### User Panel

The user interface provides a read-only view of the restaurant menu:

- **DataGridView**: Displays all food items with columns:
  - `food_ID` (hidden)
  - `food_name` (item name)
  - `food_price` (price)
  - `food_quantity` (quantity)
- **Back button**: Returns to the welcome screen

Typical use case: Customers or staff view the available food items.

### Admin Panel

The admin interface provides full CRUD operations for food item management:

| Operation | Button | Shortcut | Description |
|-----------|--------|----------|-------------|
| **View List** | `button1` (Fetch Data) | N/A | Reloads the food list from database |
| **Insert** | `button3` | N/A | Adds a new food item |
| **Update** | `button4` | N/A | Modifies an existing food item |
| **Delete** | `button2` | N/A | Removes a selected food item |

#### Insert Item

1. Enter the item **name** in `textBox1`
2. Enter the **price** (integer) in `textBox2`
3. Enter the **quantity** (integer) in `textBox3`
4. Click **"INSERT ITEM"**
5. Validation:
   - Price and quantity must be valid integers
   - Duplicate item names are rejected
   - Fields clear and show placeholder text after operation

#### Update Item

1. Select a row in the DataGridView
2. Modify values in `textBox1` (name), `textBox2` (price), `textBox3` (quantity)
3. Click **"UPDATE ITEM"**
4. Validation:
   - The item name must not already exist (except for the item being updated)
   - Format exceptions caught for price/quantity fields

#### Delete Item

1. Select a row in the DataGridView
2. Click **"DELETE ITEM"**
3. Confirmation message shown on success
4. The selected item is removed from the database

#### Placeholder Text

All text boxes (`textBox1`, `textBox2`, `textBox3`) feature placeholder/watermark text:
- Initially display: `"ITEM NAME"`, `"ITEM PRICE"`, `"ITEM QUANTITY"` in gray
- On focus (click): Text clears, foreground turns black
- On leave (focus out) with empty field: Placeholder text returns in gray

### Application Exit

- Click the **close (X)** button on any form
- Or click **"BACK"** to navigate back to the welcome screen, then exit from there

---

## Database Schema

The application uses a single primary table:

### `foodlist` Table

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `food_ID` | `INT` | `PRIMARY KEY`, `IDENTITY(1,1)` | Auto-incrementing unique identifier |
| `food_name` | `NVARCHAR(100)` | NOT NULL | Name of the food item |
| `food_price` | `INT` | NOT NULL | Price of the item |
| `food_quantity` | `INT` | NOT NULL | Available quantity/stock |

### Sample Data

| food_ID | food_name | food_price | food_quantity |
|---------|-----------|------------|---------------|
| 1 | Burger | 150 | 50 |
| 2 | Pizza | 300 | 30 |
| 3 | Pasta | 200 | 40 |

> The actual data depends on what has been inserted via the Admin Panel or directly in the database.

---

## Project Structure

```
Restaurant-Management-System-CSharp/
├── Admin Panel Assignment.sln          # Visual Studio solution file
├── Admin Panel Assignment.csproj       # C# project file
├── App.config                          # Application configuration
├── README.md                           # This file
│
├── Forms/
│   ├── Form1.cs                        # Welcome screen
│   ├── Form1.Designer.cs               # Welcome screen UI designer
│   ├── Admin_Panel.cs                  # Admin interface
│   ├── Admin_Panel.Designer.cs         # Admin UI designer
│   ├── User_Panel.cs                   # User interface
│   └── User_Panel.Designer.cs          # User UI designer
│
├── Helpers/
│   └── PlaceholderHelper.cs            # Placeholder text helper
│
├── Data/
│   ├── foodpandaDataSet.xsd            # Data schema
│   ├── foodpandaDataSet1.xsd
│   ├── foodpandaDataSet2.xsd
│   ├── FoodpandaDataList.xsd
│   ├── foodpandaDataSet.Designer.cs
│   ├── foodpandaDataSet1.Designer.cs
│   ├── foodpandaDataSet2.Designer.cs
│   └── FoodpandaDataList.Designer.cs
│
├── Properties/
│   ├── AssemblyInfo.cs
│   ├── Resources.Designer.cs
│   └── Settings.settings
│
└── README.md (generated)
```

---

## License

This project is provided as-is for educational and demonstration purposes. No official license file is included in the repository. Please verify usage rights if redistributing or modifying the code.

---

## Additional Notes

- **Form Fixed Size**: All forms have `MaximizeBox = false` and fixed single border style
- **Visual Style**: Consistent theming with Firebrick/Salmon color palette, Rockwell fonts
- **Database Connectivity**: Uses Integrated Windows Security (`Integrated Security=True`)
- **Error Handling**: Format exceptions for price/quantity validation; NullReferenceException for delete operations
- **Data Binding**: All data displayed via DataGridView with strong typing through TableAdapters and DataSets