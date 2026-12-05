# 📯 Moist-Von-Lipwig

[![Go](https://img.shields.io/badge/Go-1.25.5-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![GitHub Stars](https://img.shields.io/github/stars/intentional-mitsake/moist-von-lipwig?style=for-the-badge&logo=github)](https://github.com/intentional-mitsake/moist-von-lipwig/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/intentional-mitsake/moist-von-lipwig?style=for-the-badge&logo=github)](https://github.com/intentional-mitsake/moist-von-lipwig/forks)
[![Last Commit](https://img.shields.io/github/last-commit/intentional-mitsake/moist-von-lipwig?style=for-the-badge)](https://github.com/intentional-mitsake/moist-von-lipwig/commits/main)
[![Top Language](https://img.shields.io/github/languages/top/intentional-mitsake/moist-von-lipwig?style=for-the-badge)](https://github.com/intentional-mitsake/moist-von-lipwig)

A pet project inspired by the character Moist von Lipwig from Terry Pratchett's *Discworld*. This system functions as a digital "Time Capsule" or a chaotic post office. Users can send messages in various formats (text, audio, images, etc.) to others or their future selves, with one catch: **the time of delivery is unknown.**

The Post Office **WILL SURELY** deliver the message. Eventually.



---

## Why tho????
This project explores what communication looks like when **immediacy is removed**. Instead of the modern "instant" culture where we expect a follow-up immediately, this is "send and wait without knowing." 

You might receive the access notification the very next moment, or ten years might go by until you've forgotten the message even exists—and then, and only then, does it arrive.

---

## Security & Privacy
Because messages may sit in the "sorting floor" for years, security is paramount. We use a **Zero-Knowledge** approach:

* **Access Verification:** Waybill Keys are never stored in plain text. They are hashed using **Bcrypt** ($2a$ cost).
* **Flexible Recipients:** Uses PostgreSQL **JSONB** arrays to store multiple `WaybillID` and `Key` pairs for a single parcel. This way posts can onlly be accessed if you have at least one matching pair.

---

## Uses 
* **Letters to a Future Self:** Send advice or memories to your future self. Delivery is guaranteed, but the timing remains a surprise.
* **Delayed Connection:** Send a message to a friend under the same conditions—a digital "bottle in the ocean."
---

## Non-Goals
* **Not a replacement for IM:** This is not for modern digital comm.
* **Not optimized for speed:** Efficiency is secondary to the "Surety of Delivery."
* **Not predictable:** The delivery schedule is intentionally opaque.

---

### 1. Clone the Repository

```bash
git clone https://github.com/intentional-mitsake/moist-von-lipwig.git

cd moist-von-lipwig
```

### 2. Navigate to the Backend

```bash
cd backend
```

### 3. Install Dependencies

```bash
go mod download
```

### 4. Configure the Environment

Configure the required environment variables for the database connection and any external email services.

The application uses Godotenv for environment configuration.

Create a `.env` file using the variable names expected by the backend source code.

**Important:** Do not commit database credentials, API keys, or other secrets to version control.

### 5. Configure PostgreSQL

Ensure PostgreSQL is running and that the database required by the application has been created and configured.

The backend uses PostgreSQL through the `lib/pq` driver.

### 6. Build

```bash
go build ./...
```

### 7. Run

From the backend directory, assuming the application entry point is located at its root:

```bash
go run .
```

## 🧪 Testing

Run the Go test suite from the backend directory:

```bash
go test ./...
```

## 🎯 Use Cases

**Letters to Your Future Self**

Write down your thoughts, ambitions, or advice. Let your future self receive them at an unexpected moment.

**Delayed Messages to Friends**

Send someone a message without setting a delivery date. A digital bottle thrown into an ocean of uncertainty.

**Digital Time Capsules**

Preserve memories and moments that can be rediscovered at an entirely unexpected time.

## 🚫 Non-Goals

- **Not Instant Messaging:** This is not intended to replace conventional messaging platforms.
- **Not Speed-Oriented:** The project prioritizes the experience of delayed delivery over immediate communication.
- **Not Predictable:** Delivery timing is intentionally opaque.
- **Not Traditional Email:** It experiments with a different approach to asynchronous communication.

## 📚 Inspiration

Inspired by Terry Pratchett's *Discworld*, particularly the stories featuring Moist von Lipwig.

A project exploring asynchronous communication, backend development, database design, authentication, and scheduled tasks.

---

*Neither rain, nor snow, nor gloom of night... nor an inconveniently long delay shall stay this Post Office from its appointed rounds.*
