##Documentación Técnica: Proyecto VETonline

###### Esta documentación detalla la arquitectura, el diseño de la interfaz y la estructura de código del sitio web VETonline.

###1. Información General.

- Proyecto: VETonline (Plataforma Web Veterinaria).
- Autor: Agustín Gabriel Almazán.
- Tecnologías: HTML5, CSS3 (Custom Properties, Flexbox, CSS Grid, Media Queries) Año: 2026.

###2. Arquitectura de Archivos.
###### El proyecto utiliza una arquitectura centralizada y simple, ideal para landings de alto rendimiento:

```
index.html: Estructura semántica de la página.
style.css: Estilos globales, componentes y diseño responsivo.
Activos Visuales: logo.png, imagen.png, mail.png, tel.png, footer-bg.png.
```
### 3. Estructura Semántica (HTML5).
###### La página se divide en cuatro bloques principales bien definidos:
```
Bloque de Navegación (<header>)
Contiene la identidad de la marca (.logo) y un menú de navegación (.nav-links) con enlaces de anclaje internos (#Inicio, #Consultas, #Contáctanos).
```
```
Sección de Bienvenida (<section id="Inicio">)
Actúa como la sección Hero del sitio. Presenta un encabezado principal <h1> y un banner gráfico (.pets-banner) con un contenedor preparado para evitar desbordamientos visuales.
```
```
Sección de Gestión (<section id="Consultas">)
Zona interactiva principal que contiene:
Una cabecera funcional con un botón de acción rápida (.btn-ingresar).
Un formulario estructurado (<form>) para recolectar datos de las mascotas.
```
```
Pie de Página Informativo (<footer id="Contáctanos">)
Espacio de conversión y soporte que agrupa los canales de atención (.contact-info), textos corporativos y los derechos de autor legales (.copyright).
```
###4. Sistema de Estilos y Diseño (CSS3).
######Reset General y Tipografía.
```
Se aplica un reset universal básico (*) para eliminar márgenes y paddings por defecto, configurando box-sizing: border-box para asegurar un cálculo preciso del tamaño de los elementos.
Tipografía principal: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif (Familia tipográfica legible y corporativa).
Comportamiento global: scroll-behavior: smooth para transiciones suaves al usar el menú.
```
######Paleta de Colores.
```
Púrpura Principal (#803ca3): Usado para la identidad, encabezados y fondos institucionales.
Teal/Verde Azulado (#00a896): Color de acento utilizado para botones de éxito (.btn-guardar), enlaces secundarios y llamadas a la acción.
Tonos de Fondo (#f3f4f6, #fff): Garantizan contraste y limpieza visual.
Texto e Indicadores (#333, #4b5563, #db2777): Alta legibilidad. El rosa (#db2777) se reserva para advertencias obligatorias.
```
######Elementos Gráficos por Código.
```
Clase .title-decor: Aplica un decorador estilizado debajo de los títulos principales mediante el pseudoelemento ::after, simulando ondas tipográficas (~~~).
```
###5. Componentes Clave.
######El Formulario de Registro.
```
El formulario utiliza CSS Grid (.form-grid) configurado en 3 columnas idénticas (repeat(3, 1fr)) con una separación limpia de 25px.
```
```
En CSS
$.form-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    align-items: flex-start;
}
```
```
Campos de Entrada (input[type="text"], select): Bordes completamente redondeados (border-radius: 20px), sin bordes nativos y con un fondo gris suave (#eef2f3).
Carga de Archivos (.file-input-wrapper): Maquetado con Flexbox para unificar estéticamente el botón gris de selección nativo con el texto informativo del estado del archivo.
```
###6. Diseño Responsivo (Adaptabilidad).
######El sitio web cambia dinámicamente su estructura usando Media Queries para ofrecer una experiencia óptima en cualquier dispositivo:
| Dispositivos      | Resolucion |
| --------- | -----:|
| Pantalla Grande  | 1024px |
| Tablets   |   768px - 1024px  |
| Móviles   |   480px - 768px  |
| Móviles Pequeños   |  480px  |

```
Tablets (max-width: 1024px): El formulario reduce su cuadrícula a 2 columnas y los espacios de contacto del footer se aproximan.
Móviles (max-width: 768px): El menú se apila verticalmente, la cuadrícula del formulario pasa a 1 sola columna (1fr) ocupando todo el ancho, y el botón "Guardar" se expande al 100% para facilitar el toque táctil.
Móviles pequeños (max-width: 480px): Los enlaces del menú adoptan una disposición en bloque de una sola columna y los elementos tipo radio se distribuyen uniformemente para evitar errores de selección.
Escritorio / Pantalla Grande (Más de 1024px): El sitio web se despliega en su máxima extensión visual para aprovechar el espacio horizontal. El menú se alinea horizontalmente y el formulario organiza sus campos en una cuadrícula limpia de 3 columnas.
```
###7. Recomendaciones Técnicas de Mejora.
######Accesibilidad (WCAG)
```
Completar los campos de formulario: Los elementos <input> y <select> carecen de atributos id que los vinculen con sus respectivas etiquetas <label>. Se aconseja añadir id e incorporar el atributo for="" en las etiquetas.
Atributo alt: Añadir descripciones claras en las imágenes de íconos y logotipos (logo.png, mail.png, tel.png) para los lectores de pantalla.
```
######Optimización y Estructura HTML.
```
Formulario Nativo: El botón principal .btn-guardar está declarado como type="button". Si se requiere procesar el formulario de forma nativa sin JavaScript, debe cambiarse a type="submit".
```
:fa-hand-o-down:
##Fin. Gracias por ver!!!
:fa-smile-o::fa-heart::fa-thumbs-o-up:
