---
titulo: "Riesgo y margen de seguridad: sobrevivir primero"
curso: "Modelos mentales: las grandes ideas para pensar y decidir mejor"
posicion: "Capítulo 09 de 19"
url: https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Riesgo y margen de seguridad: sobrevivir primero

*Un lunes a las 7:10 la única máquina de espresso de El Cafeto no enciende. No fue un desastre; fue una mañana. Pero Adela se pregunta qué habría pasado con dos locales y una sola máquina por local. Este capítulo trata de las ideas de los ingenieros, de Benjamin Graham y de Nassim Taleb para aguantar los errores, y de la regla que está debajo de todas: si te sacan del juego, no hay revancha.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html.

Lunes, 7:10 de la mañana. **Jacinto** gira el interruptor de la máquina de espresso y no pasa nada. Prueba el enchufe, el fusible, otra vez el interruptor. Nada. En la puerta ya hay doce personas.

Llama al técnico, que llegará «en la tarde». Durante cuatro horas, El Cafeto vende té, jugos y pan, y nada de lo que la gente vino a buscar. **Adela Maldonado** calcula esa noche, en el cuaderno, que perdió unos US$600 de ventas. No es una catástrofe. Pero al cerrar la libreta piensa en la frase de **Florencio**: «Con dos locales, el día que algo falle, no vas a poder estar en los dos».

El Cafeto tiene **una sola máquina de espresso**. Si se rompe, no hay café; sin café, no hay cafetería. Es una pieza **sin respaldo**. Y detrás hay una pregunta de fondo que este capítulo responde con cinco modelos: ¿cuánto puede salir mal sin que el negocio se acabe?

Las ideas vienen de la ingeniería (el **margen de seguridad** y la **redundancia**), de la probabilidad (el **riesgo de ruina** y el **cisne negro**) y de los sistemas (la **antifragilidad**); cada una se define con su nombre en inglés en su sección. Hay tres laboratorios y una práctica en la terminal, y todos los números del segundo local son un **modelo inventado para practicar**. El capítulo no recomienda comprar ni vender nada: trata de cómo no quedar fuera.

## El puente que aguanta más de lo que promete: el margen de seguridad en ingeniería

Un ingeniero que diseña un puente no pregunta cuánto pesará el camión más pesado que se espera, sino **cuánto más podría pasar**. La carga real nunca se conoce con exactitud: los camiones se cargan de más, el viento sopla, el acero sale algo más flojo, el cálculo trae un error. Así que se diseña con un **margen de seguridad** (*margin of safety*): una capacidad mayor que la carga prevista.

Antes de ver cuánto, pruébalo. Tienes un puente para una carga máxima prevista de 100 toneladas. Tú eliges el margen. Más margen cuesta más; menos margen cuesta menos, hasta el día en que el puente cae.

> **Laboratorio interactivo: El puente**
>
> Elige un margen de seguridad y somete el puente a 1.000 cargas inciertas. Cambia qué tan mal conoces la carga y si algún año llega una carga extrema. Mira el costo de sobrar y el de quedarte corto. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. Las cargas y los costos son simulados; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-lab-1

Lo que muestra el laboratorio es una asimetría. **Sobrar un poco sale barato; quedarse corto sale carísimo**, porque el costo de la caída es mucho mayor que el de construir de más. Y mientras peor se conoce la carga, más margen hace falta: el margen es el precio de no saberlo todo.

En la práctica, los ingenieros trabajan con un **factor de seguridad** (*factor of safety*): cuántas veces la capacidad real supera la carga máxima esperada. Los aviones de transporte, por ejemplo, se diseñan para que su estructura aguante 1,5 veces las cargas máximas que se espera que enfrenten en servicio: es lo que dice la norma de la autoridad de aviación de Estados Unidos, que forma parte del reglamento federal conocido como CFR (*Code of Federal Regulations*): el título 14, sección 25.303. Otras estructuras usan otros factores, según qué tan bien se conozcan las cargas y qué tan grave sea una falla. Nada de esto es un secreto de ingenieros: es un método para **convertir la ignorancia en holgura**.

*Diagrama: **El margen del puente.** Arriba, un puente diseñado justo para la carga prevista (100 t): cae con un camión de más. Abajo, uno con margen de 1,5 (150 t): aguanta un error de cálculo y materiales peores de lo esperado. Para leerla, nota que el margen no se usa «normalmente»: está ahí para el día en que algo salga distinto de lo calculado.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-1))

**Ficha del modelo**

**Margen de seguridad** (*margin of safety*) · Física y química

- **La idea:** diseñar para más de lo que esperas, de modo que un error de cálculo o una sorpresa no te destruya.
- **De dónde viene:** la ingeniería estructural, con el factor de seguridad, y Benjamin Graham en las finanzas (1934, 1949).
- **Cuándo sirve:** cuando equivocarte cuesta mucho más que sobrar: estructuras, plazos, presupuestos, ahorros.
- **Cuándo engaña:** si se usa tanto que nunca se hace nada, o si el margen es de papel: una estimación «prudente» hecha con el mismo optimismo.
- **Se combina con:** redundancia, riesgo de ruina, inversión (pensar al revés), premortem.
- **En El Cafeto:** el local nuevo necesita unos 180 tickets al día para no perder; un margen sería decidir solo si la estimación prudente supera esa cifra con holgura.

## Benjamin Graham y pagar menos de lo que vale

El mismo principio, en las finanzas. Benjamin Graham, profesor y gestor de inversiones, lo puso en el centro de sus libros: *Security Analysis* (1934, con David Dodd) y *The Intelligent Investor* (1949), cuyo capítulo 20 trata del margen de seguridad como «concepto central» de la inversión. Su idea: **no necesitas estimar con precisión cuánto vale algo; necesitas comprarlo por bastante menos de lo que crees que vale**, de modo que si tu estimación está equivocada por un buen margen, sigas bien.

La analogía es la de un camión usado. Si crees que vale US$10.000, pagar US$9.900 te deja sin protección: cualquier fallo oculto te hace perder. Pagar US$7.000 te deja un colchón de US$3.000 para el error. Con un margen grande, no hace falta que tu estimación sea perfecta; basta que no sea desastrosa. (Esto es una forma de pensar, no una recomendación de comprar ni vender nada.)

Con El Cafeto se ve igual. El local nuevo necesita unos **180 tickets al día** para no perder dinero: es su **punto de equilibrio** (*break-even point*). La cuenta: los costos fijos son US$14.000 al mes (alquiler, personal y otros) y la cuota del préstamo, que se verá más abajo, suma US$1.396; en total, US$15.396 al mes. Cada ticket deja US$2,88 de **margen de contribución** (*contribution margin*): el 60 % de los US$4,80 del ticket, lo que queda después de los costos que cambian con cada venta. Entonces 15.396 ÷ 2,88 ÷ 30 días ≈ 178 tickets al día: «unos 180». Adela tiene tres estimaciones de cuánto vendería al sexto mes: una **prudente** (140), una **central** (210) y una **optimista** (260). Si decidiera con la central, parece haber un 17 % de holgura. Si decidiera con la prudente, no llega.

*Diagrama: **Una regla de margen (modelo inventado).** Una recta de tickets al día con el punto de equilibrio en 180. Tres estimaciones: la prudente (140) queda por debajo, la central (210) por encima con holgura, y la optimista (260), muy por encima. Para leerla, nota que la decisión no depende de cuál es «la verdadera», sino de si con la prudente aún sale bien.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-2))

La regla de margen es esta: **decidir solo si la estimación prudente supera el umbral con holgura**. Con esa regla, hoy el local nuevo no la pasa. Qué hacer con eso se verá en el [capítulo 17](https://aaramirez.github.io/modelos-mentales/17-elegir-y-combinar.html); aquí basta saber que **un margen que no existe es una señal**.

## Redundancia y respaldo: el costo de estar protegido

Un margen protege de errores de cálculo. La **redundancia** (*redundancy*) protege de fallas de una pieza: tener dos donde basta una. Un avión grande tiene varios circuitos hidráulicos independientes, no por lujo, sino porque si uno falla el avión debe poder aterrizar con el otro. Un hospital tiene un generador por si se va la luz. Tú tienes una copia de las llaves de la casa.

La cuenta es sencilla. Si una máquina falla 5 de cada 100 días, un local con una sola máquina queda sin servicio 5 de cada 100 días. Con dos, y fallas **independientes**, queda sin servicio solo cuando fallan las dos el mismo día: 0,05 × 0,05 = 0,0025, una de cada 400 días. El riesgo no baja a la mitad: se divide por veinte.

*Diagrama: **Una máquina o dos (cifras inventadas).** Con una, el local queda sin servicio 5 de cada 100 días. Con dos que fallan por separado, 1 de cada 400. Para leerla, atiende a la advertencia de abajo: el respaldo solo vale si no cae junto con lo principal.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-4))

Dos advertencias. **Primera, la independencia.** Si las dos máquinas comparten el mismo enchufe, el mismo filtro de agua o el mismo técnico, una falla común las tumba a las dos y el respaldo era un espejismo. **Segunda, el costo.** La redundancia es ineficiente a propósito: pagas una máquina que casi siempre está de reserva. Una empresa optimizada hasta el último dólar suele ser una empresa sin redundancia, y se nota el día que falla.

**Ficha del modelo**

**Redundancia** (*redundancy*) · Física y química

- **La idea:** tener un respaldo independiente para lo que no puede fallar, aunque casi siempre esté sin usar.
- **De dónde viene:** la ingeniería de confiabilidad y la aviación.
- **Cuándo sirve:** en piezas cuya falla detiene todo: energía, datos, pagos, la máquina o la persona que no se puede reemplazar.
- **Cuándo engaña:** cuando el respaldo falla por la misma causa que lo principal, o cuando su costo supera lo que protege.
- **Se combina con:** margen de seguridad, cuello de botella, riesgo de ruina, premortem.
- **En El Cafeto:** una sola máquina de espresso: la pieza sin respaldo, y con dos locales habría una barra más sin respaldo.

**Dónde vive esto hoy:** en los sistemas informáticos, la redundancia es rutina: servidores de respaldo que toman el trabajo si el principal cae (*failover*), discos en espejo (RAID, *Redundant Array of Independent Disks*, conjunto redundante de discos independientes) y la regla de las tres copias de los datos, en dos tipos de medio y una fuera de casa. El **monitoreo** que avisa cuando algo falla es la mitad del respaldo: una pieza redundante rota que nadie vio es un margen que ya no existe.

### Práctica (en el navegador): La pieza sin respaldo

Vas a buscar en tu trabajo, o en tu casa, algo de lo que depende todo y que no tiene respaldo. Necesitas papel. No hace falta exponer datos de nadie.

1. Haz una lista de cinco piezas de las que depende lo que haces: una persona, un equipo, un permiso, un programa, un proveedor.
2. Marca las que no tienen respaldo (si falla, nadie más puede hacerlo).
3. Elige la más importante. Estima qué costaría perderla **un día**, en dinero, en tiempo o en clientes.
4. Estima cuánto costaría un respaldo y cada cuánto falla la pieza. ¿Y si el respaldo cae por la misma causa?

**Qué observar:** si el costo de un día sin la pieza es mucho mayor que el costo del respaldo, falta margen. Fíjate también en las que dependen de **una sola persona**: es la pieza sin respaldo más común y la más olvidada.

## Riesgo e incertidumbre: lo que se puede calcular y lo que no

El economista Frank Knight, en *Risk, Uncertainty and Profit* (1921), distinguió dos cosas que en el habla diaria se confunden. **Riesgo** es cuando conoces las probabilidades: un dado tiene seis caras, el seis sale una de cada seis. Se puede calcular, asegurar, repetir. **Incertidumbre** (*uncertainty*, hoy se dice incertidumbre «knightiana») es cuando no las conoces ni puedes inferirlas de casos pasados: ¿qué probabilidad hay de que un competidor desconocido abra a media cuadra el año que viene? Nadie lo sabe, porque no hay un grupo de casos parecidos que contar.

La distinción importa porque casi todo lo del capítulo 7 (tasas base, árboles y el **valor esperado** (*expected value*), el promedio de lo que ganarías si repitieras la apuesta muchas veces) funciona bien con **riesgo**, y se vuelve engañoso con incertidumbre. El 40-35-25 del segundo local es una estimación con un error que no conocemos. Eso pide un margen mayor: cuanto menos conoces las probabilidades, más espacio hay que dejarle a estar equivocado.

Un error común es tratar lo incierto como si fuera riesgo, con una cifra de dos decimales. La señal es la **precisión falsa**: «hay 37,5 % de probabilidad de que el nuevo gerente funcione». Lo honesto es un rango y una nota que diga qué tanto se sabe.

## Cisnes negros y colas: cuando un solo día cuenta más que mil

Hay mundos donde los extremos son raros y pequeños y mundos donde son raros y gigantes. La estatura de las personas es del primero: nadie mide diez metros, y ninguna persona cambia el promedio de una sala. El patrimonio, las ventas de libros o las pérdidas de una crisis son del segundo: un solo caso puede valer más que todos los demás juntos. Nassim Taleb llama a esos dos mundos **Mediocristán** y **Extremistán** (*Mediocristan* y *Extremistan*). Los matemáticos dicen que el segundo tiene **colas gordas** (*fat tails*): los casos extremos, aunque raros, pesan muchísimo.

*Diagrama: **Dos mundos.** A la izquierda, 20 estaturas: todas parecidas. A la derecha, 20 ventas inventadas de libros: la última barra es mayor que las otras 19 juntas. Para leerla, imagina el promedio de cada grupo y pregúntate qué pasa con él si quitas la barra más alta.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-5))

En *The Black Swan* (2007), Taleb llama **cisne negro** (*black swan*) a un evento con tres rasgos: es raro e inesperado, tiene un impacto enorme y, después de ocurrir, se explica como si hubiera sido previsible. El nombre viene de que, durante siglos, los europeos creyeron que todos los cisnes eran blancos, hasta que se hallaron cisnes negros en Australia. Un solo cisne bastaba para tumbar la regla.

Su ejemplo favorito es un pavo: cada día durante mil días, el granjero lo alimenta, y cada día su confianza en que el granjero lo cuida sube. Es el día mil uno, la víspera de la cena de Acción de Gracias, cuando esa confianza es máxima, y es el peor día para confiar. La cuenta de todos los días anteriores no lo habría podido anunciar.

Tres lecciones, dichas con cuidado:

1. **Los datos pasados no incluyen lo que aún no pasó.** Un historial sin sorpresas no prueba que no las haya.
2. **En mundos de extremos, el promedio y la**desviación típica**(*standard deviation*, cuánto se alejan los datos del promedio) engañan.** Un solo evento cambia todo.
3. **No hace falta predecir el cisne; hace falta no depender de que no llegue.** Y eso es margen, redundancia y no quedar expuesto a una pérdida que te saque del juego.

**Ficha del modelo**

**Cisne negro** (*black swan*) · Matemática y probabilidad

- **La idea:** un evento raro, de enorme impacto y explicado después como si fuera previsible; no se puede calcular, pero sí se puede evitar depender de que no ocurra.
- **De dónde viene:** Nassim Nicholas Taleb, *The Black Swan* (2007).
- **Cuándo sirve:** al planear en mundos de colas gordas: finanzas, pandemias, tecnología, desastres, dependencias de un solo cliente o proveedor.
- **Cuándo engaña:** si se llama «cisne negro» a cualquier cosa que no se previó, como excusa; muchos eventos «imprevisibles» eran previsibles para quien miraba.
- **Se combina con:** riesgo e incertidumbre, margen de seguridad, antifragilidad, sesgo de supervivencia.
- **En El Cafeto:** una torre que cambia sus reglas de trabajo, una nueva obra que corta la calle: lo que nadie puso en las proyecciones.

## Frágil, robusto y antifrágil: la clasificación de Nassim Taleb

Taleb propuso en *Antifragile* (2012) una clasificación de cualquier cosa según cómo reacciona a las sacudidas (golpes, volatilidad, sorpresas, el paso del tiempo):

- **Lo frágil** sufre con las sacudidas: la copa de cristal.
- **Lo robusto** casi no se entera: la piedra.
- **Lo antifrágil** mejora con ellas (hasta cierto punto): los músculos con el ejercicio, el sistema inmune con la exposición controlada.

Antes de ver cómo se dibuja, pruébalo con tres negocios.

> **Laboratorio interactivo: Frágil o antifrágil**
>
> Predice cuál de tres negocios le va mejor en promedio si el entorno se vuelve mucho más agitado. Luego sube y baja la agitación y mira el resultado promedio y cuántos años cierra la fábrica con deuda. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. Los negocios y sus resultados son simulados; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-lab-3

Los tres negocios del laboratorio caben en esa clasificación: la empresa con una deuda grande y un solo cliente es frágil; la tienda con un colchón de caja, robusta; un taller que prueba muchas ideas pequeñas y se queda con las que funcionan, antifrágil.

La diferencia está en la **forma** de lo que ganas y pierdes. A lo frágil, una sacudida le quita más de lo que otra le da: sus pérdidas crecen cada vez más rápido, y el promedio de un mundo agitado es peor que el de uno tranquilo. A lo antifrágil le pasa lo opuesto: pierde poco con cada prueba fallida y gana mucho con una que funciona. Lo robusto queda en el medio, sin perder ni ganar.

*Diagrama: **Tres formas de reaccionar.** Frágil: una cúpula, pierde cada vez más con cada sacudida. Robusto: una línea casi plana. Antifrágil: una copa, gana con las sacudidas de cualquier signo. Para leerla, imagina que cada sacudida es un paso hacia la izquierda o la derecha desde el centro: ¿hacia dónde se mueve el resultado?* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-6))

Observa también dos detalles. En un entorno tranquilo, lo frágil **parece** lo mejor: no gasta en pruebas ni en respaldos. Y lo antifrágil **solo** funciona si lo que arriesga en cada prueba es pequeño: una prueba que puede quebrarte no es **opcionalidad** (*optionality*: poder probar sin comprometerte y quedarte solo con lo que funciona), es una apuesta. Por eso la antifragilidad necesita todo lo anterior: margen, respaldo y límites a la pérdida.

**Ficha del modelo**

**Antifragilidad** (*antifragility*) · Sistemas

- **La idea:** hay cosas que se benefician de las sacudidas; se las reconoce porque pierden poco si algo sale mal y ganan mucho si algo sale bien.
- **De dónde viene:** Nassim Nicholas Taleb, *Antifragile* (2012).
- **Cuándo sirve:** para diseñar negocios, carreras y equipos que prueban en pequeño y se quedan con lo que funciona.
- **Cuándo engaña:** como pretexto para buscar el caos o minimizar el dolor; funciona solo con pérdidas acotadas y con tiempo de recuperación.
- **Se combina con:** margen de seguridad, explorar o explotar, puertas de dos vías, cisne negro.
- **En El Cafeto:** probar un plato nuevo una semana, con poco costo y sin tocar el menú, y quedarse con el que se agota.

## El riesgo de ruina: por qué el promedio del grupo no es tu destino

Llegamos a la regla de la que depende todo lo anterior. Te la muestro con una apuesta favorable. Ganas el 60 % de las veces; si ganas, recibes lo que apostaste; si pierdes, lo pierdes. Se repite 100 veces. Cada vez apuestas la misma porción de tu dinero. ¿Qué porción? Elige tú y mira cómo les va a trescientas personas.

> **Laboratorio interactivo: No quebrar**
>
> Elige qué porción de tu dinero apuestas en cada ronda y mira cómo termina un grupo de 300 personas que juega igual. Cambia la probabilidad de ganar y el número de apuestas. Es un modelo inventado para practicar.
>
> Modelo inventado para practicar. El dinero y los jugadores son simulados; nada se envía ni se guarda.
>
> Se usa en la página: https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-lab-2

Lo que habrás visto es sorprendente: una apuesta puede tener muy buen valor esperado y aun así **sacarte del juego**. Y si te sacan, no hay revancha: lo que ganaría el promedio de mil personas no lo recibes tú. Con porciones moderadas, casi todos crecen. Con porciones grandes, **aunque la apuesta sea buena**, casi todos se hunden, y sin embargo el *promedio* del grupo es altísimo, porque unos pocos afortunados ganaron fortunas. El promedio del grupo describe a un grupo; tú vives **un solo camino**. En este caso:

- con una porción pequeña, el crecimiento es lento pero casi seguro;
- con una porción grande, la apuesta de «ganar el 60 %» se convierte, para la persona típica, en perder casi todo;
- con **todo** el dinero en cada ronda, basta una derrota para quedar en cero, y no hay nada de la ventaja que te salve.

La razón es aritmética: **perder 50 % exige ganar 100 % para volver al punto de partida**, y perder 90 % exige ganar 900 %. Las pérdidas y las ganancias no son simétricas. Mientras más grande la porción, más pesa el efecto de los golpes malos. Se llama **riesgo de ruina** (*risk of ruin*): la probabilidad de caer a un punto del que no se vuelve, o del que volver tarda demasiado.

Hay una respuesta matemática exacta a «¿qué porción?». El **criterio de Kelly** (*Kelly criterion*), de John L. Kelly Jr. (*Bell System Technical Journal*, 1956), da la porción que más hace crecer el capital a largo plazo: con una ventaja del 60 % a la par, el 20 %. Pero supone conocer la probabilidad con exactitud, algo que casi nunca ocurre, así que quien lo usa suele apostar una fracción de eso. Lo útil para el curso es la idea, no la fórmula: **hay una porción que ya es demasiado**, y está mucho antes de apostarlo todo.

La distinción entre el promedio del grupo y el recorrido de un individuo tiene un nombre técnico en la economía de la **ergodicidad** (*ergodicity*), impulsada por el físico Ole Peters; para este curso basta lo anterior.

### Práctica (en la terminal): Ruina, mediana y promedio

Vas a repetir la apuesta del laboratorio con 2.000 jugadores por cada porción y mirar tres cosas: la mediana final, el promedio y cuántos cayeron por debajo del 10 % de su dinero. Necesitas Python 3 instalado, sin bibliotecas adicionales.

1. Guarda este programa como `ruina.py`:

```
import random

random.seed(7)
P_GANAR = 0.6
APUESTAS = 100
JUGADORES = 2000

print("fraccion  mediana  promedio  jugadores que bajaron del 10 %")
for fraccion in (0.05, 0.2, 0.5, 1.0):
    finales = []
    ruinas = 0
    for _ in range(JUGADORES):
        capital = 1.0
        minimo = 1.0
        for _ in range(APUESTAS):
            apuesta = capital * fraccion
            if random.random() < P_GANAR:
                capital += apuesta
            else:
                capital -= apuesta
            minimo = min(minimo, capital)
        finales.append(capital)
        if minimo < 0.1:
            ruinas += 1
    finales.sort()
    mediana = finales[JUGADORES // 2]
    promedio = sum(finales) / JUGADORES
    print(f"{fraccion:8.2f}  {mediana:7.2f}  {promedio:8.2f}  {100 * ruinas / JUGADORES:5.1f} %")
```

2. Ejecútalo:

```
# Windows
python ruina.py

# macOS y Linux
python3 ruina.py
```

3. Debes ver algo parecido a esto (con la semilla 7, los números son los mismos en cualquier sistema):

```
fraccion  mediana  promedio  jugadores que bajaron del 10 %
    0.05     2.40      2.73    0.0 %
    0.20     7.49     46.24    5.2 %
    0.50     0.03   2177.13   80.2 %
    1.00     0.00      0.00  100.0 %
```

4. Cambia `P_GANAR` a 0.55 y a 0.7, y `APUESTAS` a 50, y compara.

**Qué observar:** con la porción de 0,50, 2.177 es el promedio de *esta muestra* de 2.000 jugadores, y la mediana, 0,03: ese promedio lo sostienen unos pocos afortunados y la persona típica queda en la ruina. El promedio que dice la cuenta, el teórico, es todavía mayor: cada ronda espera crecer 1,1 veces (1 + 0,2 × 0,5) y, tras 100 rondas, 1,1^100 ≈ 13.800 veces el capital. Casi ninguna muestra llega a ese valor, porque lo alcanzaría solo quien tuviera una suerte casi imposible. Con la porción de 0,05, en cambio, el promedio de la muestra (2,73) sí se parece al teórico (2,70). Con 1,00 se cae a cero aunque la ventaja sea del 60 %. Un promedio alto no dice que sea buen negocio para quien juega una sola vez.

**Ficha del modelo**

**Riesgo de ruina** (*risk of ruin*) · Matemática y probabilidad

- **La idea:** una apuesta con buen promedio puede sacarte del juego; antes de buscar ganar más, asegúrate de no perderlo todo.
- **De dónde viene:** la teoría de la ruina del jugador y la regla de Kelly (1956); la idea del promedio del grupo frente al camino individual, Ole Peters.
- **Cuándo sirve:** en deudas, apuestas, inversiones, negocios de un solo cliente, planes sin colchón y cualquier cosa que no puedas repetir.
- **Cuándo engaña:** si se le teme a todo riesgo y se rechaza hasta lo acotado y conveniente; ruina es la pérdida que no puedes aguantar, no cualquiera.
- **Se combina con:** valor esperado, margen de seguridad, puertas de una vía, apalancamiento.
- **En El Cafeto:** si el segundo local cierra, pierde US$90.000: más del doble de los US$40.000 ahorrados; la ruina no es una cifra abstracta.

## Cuidado con las deudas: el apalancamiento amplía en los dos sentidos

La deuda es la manera más común de apostar más de lo que se tiene. El **apalancamiento** (*leverage*) es usar dinero prestado para que un resultado pese más sobre tu propio capital. Compras algo de US$100.000 con US$20.000 tuyos y US$80.000 prestados. Si el bien sube un 10 %, tu capital sube 50 %: ganaste US$10.000 sobre US$20.000. Si baja un 10 %, tu capital baja 50 %. Si baja un 20 %, **lo pierdes todo** (sin contar intereses). La deuda amplía los dos sentidos, y los costos de pagarla no esperan a que el negocio ande bien.

Con El Cafeto se ve la parte invisible. La cuota del préstamo de US$60.000 a cinco años al 14 % anual es de unos US$1.396 al mes, **llegue o no llegue la gente**. Con los costos fijos del local (US$14.000 al mes) y los US$2,88 de margen por ticket, el punto de equilibrio sube de unos 162 tickets al día sin deuda (14.000 ÷ 2,88 ÷ 30) a unos 178 con ella: es la cuenta de más arriba. La deuda no cambia cuánto vende el local; cambia cuánto necesita vender para no perder.

Tres reglas sencillas con deudas: **que la cuota quepa en el peor caso razonable, no en el promedio**; que el plazo de la deuda no sea más corto que el del negocio que la paga; y que no haya una sola fuente de ingreso detrás de una sola deuda. Y, por supuesto, que quien te la ofrece no gane más cuando tú te endeudas más (de eso trata el [capítulo 14](https://aaramirez.github.io/modelos-mentales/14-incentivos-y-lollapalooza.html)).

El método completo, de principio a fin, cabe en un solo dibujo:

*Diagrama: **Aplicar el margen de seguridad.** Enumera lo que puede salir mal y cuánto costaría, estima el peor caso razonable, pregunta si lo aguantas (si no, achica, busca respaldo o no lo hagas), agrega holgura, decide solo si pasa con holgura y revisa de vez en cuando. Para leerla, detente en el tercer paso: es el que más veces se salta.* ([ver el diagrama](https://aaramirez.github.io/modelos-mentales/09-riesgo-y-margen-de-seguridad.html#09-diagrama-3))

**Dónde vive esto hoy:** los sistemas de **punto de venta** y los tableros de caja dejan ver cuánto aguanta el negocio (días de gastos fijos cubiertos con la caja actual); el **monitoreo** de sistemas avisa de fallas antes de que sean cortes, y las **simulaciones de Montecarlo** (*Monte Carlo simulations*: miles de partidas al azar) en hojas de cálculo se usan para estimar el peor caso razonable en vez del promedio.

> **Un caso para pensar.** **Una cafetería sin segunda máquina.** Una cafetería de barrio, inventada para este curso, vive de una única máquina de espresso. Un lunes se rompe, llega un técnico por la tarde y la dueña calcula que perdió unos US$600. No lo toma como un susto aislado: hace una lista con cinco piezas de las que depende todo (la máquina, la persona que tuesta, el proveedor de leche, el permiso, el local) y pregunta de cada una qué pasa si falta un día y qué costaría un respaldo. La máquina es la más barata de respaldar y la más cara de perder; la dueña decide pedir presupuesto para una segunda.
>
> Para discutir: ¿qué piezas de tu trabajo se parecen a la máquina? ¿Cuál respaldo es de verdad independiente y cuál caería por la misma causa? ¿Qué margen te falta antes de crecer?

### Pruébate

- **Un ascensor tiene un cartel de 1.000 kg y su estructura soporta bastante más. ¿Por qué se hace así?**
  Respuesta: Es el margen de seguridad: las cargas reales no se conocen con exactitud y el costo de una falla es mucho mayor que el de sobrar. El cartel marca lo permitido, no lo que rompe.
- **Un servidor falla 2 de cada 100 días y tienes otro de respaldo que también falla 2 de cada 100. ¿Con qué frecuencia quedas sin servicio, si fallan por separado? ¿Y si los dos cuelgan del mismo suministro eléctrico?**
  Respuesta: Por separado, 0,02 × 0,02 = 0,0004: 4 de cada 10.000 días. Si comparten el suministro, la falla común los tumba juntos: la protección real es mucho menor.
- **Apuestas el total de tu dinero en cada una de diez rondas con 60 % de ganar. ¿Qué probabilidad tienes de seguir en pie al final?**
  Respuesta: 0,6 elevado a 10, cerca de 0,6 %. Una ventaja del 60 % no te salva si lo pones todo en cada ronda.
- **Compras algo de US$100.000 con US$25.000 propios y US$75.000 prestados. ¿Cuánto tiene que bajar su valor para que pierdas todo lo tuyo?**
  Respuesta: Un 25 %: con 25.000 de baja ya no queda capital propio, y sin contar intereses ni costos.
- **¿Es riesgo o incertidumbre: (a) sacar un seis con un dado; (b) que el año próximo abra un competidor que hoy no existe?**
  Respuesta: (a) Es riesgo: se conocen las probabilidades. (b) Es incertidumbre: no hay un grupo de casos que permita calcularla.
- **Un negocio gana mucho cuando todo está tranquilo y pierde mucho con cada sorpresa. ¿Es frágil, robusto o antifrágil? ¿Qué le recomendarías?**
  Respuesta: Frágil. Reducir su exposición a la pérdida grande: más colchón, menos deuda, algún respaldo y no depender de un solo cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se fija el factor de seguridad de distintas estructuras y por qué un avión usa 1,5 si un puente peatonal usa otro valor?
   Pista: busca «factor of safety aircraft vs bridge».
2. ¿Qué es el criterio de Kelly y cómo se calcula con una ventaja distinta de 60 %?
   Pista: busca «Kelly criterion formula».
3. ¿Qué es una distribución de cola gorda y en qué se diferencia de la campana normal?
   Pista: busca «fat-tailed distribution vs normal».
4. ¿Qué es el valor en riesgo (*value at risk*) y qué críticas le hizo Taleb?
   Pista: busca «value at risk criticism Taleb».
5. ¿Qué es la economía de la ergodicidad y qué dice sobre el promedio del grupo y el recorrido de uno?
   Pista: busca «ergodicity economics Ole Peters».
6. ¿Qué es RAID y cuál es la diferencia entre un respaldo y una copia espejo?
   Pista: busca «RAID 1 mirror vs backup».

### Para saber más

- [Factor of safety, Wikipedia](https://en.wikipedia.org/wiki/Factor_of_safety) · cómo se define y se usa en ingeniería
- [14 CFR 25.303, factor de seguridad en aviones de transporte](https://www.law.cornell.edu/cfr/text/14/25.303) · el texto de la norma citada en el capítulo
- [The Intelligent Investor, Wikipedia](https://en.wikipedia.org/wiki/The_Intelligent_Investor) · Graham y el margen de seguridad
- [Knightian uncertainty, Wikipedia](https://en.wikipedia.org/wiki/Knightian_uncertainty) · riesgo frente a incertidumbre
- [Black swan theory, Wikipedia](https://en.wikipedia.org/wiki/Black_swan_theory) · el cisne negro y sus tres rasgos
- [Antifragile, Wikipedia](https://en.wikipedia.org/wiki/Antifragile_%28book%29) · la clasificación de Taleb
- [Risk of ruin, Wikipedia](https://en.wikipedia.org/wiki/Risk_of_ruin) · la definición y ejemplos
- [Kelly criterion, Wikipedia](https://en.wikipedia.org/wiki/Kelly_criterion) · la porción que maximiza el crecimiento y sus advertencias
- [Ergodicity economics, Wikipedia](https://en.wikipedia.org/wiki/Ergodicity_economics) · el promedio del grupo frente al camino individual
- [Redundancy (engineering), Wikipedia](https://en.wikipedia.org/wiki/Redundancy_%28engineering%29) · respaldo y fallas comunes
- [Leverage (finance), Wikipedia](https://en.wikipedia.org/wiki/Leverage_%28finance%29) · cómo la deuda amplía ganancias y pérdidas

## Lo que te llevas

**Deja espacio para estar equivocado y nunca apuestes lo que no puedes perder.**
