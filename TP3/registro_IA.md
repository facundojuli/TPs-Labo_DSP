# Registro de uso de IA — TP3 Beamforming y dirección de arribo

Herramienta: Claude (Claude Code, app de escritorio), modelo Claude Opus 5.5.


---


**1.**

```text
lee el TP3 para familiarizarte
```

**2.** (respuesta a pregunta de Claude: si el dataset LOCATA ya estaba descargado)

```text
No, hay que bajarlo
```

**3.** (comentario al rechazar la primera versión del plan)

```text
agregue notebooks a la carpeta para reutilizar código de la clase.
```

**4.**

```text
necesito ayuda con el código del sintetico. seguí con doa_por_bloques y el steering perturbado
```
**5.** (respuesta a la pregunta de Claude sobre pasar el TP al dato real de LOCATA)

```text
no lo pude extraer el zip porque no tengo suficiente espacio en disco. capaz mi compañero lo extraia en su computadora. si ves valor en cambiar ahora, intenta algun work-around. sino, sigamos con el sintetico y despues cuando este todo lo probamos
```
**6.**

```text
agregá dev.zip al gitignore y reapuntá la parte 4 a X R y P_FUENTES. 
```

**7.**

```text
sí, arranquemos con la parte 1
```

**8.**

```text
ayudame a elegir el arreglo en base a la cota de campo lejano y evitar aliasing
```


**9.**

```text
que implica que el microfono 10 tenga 6db mmenos de potencia?
```


**10.** (Otra conversación de Claude)

```text
necesito una intuicion de la matriz R en beamforming. se que es correlacion y que se usa como barriendo el angulo theta_0 pero no me queda claro, va a aumentar de valor cuando esté apuntado al angulo correcto?
```


**11.**

```text
me cierra pero me cuesta entender la matriz R. le pedi a otro claude que me una intuición y tambien falló. lo que entendí es que no depende del angulo theta_0, pero no termino de entender que informacion tiene R y como se obtiene. Ya se, X X^H, pero necesitaria verlo mejor. dame un ejemplo acotado y mas obvio de que muestra la matriz R.
```
**12.**

```text
QUe el pico de mas grande que la apertura de rayleigh implica que probablemente haya mas de una fuente fundida en le pico?
```
**13.**

```text
el gráfico detecta un pico en -76°, es una rtefacto de la medicion? o ruido
```

**14.**

```text
por que sumar I*epsilon (diagonal loading) hace que MVDR se parezca a DAS?
```

**15.**

```text
y para que lo hacemos?
```

**16.**

```text
esto lo entendi bien. sigamos
```

**17.**

```text
El grafico de MUSIC, aunque distingue los picos, no tiene la forma de pico angosto que estoy acostumbrado. es por que estamos cerca del limite de resolucion? 
```

**18.** (citando una tabla de la respuesta anterior)

```text
<!-- reply 1 -->
> Fuente	Estimada	Verdad	Error
> 1	14° ± 2°	17,6°	−3,1° (1,7 desvíos)
> 2	34° ± 3°	33,2°	+0,4° (0,1 desvío)

la fuente confiable dio afuera de la incerteza y la poco confiable casi exacta

```

**19.** (citando un fragmento de la respuesta anterior)

```text
<!-- reply 1 -->
> No responde "¿está centrada en la verdad?". Eso es la exactitud. Un estimador puede dar siempre casi el mismo número y que ese número esté corrido. Es como una balanza mal calibrada: repite el peso al gramo, pero siempre con 3 kg de más.

buena analogia.


sigamos
```

**20.** (citando un fragmento de la respuesta anterior)

```text
<!-- reply 1 -->
> Lo más lindo de esta tabla es que explica la escena real. Nuestros autovalores de señal están unos 16 y 10 dB sobre el piso. A 10 dB, MVDR necesita 18° para separar dos fuentes, y las nuestras están a 15,6°, así que no le alcanza. MUSIC necesita 5°, y le sobra. Lo que pasó en el dato real es lo que predice el sintético.

me gustó esto, como lo puedo dejar mas claro en el analisis?


crea el registro de ia
```
