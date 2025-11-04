# 🌿 Fase 1 – Exploración y análisis de **EcoHuerta**

## 1. Mapa de secciones

| Sección | Función principal |
|----------|------------------|
| **Header** | Presenta el logotipo y la navegación principal del sitio. Facilita el acceso rápido a las secciones clave. |
| **Hero** | Introduce la propuesta de EcoHuerta con un mensaje inspirador y un botón de acción destacado. Su propósito es captar la atención inicial. |
| **Grid de cultivos** | Muestra una galería organizada de cultivos, funcionando como catálogo visual. Facilita la exploración del contenido principal. |
| **Seasons** | Clasifica los cultivos por temporada, reforzando el enfoque educativo y sostenible del proyecto. |
| **Testimonials** | Presenta experiencias de usuarios o colaboradores, generando confianza y credibilidad. |
| **CTA (Llamada a la acción)** | Motiva al usuario a participar activamente (suscribirse, unirse, contactar). Es clave para la conversión. |
| **Contacto** | Permite la comunicación directa con el equipo de EcoHuerta mediante un formulario accesible. |
| **Suscripción** | Ofrece un espacio para que el visitante deje su correo y reciba actualizaciones o boletines. |
| **Footer** | Contiene información complementaria: derechos de autor, redes sociales y enlaces secundarios. |

---

## 2. Inventario de tokens

### 🎨 Colores
- `--color-primary`, `--color-secondary`, `--color-accent`: definen la identidad visual (verdes naturales, tonos cálidos).  
- `--color-background`, `--color-surface`, `--color-hover`: usados en fondos, tarjetas y estados interactivos.  
- Versiones en oscuro: `--color-background-dark`, `--color-text-dark`, para mantener contraste adecuado.

### 🔤 Tipografía
- `--font-sans`, `--font-serif`: establecen familias limpias y legibles.  
- Escalas como `--text-base`, `--text-lg`, `--text-xl` garantizan jerarquía visual coherente.

### 📱 Breakpoints
- `--breakpoint-sm` hasta `--breakpoint-xl`: adaptan el diseño según el dispositivo, asegurando una experiencia fluida.

**Propósito:** mantener coherencia visual, facilitar cambios globales y garantizar accesibilidad sin repetir valores manualmente.

---

## 3. Utilidades de Tailwind por sección

### 🪴 Hero
- `py-20 md:py-28`, `text-5xl font-bold`, `text-primary`: crean impacto visual y jerarquía.  
- `bg-background dark:bg-background-dark`: mantiene contraste entre modos.  
**Efecto:** refuerza la identidad y mejora la legibilidad inicial.

### 🌾 Grid de cultivos
- `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8`: genera una grilla adaptable.  
- `hover:shadow-lg focus:ring-2`: mejora interactividad y accesibilidad.  
**Efecto:** consistencia y claridad visual en cada tarjeta.

### 💬 Contacto / Suscripción
- `max-w-2xl mx-auto space-y-6`: organiza los elementos del formulario con buena separación.  
- `focus:ring-2 focus:ring-accent`: realza el foco visual.  
**Efecto:** fomenta usabilidad y navegación cómoda.

---

## 4. Dark Mode 🌙
Implementado mediante la clase `.dark`, lo que permite activarlo de forma manual o controlada.  
**Ventajas:**
- Control total del estado visual.  
- Menor dependencia del sistema operativo.  
- Facilita pruebas y personalización del usuario.

**Efectos visuales:**  
Fondos oscuros con texto claro, reducción del brillo y mejora de la lectura en ambientes con poca luz.

---

## 5. Componentes reutilizables

| Componente | Función | Uso |
|-------------|----------|-----|
| **Botones** (`.btn-primary`, `.btn-secondary`) | Unifican estilo y estados (hover/focus). | Hero, CTA, formularios. |
| **Tarjetas** (`.card`) | Contenedores consistentes para cultivos y testimonios. | Grid de cultivos, testimonials. |
| **Campos de formulario** (`.input-field`) | Estandarizan bordes, tipografía y foco. | Contacto, suscripción. |

**Ventaja:** coherencia visual y facilidad de mantenimiento.

---

## 6. Accesibilidad visual ♿

- **Contraste:** colores claros sobre oscuros cumplen niveles básicos WCAG.  
- **Jerarquía:** tamaños y pesos tipográficos bien diferenciados.  
- **Foco visible:** todos los elementos interactivos destacan al navegar con teclado.  
- **Etiquetas:** formularios incluyen `label` y `aria-label`.  

**Mejora sugerida:** incluir descripciones textuales en imágenes decorativas y optimizar contraste en los botones secundarios.

---

## 7. Propuesta de mejora conceptual 💡  
### Nueva sección: **“Blog Verde”**
**Objetivo:** extender la experiencia educativa con artículos sobre cultivo, reciclaje y sostenibilidad.  
**Contenido:** guías breves, tips visuales y enlaces a recursos externos.  
**Estructura visual:**  
- Cards con imagen + título + resumen.  
- Filtros por categoría (principiante, avanzado, ecológico).  
- Botón CTA: “Leer más”.  

Con esta ampliación, EcoHuerta se convierte en una comunidad activa de aprendizaje verde.
