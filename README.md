# 🎄 Reconocedor Navideño

Página web que usa **Teachable Machine** para reconocer adornos navideños con la cámara en tiempo real.

## ¿Cómo funciona?
1. Se entrenó un modelo de reconocimiento de imágenes en Teachable Machine con varias categorías de objetos navideños y una clase de "fondo vacío".
2. El modelo se exportó como TensorFlow.js y se enlazó a la página con la librería `@teachablemachine/image`.
3. La página activa la cámara, analiza cada fotograma y muestra qué objeto detectó, con un mensaje y el porcentaje de seguridad.

## ¿Por qué la temática navideña?
Elegimos la temática navideña porque estamos en diciembre, una época en la que las familias arman el árbol, preparan regalos y decoran sus casas. Esto nos permitió conseguir fácilmente los objetos para entrenar el modelo, sin comprar nada extra. Además, los objetos navideños tienen formas y colores muy distintos entre sí, lo que ayuda a que el modelo los reconozca con mayor precisión. Por último, es un tema atractivo y cercano para cualquier usuario, lo que hace la página más divertida e interactiva.

## Tecnologías
- HTML, CSS y JavaScript
- [Teachable Machine](https://teachablemachine.withgoogle.com/)
- TensorFlow.js

## Cómo probarlo
1. Descarga o clona este repositorio.
2. Abre la carpeta en Visual Studio Code y ejecuta `index.html` con la extensión **Live Server** (la cámara solo funciona en `localhost` o `https`).
3. Permite el acceso a la cámara y haz clic en **Iniciar cámara**.

## Modelo
https://teachablemachine.withgoogle.com/models/wjPHuOfug/
