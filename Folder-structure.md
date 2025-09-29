SOEN_341/

├── backend/                            # Express.js Backend API
│   ├── index.js                        # Main server entry point
│   ├── package.json                    # Backend dependencies & scripts
│   ├── config/                         # Configuration files (database, redis, jwt, email)
│   ├── middleware/                     # Express middleware functions (auth, validation, error handling)
│   ├── models/                         # Database models (SUser, Event, Ticket, etc.)
│   ├── routes/                         # API route handlers (auth, events, tickets, admin)
│   ├── services/                       # Business logic layer (auth, event, ticket services)
│   ├── utils/                          # Utility functions (logger, encryption, file upload, helpers)
│   ├── database/                       # Database management
│   │   ├── migrations/                 # Database schema migrations
│   │   └── seeders/                    # Sample data population
│   ├── uploads/                        # File storage directory
│   │   ├── qr-codes/                   # Generated QR code images
│   │   ├── event-images/               # Event banner images
│   │   ├── user-avatars/               # User profile pictures
│   │   └── documents/                  # Other uploaded files
│   └── tests/                          # Backend test suite
│       ├── unit/                       # Unit tests for individual functions
│       │   ├── services/               # Service layer unit tests
│       │   ├── models/                 # Model unit tests
│       │   ├── middleware/             # Middleware unit tests
│       │   ├── utils/                  # Utility function tests
│       │   └── config/                 # Configuration tests
│       ├── integration/                # Integration tests
│       │   ├── routes/                 # API endpoint tests
│       │   └── database/               # Database integration tests
│       ├── fixtures/                   # Test data files (JSON)
│       └── helpers/                    # Test utility functions
│
├── frontend/                           # React Frontend Application
│   ├── package.json                    # Frontend dependencies & scripts
│   ├── public/                         # Static assets
│   │   └── images/                     # Static images
│   └── src/                            # Source code
│       ├── components/                 # Reusable UI components
│       │   ├── common/                 # Common UI components (Header, Footer, Button, etc.)
│       │   ├── auth/                   # Authentication components (Login, Register forms)
│       │   ├── events/                 # Event-related components (EventCard, EventList, etc.)
│       │   ├── tickets/                # Ticket-related components (TicketCard, QRScanner, etc.)
│       │   ├── dashboard/              # Dashboard components (Student, Organizer, Admin dashboards)
│       │   └── ai/                     # AI chatbot components (ChatInterface, ChatMessage, etc.)
│       ├── pages/                      # Page components (HomePage, EventsPage, LoginPage, etc.)
│       ├── hooks/                      # Custom React hooks (useAuth, useEvents, etc.)
│       ├── context/                    # React Context providers (AuthContext, ThemeContext, etc.)
│       ├── services/                   # API service functions (authService, eventService, etc.)
│       ├── utils/                      # Frontend utilities (helpers, validators, formatters)
│       ├── styles/                     # Styling files (CSS, component styles)
│       └── tests/                      # Frontend test suite
│           ├── __tests__/              # Co-located component tests
│           │   ├── components/         # Component tests
│           │   ├── pages/              # Page tests
│           │   ├── hooks/              # Hook tests
│           │   ├── services/           # Service tests
│           │   └── utils/              # Utility tests
│           ├── __mocks__/              # Mock files for testing
│           └── utils/                  # Test utility functions
│
├── shared/                             # Shared utilities & types
│   └── src/                            # Shared source code
│       ├── types/                      # TypeScript type definitions (User, Event, Ticket interfaces)
│       ├── constants/                  # Application constants (API URLs, error messages, etc.)
│       ├── utils/                      # Shared utility functions (date formatting, validation, etc.)
│       ├── validators/                 # Shared validation schemas (Joi schemas)
│       ├── __tests__/                  # Shared utility tests
│       └── tests/                      # Integration tests
│           └── integration/            # Shared code integration tests
│
├── scripts/                            # Build & deployment scripts