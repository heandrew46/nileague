# NILeague

Big Ten Fantasy Football with NIL Economy System

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Styling:** Tailwind CSS 4
- **Authentication:** Clerk
- **Language:** JavaScript

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Clerk Authentication

1. Go to [clerk.com](https://clerk.com) and create an account
2. Create a new application called "NILeague"
3. In your Clerk dashboard, go to **API Keys**
4. Copy your **Publishable Key** and **Secret Key**

### 3. Configure Environment Variables

Create a `.env.local` file in the project root (or copy from the example):

```bash
cp .env.local.example .env.local
```

Then add your Clerk keys:

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_key_here
CLERK_SECRET_KEY=sk_test_your_key_here
```

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## What's Built So Far

### MVP Features (Session 1)
- User authentication (sign-in/sign-up) via Clerk
- Protected homepage with welcome message
- Responsive design with blue/gray color scheme
- Middleware for route protection

### Project Structure

```
src/
  app/
    layout.js          # Root layout with ClerkProvider
    page.js            # Protected homepage
    globals.css        # Global styles
    sign-in/
      [[...sign-in]]/
        page.js        # Sign-in page
    sign-up/
      [[...sign-up]]/
        page.js        # Sign-up page
  middleware.ts        # Route protection middleware
```

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Next Steps

Future sessions will add:
- Player database with NIL valuations
- Team drafting system
- League creation and management
- NIL economy mechanics
- Leaderboards and scoring
