---
titulo: "Magnitudes e interés compuesto: lo que la intuición calcula mal"
curso: "Modelos mentales: las grandes ideas para pensar y decidir mejor"
posicion: "Capítulo 06 de 19"
url: https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Magnitudes e interés compuesto: lo que la intuición calcula mal

*Adela quiere saber si una torre de 1.400 empleados le dará clientes suficientes y no tiene un solo dato de ventas. Pero sí sabe cuántos habitantes tiene el barrio, a cuántos les gusta el café y cuántas veces por semana lo piden. Con eso se puede calcular. Este capítulo trata de estimar, de lo que crece multiplicando y de lo poco que explica casi todo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html.

—¿Cuántos clientes nos puede dar la torre? —pregunta **Adela**.

—No hay forma de saberlo hasta que abra —responde **Florencio**, el contador.

—Hay forma de acercarse —dice ella—. El barrio tiene unos 9.000 habitantes y la torre, 1.400 empleados. ¿Cuántos toman café afuera? ¿Cuántas veces por semana? ¿Cuántos de esos nos tocarían a nosotros?

Florencio suspira. Adela acaba de reinventar, sin saberlo, un método con nombre propio. No le dará la cifra exacta, pero sí algo más valioso: el **orden de magnitud**, es decir, si hablamos de decenas, de cientos o de miles de clientes al día, y de qué supuestos depende la respuesta.

Esta es la primera de las ideas de pensar con números; la probabilidad, los pronósticos y el riesgo vienen después (capítulos 7, 8 y 9). Aquí basta multiplicar, dividir y sumar. Los números de los ejemplos del café son **supuestos del curso**.

## Estimar sin datos exactos: los problemas de Fermi

> **Imagínalo así.** Un cartógrafo sin satélite no mide cada metro de la costa: cuenta pasos, toma tres puntos y dibuja. El mapa tiene errores, pero es suficiente para saber si hay una isla o un continente. Estimar es dibujar la costa con pocas medidas y saber qué tan grande puede ser el error.

Un **problema de Fermi** (*Fermi problem*) es una pregunta sobre una cantidad que no conoces, que se responde descomponiéndola en partes que sí puedes estimar y multiplicándolas. Lleva el nombre del físico **Enrico Fermi**. Se cuenta que, durante la primera prueba de la bomba atómica, en 1945, soltó trocitos de papel y midió cuánto los desplazó la onda de la explosión para estimar su potencia: obtuvo unos 10 kilotones, y el valor aceptado es de unos 21. Se equivocó por un factor de dos, y para esa pregunta es una respuesta muy buena.

La **estimación de Fermi** (*Fermi estimation*) se hace en cinco pasos, que se ven en la primera figura:

1. **Plantea la pregunta** con una unidad: «¿cuántos cafés se compran al día?».
2. **Descompón** en factores que puedas estimar: personas × proporción que compra × veces por semana.
3. **Pon un supuesto a cada factor**, y mejor un rango («entre 20 y 40 %»).
4. **Multiplica** y mira el resultado.
5. **Revisa cuáles supuestos pesan más**: son los que vale la pena averiguar de verdad.

*Diagrama: **Estimar con lo que se sabe.** Cinco pasos en columna: plantear la pregunta, descomponerla en factores, poner un supuesto o un rango a cada uno, multiplicar y revisar cuál supuesto pesa más. Del último paso sale una flecha de vuelta al tercero: se afina solo el factor que más mueve el resultado. Para leerla, sigue las flechas y detente donde sientas que estás inventando un número: ahí va un rango, no un valor.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-1))

**Ficha del modelo**

**Estimación de Fermi** (*Fermi estimation*) · Matemática y probabilidad

- **La idea:** estimar una cantidad desconocida descomponiéndola en factores que sí puedes razonar, y multiplicarlos, buscando el orden de magnitud.
- **De dónde viene:** el físico Enrico Fermi y la costumbre de enseñar física con problemas de «servilleta» (*back-of-the-envelope*).
- **Cuándo sirve:** antes de tener datos: para saber si una idea tiene sentido, o si una cifra que te dan es absurda.
- **Cuándo engaña:** cuando los errores de los factores no se compensan (todos empujan hacia el mismo lado) o se confunde el resultado con un dato.
- **Se combina con:** tasa base, valor esperado, margen de seguridad, calibración.
- **En El Cafeto:** estimar cuántos cafés al día se compran entre el barrio Las Palmeras y la torre.

Antes de leer cómo funciona, prueba tú el cálculo del barrio y de la torre. Los valores iniciales son supuestos razonables, pero tuyos para moverlos.

> **Laboratorio interactivo: Estimador de Fermi**
>
> Mueve siete supuestos y mira cuántos cafés se compran al día entre el barrio y la torre; después mira cuál supuesto mueve más el resultado. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar: el barrio Las Palmeras tiene unos 9.000 habitantes y la torre, 1.400 empleados (datos del ejemplo del curso). Los demás valores son supuestos tuyos, con un punto de partida razonable. Nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-lab-1

Dos cosas del laboratorio valen para cualquier estimación. **Los errores se compensan solo a medias:** si estimas siete factores y cada uno puede estar un 30 % arriba o abajo, el producto puede errar por mucho más, porque los errores se multiplican. Y **no todos los factores pesan igual:** averiguar mejor el que más pesa es lo que más acerca la estimación a la realidad.

Una estimación con rangos honestos no es una apuesta: es una forma de saber **qué tanto sabes**. Si el rango que sale es de 600 a 3.000 cafés, la torre puede o no justificar un segundo local, y la decisión es averiguar más. Si el rango va de 1.500 a 2.000, ya puedes decidir.

## ¿Mucho comparado con qué?: tasas, denominadores y órdenes de magnitud

Un número solo casi nunca dice nada. «Hubo 12 quejas esta semana» suena grave o trivial según cuántos clientes hubo. Siempre hay que preguntar **«¿de cuántos?»**: el **denominador** (*denominator*), el total contra el que se compara. Doce quejas entre 100 clientes son un 12 %; entre 6.000, un 0,2 %.

Tres trampas del denominador:

- **Absoluto frente a relativo.** «Se duplicaron los robos» puede ser de uno a dos. «Subió 50 %» puede ser de 2 a 3 o de 2.000 a 3.000. Pregunta siempre la base.
- **Puntos porcentuales y por ciento.** Si las ventas pasan de crecer 10 % a crecer 12 %, subió **2 pp** (puntos porcentuales), que es un 20 % más rápido.
- **Tasa y plazo.** «Una de cada tres cafeterías cierra» no dice si es en un año o en diez. Una tasa sin periodo no se puede comparar.

El **orden de magnitud** (*order of magnitude*) es el número de ceros: ¿decenas, cientos, miles, millones? Se entrena comparando. Para sentir la diferencia: un millón de segundos son unos 11 días y medio; mil millones de segundos son unos 32 años. Un número parece «casi lo mismo» que otro y está mil veces más lejos.

Ejemplo en El Cafeto: el segundo local cuesta US$85.000 y el margen mensual del local actual es de unos US$5.200. La división dice que haría falta algo más de **16 meses de todo el margen del actual** para pagarlo. No es un cálculo exacto (el margen sube y baja), pero es suficiente para saber si estamos hablando de «unos meses» o de «unos años».

## Interés compuesto: por qué el tiempo pesa más que la prisa, y la regla del 72

El **interés compuesto** (*compound interest*) es el rendimiento sobre el rendimiento: lo que ganas se suma a lo que tienes y desde entonces también gana. El **interés simple** (*simple interest*) es el que se calcula siempre sobre el mismo punto de partida. La diferencia parece pequeña en un año y enorme en treinta.

Prueba tu intuición antes de leer los números.

> **Laboratorio interactivo: La bola de nieve**
>
> Primero adivina cuánto crece una cantidad con interés compuesto. Después cambia la tasa, los años, los aportes, el momento de empezar y las pausas, y compara el crecimiento lineal con el compuesto. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar: sin impuestos, sin comisiones, con una tasa fija todos los años. No es una proyección de nada real. Nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-lab-2

La explicación de lo que viste es corta. Con 8 % anual, el primer año ganas 8 % de tu capital. El segundo, 8 % de un capital que ya incluye el primer año. Cada año la base es mayor, así que la ganancia en dinero crece cada año: **el crecimiento compuesto es una curva que se dobla hacia arriba**, mientras que el simple es una línea recta.

*Diagrama: **Recta contra curva.** US$1.000 al 8 % anual durante 30 años. La línea recta es el interés simple: suma US$80 cada año y llega a US$3.400. La curva es el interés compuesto: el segundo año gana más que el primero, y así hasta llegar a unos US$10.063. Para leerla, mira la diferencia entre las dos líneas en el año 10 y en el año 30: crece cada vez más rápido.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-2))

Dos consecuencias prácticas. **El tiempo pesa más que la prisa**: empezar diez años antes, con la mitad del dinero, puede dar más que empezar tarde con el doble. En el laboratorio, mueve «empiezas tarde» y míralo. Y **la tasa pesa más de lo que parece**: de 6 % a 8 % cambia la tasa un tercio, y a treinta años cambia el resultado mucho más.

### La regla del 72

La **regla del 72** (*rule of 72*) da el tiempo en que algo se duplica con interés compuesto: **divide 72 entre la tasa anual (en %)**. A 8 %, se duplica en unos 9 años; a 12 %, en 6; a 3 %, en 24. Aparece en la *Summa de arithmetica* de Luca Pacioli (Venecia, 1494) sin explicación, así que probablemente es más antigua. Funciona bien con tasas de 5 a 12 % y pierde precisión con tasas muy altas.

*Diagrama: **Cuánto tarda en duplicarse.** Barras para seis tasas anuales: 2, 4, 6, 8, 12 y 18 %, con los años que da la regla del 72 (36, 18, 12, 9, 6 y 4) y el tiempo exacto (35,0; 17,7; 11,9; 9,0; 6,1 y 4,2). Las dos casi coinciden. Para leerla, compara la barra clara con la oscura: son casi iguales con tasas moderadas.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-3))

Aplicada a El Cafeto: si las ventas siguieran creciendo un 12 % por año, como entre 2022 y 2025, **duplicarían en 6 años**. La proyección es una cuenta, no una promesa: nadie sabe si el barrio seguirá creciendo igual. Es, de hecho, la opinión de Florencio que vimos en el [capítulo 1](https://aaramirez.github.io/modelos-mentales/01-que-es-un-modelo-mental.html): una tendencia que se supone que seguirá.

**Ficha del modelo**

**Interés compuesto** (*compound interest*) · Matemática y probabilidad

- **La idea:** lo que se gana se reinvierte y también gana; el crecimiento acelera con el tiempo y la regla del 72 estima cuándo se duplica.
- **De dónde viene:** la aritmética mercantil medieval (Pacioli, 1494, consigna la regla); las matemáticas financieras.
- **Cuándo sirve:** para ahorros, deudas, ventas, usuarios, cualquier cosa que crece sobre lo ya crecido.
- **Cuándo engaña:** cuando se proyecta una tasa pasada como si fuera permanente, o se ignoran las interrupciones, los impuestos y los costos.
- **Se combina con:** regla del 72, riesgo de ruina, margen de seguridad.
- **En El Cafeto:** con un 12 % anual, las ventas duplicarían en seis años, si el barrio lo permite.

## Lo que también se acumula: deudas, conocimiento, hábitos y reputación

El interés compuesto no es solo cosa del dinero. Todo lo que crece sobre lo que ya creció funciona igual, para bien y para mal.

- **Deudas.** Un saldo de US$1.000 en una tarjeta que cobra 36 % anual, sin pagar, es US$1.360 al año, US$1.850 al segundo y unos US$2.515 al tercero. Aquí la regla del 72 da dos años de duplicación y el cálculo exacto da algo más de dos años y tres meses: con tasas altas, la regla se queda corta. Por eso las deudas caras son las primeras que se pagan.
- **Conocimiento.** Lo que aprendes hoy te facilita aprender lo de mañana: cada idea tiene más donde engancharse. Este curso se apoya en eso: el enrejado de Munger crece porque cada modelo ayuda a recordar el siguiente.
- **Hábitos.** Mejorar un 1 % por día no existe en la vida real, pero el cálculo (1,01 elevado a 365 da casi 38) muestra que las pequeñas mejoras repetidas se acumulan, y los descuidos también (0,99 elevado a 365 da menos de 0,03).
- **Reputación.** Cada entrega puntual suma una pequeña confianza, que facilita la siguiente venta. Se construye lento y se rompe de golpe, y eso nos lleva a la sección de multiplicar por cero.

Dos precauciones. **Lo compuesto no es siempre bueno**: las deudas, el rencor, el desorden y los costos también se acumulan. Y **todo crecimiento compuesto termina chocando con un límite** (el mercado se llena, el cuerpo se cansa): la curva que sube sin freno es un modelo de los primeros años, no de todos.

## Pareto y las leyes de potencia: cuando el promedio engaña

En un grupo de diez clientes, nueve pagan US$5 y uno hace un pedido por encargo de US$455. El promedio es de **US$50**. No describe a ninguno: nueve pagan diez veces menos y uno, nueve veces más. Cuando unos pocos casos pesan muchísimo, el promedio engaña, y es mejor mirar la **mediana** (*median*, el valor del medio, aquí US$5) o la lista completa.

El economista italiano **Vilfredo Pareto** observó, a fines del siglo XIX y principios del XX, que la mayor parte de la tierra de Italia estaba en pocas manos: cerca del 80 % pertenecía a cerca del 20 % de la población. Décadas después, **Joseph Juran** aplicó la idea a los defectos industriales: pocas causas producen casi todos los problemas. El **principio de Pareto** (*Pareto principle*) o regla 80/20 dice que **una minoría de causas explica la mayoría de los efectos**. El 80/20 es una aproximación: puede ser 90/10 o 70/30.

Detrás hay una familia de distribuciones llamadas **leyes de potencia** (*power laws*), donde un puñado de casos enormes convive con una **cola larga** (*long tail*), muchísimos casos pequeños que se alargan hacia un lado de la gráfica: las ventas de libros, los seguidores de las cuentas, el tamaño de las ciudades, los ingresos de los clientes. En esos mundos el promedio es poco informativo y el caso extremo manda.

*Diagrama: **Las ventas de un menú inventado.** Diez productos de un menú, ordenados de mayor a menor venta: café con leche 38 %, espresso 22 %, capuchino 12 %, té 8 %, jugo 6 %, croissant 5 %, brownie 3 %, sándwich 3 %, cheesecake 2 % y granola 1 %. Una línea muestra el acumulado: con los dos primeros, el 60 %; con los cuatro primeros, el 80 %. Es un modelo inventado. Para leerla, sigue la línea hasta ver con cuántos productos llegas al 80 %.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-4))

Qué hacer con esto en la práctica. **Busca los pocos que importan** (los clientes, los productos, las fallas) y atiéndelos primero. Y **no confundas lo raro con lo irrelevante**: en un mundo de cola larga, los muchos casos pequeños pueden sumar mucho y los extremos pueden ser, a la vez, muy valiosos y muy peligrosos. Más en el [capítulo 9](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html).

**Ficha del modelo**

**Ley de potencia y Pareto** (*power law and Pareto principle*) · Matemática y probabilidad

- **La idea:** pocos casos explican la mayor parte del resultado; cuando es así, el promedio engaña y el extremo manda.
- **De dónde viene:** Vilfredo Pareto, sobre la propiedad de la tierra; Joseph Juran lo llevó a la calidad (1941).
- **Cuándo sirve:** para priorizar: qué clientes, productos o causas merecen primero tu atención.
- **Cuándo engaña:** cuando se toma 80/20 como una ley exacta o se descuida la cola que, sumada, pesa.
- **Se combina con:** tasa base, cola larga, cuello de botella (*bottleneck*, el paso que limita todo el proceso), costo de oportunidad.
- **En El Cafeto:** dos productos del menú explican más de la mitad de las ventas; ahí se concentra el trabajo del barista.

## Multiplicar por cero: un solo eslabón que anula todo lo demás

Hay resultados que se **suman** y otros que se **multiplican**. Un negocio de café tiene cinco eslabones, cada uno con su nota. Antes de leer la explicación, haz tu predicción y pruébalo con un negocio imaginario.

> **Laboratorio interactivo: Multiplicar por cero**
>
> Primero predice qué pasa con el resultado de un negocio si uno de sus cinco eslabones vale 0. Después ponles notas de 0 a 10 y compara lo que dice el promedio con lo que dice el producto. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar: un negocio de café con cinco eslabones y una nota de 0 a 10 para cada uno. No mide ningún negocio real. Nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-lab-3

Si un trabajo tiene cinco tareas independientes y cada una aporta un poco, un mal día en una de ellas te resta un poco: los resultados **se suman**. Pero si el resultado exige que **todas** salgan bien a la vez, un cero en cualquiera convierte el total en cero. Un café excelente, un trato amable, un local limpio y un precio justo no sirven a quien se enferma por la comida.

El economista **Michael Kremer** formalizó la idea en 1993 en un artículo de *The Quarterly Journal of Economics*: la teoría del **anillo** (*O-ring theory*). Un producto complejo exige que muchas tareas salgan bien a la vez, así que su valor se parece a un **producto** (una multiplicación) de las probabilidades de éxito de cada tarea. El nombre viene de la falla de los anillos de sellado (*O-rings*) en el transbordador *Challenger* en 1986: una pieza barata echó abajo todo.

La lección: cuando los eslabones **se suman**, mejorar el que ya es fuerte rinde lo mismo que mejorar el débil. Cuando **se multiplican**, mejorar el más débil rinde mucho más, y poner un cero en uno anula el resto. Para preguntarte cuál es tu caso, mira si lo que fabricas se arruina cuando una pieza falla (un servicio, una cadena de suministro, una reputación) o si cada pieza aporta su parte (una cartera de clientes).

*Diagrama: **Sumar frente a multiplicar.** Cinco eslabones con notas de 8, 9, 7, 0 y 8 sobre 10. El promedio, 6,4 de 10, dice «bastante bien». El producto, 8 por 9 por 7 por 0 por 8, da cero. Una barra larga y una vacía, una al lado de la otra. Para leerla, tapa el eslabón en cero con la mano y verás el promedio de los otros cuatro: engaña.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-5))

No es lo mismo que el cuello de botella (el capítulo 12): allí un paso limita cuánto *pasa* por el proceso; aquí un eslabón anula el *valor* del conjunto. Se parecen y sirven para preguntas distintas.

**Ficha del modelo**

**Multiplicar por cero** (*multiplying by zero*) · Matemática y probabilidad

- **La idea:** cuando el resultado exige que todo salga bien a la vez, se multiplica, y un eslabón en cero anula los demás.
- **De dónde viene:** la aritmética más simple; en economía, la teoría del anillo de Michael Kremer (1993).
- **Cuándo sirve:** para encontrar el eslabón más débil de un servicio, una cadena o una reputación.
- **Cuándo engaña:** cuando se aplica a cosas que de verdad se suman, y se vive con miedo a un eslabón que no importa tanto.
- **Se combina con:** cuello de botella, margen de seguridad, riesgo de ruina, necesario y suficiente.
- **En El Cafeto:** el mejor café del mundo no salva un local donde nadie atiende bien.

## Rendimientos decrecientes y el punto en que más es peor

La primera taza de café de la mañana te despierta mucho. La segunda, algo. La quinta, no te aporta nada y te deja temblando. Eso es **rendimientos decrecientes** (*diminishing returns*): cada unidad adicional de algo aporta menos que la anterior, y a veces, pasado cierto punto, aporta algo negativo.

La idea la formularon economistas de los siglos XVIII y XIX, como Turgot, Malthus y Ricardo, al estudiar la tierra: sembrar con más trabajadores en la misma parcela aumenta la cosecha, pero cada trabajador adicional aporta menos, y al final se estorban entre sí. Hoy se ve en la tercera reunión sobre el mismo tema, en la hora número doce de trabajo, en la décima función de un producto.

*Diagrama: **Más es mejor, hasta que deja de serlo.** Una curva inventada: en el eje horizontal, tazas de café al día; en el vertical, qué tan bien rindes. Sube rápido con la primera, más despacio con la segunda y la tercera, llega a un máximo hacia la cuarta y desciende con la quinta y la sexta. Tres zonas: «cada una ayuda menos», «el máximo» y «más es peor». Para leerla, ubica tu caso: ¿en qué zona estás con lo que haces más de la cuenta?* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/06-magnitudes-e-interes-compuesto.html#06-diagrama-6))

Tres preguntas útiles: **¿en qué punto de la curva estoy?** (al principio, cada unidad vale mucho; al final, casi nada), **¿cuánto cuesta la unidad siguiente?** (si el costo no baja y el aporte sí, se llega a un punto donde no conviene), y **¿qué pasaría con ese recurso en otra cosa?** (el costo de oportunidad, capítulo 15).

Ejemplo del local nuevo: contratar a la primera persona extra en la barra puede duplicar la capacidad en la hora pico; la segunda, mejorarla algo; la tercera, casi nada, porque la barra es pequeña y se estorban.

**Ficha del modelo**

**Rendimientos decrecientes** (*diminishing returns*) · Matemática y probabilidad

- **La idea:** cada unidad adicional de un insumo aporta menos que la anterior; pasado un punto, más puede ser peor.
- **De dónde viene:** economistas de los siglos XVIII y XIX (Turgot, Malthus, Ricardo) al estudiar la agricultura.
- **Cuándo sirve:** para decidir cuánto es suficiente: reuniones, funciones, personal, inventario, estudio.
- **Cuándo engaña:** cuando se usa como excusa para dejar de esforzarse antes de tiempo, o cuando el efecto es lo contrario (rendimientos crecientes en redes).
- **Se combina con:** costo de oportunidad, pensar en el margen, economías de escala, multiplicar por cero.
- **En El Cafeto:** la tercera persona extra en la barra casi no aumenta los cafés por hora.

**Dónde vive esto hoy.** Las **hojas de cálculo** (Excel, Google Sheets) tienen funciones de valor futuro y de tasa, y una función de número aleatorio sirve para hacer **simulaciones de Montecarlo** (*Monte Carlo simulations*): repetir mil veces una estimación de Fermi con rangos y ver cuánto varía. Los **tableros de indicadores** (*dashboards*) muestran gráficas de Pareto para priorizar fallas.

### Práctica (en el navegador): Una cantidad de tu ciudad en cinco pasos

Elige una cantidad que se pueda comparar con un dato público: cuántos autobuses circulan por hora por una avenida, cuántos cafés se venden al día en tu ciudad, cuántos pianos hay. Necesitas papel o una hoja de cálculo en línea sin registro, y un buscador.

1. Escribe la pregunta con su unidad («cafés por día en mi ciudad»).
2. Descompónla en tres a cinco factores y pon un **rango** a cada uno («entre 20 y 40 % de los adultos»). No busques datos todavía.
3. Multiplica los valores bajos y los valores altos: obtienes un mínimo y un máximo.
4. Escribe tu estimación central y a qué orden de magnitud pertenece.
5. Solo después busca un dato público de la cantidad (un informe oficial, una estadística) y compáralo.

**Qué observar:** si el dato real cayó dentro de tu rango y, si no, cuál factor probablemente falló. Casi siempre el acierto en el orden de magnitud sorprende, y el error se concentra en uno o dos factores.

### Práctica (en la terminal): Diez mil estimaciones en un segundo

Necesitas Python 3 instalado (no hace falta `pip` ni ninguna biblioteca) y un editor de texto sencillo, como el Bloc de notas. El programa solo calcula y escribe en pantalla: no abre archivos, no se conecta a Internet ni cambia nada.

1. Copia el programa y guárdalo con el nombre `fermi.py` en una carpeta nueva, con codificación UTF-8.

```
import random

def r(bajo, alto):
    return random.uniform(bajo, alto)

totales = []
for _ in range(10000):
    barrio = 9000 * r(0.6, 0.9) * r(0.1, 0.5) * r(1, 5) / 7
    torre = 1400 * r(0.2, 0.7) * r(0.8, 1.6) * r(3, 5) / 5
    totales.append(barrio + torre)
totales.sort()
print("Cafés al día, cinco de cada cien veces menos de:", round(totales[500]))
print("Valor del medio:", round(totales[5000]))
print("Cinco de cada cien veces más de:", round(totales[9500]))
```

2. Abre una terminal en esa carpeta y ejecuta el programa:

```
# Windows
python fermi.py

# macOS y Linux
python3 fermi.py
```

3. Cambia un rango (por ejemplo, el de la proporción que compra café en la torre, `r(0.2, 0.7)`) y vuelve a ejecutarlo.

**Qué observar:** el programa repite diez mil veces la estimación con valores al azar dentro de cada rango y muestra el intervalo donde cae el resultado casi siempre. El valor del medio se parece al del laboratorio, pero ahora ves el abanico de lo posible. Cada vez que corras el programa, las cifras cambian un poco, porque usa números al azar.

> **Un caso para pensar.** **Los pocos clientes que pagaban la cuenta.** Un caso inventado y dicho así. Un taller de reparación de bicicletas se enorgullecía de atender a cientos de clientes por mes. Cuando su dueña separó las facturas por cliente, vio que el 15 % de ellos (clubes de ciclismo y dos tiendas) producía casi dos tercios de las ventas, mientras que más de la mitad de los clientes había dejado solo una factura pequeña en todo el año. Decidió cambiar el horario para atender primero a los clubes y los dos comercios. Un mes después, uno de los clubes cambió de taller por una demora en una reparación y la facturación bajó un tercio.
>
> Para discutir: ¿qué enseñó Pareto a la dueña y qué enseñó la salida del club? ¿Qué parte del problema es la concentración y cuál es el eslabón en cero? ¿Qué harías con el 50 % de clientes pequeños?

### Pruébate

- **Un anuncio dice «nuestro producto se vende 300 % más que el año pasado». ¿Qué preguntas haces?**
  Respuesta: ¿De cuántas unidades a cuántas? ¿En qué periodo? ¿Es 300 % de aumento (cuatro veces) o 300 % del valor anterior (tres veces)? Sin el denominador, no se sabe si es mucho.
- **Con la regla del 72, ¿en cuántos años se duplica un ahorro al 6 % anual y qué tan cerca está del valor exacto?**
  Respuesta: 72 ÷ 6 = 12 años; el exacto es unos 11,9 años: muy cerca.
- **Tu jefe dice: «El promedio de ventas por cliente es US$80, así que el cliente típico gasta US$80». ¿Qué revisas?**
  Respuesta: Si pocos clientes grandes suben el promedio, el típico gasta mucho menos; mira la mediana y la distribución (Pareto).
- **Un proceso tiene cuatro pasos con 90 % de éxito cada uno, independientes. ¿Qué probabilidad hay de que todo salga bien?**
  Respuesta: 0,9 × 0,9 × 0,9 × 0,9 ≈ 0,66, un 66 %: multiplicar castiga más de lo que se piensa.
- **Estimas que a un evento irán 2.000 personas, porque «10 de cada 100 vecinos» de un barrio de 8.000 dijeron que sí. ¿Es consistente?**
  Respuesta: 10 de cada 100 son 800 personas, no 2.000; hay un error de factor 2,5, de modo que uno de los supuestos está mal.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una distribución log-normal y en qué se parece y se diferencia de una ley de potencia?
   Pista: busca «lognormal vs power law distribution».
2. ¿Qué es la tasa efectiva anual (TEA) y cómo cambia el interés si se capitaliza cada mes en lugar de cada año?
   Pista: busca «tasa efectiva anual capitalización mensual».
3. ¿Quién inventó el método de Montecarlo y por qué se llama así?
   Pista: busca «Monte Carlo method Ulam von Neumann».
4. ¿Qué es el índice de Gini y cómo mide cuánto se concentra un ingreso o una riqueza?
   Pista: busca «índice de Gini explicado».
5. ¿Qué son los números de Fermi-Drake y qué muestran sobre estimar con mucha incertidumbre?
   Pista: busca «ecuación de Drake».
6. ¿Qué dice la ley de Zipf y en qué ejemplos aparece?
   Pista: busca «ley de Zipf frecuencia de palabras».

### Para saber más

- [Fermi problem, Wikipedia](https://en.wikipedia.org/wiki/Fermi_problem) · el método y el ejemplo de la prueba Trinity
- [Rule of 72, Wikipedia](https://en.wikipedia.org/wiki/Rule_of_72) · origen, fórmula y precisión
- [Pareto principle, Wikipedia](https://en.wikipedia.org/wiki/Pareto_principle) · Pareto, Juran y las advertencias sobre el 80/20
- [Power law, Wikipedia](https://en.wikipedia.org/wiki/Power_law) · qué son y dónde aparecen
- [O-ring theory of economic development, Wikipedia](https://en.wikipedia.org/wiki/O-ring_theory_of_economic_development) · el artículo de Kremer (1993)
- [Diminishing returns, Wikipedia](https://en.wikipedia.org/wiki/Diminishing_returns) · historia y ejemplos
- [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/temario.html) · el interés compuesto a fondo, en otro curso de la biblioteca

## Lo que te llevas

**Primero el orden de magnitud; después, qué se suma y qué se multiplica.**
