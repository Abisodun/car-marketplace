# Car Marketplace Platform

A modern car marketplace platform to sell vehicles directly from car brands to customers. Features an admin dashboard for car management and public listing pages with pricing and inventory tracking.

## Features

- **Public Car Listing**: Browse cars with filtering by brand, price, and fuel type
- **Admin Dashboard**: Full car management (create, edit, delete)
- **Pricing Management**: Set base prices with discount support (CAD currency)
- **Inventory Tracking**: Monitor stock levels per vehicle
- **Car Features**: Display detailed specifications and features
- **Responsive Design**: Works on all devices
- **Real-time Data**: Built with Supabase for instant updates

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Backend**: Supabase (PostgreSQL)
- **Deployment**: Vercel
- **Database**: Supabase PostgreSQL with RLS policies

## Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- Supabase account (created and configured)
- Vercel account (for deployment)

### Environment Variables

Create a `.env.local` file in the root directory:

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Get these values from your Supabase project settings.

### Local Development

```bash
# Clone the repository
git clone https://github.com/Abisodun/car-marketplace.git
cd car-marketplace

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database Setup

The Supabase database schema is already configured with:

- `cars` - Main vehicle listings
- `car_pricing` - Pricing and discounts
- `car_images` - Vehicle images
- `car_features` - Vehicle specifications
- `car_inquiries` - Customer inquiries

All tables have Row Level Security (RLS) enabled for production safety.

## API Routes

- `GET /api/cars` - Fetch all available cars with pricing
- `POST /api/cars` - Create new car (admin)
- `PUT /api/cars/[id]` - Update car details
- `DELETE /api/cars/[id]` - Delete car listing
- `POST /api/inquiries` - Submit customer inquiry

## Deployment to Vercel

### Step 1: Push to GitHub
Repository is already created. The code is pushed to main branch.

### Step 2: Deploy to Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click "Import Git Repository"
3. Select "Abisodun/car-marketplace"
4. Click "Import"
5. Add Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
6. Click "Deploy"

Your application will be live on `car-marketplace.vercel.app` in minutes!

## Project Routes

- `/` - Public car listings (public page)
- `/admin` - Admin dashboard
- `/admin/cars` - Car management
- `/admin/cars/[id]` - Edit specific car

## Folder Structure

```
app/
├── layout.tsx          # Root layout
├── page.tsx            # Home/listing page
├── admin/
│   ├── page.tsx       # Dashboard
│   └── cars/
│       ├── page.tsx   # Car list
│       └── [id]/
│           └── page.tsx
├── api/
│   ├── cars/
│   ├── pricing/
│   └── inquiries/
components/
├── CarCard.tsx        # Car display card
├── CarForm.tsx        # Car edit form
├── CarFilter.tsx      # Listing filters
└── Navigation.tsx     # Header navigation
lib/
└── supabase.ts       # Supabase client
```

## Database Schema

### Cars Table
- `id` - Primary key
- `brand` - Car manufacturer
- `model` - Model name
- `year` - Model year
- `color` - Vehicle color
- `vin` - Unique VIN
- `body_type` - Sedan, SUV, Truck, etc.
- `fuel_type` - Gasoline, Hybrid, Electric, Diesel
- `transmission` - Manual, Automatic
- `engine_size` - Engine displacement
- `horsepower` - Engine power
- `mileage` - Odometer reading
- `description` - Full description
- `status` - available, sold, coming_soon
- `inventory_count` - Stock quantity

## Sample Data

The database includes sample cars:
- Toyota Camry 2024 (Hybrid) - $32,000 CAD
- Honda Civic 2023 (Gasoline) - $23,275 CAD (5% discount)
- Ford F-150 2024 (Truck) - $65,000 CAD
- Tesla Model 3 2024 (Electric) - $52,000 CAD
- BMW X5 2023 (Diesel SUV) - $67,500 CAD (10% discount)

## Managing Cars

### Add New Car
1. Go to `/admin/cars`
2. Click "+ Add New Car"
3. Fill in car details, specifications, and pricing
4. Submit to create listing

### Edit Car
1. Go to `/admin/cars`
2. Find car in list
3. Click "Edit"
4. Update details and save

### Delete Car
1. Go to `/admin/cars`
2. Find car in list
3. Click "Delete" and confirm

## Customer Inquiries

Customers can submit inquiries from car detail pages. Inquiries are stored in `car_inquiries` table with:
- Customer name, email, phone
- Message and inquiry type
- Timestamp and status tracking

## Future Enhancements

- Image upload for car photos
- Customer authentication and saved favorites
- Advanced search and comparison tools
- Payment integration
- Admin email notifications
- Multi-language support
- Chat with sales team

## Support

For questions or issues, please open a GitHub issue.

## License

MIT
