# Project Architecture
Pingie follows a **modular architecture**, separating concerns into distinct .NET projects. Three `dontet-9` class libraries and the main maui `dotnet-9-android` project.

## Projects Overview

 Project | Purpose | Key Components |
|--------|---------|----------------|
|**Data**| Handles data access and persistence. | Database context, migrations, models, repositories.|
|**Application**| Contains the business logic and application services. | Services, business rules, and application-specific logic.|
|**Pingie**| The MAUI project for the user interface and platform-specific code. | Views, ViewModels, resources, platform integrations. |
|**Shared**| Shared resources, utilities, and contracts used across all projects. | Constants, enums, interfaces, extensions, and cross-cutting utilities.|

## Project Dependencies

- **Data** only references **Shared**
- **Application** depends on **Data** (models, data access) and **Shared**
- **Pingie** references all the projects. It depends on **Data** (for models) and **Application** (business logic) and **Shared**
- **Shared** has no dependencies and is referenced by all other projects.

## Data Flow

1. **UI Layer (Pingie):** Handles user interactions and displays data.
2. **Application Layer:** Processes business logic and coordinates between the UI and data layers.
3. **Data Layer:** Manages data persistence and retrieval.
4. **Shared Layer:** Provides common resources and utilities to all layers.

## Technologies and Libraries

- **.NET MAUI:** For cross-platform UI development.
- **Maui Community Toolkit:** Extends .NET MAUI with additional features, such as detecting long presses and animations.
- **Sqlite:** Lightweight, embedded database for local data storage.
- **Entity Framework Core:** Object-relational mapping (ORM) for data access and management in the **Data** project.
- **Dependency Injection:** Used across projects for loose coupling and testability.
- **SkiaSharp:** Rendering and dynamically modifying SVG images for a rich visual experience.
- **MopUps:** Creating highly customizable, responsive pop-up windows for user interactions.