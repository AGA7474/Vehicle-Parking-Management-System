# Vehicle Parking Management System — Ahmed Gamal

A C# console application that runs a parking lot: register a vehicle, get the next free block of slots for its length, print a ticket, and calculate the fee when it leaves. Built as a .NET Framework console project to practise abstract classes, interfaces, generics and a singleton that actually earns its place.

- Portfolio: https://aga7474.github.io/
- LinkedIn: https://www.linkedin.com/in/ahmed-swe

## What it does

- **Vehicle types**: `Car`, `Bus`, `Motocycle` and `Truck`, all deriving from the abstract `Vehicle` with its own price and length.
- **Slot allocation**: a vehicle takes as many consecutive slots as its length, so the manager searches for a free range rather than a single slot.
- **Tickets**: every vehicle implements `IPrintable`, so it prints its own receipt with its ID, type, slots and fee.
- **Singleton manager**: `ParkingManager` uses a private constructor and `GetObject()`, and keeps the parked vehicles and the slot list in one place.
- **Generic add**: `AddVehicle<T>() where T : Vehicle, new()` creates and registers a vehicle without repeating the same code per type.
- **ID rollback**: if an add fails after the ID was taken, `RollbackId` puts the counter back so IDs stay contiguous.
- **Fees**: `CalcMoney(hours)` is virtual on `Vehicle` and returns `hours * Price`; the manager totals it on exit.
- **Input handling**: `int.TryParse` / `double.TryParse` on every prompt instead of exceptions.

## Tech

- C# / .NET Framework 4.7.2, console application
- Visual Studio (the project uses the classic .NET Framework project format, so `dotnet run` will not build it)

## Project structure

```
Vehicle parking Project/
  Program.cs          menus, user input, dashboard
  ParkingManager.cs   singleton, slot allocation, lookup dictionaries, fees
  Vehicle.cs          abstract base: Id, Price, Length, CalcMoney, IPrintable
  Car.cs / Bus.cs / Motocycle.cs / Truck.cs
  IPrintable.cs       Print() contract
```

## How to run

Requirements: Windows with Visual Studio 2019/2022 and the .NET Framework 4.7.2 targeting pack.

1. Clone the repository.
2. Open `Vehicle parking Project.sln` in Visual Studio.
3. Build, then press F5.
4. Use the menu to park a vehicle (choose the type, enter price per hour and length), print the status dashboard, and take a vehicle out to see the fee.

## Notes and limits

- State is in memory: closing the app clears the lot.
- The lot size is a constant in `ParkingManager` (`TotalArea = 100`); the allocation walks the slot list and takes the first free range that fits the vehicle's length, so it is first-fit, not an optimisation.
- The project name and folder keep the space in "Vehicle parking Project" from the original Visual Studio solution.
