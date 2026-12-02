# Enterprise Hotel Booking and Billing System

A Python command-line project modelling hotel rooms, guests, bookings, add-on services, pricing strategies, and payment methods.

## Overview

The implementation defines standard, deluxe, and suite room types; stores guest and booking objects in a hotel manager; calculates booking totals from room duration and services; and demonstrates interchangeable pricing and payment strategy classes.

## Features represented in the code

- Add room inventory and register guests.
- Create bookings when rooms are available.
- Attach additional services to a booking.
- Calculate a booking total using a pricing strategy.
- Demonstrate card, UPI, and cash payment classes.
- Cancel bookings and list stored bookings.

## Technologies

- Python 3
- Abstract base classes
- Object-oriented programming
- Strategy pattern
- In-memory dictionaries and lists

## Project structure

```text
.
├── main.py
└── Enterprise-hotel-booking-and-billing-system/
```

The nested directory is present in the repository; inspect it for any additional project material.

## Run

```bash
python main.py
```

Use the terminal menu to register rooms and guests, create bookings, add services, process payments, and inspect bookings.

## Current limitations

This is a local learning project, not a production hotel platform. Data is stored in memory, payment classes print simulated payment messages, and booking cancellation/status handling needs further validation. There is no database, web API, authentication, or automated test suite established by the inspected entry point.

## Suggested next steps

- Validate booking IDs, room availability, stay duration, and cancellation transitions.
- Correct cancellation/refund behaviour and room availability restoration.
- Add persistent storage and a service/API layer.
- Add automated tests for pricing strategies and booking lifecycles.
- Add dependency and configuration documentation if external packages are introduced.

## Learning outcomes

Domain modelling, abstract classes, composition, pricing/payment strategies, and state transitions.