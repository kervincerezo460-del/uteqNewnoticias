# 📚 Revistas Científicas UTEQ - Aplicación Android

Aplicación móvil nativa para Android desarrollada en **Kotlin** para la consulta y lectura de las publicaciones periódicas y revistas científicas editadas por la **Universidad Técnica Estatal de Quevedo (UTEQ)**.

---

## 📱 Capturas de Pantalla

| Pantalla Principal - Lista de Revistas | Ediciones - Ciencias Sociales y Económicas |
| :---: | :---: |
| ![Lista de Revistas](docs/screenshots/screen1.png) | ![Ediciones CSYE](docs/screenshots/screen2.png) |

| Ediciones - Ciencia y Tecnología | Ediciones - Revista InGenio |
| :---: | :---: |
| ![Ediciones CYT](docs/screenshots/screen3.png) | ![Ediciones InGenio](docs/screenshots/screen4.png) |

---

## ✨ Características Principales

- 📖 **Exploración de Revistas Científicas**: Acceso directo al catálogo oficial de revistas de la UTEQ (*Revista de Ciencias Sociales y Económicas*, *Ciencia y Tecnología*, *Revista InGenio*).
- 📅 **Consulta de Ediciones y Volúmenes**: Navegación por volúmenes y números históricos organizados cronológicamente con metadatos como DOI y fecha de publicación.
- 📑 **Visualización de Artículos Científicos**:
  - Descarga directa e interacción con archivos **PDF**.
  - Visor **HTML** integrado y seguro para lectura fluida desde la aplicación.
  - Resumen detallado de cada artículo mediante ventanas emergentes interactivas.
- 🎨 **Diseño Moderno Material 3**:
  - Cabecera *Hero* con degradado verde institucional UTEQ (`#1E7A4C` a `#0A3C23`).
  - Tarjetas elevadas con bordes redondeados (`20dp`) y respuesta táctil.
  - Indicadores tipo píldora para estados de carga y metadatos.
  - Tema en **Modo Claro** optimizado para máxima legibilidad académica.

---

## 🛠️ Tecnologías y Librerías

- **Lenguaje**: Kotlin 1.9+
- **Interfaz de Usuario**: Android Jetpack, Material Design 3, `RecyclerView`, `MaterialCardView`.
- **Carga de Imágenes**: [Glide](https://github.com/bumptech/glide) para renderizado y almacenamiento en caché de portadas.
- **Redes y API**: Android Volley para peticiones HTTP/REST en formato JSON.
- **Formateo HTML**: `HtmlCompat` para parsear descripciones y resúmenes sin etiquetas redundantes.

---

## 📂 Estructura del Código

```text
app/src/main/java/ec/edu/uteq/revistas/
├── Api.kt               # Manejador de peticiones HTTP (Volley)
├── Enlaces.kt           # Utilidad para descargas y validación de URLs
├── Revista.kt           # Modelo de datos para Revistas
├── RevistaAdapter.kt    # Adaptador RecyclerView de Revistas
├── RevistasActivity.kt  # Pantalla principal del catálogo
├── Issue.kt             # Modelo de datos para Ediciones/Volúmenes
├── IssueAdapter.kt      # Adaptador RecyclerView de Ediciones
├── IssuesActivity.kt    # Pantalla de lista de ediciones
├── Publicacion.kt       # Modelo de datos para Artículos
├── PublicacionAdapter.kt# Adaptador RecyclerView de Artículos
├── PubsActivity.kt      # Pantalla de lista de artículos
├── HtmlActivity.kt      # Visor WebView seguro para contenido HTML
└── Pantalla.kt          # Extensión base para configuración de listas y tema claro
```

---

## 🚀 Requisitos e Instalación

1. **Requisitos**:
   - Android Studio Jellyfish (o superior).
   - JDK 17+.
   - Dispositivo o Emulador con Android 7.0 (API 24) o superior.

2. **Clonar y Compilar**:
   ```bash
   git clone https://github.com/usuario/revistas-uteq-android.git
   cd revistas-uteq-android
   ./gradlew assembleDebug
   ```

3. **Ejecutar en Dispositivo**:
   ```bash
   ./gradlew installDebug
   ```

---

## 🏫 Institución

**Universidad Técnica Estatal de Quevedo (UTEQ)**  
*Portal Oficial de Revistas Científicas*  
Quevedo - Ecuador
