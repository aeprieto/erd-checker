---
title: LAB12 - Corrección de prueba parcial de Diseño ER (respaldo)
---

# LAB12 - Corrección prueba parcial ER

> **⚠️ Página de respaldo**
>
> Esta página es una copia del LAB12 para cuando el Campus Virtual o el comprobador habitual no están disponibles. Al final de cada ejercicio tienes un enlace para comprobar tu modelo, pero **aquí no se registra nada**: anota tus errores y tus calificaciones igualmente, y cuando el Campus Virtual vuelva a estar disponible, completa allí el laboratorio y la tarea de autoevaluación.

## Objetivos

1.- Corregir con el comprobador, bloque a bloque, el diagrama Entidad/Relación que hiciste en la prueba parcial: el **Enunciado ER 17 VuelaBarato**.

2.- Calificar tu propia prueba aplicando los criterios de evaluación del diseño E/R.

---
## Contenidos

### Antes de empezar

### Corrección del Enunciado ER 17 VuelaBarato

---
## Antes de empezar

En este laboratorio vas a corregir tu propia prueba. Necesitas tener a mano:

- **Tu prueba en papel**, o una foto clara de tu diagrama.
- El [Resumen de los Criterios de Evaluación del examen de diseño E/R](https://github.com/bd-uex/bd-contenidos/blob/main/evaluacion/Resumen%20Criterios%20de%20Evaluaci%C3%B3n%20-%20Examen%20Entidad%20Relaci%C3%B3n.md), para saber cuánto resta cada error.

Crea en VS Code un archivo nuevo con **New Empty ER Model**, llámalo **ModeloVuelaBarato.erd** y añade la línea `notation=crowsfoot` justo debajo de la línea `erdiagram`.

### Cómo funciona cada ejercicio

Cada ejercicio corresponde a un bloque de la prueba, y en todos vas a seguir los mismos cuatro pasos:

1. **Pasa a BigER tu respuesta de ese bloque tal y como la hiciste en la prueba**, sin corregir nada, y añádela al final de tu archivo.
2. **Comprueba tu modelo en el comprobador** y anota todos los errores que te indique, **excepto los que solo se deban a que has llamado de otra forma una entidad, un atributo o una relación**. Los nombres de cada bloque los tienes en la nota del ejercicio.
3. **Califica el bloque**: parte de su puntuación máxima y resta lo que corresponda a cada error según los criterios de evaluación (6 puntos por un fallo grave, 2 por uno medio y 1 por uno leve). Un bloque nunca baja de 0, y un error que arrastres de un bloque anterior no se vuelve a restar.
4. **Corrige tu modelo hasta que el comprobador lo dé por bueno**, usando los nombres de la nota. Si al corregir aparece algún error nuevo de tu prueba que antes no se veía, anótalo también y réstalo de ese bloque.

El siguiente bloque se construye sobre la solución correcta de los anteriores, así que no podrás pasar al siguiente ejercicio hasta que el actual esté bien.

| Bloque | Contenido | Puntos |
|:--|:--|:--|
| A | Ubicación | 2 |
| B | Aerolíneas, rutas, aviones y vuelos | 4 |
| C | Asientos y ventajas | 2 |
| D | Clientes, pasajeros y compradores | 2 |
| E | Reservas y billetes | 3 |
| | **Total** | **13** |

> **Sé honesto contigo**: lo importante no es que la nota que te pongas sea alta, sino que el razonamiento de cada error sea correcto. Es la mejor forma de saber qué tienes que repasar antes de la prueba.

---
## Corrección del Enunciado ER 17 VuelaBarato

---
### Ejercicio 01 - Bloque A: Ubicación (2 puntos)

Este bloque corresponde a este párrafo del enunciado:

---
Los aeropuertos son los nodos de la red. De cada uno registramos su código IATA único (como "MAD" o "JFK") y su nombre. Los aeropuertos están ubicados en ciudades, y las ciudades pertenecen a países, información que guardaremos de manera consistente para permitir búsquedas y filtrados por ubicación: de cada país y de cada ciudad guardaremos un código y su nombre. Para facilitar esas búsquedas, puede haber ciudades registradas que no tengan aeropuerto, y países registrados que no tengan ninguna ciudad. Cada aeropuerto está organizado en una o varias terminales, que se identifican por un código dentro del aeropuerto al que pertenecen, que puede ser una letra o un número (la terminal 1 de Barajas no tiene nada que ver con la terminal 1 del JFK), y tienen un nombre (por ejemplo, la terminal 4 de Barajas es conocida como "T4").

---

Pasa a BigER tu respuesta del bloque A tal y como la hiciste en la prueba, añádela a tu archivo y comprueba el modelo completo en el comprobador. Anota sus errores, excepto los de nombres, y califica el bloque sobre **2 puntos**. Después, corrige tu modelo hasta que el comprobador lo dé por bueno.

> **Nombres para el comprobador**: las entidades `Pais` (`codigo_pais`, `nombre`), `Ciudad` (`codigo_ciudad`, `nombre`), `Aeropuerto` (`codigo_iata`, `nombre`), `Terminal` (`codigo_terminal`, `nombre`), y las relaciones `pertenece_a`, `ubicado_en` y `tiene_terminal`.

> **⚠️ No pases al siguiente bloque sin calificarte en este**: anota tu calificación del bloque A y los errores que la justifican, con su código de los criterios (por ejemplo, L3) y lo que resta cada uno.


> **🔎 Comprueba tu modelo del ejercicio 01** en el [comprobador de respaldo](https://aeprieto.github.io/erd-checker/erd-checker.html?c=1fNhAoklRQG5DaziMqxy2hhDdbhbYIUA0wUweatcpYDi_QVYayuQVfoom7DTF-oum8yps3dI0NYzJ9nwlTxGYGHD2j3ozXmqkzZQQH1WOYI8ZQmzKjycI2ZoVba54n4Urp4hPDlqa37X1p-ctmwhhCrhR6hM21lEwqX7ATCMZXeASjUCoAh1t5_vVgVOxU95vFrLOkgwnPybg245I73C61LYqjUhGMKj6T0NOasRboGjmrZG8sV1ehBgcDV7YawNlpVHBmOtIJkjXMkAdEmkBijjXrIAxDPDlyjE4bYXA4h6-Dro2_Tednsqw2X9sDwzfq9mFW_Gag){:target="_blank"}. Se abre en una pestaña nueva.

---
### Ejercicio 02 - Bloque B: Aerolíneas, rutas, aviones y vuelos (4 puntos)

Este bloque corresponde a estos párrafos del enunciado:

---
La plataforma trabaja con distintas aerolíneas colaboradoras. De cada una guardaremos su código IATA único (como ese "IB" que ves en las pantallas), su nombre comercial y su URL oficial. El catálogo de rutas es la columna vertebral de la plataforma: una ruta representa el trayecto abstracto entre dos aeropuertos, independientemente de cuándo o quién la opere o desde qué terminal concreta salga cada vuelo. Cada ruta tiene un código único y una distancia en kilómetros, y conecta un aeropuerto de origen con un aeropuerto de destino. Puede haber aeropuertos que todavía no sean origen ni destino de ninguna ruta, y rutas para las que todavía no haya ningún vuelo.

Las aerolíneas operan vuelos concretos basados en esas rutas, aunque alguna aerolínea puede no tener todavía ningún vuelo en la plataforma. El mismo número de vuelo se repite cada día (el IB3456 sale todas las mañanas), así que cada vuelo se identifica por su número y su fecha dentro de la aerolínea que lo opera (el vuelo 3456 de Iberia no guarda ninguna relación con el 3456 de Lufthansa, y el vuelo 3456 de Iberia del 15 de febrero de 2027 no es el mismo que el del 16 de febrero de 2027). De cada vuelo guardamos también sus horas de salida y de llegada y su estado ("Programado", "Cancelado", etc.). Todo vuelo se basa en una única ruta, es operado por un único avión, sale de una terminal concreta del aeropuerto de origen y llega a otra terminal concreta del aeropuerto de destino, aunque puede haber terminales de las que no salga ni a las que llegue ningún vuelo de la plataforma (no es necesario representar en el diagrama que esas terminales pertenezcan a los aeropuertos de la ruta). De los aviones registramos su matrícula única, modelo y capacidad; puede haber aviones recién incorporados que todavía no hayan operado ningún vuelo. Por último, un vuelo de salida puede estar esperando a los pasajeros de varios vuelos previos que acaban de aterrizar, y a su vez un vuelo que aterriza puede repartir a su gente en múltiples vuelos de conexión. Necesitamos saber el tipo de conexión de cada pareja de vuelos, por si los pobres pasajeros tendrán que correr para cambiar de avión.

---

Pasa a BigER tu respuesta del bloque B tal y como la hiciste en la prueba, añádela a tu archivo y comprueba el modelo completo en el comprobador. Anota sus errores, excepto los de nombres, y califica el bloque sobre **4 puntos**. Después, corrige tu modelo hasta que el comprobador lo dé por bueno.

> **Nombres para el comprobador**: las entidades `Ruta` (`codigo_ruta`, `distancia_km`), `Aerolinea` (`codigo_iata`, `nombre_comercial`, `url`), `Avion` (`matricula`, `modelo`, `capacidad`), `Vuelo` (`numero_vuelo`, `fecha`, `hora_salida`, `hora_llegada`, `estado`), y las relaciones `tiene_origen`, `tiene_destino`, `opera`, `se_basa_en`, `operado_con`, `sale_de`, `llega_a` y `conecta_con` (`tipo_conexion`; roles `Previo` y `Conexion`).

> **⚠️ No pases al siguiente bloque sin calificarte en este**: anota tu calificación del bloque B y los errores que la justifican, con su código de los criterios (por ejemplo, L3) y lo que resta cada uno.


> **🔎 Comprueba tu modelo del ejercicio 02** en el [comprobador de respaldo](https://aeprieto.github.io/erd-checker/erd-checker.html?c=xTedIpklRfq5GS9Pd_33WiHJVB6ZHgBlomIsoAYDycLivWG32XdUy4a5Lp7p1Y525nBrWDjspyH9r5QQDgbJP7XT0mPbaZuVI6CrPKK0MZF7RB-yG0FBgacVJa1tuN4y3Wdnm7ocnE5XD5bAEoVFpDjgqBv3xhAFdECxt1_G1KFVY9Beh058r8ZcAeFTX4acAZLjcTWuBOd8VsFLVJBrfGnSDz9HUOwE1CT8rrKDCUE_BeP3TylqoG4_PsW7ofEpKCAepgJLnfVrU6nhThc5Dxsq5q08B8gv0ZKcC0CoEy2u6gyJXKjkMXqQXMyiHPWNSDq0ZAEF55ATNxDEHb4gvhyrDQJ-X7G9N1bykT3ig_FWdBO2iEjeYU0LsTBQlrKsjbyWs3tjafoe4gANt5hQFJU7PuYL3q5fy9M8rQ3muNRt3o1VTyhr9NdP_55P8jIFqIEO2ABPJ86TVFlMseMay2VxRUqNT88K4iIkMJSOC-0y7qo4A7dmPgpfCjMsvo-zMF5OBecU1eqHUYCn0rK9-WHXkkpqegWPumYgO2wPmNpbiiZlDb7ifWrvOs8m-46NgVjM9DN1tjeJnjM8RxPr94RQNMNsqCnYmm-XZwza9jMvn08bw0BANHYElfaryfBjm4f0-76q-By49gtR6ThYErfIN2CTcSpE){:target="_blank"}. Se abre en una pestaña nueva.

---
### Ejercicio 03 - Bloque C: Asientos y ventajas (2 puntos)

Este bloque corresponde a este párrafo del enunciado:

---
Para cada vuelo, la plataforma dispone de uno o varios asientos, de los que guardamos su número de asiento (único dentro de ese vuelo) y su precio. Además, la plataforma mantiene un catálogo estandarizado de ventajas (equipaje en bodega, comida incluida, embarque prioritario, etc.), cada una con un código y una descripción. Cada asiento puede incluir varias ventajas o ninguna, y puede haber ventajas del catálogo que no incluya ningún asiento. Lo que cuesta cada ventaja depende del asiento en el que se ofrece: el equipaje en bodega no cuesta lo mismo en un vuelo entre Madrid y Barcelona que en uno entre Madrid y Tokio.

---

Pasa a BigER tu respuesta del bloque C tal y como la hiciste en la prueba, añádela a tu archivo y comprueba el modelo completo en el comprobador. Anota sus errores, excepto los de nombres, y califica el bloque sobre **2 puntos**. Después, corrige tu modelo hasta que el comprobador lo dé por bueno.

> **Nombres para el comprobador**: las entidades `Asiento` (`numero_asiento`, `precio`), `Ventaja` (`codigo_ventaja`, `descripcion`), y las relaciones `dispone_de` y `incluye` (`coste_adicional`).

> **⚠️ No pases al siguiente bloque sin calificarte en este**: anota tu calificación del bloque C y los errores que la justifican, con su código de los criterios (por ejemplo, L3) y lo que resta cada uno.


> **🔎 Comprueba tu modelo del ejercicio 03** en el [comprobador de respaldo](https://aeprieto.github.io/erd-checker/erd-checker.html?c=xTcdI1lURfmtn9kESGYaZ7J32QYjiwDBwnt820SCZ1O6lnyyIuzV24a59qZd8r-7LgZDRvMhzLz_BxeFpBxGj54hdXJNsSVBVAx-8F8MMb0OOS4-PanrbIz_rMqZ_HiDD2DamRgZj9ZGeabJ70woZboDbPcd5vYBw_b6qelvc2nudBJEazyEyokKP2gS6znI-86Vri0SKwkDsXNVBifILHyJhP3xwg-QKg1z4jo21XkM1D9awY7Y3B2WNxhNYtjFnSMgydyO1ZKxaP22oT_Bb-rD6AjZ1Ggd7arSnhbrQ1AUda_E_EdWPm7dshxvokCmqdfdCHiPkFdY3MjlHOYtove23NmhsYSVY29EZThLrHxYjeX8i6J6PGYGgbI8SFWavKeJ9_XoqgeyANcqhp0vG7RfSAUaWwFXNatyx8cptCH0iM1x9rhcQsf--pcd0ktKE_ARNHty8KBInU2my2z_UIInk34PYIvWTopO3jrVtchPCcDoCnjTYKxYsstrYQlgw5TDNJbE6cMLxfdb9npnZ7gcO8FxrVAwXCR2OXejOy9AxTQE1cCBHqHWrQrlkUVSpKhhdFbUPFSF1_8id-PBATDw-WuKayHYu0GJRp4z44fGja20dckxx5DzuNCne2L14ZsYcHGVeLrxVuqp6rk_3TD9uji_MW793dvMLlu26zcheoE0sme7kCkMpSXk-UBL6RvI0pDH8VejYI0cVGfg9SQH8bLrDFaZdgu33R73rScQRH2ZeB5lVmQTHK7V3v4CZ8uc0zm8PXzNFUH8FuSFvV8){:target="_blank"}. Se abre en una pestaña nueva.

---
### Ejercicio 04 - Bloque D: Clientes, pasajeros y compradores (2 puntos)

Este bloque corresponde a este párrafo del enunciado:

---
Los clientes se registran en la plataforma con un identificador único, nombre, dos apellidos, DNI único, email único y teléfono. Entre los clientes distinguimos dos papeles. Los pasajeros son los clientes que ocupan físicamente un asiento en algún vuelo, y de ellos, por exigencia de las autoridades aeroportuarias, debemos guardar también su fecha de nacimiento y su nacionalidad (uno de los países registrados en la plataforma). Los compradores son los clientes que han pagado alguna reserva, y de ellos guardamos además su dirección de facturación. Un mismo cliente puede desempeñar los dos papeles, como quien compra su propio billete, o solo uno de ellos: un padre puede comprar los billetes para toda su familia sin volar él mismo, y sus hijos serán pasajeros sin haber comprado nada. También puede haber clientes recién registrados que todavía no desempeñen ninguno de los dos.

---

Pasa a BigER tu respuesta del bloque D tal y como la hiciste en la prueba, añádela a tu archivo y comprueba el modelo completo en el comprobador. Anota sus errores, excepto los de nombres, y califica el bloque sobre **2 puntos**. Después, corrige tu modelo hasta que el comprobador lo dé por bueno.

> **Nombres para el comprobador**: las entidades `Cliente` (`id_cliente`, `dni`, `email`, `nombre`, `apellido_1`, `apellido_2`, `telefono`), `Pasajero` (`fecha_nacimiento`), `Comprador` (`direccion_facturacion`), y la relación `tiene_nacionalidad`.

> **⚠️ No pases al siguiente bloque sin calificarte en este**: anota tu calificación del bloque D y los errores que la justifican, con su código de los criterios (por ejemplo, L3) y lo que resta cada uno.


> **🔎 Comprueba tu modelo del ejercicio 04** en el [comprobador de respaldo](https://aeprieto.github.io/erd-checker/erd-checker.html?c=zTUdI2lSWfm5Z3lPRzTBI0ZeVSTLQWhrVHXe4SdEM2qWhRZvIEyc_6z3ZpzD063KrNISVjMDSZ8Pazaaw4FNh5dE3QRnhgf1xa9aT94xlmpbTFlfwZqb7D655lQLxSu9Vk2WQ5ZfrNhLXseXoXdIeqyfx8uZ0kX2DSKmECljWLzZsFaSaSKtMUMwCbKQJukecizk5XtKqMeQ0p4Hn2k0xSZ0McqSWxONl7qK_GFwgQrObyWUqmaCgy0eRqm_t5a55fXfG93yArPxtF7ScEY63I3H3EUVLszPSGZThG9PwgMJOEUvlErRC5KiljK4xxT5y1k970tQZP7JzVtcqzp-x5mwVJHhwrNrt1wa4KrPCZ-RQo8SHdEuupEjrwWy6JlZ_jpsCZKlb9fROM6pnKerMZxqJ9dhWfbq1FMrGXrP9DAfvvFvGzvbvlSKIK_1qU4v4HdDN7OyQXchCJ_yzY7xfYLwSgod5gyZ3pZhoEoOH4R22NnsXS4bQjw8Aa7ACTrc4iTnmbG5xg4VhbbFpVfKW74mB-6SICEoM0of-PSsUVpDOWmgYGzxfHFjfBKQJn4jABAfsAK4VgLeBq4aE7WFD0z9C4EgwGY2RmssS2D6u4ScbFOrrFrV6fC8jrEdt0m_NHFOYFAb1te1egLg8WPp2y-NlJ8dcyo2HVHgNQ_JlcC-rOsn8uwZIaWlpD5clXTCly2z9dV_OZMT6OtZv2fHQk9S16lSobrNf4rKU_h6yePx5DI7vTC-JHgqQWyHFMlIa-qJV91SjuiZBIrWeAugq8BAdqaaF_QHNWS9acyVnVtm6bdceodyluif-Eh2P3mLBz0oQZUPNp_bJnFtkXiKvbcvk6Kh9Ih4kj6QhHF3aokG2fuRjdLWC4rhyg4LqS--4C5FfhPn1Q-W0mQHyvSzXoaXW9CA_4ElStz-EYVx6s9sApvw1Zql5PbU8Tyt-Z1F_LPAzi3amVqDIlH6AlFFM9uUyjWES0JvZHVc3W9wggCVFrR37y3vghOS32oEcZ6gXeCoDBV2LF9NwXXj2mrX0xegLfmMmSv1X9SWVNTYN8TX2Rd4Y05L8KXAs4da7N7pq6_m5Skyx_tD){:target="_blank"}. Se abre en una pestaña nueva.

---
### Ejercicio 05 - Bloque E: Reservas y billetes (3 puntos)

Este bloque corresponde a este párrafo del enunciado:

---
Cuando se realiza una reserva, se genera un localizador alfanumérico único que agrupa uno o varios billetes, almacenando también la fecha de reserva y el importe total pagado, que debe conservarse para futuras auditorías aunque pueda calcularse a partir de los precios de los asientos reservados y de sus ventajas. Cada reserva la paga un único comprador, independientemente de si él mismo viaja o no, y todo comprador ha pagado al menos una reserva. Cada billete individual tiene su propio código único y está asociado al asiento adquirido y al pasajero titular que ocupará ese asiento; todo pasajero es titular de al menos un billete. Cada asiento solo puede venderse una vez, y puede haber asientos que todavía no se hayan vendido. Además, en el billete guardaremos, en un único campo de texto, las peticiones especiales del pasajero (como menores que viajan sin acompañante o personas que requieren asistencia por movilidad reducida).

---

Pasa a BigER tu respuesta del bloque E tal y como la hiciste en la prueba, añádela a tu archivo y comprueba el modelo completo en el comprobador. Anota sus errores, excepto los de nombres, y califica el bloque sobre **3 puntos**. Después, corrige tu modelo hasta que el comprobador lo dé por bueno.

> **Nombres para el comprobador**: las entidades `Reserva` (`localizador`, `fecha_reserva`, `importe_pagado`), `Billete` (`codigo_billete`, `peticiones_especiales`), y las relaciones `pagada_por`, `agrupa`, `es_titular_de` y `corresponde_a`.

> **⚠️ No pases al siguiente bloque sin calificarte en este**: anota tu calificación del bloque E y los errores que la justifican, con su código de los criterios (por ejemplo, L3) y lo que resta cada uno.


> **🔎 Comprueba tu modelo del ejercicio 05** en el [comprobador de respaldo](https://aeprieto.github.io/erd-checker/erd-checker.html?c=zTWdIlFSRfqpGWHpDrQlrOREU2Eq3uhCA-CdZHqwy1IbcCN1hvX-ACvLKUuWoBS-22a0PrXZB9gUJwAxmbmceY9v2S5Ds1fJuI0scbVUwza1WhFuvFpMpQ3B90_PInwQ-NCx7-R4KigTbTTcFQM3joCA7xJX2gflt7mKv4ahhkQtweQfJeX3viGV_STkWf4X1w8pjBfULCqsND4Jb5uMHjuinl3s1nh1wJ4NalVgBw4Zi4HszG-6OP9PEAicjgXTrT8iNTUUKzozC2AO57byCxlfXwbahezUL1aoxCQr4u3jUjqBKO2uTaNxvJbd1Weqka4T65R_FVbDCzLQM-ifPBnnTguiR8pWfde6sa7ihGvz3h3y9Ek9s7q_Lv7FPona7wMboHvPyJ702FHcgWvsm67UPc4zFIyLgpvM7qJvUbOAT4ihYAf0sYJfH0FQj-f0U318ig776p-HdHH4Xrbg9IDlS1gJhd_1Vwcc5WvffVQYIfY56ebTaXjelTViN0WiA_K0VafWoinB8tMG3eSUc8pufOBRc4VVXmlx6f-3ZhpTpVTavc7fR0h8rSJqbeYaAoiIENp6BJsDtBhORFs0IjmnrvLfzcPxozOxNIh1I0rHGO5TcnCqWi6RDK59i14liMAZ_H0MoON4SkrOR0opjAudt8p3G3OyBYds4ErggcW9gyySFs_-DNoXRnlBjldRcH2KihlYAJweYTn7LaFASl1-QMvvfY1rii69J2H52OhHF8egNss_QaFaqR7m9vpSnGHDe-S4oBW5ACrVyIv5hX4lHOSLNyNDrBDAyT7eSNntAmwZS0cpBGvMcxgg4vcuLIWQ57L_Th0vmgheruc5cy0P4df0Y50JT0Wgkf1kg3fiz3-qxcpv2eLzEoA-3yqpBXx6-CI0UBzBVATGYSXzUvhOLh2N2RA1UjKQg6sdFaAEWDI_9XqqsghAJEeH7vh1nwlTSg8cp6-Us9vefjA2dzYd47rgHRuKFSsrd1PvzkR8OYglvj9l5i5Ryd7c2nVHHY1dUbNvamO2BoeFEeSx_FjWVw8H9JOwPOFehB1N5Wo40da4d_2BTq6lDgGODLuKFoAt6mWPhdEmn08J3yA89ezRQKOCXBkdxw8Vhb7pBqyI4_Nj74lsA_fSx6hExHeaCVSNNXraCiFx2Kmk_dBO-EuMIp-j3AjY5-c0oJH9_OtcelUAL1tkLs4xmg_oBcJI_MZd_AbEDn134NEEBCzfdAEJTYTy1tPaPpdmtUDspNBNTMpxqIDLiRVIkXw){:target="_blank"}. Se abre en una pestaña nueva.

---
### Fin

¡Enhorabuena! Has corregido tu diagrama del Enunciado ER 17 VuelaBarato bloque a bloque.

> **📝 Si has hecho la prueba parcial**, ve ahora a la tarea [**Autoevaluación de la prueba parcial 2**](https://campusvirtual.unex.es/zonauex/avuex/mod/assign/view.php?id=1773021) del Campus Virtual y sube un archivo de texto en el que razones, bloque por bloque, la calificación que te has puesto: los errores de cada bloque, con su código y lo que resta, y la calificación resultante.

![](https://raw.githubusercontent.com/bd-uex/bd-contenidos/main/imgs/BD%20-%20ERD%20resuelto%20por%20Bender.png)

Imagen generada por IA (Gemini Pro 2.5)

---
