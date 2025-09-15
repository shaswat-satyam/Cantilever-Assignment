# Expense Calculator

A simple and intuitive desktop application built with Python and Tkinter for tracking personal expenses and generating visual reports.

## Features

- **Add Expenses**: Record expenses with amount and category
- **Category Management**: Organize expenses into predefined categories (Food, Entertainment, Clothing)
- **Visual Reports**: Generate pie charts to visualize expense distribution
- **Data Persistence**: Uses SQLite database to store expense data locally
- **User-friendly GUI**: Clean and simple interface built with Tkinter

## Screenshots

The application provides a clean interface with:

- Input fields for expense amount
- Category selection dropdown
- Add expense button
- Generate report functionality

## Technologies Used

- **Python 3.x**: Core programming language
- **Tkinter**: GUI framework for the desktop interface
- **SQLite3**: Local database for data storage
- **Matplotlib**: Data visualization for expense reports
- **Datetime**: Date handling for expense entries

## Installation

1. Clone or download this repository
2. Ensure you have Python 3.x installed on your system
3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

Note: `tkinter` and `sqlite3` come pre-installed with Python. You may only need to install `matplotlib`:

```bash
pip install matplotlib
```

## Usage

1. Run the application:

```bash
python expensecal.py
```

2. **Adding Expenses**:

   - Enter the expense amount in the "Expense" field
   - Select a category from the dropdown (Food, Entertainment, Clothing)
   - Click "Add" to save the expense

3. **Viewing Reports**:
   - Click "Generate Report" to view a pie chart showing expense distribution by category
   - The chart will display the total amount spent in each category

## File Structure

```
Expense Calculator/
├── expensecal.py           # Main application file
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
└── expenses.db            # SQLite database (created automatically)
```

## Database Schema

The application uses a simple SQLite database with the following table:

```sql
CREATE TABLE expenses (
    id INTEGER PRIMARY KEY,
    date TEXT,
    amount REAL,
    category TEXT
);
```

## Features in Detail

### Expense Tracking

- Records the current date automatically when adding expenses
- Validates expense amounts (must be numeric)
- Stores data in a local SQLite database

### Visual Reports

- Generates pie charts using Matplotlib
- Shows expense distribution across categories
- Automatically calculates totals for each category

### Data Management

- Persistent storage using SQLite
- Automatic database and table creation
- No data loss between application sessions

## Future Enhancements

Potential improvements that could be added:

- Custom category creation
- Date range filtering for reports
- Edit/delete existing expenses
- Export data to CSV
- Monthly/yearly expense summaries
- Budget setting and tracking
- Different chart types (bar charts, line graphs)

## Requirements

- Python 3.x
- tkinter (usually included with Python)
- sqlite3 (usually included with Python)
- matplotlib

## License

This project is part of the Cantilever Assignments repository.

## Contributing

This is a learning project. Feel free to fork and modify for your own use cases.
