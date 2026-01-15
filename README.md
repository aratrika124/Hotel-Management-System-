# 🏨 Hotel Management System (Java, OOPs)

A **console-based Hotel Management System** built in Java that allows users to manage room bookings, food ordering, checkout, and room availability. This project demonstrates **Object-Oriented Programming (OOP)** concepts, **file handling**, and **serialization** to persist hotel data even after the program is closed.

---

## 📌 Features

- **Room Booking**
  - Book **Luxury Double**, **Deluxe Double**, **Luxury Single**, and **Deluxe Single** rooms.
  - Displays available rooms and prevents double-booking.

- **Food Ordering**
  - Order from a simple menu (Sandwich, Pasta, Noodles, Coke).
  - Food is associated with the specific room.

- **Checkout & Billing**
  - Generates a bill including **room charges** and **food charges**.
  - Automatically deallocates the room after checkout.

- **Room Availability**
  - Displays how many rooms are available for each category.

- **Data Persistence**
  - Uses **object serialization** to save data into a `backup` file.
  - Data (bookings, orders) are restored when the program restarts.

---

## 🛠️ Technologies Used

- **Java**
  - Classes, Objects, Inheritance, Exception Handling
  - File I/O (`FileInputStream`, `FileOutputStream`)
  - Serialization (`ObjectInputStream`, `ObjectOutputStream`)
  - Multithreading (`Runnable` for background save operation)
  - `ArrayList` for storing food orders
- **OOP Principles**
  - Encapsulation
  - Inheritance (`Singleroom` → `Doubleroom`)
  - Polymorphism (method overloading conceptually)

---

## 📂 Project Structure

```

HotelManagementSystem/
│
├── Main.java              # Entry point of the program
├── Food.java              # Represents food items ordered by a customer
├── Singleroom.java        # Class for single room details
├── Doubleroom.java        # Class for double room details
├── holder.java            # Holds arrays of all rooms
├── Hotel.java             # Contains booking, ordering, billing, deallocation logic
├── write.java             # Runnable class for saving data to file
├── Readme.md
└── backup (created at runtime for data persistence)

```

---

## ▶️ How to Run

1. **Clone or Download the Project**
   ```bash
   git clone https://github.com/Sushovanbarik/Hotel-Management-System
   cd hotel-management-java
   ```

2. **Compile the Program**

   ```bash
   javac Main.java
   ```

3. **Run the Program**

   ```bash
   java Main
   ```

---

## 💻 Menu Options

When you run the program, you'll see a menu like this:

```
Enter your choice :
1. Display room details
2. Display room availability
3. Book
4. Order food
5. Checkout
6. Exit
```

* **Option 1** → Shows room features (AC, beds, price per night)
* **Option 2** → Shows available rooms
* **Option 3** → Books a room
* **Option 4** → Orders food for a specific room
* **Option 5** → Checks out and generates a bill
* **Option 6** → Exits program (data is saved automatically)

---

## 🧾 Example Output (Booking)

```
Choose room type :
1. Luxury Double Room
2. Deluxe Double Room
3. Luxury Single Room
4. Deluxe Single Room

1
Choose room number from :
1,2,3,4,5,6,7,8,9,10,
Enter room number: 2

Enter customer name: John
Enter contact number: 9876543210
Enter gender: M
Enter second customer name: Jane
Enter contact number: 9876543211
Enter gender: F

Room Booked
```

---

## 📦 Data Persistence

* All booking and order details are **saved in a `backup` file** when you exit.
* When you rerun the program, it automatically **loads the saved data** so no information is lost.

---

## 🏗️ Future Improvements

* Add **GUI interface** (Java Swing/JavaFX).
* Add **payment simulation** for checkout.
* Add **search functionality** to find bookings by customer name.
* Add **admin panel** for reports (total revenue, room occupancy).

---

## 👨‍💻 Author

* **Aratrika Samanta**
* 📧 [aratrikasamanta060203@gmail.com](mailto:aratrikasamanta060203@gmail.com)
* 🌐 [LinkedIn](https://www.linkedin.com/in/aratrikasamanta0602/)

---
