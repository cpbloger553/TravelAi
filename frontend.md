# Frontend Working Flow

## Overview
The frontend is a Next.js application built with React, TypeScript, and Tailwind CSS. It provides a user interface for selecting travel destinations (including custom user-defined destinations), choosing tours, interacting with an AI chatbot for recommendations, and completing bookings with payment integration. Features include background audio, authentication, and receipt generation.

## Key Components and Flow

### 1. Initial Page Load
- **HeroSection**: Displays a welcome message and introduction to TravelAI.
- **DestinationSelector**: Shows an interactive map of India with markers for predefined destinations and user-added custom destinations, plus a dropdown selector.
- Background audio plays automatically (TravelAI Voice Note Background.mp3).
- **AIChatbot**: Floating chatbot for user assistance and recommendations.

### 2. Destination Selection
- User can select a destination either by:
  - Clicking on a marker on the map
  - Choosing from the dropdown list
- Custom destinations can be added by users and are stored in localStorage.
- Upon selection, the `selectedLocation` state is updated, and the map centers on the chosen location.

### 3. Tour Selection
- **TourGrid**: Appears after destination selection, displaying available tours for the chosen location.
- Each tour card shows:
  - Tour image
  - Tour name
  - Price (in ₹)
  - Category (e.g., family, couple, friends)
  - Selection button
- Users can select multiple tours, with visual feedback for selected items.
- Total price is calculated and displayed on the "Plan Trip" button.

### 4. Authentication Check
- When "Plan Trip" is clicked:
  - If user is not authenticated (`isAuthenticated` is false), a login modal appears.
  - **LoginForm**: Form with email and password fields, option to switch to register.
  - **RegisterForm**: Registration form for new users.
  - Mock authentication: Accepts predefined credentials.
  - Upon successful login/registration, user data is stored in Zustand store (`authStore`).
  - Routes to `/booking` page.

### 5. Booking Details (/booking page)
- **BookingDetails**: Provides detailed booking interface.
- Date selection with availability check (mock random availability).
- Seat count selection based on availability.
- Lists all selected tours with prices.
- Calculates total amount including seat multiplier.
- "Proceed to Secure Payment" button routes to `/payment`.

### 6. Payment Processing (/payment page)
- **PaymentSection**: Wraps the payment component.
- **PaymentComponent**: Handles secure payment processing (Stripe integration).
- Upon successful payment, displays receipt with trip details, images, and print option.
- Sends email receipt to user.

## State Management
- **authStore** (Zustand): Manages user authentication state, including user data and login status.
- Local component state in `page.tsx`:
  - `selectedLocation`: Currently chosen destination
  - `selectedTours`: Array of selected tour names
  - `plannedTours`: Array of tour objects for booking
  - `showLogin`, `showRegister`: UI state flags
  - `customDestinations`: User-defined destinations stored in localStorage
- localStorage usage:
  - `selectedLocation`, `plannedTours`: Persisted for booking flow
  - `selectedDate`, `selectedSeatsCount`: Set during booking
  - `totalPrice`: Calculated for payment
  - `customDestinations`: User-added destinations

## Data Flow
1. User selects destination → Updates `selectedLocation` → Renders TourGrid
2. User selects tours → Updates `selectedTours` → Calculates total price
3. User clicks "Plan Trip" → Checks authentication → Shows login/register modal if needed
4. After authentication → Saves to localStorage → Routes to `/booking`
5. On `/booking` → Loads from localStorage → Shows BookingDetails with date/seat selection
6. User proceeds → Saves date/seats to localStorage → Routes to `/payment`
7. On `/payment` → Loads from localStorage → Shows PaymentSection
8. On payment success → Sends email receipt → Shows receipt page with print option

## Key Features
- Responsive design with Tailwind CSS and glassmorphism effects
- Interactive map using Leaflet with predefined and custom destinations
- AI-powered chatbot for travel assistance and recommendations
- Background audio for enhanced user experience
- User registration and login system
- Custom destination creation and management
- Date and seat availability checking (mock implementation)
- Secure payment processing with Stripe
- Email receipt generation and sending
- Receipt printing functionality
- localStorage persistence for booking flow
- Conditional rendering based on user actions and authentication status