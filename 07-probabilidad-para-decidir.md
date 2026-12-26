---
titulo: "Probabilidad para decidir: tasas base, Bayes y valor esperado"
curso: "Modelos mentales: las grandes ideas para pensar y decidir mejor"
posicion: "Capítulo 07 de 19"
url: https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Probabilidad para decidir: tasas base, Bayes y valor esperado

*Maximiliano trae tres cafeterías que abrieron un segundo local y les fue de maravilla. Florencio pregunta cuántas lo intentaron. Con esa pregunta empieza este capítulo: las ideas de Fermat, Pascal y Bayes que sirven para decidir cuando nada es seguro, sin más fórmula que una cuadrícula de cien locales y una multiplicación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html.

Es martes por la tarde y El Cafeto está casi vacío. **Maximiliano Ríos**, el asesor del banco, abre una carpeta sobre el mostrador. Adentro hay tres recortes: tres cafeterías de otras ciudades que abrieron un segundo local y hoy tienen cuatro.

—Mírelas, Adela. A todas les fue de maravilla. Con la torre de enfrente, a usted le pasará igual.

**Adela Maldonado** mira los recortes. **Florencio**, su hermano, que había llegado con una calculadora, pregunta sin levantar la vista:

—¿Y cuántas lo intentaron y no salieron en la carpeta?

Maximiliano no sabe. Nadie sabe. Esa pregunta, «¿cuántas lo intentaron?», es el modelo más barato y más usado de este capítulo: antes de creerle a una historia, hay que contar. Charlie Munger defendía la probabilidad elemental de Fermat y Pascal como parte de las ideas básicas que toda persona que decide debería dominar. No hace falta álgebra: basta saber contar casos, partir de lo que suele pasar y multiplicar cada resultado por su probabilidad.

Aquí pasan por la prueba cinco modelos de la disciplina **Matemática y probabilidad**: la **tasa base** (*base rate*), el **pensamiento bayesiano** (*Bayesian thinking*), el **valor esperado** (*expected value*), la **regresión a la media** (*regression to the mean*) y el **sesgo de supervivencia** (*survivorship bias*). Cada uno se explica en su sección. Hay tres laboratorios, una práctica en la terminal y otra en el navegador. Todos los números de El Cafeto en este capítulo son un **modelo inventado para practicar**.

## Fermat y Pascal: contar los casos y pensar en árboles de decisión

> **Imagínalo así.** Dos amigos juegan al mejor de cinco partidas por un pozo y los interrumpen a mitad de camino. Nadie sabe quién habría ganado. Lo justo no es repartir según quién va ganando, sino según **todas las maneras en que el juego pudo seguir**.

En 1654, el caballero de Méré, un jugador francés, le planteó a Blaise Pascal un problema que ya llevaba siglos dando vueltas: cómo repartir el pozo de un juego interrumpido. Pascal se lo escribió a Pierre de Fermat y la correspondencia de ese año suele tomarse como el comienzo de la teoría de la probabilidad. Lo que importa aquí es la idea: **no mires el pasado del juego; cuenta los futuros posibles**.

Un caso. Dos jugadores, A y B, apuestan 16 monedas cada uno y gana quien llegue primero a 3 puntos. El juego se interrumpe cuando A lleva 2 y B lleva 1. A necesita un punto más y B necesita dos. Solo pueden faltar, como máximo, dos rondas. Si cada ronda es 50 y 50, la figura «El problema de los puntos» cuenta los caminos.

*Diagrama: **El problema de los puntos.** A necesita un punto más y B necesita dos. Con rondas de 50 y 50, A gana en la próxima ronda (probabilidad ½), o la pierde y gana la siguiente (¼). B gana solo si gana las dos (¼). A se lleva ¾ del pozo, no la mitad. Para leerla, sigue cada camino de izquierda a derecha y multiplica las probabilidades de las ramas.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-1))

Dos cosas se quedan de aquí. La primera: un **árbol de decisión** (*decision tree*) es un dibujo de caminos, con una probabilidad en cada rama; se multiplica a lo largo del camino y se suma entre caminos que llevan al mismo resultado. La segunda: el reparto justo es el **valor esperado** de cada jugador (se verá en breve): lo que cada uno recibiría en promedio si el juego se repitiera muchas veces desde ese punto.

**Ficha del modelo**

**Valor esperado** (*expected value*) · Matemática y probabilidad

- **La idea:** el promedio ponderado de los resultados posibles: cada monto por su probabilidad, sumados.
- **De dónde viene:** la correspondencia de Pascal y Fermat (1654) y el tratado de Christiaan Huygens (1657).
- **Cuándo sirve:** para comparar apuestas, inversiones, pruebas y seguros que se repiten o que son pequeñas frente a tu caja.
- **Cuándo engaña:** cuando el peor resultado te saca del juego; el promedio de muchos intentos no es lo que te pasa a ti una sola vez.
- **Se combina con:** tasa base, riesgo de ruina, margen de seguridad, costo de oportunidad.
- **En El Cafeto:** el segundo local puede dejar +US$150.000, +US$10.000 o −US$90.000; el promedio es un número, pero Adela vive uno de los tres.

## La mirada desde afuera: ¿qué les pasó a otros en la misma situación?

Cuando uno decide sobre su propio caso, mira desde adentro: los planos, la torre, el entusiasmo del equipo, el café de Jacinto. Todo eso es información real, pero deja afuera una pregunta que vale más: **de todos los que estuvieron en una situación como esta, ¿a cuántos les fue bien?**

Esa frecuencia es la **tasa base** (*base rate*): cuántos de cada cien casos de un grupo terminan de cierta manera. Daniel Kahneman y Amos Tversky mostraron en los años setenta que las personas tienden a ignorarla cuando hay una historia vívida de por medio. Kahneman y Dan Lovallo llamaron «visión desde afuera» (*outside view*) a la costumbre de empezar por el grupo y no por el caso, y «visión desde adentro» (*inside view*) a lo contrario. Los proyectos casi siempre salen más tarde y más caros de lo que dicen sus planes, y la visión desde afuera es la medicina.

Para Adela, la pregunta es qué le pasó a los segundos locales de cafeterías pequeñas. No existe un número exacto que ella pueda consultar en el barrio, así que para practicar usamos un **modelo inventado**: de cada 100 segundos locales de cafeterías pequeñas, **40 prosperan, 35 apenas cubren costos y 25 cierran antes de tres años**.

*Diagrama: **La tasa base del segundo local (modelo inventado).** Cien cuadros: 40 verdes, 35 azules, 25 rojos. Para leerla, cuenta los rojos: un cuarto de los segundos locales de este grupo ya cerró. Esa es la probabilidad de partida de Adela, antes de mirar su caso concreto.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-2))

**Ficha del modelo**

**Tasa base** (*base rate*) · Matemática y probabilidad

- **La idea:** la frecuencia con que algo ocurre en el grupo al que pertenece tu caso, antes de mirar sus detalles.
- **De dónde viene:** Kahneman y Tversky (olvido de la tasa base, años setenta); Kahneman y Lovallo, la «visión desde afuera» (1993).
- **Cuándo sirve:** al estimar plazos, costos, éxitos y fracasos de proyectos, negocios, contrataciones o tratamientos.
- **Cuándo engaña:** si el grupo de comparación (*comparison group*) es equivocado, o si tu caso tiene una diferencia real que el grupo no recoge.
- **Se combina con:** pensamiento bayesiano, regresión a la media, sesgo de supervivencia, estimación de Fermi.
- **En El Cafeto:** de cada 100 segundos locales de cafeterías pequeñas, 25 cierran antes de tres años; Adela parte de ahí, no de su entusiasmo.

¿Cómo es un dato público de verdad? La Oficina de Estadísticas Laborales de Estados Unidos (BLS, *Bureau of Labor Statistics*) publica, en las tablas de la *Business Employment Dynamics*, entre otras cifras, qué proporción de los establecimientos privados nuevos sigue abierta con el tiempo. De los que abrieron en 2016, **80 de cada 100 seguían abiertos al año, 69 a los dos años, 51 a los cinco y 34 a los diez** (marzo de 2026). Las cohortes que abrieron entre 2010 y 2015 llegaron a los diez años con cifras casi iguales, entre 34 y 35 de cada 100. Ten cuidado con lo que mide: cuenta *establecimientos* (un local, una planta, una sucursal) de todos los sectores de la economía de un país, no cafeterías ni empresas; que un establecimiento cierre no siempre significa que la empresa quebró. Pero deja una enseñanza: nuestra tasa base inventada es **más optimista** que la realidad de conjunto. Si Adela usara el dato público, partiría de unas probabilidades peores. La mirada desde afuera no siempre da buenas noticias.

Estas cifras salen de las tablas de supervivencia de la *Business Employment Dynamics* de la BLS; las comprobamos en la tabla 7 de esa serie, para el total del sector privado, pero no la enlazamos porque el servidor de esa oficina rechaza las consultas automáticas; en su sitio se encuentra buscando «BDM establishment age and survival». La fuente abierta que sí se puede consultar es la *Business Dynamics Statistics* del Censo de EE. UU. (en «Para saber más»).

### Práctica (en el navegador): La tasa base de lo que planeas

Elige algo que planees o hayas pensado hacer (abrir un negocio, un proyecto del trabajo, un cambio de ciudad, una mudanza de proveedor). Usa una fuente pública abierta, sin registro.

1. Escribe tu primera impresión: de cada 100 personas o proyectos como el tuyo, ¿a cuántos les va bien?
2. Busca una cifra pública de supervivencia o de éxito de casos parecidos: una oficina de estadística, un estudio publicado, un reporte de una cámara de comercio o un ente regulador. La *Business Dynamics Statistics* del Censo de EE. UU. (en «Para saber más») es un ejemplo de fuente abierta de este tipo.
3. Anota la cifra, el año, qué mide exactamente (establecimientos, empresas, proyectos) y en qué se diferencia tu caso.
4. Compara con tu primera impresión.

**Qué observar:** la distancia entre tu impresión y la cifra pública. Si la cifra es peor, no es una sentencia: es el punto de partida del que hay que moverse con pistas reales. Si no encuentras ninguna cifra, anota eso también: es información sobre cuánto conoces el terreno.

Con una tasa base ya tienes un punto de partida. Falta saber qué hacer cuando llegan pistas nuevas.

## Actualizar sin exagerar: Bayes con personas en vez de fórmulas

Thomas Bayes fue un pastor presbiteriano inglés que murió en 1761. Su amigo Richard Price publicó en 1763 un ensayo suyo sobre cómo ajustar una estimación cuando llegan datos nuevos. Hoy el método lleva su nombre. Se suele escribir con una fórmula; aquí se hace con **personas**: se imaginan cien locales y se cuenta.

Imagina que, en la primera semana, el local nuevo tiene una fila de clientes en la puerta. ¿Es una buena señal? Seguro. Pero ¿cuánto la mueve? Antes de contar, haz tu estimación y mira qué pasa. El laboratorio te da cinco pistas posibles, buenas y malas, y te deja cambiar la tasa base y qué tan común es cada pista entre los que prosperan y los que no.

> **Laboratorio interactivo: Cien locales**
>
> Elige una pista y, antes de ver nada, estima cuántos de cada 100 locales con esa pista prosperan. Después mira los 100 locales, cambia la tasa base y la fuerza de la pista, y compara con tu estimación. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. Los porcentajes son de ejemplo; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-lab-1

Lo que viste tiene un nombre, **pensamiento bayesiano** (*Bayesian thinking*): empezar con una creencia (la tasa base), mirar qué tan común es la pista entre los casos buenos y entre los malos, y **mover la creencia en proporción**. La figura «Bayes con personas» muestra la cuenta del caso de la fila en la puerta, con los números iniciales del laboratorio.

*Diagrama: **Bayes con personas.** De 100 locales, 40 prosperan y 60 no. La fila de la primera semana la tienen 28 de los 40 que prosperan y 21 de los 60 que no. Hay 49 locales con fila; de ellos, 28 prosperan. Para leerla, olvida las fórmulas: la respuesta es «los que tienen la pista y prosperan, entre todos los que tienen la pista».* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-4))

Tres lecciones salen de mover los controles.

1. **La pista se compara entre dos grupos.** Que casi todos los locales buenos hayan tenido fila no importa si casi todos los malos también la tuvieron. Importa cuánto **más** común es entre unos que entre otros.
2. **El punto de partida pesa.** Con una tasa base muy baja, hasta una pista buena deja la probabilidad baja. Con una muy alta, casi ninguna pista mala la tumba.
3. **Se actualiza sin exagerar.** Una pista débil mueve poco, una fuerte mueve más, y ninguna lleva de «probable» a «seguro» por sí sola.

El error opuesto a olvidar la tasa base es el de **ignorarla**: que una historia vívida («esta cafetería tuvo fila hasta la esquina») borre el hecho de que la mayoría de los segundos locales no la tiene. La prueba de «Pruébate» incluye el caso clásico de las pruebas médicas, que se resuelve igual: con personas.

**Ficha del modelo**

**Pensamiento bayesiano** (*Bayesian thinking*) · Matemática y probabilidad

- **La idea:** partir de lo que suele pasar y mover la estimación según qué tan común es la pista entre los casos buenos y los malos.
- **De dónde viene:** Thomas Bayes, ensayo publicado en 1763 por Richard Price tras su muerte.
- **Cuándo sirve:** al recibir evidencia nueva (una prueba, un indicio, una referencia) y tener que decidir cuánto creerla.
- **Cuándo engaña:** si las pistas no son independientes (contar dos veces lo mismo) o si el punto de partida es inventado.
- **Se combina con:** tasa base, calibración, premortem, falsabilidad.
- **En El Cafeto:** la fila en la puerta de la primera semana sube la estimación, pero menos de lo que Maximiliano quisiera.

## Valor esperado: cuánto se gana, cuánto se pierde y con qué frecuencia

Ya sabemos que cada segundo local cae en uno de tres grupos. Falta ponerle montos a cada grupo y compararlos. El árbol del segundo local, con resultados a cinco años, tiene tres ramas:

- **Prospera (40 %):** deja +US$150.000.
- **Apenas cubre costos (35 %):** deja +US$10.000.
- **Cierra antes de tres años (25 %):** deja −US$90.000: se pierde la inversión y se paga el contrato.

Antes de hacer la cuenta, hazla a ojo. El laboratorio te lo pide.

> **Laboratorio interactivo: El árbol del segundo local**
>
> Predice si, en promedio, el segundo local gana o pierde dinero. Luego cambia las probabilidades y los montos y mira cuándo el promedio cambia de signo, y qué tan grande es la pérdida del peor caso frente a los ahorros de El Cafeto. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. Los montos son resultados a cinco años, de ejemplo; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-lab-2

La cuenta es sencilla: **cada resultado por su probabilidad, y se suman**. Eso es el valor esperado: 0,40 × 150.000 + 0,35 × 10.000 + 0,25 × (−90.000) = 60.000 + 3.500 − 22.500 = **+US$41.000**. Si Adela pudiera abrir cien segundos locales con esta apuesta, en promedio dejaría 41.000 dólares por cada uno.

*Diagrama: **El árbol del segundo local (modelo inventado).** Tres ramas, con su probabilidad, su resultado a cinco años y lo que cada una aporta al promedio: +60.000, +3.500 y −22.500. El valor esperado, +US$41.000, es la suma de lo que aportan. Para leerla, nota que la rama más probable no es la que más pesa: pesa más la que combina probabilidad y tamaño.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-5))

Hay tres advertencias que cualquiera que use el valor esperado debe tener presentes.

**Primera: el promedio no es lo que te va a pasar.** Con el árbol de arriba, Adela no vive +41.000: vive +150.000, +10.000 o −90.000. El promedio sirve cuando puedes repetir la apuesta muchas veces o cuando cada resultado es pequeño frente a tu caja. Un local que, de salir mal, pierde más del doble de los ahorros de la dueña es otra cosa. De eso trata el [capítulo 9](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html), sobre el riesgo de ruina.

**Segunda: las probabilidades son estimaciones.** El 40-35-25 es una creencia, con un error. En el laboratorio viste cuánto se mueve el resultado cuando ese error es de unos pocos puntos. Un buen hábito es calcular **cuánto tendría que fallar** la estimación para que la decisión cambie.

**Tercera: los montos cuentan solo lo que pones en el árbol.** El árbol de arriba no incluye el costo de oportunidad ([capítulo 15](https://aaramirez.github.io/modelos-mentales/15-ideas-de-economia.html)), el cansancio de dos locales ni el valor de aprender. Un árbol es un modelo, y [como todos, tiene su mapa y su territorio](https://aaramirez.github.io/modelos-mentales/01-que-es-un-modelo-mental.html).

**Dónde vive esto hoy:** el cálculo se hace en una hoja de cálculo, y cuando los resultados no son tres ramas sino cientos de supuestos con rangos, se usa la **simulación de Montecarlo** (*Monte Carlo simulation*): repetir el cálculo miles de veces con valores al azar y mirar la distribución de resultados. La siguiente práctica lo hace en veinte líneas de Python.

### Práctica (en la terminal): Montecarlo del segundo local

Vas a repetir la apuesta del segundo local 100.000 veces en tu computadora y ver el promedio y la frecuencia de las pérdidas. Necesitas Python 3 instalado; no hace falta instalar nada más, solo la biblioteca estándar.

1. Guarda este programa como `local.py`:

```
import random

random.seed(1)
N = 100000
total = 0
perdidas = 0
for _ in range(N):
    r = random.random()
    if r < 0.40:
        x = 150000
    elif r < 0.75:
        x = 10000
    else:
        x = -90000
    total += x
    if x < 0:
        perdidas += 1
print("promedio:", round(total / N))
print("veces que pierde:", round(100 * perdidas / N), "%")
```

2. Ejecútalo:

```
# Windows
python local.py

# macOS y Linux
python3 local.py
```

3. Cambia el 0.40 y el 0.75 por otras probabilidades (el 0.75 es la suma de las dos primeras) y vuelve a ejecutarlo.

**Qué observar:** el promedio queda cerca de 41.000 y las pérdidas, cerca de 25 %: la simulación confirma la cuenta a mano. Observa también que ninguna de las 100.000 repeticiones termina en 41.000: el promedio es un número que casi nunca ocurre.

## Regresión a la media: por qué lo extraordinario suele venir seguido de lo normal

Un local tiene 60 cajeros. Cada mes se mide a cada uno con una nota. Al cerrar el primer mes se felicita a los 8 mejores y se llama la atención a los 8 peores. Nadie cambia de método, y al mes siguiente se vuelve a medir. ¿Qué crees que les pasa a esos 8 mejores? ¿Y a los 8 peores?

> **Laboratorio interactivo: El mejor del mes**
>
> Predice qué hacen los 8 mejores del primer mes al mes siguiente. Después mueve cuánto de la nota es suerte, agrega un efecto real y repite el mes las veces que quieras. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. Las ventas son simuladas; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-lab-3

Casi todo lo que medimos mezcla algo que **se queda** (la habilidad, el barrio, el oficio) con algo que **va y viene** (el clima, el humor, la suerte del día). Cuando elegimos lo más alto o lo más bajo de un grupo, elegimos también a quienes tuvieron la mejor o la peor suerte, y la segunda vez que se miden, la suerte no se repite igual. Eso es la **regresión a la media**. Francis Galton la describió en 1886 al comparar la estatura de padres e hijos: los hijos de padres muy altos tendían a ser algo más bajos que ellos y los de padres muy bajos, algo más altos, más cerca del promedio. No era que la población se estuviera achatando; era que, al elegir un extremo, parte de lo extremo era azar de la combinación y no se hereda.

Kahneman cuenta, en *Pensar rápido, pensar despacio*, un caso con instructores de vuelo de la fuerza aérea israelí, a quienes les explicaba que el elogio funciona mejor que el castigo. Uno de ellos objetó: cuando elogiaba a un cadete por una maniobra limpia, la siguiente solía salir peor; cuando le gritaba por una mala, la siguiente solía salir mejor. Para Kahneman, era regresión: el cadete que salió muy bien probablemente tuvo suerte esa vez, y el que salió muy mal, mala suerte. El instructor había aprendido, por pura estadística, que **castigar funciona y elogiar estorba**. No era así.

La trampa se arma sola porque actuamos justo cuando algo está en su peor momento (el peor mes, la peor semana, la peor nota), que es cuando más probable es que el siguiente sea mejor sin ayuda. La cura es un **grupo de comparación** o de control (*control group*): casos igual de extremos a los que no se les hizo nada. La versión argumentativa de esta confusión, la falacia de la regresión, está en [Falacias, capítulo 12](https://aaramirez.github.io/falacias/12-falsas-causas.html).

**Ficha del modelo**

**Regresión a la media** (*regression to the mean*) · Matemática y probabilidad

- **La idea:** cuando algo salió extremo por mezcla de habilidad y suerte, lo siguiente suele salir más normal sin que nadie haga nada.
- **De dónde viene:** Francis Galton, al medir estaturas de padres e hijos (1886).
- **Cuándo sirve:** para no atribuirle a un premio, un regaño o una reforma lo que fue el regreso a lo normal.
- **Cuándo engaña:** donde casi no hay azar (la nota repetida de una prueba muy estable) o con cambios reales, como una tendencia de fondo.
- **Se combina con:** tasa base, suerte y habilidad, falsas causas, grupo de comparación.
- **En El Cafeto:** el mes récord de la inauguración de la torre fue seguido de un mes más flojo, aunque nadie cambió nada.

## Muestras pequeñas y los que no están en la foto: supervivencia y selección

La regresión explica por qué un extremo no se repite. Esta sección trata dos maneras de mirar un conjunto equivocado.

**Muestras pequeñas.** Con pocos casos, el azar manda. Si Adela pregunta a doce clientes si volverían a una segunda barra y nueve dicen que sí, «75 %» suena a dato, pero un grupo de doce puede dar muy distinto con otros doce. Tversky y Kahneman llamaron a esto la «creencia en la ley de los números pequeños» (*law of small numbers*, 1971): esperamos que una muestra chica se parezca a la población como una grande. En [Analítica de negocio](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) se ve cuántos casos hacen falta.

**Los que no están en la foto.** En la Segunda Guerra Mundial, el Statistical Research Group de la Universidad de Columbia, del que era parte el estadístico Abraham Wald, estudió los impactos en los aviones que volvían de misión para decidir dónde reforzar el blindaje. El razonamiento de Wald fue contraintuitivo: los aviones que se estudiaban eran los que **habían vuelto**. Los impactos en las zonas donde los que volvían tenían pocos agujeros probablemente eran los que tumbaban al avión. Así que había que reforzar donde la foto mostraba menos impactos. La famosa imagen del avión con puntos rojos es una ilustración posterior, no el dato original; lo que importa es la lógica.

*Diagrama: **Los aviones que volvieron (ilustración inventada).** Puntos rojos donde los aviones que volvieron tienen impactos; círculos punteados donde casi no hay. Para leerla, pregunta dónde están los impactos de los que **no** volvieron.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-6))

La misma lógica aparece en lugares conocidos: la carpeta de Maximiliano (solo salen las que sobrevivieron), los libros de «hábitos de las empresas exitosas» (que estudian a las que triunfaron y no a las que hicieron lo mismo y fracasaron), las encuestas de satisfacción que solo contestan los clientes que se quedaron, el consejo de quien «dejó todo y le fue bien». Preguntar «¿cuántas lo intentaron?» es el antídoto. Si las que triunfaron y las que fracasaron hicieron lo mismo, eso no explica el éxito. El capítulo 18 vuelve sobre esto con los casos de Buffett y Munger.

**Ficha del modelo**

**Sesgo de supervivencia** (*survivorship bias*) · Matemática y probabilidad

- **La idea:** si solo ves a los que sobrevivieron, te pierdes lo que pasó con quienes no llegaron.
- **De dónde viene:** Abraham Wald y el Statistical Research Group de la Universidad de Columbia, en la Segunda Guerra Mundial (1943).
- **Cuándo sirve:** al mirar casos de éxito, bases de datos que ya excluyeron a los que se fueron o encuestas a quienes respondieron.
- **Cuándo engaña:** si se usa para descartar todo caso de éxito: a veces los sobrevivientes sí enseñan algo.
- **Se combina con:** tasa base, falsabilidad, premortem, muestras pequeñas.
- **En El Cafeto:** las tres cafeterías de la carpeta de Maximiliano son las que sobrevivieron para salir en el recorte.

## Dónde seguir: la teoría está en los cursos de Probabilidad y de Estadística bayesiana

Aquí vimos la forma de pensar y la cuenta más corta. Para la teoría, hay cursos de la biblioteca: [Probabilidad condicional](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html) y [Esperanza y momentos](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) en el de Probabilidad, y [de la verosimilitud a la posterior](https://aaramirez.github.io/mate-estadistica-bayesiana/01-de-la-verosimilitud-a-la-posterior.html) en Estadística bayesiana. Los errores de razonamiento con números están en [Falacias, capítulo 14](https://aaramirez.github.io/falacias/14-numeros-y-probabilidad.html).

El método completo, en seis preguntas, que usarás cada vez que decidas con incertidumbre:

*Diagrama: **Probabilidad para decidir, paso a paso.** Elige la clase de casos, busca la tasa base, mira la pista nueva y cuán común es entre buenos y malos, mueve tu estimación, pesa cada resultado por su probabilidad y pregunta si aguantas el peor caso. Para leerla, baja por los pasos y detente donde no tengas el dato: ahí está lo que falta averiguar.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/07-probabilidad-para-decidir.html#07-diagrama-3))

Tecnología: casi todo esto vive hoy en **hojas de cálculo** (el árbol, las probabilidades, la simulación de Montecarlo con una función de números al azar), en los **sistemas de punto de venta** (*point of sale*, que guardan cada ticket y permiten calcular tasas base propias: cuántos clientes nuevos vuelven, cuántos días vendes por debajo de cierta cifra) y en **tableros de indicadores** (*dashboards*) que muestran la frecuencia y no solo el promedio.

> **Un caso para pensar.** **Las cafeterías de la carpeta.** Un asesor de crédito muestra tres cafeterías de otras ciudades que abrieron segundo local y les fue muy bien. La dueña pregunta cuántas lo intentaron y no están en la carpeta. El asesor no lo sabe: la carpeta la armó él con los casos que conocía. Es un caso inventado, pero casi todas las historias de éxito que nos llegan se parecen a él.
>
> Para discutir: ¿qué dato necesitarías para saber si la carpeta dice algo sobre las probabilidades de la dueña? ¿Cómo estimarías el grupo completo? ¿En qué cambiaría tu decisión si de cada diez que lo intentaron, tres están en la carpeta?

### Pruébate

- **Una enfermedad afecta al 1 % de las personas. Una prueba detecta al 90 % de los enfermos, pero da positivo en el 9 % de los sanos. Si a alguien le sale positivo, ¿qué tan probable es que esté enfermo? Hazlo con 1.000 personas.**
  Respuesta: De 1.000, enferman 10 y 9 dan positivo; de los 990 sanos, unos 89 dan positivo. Hay unos 98 positivos y solo 9 enfermos: cerca de 9 %, no 90 %. La tasa base pesa.
- **Una rifa vende 1.000 boletos a US$5 y el premio es de US$3.000. ¿Cuánto espera ganar o perder, en promedio, quien compra un boleto?**
  Respuesta: Valor esperado del boleto: 3.000 ÷ 1.000 = US$3. Paga 5 y espera 3: pierde US$2 en promedio, aunque alguien gane.
- **«Después de la peor semana de ventas pusimos un cartel nuevo y la semana siguiente mejoró.» ¿Qué falta para creer que el cartel sirvió?**
  Respuesta: Un grupo de comparación: semanas igual de malas sin cartel. Tras una semana extrema es probable que la siguiente sea mejor sola (regresión a la media).
- **«Todos los restaurantes que llevan treinta años abiertos tienen un menú corto; un menú corto garantiza que dure.» ¿Qué mira esta frase y qué no?**
  Respuesta: Solo mira a los que sobrevivieron. Faltan los restaurantes de menú corto que cerraron: sin ellos no se sabe si el menú corto ayuda o es solo común.
- **Una apuesta paga +US$100 con 50 % y −US$120 con 50 %. ¿Conviene aceptarla muchas veces? ¿Y una sola vez?**
  Respuesta: Valor esperado: 50 − 60 = −US$10 por jugada: repetida pierde. Una sola vez también es mala en promedio, pero si el monto es insignificante frente a tu caja, el costo de equivocarse es pequeño; el promedio solo no decide.
- **Un detector de mentiras da positivo con casi todo el que miente, pero también con el 5 % de los honestos. En una empresa de 1.000 personas, solo 1 miente. Un empleado «da positivo»: ¿lo creerías?**
  Respuesta: No sin más: de los 999 honestos, unos 50 dan positivo, y el único mentiroso también. De 51 positivos, solo 1 miente: cerca del 2 %.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se escribe el teorema de Bayes con una fórmula y cómo se relaciona con contar personas en una cuadrícula?
   Pista: busca «teorema de Bayes ejemplo con frecuencias naturales» (el término es de Gerd Gigerenzer).
2. ¿Qué es la paradoja de San Petersburgo y por qué Daniel Bernoulli propuso la utilidad esperada?
   Pista: busca «St. Petersburg paradox Bernoulli 1738».
3. ¿Qué es un intervalo de confianza y cómo cambia con el tamaño de la muestra?
   Pista: busca «intervalo de confianza explicación sin fórmulas».
4. ¿Qué es el pronóstico por clase de referencia (*reference class forecasting*) y quién lo ha impulsado en proyectos grandes?
   Pista: busca «reference class forecasting Flyvbjerg».
5. ¿En qué se diferencia la probabilidad como frecuencia de la probabilidad como grado de creencia?
   Pista: busca «frequentist vs Bayesian probability».

### Para saber más

- [Census Bureau, Business Dynamics Statistics](https://www.census.gov/programs-surveys/bds.html) · datos abiertos de EE. UU. sobre nacimiento y cierre de establecimientos y empresas; fuente para buscar cifras de supervivencia como las del capítulo
- [Problem of points, Wikipedia](https://en.wikipedia.org/wiki/Problem_of_points) · el problema de Pascal y Fermat y sus soluciones
- [Thomas Bayes, Wikipedia](https://en.wikipedia.org/wiki/Thomas_Bayes) · el ensayo de 1763 y su historia
- [Base rate fallacy, Wikipedia](https://en.wikipedia.org/wiki/Base_rate_fallacy) · ejemplos de olvido de la tasa base
- [Reference class forecasting, Wikipedia](https://en.wikipedia.org/wiki/Reference_class_forecasting) · la visión desde afuera aplicada a proyectos
- [Galton (1886), Regression towards mediocrity in hereditary stature](http://galton.org/essays/1880-1889/galton-1886-jaigi-regression-stature.pdf) · el artículo original
- [Regression toward the mean, Wikipedia](https://en.wikipedia.org/wiki/Regression_toward_the_mean) · ejemplos y cuentas
- [Survivorship bias, Wikipedia](https://en.wikipedia.org/wiki/Survivorship_bias) · Wald y los aviones, con sus reservas
- [Expected value, Wikipedia](https://en.wikipedia.org/wiki/Expected_value) · la definición y su historia

## Lo que te llevas

**Empieza por lo que suele pasar, ajusta con la evidencia y pesa cada resultado.**
