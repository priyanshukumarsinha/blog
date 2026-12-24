# Blog

A blog where people sign up, write posts with a rich text editor and add a picture. Made in 2024 with React and Appwrite.

It was the first step towards [Vichaar](https://github.com/priyanshukumarsinha/Vichaar), which has its own backend.

## What it can do

- Sign up, sign in and sign out
- Write, edit and delete your own posts
- Show all active posts, with pictures

## Built with

React, Vite, Redux Toolkit, React Router, React Hook Form, Tailwind CSS, TinyMCE and Appwrite (accounts, database and files).

## Run it

1. In [Appwrite](https://appwrite.io), create a project with one collection for posts and one bucket for pictures. A post has `title`, `content`, `featuredImage`, `status` and `userId`.
2. Put the five IDs from Appwrite in a file named `.env`:

```bash
VITE_APPWRITE_URL=
VITE_APPWRITE_PROJECT_ID=
VITE_APPWRITE_DATABASE_ID=
VITE_APPWRITE_COLLECTION_ID=
VITE_APPWRITE_BUCKET_ID=
```

3. Start it:

```bash
npm install
npm run dev
```

These IDs are not secret, because every browser needs them. Appwrite's own permissions decide who may read or change a post, so set them so that only the writer can edit or delete.

## Limits

- Post content is written by users and shown as HTML. Clean it with a library such as DOMPurify before using this for real people.
- There are no automatic tests.
