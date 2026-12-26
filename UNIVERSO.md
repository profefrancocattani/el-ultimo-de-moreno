# El universo de El último de Moreno

Guía de lo que hay en el barrio y de cómo sumar cosas sin romper lo que ya cuenta el juego.

## Reglas de la casa
- **Todo vive en `index.html`.** Las texturas se dibujan por código, a 32 píxeles por metro.
- **Horas:** 00:47 en los niveles 1 y 3; el 2 arranca 01:38; el 4 va de 00:48 a 04:12; el 5 atrasa de 04:12 a 00:47. La radio y los afiches dicen siempre 00:47. El nivel 5 es miércoles.
- **Voz, niveles 1 a 4:** mayúsculas, voseo, humor seco, dos o tres frases cortas. El chiste llega al final y no se explica.
- **Voz, nivel 5:** todo lo que se lee lo piensa él, en primera persona. El banco con velas, los que se ven a oscuras y Mica no llevan texto.
- **Textos nuevos:** hasta 150 letras. Se evitan las fórmulas "no es X, es Y", "mientras A, B" y "poco X, mucho Y".
- Sin políticos, clubes, marcas ni personas reales.

## Lo que ya estaba
El guarda y su picadora, el sereno del kiosco, la señora de la bolsa, el pibe de los auriculares, el boletero, Madame Zulma, Rocco, El Tucu, los del fondo, lo que nota (interno 47), el hombre del termo, Mamá y Mica. La Perlita, ramal 311. "Es por convenio."

## Lo que se sumó
| Hilo | Qué es | Dónde aparece |
|---|---|---|
| **Santa Espera** | Patrona de los que perdieron el último. Está sentada en un banco, con una bolsa en la falda. Le dejan tarjetas SUBE y relojes parados. "Ya viene." | Mural del túnel y gruta de la parada (N1), grutas del camino (N2) y del andén (N3), la santa del taller (N4), estampita del hall (N5). La del banco con velas no lleva texto. |
| **Las esperas** | Los fierros que quedan en los techos para hacer un piso más. | Techos de todo el barrio. |
| **Los del fondo** | Los tres del último asiento también son una banda. Tocan el sábado a las 00:47. "Gira 47 años." | Afiches y murales. |
| **Tito Conducción** | Candidato eterno: 83, 99, 2027. Lista 47. "Con Tito era igual." | Paredes a la cal, local partidario. |
| **Club Fin de Vía** | Celeste y amarillo. "Pasión que espera." Un partido 0 a 0 suspendido en el minuto 47. Se juegan los 43 que faltan, con fecha a confirmar. | Cancha y sede (N1), una sede que vuelve a pasar (N2), cancha prendida (N3), banderín de la cantina (N4), cartel gastado (N5). |
| **FM La Vuelta, 00.47** | "Lo que ya sonó." El locutor saluda a los que esperan. Su antena, con luz roja, se ve en el horizonte. | Cartel del trasbordo, radios, horizonte. |
| **El chatarrero** | Compra heladeras, baterías y horas sueltas. Se lo oye por el parlante; la chata está vacía. | Descampado (N1) y a lo lejos en otros niveles. |
| **Brian y Yesi** | Se cuentan por pasacalles: *Yesi perdoname* y *Yesi contestame* (N1), *Yesi tomo el 311* (N2), *Brian bajalos* (N4), *Bienvenido Thiago* (N5). | Calles. |
| **Comedor Los Martes** | El comedor del barrio. Él pela papas en el de Cuartel V. | Calle oscura (N1), calle de vuelta (N5). |
| **Gomería El 47** | Auxilio las 24 horas. "Ya vuelvo." | Calle comercial (N1), galpón (N4). |
| **La feria** | Tapada con lonas hasta mañana. | Trasbordo (N1), andenes (N3), dársena (N5). |
| **Filete** | Los 311 están fileteados. En la culata: "Si me seguís, no llegás". En el taller hay una tabla con la frase a medio pintar. | Colectivos, su interior, el taller (N4), la portada y la página. |

## Piezas para armar barrio (buscar `BARRIO` y `KIT` en `index.html`)
- `techos({eje,a,b,w,atras,y,seed,piso,luz,paso})`: segundos pisos, tanques, esperas, antenas y ropa detrás de una pared.
- `tendido(postes,alto,eje,{trafo,comba})`, `cable`, `zapatillas`: cables de luz.
- `toldo`, `saliente`, `aire`, `lamina`, `pasacalle`: lo que cuelga de los frentes.
- `puesto`, `chata`, `gruta`, `ventanaLuz`: piezas sueltas.
- `horizonteGL(x,y,z,k,'cielo_n'|'cielo_d')`: el horizonte. `k` 0 lo apaga; va en cada nivel.
- `luzAntena(x,y,z,u,niebla,k)`: la luz roja de la antena, siempre al mismo rumbo.
- `ruidos(dt,k)`: motos, cohetes y gallos lejanos. `k` 0 los calla.

## Lo que sigue
1. Pantalla más grande en celular: acostado y en ventanas chicas ya está; faltan el botón de pausa y los textos anteriores en táctil.
2. Guardar por tramo, sin pisar el avance.
3. Un guarda del nivel 1 que apure según el tramo.
4. Carteles de ayuda que se retiran solos.
5. Pasos que se oigan atrás. (El sonido ya se corta al cambiar de pestaña.)
6. Más tiempo para leer, con opción "lento".
7. Personajes que se acuerdan entre niveles.
8. Un celular que se contesta.
9. Una segunda vuelta distinta según el final.
10. Imagen para compartir el enlace. (La página ya no cuenta el final.)

Además: recuperar el juego si el navegador pierde el 3D. (Tab, Enter en los botones y volver al inicio desde la pausa ya están.)
