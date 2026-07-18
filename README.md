# 🚖 Taxi Rank Management System


A management system designed to organize taxi ranks, streamline passenger allocation, and track payments.  
This project demonstrates practical application of **C#, ASP.NET, and SQL Server** for transport operations.

---

## 📌 Features
- **Driver & Vehicle Registration**  
  Register drivers and link them to vehicles and routes.

- **Queue Management**  
  Automated slot allocation and scheduling of driver departures.

- **Passenger Booking**  
  Long‑distance booking system with walk‑in and pre‑booking support.

- **Payment Tracking**  
  Integrated ticket generation and payment processing modules to minimize cash handling errors.

- **Admin Dashboard**  
  Monitor taxi availability, trips, and busiest times.

---

## 🗄️ Database Structure
| Table        | Key Fields                                                                 |
|--------------|----------------------------------------------------------------------------|
| Drivers      | driver_id, name, license_no, phone                                         |
| Vehicles     | vehicle_id, plate_no, capacity, route_id, driver_id                        |
| Routes       | route_id, start_point, end_point, fare                                     |
| Passengers   | passenger_id, name, phone, booking_id                                      |
| Bookings     | booking_id, passenger_id, vehicle_id, time, payment_status                 |
| Payments     | payment_id, booking_id, amount, method, timestamp                          |
| Queue        | queue_id, vehicle_id, position, status (waiting, departed, arrived)        |

---

## 🛠️ Tools & Technologies
- **Languages & Frameworks:** C#, ASP.NET  
- **Database:** SQL Server  
- **IDE:** Visual Studio 2022  
- **Testing & API:** Postman  
- **Version Control:** Git  

---

## 🚦 Workflow
1. Passenger arrives → enters queue.  
2. System checks next available taxi on route.  
3. Passenger assigned → booking created.  
4. Ticket generated & payment processed.  
5. Taxi departs → queue updates.  

---

## 📂 Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Alwande792/TaxiRank.git
