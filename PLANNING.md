# DevIndex Planning

## Objetivo

Crear un indice tipo marketplace informativo para descubrir herramientas de desarrollo, comparar opciones y entender rapidamente cuando usar cada una.

## Stack recomendado

- Frontend: React + TypeScript + Vite.
- Estilos: Tailwind CSS o CSS Modules, segun prefieras velocidad o control visual.
- Datos iniciales: JSON local con herramientas, categorias, tags, pricing y enlaces.
- Busqueda y filtros: Fuse.js para busqueda client-side en la primera version.
- Iconos: Lucide React.
- Deploy: Vercel o Netlify.
- Futuro backend: Supabase para auth, base de datos, favoritos y sugerencias.

## Fases

### Fase 1: UI estatica

- Home de exploracion con buscador, filtros, categorias y herramientas destacadas.
- Cards de herramientas con nombre, categoria, modelo de precio y descripcion.
- Layout responsive para desktop, tablet y movil.
- Estados visuales para filtros activos.

### Fase 2: Datos reales

- Definir modelo de herramienta.
- Crear dataset inicial curado.
- Conectar filtros por categoria, pricing, licencia y plataforma.
- Agregar paginas de detalle por herramienta.

### Fase 3: Comparacion

- Comparar 2 o 3 herramientas lado a lado.
- Mostrar fortalezas, limites, precio, integraciones y casos de uso.
- Crear listas por rol: frontend, backend, DevOps, IA, datos.

### Fase 4: Comunidad

- Sugerir herramientas.
- Guardar favoritos.
- Votar utilidad o popularidad.
- Panel de moderacion para aprobar nuevas entradas.

## Modelo de contenido inicial

- Nombre.
- Slug.
- Categoria.
- Tags.
- Descripcion corta.
- Caso de uso principal.
- Modelo de precio.
- Licencia.
- Enlace oficial.
- Alternativas.
- Nivel recomendado: principiante, intermedio o avanzado.

## Principios de UI

- Densa pero clara, mas directorio profesional que landing page.
- Busqueda y filtros siempre visibles en la experiencia principal.
- Cards escaneables, con metadatos utiles antes que copy largo.
- Comparacion objetiva y orientada a decision.
