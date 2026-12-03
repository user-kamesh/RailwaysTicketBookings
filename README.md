Railway Ticket Reservation System

A menu-driven console application in C for managing railway trains, passenger registrations, ticket bookings, seat modifications, cancellations, waiting lists, and reservation history. Built as a mini project for **IT23302 — Data Structures**.

Table of Contents

[Features](#features)
[Data Structures Used](#data-structures-used)
[Repository Structure](#repository-structure)
[Getting Started](#getting-started)
[Usage & Menu Overview](#usage--menu-overview)
[Sample Run](#sample-run)
[Notes & Limitations](#notes--limitations)
[Team](#team)


Features

->**Train Management**: Add trains with duplicate-number checking, search by train number or source/destination route, and view all trains with live seat counts.
->**Passenger Management**: Register passengers with unique IDs, search by ID, and list all registered passengers.
-> **Ticket Reservation & Auto-Waitlisting**: Book seats with automatic PNR generation (starting at `1001`) and lowest-available seat allocation; automatically places passengers on the waiting list when a train is full.
-> **Modify Reservation**: Change seat numbers within the same train (with occupancy and bounds checks) or transfer a booking to another train with available seats.
-> **Smart Cancellation & Auto-Promotion**: Cancel tickets by PNR, record them in cancellation history, and automatically assign the freed seat to the first waiting passenger for that train.
-> **Seat Availability & Reporting**: Check real-time seat availability for any train, inspect waiting list queue/count, view current bookings and cancelled tickets, or print all system records at once.


Data Structures Used

All records are managed dynamically in memory using five core data structures implemented in [`rail.c`](rail.c):

 Data Structure              Struct                Role in System 
                
|**Circular Linked List**  | `struct train`     | Stores train records (`no`, `name`, `src`, `dest`, `total`, `avail`) for cyclic traversal and route/number lookups. |
| **Singly Linked List**    | `struct passenger` | Stores registered passengers (`id`, `name`, `age`, `gender`) with duplicate-ID validation. |
| **Doubly Linked List**    | `struct ticket`    | Stores active bookings (`pnr`, `pid`, `tno`, `seat`) allowing bidirectional traversal and direct pointer relinking on cancellation. |
| **Queue (FIFO)**          | `struct wait`      | Manages waitlisted passengers (`pid`, `tno`) when a train is full and promotes the earliest match for a train when a ticket is cancelled. |
| **Stack (LIFO)**          | `struct cancel`    | Tracks cancelled ticket records (`pnr`, `pid`, `tno`, `seat`) so the most recent cancellations appear first in history. |

---

## Repository Structure

```text
Ticket-Reservation-System/
├── railcode.c       # Complete C source code implementing all menus and data structures
└── README.md        # Project documentation
```

---

## Getting Started

### Prerequisites

- A standard C compiler such as `gcc` or `clang` (uses only standard C headers: `<stdio.h>`, `<stdlib.h>`, `<string.h>`).

### Compile & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/kathir-ceg/Ticket-Reservation-System.git
   cd Ticket-Reservation-System
   ```

2. **Compile the program**
   - **Linux / macOS:**
     ```bash
     gcc rail.c -o rail
     ./rail
     ```
   - **Windows (MinGW / GCC):**
     ```powershell
     gcc rail.c -o rail.exe
     .\rail.exe
     ```

---

## Usage & Menu Overview

Upon launching, the application presents the main menu:

```text
===== RAILWAY TICKET RESERVATION SYSTEM =====
1.Train Management
2.Passenger Management
3.Ticket Reservation
4.Modify Reservation
5.Ticket Cancellation
6.Seat Availability
7.Waiting List Management
8.Reservation History
9.Display All Records
10.Exit
```

 Option                        | Sub-options / Functionality |

 **1. Train Management**        | Add train, Search by number, Search by route, Display trains
 **2. Passenger Management**    | Add passenger, Search passenger, Display passengers 
 **3. Ticket Reservation**      | Book a ticket for a registered passenger & train (or enqueue to waiting list if full) 
 **4. Modify Reservation**      | Change seat on the same train, or switch to another train by PNR 
 **5. Ticket Cancellation**     | Cancel by PNR, push to cancellation stack, and auto-promote matching waitlisted passenger 
 **6. Seat Availability**       | Display total and available seats for a train number 
 **7. Waiting List Management** | Display waiting list entries, Count total waiting passengers 
 **8. Reservation History**     | View current bookings or cancelled tickets (LIFO order) 
 **9. Display All Records**     | Print trains, passengers, bookings, waiting list, and cancelled tickets 
 **10. Exit**                   | Exit the application 



## Sample Run

Assuming **Train `101`** (2 total seats) and **Passengers `10`, `11`, and `12`** have been added via Options `1` and `2`, the third booking is waitlisted and then automatically promoted when PNR `1001` is cancelled:

```text
===== RAILWAY TICKET RESERVATION SYSTEM =====
1.Train Management
2.Passenger Management
3.Ticket Reservation
4.Modify Reservation
5.Ticket Cancellation
6.Seat Availability
7.Waiting List Management
8.Reservation History
9.Display All Records
10.Exit

Enter your choice: 3
Passenger id: 10
Train number: 101
Ticket booked. PNR 1001, Seat 1

Enter your choice: 3
Passenger id: 11
Train number: 101
Ticket booked. PNR 1002, Seat 2

Enter your choice: 3
Passenger id: 12
Train number: 101
Seats full. Added to waiting list

Enter your choice: 6
Train number: 101
Total seats 2, Available 0

Enter your choice: 5
PNR: 1001
Ticket cancelled
Waiting passenger 12 got the seat. PNR 1003, Seat 1

Enter your choice: 8

1.Current bookings
2.Cancelled tickets
3.Back
Choice: 2
PNR     Passenger       Train   Seat
1001    10              101     1
```

---

## Notes & Limitations

- **Single-word string inputs**: Train names, source/destination names, and passenger names are read with `scanf("%s", ...)`, so avoid spaces (e.g., use `Chennai_Express` instead of `Chennai Express`).
- **In-memory storage**: All trains, passengers, tickets, waiting list entries, and cancellation logs reside in RAM for the duration of the run and are not persisted to disk.
- **Prerequisites before booking**: Both the passenger ID and train number must be registered before booking a ticket.


