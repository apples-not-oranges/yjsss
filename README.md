# YJS Dental Care

## Run
npm install
npm run dev

## Production build
npm run build

## Important fix
The React build no longer imports `lucide-react`. Icons are implemented as local inline SVGs, avoiding the Vite dependency/pre-bundle error seen with `lucide-react`.

All site images are local assets under `public/images`.
