# Guía de despliegue en Netlify — Virtual Art Gallery

Este proyecto está preparado para:

- Netlify
- Supabase
- Supabase Auth
- Supabase Storage
- Panel administrador en `/admin`
- Formulario de postulación en `/postular`

## 1. Crear proyecto en Supabase

1. Entra a Supabase.
2. Crea un nuevo proyecto.
3. Ve a **SQL Editor**.
4. Copia y ejecuta el archivo:

```txt
supabase/schema.sql
```

Eso creará las tablas:

- profiles
- artists
- artworks
- auctions
- bids
- applications

## 2. Crear bucket para imágenes

En Supabase:

1. Ve a **Storage**.
2. Crea un bucket llamado:

```txt
artworks
```

3. Déjalo como público para que las imágenes puedan verse en la web.

## 3. Obtener claves de Supabase

En Supabase ve a:

```txt
Project Settings > API
```

Copia:

```txt
Project URL
anon public key
```

## 4. Subir proyecto a GitHub

Netlify trabaja mejor conectado a GitHub.

1. Crea un repositorio en GitHub.
2. Sube todos los archivos del proyecto.
3. Luego ve a Netlify.

## 5. Crear sitio en Netlify

En Netlify:

1. Add new site.
2. Import an existing project.
3. Conecta GitHub.
4. Selecciona el repositorio.
5. Configura:

```txt
Build command: npm run build
Publish directory: .next
```

El archivo `netlify.toml` ya deja esto configurado.

## 6. Agregar variables de entorno en Netlify

En Netlify ve a:

```txt
Site configuration > Environment variables
```

Agrega:

```txt
NEXT_PUBLIC_SUPABASE_URL=TU_SUPABASE_PROJECT_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=TU_SUPABASE_ANON_KEY
NEXT_PUBLIC_SITE_URL=https://virtualartgallery.pe
```

Luego vuelve a hacer deploy.

## 7. Conectar dominio virtualartgallery.pe

En Netlify:

```txt
Site configuration > Domain management > Add custom domain
```

Agrega:

```txt
virtualartgallery.pe
www.virtualartgallery.pe
```

Luego Netlify te dará registros DNS.

Normalmente serán similares a:

```txt
A record     @      75.2.60.5
CNAME        www    tu-sitio.netlify.app
```

Estos registros se colocan donde compraste el dominio.

## 8. Rutas principales

```txt
/                 Página principal
/login            Login de usuarios
/postular         Postulación de artistas
/admin            Panel administrador
/admin/nueva-obra Agregar obra
```

## 9. Recomendación importante

Antes de usar la plataforma con compradores reales, hay que reforzar:

- roles de administrador
- validación de pujas
- cierre automático de subastas
- pasarela de pago
- seguridad de Storage
- políticas RLS completas
