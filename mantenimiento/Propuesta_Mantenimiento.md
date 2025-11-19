# Plan de Aseguramiento y Sostenibilidad

Este documento detalla la estrategia de mantenimiento para la Plataforma de Gestión de Recursos Bibliotecarios, priorizando la evolución continua y la adaptación tecnológica sobre la simple corrección de errores.

## 1. Mantenimiento Adaptativo

Este tipo de mantenimiento es crucial para asegurar que el sistema siga siendo compatible con su entorno de ejecución a medida que este evoluciona.

| Objetivo | Descripción | Frecuencia |
| :--- | :--- | :--- |
| **Adaptación de Compatibilidad** | Asegurar que la aplicación web mantenga su compatibilidad con las nuevas versiones de navegadores modernos (Chrome, Firefox, Edge), resolviendo cualquier *bug* visual o funcional que surja de las actualizaciones. | Trimestral (o según lanzamientos mayores de navegadores). |
| **Actualización de Dependencias** | Actualizar lenguajes, *frameworks* o librerías de terceros (ej. NodeJS, Python) para prevenir vulnerabilidades de seguridad y aprovechar mejoras de rendimiento. | Semestral. |

## 2. Mantenimiento Perfectivo

Este mantenimiento se enfoca en mejorar la **usabilidad** y el **rendimiento** del sistema que ya está funcionando, sin añadir nuevas funcionalidades principales.

| Objetivo | Descripción | Indicador de Mejora |
| :--- | :--- | :--- |
| **Optimización de Búsqueda** | Refactorizar el módulo de Búsqueda y Consulta (RF5) para que mantenga un tiempo de respuesta inferior a 1.5 segundos, optimizando el rendimiento (RNF2) ante catálogos crecientes (más de 10,000 registros). | Tiempos de respuesta documentados en el entorno de pruebas. |
| **Mejora de Flujo de Interfaz** | Recopilar *feedback* de los bibliotecarios para optimizar los flujos de trabajo en los módulos administrativos (Registro de Libro y Préstamos). | Reducción del número de clics o pasos promedio para completar una transacción (Préstamo/Devolución). |