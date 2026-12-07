# On Track – Metro Rail Service

A menu-driven metro route and ticket booking system developed in C++11 as an Object-Oriented Programming course project. The end-semester version extends the original single-route application into a multi-line metro network inspired by Chennai Metro.

## Features

- 25 unique stations across three bidirectional metro lines.
- Shared interchange stations with unique station IDs.
- Breadth-First Search (BFS) to find a route with the fewest station-to-station steps.
- Automatic identification of line changes and intermediate stops.
- Counter paper and eligible digital ticket options.
- Automatic fare calculation and a 20% digital ticket discount.
- Ticket generation, unique ticket IDs and booking history for the current session.
- Input validation and exception handling.

## Metro Network

| Line | Route endpoints | Stations on line |
| --- | --- | ---: |
| Blue | Wimco Nagar Depot – Airport | 12 |
| Green | Chennai Central – St. Thomas Mount | 9 |
| Yellow | Poonamallee Bypass – Vadapalani | 7 |

Interchanges: Chennai Central and Alandur (Blue/Green); Vadapalani (Green/Yellow). Shared stations are counted only once in the 25 unique stations. The network represents the selected routes in the project, not a live or complete metro map.

## Object-Oriented Concepts Used

| Concept | Mapping to code |
| --- | --- |
| Classes and objects | `Station`, `Route`, `Metro`, `Ticket`, `MetroService` and metro line classes. |
| Encapsulation | Private data members and public access methods. |
| Abstraction | Abstract `MetroLine` class with pure virtual `get_line_name()` and `configure_route()`. |
| Constructors | Default and parameterized constructors initialize objects. |
| Destructor and dynamic memory | `Route` allocates and releases its station pointer array; `MetroLine` has a virtual destructor. |
| Copy constructor and assignment operator | `Route` copies its pointer array into independent storage while retaining references to shared stations. |
| Operator overloading | Stream insertion and station extraction operators. |
| Composition / has-a relationship | `MetroService` contains stations, line objects, a metro and tickets; `MetroLine` contains a `Route`. |
| Inheritance | `BlueLine`, `GreenLine` and `YellowLine` derive from `MetroLine`. |
| Polymorphism | Virtual functions are called through `MetroLine` pointers at runtime. |

## Fare Calculation

- Counter paper fare = INR 20 + INR 5 × number of intermediate stops.
- Eligible digital fare = 80% of the counter paper fare.

| Intermediate stops | Counter paper | Eligible digital |
| ---: | ---: | ---: |
| 0 | INR 20 | INR 16 |
| 2 | INR 30 | INR 24 |
| 5 | INR 45 | INR 36 |

Same-station and adjacent-station journeys have zero intermediate stops.

## Build and Run

Requirements: a C++11-compatible compiler (such as g++) and a terminal.

From the project directory, compile using:

```sh
g++ -std=c++11 -Wall -Wextra -Wpedantic Station.cpp Route.cpp Metro.cpp MetroLine.cpp BlueLine.cpp GreenLine.cpp YellowLine.cpp Ticket.cpp MetroService.cpp main.cpp -o OnTrack.exe
```

Linux/macOS or Git Bash:

```sh
./OnTrack.exe
```

Windows PowerShell:

```powershell
.\OnTrack.exe
```

## Application Menu

```text
===== On Track =====
1. View stations
2. View metro lines
3. View metro service
4. Book a ticket
5. Display booked tickets
0. Exit
```

To book a ticket, select option 4, enter the source and destination station IDs, select the ticket type, and enter the passenger name. Select option 5 to view booked tickets.

## Project Structure

| Files | Responsibility |
| --- | --- |
| `Station.h`, `Station.cpp` | Station information and validation |
| `Route.h`, `Route.cpp` | Route storage and station lookup |
| `MetroLine.h`, `MetroLine.cpp` | Abstract metro line interface |
| `BlueLine.*`, `GreenLine.*`, `YellowLine.*` | Individual line configurations |
| `Metro.h`, `Metro.cpp` | Service information and fare calculation |
| `Ticket.h`, `Ticket.cpp` | Ticket data and formatted output |
| `MetroService.h`, `MetroService.cpp` | Menu, BFS route finding and booking management |
| `main.cpp` | Application entry point and exception handling |

## Current Limitations

- Console-based application with a predefined network.
- Up to 100 tickets per session, with ticket IDs starting at 1001.
- Ticket records are not retained after the application exits.
- Digital ticketing is simulated; no payment gateway, database or live metro integration is provided.

## Team 33

Object-Oriented Programming — Course Code: 25CS2001

- CS25B1038 — Nithilan B
- CS25B1035 — Sam Thomas
- CS25B1046 — Gokulakrishnan L
- CS25B1040 — Akassh SN
