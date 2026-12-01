# 📝 Examen UT 4 - Maquetación CSS (LMGI 25-26)

Este repositorio contiene el enunciado, los recursos base y la solución para el examen de la **Unidad de Trabajo 4 (Hojas de Estilo en Cascada - CSS)** del módulo profesional **Lenguajes de Marcas y Sistemas de Gestión de Información (LMGI)**.

---

## 🎯 Objetivo del Proyecto

El reto principal de esta práctica/examen consiste en **reproducir fielmente el diseño visual** mostrado en la imagen de referencia ubicada dentro de la carpeta `_doc/`, escribiendo únicamente el código **CSS** necesario.

### ⚠️ Reglas y Restricciones Estrictas
Para que la solución sea válida, se deben respetar las siguientes normas:
1. **🚫 Prohibido modificar el HTML:** El archivo `index.html` (o los archivos `.html` proporcionados) debe permanecer intacto. No se pueden añadir ni eliminar etiquetas, clases (`class`), identificadores (`id`) ni estilos en línea (`style="..."`).
2. **🚫 Prohibido modificar las imágenes:** No se permite editar, recortar, redimensionar ni sustituir los archivos de imagen originales del proyecto.
3. **✅ Uso exclusivo de CSS:** Toda la maquetación, posicionamiento, tipografía, colores, bordes, sombras y efectos visuales deben lograrse mediante las hojas de estilo correspondientes.

---

## 📁 Estructura del Repositorio

```text
lmgi-25-26-ut-4-examen/
├── _doc/               # Imagen/es de referencia con el resultado visual esperado
├── css/                # Hojas de estilo con la solución implementada
├── img/                # Recursos gráficos e imágenes del proyecto (no modificar)
├── index.html          # Estructura base del documento web (no modificar)
└── README.md           # Documentación del proyecto
```
*(Nota: Ajusta los nombres de las carpetas `css/` o `img/` si en tu estructura local tienen otra denominación, como `assets/` o `estilos/`).*

---

## 🚀 Cómo visualizar el proyecto

1. **Clona este repositorio** en tu equipo local:
   ```bash
   git clone https://github.com/jsotera/lmgi-25-26-ut-4-examen.git
   ```
2. **Accede a la carpeta** del proyecto:
   ```bash
   cd lmgi-25-26-ut-4-examen
   ```
3. **Abre el proyecto:**
   - Puedes abrir directamente el archivo `index.html` haciendo doble clic sobre él en tu explorador de archivos.
   - *(Recomendado)* Ábrelo con **Visual Studio Code** y utiliza la extensión **Live Server** para visualizar los cambios en tiempo real.
4. **Compara el resultado** obtenido en el navegador con la imagen de referencia almacenada en el directorio `_doc/`.

---

## 🛠️ Contenidos y Técnicas CSS Evaluadas

Para resolver este ejercicio sin alterar el marcado HTML, se hace uso de:
* **Selectores avanzados:** Selectores de descendientes, hijos directos (`>`), hermanos (`+`, `~`), atributos y pseudoclases (`:hover`, `:nth-child()`, `:first-child`, etc.).
* **Modelo de cajas (Box Model):** Gestión precisa de márgenes (`margin`), rellenos (`padding`), bordes (`border`) y `box-sizing: border-box`.
* **Layout y Posicionamiento:** Uso de **Flexbox** y/o **CSS Grid**, así como posicionamiento (`relative`, `absolute`, `fixed`) según los requerimientos del diseño.
* **Estilizado visual:** Tipografías, fondos, opacidad, bordes redondeados y ajuste de imágenes (`object-fit`).

---

## 👤 Autor

* **jsotera** - [Perfil de GitHub](https://github.com/jsotera)