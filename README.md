# Backend EventosTec

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://example.com)
[![License](https://img.shields.io/badge/license-MIT-blue)](https://example.com)

This project is the backend for a technology event management application. The system allows users to register, list, filter, and view the details of events, as well as associate discount coupons with them.

## ✨ Features

* **Event Management:** Create and manage in-person and remote events.
* **Coupon System:** Associate multiple discount coupons with events.
* **Dynamic Listings:** View a paginated list of upcoming events.
* **Advanced Filtering:** Filter events by title, date, and location.
* **Detailed Views:** Access complete details for any specific event, including active coupons.

## 🛠️ Tech Stack

* **Application:** Java
* **Database:** Amazon Aurora (PostgreSQL/MySQL compatible)
* **Cloud Provider:** Amazon Web Services (AWS)
* **Infrastructure:** EC2, S3, VPC, Internet Gateway

---

## 🏛️ Architecture

The solution uses a secure and scalable AWS-based architecture deployed within a Virtual Private Cloud (VPC).

1.  **Client Requests:** Clients connect through an **Internet Gateway** to an **EC2 instance** running the Java application, located in a Public Subnet.
2.  **Application Logic:** The EC2 server handles all incoming requests, business logic, and communicates with other AWS services.
3.  **Image Storage:** Image uploads are securely stored in an **Amazon S3 bucket**.
4.  **Database:** The application performs read/write operations on an **Amazon Aurora** database instance. The database is isolated in a Private Subnet, making it inaccessible from the public internet and enhancing data security.

This design provides a robust separation of concerns, ensuring the database is protected while the application remains scalable and highly available.

---

## 🗃️ Data Model

The data model consists of three main entities: `Event`, `Coupon`, and `Address`.

#### Event
| Field       | Type      | Constraints      | Description                     |
|-------------|-----------|------------------|---------------------------------|
| `id`        | `UUID`    | Primary Key      | Unique identifier for the event |
| `title`     | `String`  | Required         | The title of the event          |
| `description` | `String`  | Optional         | A detailed description          |
| `date`      | `Datetime`| Required         | The date and time of the event  |
| `remote`    | `Boolean` | Required         | `true` for remote, `false` for in-person |
| `img_url`   | `String`  | Optional         | URL for the event's banner image |
| `event_url` | `String`  | Required (if remote) | URL for the remote event link   |

#### Coupon
| Field      | Type      | Constraints      | Description                      |
|------------|-----------|------------------|----------------------------------|
| `id`        | `UUID`    | Primary Key      | Unique identifier for the coupon |
| `code`     | `String`  | Required, Unique | The code to redeem the discount  |
| `discount` | `Integer` | Required         | The discount value (fixed or %)  |
| `valid`    | `Datetime`| Optional         | The expiration date of the coupon|
| `event_id` | `UUID`    | Foreign Key      | Links to the `Event` entity      |

#### Address
| Field      | Type     | Constraints      | Description                          |
|------------|----------|------------------|--------------------------------------|
| `id`        | `UUID`   | Primary Key      | Unique identifier for the address    |
| `city`     | `String` | Required         | The city where the event takes place |
| `uf`       | `String` | Required         | The state or province (e.g., "SP")   |
| `event_id` | `UUID`   | Foreign Key      | Links to the `Event` entity          |

#### Relationships
* An **Event** has a one-to-one relationship with an **Address**.
* An **Event** has a one-to-many relationship with **Coupons** (one event can have many coupons).

---

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

* Java Development Kit (JDK)
* Maven or Gradle
* A running instance of a compatible database (e.g., PostgreSQL)

### Installation

1.  Clone the repository:
    ```sh
    git clone [https://github.com/your_username/Backend-EventosTec.git](https://github.com/your_username/Backend-EventosTec.git)
    ```
2.  Navigate to the project directory:
    ```sh
    cd Backend-EventosTec
    ```
3.  Install dependencies:
    ```sh
    mvn install
    ```
4.  Configure your environment variables in `.env` (create the file if it doesn't exist):
    ```env
    DB_HOST=localhost
    DB_PORT=5432
    DB_USER=your_username
    DB_PASSWORD=your_password
    DB_NAME=eventos_tec
    ```
5.  Run the application:
    ```sh
    mvn spring-boot:run
    ```

The server will be running on `http://localhost:8080`.
