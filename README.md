# 🗺️ Departamentos de Colombia — Mapa Interactivo HTML

Versión principal del proyecto web estático con mapa interactivo de Colombia y páginas dedicadas a **Amazonas**, **Meta** y **Santander** (cultura, gastronomía, sitios turísticos y galerías de imágenes).

> Esta es la **versión canónica** del ejercicio (sustituye a la copia preliminar [`Departamentos-de-colombia-html`](https://github.com/Suarez-26/Departamentos-de-colombia-html)).

## 📂 Contenido principal

- `index.html`: mapa interactivo (`<map>` / `<area>`) con zonas destacadas.
- `amazonas.html`, `meta.html`, `santander.html`: páginas detalladas por departamento.
- `images/`: mapa base y galerías organizadas por departamento.

## 🚀 Cómo ejecutarlo localmente

### Opción 1: Abrir directamente
1. Clona el repositorio:
   ```bash
   git clone https://github.com/Suarez-26/Departamentos-de-Colombia.git
   cd Departamentos-de-Colombia
   ```
2. Abre `index.html` directamente en tu navegador.

### Opción 2: Servidor estático local
```bash
python -m http.server 8000
```
Luego abre `http://localhost:8000/index.html` en tu navegador (o usa **Live Server** en VS Code).

## 📝 Notas de desarrollo

- Se utilizó una herramienta de mapeo de coordenadas (`<area shape="poly">`) para delimitar las zonas interactivas del mapa.
- Se resaltaron los departamentos interactivos en la imagen principal para facilitar la navegación.
