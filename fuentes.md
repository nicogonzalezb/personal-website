# Fuentes Tipográficas

## Fuente Principal (Títulos y Elementos Destacados)

### Baskervville
- **Tipo**: Serif
- **Uso**: Títulos, logo, nombres, elementos destacados
- **Pesos disponibles**: 
  - `400` (Regular)
  - `400` (Italic)
- **Importación**:
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Baskervville:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
  ```
- **CSS**:
  ```css
  font-family: 'Baskervville', serif;
  ```

**Elementos que la usan:**
- Logo (`.logo`)
- Nombre (`.name`)
- Títulos principales (`.title`)
- Títulos de sección (`.section-title`)
- Títulos de habilidades (`.skills h3`)
- Título de contacto (`.contact-title`)

---

## Fuente Secundaria (Texto General)

### Plus Jakarta Sans
- **Tipo**: Sans-serif
- **Uso**: Texto general del cuerpo, navegación, contenido
- **Pesos disponibles**: 
  - `300` (Light)
  - `400` (Regular)
  - `500` (Medium)
  - `600` (Semibold)
  - `700` (Bold)
- **Importación**:
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  ```
- **CSS**:
  ```css
  font-family: 'Plus Jakarta Sans', sans-serif;
  ```

**Elementos que la usan:**
- Body (texto general)
- Navegación (`.nav-link`)
- Botones (`.cta-button`)
- Texto de descripción (`.bio`, `.about-text`, etc.)
- Texto de contacto (`.contact-info`)

---

## Importación Completa (Ambas Fuentes)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baskervville:ital,wght@0,400;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## Variables CSS (Para Blog)

```css
--font-main: 'Baskervville', serif;
--font-secondary: 'Plus Jakarta Sans', sans-serif;
```

---

## Resumen Rápido

```
PRINCIPAL (Títulos):
Baskervville - Serif
Pesos: 400 (normal), 400 (italic)
Uso: Logo, nombres, títulos, elementos destacados

SECUNDARIA (Texto):
Plus Jakarta Sans - Sans-serif
Pesos: 300, 400, 500, 600, 700
Uso: Texto general, navegación, contenido
```

---

## Enlaces Útiles

- **Baskervville**: https://fonts.google.com/specimen/Baskervville
- **Plus Jakarta Sans**: https://fonts.google.com/specimen/Plus+Jakarta+Sans

