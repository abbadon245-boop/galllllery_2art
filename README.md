# Virtual Art Gallery — Next.js + Supabase + Netlify

Plataforma para galería virtual, venta de obras y subastas digitales.

## Stack final

```txt
Dominio: virtualartgallery.pe
Hosting: Netlify
Frontend: Next.js + React
Base de datos: Supabase PostgreSQL
Login: Supabase Auth
Imágenes: Supabase Storage
Panel administrador: /admin
```

## Instalación local

```bash
npm install
cp .env.example .env.local
npm run dev
```

Abre:

```txt
http://localhost:3000
```

## Configuración de Supabase

1. Crea un proyecto en Supabase.
2. Ve a SQL Editor.
3. Ejecuta el archivo `supabase/schema.sql`.
4. Crea un bucket público llamado `artworks`.
5. Copia Project URL y anon public key.
6. Colócalos en `.env.local`.

```txt
NEXT_PUBLIC_SUPABASE_URL=TU_SUPABASE_PROJECT_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=TU_SUPABASE_ANON_KEY
NEXT_PUBLIC_SITE_URL=https://virtualartgallery.pe
```

## Subir a Netlify

1. Sube el proyecto a GitHub.
2. Entra a Netlify.
3. Add new site.
4. Import an existing project.
5. Selecciona el repositorio.
6. Netlify detectará el archivo `netlify.toml`.
7. Agrega las variables de entorno.
8. Deploy.

## Conectar dominio

En Netlify:

```txt
Site configuration > Domain management > Add custom domain
```

Agrega:

```txt
virtualartgallery.pe
www.virtualartgallery.pe
```

## Rutas

```txt
/                 Inicio
/login            Login
/postular         Postulación de artistas
/admin            Panel administrador
/admin/nueva-obra Agregar nueva obra
```
