# Todo App (Vite + React + TypeScript + Tailwind)

Aplicación de lista de tareas creada con React 18, TypeScript, Vite 5 y Tailwind CSS.

### Requisitos

- Node.js 18 o superior
- npm (o pnpm/yarn si lo prefieres)

### Instalación y uso

```bash
# Instalar dependencias
npm install

# Entorno de desarrollo (http://localhost:5173)
npm run dev

# Linter
npm run lint

# Build de producción (genera ./dist)
npm run build

# Previsualización del build
npm run preview
```

### Estructura del proyecto

```
project/
├─ src/
│  ├─ components/
│  ├─ types/
│  ├─ App.tsx
│  ├─ main.tsx
│  └─ index.css
├─ dist/                # salida de producción (generado)
├─ package.json
├─ vite.config.ts
├─ tsconfig.json
└─ tailwind.config.js
```

### Scripts disponibles

- `npm run dev`: servidor de desarrollo
- `npm run build`: build de producción en `dist/`
- `npm run preview`: sirve localmente `dist/`
- `npm run lint`: ejecuta ESLint

### Tecnologías

- React 18 + TypeScript
- Vite 5
- Tailwind CSS 3
- ESLint 9

### Despliegue

#### Vercel (recomendado)

1. Conecta tu repositorio en Vercel.
2. Framework Preset: Vite
3. Build Command: `npm run build`
4. Output Directory: `dist`

#### GitHub Pages (estático)

1. Ejecuta `npm run build`.
2. Publica la carpeta `dist/` en GitHub Pages (por ejemplo con GitHub Actions).
3. Si el sitio se sirve desde un subdirectorio, configura `base` en `vite.config.ts`.

Workflow mínimo (`.github/workflows/deploy.yml`):

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

### Publicar en GitHub (primer push)

```bash
# Inicializa git si aún no lo hiciste
git init

git add .
git commit -m "chore: inicializa proyecto"

# Crea el repositorio en GitHub y agrega el remoto (reemplaza el URL)
git branch -M main
git remote add origin https://github.com/USUARIO/REPO.git

git push -u origin main
```

### Licencia

MIT
