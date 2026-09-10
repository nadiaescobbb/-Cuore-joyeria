# 💎 Cuore Joyería & Relojería — Documento de Traspaso y Contexto del Proyecto

> **Nota para la IA / Claude:** Este documento contiene el contexto completo de marca, la arquitectura técnica, las reglas de diseño y el historial de cambios del rediseño 2.0 de **Cuore Joyería y Relojería**. Utiliza esta guía como la fuente principal de verdad para futuras iteraciones y desarrollo.

---

## 📌 1. Resumen Ejecutivo del Proyecto

- **Cliente / Marca:** Cuore Joyería y Relojería (Local físico en Río Grande, Tierra del Fuego).
- **Ubicación del Proyecto en Disco:** `C:\Users\devco\.gemini\antigravity\scratch\Cuore-joyeria`
- **Tecnologías:** React, TypeScript, Vite, Tailwind CSS, Lucide Icons.
- **Servidor Local de Desarrollo:** `http://localhost:5173` (o `http://localhost:5175`).

---

## 🏛️ 2. Identidad Actual de la Marca Cuore

### **2.1. Historia y Legado Local**
- **Más de 40 años de trayectoria** ininterrumpida en la ciudad de Río Grande, Tierra del Fuego.
- **Local Físico:** Ubicado en la calle céntrica **San Martín 628, Río Grande**.
- **Negocio Familiar:** Tradición de orfebrería y atención cercana a generaciones de vecinos riograndenses.

### **2.2. Pilares del Negocio y Servicios Clave**
1. **Taller Propio de Joyería y Relojería:**
   - Fabricación artesanal de alianzas en **Oro 18kt** y **Plata 925**.
   - Reparación de joyas, soldadura de precisión, grabado personalizado y restauración de reliquias de familia.
2. **Relojería Exclusiva:**
   - Distribuidor oficial de marcas internacionales: **Casio**, **G-Shock**, **Edifice**, **Festina** y **Seiko**.
   - Importante: *Las marcas de relojes se exhiben exclusivamente dentro de la sección de relojería (`#watches`).*
3. **Compramos Oro:**
   - Tasación profesional transparente en el acto con cotización actualizada y pago inmediato.
4. **Facilidades y Logística:**
   - **3 Cuotas Sin Interés** con tarjetas locales y nacionales.
   - **Envíos a toda Tierra del Fuego** (Río Grande, Tolhuin y Ushuaia).

### **2.3. Sistema de Diseño Visual (UI/UX Guidelines)**
- **Paleta de Colores:**
  - `Marca / Acento Principal:` **`#9A0602`** (Rojo Rubí / Borgoña Imperial).
  - `Fondo Canvas:` **`#FEFEFE`** (Blanco Cálido Marfil).
  - `Texto / Neutro Oscuro:` **`#111111`** (Negro Carbón de Alto Contraste).
  - `Bordes & Separadores:` **`#E8E8E6`** o **`#9A0602`/15**.
- **Estilo Tipográfico:**
  - *Títulos Principal:* `font-heading` (Serif fina de alta joyería en cursiva/romana, p. ej. Playfair / Cormorant).
  - *Cuerpo & Botones:* `font-body` (Sans-serif limpia en mayúsculas con espaciado amplio `tracking-[0.18em]`).

---

## 🛠️ 3. Historial Completo de Cambios Realizados

### **3.1. Navegación Principal (`src/components/Navbar.tsx`)**
- **Posición Fija Independiente (`sticky top-0 bg-[#FEFEFE]`)**: Se separó la Navbar del Hero para que tenga su propio espacio blanco sólido con borde inferior elegante (`border-b border-[#E8E8E6]`), **sin solaparse ni flotar de forma transparente sobre las imágenes**.
- **Distribución de Tres Encabezados**:
  - *Izquierda:* Enlaces principales `JOYERÍA`, `RELOJES`, `TALLER`.
  - *Centro:* Logo institucional destacado (`/cuorelogorojoo.png`).
  - *Derecha:* Botón de acción principal `#9A0602` **`CONSULTAR`** (vínculo a WhatsApp).
- **Menú Mobile:** Cajón desplegable responsive adaptado a pantallas táctiles.

### **3.2. Hero Carrusel (`src/components/Hero.tsx`)**
- **Eliminación de Banners con Texto Congelado**: Se descartaron las imágenes WebP fijas que traían el texto horneado en los píxeles (evitando recortes indeseados de frases como `"LA FORMA DE UN 'Sí' ETERNO"` en laptops).
- **Tipografía HTML/CSS en Vivo**:
  - Todo el texto del carrusel se renderiza en tiempo real sobre fotografías de alta resolución (`/baner-anillos-hero.avif`, `/hero-banner-casio.jpg`, `/hero2.avif`).
  - **Garantía 0% Recortes:** El texto se adapta fluidamente a cualquier resolución de pantalla o dispositivo.
- **Limpieza Estética**: Se eliminaron recuadros/etiquetas molestos (*eyebrow tags*) y capas de tinte azulado, usando degradados oscuros completamente neutros.
- **Controles de Carrusel**:
  - Temporizador de 6 segundos por diapositiva con barra de progreso borgoña (`#9A0602`).
  - Chips interactivos con títulos de diapositiva (`01 · LA`, `02 · PRECISIÓN`, `03 · FABRICACIÓN`).
  - Botón de Pausa / Reproducción y flechas de navegación táctiles.

### **3.3. Sección de Historia y Fachada (`src/components/HistorySection.tsx`)**
- Incorporación de la fotografía real de la fachada del local en Río Grande (`/cuore.frente.jpeg`) destacando los **+40 años de trayectoria** y atención en la isla.

### **3.4. Sección del Taller (`src/components/WorkshopSection.tsx`)**
- Rediseño enfocado en los servicios a medida: confección de alianzas, reparación en el acto y asesoramiento directo.

### **3.5. Sección de Relojes (`src/components/WatchSection.tsx`)**
- Agrupación exclusiva de la línea de relojería oficial (Casio, G-Shock, Festina, Seiko).

### **3.6. Sección de Beneficios (`src/components/BenefitsSection.tsx`)**
- Tarjetas compactas de valor: Compra de Oro, 3 Cuotas sin Interés, Envíos en Tierra del Fuego y Garantía Escrita.

---

## 📂 4. Mapa del Proyecto y Archivos Relevantes

```
Cuore-joyeria/
├── public/
│   ├── baner-anillos-hero.avif   # Fotografía HD del Hero (Slide 1 Anillos)
│   ├── hero-banner-casio.jpg     # Banner publicitario Casio (Slide 2 Relojes)
│   ├── hero1.avif, hero2.avif    # Fotografías de taller y joyas finas
│   ├── cuore.frente.jpeg         # Fotografía real del local físico en Río Grande
│   ├── cuorelogorojoo.png        # Logo oficial de Cuore Joyería (Fondo transparente)
│   ├── cat-anillos.avif          # Imágenes de categorías
│   └── cat-aros.avif, cat-pulseras.avif
├── src/
│   ├── components/
│   │   ├── Navbar.tsx            # Header sticky blanco sólido
│   │   ├── Hero.tsx              # Carrusel principal con texto vivo HTML/CSS
│   │   ├── HistorySection.tsx    # Sección +40 años de trayectoria con foto del local
│   │   ├── WorkshopSection.tsx   # Taller de fabricación y composturas
│   │   ├── WatchSection.tsx      # Exclusivo relojería (Casio, G-Shock, Festina, Seiko)
│   │   ├── BenefitsSection.tsx   # Compramos oro, cuotas, envíos Tierra del Fuego
│   │   ├── ContactSection.tsx    # Dirección San Martín 628 y mapa
│   │   └── Footer.tsx            # Pie de página institucional
│   ├── constants/
│   │   └── wa.ts                 # Generador de enlaces directo a WhatsApp
│   ├── data/
│   │   └── nav.ts                # Configuración del menú de navegación
│   ├── App.tsx                   # Ensamblado principal de la página
│   └── main.tsx                  # Punto de entrada React
├── package.json
└── vite.config.ts
```

---

## ⚙️ 5. Guía Técnica e Instrucciones para Claude / IA

1. **Servidor de Desarrollo:**
   - Ejecutar desde terminal: `cmd.exe /c "npx vite --host"` dentro de `C:\Users\devco\.gemini\antigravity\scratch\Cuore-joyeria`.
2. **Build de Producción:**
   - Ejecutar: `cmd.exe /c "npx vite build"`.
3. **Reglas de Git:**
   - **NO realizar `git push`** a menos que el usuario lo solicite explícitamente ("subir a git").
   - Si el usuario pide un commit de git, la convención estricta es usar un mensaje técnico de máximo 3 palabras (ejemplo: `Update hero carousel`).
4. **Integridad de Código:**
   - Mantener siempre la paleta `#9A0602` (Acento) y `#FEFEFE` (Canvas).
   - No distorsionar las imágenes de joyas o banners gráficos.
   - Conservar el enlace de WhatsApp en todos los botones de consulta.
