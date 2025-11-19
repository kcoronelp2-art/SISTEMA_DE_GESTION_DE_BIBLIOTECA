# Plataforma de Gestión de Recursos Bibliotecarios (Caso Práctico 4)

Este repositorio contiene la documentación técnica y los artefactos de ingeniería de software generados para el desarrollo del Sistema de Gestión de Biblioteca, enfocándose en el control de inventario y la administración de préstamos.

---

## 1. Documentación del Proyecto

El sistema está diseñado para facilitar las tareas diarias de los bibliotecarios y mejorar la experiencia de los usuarios lectores.

### 1.1 Alcance del Sistema

[cite_start]El sistema cubrirá[cite: 38]:

* [cite_start]Registro y consulta de libros[cite: 38].
* [cite_start]Registro y gestión de usuarios[cite: 38].
* [cite_start]Administración de préstamos y devoluciones[cite: 38].
* [cite_start]Búsqueda por título, autor o categoría[cite: 38].
* [cite_start]Generación de reportes básicos de préstamos activos[cite: 39].

### 1.2 Requisitos Clave

| ID | Requerimiento Funcional | Descripción |
| :--- | :--- | :--- |
| **RF1** | Gestión de Registros | [cite_start]El sistema permitirá al bibliotecario crear, editar y eliminar registros de libros y usuarios[cite: 22, 23]. |
| **RF3/RF4** | Transacciones | [cite_start]El sistema permitirá registrar el préstamo y la devolución de copias, actualizando la disponibilidad[cite: 24, 25]. |
| **RF5** | Consulta | [cite_start]Usuarios y visitantes podrán buscar libros por título, autor, ISBN o categoría y ver disponibilidad[cite: 26]. |
| **RNF2** | Rendimiento | [cite_start]El sistema responderá a búsquedas básicas en menos de 2 segundos para catálogos de hasta 5.000 registros (simulado)[cite: 30]. |
| **RNF3** | Seguridad | [cite_start]Acceso autenticado para funciones administrativas[cite: 32]. |

---

## 2. Estructura del Repositorio

| Carpeta | Contenido |
| :--- | :--- |
| `requerimientos/` | Documento de Requerimientos de Software (DRS v1 y v2). |
| `pruebas/` | Plan de Pruebas Funcionales y de Validación. |
| `mantenimiento/` | Propuesta de Mantenimiento Adaptativo y Perfectivo. |
| `investigacion/` | Guía de Estilos de Documentación (Uso de Markdown). |
| `evidencias/` | Informe Técnico y capturas de evidencias. |