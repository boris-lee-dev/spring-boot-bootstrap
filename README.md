# Spring Boot CRUD + Spring Security + Bootstrap

A web application for managing users and roles with authentication and authorization via Spring Security and a responsive user interface built with Bootstrap 5 and Thymeleaf.

## Technologies Used

- Java 17
- Spring Boot (Spring Web MVC, Spring Data JPA, Spring Security, Spring Validation)
- Thymeleaf
- Bootstrap 5 (CSS & JS Bundle via CDN)
- MySQL (`mysql-connector-j`)
- Maven

## Features

- Sign in (`/login`) and sign out (`/logout`) with role-based access control (`ROLE_ADMIN`, `ROLE_USER`).
- User profile page (`/user`) displaying account details and assigned roles.
- Admin panel (`/admin`, `/admin/new`):
  - view all users;
  - create a new user with validation (`OnCreate`) and role assignment;
  - edit an existing user in a modal dialog (`OnUpdate`) with optional password update;
  - delete a user via a confirmation modal dialog.

## UI & Bootstrap 5 Implementation

- **Responsive Layout & Grid:** Built with Bootstrap's fluid grid system (`container-fluid`, `row`, `col-md-2` sidebar navigation, `col-md-10` main content area) and top dark navigation bar (`navbar-dark bg-dark`).
- **Navigation & Tabs:** Role-based vertical pill navigation (`nav-pills`) in the sidebar and tabbed navigation (`nav-tabs`) in the admin panel to switch between **All Users** and **New User**.
- **Tables & Cards:** User lists and profile information are structured inside `card` components with `table-striped` and `table-hover` styling.
- **Forms & Validation:** Styled form controls (`form-control`, `form-select`, `form-check`) with server-side validation error feedback and a centered sign-in card on `/login`.
- **Interactive Modals:** Dynamic Bootstrap 5 modals (`modal fade`) powered by Bootstrap JS Bundle for inline user editing and deletion confirmation without leaving the main admin table.

## How to Run

1. Make sure **MySQL Server** is installed and running, and create the target database (for example, `crud_app_db`).
2. Configure database connection settings in `src/main/resources/application.properties` (URL, username, password, `spring.jpa.hibernate.ddl-auto`).
3. Run `SpringBootCrudApplication` from IntelliJ IDEA or execute in the terminal from the repository root:

   ```bash
   ./mvnw spring-boot:run