## OTHER FEATURES (ADD THE DOCUMENTATION HERE FOR THE OTHER 2 FEATURES)

## PDF Invoice Generation

The Reclo application implements a professional PDF invoice generation system that allows customers to download detailed invoices for their completed orders. This feature provides a complete business document with company branding, order details, and automated invoice numbering.

### Key Features:
- **Professional Styling**: Clean, branded PDF layout with company information
- **Complete Order Details**: Buyer information, product listings, payment methods, and totals
- **Automated Numbering**: Sequential invoice numbers in format "INV-000001"
- **External CSS Support**: Maintainable styling with file-based CSS inclusion
- **Download Functionality**: Direct PDF download from order details page
- **Multi-language Support**: Download button available in English and Spanish

### Implementation Details:

**Core Logic:**
- `app/Util/InvoicePdfGenerator.php` (lines 11-35): Main PDF generation utility class with file-based CSS inclusion
- `app/Http/Controllers/OrderController.php` (lines 41-48): Controller method for handling invoice download requests

**User Interface:**
- `resources/views/orders/show.blade.php` (lines 12-13): Download button implementation in order details view
- `resources/views/invoice/pdf.blade.php` (lines 1-101): Professional PDF template with complete invoice layout

**Styling:**
- `public/css/invoice.css` (lines 1-148): External CSS file with professional invoice styling

**Routing:**
- `routes/web.php` (line 56): Route definition for invoice download endpoint

**Translations:**
- `resources/lang/en/cart.php` (line 57): English translation for download button
- `resources/lang/es/cart.php` (line 57): Spanish translation for download button

**Dependencies:**
- `composer.json` (line 10): barryvdh/laravel-dompdf package for PDF generation

### Technical Approach:
The implementation uses a file-based CSS inclusion method that reads the external CSS file server-side and injects it into the PDF template. This approach maintains a clean separation of concerns between styling (css) and business logic (php).


***


## Notifications for Sales and Swaps

The Reclo application implements a real-time notification system for swap requests and sales updates. This feature ensures that users are informed when new swaps are created, accepted, or rejected, as well as when sales transactions are completed. Notifications are delivered directly to each user’s account, providing smooth communication and improved user experience.

### Key Features:
- **Event-Based Triggers**: Notifications are automatically dispatched when swap requests are created, accepted, or rejected, and when sales are finalized.
- **User-Centric Delivery**: Messages are tailored to notify only the involved users in a transaction.
- **Custom Notification Classes**: Separate notification types for swaps and sales, ensuring clarity and modularity.
- **Autentication Handling**: Only the authorized person can complete or respond to a swap request by opening unread notifications.
- **Error Handling:**: Avoid invalid transactions through swap status.
- **Multi-language Support**: Notifications available in English and Spanish.

### Implementation Details:

**Core Logic:**
- `app/Http/Controllers/NotificationController.php`: Handles logic to redirect the corresponding view depending on the notification type and the action required
- `app/Http/Controllers/SwapRequestController.php`:  Handles logic behind the swap system, including all notifications
- `app/Http/Controllers/SwapRequestController.php` (lines 109, 158, 164, 221, 248 - 253): In this lines we call the method notify() to inform users of new swap related events
- `app/Http/Controllers/ShoppingCartController.php` (lines 130 - 136): In this lines we handle the logic to inform all owners of the products in the shoping cart of a new sale using the method notify()
- `app/Providers/ViewServiceProvider.php` (lines 31 - 48): Give the layouts.app view all the data related to notification logic
 

**User Interface:**
- `resources/views/swap-request/*.blade.php` (lines 12-13): The notifications related to swap requests are made with the data received form this views
- `resources/views/cart/checkout.blade.php` (line 18): This view calls de cart function which creates the notification (processOrder) through the form
- `resources/views/layout/app.blade.php` (lines 120-190): This part of the html displays all user unread notifications through a dropdown menu

**Styling:**
- `public/css/app.css` (lines 222 - 261): External CSS file with notification dropdown styling

**Routing:**
- `routes/web.php` (line 73,74): Route definition to show and read notification 

**Translations:**
- `resources/lang/en/notification.php` : English translation for notification texts
- `resources/lang/es/notification.php` : Spanish translation for notification texts

### Technical Approach:
The implementation uses Laravel’s built-in notification system, providing a structured way to notify users through database and potential broadcasting channels. Each notification type is encapsulated in its own class, keeping responsibilities clear and maintainable. Notifications are dispatched directly from controllers handling swap or sale events, ensuring that business logic and communication remain tightly integrated while maintaining separation of concerns.