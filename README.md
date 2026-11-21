# Wine Store Management System

A desktop application for managing a wine store: customers, products, sales (promotions) and orders.
Built with **C# and .NET 8** as a layered (three-tier) solution: a WinForms user interface, a business logic layer, and a data access layer with interchangeable implementations.

<!-- Add 2-3 screenshots here, e.g.: ![Order screen](docs/order-screen.png) -->

## Features

- Manage customers, products and sales (promotions)
- Build an order: add and remove products, with quantity validation against the available stock
- Automatic price calculation with promotions, including bundle deals (a set quantity at a special price, with the remaining units at the regular price)
- Stock is updated when an order is completed
- Two data storage options: in-memory and XML files
- Dedicated exceptions for business-logic and data-access errors

## Architecture

The solution follows a three-tier structure. Each layer talks to the next one only through interfaces.

```
WinFormsUI  ──►  BL  ──►  DalFacade (IDal, ICrud<T>, DO models)  ◄──  DalList / DalXML
 (UI layer)   (business     (data access contracts)                  (data access
               logic)                                                  implementations)
```

| Project | Responsibility |
|---|---|
| `WinFormsUI` | WinForms user interface. Works with the business layer through `IBl`. |
| `BL` | Business logic, business objects (BO), BO ↔ DO conversion, order and promotion calculations. |
| `DalFacade` | Data access contracts: `IDal`, `ICrud<T>`, the data objects (DO), the DAL factory and its configuration. |
| `DalList` | In-memory data access implementation based on `List<T>`. |
| `DalXML` | Data access implementation that stores data in XML files. |
| `BlTest` | Console program for exercising the business layer, including an automatic scenario run. |
| `DalTest` | Console program for exercising CRUD operations of the data layer. |

### Design highlights

- **Separation of models:** business objects (`BO`) are separate from data objects (`DO`), with explicit conversion between them.
- **Interfaces and abstraction:** `IBl` and `IDal` expose the layers, and a generic `ICrud<T>` defines the shared CRUD contract.
- **Factory pattern:** `BlApi.Factory` and `DalApi.Factory` create the business and data layer instances. The DAL implementation is chosen from a configuration file and loaded with reflection.
- **Singleton pattern:** the DAL implementations are exposed as single instances.
- **LINQ and generics** for queries and filtering, and **XML** persistence using `XElement` and `XmlSerializer`.

## Getting Started

**Prerequisites**

- Windows (WinForms)
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022 or later (recommended)

**Run the application**

1. Clone the repository.
2. Open the `.sln` file in the repository root.
3. Set `WinFormsUI` as the startup project and run it.

**Choose the data layer**

The data access implementation is selected in `xml/dal-config.xml`:

```xml
<dal>list</dal>   <!-- "list" for in-memory, "xml" for XML files -->
```

## Testing

The solution includes two console test programs:

- `BlTest` runs the business layer interactively, and also has an automatic mode that walks through an order scenario: creating a product, a customer and a promotion, ordering a bundle, reducing and removing products, checking the price calculation, the stock update, and ordering more than the available stock.
- `DalTest` exercises Create, Read, Update and Delete operations for customers, products and sales.

## Known Limitations

- The application is designed for a single user: there is no concurrency control (locking or transactions) around order completion and stock updates.
- Testing is done with console programs, not with an automated unit testing framework.

## Possible Improvements

- Add automated unit tests (xUnit or NUnit) with a fake data layer.
- Use constructor-based dependency injection instead of static factories.
- Add transactional order completion, so a failed order does not leave partial stock updates.

## Author

**Tzili Wilensky** – Software Developer
