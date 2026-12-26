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

## Lo que el barrio recuerda
Lo que hacés queda en `MEM`, viaja de un nivel al otro y se guarda con cada tramo.

| Dato | Qué pasó | Dónde vuelve |
|---|---|---|
| `ma1` | N1: a Mamá le dijiste la verdad (`v`) o que ya habías salido (`m`). | Mensajes de Mamá en N1, N2 y N3. |
| `mi` | Le contestaste a Mica (N1 a N3). | N4: ella tiene el celular sin batería desde las ocho. "¿Y a quién le contestaste?" |
| `carg` | N2: el pibe te prestó el cargador, o no. | N3: te lo reclama igual, con otra frase. |
| `bolsa` | N2: devolviste la bolsa (`dev`), te la quedaste (`q`) o siguió viaje (`no`). | N3: la linterna va de regalo si la devolviste. N4 y N5: de qué deuda habla la señora. |
| `perd` | N3: le pediste perdón por la bolsa y te la perdonó. | N4: ya no te la cobra. |
| `gd` | N4: el guarda caminó adelante por un boleto. | N5: cuando abre el galpón. |

**El celular.** Los mensajes con dos respuestas se contestan sin frenar el juego, y no contestar también vale. En el nivel 4 la vibración se nota: adelanta el parpadeo. En el nivel 5 nada de lo que escribís sale: "NO ENVIADO".

**La segunda vuelta** (`GUARD.fin`). Si te quedaste en el andén (`B`), en el nivel 1 hay alguien en tu banco, con tu mochila, velas y flores. Se va cuando te acercás o lo alumbrás, y no lleva texto. Si subiste (`A`), quedan las flores en el banco vacío. Los mensajes de Mamá y el afiche de Rocco cambian en los dos casos.

## Cómo funciona lo que se sumó en la segunda tanda
- `tramo(nombre,datos)` guarda y `seguir(n)` retoma. Cada nivel tiene su `seguir(d)`.
- `say(texto,seg)` respeta un tiempo mínimo de lectura y hace fila. `ya(texto,seg)` es para lo urgente: no espera.
- `notify(quién,texto,[[respuesta,fn],[respuesta,fn]],noSale)` y `correo(seg,quién,texto)` para lo que contestan después.
- `pronto(texto,seg)` contesta a una tecla en el momento y después devuelve el texto que cortó. En las escenas que avanzan solas no hay fila: cada texto sale en su segundo.
- `ayuda(clave)`: un cartel de ayuda se muestra dos veces y se retira. Si perdés, vuelve una vez.
- `GVEL`: lo que camina el guarda del nivel 1 en cada tramo. Vos hacés 2,25.
- `out({pan,c})`: de dónde viene un sonido. `c` 1 es adelante y -1 atrás.
- `data-n` en la página: la ficha queda tapada hasta llegar a ese nivel.
- `compartir.png` es la imagen del enlace. Se ve cuando el juego está publicado en su dirección.

## Lo que sigue
La lista de diez mejoras está completa. Falta lo que pide gente jugando:
1. Probarlo en teléfonos de verdad, en Safari y en Firefox.
2. Escucharlo con auriculares: que los pasos de atrás se ubiquen y que los ruidos del barrio no los tapen.
3. Ver a cuántas personas alcanza el guarda del nivel 1 y ajustar `GVEL`.
4. Revisar la voz de los textos nuevos: respuestas del celular, memoria de los personajes y segunda vuelta.
