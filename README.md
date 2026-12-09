Valhalla, Deison Daniel Vélez Arroyave, Turing, cohorte 8.
https://github.com/daniel1027va/valhalla-landing-Daniel-V-lez.git

Decisiones tecnicas: 1.En la parte de HTML semantico decidi usar dos etiquetas, una es summary y la otra es details, con el fin de crear la seccion de preguntas y respuestas, para que las preguntas puedan desplegar las respuestas sin necesidad de usar JavaScript, y así quede mucho mejor la pagina.
2.


Declaracion de uso de IA: En la parte de HTML, no me imaginaba muy bien como podria hacer el menu de preguntas y respuestas sin usar JS, por ende acudi a la IA, este fue el promt: Actua como un experto en HTML semantico, Necesito crear un menu de preguntas y respuestas en la que cada pregunta se pueda desplegrar de forma individual, solo usando HTML, Por ningun motivo se puede usar Javascript y tampoco me des el codigo, solo necesito la instruccion de como hacerlo.
Y esta fue la salida: Instrucciones para construirlo

    Crea un contenedor principal: utiliza una etiqueta <section> para agrupar todas las preguntas y respuestas.
    Define cada pregunta como un elemento independiente: utiliza la etiqueta <details> para envolver cada pregunta junto con su respectiva respuesta.
    Establece el encabezado de cada pregunta: utiliza <summary> dentro de cada <details>. Esta etiqueta contendrá el texto de la pregunta y será el elemento sobre el que el usuario podrá hacer clic.
    Agrega la respuesta: después de <summary>, incorpora el contenido de la respuesta. Puedes utilizar etiquetas como <p>, <ul> o <ol>, dependiendo del tipo de información.
    Repite la estructura: crea un elemento <details> independiente por cada pregunta y respuesta.

Consideraciones importantes

    No necesitas JavaScript para controlar el comportamiento desplegable.
    Cada pregunta funcionará de manera independiente.
    Al hacer clic sobre una pregunta, se mostrará su respuesta.
    Al volver a hacer clic, la respuesta se ocultará.
    No utilices el atributo open si deseas que todas las preguntas aparezcan cerradas inicialmente.
    No utilices el atributo name en los elementos <details>, porque quieres permitir que varias preguntas permanezcan abiertas simultáneamente.

Recomendación semántica

La estructura conceptual que debes seguir es:

    <section>: agrupa el menú de preguntas frecuentes.
        <h2>: título general de la sección.
        <details>: primera pregunta y respuesta.
            <summary>: pregunta.
            <p>: respuesta.
        <details>: segunda pregunta y respuesta.
            <summary>: pregunta.
            <p>: respuesta.

Resultado esperado: tendrás un menú de preguntas frecuentes interactivo, accesible y construido únicamente con HTML, sin necesidad de JavaScript ni dependencias externas.


Retos encontrados:Crear una seccion de preguntas y respuestas sin JS fue algo confuso, pero, con la ayuda de la IA puede entender la estructura correcta en HTML para poder hacer el menu de una buena manera.