# 🚆 Train Booking System (Java)

A simple **console-based Train Booking System** built in **Java** with **Gradle**.  
Users can sign up, log in, search trains, book seats, view bookings, and cancel tickets.  
Data is stored locally in JSON files.

---

## 📂 Project Structure

app/
└── src/main/java/train/booking/
├── App.java 
├── entities/
│ ├── User.java 
│ ├── Train.java 
│ └── Ticket.java 
├── services/
│ ├── UserBookingService.java 
│ └── TrainService.java 
└── util/
└── UserServiceUtil.java # BCrypt password hashing
└── localDb/
├── users.json 
└── trains.json 

---

## ⚙️ Requirements

- Java **17+** (works with JDK 21)  
- Gradle **8+**  
- Dependencies:
  - [Jackson Databind](https://github.com/FasterXML/jackson) (JSON parsing)
  - [jBCrypt](https://github.com/jeremyh/jBCrypt) (password hashing)

---

## ▶️ Running the App

1. **Build the project**

   ```sh
   ./gradlew build
🖥️ Features
1. Sign Up

Enter username & password

Password is hashed with BCrypt and stored in users.json

2. Login

Enter credentials

Validates password against hashed value

3. Fetch Bookings

Displays all tickets booked by the logged-in user

4. Search Trains

Enter source and destination

Lists trains that travel between those stations

5. Book a Seat

Pick a train

Displays available seats (0 = free, 1 = booked)

Choose row & seat → updates trains.json

6. Cancel Booking

Enter ticket ID

Removes booking from users.json

7. Exit

Quit the system

📄 Data Storage
users.json

Stores registered users with hashed passwords and their bookings:

[
  {
    "name": "rahul",
    "hashed_password": "$2a$10$O/OWE.xh3gttMANi...",
    "tickets_booked": [],
    "user_id": "fe46da4d-c8d1-4229-97e6-600dce6941e8"
  }
]

trains.json

Stores trains and seat availability:

[
  {
    "train_id": "bacs",
    "train_no": 12345,
    "seats": [[0,0,0],[0,0,0]],
    "station_times": {"bangalore": "13:50:00", "delhi": "18:00:00"},
    "stations": ["bangalore", "delhi"]
  }
]

🔒 Security

Plaintext passwords are never stored

BCrypt used for hashing

JSON files act as a local DB (demo only, not for production)

📝 Example Run
Running Train Booking System
Choose option
1. Sign up
2. Login
3. Fetch Bookings
4. Search Trains
5. Book a Seat
6. Cancel my Booking
7. Exit


👉 Example flow:

Enter option: 1
Enter name: rahul
Enter password: 1234
Signup successful.

Enter option: 2
Enter name: rahul
Enter password: 1234
Login successful.

Enter option: 4
Enter source station: bangalore
Enter destination station: delhi
1. Train No: 12345 | bangalore -> delhi | Seats: 6

🚀 Future Enhancements

Auto-generate tickets on booking

Free seats on cancellation

Admin feature to add trains

Move to database (MySQL/Postgres)

Build REST API with Spring Boot
