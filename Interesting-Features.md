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

***

### Sales, Purchases, and Swaps History

The Reclo application provides users with a complete history of their activity, including sales (as sellers), purchases (as buyers), and swap requests (initiated and received). This feature improves transparency and user experience by centralizing key historical data with proper internationalization.

### Key Features:
- **Sales History (Seller)**: Shows products sold by the user, buyer info, sale date, and review status.
- **Purchases History (Buyer)**: Lists past orders with products purchased and access to details.
- **Swap Requests**:  Displays initiated and received swaps with statuses and quick actions.
- **Internationalized UI**: All texts translated via language files.
- **Sorted by Recency**: Most recent activity first for quick access.

### Implementation Details:

**Core Logic:**
- `app/Http/Controllers/CustomUserController.php` (lines 28-34):  Loads seller’s sales history with `order.buyer` and `review`, ordered by `updated_at`.
- `app/Http/Controllers/OrderController.php` (lines 20-29): Lists buyer’s orders with products, ordered by `created_at`.
- `app/Http/Controllers/SwapRequestController.php` (lines 25-35): Gathers all swap requests initiated by or received by the user, ordered by `updated_at`.

**User Interface:**
- `resources/views/user/profile.blade.php` (lines 82-176): Sales history tab UI with product card, buyer, price, date sold, category, condition, size, and review visualization
- `resources/views/swap-request/index.blade.php` (lines 6-116): Swap requests history with status badges (Accepted/Rejected/Pending/Counter Proposed), images, metadata, and action links
- Orders UI is accessible via `orders.index` and `orders.show` (controller-backed); standard buyer history listing with details

**Routing:**
- `routes/web.php`:
   - Profile: `user.profile` (line 28).
   - Orders (Purchases): `orders.index`, `orders.show` (lines 54-55).
   - Swaps: `swap-request.index`, `swap-request.show`, `swap-request.receive`, `swap-request.finalize` (lines 65, 67, 69, 70). 

**Translations:**
- `resources/lang/en/user.php` and `resources/lang/es/user.php`: Keys for profile, sales labels, buyer, price, dates, rating, and empty states
- `resources/lang/en/swap.php` and `resources/lang/es/swap.php`: Keys for swap list, statuses, labels, and messages
- `resources/lang/en/home.php` and `resources/lang/es/home.php`: Common labels like “last updated” and “go home” used in swap history

### Technical Approach:
- Sales are derived from Product where seller_id = current_user and order_id is present, ensuring only completed sales are shown and allowing access to buyer and review data through eager loading.
- Purchases come from Order where buyer_id = current_user, listing orders with related products.
- Swaps aggregate both initiated and received requests using a combined query on initiator_id and desiredItem.seller_id, with updated timestamps to surface the most recent interactions first.

***
## Product Search and Filtering System

The Reclo application features a comprehensive search and filtering system, enabling users to efficiently find specific items from a large catalog of products. This system supports multi-faceted searches, combining keyword matching with precise attribute-based filtering to deliver accurate and relevant results.

### Key Features:
- **Intelligent Keyword Search:** Searches against product titles and descriptions, with smart handling of plurals by also matching the singular form of search terms (e.g., “jackets” will also find “jacket”).  
- **Multi-Attribute Filtering:** Users can refine their search by Category, Size, Condition, and a Price Range (minimum and maximum).  
- **Persistent Filters:** The search page dynamically displays the currently applied filters and pre-fills the form with the user’s selections, making it easy to adjust search criteria.  
- **Integrated UI:** A search bar is conveniently located in the main navigation header for site-wide access, while a more advanced filtering form is available on the dedicated search results page.  
- **Multi-language Support:** All interface elements, including labels, buttons, and placeholders, are fully translated for both English and Spanish users.  

### Implementation Details:

#### Core Logic:
- `app/Http/Controllers/ProductController.php` (lines 188-240): The `search` method receives the request, dynamically builds an Eloquent query with all the specified keyword and filter conditions, and fetches the corresponding products.  

#### User Interface:
- `resources/views/layouts/app.blade.php` (lines 70-78): Implements the primary search bar in the application’s main navigation header.  
- `resources/views/product/search.blade.php` (lines 1-251): Contains the complete UI for the search page, including the advanced filter form and the grid display for the search results.  

#### Styling:
- `public/css/app.css`: General application styles, including rules that apply to the search forms and results layout, which are built on Bootstrap components.  

#### Routing:
- `routes/web.php` (line 32): Defines the GET route `/products/search` that maps to the `search` method in the `ProductController`.  

#### Translations:
- `resources/lang/en/product.php` (lines 138-154): Provides English text for the search page UI (filter labels, buttons, result messages).  
- `resources/lang/es/product.php` (lines 138-154): Provides Spanish translations for the search page UI.  
- `resources/lang/en/layout.php`: Contains the translation for the navbar search bar placeholder.  

### Technical Approach:
The search functionality is built around a single controller action that leverages the power of Laravel's Eloquent ORM. It dynamically constructs a database query by appending `WHERE` clauses based on the GET parameters present in the URL. This design creates a flexible and RESTful implementation where search results can be easily bookmarked and shared. The frontend is composed of Blade templates populated with data from the controller, while Laravel's localization system ensures a seamless bilingual experience.
