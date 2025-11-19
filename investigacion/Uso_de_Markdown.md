# Guía de Estilos para Documentación Técnica en Markdown

Este documento establece las convenciones básicas para utilizar el formato **Markdown** en la documentación técnica del proyecto, garantizando consistencia, legibilidad y uniformidad.

## 1. ¿Qué es Markdown?

Markdown es un lenguaje de marcado ligero con sintaxis de formato de texto plano. Está diseñado para que la documentación sea fácil de leer y escribir en su forma sin formato, y luego se convierta fácilmente en HTML o PDF para su publicación.

## 2. Convenciones de Estilo

### 2.1. Encabezados (Jerarquía)

Utilizar los símbolos `#` para definir la jerarquía de la documentación. Esto es vital para la tabla de contenidos automática en GitHub.

| Nivel | Sintaxis | Uso Recomendado |
| :--- | :--- | :--- |
| Título principal | `# Encabezado 1` | Título del documento (ej., `README.md`). |
| Secciones | `## Encabezado 2` | Secciones mayores (ej., Requerimientos Funcionales). |
| Subsecciones | `### Encabezado 3` | Subsecciones detalladas (ej., Módulo de Préstamos). |

### 2.2. Énfasis y Formato de Texto

El uso consistente del formato de texto guía al lector sobre los elementos clave:

* Usar `**doble asterisco**` para **resaltar términos técnicos** o nombres de módulos (**negrita**).
* Usar `*un solo asterisco*` o `_guion bajo_` para *citas*, *definiciones*, o *énfasis simple* (*cursiva*).
* Usar `código en línea` (`backticks`) para referirse a comandos específicos de la terminal, nombres de archivos (`DRS_v2.docx`) o funciones.

### 2.3. Listas

Las listas deben ser ordenadas (numeradas) o no ordenadas (viñetas) para simplificar la lectura de requisitos o pasos de prueba.

* **Listas No Ordenadas:** Utilizar `*`, `-` o `+` de manera consistente (ej., `- RF1 Registrar Libro`).
* **Listas Ordenadas:** Usar `1.`, `2.`, `3.` para secuencias de pasos (ej., pasos para realizar una prueba).

### 2.4. Tablas

Las tablas deben usarse siempre para presentar datos estructurados como **casos de prueba**, **requerimientos** o **planes de mantenimiento** (como se hizo en la **Propuesta_Mantenimiento.md**).

