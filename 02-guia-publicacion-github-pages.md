---
layout: default
title: Publicación en GitHub Pages
nav_order: 3
description: "Guía paso a paso para activar y publicar este sitio de documentación en GitHub Pages desde el repositorio oficial."
permalink: /02-guia-publicacion-github-pages/
---

# Guía de Publicación en GitHub Pages
{: .no_toc }

Tutorial para desplegar la documentación de **Just the Docs** desde el repositorio público `DELTA-pages`. El código y la documentación interna del proyecto permanecen en un repositorio privado separado.
{: .fs-5 .text-grey-dk-000 }

---

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Verificación de Archivos del Sitio

Para que **Just the Docs** compile correctamente y aplique los estilos institucionales de la **Universidad Iberoamericana CDMX**, el repositorio público contiene únicamente las páginas publicadas y sus recursos:

```
DELTA-pages/
├── _config.yml                     <- Configuración del tema y URLs de GitHub Pages
├── _includes/
│   └── head_custom.html            <- Inyección del logo Ibero, KaTeX y estilos
├── assets/
│   ├── css/
│   │   └── custom.css              <- Paleta Ibero (#E00034), cajas LaTeX y tablas
│   └── img/
│       ├── logotipo.png            <- Escudo institucional Universidad Ibero CDMX
│       └── esquema_general_simulador.png <- Diagrama esquemático en alta resolución
├── index.md                        <- Página principal (Inicio)
├── 01-justificacion-hardware.md    <- Memoria descriptiva, cálculos KaTeX y latencia
└── 02-guia-publicacion-github-pages.md <- Esta guía de despliegue
```

---

## 2. Guardar y Subir los Cambios a GitHub (Commit y Push)

Desde tu terminal o consola (en la carpeta del repositorio público `DELTA-pages`), ejecuta los siguientes comandos para subir únicamente documentación revisada:

```bash
# 1. Verificar el estado de los archivos nuevos agregados
git status

# 2. Agregar únicamente los archivos de la documentación
git add _config.yml _includes/ assets/ index.md 01-justificacion-hardware.md 02-guia-publicacion-github-pages.md

# 3. Crear el commit con un mensaje descriptivo
git commit -m "docs: agregar documentacion Just the Docs con hardware, calculo y latencia 2DOF"

# 4. Enviar los cambios a la rama principal de GitHub
git push origin main
```

No copies el repositorio privado completo ni su historial. Antes de publicar, revisa que los Markdown, capturas y recursos no incluyan credenciales, tokens ni archivos internos. Las prácticas se mantienen en `docs/practicas/` y sus gráficas en `assets/practicas/`.

*(Si tu rama principal se llama `master` en lugar de `main`, cambia `main` por `master`).*

---

## 3. Activar GitHub Pages en el Repositorio

Sigue estos sencillos pasos desde tu navegador:

1. Entra a tu repositorio en GitHub:  
   👉 **`https://github.com/Adr1anBaz/DELTA-pages`**
2. Haz clic en la pestaña **Settings** (Configuración, ícono de engrane en la barra superior del repositorio).
3. En el menú lateral izquierdo, en el bloque **Code and automation**, haz clic en **Pages**.
4. En la sección **Build and deployment**:
   * **Source:** Selecciona **Deploy from a branch**.
   * **Branch:** Selecciona la rama **`main`** (o `master`) y en la carpeta contigua selecciona **`/ (root)`**.
   * Haz clic en el botón **Save**.

<div class="latex-box accent-box">
  <div class="latex-box-title">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E00034" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
    Nota sobre el Proceso Automático
  </div>
  GitHub iniciará automáticamente un flujo de trabajo (Actions) para compilar Jekyll con el tema <em>Just the Docs</em>. Este proceso suele demorar entre <strong>1 y 2 minutos</strong>.
</div>

---

## 4. Comprobar la Construcción en la Pestaña Actions

1. Ve a la pestaña **Actions** en tu repositorio (`https://github.com/Adr1anBaz/DELTA-pages/actions`).
2. Verás una tarea llamada **pages-build-deployment**.
3. Cuando termine con un círculo verde de confirmación (✔), tu sitio estará 100% activo en línea.
4. La dirección pública para ver tu sitio web es:
   
   🌐 **`https://adr1anbaz.github.io/DELTA-pages/`**

---

## 5. Mostrar el Enlace Directo en la Portada del Repositorio

Para que cualquier persona que visite tu repositorio de GitHub pueda acceder a la documentación con un solo clic desde la portada principal:

1. Ve a la página principal de tu repositorio (**Code**):  
   `https://github.com/Adr1anBaz/DELTA-pages`
2. En la columna derecha, busca la sección llamada **About**.
3. Haz clic en el ícono de engrane (**Edit repository details**).
4. Marca la casilla que dice **"Use your GitHub Pages website"** (o escribe en la casilla *Website*: `https://adr1anbaz.github.io/DELTA-pages/`).
5. Haz clic en **Save changes**.

¡Listo! A partir de ese momento, el enlace a tu sitio web de documentación aparecerá de forma destacada en la parte superior derecha de tu repositorio.

---

<div class="custom-footer">
  <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
    <div>
      <strong>Universidad Iberoamericana Ciudad de México</strong> · Proyecto DELTA
    </div>
    <div>
      <a href="{{ '/' | relative_url }}">← Volver al Inicio</a>
    </div>
  </div>
</div>
