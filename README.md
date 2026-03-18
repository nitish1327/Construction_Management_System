# Construction Management System

An automated web-based system for tracking materials costs, labour costs, expenses, and payments for construction projects.

## Features

- **Project Management**: Create and manage multiple construction projects with detailed estimation fields (Square Feet, Floors, Estimated Cost, Agreed Amount).
- **Materials Tracking**: Track materials with quantities, units, prices, and suppliers.
- **Labour Tracking**: Record worker days and rates (Masons and Helpers).
- **Expense Tracking**: Track additional expenses like food and transport.
- **Payment Tracking**: Track payments received from owners and payments made to labour.
- **Reminders**: Set and manage project-related reminders and milestones.
- **Work Logs**: Maintain daily and weekly work logs/notes.
- **Financial Reports**: View detailed project summaries, profit/loss calculations, and weekly reports.
- **Invoice Generation**: Generate professional, printable invoices.
- **Data Export**: Export project data to CSV format for external analysis.

## Technology Stack

- **Backend**: Node.js with Express.js
- **Database**: MySQL (using `mysql2` with promise support)
- **Frontend**: HTML5, CSS3, Vanilla JavaScript

## Prerequisites

- **Node.js** (v14 or higher)
- **MySQL** (v5.7 or higher)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Construction-Management-System-main
   ```

2. **Setup MySQL Database**
   The application will automatically create the database and tables if they don't exist, provided the user has the necessary permissions.

3. **Environment Configuration**
   Create a `.env` file in the root directory (or use the one provided if it exists):
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=construction_db
   PORT=3000
   ```

4. **Install Dependencies**
   Run the following command in the root directory:
   ```bash
   npm install
   ```

5. **Start the Application**
   ```bash
   npm start
   ```
   For development with auto-reload:
   ```bash
   npm run dev
   ```

6. **Access the Web Interface**
   Open your browser and navigate to `http://localhost:3000`.

## Project Structure

```text
Construction-Management-System-main/
├── backend/
│   ├── server.js          # Express server entry point
│   ├── routes/            # API route handlers
│   └── models/            # Database schema and connection
├── frontend/
│   ├── index.html         # Main application UI
│   ├── css/               # Stylesheets
│   └── js/                # Client-side logic (Modularized)
├── package.json           # Project dependencies and scripts
└── README.md              # Project documentation
```

## API Endpoints

The system provides a RESTful API under the `/api` prefix:

- `/api/projects` - Project management
- `/api/materials` - Material entry tracking
- `/api/labour` - Labour attendance and costs
- `/api/payments` - Payment records (Owner & Labour)
- `/api/reports` - Financial and status reports
- `/api/reminders` - Milestone and task reminders
- `/api/expenses` - Food and transport expenses
- `/api/weekly-reports` - Consolidated weekly summaries
- `/api/work-logs` - Daily/Weekly notes

## License

ISC

## Support

For issues or questions, please check the code comments or create an issue in the repository.
