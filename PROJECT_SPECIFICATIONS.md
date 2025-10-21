# Yellow Bike Coffee - Project Specifications & Business Requirements

## Document Purpose
This document defines business assumptions, user types, use cases, features, dashboards, data models, and all critical questions that need answers before development begins.

---

## Table of Contents
1. [Business Assumptions](#business-assumptions)
2. [User Types & Personas](#user-types--personas)
3. [Use Cases & User Journeys](#use-cases--user-journeys)
4. [Feature Specifications](#feature-specifications)
5. [Admin Dashboard Specifications](#admin-dashboard-specifications)
6. [Content & Data Management](#content--data-management)
7. [File Structure](#detailed-file-structure)
8. [Data Models & Schema](#data-models--schema)
9. [API Integration Details](#api-integration-details)
10. [Questions to Answer Before Building](#questions-to-answer-before-building)

---

## Business Assumptions

### Current Business State
- **Locations**: 2 physical coffee shop locations currently operating
- **POS System**: Square POS already in use with existing menu
- **E-commerce**: Shopify store already exists for retail products
- **Menu Status**: Menu needs refinement before going live online
- **Staff**: Admin/Manager roles are the same person initially
- **Growth Plan**: More locations will be added in the future

### Business Model
- **Coffee Shop Orders**: Pickup only, no delivery
- **Retail Products**: Delivery available (shipped via Shopify)
- **Payment Processing**: 
  - Square for coffee shop orders
  - Shopify for retail products (keep separate)
- **Pricing**: Managed in Square (menu) and Shopify (products)
- **Taxes**: Calculated based on location

### Target Launch
- **Deadline**: Before holidays (early December 2024)
- **Platform Priority**: 
  - Mobile app: Coffee shop ordering is priority
  - Web: Retail products are priority
  - Both: Must launch simultaneously

### Future Plans
- User accounts and loyalty program (Phase 2)
- Gift cards (Phase 2)
- Seasonal content management (Phase 2)
- Advanced analytics (Phase 2)

---

## User Types & Personas

### 1. Guest Customer (Phase 1)
**Who**: Any user visiting the app for the first time or without an account

**Goals**:
- Browse menu by location
- Order coffee drinks and food for pickup
- Browse and purchase coffee beans/merchandise for delivery
- Quick checkout without creating account

**Needs**:
- Easy location selection
- Clear menu with photos and descriptions
- Simple cart and checkout
- Order confirmation and pickup details
- Estimated wait time

**Pain Points**:
- Don't want to create account just to order
- Need to know which location to pick up from
- Want to know when order will be ready
- Confused by complex ordering processes

**Technical Requirements**:
- No authentication required
- Cart persistence in AsyncStorage
- Guest checkout with minimal info (name, email, phone)
- Order tracking via order number

---

### 2. Registered Customer (Phase 2)
**Who**: Returning customers who create an account

**Goals**:
- Save time on future orders
- Track order history
- Earn and redeem loyalty points
- Save favorite items and locations
- Quick reorder previous orders

**Needs**:
- Easy account creation and login
- Saved payment methods and addresses
- Order history with reorder button
- Loyalty points display
- Profile management

**Pain Points**:
- Forgot password
- Want to see past orders
- Don't want to re-enter information every time

**Technical Requirements**:
- Firebase Authentication
- User profile in Firestore
- Order history linked to userId
- Saved preferences and favorites

---

### 3. Admin/Manager (Phase 1)
**Who**: Business owner or store managers managing operations

**Goals**:
- Monitor incoming orders in real-time
- Manage order status and fulfillment
- Control which menu items are available online
- Manage locations and settings
- View sales and performance metrics
- Add new locations as business grows

**Needs**:
- Real-time order notifications
- Easy order status updates
- Quick menu item visibility toggles
- Location management interface
- Sales overview and reports
- Multi-platform access (web, mobile, tablet)

**Pain Points**:
- Missing orders due to lack of notifications
- Difficult to update availability when items run out
- Can't quickly see performance across locations
- Need to update wait times based on current volume

**Technical Requirements**:
- Firebase Authentication (admin-only)
- Real-time Firestore listeners for orders
- Role-based access control
- Admin-specific routes and UI
- Notification system

**Permissions**:
- View all orders across all locations
- Update order status
- Manage locations (add, edit, deactivate)
- Control menu item online availability
- Update estimated wait times
- View analytics and reports

---

### 4. Store Staff (Phase 2 - Future)
**Who**: Baristas and staff working at specific locations

**Goals**:
- View orders for their location only
- Mark orders as ready
- Focus on order fulfillment

**Needs**:
- Simple order list view
- Mark order ready button
- Order details with customizations

**Pain Points**:
- Don't need to see other locations
- Need minimal interface focused on orders

**Technical Requirements**:
- Limited admin access
- Location-scoped data access
- Simple order-focused UI

---

## Use Cases & User Journeys

### Use Case 1: First-Time Customer Orders Coffee (Guest)

**Scenario**: Sarah discovers Yellow Bike Coffee app and wants to order a latte for pickup.

**User Journey**:
1. **Landing**: Opens app/website, sees welcoming homepage
2. **Location Selection**: Prompted to select location (2 options shown with addresses, hours, distance)
3. **Browse Menu**: Views menu categories (Espresso Drinks, Brewed Coffee, Food, etc.)
4. **Select Item**: Taps on "Caramel Latte" to see details
5. **Customize**: Selects size (Medium), adds extra shot, chooses oat milk
6. **Add to Cart**: Sees price update ($5.75), adds to cart with quantity 1
7. **Continue Shopping**: Browses pastries, adds croissant
8. **View Cart**: Reviews cart (2 items, subtotal $8.25)
9. **Checkout**: Proceeds to checkout
10. **Enter Info**: Provides name, email, phone
11. **Review Order**: Sees order summary, estimated wait time (15-20 min), location address
12. **Payment**: Enters card details via Square payment form
13. **Confirmation**: Order confirmed, receives order number (#1234), estimated ready time (3:45 PM)
14. **Pickup**: Arrives at location, picks up order at counter

**Success Criteria**:
- Time to complete: < 3 minutes
- Clear next steps at each stage
- Accurate wait time estimation
- Easy payment process

**Edge Cases**:
- What if selected location is closed? → Show "Currently Closed" and suggest alternative location
- What if item becomes unavailable? → Remove from menu or show "Out of Stock"
- What if payment fails? → Show clear error, allow retry
- What if user exits during checkout? → Save cart, allow return

---

### Use Case 2: Customer Orders Coffee Beans for Delivery

**Scenario**: Mike wants to order 2 bags of house blend coffee beans for home delivery.

**User Journey**:
1. **Landing**: Opens app, clicks "Shop" tab
2. **Browse Products**: Sees coffee beans, merchandise, gift items
3. **Select Product**: Clicks on "House Blend Coffee - 12oz"
4. **Product Detail**: Sees product images, description, price ($16)
5. **Select Options**: Chooses "Whole Bean" (vs Ground)
6. **Add to Cart**: Selects quantity 2, adds to cart
7. **View Cart**: Sees product in cart (separate from coffee shop cart)
8. **Checkout**: Proceeds to Shopify checkout
9. **Shipping Info**: Enters delivery address
10. **Shipping Method**: Selects shipping speed (Standard - Free, Express - $7.99)
11. **Payment**: Enters payment via Shopify checkout
12. **Confirmation**: Order confirmed, receives tracking number and estimated delivery date

**Success Criteria**:
- Clear separation between pickup orders and delivery orders
- Accurate shipping cost calculation
- Easy product discovery

---

### Use Case 3: Admin Monitors and Manages Orders

**Scenario**: Manager Alex starts morning shift and needs to monitor incoming orders.

**User Journey**:
1. **Login**: Opens admin dashboard, logs in with email/password
2. **Dashboard Overview**: Sees metrics (5 orders today, $87 revenue, 2 pending orders)
3. **Order Alert**: New order notification appears (Order #1235)
4. **View Order**: Clicks to see order details:
   - Customer: Sarah Johnson
   - Items: Caramel Latte (Medium, Oat Milk, Extra Shot), Croissant
   - Total: $8.25
   - Location: Downtown
   - Time: 10:15 AM
5. **Confirm Order**: Clicks "Confirm Order" → Status changes to "Confirmed"
6. **Prepare Order**: Staff makes the order
7. **Update Status**: Clicks "Start Preparing" → Status changes to "Preparing"
8. **Order Ready**: Clicks "Mark as Ready" → Status changes to "Ready"
9. **Customer Notification**: (Phase 2: Customer receives push notification)
10. **Customer Picks Up**: Customer arrives and picks up
11. **Complete Order**: Clicks "Mark as Completed" → Order completed

**Additional Actions**:
- Toggle menu item availability when items run out
- Update estimated wait time during busy period
- View today's sales and popular items

**Success Criteria**:
- Real-time order updates
- Quick status changes (1 click)
- Clear order details
- Easy to use during busy times

---

### Use Case 4: Admin Adds New Location

**Scenario**: Business expands to third location, manager needs to add it to the app.

**User Journey**:
1. **Navigate**: Goes to Admin → Locations
2. **View Locations**: Sees list of current 2 locations
3. **Add Location**: Clicks "Add New Location"
4. **Enter Details**:
   - Name: "Yellow Bike Coffee - Westside"
   - Address: 789 West St, City, State 12345
   - Phone: (555) 789-0123
   - Hours: Sets hours for each day
   - Square Location ID: sq0idp-xyz (from Square dashboard)
   - Coordinates: 40.7128, -74.0060 (or geocode from address)
   - Estimated Wait Time: "15-20 minutes"
   - Online Ordering: Enabled ✓
   - Status: Active ✓
5. **Save**: Clicks "Save Location"
6. **Confirmation**: Location added successfully
7. **Verification**: New location appears in customer app location selector

**Success Criteria**:
- Form is easy to understand
- Validation prevents errors
- Changes reflect immediately in customer app

---

## Feature Specifications

### Phase 1 Features (Holiday Launch)

#### F1: Location Selection
**Priority**: P0 (Critical)

**Description**: Users must select a location before browsing the menu.

**Requirements**:
- Display all active locations with online ordering enabled
- Show location name, address, distance from user
- Show current status (Open/Closed) based on hours
- Display estimated wait time per location
- Allow geolocation to suggest nearest location
- Save selected location to persist across sessions
- Show selected location in header
- Allow location change with cart warning

**Acceptance Criteria**:
- ✓ User can see all available locations
- ✓ User can select a location
- ✓ Selected location persists after app close
- ✓ Changing location with items in cart shows confirmation
- ✓ Menu updates based on selected location

**Design Notes**:
- Use cards or list view with location images
- Prominent "Select" button per location
- Distance shown if location permission granted
- Green dot for "Open Now", red for "Closed"

---

#### F2: Menu Display
**Priority**: P0 (Critical)

**Description**: Display coffee shop menu items from Square, organized by categories.

**Requirements**:
- Fetch menu from Square Catalog API
- Show only items marked as available online
- Display items by category (Espresso Drinks, Food, etc.)
- Show item image, name, description (truncated), starting price
- Cache menu for 30 minutes to reduce API calls
- Handle items with multiple variations (sizes)
- Show dietary info or badges if available
- Search functionality
- Pull-to-refresh

**Acceptance Criteria**:
- ✓ Menu loads within 2 seconds
- ✓ Categories are clearly organized
- ✓ Images load properly with fallback
- ✓ Only online-available items shown
- ✓ Search returns relevant results
- ✓ Menu updates when location changes

**API Integration**:
- Square Catalog API: `ListCatalog`
- Filter by `CatalogItemVariation` and `CatalogItem`
- Match location ID to filter location-specific items

---

#### F3: Item Customization
**Priority**: P0 (Critical)

**Description**: Allow customers to customize items with variations and modifiers.

**Requirements**:
- Display all available variations (Small, Medium, Large)
- Show modifier groups (Milk Type, Add-ons, etc.)
- Mark required vs optional modifiers
- Show price changes as selections made
- Validate required selections
- Allow special instructions (text field, 200 char limit)
- Show final price before adding to cart
- Quantity selector (1-10)

**Acceptance Criteria**:
- ✓ All variations and modifiers display correctly
- ✓ Price updates in real-time
- ✓ Cannot add to cart without required selections
- ✓ Special instructions saved with item

**Data Mapping**:
- Map Square `CatalogItemVariation` to size options
- Map Square `CatalogModifierList` to modifier groups
- Calculate price: base price + selected modifiers × quantity

---

#### F4: Shopping Cart
**Priority**: P0 (Critical)

**Description**: Maintain shopping cart for coffee shop orders.

**Requirements**:
- Add items to cart with customizations
- Update quantity (1-10 per item)
- Remove items from cart
- Edit items (reopens customization modal)
- Display subtotal, tax, total
- Persist cart to AsyncStorage
- Clear cart after 24 hours or after successful order
- Show cart count badge on cart icon
- Empty cart state with CTA

**Acceptance Criteria**:
- ✓ Cart persists across app sessions
- ✓ Cart clears after successful order
- ✓ Cart shows accurate totals
- ✓ Can modify or remove items easily
- ✓ Warning shown when changing location

**Tax Calculation**:
- Fetch tax rate from Firebase per location
- Calculate: `tax = subtotal × taxRate`
- Display tax separately from subtotal

---

#### F5: Guest Checkout
**Priority**: P0 (Critical)

**Description**: Allow guests to complete orders without creating account.

**Requirements**:
- Collect minimal information:
  - Full name (required)
  - Email (required, validated)
  - Phone (required, formatted)
- Display order summary
- Show selected location and estimated wait time
- Optional order notes field (100 char limit)
- Terms and conditions checkbox
- Proceed to payment

**Acceptance Criteria**:
- ✓ Form validates all fields
- ✓ Email format validated
- ✓ Phone number formatted (XXX) XXX-XXXX
- ✓ Cannot proceed without accepting terms
- ✓ Order summary matches cart

**Validation Rules**:
- Name: 2-50 characters, letters and spaces only
- Email: Valid email format (regex)
- Phone: 10 digits, auto-format
- Terms: Must be checked

---

#### F6: Payment Processing (Square)
**Priority**: P0 (Critical)

**Description**: Process payments securely via Square Payments SDK.

**Requirements**:
- Integrate Square Web Payments SDK (web) or native SDK (mobile)
- Display secure card entry form
- Support credit/debit cards
- Support Apple Pay and Google Pay (if available)
- Show payment processing loader
- Handle payment success and failure
- Tokenize card data (never store raw card numbers)
- Prevent double-charging (idempotency)
- Display clear error messages

**Acceptance Criteria**:
- ✓ Payment form loads correctly
- ✓ Card validation works (Luhn algorithm)
- ✓ Payment processes successfully
- ✓ Errors show user-friendly messages
- ✓ No card data stored on device or server
- ✓ Apple Pay / Google Pay work on supported devices

**Payment Flow**:
1. Create Square order via Orders API
2. Display payment form
3. Customer enters card details
4. Tokenize card with Square SDK
5. Process payment with Payments API
6. On success: Save order to Firebase, show confirmation
7. On failure: Show error, allow retry

**Security Requirements**:
- Use HTTPS for all communications
- Use Square SDK for tokenization (PCI compliance)
- Store only payment tokens, never raw card data
- Implement payment idempotency keys
- Log all payment attempts (success/failure)

---

#### F7: Order Confirmation
**Priority**: P0 (Critical)

**Description**: Show order confirmation after successful payment.

**Requirements**:
- Display order number prominently
- Show order summary (items, quantities, total)
- Display selected location with address and phone
- Show estimated ready time
- Provide order tracking ability (future)
- "Get Directions" button (opens maps app)
- "Order Again" button (returns to menu)
- Receipt view with payment details

**Acceptance Criteria**:
- ✓ Order number displayed clearly
- ✓ Customer can screenshot for reference
- ✓ Location details accurate
- ✓ Estimated time shown
- ✓ Directions button works

---

#### F8: Shopify Products Display
**Priority**: P0 (Critical)

**Description**: Display coffee beans and merchandise from Shopify store.

**Requirements**:
- Fetch products from Shopify Storefront API
- Display product cards (image, name, price)
- Show product collections/categories
- Product search functionality
- Product sorting (price, name, newest)
- Show product details (images, description, reviews)
- Display product variants (size, weight, grind)
- Show inventory status
- Add to cart (separate from coffee cart)

**Acceptance Criteria**:
- ✓ Products load within 2 seconds
- ✓ Images display properly
- ✓ Variants selectable
- ✓ Out of stock items marked clearly
- ✓ Add to cart works

**API Integration**:
- Shopify Storefront API (GraphQL)
- Query: `products`, `productByHandle`, `collections`
- Cache products for 1 hour

---

#### F9: Shopify Checkout
**Priority**: P0 (Critical)

**Description**: Complete Shopify product orders with delivery.

**Requirements**:
- Collect shipping address
- Display shipping options and costs
- Calculate taxes based on address
- Redirect to Shopify checkout OR use headless checkout
- Handle checkout completion
- Show order confirmation with tracking

**Acceptance Criteria**:
- ✓ Shipping address validated
- ✓ Shipping costs accurate
- ✓ Checkout completes successfully
- ✓ Order confirmation received

**Implementation Options**:
1. **Option A**: Redirect to Shopify checkout URL (easiest)
2. **Option B**: Headless checkout with Square payment (complex)

**Recommended**: Option A for Phase 1

---

#### F10: Admin Authentication
**Priority**: P0 (Critical)

**Description**: Secure admin-only access to dashboard.

**Requirements**:
- Firebase Authentication with email/password
- Admin login screen
- Password reset via email
- Remember me option
- Auto-logout after 30 minutes of inactivity
- Route guards for admin pages

**Acceptance Criteria**:
- ✓ Only admin emails can log in
- ✓ Password reset works
- ✓ Non-admin users cannot access admin routes
- ✓ Session persists across app restarts (if remember me)

**Security**:
- Store admin emails in Firestore `admins` collection
- Check user email against admins collection on login
- Use Firebase Security Rules to restrict Firestore access

---

#### F11: Admin Order Management
**Priority**: P0 (Critical)

**Description**: Real-time order monitoring and status management.

**Requirements**:
- Display all orders in real-time (Firestore onSnapshot)
- Filter by status (Pending, Confirmed, Preparing, Ready, Completed)
- Filter by location
- Filter by date range
- Search by order number or customer name
- Order detail view with all information
- Update order status (4 states: Pending → Confirmed → Preparing → Ready → Completed)
- Cancel order with reason
- Order count badges per status

**Acceptance Criteria**:
- ✓ New orders appear immediately
- ✓ Status updates reflect in real-time
- ✓ Filters work correctly
- ✓ Order details complete and accurate
- ✓ Status changes logged with timestamp

**Order Statuses**:
- **Pending**: Order placed, payment confirmed, needs confirmation
- **Confirmed**: Order acknowledged by staff
- **Preparing**: Order being made
- **Ready**: Order ready for pickup
- **Completed**: Order picked up by customer
- **Cancelled**: Order cancelled (with reason)

---

#### F12: Admin Menu Management
**Priority**: P0 (Critical)

**Description**: Control which menu items are available for online ordering.

**Requirements**:
- Display all menu items from Square
- Toggle online availability per item
- Search and filter items
- Category filter
- Show item details (name, price, category)
- Bulk enable/disable multiple items
- Changes reflect immediately in customer app
- Track last updated by and timestamp

**Acceptance Criteria**:
- ✓ Toggle switch works instantly
- ✓ Changes sync to Firestore
- ✓ Customer app respects availability
- ✓ Bulk actions work correctly

**Data Model**:
- Store availability in Firestore: `menuItemVisibility/{squareItemId}`
- Customer app queries both Square (menu) and Firestore (availability)

---

#### F13: Admin Location Management
**Priority**: P0 (Critical)

**Description**: Add, edit, and manage locations.

**Requirements**:
- List all locations
- Add new location form
- Edit existing location
- Deactivate location (soft delete)
- Set online ordering enabled/disabled per location
- Update estimated wait time
- Validate Square Location ID
- Geocode address to coordinates

**Acceptance Criteria**:
- ✓ Can add location with all required fields
- ✓ Can edit location details
- ✓ Can deactivate location (removes from customer app)
- ✓ Can update wait time quickly
- ✓ Square Location ID validated

**Form Fields**:
- Name (required)
- Address (street, city, state, ZIP) (required)
- Phone (required, formatted)
- Hours (open/close for each day) (required)
- Square Location ID (required, must exist in Square)
- Coordinates (lat/lng, auto-geocoded or manual)
- Estimated Wait Time (string, e.g., "15-20 minutes")
- Online Ordering Enabled (boolean)
- Active (boolean)

---

#### F14: Admin Dashboard Overview
**Priority**: P1 (Important)

**Description**: Quick overview of key metrics.

**Requirements**:
- Display metrics:
  - Orders today count
  - Revenue today
  - Pending orders count
  - Active locations count
- Recent orders list (last 10)
- Quick action buttons
- Real-time updates

**Acceptance Criteria**:
- ✓ Metrics update in real-time
- ✓ Revenue calculated accurately
- ✓ Recent orders show latest first

---

### Phase 2 Features (Post-Holiday)

#### F15: User Accounts (Phase 2)
- Registration with email/password
- Social login (Google, Apple)
- User profile management
- Saved addresses and payment methods

#### F16: Order History (Phase 2)
- View past orders
- Reorder previous orders
- Add items to favorites
- Track order status

#### F17: Loyalty Program (Phase 2)
- Earn points per order
- View points balance
- Redeem points for rewards
- Loyalty tiers

#### F18: Gift Cards (Phase 2)
- Purchase gift cards
- Send gift cards via email
- Redeem gift cards at checkout
- Check gift card balance

#### F19: Seasonal Content (Phase 2)
- Blog/news posts
- Promotional banners
- Seasonal offers
- Content scheduling

#### F20: Advanced Admin Analytics (Phase 2)
- Sales trends charts
- Popular items reports
- Customer metrics
- Export reports

---

## Admin Dashboard Specifications

### Dashboard Layout

#### Navigation Structure
```
Admin Dashboard
├── Overview (Home)
├── Orders
│   ├── All Orders
│   ├── Pending
│   ├── Confirmed
│   ├── Preparing
│   ├── Ready
│   └── Completed
├── Menu Management
│   ├── Item Availability
│   └── Categories
├── Locations
│   ├── All Locations
│   └── Add Location
├── Settings
│   ├── Profile
│   └── Change Password
└── Logout
```

### Dashboard Screens

#### 1. Overview/Home Dashboard
**Components**:
- Metrics Cards (4 cards in grid)
  - Orders Today: Count with % change from yesterday
  - Revenue Today: Amount with % change
  - Pending Orders: Count with urgent indicator
  - Active Locations: Count
- Recent Orders Table
  - Last 10 orders
  - Columns: Order #, Customer, Time, Location, Total, Status
  - Click to view details
- Quick Actions
  - "View All Orders" button
  - "Manage Menu" button
  - "Manage Locations" button

**Data Source**: Firestore aggregation of orders collection

---

#### 2. Orders Management Screen
**Components**:
- Status Filter Tabs
  - All | Pending (2) | Confirmed (5) | Preparing (3) | Ready (1) | Completed (45)
  - Badges show count
- Additional Filters
  - Location dropdown
  - Date range picker
  - Search bar (order # or customer name)
- Orders List/Grid
  - Card layout showing:
    - Order number and time
    - Customer name and phone
    - Location
    - Items count
    - Total amount
    - Status badge
    - Quick action button (e.g., "Confirm", "Mark Ready")
- Real-time Updates
  - New order notification banner
  - Auto-refresh every 30 seconds

**Actions**:
- Click order card → Opens order detail modal
- Status buttons → Update order status
- Filter/Search → Filter orders list

---

#### 3. Order Detail Modal/Screen
**Components**:
- Order Header
  - Order #1234
  - Timestamp
  - Status badge
- Customer Information
  - Name
  - Email
  - Phone
- Order Items
  - Item name
  - Customizations (size, modifiers)
  - Quantity
  - Item total
- Order Summary
  - Subtotal
  - Tax
  - Total
  - Payment method (last 4 digits)
- Location & Pickup Info
  - Location name
  - Estimated ready time
- Status Update Buttons
  - Confirm Order (if pending)
  - Start Preparing (if confirmed)
  - Mark as Ready (if preparing)
  - Mark as Completed (if ready)
  - Cancel Order (all statuses)
- Order Timeline
  - Shows status history with timestamps

**Actions**:
- Status buttons → Confirm and update status
- Cancel → Show cancel reason dialog
- Close → Return to orders list

---

#### 4. Menu Management Screen
**Components**:
- Search and Filters
  - Search by item name
  - Category filter dropdown
  - "Online Available Only" toggle
- Menu Items List
  - Table or card view
  - Columns:
    - Image thumbnail
    - Item name
    - Category
    - Price
    - Online Available (toggle switch)
    - Last updated
- Bulk Actions
  - Select multiple items (checkboxes)
  - Bulk Enable / Bulk Disable button
- Stats
  - Total items: 45
  - Available online: 32
  - Hidden: 13

**Actions**:
- Toggle switch → Update availability in Firestore
- Checkboxes + Bulk button → Update multiple items
- Search/Filter → Filter items list

**Data Flow**:
1. Fetch menu from Square (cached)
2. Query Firestore `menuItemVisibility` for availability
3. Merge data (default: available if not in Firestore)
4. Display with toggle
5. On toggle: Update Firestore document
6. Customer app queries Firestore before displaying items

---

#### 5. Locations Management Screen
**Components**:
- Locations List
  - Card or table view
  - Shows:
    - Location name
    - Address
    - Phone
    - Online Ordering status (On/Off badge)
    - Active status
    - Orders today count
    - Edit and Deactivate buttons
- Add Location Button
  - Prominent "Add New Location" button

**Actions**:
- Click Edit → Opens edit location modal
- Click Deactivate → Confirmation dialog → Soft delete
- Click Add → Opens add location modal

---

#### 6. Add/Edit Location Modal
**Components**:
- Form Fields
  - Location Name (text input)
  - Street Address (text input)
  - City (text input)
  - State (dropdown)
  - ZIP Code (text input, 5 digits)
  - Phone (text input, formatted)
  - Square Location ID (text input with validation)
  - Hours (7 day grid with open/close time pickers)
  - Estimated Wait Time (text input, e.g., "15-20 minutes")
  - Online Ordering Enabled (toggle)
  - Active (toggle)
- Buttons
  - Save
  - Cancel

**Validation**:
- All required fields filled
- ZIP code is 5 digits
- Phone is 10 digits
- Square Location ID exists (validate via Square API)
- Hours make sense (open < close)

**Actions**:
- Save → Validate → Save to Firestore → Success message → Close modal
- Cancel → Close without saving (confirm if changes made)

---

#### 7. Settings Screen
**Components**:
- Profile Section
  - Display name (editable)
  - Email (display only)
  - Phone (editable)
  - Save button
- Security Section
  - Change Password button → Opens change password form
  - Shows last login time
- App Information
  - App version
  - Build number
  - Firebase sync status
- Sign Out Button
  - Prominent logout button

---

### Admin Dashboard Design Principles
- **Real-time**: Use Firestore onSnapshot for live updates
- **Mobile-Friendly**: Responsive design for phone, tablet, desktop
- **Quick Actions**: Common actions accessible in 1-2 clicks
- **Clear Status**: Visual indicators for order status, online availability
- **Confirmation Dialogs**: For destructive actions (cancel order, deactivate location)
- **Loading States**: Skeletons and spinners for async operations
- **Error Handling**: Clear error messages with retry options
- **Accessibility**: Keyboard navigation, proper labels, color contrast

---

## Content & Data Management

### Content Types

#### 1. Menu Items (from Square)
**Source**: Square Catalog API

**Data**:
- Item ID, name, description
- Category
- Images
- Variations (sizes, types)
- Modifiers (add-ons, substitutions)
- Prices

**Management**:
- Managed in Square Dashboard
- Synced to app via API
- Availability controlled in app admin

---

#### 2. Products (from Shopify)
**Source**: Shopify Storefront API

**Data**:
- Product ID, title, description
- Images
- Variants (size, weight, grind)
- Price, compare at price
- Inventory quantity
- Collections/tags

**Management**:
- Managed in Shopify Admin
- Synced to app via API

---

#### 3. Locations (Custom)
**Source**: Firebase Firestore

**Data**:
- Location details (name, address, phone)
- Hours of operation
- Square Location ID
- Estimated wait time
- Online ordering status

**Management**:
- Managed in app admin dashboard
- CRUD operations

---

#### 4. Orders (Custom)
**Source**: Firebase Firestore + Square

**Data**:
- Order details (items, quantities, customizations)
- Customer information
- Payment status
- Order status and timeline
- Square order ID

**Management**:
- Created by customer app
- Updated by admin dashboard
- Synced to Square POS

---

#### 5. Menu Item Availability (Custom)
**Source**: Firebase Firestore

**Data**:
- Square item ID
- Online availability boolean
- Last updated timestamp and user

**Management**:
- Managed in app admin dashboard
- Toggle switches

---

#### 6. Seasonal Posts (Phase 2)
**Source**: Firebase Firestore or CMS

**Data**:
- Title, content, images
- Publish date, expiry date
- Status (draft, published, archived)
- Category, tags

**Management**:
- Created and managed in admin dashboard
- Rich text editor

---

### Data Flow Diagrams

#### Customer Order Flow (Square)
```
Customer App → Select Location
            → Browse Menu (Square API + Firestore availability)
            → Add to Cart (Local State)
            → Checkout (Guest info)
            → Payment (Square Payments SDK)
            → Create Order (Square Orders API)
            → Save Order (Firestore)
            → Confirmation
            → Order appears in Admin Dashboard
            → Order sent to Square POS
```

#### Product Order Flow (Shopify)
```
Customer App → Browse Products (Shopify API)
            → Add to Cart (Separate cart)
            → Checkout (Shipping info)
            → Redirect to Shopify Checkout
            → Complete Payment (Shopify)
            → Order Confirmation
            → Order processed by Shopify
```

#### Admin Order Management Flow
```
Admin Dashboard → Real-time listener (Firestore)
               → New Order → Notification
               → View Order Details
               → Update Status (Pending → Confirmed → Preparing → Ready → Completed)
               → Each update saves to Firestore with timestamp
```

---

## Detailed File Structure

```
yellowbikewebsite/
│
├── app/                          # Expo Router pages (file-based routing)
│   ├── (tabs)/                   # Tab navigation group
│   │   ├── index.tsx             # Home/Landing page
│   │   ├── menu.tsx              # Menu browse page
│   │   ├── shop.tsx              # Shopify products page
│   │   └── cart.tsx              # Cart page
│   │
│   ├── (modals)/                 # Modal routes
│   │   ├── location-select.tsx  # Location selection modal
│   │   └── item-detail.tsx      # Item customization modal
│   │
│   ├── admin/                    # Admin section (protected)
│   │   ├── _layout.tsx           # Admin layout with navigation
│   │   ├── index.tsx             # Admin dashboard home
│   │   ├── login.tsx             # Admin login (public)
│   │   ├── orders/
│   │   │   ├── index.tsx         # Orders list
│   │   │   └── [id].tsx          # Order detail
│   │   ├── menu/
│   │   │   └── index.tsx         # Menu management
│   │   ├── locations/
│   │   │   ├── index.tsx         # Locations list
│   │   │   ├── add.tsx           # Add location
│   │   │   └── [id].tsx          # Edit location
│   │   └── settings.tsx          # Admin settings
│   │
│   ├── checkout.tsx              # Checkout page
│   ├── order-confirmation/
│   │   └── [id].tsx              # Order confirmation
│   ├── product/
│   │   └── [id].tsx              # Product detail page
│   ├── about.tsx                 # About page
│   ├── contact.tsx               # Contact page
│   ├── _layout.tsx               # Root layout
│   └── +not-found.tsx            # 404 page
│
├── components/                   # Reusable components
│   ├── ui/                       # Basic UI components
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Badge.tsx
│   │   ├── LoadingSpinner.tsx
│   │   ├── Toast.tsx
│   │   ├── EmptyState.tsx
│   │   └── ErrorState.tsx
│   │
│   ├── layout/                   # Layout components
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Container.tsx
│   │   ├── Section.tsx
│   │   ├── AdminHeader.tsx
│   │   └── AdminSidebar.tsx
│   │
│   ├── menu/                     # Menu-related components
│   │   ├── MenuItem.tsx          # Menu item card
│   │   ├── MenuCategory.tsx      # Category section
│   │   ├── ItemDetail.tsx        # Item customization
│   │   ├── VariationSelector.tsx # Size/variation selector
│   │   └── ModifierGroup.tsx     # Modifiers UI
│   │
│   ├── cart/                     # Cart-related components
│   │   ├── CartItem.tsx          # Cart item display
│   │   ├── CartSummary.tsx       # Cart totals
│   │   └── QuantitySelector.tsx  # +/- quantity
│   │
│   ├── location/                 # Location components
│   │   ├── LocationCard.tsx      # Location display card
│   │   ├── LocationSelector.tsx  # Location selector modal
│   │   └── LocationTag.tsx       # Selected location indicator
│   │
│   ├── product/                  # Product components
│   │   ├── ProductCard.tsx       # Product display card
│   │   ├── ProductGrid.tsx       # Product grid layout
│   │   └── VariantSelector.tsx   # Product variant selector
│   │
│   ├── admin/                    # Admin-specific components
│   │   ├── OrderCard.tsx         # Order display card
│   │   ├── OrderDetailModal.tsx  # Order detail view
│   │   ├── StatusBadge.tsx       # Order status badge
│   │   ├── MetricCard.tsx        # Dashboard metric card
│   │   ├── MenuItemRow.tsx       # Menu item in admin list
│   │   └── LocationForm.tsx      # Location add/edit form
│   │
│   └── shared/                   # Shared/common components
│       ├── ImageWithFallback.tsx # Image with loading/error states
│       ├── PriceDisplay.tsx      # Formatted price
│       └── StatusIndicator.tsx   # Generic status indicator
│
├── services/                     # API integration services
│   ├── square/
│   │   ├── index.ts              # Square service main export
│   │   ├── catalog.ts            # Catalog API methods
│   │   ├── orders.ts             # Orders API methods
│   │   ├── payments.ts           # Payments API methods
│   │   └── types.ts              # Square TypeScript types
│   │
│   ├── shopify/
│   │   ├── index.ts              # Shopify service main export
│   │   ├── products.ts           # Products queries
│   │   ├── checkout.ts           # Checkout mutations
│   │   └── types.ts              # Shopify TypeScript types
│   │
│   ├── firebase/
│   │   ├── index.ts              # Firebase initialization
│   │   ├── firestore.ts          # Firestore helper methods
│   │   ├── auth.ts               # Authentication methods
│   │   └── storage.ts            # Firebase Storage methods
│   │
│   └── api/                      # Custom API endpoints (Vercel)
│       ├── process-payment.ts    # Payment processing endpoint
│       ├── create-order.ts       # Order creation endpoint
│       └── webhooks.ts           # Webhook handlers
│
├── store/                        # State management (Zustand or Context)
│   ├── cartStore.ts              # Cart state
│   ├── locationStore.ts          # Selected location state
│   ├── authStore.ts              # Admin auth state
│   ├── menuStore.ts              # Menu cache state
│   └── index.ts                  # Store exports
│
├── hooks/                        # Custom React hooks
│   ├── useCart.ts                # Cart operations hook
│   ├── useLocation.ts            # Location selection hook
│   ├── useMenu.ts                # Menu data fetching hook
│   ├── useProducts.ts            # Products fetching hook
│   ├── useOrders.ts              # Orders management hook (admin)
│   ├── useAuth.ts                # Authentication hook
│   └── useDebounce.ts            # Debounce utility hook
│
├── utils/                        # Utility functions
│   ├── formatting.ts             # Price, phone, date formatting
│   ├── validation.ts             # Form validation functions
│   ├── calculations.ts           # Price calculations, tax
│   ├── geocoding.ts              # Address to coordinates
│   ├── dateTime.ts               # Date/time helpers
│   └── storage.ts                # AsyncStorage helpers
│
├── constants/                    # Constants and configuration
│   ├── theme.ts                  # Theme colors, fonts, sizes
│   ├── config.ts                 # App configuration
│   ├── apiEndpoints.ts           # API URLs
│   └── orderStatuses.ts          # Order status constants
│
├── types/                        # TypeScript type definitions
│   ├── menu.ts                   # Menu item types
│   ├── order.ts                  # Order types
│   ├── location.ts               # Location types
│   ├── product.ts                # Product types
│   ├── user.ts                   # User types
│   └── index.ts                  # Type exports
│
├── assets/                       # Static assets
│   ├── images/
│   │   ├── logo.png
│   │   ├── icon.png
│   │   ├── splash-icon.png
│   │   ├── hero-bg.jpg
│   │   └── placeholders/         # Placeholder images
│   ├── fonts/
│   │   └── [Custom fonts if any]
│   └── animations/               # Lottie animations
│       ├── loading.json
│       └── success.json
│
├── api/                          # Vercel serverless functions
│   ├── process-payment.ts
│   ├── create-order.ts
│   ├── webhooks/
│   │   ├── square.ts
│   │   └── shopify.ts
│   └── admin/
│       └── validate-square-location.ts
│
├── config/                       # Configuration files
│   ├── firebase.ts               # Firebase config
│   ├── square.ts                 # Square config
│   └── shopify.ts                # Shopify config
│
├── __tests__/                    # Test files
│   ├── components/
│   ├── services/
│   ├── utils/
│   └── integration/
│
├── .env.local                    # Local environment variables
├── .env.staging                  # Staging environment variables
├── .env.production               # Production environment variables
├── .gitignore
├── app.json                      # Expo configuration
├── eas.json                      # EAS Build configuration
├── package.json
├── tsconfig.json                 # TypeScript configuration
├── babel.config.js               # Babel configuration
├── README.md
├── TODO.md                       # Development roadmap
└── PROJECT_SPECIFICATIONS.md     # This file
```

### Key Files Explained

**app.json**: Expo configuration
- App name, bundle identifiers
- Icons, splash screen
- Permissions (location, etc.)
- Platform-specific config

**eas.json**: EAS Build configuration
- Build profiles (development, preview, production)
- iOS and Android build settings
- Environment variables per profile

**services/**: API integration layer
- Abstracts API calls from components
- Handles authentication, error handling, retries
- Exports clean interfaces for components to use

**store/**: Global state management
- Cart state (items, quantities, totals)
- Selected location (persisted)
- Admin auth state
- Menu cache

**hooks/**: Reusable React hooks
- Encapsulate common logic
- useCart, useMenu, useOrders, etc.
- Make components cleaner

**api/**: Vercel serverless functions
- Backend endpoints for secure operations
- Payment processing (never expose keys in app)
- Webhook handlers
- Admin operations

---

## Data Models & Schema

### Firestore Collections

#### 1. `locations` Collection
```typescript
locations/{locationId}
{
  id: string;                    // Document ID
  name: string;                  // "Yellow Bike Coffee - Downtown"
  address: {
    street: string;              // "123 Main St"
    city: string;                // "Portland"
    state: string;               // "OR"
    zip: string;                 // "97201"
  };
  phone: string;                 // "(555) 123-4567"
  coordinates: {
    lat: number;                 // 45.5152
    lng: number;                 // -122.6784
  };
  hours: {
    monday: { open: string, close: string };    // "07:00", "18:00"
    tuesday: { open: string, close: string };
    wednesday: { open: string, close: string };
    thursday: { open: string, close: string };
    friday: { open: string, close: string };
    saturday: { open: string, close: string };
    sunday: { open: string, close: string };
  };
  squareLocationId: string;      // Square location identifier
  estimatedWaitTime: string;     // "15-20 minutes"
  isOnlineOrderingEnabled: boolean;
  isActive: boolean;
  taxRate: number;               // 0.08 (8%)
  createdAt: Timestamp;
  updatedAt: Timestamp;
  createdBy: string;             // Admin user ID
}
```

---

#### 2. `orders` Collection
```typescript
orders/{orderId}
{
  id: string;                    // Document ID
  orderNumber: string;           // "1234" (display to customer)
  type: "square" | "shopify";
  
  // Customer Information
  customerInfo: {
    name: string;
    email: string;
    phone: string;
  };
  
  // Location (for Square orders only)
  locationId?: string;
  locationName?: string;
  
  // Items
  items: Array<{
    id: string;                  // Cart item ID
    itemId: string;              // Square item ID or Shopify product ID
    name: string;
    variationId: string;
    variationName: string;       // "Medium", "Large", etc.
    basePrice: number;
    quantity: number;
    modifiers: Array<{
      id: string;
      name: string;
      price: number;
    }>;
    specialInstructions?: string;
    itemTotal: number;           // Calculated total for this item
  }>;
  
  // Pricing
  subtotal: number;
  tax: number;
  shippingCost?: number;         // For Shopify orders
  total: number;
  
  // Status
  status: "pending" | "confirmed" | "preparing" | "ready" | "completed" | "cancelled";
  statusHistory: Array<{
    status: string;
    timestamp: Timestamp;
    updatedBy?: string;          // Admin user ID
  }>;
  
  // Payment
  paymentStatus: "pending" | "paid" | "failed" | "refunded";
  paymentMethod: "card" | "apple_pay" | "google_pay";
  paymentDetails: {
    last4?: string;              // Last 4 digits of card
    brand?: string;              // "Visa", "Mastercard", etc.
  };
  
  // External IDs
  squareOrderId?: string;        // Square order ID
  squarePaymentId?: string;      // Square payment ID
  shopifyOrderId?: string;       // Shopify order ID
  shopifyCheckoutId?: string;    // Shopify checkout ID
  
  // Timestamps
  createdAt: Timestamp;
  updatedAt: Timestamp;
  estimatedReadyTime?: Timestamp;
  completedAt?: Timestamp;
  
  // Additional
  orderNotes?: string;           // Customer notes
  cancelReason?: string;         // If cancelled
  adminNotes?: string;           // Admin internal notes (Phase 2)
}
```

---

#### 3. `menuItemVisibility` Collection
```typescript
menuItemVisibility/{squareItemId}
{
  squareItemId: string;          // Square catalog item ID
  isAvailableOnline: boolean;
  locationId?: string;           // Optional: location-specific availability
  updatedAt: Timestamp;
  updatedBy: string;             // Admin user ID
}
```

---

#### 4. `admins` Collection
```typescript
admins/{userId}
{
  userId: string;                // Firebase Auth UID
  email: string;
  name: string;
  role: "super_admin" | "manager" | "staff";  // For Phase 2
  locations?: string[];          // For Phase 2: location access
  isActive: boolean;
  createdAt: Timestamp;
  lastLogin?: Timestamp;
}
```

---

#### 5. `users` Collection (Phase 2)
```typescript
users/{userId}
{
  userId: string;                // Firebase Auth UID
  email: string;
  name: string;
  phone?: string;
  savedAddresses?: Array<{
    id: string;
    label: string;               // "Home", "Work", etc.
    street: string;
    city: string;
    state: string;
    zip: string;
  }>;
  favoriteLocationId?: string;
  favoriteItems?: string[];      // Array of item IDs
  createdAt: Timestamp;
  lastOrderAt?: Timestamp;
}
```

---

#### 6. `loyaltyAccounts` Collection (Phase 2)
```typescript
loyaltyAccounts/{userId}
{
  userId: string;
  points: number;
  lifetimePoints: number;
  tier: "bronze" | "silver" | "gold";
  joinedAt: Timestamp;
  lastEarnedAt?: Timestamp;
}
```

---

#### 7. `loyaltyTransactions` Collection (Phase 2)
```typescript
loyaltyTransactions/{transactionId}
{
  id: string;
  userId: string;
  orderId?: string;
  type: "earn" | "redeem" | "adjustment";
  pointsChange: number;          // Positive for earn, negative for redeem
  balanceAfter: number;
  description: string;
  createdAt: Timestamp;
  createdBy?: string;            // For manual adjustments
}
```

---

#### 8. `posts` Collection (Phase 2)
```typescript
posts/{postId}
{
  id: string;
  title: string;
  slug: string;                  // URL-friendly title
  content: string;               // Rich text content
  excerpt: string;               // Short description
  featuredImage?: string;        // Firebase Storage URL
  category: string;
  tags: string[];
  status: "draft" | "published" | "archived";
  publishDate: Timestamp;
  expiryDate?: Timestamp;
  author: string;                // Admin user ID
  viewCount: number;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

---

### Firestore Security Rules (Phase 1)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper functions
    function isAdmin() {
      return request.auth != null && 
             exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }
    
    // Locations - Admin write, public read (active locations only)
    match /locations/{locationId} {
      allow read: if resource.data.isActive == true && 
                     resource.data.isOnlineOrderingEnabled == true;
      allow read: if isAdmin(); // Admins can see all
      allow write: if isAdmin();
    }
    
    // Orders - Admin full access, customers can create
    match /orders/{orderId} {
      allow read: if isAdmin();
      allow create: if request.auth != null || true; // Allow guest orders
      allow update: if isAdmin();
    }
    
    // Menu Item Visibility - Admin write, public read
    match /menuItemVisibility/{itemId} {
      allow read: if true;
      allow write: if isAdmin();
    }
    
    // Admins - Admin read only
    match /admins/{userId} {
      allow read: if isAdmin();
      allow write: if false; // Managed manually or via Cloud Functions
    }
    
    // Users (Phase 2) - Users can read/write their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Loyalty (Phase 2) - Users can read their own, admins can write
    match /loyaltyAccounts/{userId} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow read, write: if isAdmin();
    }
    
    match /loyaltyTransactions/{transactionId} {
      allow read: if request.auth != null && 
                     resource.data.userId == request.auth.uid;
      allow write: if isAdmin();
    }
    
    // Posts (Phase 2) - Public read published, admin write
    match /posts/{postId} {
      allow read: if resource.data.status == "published";
      allow read, write: if isAdmin();
    }
  }
}
```

---

## API Integration Details

### Square API

#### Endpoints Used

**1. Catalog API**
- **Endpoint**: `GET /v2/catalog/list?types=ITEM,CATEGORY,MODIFIER_LIST`
- **Purpose**: Fetch menu items, categories, and modifiers
- **Authentication**: Bearer token (Access Token)
- **Rate Limit**: 10 requests per second
- **Response**: Returns CatalogObjects (items, categories, modifiers)

**2. Orders API**
- **Endpoint**: `POST /v2/orders`
- **Purpose**: Create order in Square
- **Authentication**: Bearer token
- **Request Body**:
  ```json
  {
    "order": {
      "location_id": "LOCATION_ID",
      "line_items": [...],
      "fulfillments": [{
        "type": "PICKUP",
        "pickup_details": {...}
      }]
    },
    "idempotency_key": "unique-key"
  }
  ```
- **Response**: Returns created order with ID

**3. Payments API**
- **Endpoint**: `POST /v2/payments`
- **Purpose**: Process payment for order
- **Authentication**: Bearer token
- **Request Body**:
  ```json
  {
    "source_id": "payment_token",
    "amount_money": {
      "amount": 825,
      "currency": "USD"
    },
    "order_id": "order_id",
    "idempotency_key": "unique-key"
  }
  ```
- **Response**: Returns payment result

#### Error Handling
- **401 Unauthorized**: Token expired or invalid
- **429 Rate Limit**: Too many requests, implement exponential backoff
- **400 Bad Request**: Invalid request data, show user-friendly error
- **500 Server Error**: Square service issue, retry after delay

#### Caching Strategy
- Cache catalog data for 30 minutes
- Invalidate cache when admin updates menu visibility
- Use React Query for automatic cache management

---

### Shopify API

#### API Type
- **Storefront API** (GraphQL)
- Public API for storefront operations
- No admin access needed

#### Endpoints/Queries Used

**1. Products Query**
```graphql
query GetProducts($first: Int!) {
  products(first: $first) {
    edges {
      node {
        id
        title
        description
        images(first: 5) {
          edges {
            node {
              url
              altText
            }
          }
        }
        variants(first: 10) {
          edges {
            node {
              id
              title
              price {
                amount
                currencyCode
              }
              availableForSale
            }
          }
        }
      }
    }
  }
}
```

**2. Product by Handle Query**
```graphql
query GetProduct($handle: String!) {
  productByHandle(handle: $handle) {
    id
    title
    description
    # ... full product details
  }
}
```

**3. Checkout Create Mutation**
```graphql
mutation checkoutCreate($input: CheckoutCreateInput!) {
  checkoutCreate(input: $input) {
    checkout {
      id
      webUrl
    }
    checkoutUserErrors {
      message
      field
    }
  }
}
```

#### Implementation
- Use `@shopify/hydrogen-react` or `apollo-client` for GraphQL
- Cache products for 1 hour
- Redirect to checkout.webUrl for payment

---

### Firebase APIs

#### Authentication
- **Methods**: Email/Password for admin
- **Flow**: Sign in → Store session token → Validate on protected routes
- **Session**: Persistent login with secure token storage

#### Firestore
- **Real-time Listeners**: Use `onSnapshot` for orders (admin)
- **Queries**: Indexed queries for performance
- **Batch Operations**: Use batch writes for bulk updates
- **Offline**: Firestore has built-in offline support

#### Storage (Phase 2)
- **Purpose**: Store user-uploaded images, admin content images
- **Security**: Firebase Storage rules based on authentication

---

## Questions to Answer Before Building

### 🔴 CRITICAL - Must Answer Before Starting

#### 1. Square Integration
- [ ] **Question**: Do you have Square API Access Token and Application ID ready?
  - **Action**: Obtain from Square Developer Dashboard
  - **Impact**: Cannot start menu integration without this

- [ ] **Question**: Are your Square locations properly set up with Location IDs?
  - **Action**: Verify in Square Dashboard → Locations
  - **Impact**: Need exact Location IDs for API calls

- [ ] **Question**: Does your Square menu have all items properly categorized with images?
  - **Action**: Review and clean up menu in Square
  - **Impact**: Menu will display exactly as configured in Square

- [ ] **Question**: Which Square environment will we start with - Sandbox or Production?
  - **Recommendation**: Start with Sandbox for testing
  - **Action**: Get both Sandbox and Production credentials

#### 2. Shopify Integration
- [ ] **Question**: Do you have Shopify Storefront API Access Token?
  - **Action**: Create private app or use Storefront API token
  - **Impact**: Cannot fetch products without this

- [ ] **Question**: Are products in Shopify organized into collections?
  - **Recommendation**: Use collections for easier navigation
  - **Action**: Create collections (Coffee Beans, Merch, Gift Sets, etc.)

- [ ] **Question**: Are shipping rates configured in Shopify?
  - **Impact**: Shipping costs won't calculate correctly

#### 3. Payment Processing
- [ ] **Question**: Will you use Square for Shopify payments too, or keep Shopify checkout?
  - **Recommendation**: Keep Shopify checkout for Phase 1 (simpler)
  - **Impact**: Affects checkout flow implementation

- [ ] **Question**: What are your tax rates for each location?
  - **Action**: Provide exact tax percentages
  - **Impact**: Need for accurate order total calculation

#### 4. Brand Assets
- [ ] **Question**: Do you have logo files ready (PNG, SVG)?
  - **Formats needed**: 
    - App icon (1024x1024px PNG)
    - Splash screen (2048x2732px)
    - Logo (horizontal, vertical, icon-only)
  - **Impact**: Can't submit to app stores without proper icons

- [ ] **Question**: What are your exact brand colors (hex codes)?
  - **Needed**: Primary, secondary, accent, background colors
  - **Impact**: Defines entire app color scheme

- [ ] **Question**: Do you have custom fonts, or use system fonts?
  - **Action**: Provide font files if custom
  - **Impact**: Affects app typography

#### 5. Business Rules
- [ ] **Question**: What is minimum order amount, if any?
  - **Example**: $5 minimum for orders
  - **Impact**: Validation in checkout

- [ ] **Question**: Do you charge service/convenience fees for online orders?
  - **Example**: $0.50 service fee or 3% of order
  - **Impact**: Added to order total calculation

- [ ] **Question**: How should estimated wait time be calculated?
  - **Options**: 
    - Static per location (e.g., always "15-20 min")
    - Admin updates manually based on current volume
    - Smart calculation based on order count (Phase 2)
  - **Recommendation**: Static for Phase 1, manual update in admin

- [ ] **Question**: What happens if customer doesn't pick up order?
  - **Policy needed**: For order lifecycle management

#### 6. Content
- [ ] **Question**: Do you have professional photos of menu items?
  - **Impact**: Menu presentation quality
  - **Fallback**: Use Square catalog images

- [ ] **Question**: Do you have location photos?
  - **Needed**: Exterior, interior, ambiance photos
  - **Impact**: Location selection UI

- [ ] **Question**: What should the homepage say?
  - **Needed**: Hero text, value proposition, about blurb
  - **Action**: Provide copy or approve draft

- [ ] **Question**: Do you have About Us, Contact, FAQ content ready?
  - **Action**: Draft content for static pages

#### 7. Testing & Launch
- [ ] **Question**: Who will be beta testers?
  - **Recommendation**: Staff + 10-20 friends/loyal customers
  - **Impact**: Feedback before public launch

- [ ] **Question**: Do you have test Square and Shopify accounts for development?
  - **Recommendation**: Use sandbox/test environments
  - **Impact**: Avoid processing real transactions during dev

- [ ] **Question**: What is your absolute deadline?
  - **Example**: Must launch by December 15 for holiday orders
  - **Impact**: Determines scope and priorities

---

### 🟡 IMPORTANT - Should Answer Soon

#### 8. User Experience
- [ ] **Question**: Should customers be able to schedule orders for future pickup?
  - **Example**: Order now for pickup tomorrow at 2 PM
  - **Impact**: Adds complexity to checkout (Phase 2 feature?)

- [ ] **Question**: Do you want "Favorites" or "Most Popular" items highlighted?
  - **Impact**: Menu display and sorting logic

- [ ] **Question**: Should there be a "Special Instructions" field globally or per item?
  - **Recommendation**: Per item for flexibility

- [ ] **Question**: Do you want customers to rate/review items?
  - **Impact**: Phase 2 feature, but affects data model planning

#### 9. Admin Features
- [ ] **Question**: How many people need admin access initially?
  - **Action**: Collect admin emails for setup

- [ ] **Question**: Do different admins need different permissions?
  - **Example**: Manager A can only see Location 1 orders
  - **Impact**: Phase 1 or Phase 2 feature?

- [ ] **Question**: What reports or analytics do you need to see daily?
  - **Examples**: Sales by location, top items, busiest hours
  - **Impact**: Admin dashboard design

- [ ] **Question**: How do you want to be notified of new orders?
  - **Options**: In-app only, email, SMS, push notification
  - **Recommendation**: Push notifications (Phase 1 or 2?)

#### 10. Marketing & Growth
- [ ] **Question**: Will you run promotions or discounts?
  - **Examples**: 20% off first order, happy hour specials
  - **Impact**: Phase 2 feature, but consider data model

- [ ] **Question**: Do you plan to collect email addresses for marketing?
  - **Impact**: Add newsletter signup to homepage

- [ ] **Question**: Will you have a referral program?
  - **Example**: Refer a friend, both get $5 off
  - **Impact**: Phase 2 feature planning

---

### 🟢 NICE TO KNOW - Can Decide Later

#### 11. Future Features
- [ ] **Question**: Do you plan to offer catering or bulk orders?
  - **Impact**: Separate flow or part of main menu?

- [ ] **Question**: Will you have subscriptions (monthly coffee delivery)?
  - **Impact**: Phase 2+ feature

- [ ] **Question**: Do you want integration with third-party delivery (DoorDash)?
  - **Impact**: Separate project phase

- [ ] **Question**: Will you need multi-language support?
  - **Impact**: Internationalization setup

---

### Decision Matrix Template

For each question above, fill out:

| Question # | Decision | Rationale | Implementation Phase |
|------------|----------|-----------|----------------------|
| 1 | Yes, have tokens | Obtained from Square | Phase 1 |
| 4 | Static wait time | Simpler for MVP | Phase 1 |
| 8 | No future scheduling | Too complex for MVP | Phase 2 |
| ... | ... | ... | ... |

---

## Pre-Development Checklist

### Week 0 - Before Writing Code

#### Setup & Access
- [ ] Verify Square API access (Sandbox + Production tokens)
- [ ] Verify Shopify API access (Storefront API token)
- [ ] Create Firebase projects (Dev + Production)
- [ ] Set up Vercel account
- [ ] Purchase Apple Developer account ($99)
- [ ] Purchase Google Play Console account ($25)
- [ ] Set up EAS account (Expo)

#### Content & Assets
- [ ] Collect logo files (all sizes)
- [ ] Define brand colors (hex codes)
- [ ] Collect location photos
- [ ] Collect product photos
- [ ] Write homepage copy
- [ ] Write About Us page
- [ ] Write FAQ content
- [ ] Define terms of service and privacy policy

#### Business Rules
- [ ] Define tax rates per location
- [ ] Define estimated wait times per location
- [ ] Decide on minimum order amount
- [ ] Decide on service fees (if any)
- [ ] Define order lifecycle policies
- [ ] Define refund/cancellation policies

#### Technical Decisions
- [ ] Confirm React Native + Expo approach
- [ ] Confirm Firebase for backend
- [ ] Confirm Square + Shopify separate checkout flows
- [ ] Confirm Phase 1 features list (locked)
- [ ] Set absolute launch deadline

#### Team & Communication
- [ ] Identify who will test the app
- [ ] Establish communication channel (Slack, Discord, etc.)
- [ ] Schedule weekly progress reviews
- [ ] Identify who makes final decisions on design/features

---

## Success Criteria

### Phase 1 Launch - Definition of Done

#### Customer Experience
- ✅ Can select location easily
- ✅ Can browse menu with clear photos and prices
- ✅ Can customize items with variations and modifiers
- ✅ Can add items to cart and see accurate totals
- ✅ Can checkout as guest with minimal friction
- ✅ Can pay securely with card, Apple Pay, or Google Pay
- ✅ Receives clear order confirmation with pickup details
- ✅ Can browse and purchase Shopify products
- ✅ App works smoothly on web, iOS, and Android

#### Admin Experience
- ✅ Can log in securely to admin dashboard
- ✅ Sees new orders in real-time
- ✅ Can update order status easily
- ✅ Can toggle menu item availability quickly
- ✅ Can manage locations (add, edit, update wait time)
- ✅ Can see basic metrics (orders today, revenue)

#### Technical Requirements
- ✅ App loads in under 3 seconds
- ✅ No critical bugs or crashes
- ✅ Payment processing works 100% reliably
- ✅ Orders sync to Square POS correctly
- ✅ Shopify orders complete successfully
- ✅ All data persists correctly in Firebase
- ✅ App passes App Store and Play Store review
- ✅ Web app is responsive and accessible

#### Business Requirements
- ✅ Customers can successfully place orders
- ✅ Staff can fulfill orders efficiently
- ✅ No lost orders or payment issues
- ✅ App represents brand well (design, copy)
- ✅ Launches before holiday deadline

---

## Conclusion

This document should serve as your **single source of truth** for the Yellow Bike Coffee app project. 

### Next Steps
1. **Answer all Critical Questions (🔴)** - Cannot start without these
2. **Gather all required assets and credentials**
3. **Review and approve this specification document**
4. **Begin Week 1 of TODO.md** - Project setup and foundation
5. **Use Cursor AI to implement features systematically**

### Living Document
- Update this document as decisions are made
- Mark questions as answered with dates
- Add new questions as they arise
- Reference specific sections when asking Cursor AI for code

**This document + TODO.md = Your complete project roadmap to launch!** 🚀

---

*Last Updated: October 21, 2025*

