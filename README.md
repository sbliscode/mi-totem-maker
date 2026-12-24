# mi-totem-maker
Aplicación web interactiva de aprendizaje creativo que permite a los visitantes generar tótems personalizados mediante un juego de preguntas, combinando diseño vectorial SVG y fabricación digital para crear recuerdos únicos mediante grabado láser.
# Mi Tótem Maker

**Imagina, crea y llévatelo.**

Mi Tótem Maker es un prototipo de aplicación web interactiva para ferias y eventos públicos. Invita a cada visitante a responder cuatro preguntas y obtener un tótem personalizado, con su nombre, un símbolo vectorial y un mensaje breve, que puede exportarse como SVG para preparar un grabado láser.

## Propósito

Transformar la entrega tradicional de artículos promocionales en una experiencia breve de aprendizaje creativo, donde las personas participan en el diseño de un recuerdo y descubren la relación entre ideas, diseño digital y fabricación.

## Funcionalidades actuales

- Juego guiado de cuatro preguntas: nombre, inspiración, cualidad y estilo.
- Composición de un símbolo a partir de opciones predefinidas.
- Mensaje corto relacionado con la cualidad elegida.
- Vista previa del resultado.
- Descarga de un archivo SVG con geometría y letras convertidas en trazados.
- Funcionamiento local en el navegador, sin conexión a internet ni dependencias externas.
- Reinicio para atender a un nuevo visitante.

> **Estado del proyecto:** prototipo inicial. La versión actual **no utiliza un modelo de inteligencia artificial generativa**; combina respuestas mediante reglas de composición vectorial. La integración de IA es una posible mejora futura.

## Cómo utilizarlo

1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno, como Microsoft Edge o Google Chrome.
3. Responde las cuatro preguntas.
4. Revisa la vista previa del tótem.
5. Selecciona **Descargar SVG**.
6. Importa el archivo en el software de preparación del grabado y revisa dimensiones y configuración antes de fabricar.

El SVG utiliza un lienzo nominal de **50 × 65 mm**. Ajusta su escala y ubicación al objeto que se vaya a personalizar.

## Publicación en GitHub Pages

1. Coloca la aplicación en la raíz del repositorio con el nombre `index.html`.
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/(root)`; guarda los cambios.
5. Cuando termine la publicación, utiliza la dirección que muestre GitHub Pages.

## Uso en ferias

El visitante realiza el juego y genera el SVG; el equipo facilitador revisa el diseño y prepara el grabado en un artículo promocional compatible. La fabricación debe realizarse en una zona controlada, con supervisión, ventilación y medidas de seguridad apropiadas para el equipo y el material.

**Antes de grabar:** verifica que el material sea apto para láser, comprueba el tamaño real del diseño y realiza pruebas de potencia, velocidad y enfoque. La exportación SVG no envía instrucciones directamente a la máquina.

## Próximos desarrollos posibles

- Incorporar generación creativa mediante IA con revisión previa a la exportación.
- Ampliar la biblioteca de símbolos y estilos.
- Añadir un modo de operador para controlar la cola de producción.
- Ajustar plantillas según el tipo de artículo promocional y el modelo de grabadora.
- Incorporar una experiencia pública mediante código QR.

## Tecnologías

HTML, CSS, JavaScript y SVG. El prototipo funciona en un solo archivo y no requiere servidor para su ejecución local.

## Licencia

**Pendiente de definir.** La publicación de un repositorio como público no implica por sí sola una licencia de reutilización. Antes de aceptar contribuciones o reutilización externa, agrega un archivo `LICENSE` con los términos elegidos.
