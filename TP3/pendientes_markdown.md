# Pendientes del markdown del TP3 (archivo temporal: NO va en la entrega)

Revisión del 28/11. Se va tachando a medida que se corrige cada parte.

## Errores de contenido

- [x] **Partes 2, 3 y 5** (Partes 2 y 3 hechas): los máximos de −73° a −77° (y −26,5°) NO son lóbulos laterales. El patrón de una sola fuente en 28,6° tiene laterales de −12 a −14 dB; DAS está en −6,5 dB ahí. Es energía que llega de todas direcciones (reverberación, campo difuso).
- [x] **Parte 2:** el ancho a −3 dB del pico (35,1°) es mayor que el de una sola fuente en 28,6° (25,5°, calculado con el patrón). Es la firma de dos fuentes fundidas. Usarlo para "¿cuántas fuentes afirmarías con DAS?".
- [x] **Parte 3:** "hasta 0,8 dB para MVDR con carga" con d +2 % está mal: ese 0,8 dB es de "ganancias corregidas". Con d +2 % todo cambia entre 0,0 y 0,1 dB. Explicación: escalar d un 2 % equivale a correr el apuntado 0,3° (en 14,9°) y 0,7° (en 30,9°), nada al lado de lóbulos de ~25°.
- [x] **Parte 3:** falta lo central del loading. Autovalores = 38 y 9 veces el piso; ε = 10 veces el piso, o sea más grande que la segunda fuente. Por eso MVDR con carga ≈ DAS. La regla +10 dB supone fuentes muy por encima del piso; en esta sala no lo están.
- [x] **Parte 3:** MVDR sin carga muestra una meseta entre ~18° y 33° que insinúa las dos fuentes (aunque dé un solo pico). Mencionarlo.
- [x] **Parte 4:** û NO es "la dirección de propagación": es el versor del centro del subarreglo a la fuente (dirección de llegada).
- [x] **Parte 1:** la validación dice que "los tres métodos" dieron [−30,125°, 10°, 45°]; en realidad DAS dio −30,125° (un paso de grilla) y MVDR y MUSIC −30° exacto.

## Lo que pide la consigna y falta

- [x] **Tabla 5.2:** faltan las columnas "qué supuso" y "dónde se notó ese supuesto en tus datos".
- [x] **Parte 1:** por qué 8 cm y no 4, 16 o 32 cm (campo lejano: 16 cm a 1,07 kHz → 2,6 m; 32 cm a 536 Hz → ~11 m; parlantes a 1,4–1,5 m; 4 cm cumple pero a 4,3 kHz hay menos energía de voz; con d = λ/2 todos los de 5 micrófonos tienen la misma apertura en λ).
- [x] **Parte 1:** estacionariedad ("¿la escena se puede suponer quieta?"): parlantes y arreglo fijos en toda la grabación; la voz no es estacionaria en potencia, pero la geometría (los steering) sí.
- [x] **Parte 1:** elección de la grabación 1 y no la 3 (GCC-PHAT: en la 3 el retardo medido tiene la magnitud correcta y el signo opuesto al de las posiciones). También sirve en "qué medirías distinto" (Parte 5).
- [x] **Parte 1:** aclarar la convención de apertura M·d (clases 14 y 16) contra el largo físico (M − 1)·d = 32 cm (usado para campo lejano).
- [x] **Parte 4:** "cómo la tratás al reportar" la ambigüedad del ULA, en esta geometría: parlantes delante del arreglo (contra la pared), elevación chica (arreglo a 1,3 m, parlantes a ~1,5 m), verdad calculada con la misma proyección.
- [x] **Parte 4:** el piso de autovalores no es plano (λ3 a λ5 abarcan 5,9 dB): reverberación, no ruido blanco. El caso por p = 2 es moderado (saltos 6,3 y 7,1 dB).
- [x] **Parte 4:** la reverberación ES multipath (reflexiones coherentes): puede explicar el sesgo de la fuente 1 (−3,1°) y la detección intermitente de la 2.
- [x] **Parte 5.3:** contestar "¿Te sorprende?". Y el matiz: a 0 dB, MVDR ≈ DAS en parte por la regla de ε (la carga de 10 dB pesa más que fuentes de 0 dB).

- [x] **Parte 3, suavizar:** "Sin la corrección, MVDR estaba anulando en parte a las propias fuentes" es una interpretación, no algo medido. Al ecualizar las ganancias, MUSIC empeora (pierde la fuente de 30,9° y aparece un pico espurio en −66,5°): el −6 dB del micrófono 10 puede no ser pura ganancia. Dejar solo lo medido: corregir la ganancia cambia hasta 4 dB la potencia de MVDR, más que cualquier desajuste geométrico.

## Figuras sin pie (todas)

- [x] Parte 1: diagonal + autovalores; validación sintética.
- [x] Parte 2: barrido DAS con patrón de una fuente.
- [x] Parte 3: con y sin carga; K/2 contra K; desajuste.
- [x] Parte 4: MUSIC con p ± 1; DOA por bloques.
- [x] Parte 5: los tres barridos; resolución contra separación y SNR.

## Forma

- [x] Sacar los títulos de párrafo en negrita, los `### Análisis —` y las negritas sueltas: un solo concepto en negrita por celda, prosa corrida.
- [x] Borrar los textos de ejemplo "*Tu análisis de la parte N, acá.*" (Partes 1 a 5). Partes 1 a 4 hechas.
- [ ] Firma: grupo, integrantes, extensiones.
- [x] Crear `registro_IA.md` (faltan las preguntas de Facundo y de otras conversaciones).
- [ ] Borrar este archivo antes de entregar.
