# Valhalla · Landing page

**Nombre:** Deivi García Granda
**Clan:** Ritchie
**Cohorte:** 8 plus

## Enlaces

- Repositorio: https://github.com/Deivilegend/Prueba-tecnica1

## Capturas

| Móvil (375 px) | Escritorio (1440 px) |
|---|---|
| ![Móvil](assets/img/movil.png) | ![Escritorio](assets/img/monitor.png) |

Validador W3C:

![Validador W3C](assets/img/validacion-w3c.png)

## Decisiones técnicas

1. **Preguntas frecuentes con `<details>` y `<summary>`.** Son etiquetas de HTML que abren y cierran el contenido sin JavaScript.
2. **Grid para las secciones de dos columnas y Flexbox para las filas.** Nosotros, Servicios y Preguntas usan `grid md:grid-cols-2`. El menú, las tarjetas de testimonios y los formularios usan `flex`.
3. **Carrusel de testimonios sin JavaScript.** Uso tres `input type="radio"` ocultos y las flechas son `<label>`. Al hacer clic en una flecha se marca un radio, y con `peer-checked` las tarjetas se mueven y la activa se pone naranja.

## Plus realizados

- **Plus A · Tailwind CSS v3.** Usé Tailwind 3.4.17 desde el CDN, con los colores y la tipografía del sistema de diseño en `tailwind.config` y Preflight desactivado.


## Retos

- **Preflight desactivado:** el navegador aplica sus propios márgenes y estilos. Lo resolví con clases como `m-0`, `list-none`, `p-0` y `no-underline`.
- **Carrusel sin JavaScript:** lo resolví con radios ocultos, `<label>` y las clases `peer-checked` de Tailwind.