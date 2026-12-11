# NovaCare

NovaCare: maternal health and pregnancy care app with custom data structures

## Tech

- React + Vite (frontend)
- Node.js (backend)
- Supabase
- Custom data structures: AVL tree, heap, trie, queues

## Run it

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Backend:

```bash
cd backend
npm install
npm run seed   # optional sample data
npm run server
```

The backend needs your Supabase URL and key in `backend/.env` (never commit it).
