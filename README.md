# Abu Ayoub Hotels & Tours

نظام إدارة الفنادق والرحلات السياحية / Hotel and tour management system.
Designed & Developed by Abdullah Ayoub

## Architecture
- Front end: single-page app (Arabic/English, mobile and desktop), hosted on GitHub Pages.
- Back end: Google Apps Script web app (JSON API, token sessions, role checks).
- Database: Google Sheets, one sheet per table (see ERD).
- Passwords are stored as salted SHA-256 hashes. Roles: `customer`, `admin`. Every admin action is checked on the server.

## ERD
```mermaid
erDiagram
  USERS ||--o{ BOOKINGS : makes
  USERS ||--o{ SESSIONS : has
  HOTELS ||--o{ ROOMS : contains
  ROOMS ||--o{ BOOKINGS : "booked as hotel"
  TRIPS ||--o{ BOOKINGS : "booked as trip"
  BOOKINGS ||--o{ PAYMENTS : "paid by"
  USERS { string id PK
    string name
    string email UK
    string phone
    string passHash
    string salt
    string role
    string status }
  HOTELS { string id PK
    string nameAr
    string nameEn
    string city
    int stars
    string image
    string status }
  ROOMS { string id PK
    string hotelId FK
    string type
    int capacity
    number pricePerNight
    int totalUnits
    string status }
  TRIPS { string id PK
    string titleAr
    string titleEn
    date startDate
    int days
    number pricePerPerson
    int capacity
    string status }
  BOOKINGS { string id PK
    string ref UK
    string type
    string userId FK
    string itemId FK
    date checkIn
    date checkOut
    int travelers
    number total
    string status }
  PAYMENTS { string id PK
    string bookingId FK
    number amount
    string method
    string status
    datetime paidAt }
  SESSIONS { string token PK
    string userId FK
    datetime expiresAt }
```

## Booking status
`pending` (awaiting payment) -> `confirmed` (paid) -> `completed`; `cancelled` at any time under the cancellation policy
(hotel: free up to 48 hours before check-in, then one night; trip: free up to 72 hours before departure, then 25%).
Payments are simulated (no real card processing): only the method and last 4 digits are recorded.
