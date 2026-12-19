# Hotel Reservation System

I built this hotel booking web app at Saint Jean Ingénieur (`cm.sji`) to practice building a full Spring Boot application with separate views for clients, hotel owners, and admins, plus Stripe checkout and JWT-backed API endpoints.

## What it does

- **Client area (`/client/home`):** browse hotels, filter by location/availability/price/amenities, read reviews, and book rooms.
- **Owner area (`/owner`):** manage hotel details, room types, photos, and bookings.
- **Admin area (`/admin/home`):** oversee users, hotels, and bookings.
- **Auth:** registration, login, and role-based access (`Admin`, `Hotel Owner`, `Client`) with JWT.
- **Payments and email:** Stripe integration (plus a simulated option for testing) and SMTP confirmation emails.
- **API docs:** Swagger UI at `/swagger-ui` and OpenAPI JSON at `/api-docs` while running.

Note: `application.locales` lists `en,fr,es,de,zh`, but the message bundles aren't written yet.

## Stack

Java 21, Spring Boot 3.2.5 (packaged as a WAR), Thymeleaf, MySQL 8+ (or MariaDB), Stripe SDK, springdoc OpenAPI, and Maven (wrapper included).

## Run it locally

You need JDK 21 and MySQL 8+ (or MariaDB).

```bash
git clone https://github.com/NinjaShadowBoy/Hotel-Reservation-System-with-Spring-Boot.git
cd Hotel-Reservation-System-with-Spring-Boot
chmod +x mvnw
```

Create the database and optionally load the sample data and photos:

```sql
CREATE DATABASE hotel_reservation;
```

```bash
mysql -u root -p hotel_reservation < hotel_reservation_mock_data.sql
unzip uploads.zip      # creates uploads/hotelphotos and uploads/roomphotos
```

(`mock_data_sql.sql` is an older, smaller dump; `passwords.txt` lists its plain-text sample passwords.)

Update `src/main/resources/application.properties` if your setup differs from the defaults (`root` / `root` on `localhost:3306/hotel_reservation`):

- Database: `spring.datasource.url`, `username`, `password`
- Mail: `spring.mail.host`, `port`, `username`, `password`
- Stripe: `stripe.secret.server.key`, `stripe.webhook.secret`
- Uploads: `hotelphoto.upload.dir`, `roomphoto.upload.dir`

Then start the app:

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080` (redirects to `/client/home`). Hibernate updates the schema automatically (`ddl-auto=update`).

To test Stripe webhooks locally, use the Stripe CLI (or run `./start-stripe-listener.sh`):

```bash
stripe login
stripe listen --forward-to localhost:8080/api/stripe/webhook
```

To build a WAR instead: `./mvnw clean package` produces `target/hotel-reservation-0.0.1-SNAPSHOT.war`.

## Layout

```text
src/main/java/cm/sji/hotel_reservation/
├── config/           security, JWT, CORS, exception handling
├── controllers/api/  REST endpoints
├── controllers/view/ Thymeleaf controllers (client, owner, admin)
├── dtos/             request/response objects
├── entities/         JPA entities
├── repositories/     Spring Data repositories
└── services/         business logic
src/main/resources/templates/  admin, client, owner, and email views
```
