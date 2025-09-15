# Contact Book

A simple and user-friendly contact management application built in Python. This project provides both command-line and graphical user interface (GUI) implementations for managing your contacts.

## Features

- **Add New Contacts**: Store contact information including name, phone number, and email address
- **View All Contacts**: Display a list of all saved contacts
- **Search Contacts**: Find specific contacts by name
- **Edit Contacts**: Update existing contact information
- **Delete Contacts**: Remove contacts from your contact book
- **Persistent Storage**: Contacts are saved in JSON format for data persistence
- **Two Interfaces**: Choose between command-line interface or graphical interface

## Project Structure

```
Contact Book/
├── contact book.py      # Command-line interface version
├── contact_book_gui.py  # GUI version using tkinter
├── requirement.txt      # Project dependencies
├── readme.md           # Project documentation
└── contacts.json       # Data storage file (created automatically)
```

## Requirements

- Python 3.x
- tkinter (usually comes pre-installed with Python)

To install dependencies:

```bash
pip install -r requirement.txt
```

## Usage

### Command-Line Version

Run the command-line interface:

```bash
python "contact book.py"
```

The application will present a menu with the following options:

1. Add a new contact
2. View all contacts
3. Search for a contact
4. Edit a contact
5. Delete a contact
6. Quit

### GUI Version

Run the graphical interface:

```bash
python contact_book_gui.py
```

The GUI provides a simple form where you can:

- Enter contact details (Name, Phone, Email)
- Add contacts using the "Add Contact" button
- View all contacts using the "View Contacts" button

## How It Works

### Data Storage

- Contacts are stored in a JSON file (`contacts.json`)
- The file is created automatically when you add your first contact
- Data persists between application sessions

### Contact Management

- Each contact is identified by a unique name
- Contact information includes phone number and email address
- The command-line version offers full CRUD (Create, Read, Update, Delete) operations
- The GUI version currently supports adding and viewing contacts

## File Descriptions

### `contact book.py`

The main command-line application featuring:

- `ContactBook` class for contact management
- Complete menu-driven interface
- Full CRUD operations
- Input validation and error handling

### `contact_book_gui.py`

The graphical user interface version featuring:

- Tkinter-based GUI
- Form-based contact entry
- Message boxes for user feedback
- Simplified contact management

## Example Usage

### Adding a Contact

1. Run the application
2. Choose "Add a new contact" (CLI) or fill the form (GUI)
3. Enter the contact details:
   - Name: John Doe
   - Phone: +1-555-123-4567
   - Email: john.doe@example.com
4. Confirm the addition

### Viewing Contacts

All contacts will be displayed in the format:

```
Name: John Doe, Phone: +1-555-123-4567, Email: john.doe@example.com
```

## Future Enhancements

Potential improvements for the project:

- Enhanced GUI with edit and delete functionality
- Contact import/export features
- Search functionality in GUI
- Contact categorization
- Phone number and email validation
- Contact photo support
- Backup and restore features

## Contributing

Feel free to fork this project and submit pull requests for any improvements or bug fixes.

## License

This project is open source and available under the MIT License.
