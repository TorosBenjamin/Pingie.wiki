The **Content Area** serves as the persistent container for displaying different parts of the application. It is responsible for hosting the various *content pages* that represent individual sections or views of the app.

## Key Features

- **Persistent Container:** Always present within the app, dynamically loading content based on user interaction.
- **Context Preservation:** Avoids issues with lost binding context by using content views instead of traditional content pages.
- **Seamless Integration:** Ensures smooth transitions and consistent behavior across different features.

## Content Page

### Pages Overview

   Page Name                     | Description                                                                                     |
 |-------------------------------|-------------------------------------------------------------------------------------------------|
 | **Main Page**                 | Displays basic information about all devices and services, including name, IP address, hostname, URL, and current ping status (badge and text). |
 | **Device or Service Data Page** | Shows detailed information about a specific device or service, including ping interval and a graph of ping results. |
 | **Device or Service Edit/Create Page** | Allows users to edit existing devices or services or create new ones.                          |
 | **Device or Service Log Page** | Provides access to ping logs with search and filter functionality.                             |
 | **Settings Page**             | Enables users to edit their app settings. 


### Navigation Flow

1. **Main Page → Device or Service Data Page**
   - Click on a device or service card to view detailed information.

2. **Main Page → Device or Service Edit Page**
   - Long-press a device or service card to open the edit action.
   - Press the "Edit" button to modify the selected entry.

3. **Main Page → Device or Service Create Page**
   - Press the "Plus" button on the [Navigation Bar](Navigation-Bar) to open the device or service selection popup.
   - Click "Add Service" or "Add Device" to open the creation page.

4. **Device or Service Data Page → Device or Service Edit Page**
   - Press the "Edit" button to modify an existing entry.

5. **Device or Service Data Page → Device or Service Log Page**
   - Click the "Logs" button to access detailed ping logs.

6. **Any Page → Settings Page**
   - Click the Pingie application icon in the [Navigation Bar](Navigation-Bar).

7. **Any Page (except Main Page) → Previous Page**
   - Click the "Back" button on the [Navigation Bar](Navigation-Bar).