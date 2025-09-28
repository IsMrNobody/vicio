# viciobar

## Descripción

Este es un proyecto de Nuxt.js llamado "viciobar" (aunque el `package.json` se refiere a él como "milaCafe"). Parece ser una aplicación de comercio electrónico o un catálogo en línea, con componentes para mostrar productos, un carrito de compras y un proceso de pago. También incluye un panel de administración.

## Tecnologías

*   **Framework:** Nuxt.js 2.17.2
*   **UI Framework:** Vuetify 2.7.1
*   **Lenguaje:** JavaScript (ES6+)
*   **Linter:** ESLint
*   **Formateador de código:** Prettier
*   **HTTP Client:** Axios
*   **Notificaciones:** SweetAlert2

## Estructura del Proyecto

El proyecto sigue la estructura estándar de Nuxt.js:

*   `assets`: Contiene archivos no compilados como SASS.
*   `components`: Contiene los componentes de Vue.
*   `layouts`: Define la estructura de las páginas.
*   `pages`: Contiene las vistas y rutas de la aplicación.
*   `plugins`: Contiene plugins de JavaScript que se ejecutan antes de instanciar la aplicación raíz de Vue.
*   `static`: Contiene archivos estáticos.
*   `store`: Contiene los archivos de la tienda Vuex.

## Cómo Empezar

1.  **Instalar dependencias:**
    ```bash
    npm install
    ```

2.  **Ejecutar en modo de desarrollo (con hot reload):**
    ```bash
    npm run dev
    ```
    La aplicación estará disponible en `http://localhost:3000`.

3.  **Compilar para producción:**
    ```bash
    npm run build
    ```

4.  **Iniciar el servidor de producción:**
    ```bash
    npm run start
    ```

5.  **Generar un proyecto estático:**
    ```bash
    npm run generate
    ```

## Scripts Disponibles

*   `dev`: Inicia el servidor de desarrollo.
*   `build`: Compila la aplicación para producción.
*   `start`: Inicia el servidor de producción.
*   `generate`: Genera un sitio estático.
*   `lint`: Ejecuta el linter de ESLint.
