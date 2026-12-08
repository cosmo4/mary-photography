# Mary Mills Photography application

This Next.js application serves the public portfolio and the photographer’s content dashboard. Public routes include categorized galleries under `/portfolio`, a blog index and individual posts under `/blog`, pricing at `/investment`, and the HoneyBook inquiry form at `/contact`. The dashboard under `/admin` lets the photographer manage portfolio photos, blog posts, and pricing.

## Technology stack

| Technology | Role |
| --- | --- |
| Next.js 14 App Router, React 18, and TypeScript | File-based routing, layouts, UI components, and typed application code |
| Tailwind CSS and PostCSS | Responsive layout and styling |
| Embla Carousel and React Grid Gallery | Homepage carousel and portfolio image grids |
| Firebase Web SDK | Browser access to Authentication, Cloud Firestore, and Cloud Storage |
| HoneyBook | Embedded inquiry form on the contact page |
| Vercel Speed Insights | Performance instrumentation in the root layout |

## Content and request flow

The App Router defines pages and layouts in [`src/app/`](src/app/). The [Firebase initializer](src/app/lib/firebase.ts) creates the shared SDK instances, [Firestore helpers](src/app/lib/firestore.ts) handle content reads and writes, and [React hooks](src/app/hooks/) load portfolio and blog data for the UI. The homepage carousel reads a bundled manifest from [`public/dynamic-images.json`](public/dynamic-images.json).

| Firestore collection | Stored content | Public use |
| --- | --- | --- |
| `images` | Download URL, alt text, categories, and creation time | Portfolio galleries |
| `blog_posts` | Title, slug, body, gallery URLs, thumbnail URL, publication flag, and timestamp | The blog index queries published posts and the detail route looks up a post by slug |
| `prices` | Family, senior, engagement, and wedding pricing | The investment page |

The photographer signs in at `/login` using Firebase email/password authentication. The [admin layout](src/app/admin/layout.tsx) observes the authentication state and redirects signed-out visitors to the login page. Uploads go directly to Cloud Storage using the Firebase SDK’s resumable upload API. The dashboard then saves the returned download URLs in the relevant Firestore records.

## Local development

Run these commands from `photography-site/`.

```bash
npm ci
npm run dev
```

The development server runs at `http://localhost:3001`. Before starting it, create `.env.local` in this directory and fill in the values from a Firebase Web App configuration. The measurement ID is optional.

```dotenv
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=
```

For a functional local setup, use a Firebase project configured for the app’s reads and writes. Enable email/password sign-in and provision an account to exercise the dashboard. The published-post listing queries by `isPublished` and sorts by `publishedAt`, so configure the composite index if Firestore prompts for it. The pricing editor updates an existing document identified in [`firestore.ts`](src/app/lib/firestore.ts), so seed that document when using a fresh project.

Firebase rules enforce permissions for the browser SDK. The checked-in [Firestore rules](firestore.rules) deny all reads and writes, and the [Storage rules](storage.rules) do not require authentication for matching writes. Configure public content reads and restrict content writes to authorized accounts in the Firebase project before using it with this app.

| Command | Purpose |
| --- | --- |
| `npm run lint` | Run ESLint |
| `npm run build` | Compile the production application using the Firebase web configuration for the target environment |
| `npm start` | Serve the production build locally |
