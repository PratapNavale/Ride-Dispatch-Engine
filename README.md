--Ride Dispatch Engine
A Java console application modeling core ride-hailing dispatch workflows using object-oriented design. It captures pickup and dropoff coordinates, computes geographic distance with the Haversine formula, estimates trip fares with wait-time support, verifies rider wallet balances, and manages driver availability across a ride lifecycle.

--Core Classes & OOP Design
Location (Encapsulation & Geo Math): Stores and validates area names, latitudes (-90.0 to 90.0), and longitudes (-180.0 to 180.0), and calculates point-to-point distance in kilometers using the Haversine formula (distanceTo).
Vehicle & Bike (Abstraction, Inheritance & Polymorphism): Vehicle defines shared vehicle attributes (licensePlate, modelName, seatCapacity, baseFare, perKmRate, perMinRate), guards against invalid values, and provides overloaded estimateFare methods (distance-only and distance-plus-wait-time) alongside an abstract getVehicleType() method. Bike extends Vehicle, caps seat capacity between 1 and 2, and tracks helmet availability.
Rider (State & Balance Guardrails): Manages rider identity, wallet balance, and membership tier, with safe balance checks (hasSufficientBalance) and deductions (deductAmount).
Driver (Availability & Vehicle Assignment): Tracks driver details, assigned Vehicle, and availability state (markBusy / markAvailable), requiring an assigned vehicle before marking a driver available.
Main (Dispatch Flow): Prompts for pickup and dropoff locations, prints distance and estimated fare, checks driver availability and rider funds, deducts the fare, starts the ride, and returns the driver to available status upon completion.

--Tech Stack
Language: Java (java.util.*, standard math & I/O)
Paradigm: Object-Oriented Programming (OOP)
