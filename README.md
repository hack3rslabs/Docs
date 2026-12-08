This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

Configure `DATABASE_URL` in `.env` with a connection string for a running PostgreSQL database. Create the database first, then apply its schema and start the development server:

```bash
npx prisma migrate deploy
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Deploy with Coolify

This repository includes a Dockerfile for deploying the Next.js app with Coolify. Set the base directory to the directory containing this README and expose container port `3000`.

Create a PostgreSQL database reachable from the application container, and configure these variables in Coolify:

- `DATABASE_URL` with the connection string for your PostgreSQL database
- `JWT_SECRET` with a long, random secret
- `ENCRYPTION_KEY` with a unique 32-character key
- `NEXT_PUBLIC_APP_URL` with the public HTTPS URL. Set it both as a Docker build argument and a runtime environment variable.

Add a persistent volume mount at `/app/uploads` for uploaded files. The container applies Prisma migrations to PostgreSQL before starting Next.js. Keep the encryption key unchanged after storing encrypted data, and back up the database and uploads volume. Run `node scripts/create-tenant.js "Company Name" "admin@example.com" "a-unique-password"` once in the application container to create the first company and administrator.
