# OrderIt - Food Delivery App

## Prerequisites
Before you begin, ensure you have the following installed on your system:
- **Node.js** (v18 or higher recommended)
- **MySQL Server** ## 1. Installation
Clone the repository and install the required dependencies:
\`\`\`bash
npm install
\`\`\`

## 2. Environment Setup
The application requires environment variables to connect to the database and manage sessions securely. 
1. Create a `.env` file in the root directory. You can use the provided sample:
   \`\`\`bash
   cp .env.sample .env
   \`\`\`
2. Open the `.env` file and update it with your local MySQL credentials and a secure secret:
   \`\`\`env
   DB_HOST="localhost"
   DB_PORT="3306"
   DB_USER="root"
   DB_PASSWORD="<your_mysql_password>"
   DB_NAME="food_app"
   JWT_SECRET="<your_secure_jwt_secret>"
   \`\`\`

## 3. Database Setup
You need to initialize the database schema, tables, and default data before running the app.
1. Open your MySQL command line or a GUI client (like MySQL Workbench).
2. Execute the entire SQL script located at `config/db.sql`. 
   
This script will automatically:
- Create the `food_app` database.
- Create all necessary tables (`Users`, `Products`, `Orders`, `OrderItems`, `Payments`).
- Insert demo products (Pizza, Burger).
- Create default test accounts for both an Admin and a Chef.

## 4. Running the Application

**Development Mode:**
To run the server with auto-reloading enabled (using `nodemon`):
\`\`\`bash
npm run dev
\`\`\`

**Production Mode:**
To start the standard node server:
\`\`\`bash
npm start
\`\`\`

Once started, the server will be running on **http://localhost:8080**.

## Default Test Credentials
After running the database setup script, you can log in using the following default accounts to test the application's roles:

* **Admin Account**
  * **Email:** admin@gmail.com
  * **Password:** admin
* **Chef Account**
  * **Email:** chef@gmail.com
  * **Password:** admin