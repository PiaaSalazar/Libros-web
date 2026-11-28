# Ejecutar

```bash
cd Libros-web
npm install
npm run dev
```
http://localhost:5173



Crear `.env.production` con `VITE_API_URL=http://IP_BACK:3000/api` y luego:

```bash
npm ci && npm run build
sudo cp -r dist/* /var/www/libros/
```

