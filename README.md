# Mary Mills Photography

A photography portfolio and content management site for a Utah County photographer. Visitors can browse galleries, read session stories, view pricing, and send an inquiry. The photographer can update galleries, posts, and pricing from a browser without editing source code or rebuilding the site.

## Architecture

The site uses Next.js 14 (App Router), React 18, TypeScript, and Tailwind CSS. Public pages and the admin dashboard share one Next.js application. Client components use the Firebase Web SDK to read content and manage updates directly.

```mermaid
flowchart LR
    Visitor[Visitor] --> Public[Public site]
    Photographer[Photographer] --> Admin[Admin dashboard]
    subgraph App[Next.js application]
        Public
        Admin
    end
    Public -->|Read galleries, posts, and pricing| DB[(Cloud Firestore)]
    Public -->|Load photos| Storage[(Cloud Storage for Firebase)]
    Public -->|Inquiries| HoneyBook[HoneyBook widget]
    Admin -->|Email and password sign-in| Auth[Firebase Authentication]
    Admin -->|Manage content records| DB
    Admin -->|Upload and delete photos| Storage
```

Firestore stores the content records, including photo URLs and gallery categories. Cloud Storage stores the image files. When an admin uploads a photo, the app saves its Cloud Storage download URL in the corresponding Firestore record so public pages can display it.

## Application documentation

The application lives in [`photography-site/`](photography-site/). See the [application README](photography-site/README.md) for local setup, the Firestore data model, and the admin workflow.
