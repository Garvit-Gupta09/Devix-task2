# DVX Bike Showroom & Service Management System (C# / .NET)

A console-based application for managing a bike showroom's inventory and its
post-sale service/maintenance records. Every bike gets a unique, auto-generated
**Bike ID** (format `DVX-XXX`) that is used as the primary reference key across
the showroom, sales, and service modules.

## Features

- **Auto-generated unique Bike ID** for every new bike, in the format `DVX-001`,
  `DVX-002`, `DVX-003`, ... (auto-incremented from the highest existing ID)
- **Add New Bike**: model, brand, color, price, year, fuel type, engine capacity
- **View All Available Bikes**: full details of every bike still in inventory
- **Search Bike** by ID, model, or brand (partial match on model/brand)
- **Mark Bike as Sold**: removes it from "available" inventory and logs the
  transaction to `sales.txt`
- **Service Module**: log a service entry against a Bike ID (issue, service
  date, cost, mechanic name)
- **Service History**: view the complete service history for any Bike ID,
  with total visits and total cost
- **Daily / Monthly Service Reports**: aggregated service report for the
  current day or current month, with total services and total revenue
- **Persistent storage** in three separate text files: `bikes.txt`,
  `sales.txt`, `service.txt`
- **Admin login** (simple username/password) required before any management
  feature can be accessed
- Graceful handling of invalid input, missing files, and malformed data lines

## Project Structure

```
BikeShowroom/
├── Program.cs            # Menu, admin login, and all feature logic
├── Models.cs              # Bike, SaleRecord, ServiceRecord classes
├── DataStore.cs           # All file read/write logic
├── BikeShowroom.csproj    # .NET project file
├── bikes.txt              # Seeded with 3 sample bikes (editable/extendable)
├── sales.txt               # Created automatically when a bike is sold
├── service.txt             # Created automatically when a service is logged
└── README.md
```

## Requirements

- [.NET SDK 8.0](https://dotnet.microsoft.com/download) or later

## How to Run

```bash
cd BikeShowroom
dotnet run
```

### Default Admin Credentials

```
Username: admin
Password: admin123
```

You get **3 attempts** to log in correctly before the program exits. You can
change these credentials by editing the `AdminUsername` and `AdminPassword`
constants near the top of `Program.cs`.

## Main Menu

```
1. Add New Bike
2. View All Available Bikes
3. Search Bike (ID / Model / Brand)
4. Mark Bike as Sold
5. Add Service Entry
6. View Service History by Bike ID
7. Generate Daily Service Report
8. Generate Monthly Service Report
9. Exit
```

## Data File Formats

All files are pipe-delimited (`|`) text files, one record per line.

### `bikes.txt`

```
BikeID|Model|Brand|Color|Price|Year|FuelType|EngineCapacity|Status
```

Example:
```
DVX-001|Pulsar NS200|Bajaj|Black|145000.00|2024|Petrol|200cc|Available
```

`Status` is either `Available` or `Sold`.

### `sales.txt`

```
BikeID|Model|Brand|Price|SaleDate
```

Example:
```
DVX-002|Activa 6G|Honda|85000.00|2026-07-23 14:05:32
```

A new line is appended here every time a bike is marked as Sold.

### `service.txt`

```
BikeID|Issue|ServiceDate|Cost|MechanicName
```

Example:
```
DVX-001|Engine oil change and brake check|2026-07-20|1200.00|Ramesh Kumar
```

## Bike ID Logic

- On startup, the app scans `bikes.txt` for the highest existing numeric
  suffix among IDs in the `DVX-XXX` format.
- The next bike gets `DVX-(max+1)`, zero-padded to 3 digits (e.g. `DVX-004`).
- If the count ever exceeds 999, IDs naturally grow to 4+ digits
  (e.g. `DVX-1000`) rather than breaking.
- This same ID is used as the foreign-key reference in both `sales.txt` and
  `service.txt`, so a bike's full sales/service history can always be traced
  back through its ID.

## Error Handling Covered

- Invalid admin login → re-prompted, max 3 attempts before exit
- Missing/empty `bikes.txt`, `sales.txt`, or `service.txt` → treated as an
  empty dataset, no crash
- Malformed lines in data files → skipped individually with a warning
- Empty required fields (model, brand, color, mechanic name, etc.) →
  re-prompted until valid
- Invalid numeric input (price, cost, year) → re-prompted until a valid
  non-negative number / valid year is entered
- Invalid date input for service date → re-prompted, or defaults to today's
  date if left blank
- Marking a non-existent Bike ID as sold, searching with an empty term, or
  logging a service entry against an unknown Bike ID → clear error message,
  no crash
- File write failures (e.g. permissions) → caught and reported without
  crashing the app

## Notes

- `bikes.txt` ships with 3 sample bikes (`DVX-001`–`DVX-003`) so you can try
  Search, Mark as Sold, and the Service module immediately. Delete these
  lines if you want to start from a clean inventory.
- `sales.txt` and `service.txt` are append-only — they build a permanent,
  growing history and are never overwritten by the app (only `bikes.txt` is
  rewritten in full, to update a bike's status when it's sold).
