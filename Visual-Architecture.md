Pingie follows a **single-page architecture** with a dynamic layout. The UI is divided into two main components:

1. **[Navigation Bar](Navigation-Bar):** A persistent component at the top of the app that adapts its content based on user context.
2. **[Content Area](Content-Area):** The main section where dynamic content is loaded seamlessly.

## Custom Navigation System

Due to the **single-page architecture**, the default navigation is replaced with a **custom navigation system**. This system includes:

- **Custom Navigation Stack:** Manages content views within the app.
- **Navigation Service:** Handles navigation operations and maintains the navigation stack.
- **Custom Routes:** Routes can be created by adding new functions to the `NavigationService`.