# ObjectWorks

**A Java desktop application for hotel and reservation management, built with JavaFX, MySQL, and JPA/Hibernate.**

ObjectWorks is a team academic project developed during the Cross-Platform Application Development (DAM) programme at UOC. It combines object-oriented modelling, relational persistence, application architecture, and an event-driven desktop interface.

The current entry point launches the **JavaFX interface with JPA/Hibernate persistence**. Earlier console views and JDBC implementations remain in the repository as part of the project's progression.

## Features

| Module | Functionality |
| --- | --- |
| Clients | List, search, create, update, and delete clients where relationship constraints permit; view their reservations |
| Hotels | List, filter by city, create, update, and delete hotels where permitted; inspect their rooms |
| Rooms | Browse rooms and filter by hotel, category, capacity, or availability for selected dates |
| Reservations | List, create, edit, and cancel reservations; associate multiple rooms with a booking |
| Reservation queries | Search by client DNI, hotel, check-in date, check-out date, or status |

Reservation handling checks dates, guest capacity, room availability, and booking status. Cancelling a confirmed reservation preserves it in the history with status `CANCELADA` rather than deleting the record.

The interface, domain identifiers, and application messages are currently in Spanish.

## Technology stack

Versions declared in [`pom.xml`](pom.xml):

| Component | Version / role |
| --- | --- |
| Java | JDK 25; compiler source, target, and release are set to `25` |
| JavaFX | `25.0.5`; controls and FXML |
| Hibernate ORM | `6.6.40.Final`; JPA implementation |
| Jakarta Persistence | `3.1.0` |
| MySQL Connector/J | `9.1.0` |
| JUnit Jupiter | `5.14.0` |
| Maven | Dependency management, build, and test execution |

Use **MySQL 8.x** and an installed Maven CLI. Maven downloads the declared JavaFX dependencies; the Maven launch workflow does not require manually attaching a separate JavaFX SDK.

## Getting started

### 1. Clone and check Java

```shell
git clone https://github.com/SagueLL/ObjectWorks.git
cd ObjectWorks
java -version
mvn -version
```

Both Java and the runtime reported by Maven must use **JDK 25**. In IntelliJ IDEA, also set the Project SDK and Maven runner/importer JDK to 25, then reload Maven.

### 2. Initialise a local development database

**The bootstrap script starts with `DROP DATABASE IF EXISTS objectworks`. Running it deletes and recreates that database. Use it only for a disposable development database.**

Start MySQL, connect with a user allowed to create the development schema, and execute [`sql/objectworks_bd.sql`](sql/objectworks_bd.sql).

In MySQL Workbench, open the script and execute it in full. Alternatively, start the MySQL command-line client from the repository root:

```shell
mysql -u root -p
```

Then run inside the MySQL client:

```sql
SOURCE sql/objectworks_bd.sql;
```

The script creates the database, tables, constraints, client and room procedures, and sample data: five clients, three hotels, five rooms per hotel, and two reservations with dates relative to the day the script runs.

[`sql/procedimientos_reservas.sql`](sql/procedimientos_reservas.sql) contains reservation procedures for the earlier JDBC implementation. Run it **after** the bootstrap script if exercising that implementation. The default JPA path does not require these reservation procedures.

### 3. Configure the database connection

Copy `db.properties.example` to `db.properties` in the repository root. In PowerShell:

```powershell
Copy-Item db.properties.example db.properties
```

Edit it to match your local connection:

```properties
db.url=jdbc:mysql://localhost:3306/objectworks?serverTimezone=Europe/Madrid
db.usuario=YOUR_MYSQL_USER
db.password=YOUR_MYSQL_PASSWORD
```

Keep the key **`db.usuario`**, which is the name expected by the application. The local `db.properties` file is excluded by `.gitignore`.

Run from the repository root: `JPAUtil` reads `db.properties` from the working directory. Hibernate's schema-generation setting is `none`, so it will not create the tables automatically.

### 4. Launch the desktop application

```shell
mvn compile javafx:run
```

Maven launches `objectworks.Main`, which opens JavaFX. The application checks its JPA database connection before opening the main window.

When using an IDE, open the project through `pom.xml` so Maven dependencies and resource directories are recognised.

## Try a reservation workflow

1. Open the clients module and note an existing client's DNI, or create a client.
2. Open reservations and enter the client's DNI, hotel, dates, and number of guests.
3. Search for available rooms and select one or more with enough total capacity.
4. Create the reservation and check the updated listing.
5. Select a confirmed reservation to edit its dates, guests, or rooms, or cancel it.
6. Use the queries module to find bookings by client, hotel, date, or status.

Changing the hotel or dates clears previous availability results; search again before selecting rooms. Only reservations in status `CONFIRMADA` can be edited or cancelled through the reservation interface.

## Architecture

The application separates views, controllers, domain objects, and persistence through MVC, DAO, and Factory patterns.

| Layer | Responsibility | Location |
| --- | --- | --- |
| JavaFX views | FXML event handling, form validation, and presentation | [`src/objectworks/vista/fx/`](src/objectworks/vista/fx/) |
| FXML resources | Screen layouts and UI bindings | [`src/main/resources/objectworks/vista/`](src/main/resources/objectworks/vista/) |
| Controllers | Coordinate operations through DAO interfaces | [`src/objectworks/controlador/`](src/objectworks/controlador/) |
| Domain model | Clients, hotels, room types, reservations, and business rules | [`src/objectworks/modelo/`](src/objectworks/modelo/) |
| DAO interfaces and factory | Persistence contracts and implementation selection | [`src/objectworks/modelo/dao/`](src/objectworks/modelo/dao/) |
| JPA implementation | EntityManager operations and transactions | [`src/objectworks/modelo/dao/jpa/`](src/objectworks/modelo/dao/jpa/) |
| JDBC implementation | SQL, stored-procedure calls, and JDBC transactions | [`src/objectworks/modelo/dao/mysql/`](src/objectworks/modelo/dao/mysql/) |

`App.java` selects `DAOFactory.JPA`. The JDBC factory is retained for the earlier implementation; there is no runtime persistence selector in the current UI.

The persistence unit is `objectworksPU`, configured in [`persistence.xml`](src/main/resources/META-INF/persistence.xml). `JPAUtil` supplies connection properties and manages a shared `EntityManagerFactory`.

### Data model

| Relationship | Mapping |
| --- | --- |
| Hotel to rooms | One hotel has many rooms |
| Client to reservations | A client can have multiple reservations |
| Hotel to reservations | Each reservation belongs to one hotel |
| Reservations to rooms | Many-to-many through `reserva_habitacion` |
| Room specialisation | `HabitacionEstandar`, `HabitacionSuperior`, and `Suite`, stored in one table using the category discriminator |

The database enforces foreign keys and business constraints. JPA reservation operations use transactions and pessimistic locking when changing bookings and checking selected rooms.

## Tests

Run the existing JUnit suite:

```shell
mvn test
```

| Test class | Scope | Requires MySQL? |
| --- | --- | --- |
| `ReservaTest` | Reservation price calculations and invalid dates | No |
| `DisponibilidadTest` | Room/date overlap rules, including same-day checkout and check-in | No |
| `JPAReservaTest` | Reservation lookups, status filtering, duplicate checks, and invalid client/hotel queries | Yes |

`JPAReservaTest` reads the database in `db.properties` without modifying records. Its connection assumption skips the class when a connection cannot be established. **Skipped database tests do not confirm that database integration works.**

Run only the model unit tests with:

```shell
mvn "-Dtest=ReservaTest,DisponibilidadTest" test
```

The academic source layout is retained: Java sources, including tests, live under `src/objectworks/`. The POM configures Surefire to discover tests in the compiled output.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `release version 25 not supported` or incompatible class version | Check `mvn -version`, `JAVA_HOME`, and the IDE's Maven JDK; use JDK 25 |
| Connection error at startup | Start MySQL and verify URL, credentials, and working directory |
| Missing database or tables | Run bootstrap SQL against the intended disposable development database; Hibernate does not create the schema |
| `db.properties` cannot be read | Place it beside `pom.xml` and launch from that directory |
| A JDBC reservation procedure is missing | Execute `sql/procedimientos_reservas.sql` after the bootstrap script |
| FXML resources cannot be found | Reload Maven, retain the declared resource directories, and use the Maven launch command |
| A client, hotel, or room cannot be deleted | Check related records and application/database constraints |

## Teamwork and personal contribution

ObjectWorks was developed collaboratively across the client, hotel, room, reservation, and integration modules. This repository represents the team's application.

[Lluís Sagué's](https://github.com/SagueLL) main contribution in the ORM and GUI stages focused on **reservation persistence with JPA/Hibernate and the JavaFX reservation interface**, including listing, creating, editing, and cancelling bookings, plus integration with the existing controllers and related entities.

The project demonstrates the progression from object-oriented modelling and JDBC persistence to ORM and a JavaFX desktop interface.

