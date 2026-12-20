# VCRTS: Vehicular Cloud Real-Time System

A Java desktop application that simulates a vehicular cloud. Vehicle owners register their vehicles and offer compute power, clients submit computation jobs, and a Vehicular Cloud Controller (VCC) reviews and accepts or rejects incoming requests.

<!-- TODO: add screenshots, e.g. ![Login](docs/login.png) -->

## Features

- **Role-based accounts:** vehicle owner, job owner (client), and VCC administrator, with access checks per role (`security/AccessControl`)
- **Vehicle registration** and **job submission** with input validation (`validation/InputValidator`)
- **Admin portal:** view all owner and client records and handle a pending-requests table with Accept/Reject buttons
- **Persistence in MySQL** through JDBC, with a transaction log
- **Client-server networking:** a socket server runs in the background so the GUI stays responsive

## Tech Stack

Java, Swing, JDBC, MySQL, sockets, Git/GitHub

## Project Structure

| Package | Purpose |
|---|---|
| `entity` | Domain model: users, vehicles, jobs, job checkpoints |
| `gui` | Swing frames: start/login, account creation, owner, client, admin |
| `network` | Socket `Server`, `Client` and `ClientHandler` |
| `security` | Role and ownership checks |
| `storage` | Database connection and stores for users, vehicles, jobs, transaction log |
| `validation` | Form input validation |

## My Contributions

- Built the VCC admin portal with access to the owner and client views
- Added the pending-requests table with Accept/Reject buttons
- Added input validation to the vehicle registration and job forms
- Moved vehicle storage from CSV files to MySQL

## Team

Built as a team project by Lars Ponikvar, Rpedreros91, Anthony Kerr, Roni Akuffo and Niyo White.

Original repository: https://github.com/laars3/VCRTS

## Running the Project

Run `Main` from IntelliJ after completing the database setup below.

## MySQL Database Setup

1. **Install and start MySQL Server locally:**
   * **macOS (Official DMG Installer):**
     1. Download the **macOS ARM64 (or x86_64) DMG Archive** from `https://dev.mysql.com/downloads/mysql/`.
     2. Open the `.dmg`, run the `.pkg` installer, and note the temporary `root` password shown at the end of installation.
     3. Start the MySQL Server service:
        ```bash
        sudo /usr/local/mysql/support-files/mysql.server start
        ```
     4. Log in with your temporary password and set your permanent local `root` password (must include uppercase, lowercase, a number, and a special character):
        ```bash
        /usr/local/mysql/bin/mysql -u root -p
        ```
        ```sql
        ALTER USER 'root'@'localhost' IDENTIFIED BY 'YOUR_OWN_PASSWORD';
        EXIT;
        ```
     5. *(Optional)* If you missed or lost the temporary password during installation, reset `root` locally by stopping MySQL (`sudo /usr/local/mysql/support-files/mysql.server stop`), starting it without grant tables (`sudo /usr/local/mysql/bin/mysqld_safe --skip-grant-tables &`), logging in via `/usr/local/mysql/bin/mysql -u root`, running `FLUSH PRIVILEGES; ALTER USER 'root'@'localhost' IDENTIFIED BY 'YOUR_OWN_PASSWORD'; EXIT;`, and restarting the service (`sudo killall mysqld && sudo launchctl kickstart -k system/com.oracle.oss.mysql.mysqld`).
   * **Windows:**
     1. Download and run the **MySQL Community Server** installer from `https://dev.mysql.com/downloads/mysql/`.
     2. Set a `root` password during setup and ensure the MySQL Windows service is running.

2. **Make sure your MySQL server is running and create the database (`CREATE DATABASE vcrts;`), or run `vcrts.sql` from the project root:**
   * **macOS:**
     ```bash
     /usr/local/mysql/bin/mysql -u root -p < vcrts.sql
     ```
   * **Windows:**
     ```bash
     mysql -u root -p < vcrts.sql
     ```

3. **In IntelliJ, right-click `lib/mysql-connector-j-26.10.0.jar` and click Add as Library** (add it to the `SWE - VCRTS` module).

4. **Create `db.properties` in the project root (next to `src`) with your local credentials (do not commit this file):**
   ```properties
   url=jdbc:mysql://localhost:3306/vcrts
   user=root
   password=YOUR_OWN_PASSWORD
