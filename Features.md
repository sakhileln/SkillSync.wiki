## Authentication
1. Purpose: Secure user access.
2. Implementation: Use Firebase Authentication for login and sign-up functionality.
3. Database Integration:
   * Store user details (e.g., name, email, role).
   * Maintain user roles such as mentor or peer.

## Booking System
1. **Mentor Sessions**:
   * Fetch and display a list of available mentors.
   * Request a meeting with selected mentors.
2. **Peer Sessions**:
   * Search for peers by availability or expertise.
   * Schedule one-on-one meetings.

## Google Calendar Integration
1. **Purpose**: Ensure meeting schedules are visible and manageable.
2. **Features**:
   * Create calendar events for confirmed bookings.
   * Send invites to all participants automatically.
   * Enforce meeting times strictly on weekdays between 07:00 and 17:00.

## CLI Functionality
The application will be developed using the `click` library to ensure a user-friendly terminal interface. _The following menu options will be available_:
   * **Login**: Authenticate the user.
   * **View Workshops**: List upcoming workshops and mentors available for booking.
   * **Request Meeting**: Request a mentor or peer session.
   * **View Bookings**: Display a list of all confirmed bookings.
   * **Cancel Booking**: Allow users to cancel an existing booking.
