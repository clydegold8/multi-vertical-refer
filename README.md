# Referral Engine

A comprehensive referral and rewards management system built with React, TypeScript, and Supabase. This application enables businesses to manage customer referrals, track bookings, and reward loyal customers.

## Features

### 🎯 Referral System
- **Unique Referral Codes**: Each customer receives a unique 8-character referral code upon registration
- **Tiered Rewards**: Rewards are based on service complexity (simple, medium, complex)
- **Abuse Protection**: Built-in limits including no self-referrals and monthly usage caps
- **Automatic Reward Generation**: When a new customer signs up with a referral code, the referrer automatically receives rewards

### 📅 Booking Management
- **Future Date Selection**: Customers can only book services for future dates
- **Booking Status Tracking**: Track bookings through statuses (Waiting Service → On Service → Finished)
- **Cancellation Policy**: Customers can cancel and rebook up to 2 times per booking
- **Reward Application**: Apply available rewards to bookings for discounts

### 👤 Customer Portal
- **Profile Management**: Customers can update their name and contact number
- **International Phone Support**: Global phone number validation using libphonenumber
- **Booking History**: View all personal bookings with status and details
- **Reward Tracking**: See available rewards with expiration dates

### 🔐 Role-Based Access
- **Customer Role**: Access to personal dashboard, bookings, and profile
- **Admin Role**: Full access to manage all bookings, customers, services, and verticals

### 🛠️ Admin Panel
- **Booking Manager**: View, edit, cancel, and delete any booking
- **Status Control**: Change booking status via dropdown (simulates POS workflow)
- **Customer Manager**: View and manage all customers
- **Service Manager**: Create and manage services with tier-based pricing
- **Vertical Manager**: Organize services into business verticals
- **Reward Rules Manager**: Configure discount percentages, expiry, and monthly limits

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS, shadcn/ui components
- **Backend**: Supabase (PostgreSQL, Auth, Edge Functions)
- **State Management**: TanStack React Query
- **Form Handling**: React Hook Form with Zod validation
- **Phone Validation**: libphonenumber-js

## Prerequisites

- Node.js 18+ and npm
- A Supabase project (or use the connected one)

## Local Development Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GIT_URL>
cd <YOUR_PROJECT_NAME>
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Create a `.env` file in the root directory (or copy from `sample.env`):

```env
VITE_SUPABASE_PROJECT_ID="your-project-id"
VITE_SUPABASE_PUBLISHABLE_KEY="your-anon-key"
VITE_SUPABASE_URL="https://your-project-id.supabase.co"
```

### 4. Database Setup

The database schema is managed through Supabase migrations. If you're using a new Supabase project:

1. Go to your Supabase dashboard
2. Navigate to SQL Editor
3. Run the migrations from `supabase/migrations/` in order

#### Core Tables:
- `customers` - User profiles with referral codes and contact info
- `verticals` - Business categories (e.g., HVAC, Dental)
- `services` - Individual services with tier classification
- `bookings` - Customer bookings with status tracking
- `rewards` - Available customer rewards
- `reward_rules` - Configuration for reward generation
- `referrals` - Tracking referrer/referee relationships

### 5. Start Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

## Project Structure

```
src/
├── components/
│   ├── admin/           # Admin panel components
│   │   ├── AdminManager.tsx
│   │   ├── BookingManager.tsx
│   │   ├── CustomerManager.tsx
│   │   ├── RewardRuleManager.tsx
│   │   ├── ServiceManager.tsx
│   │   └── VerticalManager.tsx
│   ├── ui/              # shadcn/ui components
│   ├── BookingList.tsx  # Customer booking display
│   ├── CustomerProfile.tsx
│   └── ProtectedRoute.tsx
├── hooks/
│   ├── useAuth.tsx      # Authentication hook
│   └── use-toast.ts
├── integrations/
│   └── supabase/
│       ├── client.ts    # Supabase client config
│       └── types.ts     # Generated TypeScript types
├── pages/
│   ├── Admin.tsx        # Admin dashboard
│   ├── Booking.tsx      # Booking creation page
│   ├── Dashboard.tsx    # Customer dashboard
│   ├── Index.tsx        # Landing page
│   ├── Login.tsx        # Auth page (login/signup)
│   └── NotFound.tsx
└── lib/
    └── utils.ts         # Utility functions
```

## User Flows

### Customer Registration
1. Navigate to `/login`
2. Click "Sign Up" tab
3. Enter email, password, name, and contact number
4. Optionally enter a referral code
5. Select a business vertical
6. Submit to create account

### Making a Booking
1. Login as a customer
2. Navigate to "Book a Service"
3. Select a service from available options
4. Choose a future date
5. Apply any available rewards (optional)
6. Confirm booking

### Admin Workflow
1. Login with an admin account
2. Access the Admin panel
3. Manage bookings, update statuses
4. Configure services and reward rules

## Deployment

### Using Lovable
1. Open [Lovable](https://lovable.dev/projects/590a5538-3ee6-4996-a619-66fe8c0f4dd6)
2. Click Share → Publish

### Custom Domain
Navigate to Project → Settings → Domains to connect a custom domain.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is proprietary. All rights reserved.
