María Teresa de la Fuente C.
Ruta GitHub: https://github.com/mt-dafonte/verde-moda-bootstrap.git

# verde-moda
Sitio web VerdeModa

Este proyecto corresponde al sitio web "VerdeModa", una pequeña tienda de ropa sustentable que ha crecido gracias al boca a boca y redes sociales. Actualmente, su presencia online es limitada, ya que solo cuenta con un catálogo en PDF y toma pedidos por Whatsapp.
Con el objetivo de mejorar la experiencia del cliente y ampliar el alcance de la tienda, se busca implementar un sitio web responsive, visualmente atractivo y de fácil mantención, que esté alineado con la imagen de la marca.

# Ejercicio M3 ABP5
Utilizando Bootstrap 5.3.x como Framework CSS

# Actividad
Se incorporó al proyecto VerdeModa un diseño Bootstrap 5.3.x como Framework CSS.
Se usaron clases y componentes de Bootstrap para construir la esturctura básica de la página web, compuesta de:
- Contenedor para centralizar y ajustar los contenidos
- Caja del contenedor principal según los requisitos solicitados (80% del ancho, centrado horizontalmente, borde gris de 1px, padding de 20px y margen para que no toque los bordes de la ventana)
- Barra de navegación con menú que se ajusta a dispositivos móviles
- Sección de contenido principal con cards de bootstrap, distribuidas con grid
- Footer de diseño simple

Además, se utilizó SASS para la modulación de estilos. Se definieron las variables globales para colores y fuentes en el archivo _variables.scss, crearon mixins reutilizables en el archivo _mixins.scss y estilos adicionales en _body.scss y _cards.scss. También se creó un archivo _reset.scss para la formatación inicial y todo se llamó desde el archivo custom.scss que generó el archivo custom.css, vinculado desde el html.

Se creó una interfaz responsiva usando Bootstrap, la cual se adapta a diferentes tamaños de pantalla.