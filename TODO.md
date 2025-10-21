# Yellow Bike Coffee - React Native + Expo Implementation Plan

## Project Overview
A React Native + Expo application for Yellow Bike Coffee that runs on:
- **Web** (deployed to Vercel)
- **iOS** (native app)
- **Android** (native app)

### Core Functionality
- **Square Integration**: Menu display and in-store pickup orders
- **Shopify Integration**: Coffee beans and merchandise with delivery
- **Multi-location Support**: Currently 2 locations, expandable by manager
- **Admin Dashboard**: Order monitoring, location management, menu control
- **Firebase Backend**: Authentication, database, and real-time features

### Launch Strategy
**Phase 1 (Holiday Launch - Target: Early December 2024)**
- Guest checkout (no customer accounts)
- Essential features only
- Web + iOS + Android simultaneously

**Phase 2 (Post-Holiday - January 2025+)**
- User accounts and loyalty program
- Advanced admin features
- Gift cards and enhanced content management

---

## PHASE 1: HOLIDAY LAUNCH MVP

### Week 1-2: Foundation & Setup

#### 1.1 Expo Project Setup & Configuration
- [ ] Verify current Expo project structure and dependencies
- [ ] Update Expo SDK to latest stable version
- [ ] Install and configure Expo Router for navigation
- [ ] Set up TypeScript configuration
- [ ] Configure app.json with proper app name, bundle identifiers, icons
- [ ] Set up environment variables using expo-constants and dotenv
- [ ] Create .env.local, .env.staging, .env.production files
- [ ] Add .env files to .gitignore
- [ ] Configure ESLint and Prettier for React Native
- [ ] Set up folder structure:
  - `/app` - Expo Router pages
  - `/components` - Reusable components
  - `/services` - API integrations (Square, Shopify, Firebase)
  - `/hooks` - Custom React hooks
  - `/store` - State management
  - `/utils` - Helper functions
  - `/constants` - Colors, sizes, config
  - `/types` - TypeScript types
  - `/assets` - Images, fonts, icons

#### 1.2 Design System & Branding
- [ ] Install React Native Paper or NativeBase for UI components
- [ ] Define Yellow Bike brand colors in constants file
- [ ] Set up custom fonts (load using expo-font)
- [ ] Create theme configuration file
- [ ] Define spacing and sizing constants
- [ ] Create reusable styled components wrapper

#### 1.3 Firebase Setup
- [ ] Create Firebase project in Firebase Console
- [ ] Enable Authentication (Email/Password for admin only)
- [ ] Set up Firestore database
- [ ] Configure Firestore security rules (admin-only access for Phase 1)
- [ ] Enable Firebase Storage for image uploads
- [ ] Install Firebase SDK (`@react-native-firebase/app` or `firebase` web SDK)
- [ ] Create Firebase configuration file
- [ ] Initialize Firebase in app
- [ ] Set up Firebase Admin SDK for backend operations (Cloud Functions or Vercel serverless)
- [ ] Create development and production Firebase projects

#### 1.4 Firestore Database Schema Design
- [ ] Design `locations` collection structure:
  ```
  locations/{locationId}
  - name: string
  - address: object (street, city, state, zip)
  - phone: string
  - hours: object (monday-sunday with open/close times)
  - squareLocationId: string
  - coordinates: object (lat, lng)
  - estimatedWaitTime: string (e.g., "15-20 minutes")
  - isOnlineOrderingEnabled: boolean
  - isActive: boolean
  - createdAt: timestamp
  - updatedAt: timestamp
  ```
- [ ] Design `menuItemVisibility` collection:
  ```
  menuItemVisibility/{itemId}
  - squareItemId: string
  - isAvailableOnline: boolean
  - locationId: string (or null for all locations)
  - updatedAt: timestamp
  - updatedBy: string (admin userId)
  ```
- [ ] Design `orders` collection:
  ```
  orders/{orderId}
  - orderNumber: string
  - type: "square" | "shopify"
  - locationId: string
  - customerInfo: object (name, email, phone)
  - items: array
  - subtotal: number
  - tax: number
  - total: number
  - status: "pending" | "confirmed" | "preparing" | "ready" | "completed" | "cancelled"
  - squareOrderId: string (if type is square)
  - shopifyOrderId: string (if type is shopify)
  - paymentStatus: string
  - createdAt: timestamp
  - estimatedReadyTime: timestamp
  ```
- [ ] Design `admins` collection:
  ```
  admins/{userId}
  - email: string
  - name: string
  - role: "super_admin" | "manager"
  - createdAt: timestamp
  ```
- [ ] Create Firestore indexes for common queries
- [ ] Document database schema

#### 1.5 State Management Setup
- [ ] Choose state management (Zustand recommended for simplicity, or Context API)
- [ ] Create stores/contexts:
  - Location store (selected location)
  - Cart store (items, quantities, modifiers)
  - Auth store (admin authentication state)
  - Menu store (cached menu items)
- [ ] Set up React Query for API data fetching and caching
- [ ] Configure AsyncStorage for cart and location persistence

---

### Week 2-3: Core UI Components & Navigation

#### 2.1 Navigation Structure
- [ ] Set up Expo Router file-based routing
- [ ] Create main navigation structure:
  - `/` - Home/Landing
  - `/locations` - Location selection
  - `/menu` - Menu browsing
  - `/item/[id]` - Item detail
  - `/cart` - Shopping cart
  - `/checkout` - Checkout flow
  - `/order-confirmation/[id]` - Order confirmation
  - `/shop` - Shopify products
  - `/product/[id]` - Product detail
  - `/admin` - Admin dashboard (protected)
  - `/admin/orders` - Order management
  - `/admin/locations` - Location management
  - `/admin/menu` - Menu visibility control
  - `/admin/login` - Admin login
- [ ] Create bottom tab navigation for customer app (Home, Menu, Shop, Cart)
- [ ] Create drawer or stack navigation for admin section
- [ ] Add navigation guards for admin routes
- [ ] Set up deep linking configuration

#### 2.2 Core Reusable Components
- [ ] **Button** component (primary, secondary, outline, disabled states)
- [ ] **Card** component for menu items and products
- [ ] **Input** component (text, email, phone with validation)
- [ ] **Modal** component for dialogs and confirmations
- [ ] **LoadingSpinner** component with overlay option
- [ ] **Toast/Snackbar** component for notifications
- [ ] **EmptyState** component with icon and message
- [ ] **ErrorState** component with retry button
- [ ] **Badge** component for cart count, labels
- [ ] **ImageWithFallback** component with loading state
- [ ] **QuantitySelector** component (+ and - buttons)
- [ ] **PriceDisplay** component (formatted currency)
- [ ] **LocationTag** component showing selected location

#### 2.3 Layout Components
- [ ] **Header** component with logo, location selector, cart icon
- [ ] **Footer** component (for web) with links and info
- [ ] **Container** component with proper padding and max-width
- [ ] **Section** component with title and spacing
- [ ] **AdminHeader** component with logout and navigation
- [ ] **AdminSidebar** component (for web/tablet)

---

### Week 3-4: Location Management & Square Menu Integration

#### 3.1 Location Management - Frontend
- [ ] Create location selection screen with cards or list
- [ ] Display location information (name, address, hours, distance)
- [ ] Implement "Use My Location" with expo-location
- [ ] Calculate and display distance from user's location
- [ ] Show "Open Now" or "Closed" status based on hours
- [ ] Show estimated wait time per location
- [ ] Add map preview for each location (using react-native-maps or static map image)
- [ ] Save selected location to AsyncStorage
- [ ] Create location context/store to persist selection
- [ ] Show selected location in header across app
- [ ] Add "Change Location" option in cart (with warning if cart has items)

#### 3.2 Location Management - Admin
- [ ] Create locations list screen in admin
- [ ] Build "Add New Location" form:
  - Name, address, phone, hours
  - Square location ID input
  - Coordinates (manual or geocode from address)
  - Estimated wait time input
  - Online ordering enabled toggle
  - Active/inactive toggle
- [ ] Create "Edit Location" screen with same fields
- [ ] Add form validation
- [ ] Implement save location to Firebase
- [ ] Add delete location with confirmation
- [ ] Show location status indicators (online ordering on/off)
- [ ] Add ability to update estimated wait time quickly

#### 3.3 Square API Integration - Setup
- [ ] Create Square developer account (if not already done)
- [ ] Obtain Square Access Token and Application ID
- [ ] Set up Square sandbox environment for testing
- [ ] Store Square credentials in environment variables
- [ ] Create Square API service layer in `/services/square.ts`
- [ ] Implement Square API authentication
- [ ] Add error handling and retry logic
- [ ] Test Square API connection

#### 3.4 Square Catalog API - Fetch Menu
- [ ] Study Square Catalog API documentation
- [ ] Implement function to fetch catalog items by location
- [ ] Fetch categories, items, variations, and modifiers
- [ ] Parse Square response and normalize data structure
- [ ] Create TypeScript types for menu data:
  ```typescript
  type MenuItem = {
    id: string;
    squareId: string;
    name: string;
    description: string;
    categoryId: string;
    categoryName: string;
    images: string[];
    variations: ItemVariation[];
    modifierGroups: ModifierGroup[];
    isAvailableOnline: boolean;
  }
  ```
- [ ] Implement caching strategy (cache menu for 30 minutes)
- [ ] Store menu data in React Query cache
- [ ] Handle API rate limiting
- [ ] Create fallback for API failures

#### 3.5 Menu Display - Customer View
- [ ] Create menu screen with category tabs or sections
- [ ] Build menu item card component:
  - Item image with fallback
  - Item name and description (truncated)
  - Price (starting from $X if multiple variations)
  - "Add to Cart" button
- [ ] Implement category filtering
- [ ] Add search functionality for menu items
- [ ] Implement item image lazy loading
- [ ] Show "Online Ordering Available" items only
- [ ] Filter items based on location
- [ ] Add pull-to-refresh for menu
- [ ] Show loading skeletons while fetching

#### 3.6 Item Detail & Customization
- [ ] Create item detail modal or screen
- [ ] Display full item information and large image
- [ ] Show all variations (size, type) as selectable options
- [ ] Display modifier groups (add-ons, customizations)
- [ ] Implement modifier selection UI:
  - Single select for required modifiers
  - Multi-select for optional modifiers
  - Show modifier prices
- [ ] Real-time price calculation as selections change
- [ ] Add special instructions text input
- [ ] Validate required selections before adding to cart
- [ ] Implement quantity selector
- [ ] Add "Add to Cart" button with total price
- [ ] Show success feedback when added to cart

---

### Week 4-5: Shopping Cart & Square Order Placement

#### 4.1 Cart Data Management
- [ ] Create cart Zustand store or Context with:
  - Add item function
  - Update quantity function
  - Remove item function
  - Clear cart function
  - Calculate totals function
- [ ] Implement cart item data structure:
  ```typescript
  type CartItem = {
    id: string; // unique cart item id
    itemId: string; // Square item id
    name: string;
    variationId: string;
    variationName: string;
    basePrice: number;
    quantity: number;
    modifiers: SelectedModifier[];
    specialInstructions: string;
    itemTotal: number;
  }
  ```
- [ ] Persist cart to AsyncStorage
- [ ] Restore cart on app launch
- [ ] Associate cart with selected location
- [ ] Clear cart if location changes (with user confirmation)
- [ ] Handle cart expiration (clear after 24 hours)

#### 4.2 Cart UI
- [ ] Create cart screen
- [ ] Build cart item component showing:
  - Item name and variation
  - Selected modifiers
  - Quantity with +/- buttons
  - Item total price
  - Edit and remove buttons
- [ ] Show cart summary:
  - Subtotal
  - Estimated tax
  - Total
- [ ] Display selected location and estimated wait time
- [ ] Add "Empty Cart" state with call-to-action
- [ ] Implement edit item (opens item detail modal)
- [ ] Implement remove item with confirmation
- [ ] Add "Continue Shopping" button
- [ ] Add "Checkout" button (disabled if cart empty)
- [ ] Show cart item count badge on cart tab icon

#### 4.3 Tax Calculation
- [ ] Research tax rates for your location(s)
- [ ] Implement tax calculation function
- [ ] Store tax rates in Firebase per location
- [ ] Calculate tax based on subtotal and location
- [ ] Display tax breakdown in cart

#### 4.4 Square Orders API Integration
- [ ] Study Square Orders API documentation
- [ ] Implement function to create Square order
- [ ] Map cart items to Square order format
- [ ] Include location ID in order
- [ ] Add fulfillment details (pickup)
- [ ] Implement order submission to Square
- [ ] Handle order creation response
- [ ] Store Square order ID
- [ ] Implement error handling for failed order creation
- [ ] Add duplicate order prevention

#### 4.5 Checkout Flow - Customer Information
- [ ] Create checkout screen
- [ ] Build customer information form:
  - Name (required)
  - Email (required, validated)
  - Phone (required, formatted)
- [ ] Implement form validation with error messages
- [ ] Show order summary (items, quantities, total)
- [ ] Display selected location and estimated wait time
- [ ] Add optional order notes field
- [ ] Show terms and conditions checkbox
- [ ] Add "Place Order & Pay" button

---

### Week 5-6: Square Payment Integration

#### 5.1 Square Payment Setup
- [ ] Study Square Web Payments SDK documentation
- [ ] Install Square Web Payments SDK (for web) or use Square In-App Payments SDK (for mobile)
- [ ] For React Native: Research expo-square-payment or create custom native module
- [ ] **Alternative approach**: Create Vercel serverless API endpoint for payment processing
- [ ] Set up Square Payment form credentials
- [ ] Configure sandbox payment processing for testing
- [ ] Store payment credentials securely

#### 5.2 Payment Form Implementation
- [ ] Create payment screen/modal
- [ ] Integrate Square Payment Form component
- [ ] Display order total prominently
- [ ] Implement card payment form with:
  - Card number input
  - Expiration date
  - CVV
  - ZIP code
- [ ] Add payment form validation
- [ ] Show payment processing loading state
- [ ] Handle payment errors with clear messages
- [ ] Implement payment retry mechanism

#### 5.3 Payment Processing Flow
- [ ] Create payment processing function:
  1. Create Square order
  2. Tokenize payment card
  3. Process payment with Square Payments API
  4. Save order to Firebase
  5. Send confirmation
- [ ] Implement backend endpoint (Vercel serverless function) for secure payment processing
- [ ] Handle payment success response
- [ ] Handle payment failure with user-friendly errors
- [ ] Implement payment idempotency to prevent double-charging
- [ ] Add transaction logging

#### 5.4 Alternative Payment Methods
- [ ] Add Apple Pay support (if feasible with Square SDK)
- [ ] Add Google Pay support (if feasible with Square SDK)
- [ ] Test alternative payment methods on real devices

#### 5.5 Order Confirmation
- [ ] Create order confirmation screen
- [ ] Display order number prominently
- [ ] Show order summary (items, quantities, total)
- [ ] Display selected location with address and phone
- [ ] Show estimated ready time
- [ ] Add "Add to Calendar" option for pickup time
- [ ] Add "Get Directions" button (opens maps app)
- [ ] Show receipt with payment details
- [ ] Add "Order Another" button
- [ ] Clear cart after successful order

---

### Week 6: Shopify Integration - Products

#### 6.1 Shopify API Setup
- [ ] Access existing Shopify store admin
- [ ] Create Shopify private app or use Storefront API
- [ ] Obtain Shopify Storefront API access token
- [ ] Store Shopify credentials in environment variables
- [ ] Create Shopify API service layer in `/services/shopify.ts`
- [ ] Study Shopify Storefront API documentation (GraphQL)
- [ ] Test Shopify API connection

#### 6.2 Shopify Products Fetching
- [ ] Implement GraphQL query to fetch products
- [ ] Fetch products, variants, images, prices
- [ ] Parse Shopify response and normalize data
- [ ] Create TypeScript types for product data
- [ ] Implement product caching (cache for 1 hour)
- [ ] Handle pagination for large catalogs
- [ ] Fetch product collections/categories
- [ ] Handle API errors gracefully

#### 6.3 Products Display - Shop Section
- [ ] Create shop/products screen
- [ ] Build product card component:
  - Product image
  - Product name
  - Price (or price range for variants)
  - "View Details" button
- [ ] Implement product grid layout
- [ ] Add collection/category filtering
- [ ] Implement product search
- [ ] Add product sorting (price, name, newest)
- [ ] Show loading states and skeletons
- [ ] Implement pull-to-refresh

#### 6.4 Product Detail Screen
- [ ] Create product detail screen
- [ ] Display product image gallery (swipeable)
- [ ] Show product name, price, description
- [ ] Display product variants (size, weight, flavor)
- [ ] Implement variant selection UI
- [ ] Show inventory availability
- [ ] Add quantity selector
- [ ] Display shipping information
- [ ] Add "Add to Cart" button
- [ ] Show related products

#### 6.5 Shopify Cart Integration Strategy
- [ ] **Decision**: Separate Shopify cart from Square cart, or unified cart?
- [ ] **Recommended**: Separate carts due to different checkout flows
- [ ] Create Shopify cart in same cart store with separate items array
- [ ] Add Shopify items to cart with product variant data
- [ ] Calculate Shopify cart total
- [ ] Show both carts in cart screen (separate sections or tabs)
- [ ] Handle checkout separately for Shopify items

#### 6.6 Shopify Checkout Flow
- [ ] Implement Shopify checkout using Storefront API
- [ ] Create Shopify checkout object with cart items
- [ ] Add shipping address form:
  - Name, street address, city, state, ZIP
  - Phone, email
- [ ] Fetch and display shipping rates from Shopify
- [ ] Allow shipping method selection
- [ ] Calculate total with shipping and taxes
- [ ] Redirect to Shopify checkout URL (webview or external browser)
- [ ] **Alternative**: Implement headless checkout with Square payment processing
- [ ] Handle checkout completion callback
- [ ] Display Shopify order confirmation
- [ ] Clear Shopify cart after successful checkout

---

### Week 7: Admin Dashboard - Order Management

#### 7.1 Admin Authentication
- [ ] Create admin login screen
- [ ] Implement Firebase Authentication (email/password)
- [ ] Build login form with validation
- [ ] Handle authentication errors
- [ ] Implement "Remember Me" functionality
- [ ] Add password reset flow (email-based)
- [ ] Create auth context/store for admin user
- [ ] Implement auto-logout after inactivity
- [ ] Add route guards for admin screens

#### 7.2 Admin Dashboard - Overview
- [ ] Create admin dashboard home screen
- [ ] Display key metrics:
  - Orders today count
  - Revenue today
  - Pending orders count
  - Active locations count
- [ ] Show recent orders list (last 10)
- [ ] Add quick action buttons:
  - View All Orders
  - Manage Locations
  - Menu Settings
- [ ] Display real-time order notifications
- [ ] Show current timestamp and auto-refresh indicator

#### 7.3 Order Management - Orders List
- [ ] Create orders list screen
- [ ] Fetch orders from Firebase in real-time (Firestore onSnapshot)
- [ ] Display orders in cards or list items:
  - Order number
  - Customer name
  - Order time
  - Location
  - Total amount
  - Status badge
- [ ] Implement order filtering by:
  - Status (pending, confirmed, preparing, ready, completed)
  - Date range
  - Location
- [ ] Add order search by customer name or order number
- [ ] Show order count per status
- [ ] Implement pull-to-refresh
- [ ] Add order status filter tabs

#### 7.4 Order Detail & Status Management
- [ ] Create order detail screen
- [ ] Display full order information:
  - Order number and timestamp
  - Customer info (name, email, phone)
  - Location and estimated wait time
  - Items with customizations and quantities
  - Price breakdown (subtotal, tax, total)
  - Payment status
  - Current status and timeline
- [ ] Implement status update buttons:
  - "Confirm Order"
  - "Start Preparing"
  - "Mark as Ready"
  - "Mark as Completed"
  - "Cancel Order"
- [ ] Add status change confirmation dialogs
- [ ] Update order status in Firebase
- [ ] Send push notification to customer on status change (future: Phase 2)
- [ ] Add order notes/comments section (admin-only)
- [ ] Show order history log

#### 7.5 Real-time Order Notifications
- [ ] Implement Firestore listener for new orders
- [ ] Show in-app notification when new order arrives
- [ ] Play sound alert for new orders (optional)
- [ ] Add badge on admin orders tab with pending count
- [ ] Create notification permission request (for future push notifications)

---

### Week 7-8: Admin Dashboard - Menu & Location Management

#### 8.1 Menu Item Visibility Control
- [ ] Create menu management screen in admin
- [ ] Fetch menu items from Square (or from cache)
- [ ] Display all menu items in list with:
  - Item image thumbnail
  - Item name and category
  - Price
  - Online availability toggle switch
- [ ] Implement category filtering
- [ ] Add search for items
- [ ] Create toggle switch component for availability
- [ ] Update availability in Firebase `menuItemVisibility` collection
- [ ] Sync changes in real-time
- [ ] Show last updated timestamp and admin name
- [ ] Add bulk actions (enable/disable multiple items)
- [ ] Show confirmation for bulk changes

#### 8.2 Location Management UI (Admin)
- [ ] Create location management screen in admin (if not done in Week 3-4)
- [ ] Display list of all locations with:
  - Name and address
  - Online ordering status (enabled/disabled)
  - Active status
  - Edit and deactivate buttons
- [ ] Implement "Add Location" button and form
- [ ] Implement "Edit Location" functionality
- [ ] Add validation for all location fields
- [ ] Add confirmation for location deactivation
- [ ] Show number of orders per location today
- [ ] Add ability to quickly update estimated wait time per location
- [ ] Test location CRUD operations thoroughly

#### 8.3 Admin Settings
- [ ] Create admin settings screen
- [ ] Allow admin to update their profile (name, email)
- [ ] Add change password functionality
- [ ] Show app version and build info
- [ ] Add "Sign Out" button
- [ ] Display Firebase sync status

---

### Week 8: Web Build, Mobile Build & Testing

#### 9.1 Web Build Configuration (Vercel)
- [ ] Configure Expo for web builds (`npx expo install react-native-web`)
- [ ] Test web build locally (`npx expo start --web`)
- [ ] Fix any web-specific issues (styles, navigation, components)
- [ ] Configure responsive design for desktop screens
- [ ] Set up Vercel account and connect Git repository
- [ ] Configure Vercel project settings
- [ ] Add environment variables in Vercel dashboard
- [ ] Set up custom domain (if ready)
- [ ] Configure build command: `npx expo export:web`
- [ ] Deploy to Vercel staging environment
- [ ] Test deployed web app thoroughly

#### 9.2 iOS Build Configuration
- [ ] Set up Apple Developer account ($99/year)
- [ ] Create App ID and provisioning profiles
- [ ] Configure app.json for iOS:
  - Bundle identifier
  - App name
  - Icons and splash screen
  - Permissions (location, camera if needed later)
- [ ] Test on iOS Simulator
- [ ] Fix iOS-specific issues
- [ ] Set up EAS (Expo Application Services) account
- [ ] Configure eas.json for iOS builds
- [ ] Run EAS build: `eas build --platform ios`
- [ ] Download and test .ipa file on physical device via TestFlight

#### 9.3 Android Build Configuration
- [ ] Set up Google Play Console account ($25 one-time)
- [ ] Configure app.json for Android:
  - Package name
  - App name
  - Icons and splash screen
  - Permissions (location, etc.)
- [ ] Test on Android Emulator
- [ ] Fix Android-specific issues
- [ ] Configure eas.json for Android builds
- [ ] Generate upload keystore for Play Store
- [ ] Run EAS build: `eas build --platform android`
- [ ] Test .apk/.aab on physical Android device

#### 9.4 Cross-Platform Testing
- [ ] Test all features on web (Chrome, Safari, Firefox)
- [ ] Test all features on iOS (iPhone and iPad)
- [ ] Test all features on Android (phone and tablet)
- [ ] Test responsive design on different screen sizes
- [ ] Test location selection flow on all platforms
- [ ] Test menu browsing and item customization
- [ ] Test cart functionality and persistence
- [ ] Test checkout and payment flow (sandbox mode)
- [ ] Test Shopify product browsing and checkout
- [ ] Test admin login and dashboard
- [ ] Test order management and status updates
- [ ] Test menu visibility toggles
- [ ] Test location management

#### 9.5 End-to-End Testing
- [ ] Place test orders on all platforms
- [ ] Verify orders appear in admin dashboard
- [ ] Test order status updates
- [ ] Verify Square orders appear in Square Dashboard
- [ ] Test Shopify orders completion
- [ ] Test payment processing with real test cards
- [ ] Verify email notifications (if implemented)
- [ ] Test error scenarios (network failures, API errors)
- [ ] Test edge cases (empty cart, invalid inputs, etc.)

---

### Week 8-9: Polish, Security & Pre-Launch

#### 10.1 UI/UX Polish
- [ ] Add your brand logo, colors, and fonts
- [ ] Replace placeholder images with real photos
- [ ] Add smooth animations and transitions
- [ ] Implement loading skeletons for better perceived performance
- [ ] Add haptic feedback for button presses (mobile)
- [ ] Ensure consistent spacing and typography
- [ ] Test and improve touch targets for mobile
- [ ] Add success animations (Lottie) for order completion
- [ ] Implement error illustrations for empty/error states
- [ ] Test accessibility (font scaling, color contrast)

#### 10.2 Performance Optimization
- [ ] Implement image optimization and lazy loading
- [ ] Optimize bundle size (remove unused dependencies)
- [ ] Add code splitting where possible
- [ ] Implement React Query for efficient data caching
- [ ] Optimize Firestore queries and indexes
- [ ] Reduce unnecessary re-renders
- [ ] Test app performance on low-end devices
- [ ] Optimize web build for fast loading
- [ ] Test on slow network (3G simulation)
- [ ] Measure and improve Time to Interactive

#### 10.3 Security Implementation
- [ ] Review Firestore security rules for admin-only access
- [ ] Ensure all API keys are in environment variables
- [ ] Implement rate limiting on Vercel serverless functions
- [ ] Add input validation on all forms
- [ ] Sanitize user inputs to prevent XSS
- [ ] Use HTTPS for all API calls
- [ ] Implement secure payment tokenization
- [ ] Add CSRF protection for admin actions
- [ ] Review and fix any security vulnerabilities
- [ ] Enable Firebase App Check (optional but recommended)

#### 10.4 Error Handling & Logging
- [ ] Implement global error boundary for React errors
- [ ] Add error logging service (Sentry or Firebase Crashlytics)
- [ ] Log all API errors with context
- [ ] Show user-friendly error messages
- [ ] Add retry mechanisms for failed requests
- [ ] Implement offline detection and messaging
- [ ] Log payment processing errors
- [ ] Add analytics tracking (Firebase Analytics or Mixpanel)
- [ ] Track key user events (order placed, location selected, etc.)

#### 10.5 Content & Copy
- [ ] Add compelling homepage content with hero image
- [ ] Write clear product descriptions (or import from Shopify)
- [ ] Add About Us page with company story
- [ ] Create Contact Us page with locations and form
- [ ] Write FAQ page for common questions
- [ ] Add Terms of Service page
- [ ] Add Privacy Policy page
- [ ] Write clear error messages throughout app
- [ ] Add helpful empty state messages
- [ ] Review all copy for tone and clarity

---

### Week 9-10: Production Setup & Launch

#### 11.1 Production Environment Setup
- [ ] Create production Firebase project
- [ ] Configure production Firestore database and security rules
- [ ] Set up production Firebase Authentication
- [ ] Add production Square API credentials
- [ ] Add production Shopify API credentials
- [ ] Configure production environment variables in Vercel
- [ ] Set up production EAS build profiles
- [ ] Test all integrations in production environment
- [ ] Create first admin account in production

#### 11.2 Initial Data Setup
- [ ] Add two current locations to production Firestore
- [ ] Verify Square menu syncing for both locations
- [ ] Set estimated wait times for each location
- [ ] Configure menu item online availability
- [ ] Test location selection and menu display
- [ ] Verify all data displays correctly

#### 11.3 App Store Preparation - iOS
- [ ] Create App Store Connect listing
- [ ] Write app description and keywords
- [ ] Create app screenshots for all required device sizes
- [ ] Design app preview video (optional but recommended)
- [ ] Set up app pricing (free)
- [ ] Configure age rating
- [ ] Add privacy policy URL
- [ ] Submit for App Store review
- [ ] Respond to any review feedback
- [ ] **Note**: Allow 1-2 weeks for review process

#### 11.4 App Store Preparation - Android
- [ ] Create Google Play Store listing
- [ ] Write app description and short description
- [ ] Create app screenshots for phones and tablets
- [ ] Design feature graphic and icon
- [ ] Set up app pricing (free)
- [ ] Complete content rating questionnaire
- [ ] Add privacy policy URL
- [ ] Upload production .aab file
- [ ] Submit for Google Play review
- [ ] **Note**: Allow 3-7 days for review process

#### 11.5 Web Deployment
- [ ] Deploy production build to Vercel
- [ ] Configure custom domain with SSL
- [ ] Test production web app thoroughly
- [ ] Set up Google Analytics or analytics platform
- [ ] Configure SEO meta tags
- [ ] Submit sitemap to Google Search Console
- [ ] Test payment processing with small real transactions
- [ ] Verify email delivery if implemented

#### 11.6 Soft Launch Testing
- [ ] Invite staff to test app on all platforms
- [ ] Place real test orders (small amounts)
- [ ] Verify orders flow through to Square POS correctly
- [ ] Test Shopify orders complete successfully
- [ ] Monitor Firebase and Vercel logs for errors
- [ ] Test admin dashboard with real orders
- [ ] Collect feedback from staff
- [ ] Fix any critical bugs found
- [ ] Perform final security check

#### 11.7 Launch Checklist
- [ ] Verify web app is live and accessible
- [ ] Confirm iOS app is approved and published
- [ ] Confirm Android app is approved and published
- [ ] Test app downloads from App Store and Play Store
- [ ] Verify all payment processing works in production
- [ ] Set up monitoring and alerts for errors
- [ ] Prepare customer support email/phone
- [ ] Create launch announcement materials
- [ ] Update social media with app links
- [ ] Send email to existing customers (if you have list)

#### 11.8 Launch Day
- [ ] Monitor app performance and errors closely
- [ ] Track downloads and user registrations
- [ ] Monitor order volume and success rate
- [ ] Be ready to respond to customer support inquiries
- [ ] Fix any urgent bugs immediately
- [ ] Celebrate your launch! 🎉

---

## PHASE 2: POST-HOLIDAY ENHANCEMENTS

### Phase 2.1 User Accounts & Authentication (January)

#### User Registration & Login
- [ ] Design user account data model in Firestore
- [ ] Add customer registration flow
- [ ] Implement email/password login
- [ ] Add social login (Google, Apple)
- [ ] Implement password reset flow
- [ ] Create user profile screen
- [ ] Allow profile editing (name, email, phone, address)
- [ ] Add saved addresses management
- [ ] Implement account deletion

#### Order History
- [ ] Link orders to user accounts
- [ ] Create order history screen
- [ ] Show past orders with details
- [ ] Implement "Reorder" functionality
- [ ] Add order tracking (if real-time updates available)
- [ ] Show order receipts
- [ ] Add favorite items feature
- [ ] Implement quick reorder from favorites

---

### Phase 2.2 Custom Loyalty Program (February)

#### Loyalty System Design
- [ ] Design loyalty program rules:
  - Points per dollar spent? (e.g., 10 points per $1)
  - Points per order? (e.g., 100 points per order)
  - Reward tiers and redemption values
- [ ] Create Firestore schema for loyalty:
  ```
  loyaltyAccounts/{userId}
  - points: number
  - lifetimePoints: number
  - tier: string
  - joinedAt: timestamp
  
  loyaltyTransactions/{transactionId}
  - userId: string
  - orderId: string
  - pointsEarned: number
  - pointsSpent: number
  - type: "earn" | "redeem"
  - createdAt: timestamp
  ```

#### Loyalty Implementation
- [ ] Implement points earning on order completion
- [ ] Create loyalty dashboard for users
- [ ] Show points balance prominently
- [ ] Display points history and transactions
- [ ] Create rewards catalog
- [ ] Implement rewards redemption at checkout
- [ ] Apply point discounts to order total
- [ ] Show loyalty tier and benefits
- [ ] Add loyalty badge/icon throughout app
- [ ] Create admin view for loyalty management
- [ ] Add ability to adjust user points manually (admin)
- [ ] Track loyalty program analytics

---

### Phase 2.3 Gift Cards System (March)

#### Gift Card Provider Selection & Integration
- [ ] Research gift card solutions (Square Gift Cards or third-party)
- [ ] Choose provider based on integration complexity
- [ ] Set up gift card provider account
- [ ] Obtain API credentials

#### Gift Card Purchase Flow
- [ ] Create gift card purchase screen
- [ ] Design gift card amount selection (preset or custom)
- [ ] Add recipient information form
- [ ] Implement gift card design/theme selection
- [ ] Add delivery scheduling (immediate or future date)
- [ ] Integrate payment processing for gift card purchases
- [ ] Create gift card delivery system (email)
- [ ] Generate unique gift card codes
- [ ] Store gift card records in Firestore or provider system

#### Gift Card Redemption
- [ ] Add gift card input field in checkout
- [ ] Implement gift card validation
- [ ] Check gift card balance
- [ ] Apply gift card to order total
- [ ] Handle partial redemption
- [ ] Update gift card balance after use
- [ ] Show applied gift card in order summary
- [ ] Create gift card balance checker page

#### Gift Card Management
- [ ] Build admin interface for gift card overview
- [ ] Show gift card sales and usage analytics
- [ ] Allow manual gift card issuance
- [ ] Implement gift card cancellation/refund
- [ ] Track gift card redemption rates

---

### Phase 2.4 Seasonal Posts & Content Management (April)

#### Content Management System
- [ ] Choose headless CMS (Contentful, Sanity, or custom in Firebase)
- [ ] Design content/post data model
- [ ] Create Firestore collections for posts:
  ```
  posts/{postId}
  - title: string
  - slug: string
  - content: string (rich text)
  - excerpt: string
  - featuredImage: string
  - category: string
  - tags: array
  - publishDate: timestamp
  - expiryDate: timestamp (optional)
  - status: "draft" | "published" | "archived"
  - author: string
  - createdAt: timestamp
  ```

#### Customer-Facing Content Display
- [ ] Create blog/news listing screen
- [ ] Build individual post detail screen
- [ ] Display featured post on homepage
- [ ] Implement category filtering
- [ ] Add post search functionality
- [ ] Show related posts
- [ ] Add social sharing buttons
- [ ] Implement promotional banner system

#### Admin Content Management
- [ ] Build posts list screen in admin
- [ ] Create rich text editor for post creation
- [ ] Add image upload for post featured image
- [ ] Implement post scheduling
- [ ] Add draft/publish workflow
- [ ] Create post preview functionality
- [ ] Add category and tag management
- [ ] Build promotional banner creator
- [ ] Schedule banners with start/end dates
- [ ] Track post views and engagement

---

### Phase 2.5 Advanced Admin Features (May)

#### Enhanced Analytics Dashboard
- [ ] Build comprehensive analytics dashboard
- [ ] Display revenue trends (daily, weekly, monthly charts)
- [ ] Show revenue by location breakdown
- [ ] Display top-selling items
- [ ] Show customer metrics (new vs returning)
- [ ] Track average order value over time
- [ ] Display peak hours heatmap
- [ ] Show conversion funnel (visits → orders)
- [ ] Add custom date range selection
- [ ] Implement data export (CSV)

#### Admin User Management
- [ ] Create admin users management screen
- [ ] Add role-based access control:
  - Super Admin (full access)
  - Manager (location-specific access)
  - Staff (order monitoring only)
- [ ] Implement multi-admin user creation
- [ ] Set location permissions per admin
- [ ] Add admin activity logging
- [ ] Show admin user list with roles
- [ ] Implement admin user deactivation

#### Advanced Order Management
- [ ] Add order refund functionality
- [ ] Implement order cancellation with reason tracking
- [ ] Create customer communication system (SMS/email from admin)
- [ ] Add order notes and internal comments
- [ ] Implement order history export
- [ ] Add printing functionality for order tickets
- [ ] Create order modification capability
- [ ] Build customer feedback/rating system

---

### Phase 2.6 Delivery Integration (If Needed)

#### Delivery Service Integration
- [ ] Choose delivery partner (DoorDash Drive, Uber Direct, or in-house)
- [ ] Set up delivery service account
- [ ] Implement delivery API integration
- [ ] Add delivery address validation
- [ ] Calculate delivery fees and estimated time
- [ ] Add delivery option in checkout
- [ ] Track delivery status in real-time
- [ ] Show delivery driver location (if available)
- [ ] Handle delivery-specific order flow

---

### Phase 2.7 Push Notifications

#### Push Notification Setup
- [ ] Configure Firebase Cloud Messaging (FCM)
- [ ] Set up Apple Push Notification Service (APNs) for iOS
- [ ] Implement push notification permissions request
- [ ] Store device tokens in Firestore
- [ ] Create notification service layer

#### Notification Implementation
- [ ] Send order confirmation push notification
- [ ] Send order status update notifications
- [ ] Send "Order Ready for Pickup" notification
- [ ] Send promotional notifications (with user opt-in)
- [ ] Implement notification preferences in user profile
- [ ] Allow users to opt-out of marketing notifications
- [ ] Test notifications on iOS and Android
- [ ] Track notification delivery and open rates

---

### Phase 2.8 Additional Features

#### Enhanced Search & Discovery
- [ ] Implement advanced menu search with filters
- [ ] Add "Recommended for You" based on order history
- [ ] Show "Trending Items" or "Popular Now"
- [ ] Create "Frequently Bought Together" suggestions
- [ ] Implement voice search (optional)

#### Social Features
- [ ] Add item reviews and ratings
- [ ] Allow users to upload photos with reviews
- [ ] Implement social sharing (share favorite items)
- [ ] Create referral program (give $5, get $5)
- [ ] Add Instagram feed integration on homepage

#### Catering & Bulk Orders (If Applicable)
- [ ] Create catering menu section
- [ ] Build bulk order form with advanced notice
- [ ] Implement catering-specific pricing
- [ ] Add order scheduling for future dates
- [ ] Create catering order management in admin

#### Subscriptions (If Applicable)
- [ ] Design coffee subscription offerings
- [ ] Implement recurring billing (Stripe or Square Subscriptions)
- [ ] Create subscription management UI
- [ ] Allow subscription pause/cancel
- [ ] Implement subscription delivery scheduling

---

## ONGOING: Maintenance & Optimization

### Regular Maintenance Tasks
- [ ] Monitor app performance and crash reports
- [ ] Update dependencies regularly for security patches
- [ ] Review and optimize Firestore usage and costs
- [ ] Monitor Square and Shopify API usage
- [ ] Review analytics and user feedback
- [ ] Fix bugs reported by users
- [ ] Optimize app bundle size
- [ ] Test on new iOS and Android versions
- [ ] Update app screenshots and store listings
- [ ] Respond to app store reviews

### Continuous Improvement
- [ ] Collect and analyze user feedback
- [ ] A/B test UI changes and flows
- [ ] Optimize checkout conversion rate
- [ ] Improve app load time and performance
- [ ] Enhance admin dashboard based on manager feedback
- [ ] Add features based on customer requests
- [ ] Monitor competitor apps for ideas
- [ ] Stay updated on Square and Shopify API changes

---

## Technical Architecture Summary

### Tech Stack
- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: Expo Router (file-based routing)
- **State Management**: Zustand or React Context + React Query
- **UI Components**: React Native Paper or NativeBase
- **Backend**: Firebase (Firestore, Authentication, Storage)
- **Serverless Functions**: Vercel Edge Functions
- **Payment Processing**: Square Web Payments SDK
- **E-commerce**: Shopify Storefront API (GraphQL)
- **Maps**: react-native-maps or Google Maps Static API
- **Analytics**: Firebase Analytics
- **Error Tracking**: Sentry or Firebase Crashlytics
- **Push Notifications**: Firebase Cloud Messaging
- **Deployment**:
  - Web: Vercel
  - iOS: EAS + App Store
  - Android: EAS + Google Play

### Key Integrations
1. **Square**: Catalog API (menu), Orders API (orders), Payments API (payment processing)
2. **Shopify**: Storefront API (products, checkout)
3. **Firebase**: Firestore (database), Authentication (admin), Storage (images), FCM (push notifications)
4. **Vercel**: Web hosting, serverless API endpoints

---

## Success Metrics & KPIs

### Track These Metrics Post-Launch
- **Downloads**: App downloads from App Store and Google Play
- **Daily Active Users (DAU)**: Users who open the app daily
- **Order Conversion Rate**: % of users who complete an order
- **Average Order Value (AOV)**: Average $ per order
- **Cart Abandonment Rate**: % of carts not checked out
- **Payment Success Rate**: % of successful payments
- **Customer Retention**: % of users who order again
- **Revenue**: Daily, weekly, monthly revenue
- **Popular Items**: Top-selling menu items
- **Peak Order Times**: Busiest hours/days
- **Location Performance**: Orders per location
- **App Performance**: Load time, crash rate, errors

---

## Risk Mitigation & Contingency Plans

### Potential Risks
1. **App Store Rejection**: Allow 2-3 weeks for review, have backup launch date
2. **Payment Processing Issues**: Test thoroughly with small real transactions before launch
3. **Square/Shopify API Changes**: Monitor API documentation, have fallback caching
4. **Holiday Deadline Pressure**: Prioritize core features, defer nice-to-haves to Phase 2
5. **Cross-Platform Bugs**: Test early and often on all platforms
6. **Performance Issues**: Optimize early, monitor performance metrics

### Contingency Plans
- **If behind schedule**: Launch web-only first, then release mobile apps in January
- **If payment integration delayed**: Use Shopify checkout for all payments temporarily
- **If Square API issues**: Use cached menu data, delay real-time order submission
- **If app store rejection**: Address feedback immediately, use web app as primary channel

---

## Budget Considerations

### Required Costs
- **Apple Developer Account**: $99/year
- **Google Play Console**: $25 one-time
- **Firebase**: Free tier likely sufficient initially, Blaze plan ~$25-50/month
- **Vercel**: Free tier for web, Pro ~$20/month if needed
- **Domain**: ~$15/year
- **EAS Builds**: Free tier (limited builds), ~$29/month for unlimited
- **Total Phase 1**: ~$150-200 upfront + ~$50-100/month

### Optional Costs
- **Analytics**: Firebase (free) or Mixpanel (~$25/month)
- **Error Tracking**: Sentry (free tier or ~$26/month)
- **Email Service**: SendGrid (free tier or ~$15/month)
- **SMS Notifications**: Twilio (~$0.01 per SMS)
- **Third-party Services**: Gift cards, loyalty platform, etc. (varies)

---

## Timeline Summary

### Phase 1 - Holiday Launch (8-10 weeks)
- **Week 1-2**: Setup & Foundation
- **Week 2-3**: Core UI Components & Navigation
- **Week 3-4**: Location Management & Square Menu
- **Week 4-5**: Shopping Cart & Square Orders
- **Week 5-6**: Square Payment Integration
- **Week 6**: Shopify Integration
- **Week 7**: Admin Order Management
- **Week 7-8**: Admin Menu & Location Management
- **Week 8**: Builds & Testing
- **Week 8-9**: Polish & Security
- **Week 9-10**: Production Setup & Launch
- **+ 1-2 weeks**: App store review buffer

**Target Launch**: Early December (before holiday rush)

### Phase 2 - Post-Holiday (4-6 months)
- **January**: User Accounts & Order History
- **February**: Custom Loyalty Program
- **March**: Gift Cards System
- **April**: Seasonal Posts & Content Management
- **May+**: Advanced Admin Features & Additional Enhancements

---

## Important Notes

### Development Best Practices
- Commit code regularly with clear messages
- Test on physical devices frequently, not just simulators
- Use TypeScript strictly for type safety
- Keep components small and reusable
- Write clear comments for complex logic
- Use environment variables for all API keys and secrets
- Never commit sensitive data to Git
- Test payment flows thoroughly in sandbox before production
- Optimize images and assets for mobile
- Handle offline scenarios gracefully

### Working with Cursor AI
- Break down tasks into small, specific prompts
- Test each feature immediately after implementation
- Ask for code review and suggestions
- Request explanations for complex code
- Use Cursor for debugging and troubleshooting
- Ask for best practices and optimization tips
- Request security reviews for sensitive code

### Critical for Holiday Launch
- **Start immediately** - 8-10 weeks is tight!
- **Test payment processing early** - this is critical and can have issues
- **Submit to app stores by Week 9** - allow time for review
- **Have backup plans** - if delays occur, launch web first
- **Don't add scope** - stick to Phase 1 features only
- **Test on real devices** - don't rely only on simulators
- **Monitor closely after launch** - be ready for quick fixes

---

## Resources & Documentation

### Official Documentation
- [ ] Expo Documentation: https://docs.expo.dev
- [ ] React Native Documentation: https://reactnative.dev
- [ ] Square API Docs: https://developer.squareup.com
- [ ] Shopify Storefront API: https://shopify.dev/api/storefront
- [ ] Firebase Documentation: https://firebase.google.com/docs
- [ ] Vercel Documentation: https://vercel.com/docs

### Helpful Tools
- [ ] Square API Explorer: Test Square API calls
- [ ] Shopify GraphiQL: Test Shopify GraphQL queries
- [ ] Firebase Console: Database and auth management
- [ ] EAS CLI: Build and submit apps
- [ ] React Native Debugger: Debug React Native apps

---

## Getting Started - Next Steps

### Immediate Actions (Do These First!)
1. [ ] Review and confirm this plan with team/stakeholders
2. [ ] Verify access to Square API and obtain credentials
3. [ ] Verify access to Shopify API and obtain credentials
4. [ ] Set up Firebase projects (dev and prod)
5. [ ] Purchase Apple Developer and Google Play accounts
6. [ ] Set up Vercel account
7. [ ] Gather all brand assets (logo, colors, fonts, photos)
8. [ ] Start with Phase 1, Week 1 tasks
9. [ ] Set up development environment and dependencies
10. [ ] Begin coding with Cursor AI!

---

**Good luck with your Yellow Bike Coffee app! This is an exciting project. Stay focused on the Phase 1 MVP, test thoroughly, and you'll have a successful launch before the holidays.** 🚴‍♂️☕📱

**Remember**: Quality over quantity. A polished, bug-free app with core features is better than a feature-rich app with problems. You can always add Phase 2 features after a successful launch!
