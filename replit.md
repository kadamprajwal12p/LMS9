# Overview

LicenseHub is an enterprise software license management system designed to track, monitor, and manage software licenses efficiently. It offers features like automated expiry notifications, multi-currency cost tracking, client management, and detailed reporting. The system aims to centralize software procurement, renewal cycles, and compliance tracking to streamline operations and enhance regulatory adherence, ultimately improving regulatory adherence and operational efficiency.

# Recent Changes

## November 17, 2025
- **Auto-Increment Invoice Number System**: Implemented comprehensive automatic invoice number generation for both sales and purchases:
  - **Format**: CYB0001, CYB0002, CYB0003, etc. (shared sequence across system)
  - **Sales Endpoint**: `/sales/next-invoice` generates next sequential number
  - **Purchase Endpoint**: `/licenses/next-invoice` generates next sequential number
  - **UI Placement**: Invoice field positioned at the very top of all forms for immediate visibility
  - **Field Styling**: Read-only with blue highlight to indicate system-generated value
  - **Sequence Logic**: Intelligent numeric suffix sorting (not creation date) prevents duplicate numbers
  - **Data Integrity**: Strict SQL filtering (`LENGTH = 7` and `REGEXP '^[0-9]+$'`) prevents malformed entries from breaking sequence
  - **State Management**: Invoice number persists across form resets; re-fetches on modal reopen
  - **Error Handling**: Graceful fallback to CYB0001 if fetch fails
  - **Forms Updated**: SellLicenseForm, AddLicenseModal, MultiStepLicenseForm all have consistent behavior
- **Selling License Form**: Created comprehensive selling license form with detailed client and purchase information display, including:
  - Full client details (name, email, phone, company, GST, PAN, GST treatment, place of supply, address)
  - Complete purchase details (item name, vendor, make/model/version, invoice number, original currency amount, INR conversion, GST calculation, quantities, dates)
  - Real-time GST calculations showing purchase GST, selling GST, net GST paid, and profit margin
  - Automated stock management (quantity decrements on sale)
  - Sales tracking in dedicated database table
- **Upload Bill Position**: Moved bill/invoice upload section to the end of purchase form (after total calculation, before submit buttons)

## November 16, 2025
- **Bill/Invoice Upload**: Added file upload capability to both license purchase forms (AddLicenseModal and MultiStepLicenseForm) for attaching bills/invoices. Supports PDF, JPG, PNG, DOC, DOCX files up to 10MB with file size and type validation.
- **View Button**: Added "View" button to the Purchase License table (Licenses.tsx) for quick access to license details, appearing alongside the existing "Manage" button with green color styling and eye icon.
- **Authorization Fix**: Fixed authorization headers in FormData requests to ensure authenticated file uploads work correctly.

### Implementation Notes
- File upload UI is complete in both forms with validation, file preview, and removal functionality
- Frontend switches between FormData (for file uploads) and JSON (for non-file submissions)
- File validation includes size check (max 10MB) and type check (PDF, JPG, PNG, DOC, DOCX)
- Backend file handling requires additional implementation in `api/licenses.php` to process multipart/form-data
- Database schema needs `bill_path` column (migration SQL created at `api/add_bill_path_column.sql`)

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript.
- **Styling**: Tailwind CSS, supporting dark mode and responsive design.
- **State Management**: React Hooks.
- **Routing**: React Router DOM for SPA navigation.
- **Build Tool**: Vite.
- **Component Structure**: Modular, with reusable components.

## Backend Architecture
- **Runtime**: PHP 8.2+ (native cPanel support)
- **Architecture**: RESTful API with JSON responses
- **Authentication**: Session-based authentication with PHP sessions
- **Database Driver**: PDO (PHP Data Objects) for MySQL interaction
- **Email Service**: PHP native `mail()` function with custom SimpleMailService wrapper for hybrid development/production email handling.

## Data Storage Solutions
- **Primary Database**: MySQL (cPanel hosted).
- **Key Tables**: `users`, `license_purchases`, `clients`, `currencies`, `email_notifications`, `notification_settings`, `vendors`, `tools`, `license_allocations`.

## Authentication & Authorization
- **Authentication**: Email/password with bcrypt hashing.
- **Session Management**: Basic session handling.
- **User Roles**: Supports Admin, Accounts, and User roles with CRUD permission controls.

## Notification System Architecture
- **Email Provider**: PHP native `mail()` function for universal email support, configured for high deliverability with SPF/DKIM/DMARC.
- **Trigger Points**: Configurable days before license expiry.
- **Delivery Method**: Professional HTML email templates with urgency-based color coding.
- **Recipients**: Client email addresses with automatic CC to admin.
- **Per-User Settings**: Notification preferences stored in `notification_settings` table.
- **Automated Scheduler**: Runs via cPanel cron job daily.
- **Configuration UI**: Web-based settings interface for notification configuration.
- **Duplicate Prevention**: Database-backed tracking prevents sending duplicate notifications.
- **Hybrid Email System**: 
  - **Development Mode**: Emails saved as HTML files to `logs/emails/` with visual preview
  - **Production Mode**: PHP `mail()` sends actual emails via sendmail
  - **Environment Detection**: Controlled via EMAIL_MODE=production/.env variable (recommended) or auto-detects sendmail binary
  - **Security**: Host header injection prevented via getTrustedBaseUrl() function
  - **Configuration**: Requires APP_URL in .env for proper email links in CLI/cron contexts

## UI/UX Decisions
- **Design Template**: Admin dashboard template.
- **Theming**: Dark mode support via Tailwind CSS.
- **Forms**: Multi-step license form, direct input fields for clients/vendors, comprehensive forms.
- **Currency Display**: Prioritizes INR display with real-time conversion for non-INR currencies; includes a dedicated currency management interface.

## Technical Implementations
- **Cross-platform Compatibility**: `cross-env` for environment variables.
- **Automated Client/Vendor Creation**: License form automatically creates client and vendor records if new.
- **Data Validation**: Robust validation for fields (e.g., GST Number, exchange rates).
- **Dynamic API URL Detection**: Uses `window.location.origin` for dynamic API URL detection.
- **Environment Variable Handling**: PHP `load_env.php` for securely loading environment variables from `.env` files.
- **UUID Support**: Database tables (e.g., `vendors`) are configured to support UUIDs for primary keys.

# External Dependencies

## Core Services
- **cPanel MySQL Database**: Primary database storage.
- **PHP 8.2+**: Backend runtime with PDO for database interaction.
- **PHP mail()**: Native email sending (works with cPanel mail server).

## Development & Build Tools
- **Vite**: Frontend build tool and development server.
- **TypeScript**: For static type checking on frontend.
- **ESLint**: Code linting.
- **Tailwind CSS**: Utility-first CSS framework.
- **Concurrently**: For running PHP and React servers simultaneously in development.

## Frontend Libraries (React)
- **React**: v18.3.1 - UI library.
- **React Router DOM**: v6.22.2 - Client-side routing.
- **Recharts**: v2.12.2 - Data visualization.
- **Lucide React**: v0.344.0 - Icon library.
- **date-fns**: v3.3.1 - Date manipulation.