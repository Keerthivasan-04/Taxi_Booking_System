# 🚖 Taxi Booking System

A **Console-Based Taxi Booking System** developed using **Java**.  
This project simulates taxi allocation, booking management, and earnings tracking for taxis operating between pickup and drop points.

---

# 📌 Features

- 🚕 Multiple taxi management
- 📍 Taxi allocation based on nearest location
- 💰 Earnings calculation for each ride
- 🕒 Taxi availability checking
- 📋 Booking history for every taxi
- 🔢 Auto-generated Customer IDs
- 📊 Display taxi earnings and trip details

---

# 🛠️ Technologies Used

- Java
- Java Collections Framework
- Object-Oriented Programming (OOP)

---

# 📂 Project Structure

```bash
Taxi_Booking_System/
│
├── src/
│   ├── TaxiBookingSystem.java
│   ├── Taxi.java
│   └── Booking.java
│
└── README.md
```

---

# ⚙️ How the System Works

## 1️⃣ Taxi Initialization

- User enters the number of taxis.
- All taxis are initialized at point **A**.

Example:

```text
Enter number of taxis: 4
```

---

## 2️⃣ Booking Process

The system asks for:

- Pickup Point
- Drop Point
- Pickup Time

Example:

```text
Enter Pickup Point (A-F): A
Enter Drop Point (A-F): D
Enter Pickup Time (in hours): 2
```

---

## 3️⃣ Taxi Allocation Logic

The system allocates:

- The nearest available taxi
- If multiple taxis are equally near:
  - Taxi with lower earnings is selected

---

## 4️⃣ Fare Calculation

### Formula:

```text
Base Fare = Rs.100
Additional Charge = Rs.10 per km after first 5 km
```

### Distance Calculation:

```text
Distance = |Drop - Pickup| × 15
```

---

# 🧠 Classes Used

## 🚕 Taxi Class

Handles:

- Taxi ID
- Current location
- Availability
- Earnings
- Booking history

### Methods

| Method | Description |
|---|---|
| `isAvailable()` | Checks taxi availability |
| `calculateEarnings()` | Calculates trip fare |
| `addBooking()` | Adds booking details |

---

## 📋 Booking Class

Stores booking details:

- Booking ID
- Customer ID
- Pickup point
- Drop point
- Pickup time
- Drop time
- Fare amount

---

## 🖥️ TaxiBookingSystem Class

Main controller class responsible for:

- Initializing taxis
- Booking taxis
- Displaying taxi details
- Managing menu operations

---

# ▶️ Menu Options

```text
1. Book Taxi
2. Display Taxi Details
3. Exit
```

---

# 📸 Sample Output

```text
Enter number of taxis: 3

1. Book Taxi
2. Display Taxi Details
3. Exit

Enter your choice: 1

Enter Pickup Point (A-F): A
Enter Drop Point (A-F): C
Enter Pickup Time (in hours): 2

Taxi-1 is allocated.
```

---

# 📊 Display Taxi Details

Example:

```text
Taxi-1 Total Earnings: Rs.250

BookingID CustomerID From To PickupTime DropTime Amount
1         1          A    C  2          4        250
```

---

# 🚀 How to Run

## Step 1: Compile the files

```bash
javac TaxiBookingSystem.java
javac Taxi.java
```

---

## Step 2: Run the program

```bash
java TaxiBookingSystem
```

---

# 🎯 Concepts Covered

- Object-Oriented Programming
- Encapsulation
- Lists and ArrayLists
- Console-based applications
- Scheduling logic
- Greedy allocation strategy

---



# 👨‍💻 Author

Developed as a Java mini-project for practicing:

- OOP concepts
- Collection framework
- Real-world problem solving

---
