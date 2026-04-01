# Smart Parking Lot System

## Overview

This project is a low-level design of a smart parking lot system built using object-oriented principles.
It handles vehicle parking, spot allocation, ticket generation, and fee calculation in a multi-floor parking setup.

---

## Problem Description

The system simulates a real-world parking lot where vehicles enter, get assigned a parking spot based on availability, and are charged based on the duration of their stay.

---

## Features

* Vehicle entry and exit handling
* Parking spot allocation based on vehicle type
* Ticket generation with entry time
* Parking fee calculation during exit
* Real-time update of parking spot availability

---

## Key Components

* **Vehicle** – Represents a vehicle with type and license number
* **ParkingSpot** – Represents a parking space with type and occupancy status
* **ParkingFloor** – Contains and manages parking spots
* **ParkingLot** – Central class that manages floors, tickets, and operations
* **ParkingTicket** – Stores entry details and is used during exit
* **EntryPanel / ExitPanel** – Handle vehicle entry and exit operations

---

## Design Highlights

* **Strategy Pattern**
  Used to support different parking spot allocation strategies (e.g., nearest available, random)

* **Factory Pattern**
  Used for creating parking spots and payment processors

* **Builder Pattern**
  Used to configure and initialize the parking lot with different components

* **Interfaces & Abstraction**
  Interfaces like `IParkingLot`, `IParkingFloor`, and `IParkingSpot` help in keeping the design modular

---

## System Flow

### Entry Flow

1. Vehicle arrives at entry panel
2. Parking strategy is used to find an available spot
3. Spot is assigned and marked occupied
4. Parking ticket is generated

---

### Exit Flow

1. Vehicle provides ticket at exit panel
2. Entry details are fetched
3. Parking duration is calculated
4. Fee is calculated
5. Payment is processed
6. Spot is freed and becomes available

---

## Class Diagram

The following diagram represents the structure of the system:

![Class Diagram](./img.png)

---

## Fee Calculation

Parking cost is calculated based on duration using configurable rates defined in the system.

---

## Improvements / Future Scope

* Better optimization for spot allocation
* Concurrency handling for multiple simultaneous entries/exits
* Reservation system for advance booking
* Dynamic pricing based on demand

---

## Summary

This project demonstrates a structured approach to solving a real-world problem using clean object-oriented design and commonly used design patterns.
