# Animal Adoption Web Application

A web-based animal adoption platform developed using C# and ASP.NET MVC. The application provides a user-friendly interface for browsing animals available for adoption and includes a dedicated administrative panel for managing website content.

The system separates regular user and administrator access through independent login interfaces and database records, ensuring that administrative operations remain restricted to authorized administrators.

## Screenshots

### Public Website

The homepage provides access to the platform's animal adoption features.

![Homepage](docs/images/homepage.png)

### Animal Adoption Listings

Users can browse animals available for adoption.

![Animal Listings](docs/images/animal-listings.png)

### Animal Details

Users can view detailed information about animals listed on the platform.

![Animal Details](docs/images/animal-details.png)

### Administrative Panel

The application includes a separate administrative interface for managing website content without requiring direct developer intervention for routine updates.

![Admin Panel](docs/images/admin-panel.png)

### Animal Management

Administrators can manage animal adoption listings through the administrative panel.

![Animal Management](docs/images/admin-animal-management.png)

## Features

- Animal adoption listings
- Animal detail pages
- Separate login interfaces for administrators and regular users
- Separate database records for administrators and regular users
- Restricted access to the administrative panel
- Administrative animal management
- Product management
- Pet Shop section
- Animal care information pages
- User messaging functionality
- Public website redirection from the administrative panel

## Authentication and Access Control

The application provides separate authentication interfaces for administrators and regular users.

- **Separate Login Interfaces:** Administrators and regular users access the application through different login pages.
- **Separate Database Records:** Administrator and regular-user information is stored separately in the database.
- **Access Separation:** Regular users cannot access the administrative panel.
- **Administrative Access:** Administrators can access website management features through the dedicated admin login page.

## Administrative Panel

The administrative panel enables authorized administrators to manage website content independently.

It provides management functionality for animal listings and products, allowing routine content updates without requiring developer intervention.

The panel also includes a link to navigate to the public-facing website.

## Technologies Used

- **Programming Language:** C#
- **Framework:** ASP.NET MVC 5
- **Platform:** .NET Framework 4.8
- **ORM:** Entity Framework 6
- **Database:** Microsoft SQL Server
- **Architecture:** Layered Architecture
- **Data Access:** Generic Repository Pattern
- **Validation:** FluentValidation
- **Dependency Injection:** Ninject
- **Frontend:** HTML, CSS, JavaScript

## Architecture

The application follows a layered architecture to separate responsibilities and improve maintainability.

- **Presentation Layer:** Handles user interaction through MVC controllers and views.
- **Business Layer:** Contains business logic and validation operations.
- **Data Access Layer:** Handles database operations using the repository pattern.
- **Entity Layer:** Contains application entities and data models.
