# TP Integrador - Sitio web básico con HTML, CSS y JS 

Proyecto integrador creado para el curso "PHP Full Stack", dictado por la [Agencia de Habilidades para el Futuro](https://buenosaires.gob.ar/educacion/agencia-de-habilidades-para-el-futuro) (2021).

Presenta un sitio web para una conferencia ficticia, hecho con HTML, CSS, JavaScript y Bootstrap 5. El sitio puede visitarse en el siguiente enlace: [Conferencia Bs. As.](https://sgs2000.github.io/html/tpjavascript/index.html).

## Características

El sitio presenta dos páginas:

- **`index.html`**: página principal con un carrusel, tarjetas de oradores, información del lugar y la fecha, y un formulario para anotarse como orador.
- **`tickets.html`**: formulario con cálculo dinámico del total a pagar, según la cantidad de entradas y la categoría del comprador (con descuentos para estudiantes, trainees y juniors).

El diseño es responsivo y se adapta a distintos tamaños de pantalla gracias a Bootstrap 5. En la página de tickets, el valor base de la entrada es de $200 y la lógica está en `scripttickets.js`: el botón **Resumen** valida que la cantidad ingresada sea un número entero positivo, muestra un mensaje de error en caso contrario y, si es válida, aplica el descuento correspondiente a la categoría elegida. El botón **Borrar** limpia el formulario.

## Versión ampliada

Una versión ampliada de este proyecto, incorporando un sistema de registro de usuarios desarrollado con PHP y SQL puede visitarse en el siguiente enlace: [Sitio con PHP y SQL](https://sgs2000.github.io/#/portafolio/sitiophp).
