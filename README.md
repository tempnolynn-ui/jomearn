# Preloved UMS

Preloved UMS is a marketplace platform designed for the UMS community to buy and sell second-hand items. It features a complete ecosystem including user authentication, item management, a shopping interface, a real-time chat system, and an admin dashboard for site management.

## Features

-   **User Roles:** Admin, Seller, and Buyer with different permissions.
-   **Item Management:** Sellers can create, update, and delete their item listings.
-   **Shopping & Browsing:** Buyers can browse, search, and filter items by category, price, and location.
-   **Wishlist:** Users can add items to their wishlist.
-   **Transaction Flow:** A complete order management system for buyers and sellers (approve, reject, mark as complete, cancel).
-   **Review System:** Buyers can leave reviews for sellers after a completed transaction.
-   **Real-time Chat:** Users can communicate with each other directly.
-   **Admin Dashboard:** Admins can manage users, categories, forum posts, chats, and site settings.

## Prerequisites

Before you begin, ensure you have the following installed:

-   **XAMPP** (or any other local server environment with Apache, MySQL, and PHP).
-   **Node.js and npm** (for managing frontend dependencies and building assets).

## Installation

1.  **Clone the Repository**
    Clone this repository into your local machine.

2.  **Move to `htdocs`**
    Place the entire project folder inside your XAMPP `htdocs` directory. The folder should be named `preloved`.

3.  **Database Setup**
    -   Open `phpMyAdmin` from your XAMPP control panel.
    -   Create a new database and name it `preloved`.
    -   Select the `preloved` database, go to the "Import" tab, and upload the `preloved.sql` file located in the root of the project.

4.  **Database Configuration**
    -   Open the `config/database.php` file.
    -   If your MySQL setup uses different credentials, update the `$user` and `$pass` variables accordingly. The default is set for a standard XAMPP installation (`user: 'root'`, `pass: ''`).

    ```php
    // config/database.php
    $user = 'root';
    $pass = '';
    ```

5.  **Install Frontend Dependencies**
    -   Open a terminal or command prompt in the root of the `preloved` project directory.
    -   Run the following command to install Tailwind CSS and other dependencies:
        ```bash
        npm install
        ```

## Running the Application

1.  **Start Your Server**
    Open the XAMPP control panel and start the **Apache** and **MySQL** modules.

2.  **Build CSS Assets**
    -   In your terminal (still in the project's root directory), run the Tailwind CSS build script:
        ```bash
        npm run build-css
        ```
    -   This command will compile the `input.css` into `output.css`. The `--watch` flag means it will keep running and automatically re-compile whenever you make changes to the CSS or template files. Keep this terminal window open while you are working on the project.

3.  **Access the Application**
    -   Open your web browser and navigate to:
        ```
        http://localhost/preloved
        ```

## Resetting the Database

If you need to reset your database to its initial state (including the default demo accounts), you can run the "fresh migration" script.

-   **Warning:** This will permanently delete all data in your `preloved` database.

-   To run the script, navigate to the following URL in your browser:
    ```
    http://localhost/preloved/migrate_fresh.php
    ```
-   The script will drop all tables, re-import the original `preloved.sql` schema, and seed the default user and settings data.

## Demo Accounts

You can use the following accounts to test the application:

-   **Admin:**
    -   **Email:** `admin@student.ums.edu.my`
    -   **Password:** `admin`

-   **Seller:**
    -   **Email:** `seller@student.ums.edu.my`
    -   **Password:** `seller`

-   **User/Buyer:**
    -   **Email:** `user@student.ums.edu.my`
    -   **Password:** `user`
