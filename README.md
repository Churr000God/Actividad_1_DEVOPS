# Actividad 1 — DevOps con GitHub y AWS

Descripción breve del contenido y guía de uso de los archivos de la actividad.

## Objetivo
Interfaz estática que presenta un pipeline CI/CD con GitHub Actions y AWS Learner Lab. Está enfocada en semántica, accesibilidad y una UI consistente con tokens de diseño.

## Archivos
- [Actividad-1.html](./Actividad-1.html): estructura de la página.
  - Landmarks: `header`, `main`, `section.cards`, `footer`.
  - Accesibilidad: `role` y `aria-*` en pipeline, botones y status bar; `aria-current="step"` en el paso activo; `aria-live="polite"` en el estado.
  - Enlaces principales con `target="_blank"` y `rel="noopener noreferrer"`.
- [styles.css](./styles.css): hoja de estilos con variables y componentes.
  - Tokens CSS en `:root` (colores, tipografías).
  - Componentes: `btn` (variantes AWS/GitHub), `card`, `pipeline`, `divider`, `code-block`, `status-bar`.
  - Layout: contenedor `.page`, grid de `cards`, animaciones `fadeIn` y `pulse`.

## Requisitos
- Navegador moderno (Chromium, Firefox, Safari).
- Conexión a Internet para Google Fonts (Space Mono, Syne). No requiere JS ni dependencias adicionales.

## Cómo ejecutar localmente
1. Abrir `Actividad-1.html` directamente en el navegador.
2. Verificar que `styles.css` esté en el mismo directorio (`src/`) y que el enlace a fuentes externas cargue.

Opcional: servir con un HTTP server simple (por ejemplo, `python -m http.server`) si se desea navegación relativa consistente.

## Personalización rápida
- Enlaces de acciones (header):
  - “Abrir AWS Learner Lab”: cambia `href="#"` por la URL del laboratorio.
  - “Ver Repositorio”: cambia `href="#"` por la URL del repositorio.
- Región AWS mostrada: editar el valor visible en la barra de estado o el snippet del bloque de código.
- Paleta/Tipografía: ajustar variables en `:root` de `styles.css`.

## Accesibilidad
- Landmarks semánticos y roles ARIA para listas y artículos.
- `aria-current="step"` resalta la etapa activa del pipeline.
- `aria-live="polite"` anuncia cambios del estado de despliegue cuando se actualice dinámicamente.
- Elementos decorativos marcados con `aria-hidden="true"`.

## Diseño y componentes
- Paleta y tipografías: definidas en `:root` y aplicadas en toda la UI.
- Botones: estilos consistentes con feedback de `hover`. Se recomienda añadir estilos `:focus-visible` si se requiere mayor soporte de teclado.
- Cards: borde reactivo con línea superior animada.
- Pipeline: pasos con estado `.active`. Fácil de alternar la etapa activa añadiendo/quitarndo la clase en `.pipe-step`.
- Bloque de código: resaltado por clases utilitarias (`.c-key`, `.c-str`, `.c-aws`, etc.).

## Sugerencias CI/CD y flujo de trabajo
- Commits con Conventional Commits: `feat:`, `fix:`, `docs:`, etc.
- Ramas: `main` protegida; trabajo diario en `feature/descripcion-corta` con rebase antes de abrir PR.
- Revisiones: PR pequeños, checklist de tests/seguridad, “Squash and merge” para features.
- Versionado SemVer en releases; evitar secretos en el repositorio. Usar Secrets de la plataforma CI/CD.

## Próximos pasos (opcionales)
- Añadir estilos `:focus-visible` para mejorar navegación con teclado.
- Conectar enlaces a URLs reales del laboratorio y repositorio.
- Incluir un pequeño script que simule estados `loading/error/success` en la barra de estado si se requiere demo dinámica.

---

© Actividad académica “DevOps con GitHub y AWS”. Para uso educativo.

