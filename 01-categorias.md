---
titulo: "Categorías: objetos, flechas y composición"
curso: "Teoría de categorías"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Categorías: objetos, flechas y composición

*Las funciones entre conjuntos, los homomorfismos entre grupos, las funciones continuas entre espacios y las funciones de un programa tienen algo en común: se encadenan una tras otra, el encadenamiento no depende de cómo se agrupa y cada objeto tiene una flecha que no hace nada. Una categoría es exactamente eso, sin mirar qué hay dentro de los objetos. Este capítulo da la definición, construye el catálogo de ejemplos que recorrerá el curso (las grandes, las pequeñas, las de relaciones, matrices y caminos), enseña a fabricar categorías nuevas y termina con la pregunta del tamaño.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html.

El material de Matemática está en proceso de curado: puede tener errores.

En [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) compusiste homomorfismos; en [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), funciones continuas; en un programa, funciones con tipos. En los tres sitios la composición de dos flechas vuelve a ser una flecha, da igual cómo agrupes tres y hay una que no hace nada. La teoría de categorías toma esas tres reglas como axiomas y ve qué se puede demostrar usando **solo** las flechas. El premio: un teorema demostrado una vez vale en todos los mundos donde se cumplan las reglas.

## Eilenberg y Mac Lane (1945): una teoría inventada para hablar de lo natural

> **Imagínalo así.** Un mapa de metro no dice de qué está hecha cada estación: dice qué estaciones se conectan y cómo se encadenan los tramos. Con eso basta para planear un viaje. Una categoría es un mapa de ese tipo para una parte de las matemáticas: puntos (los objetos), tramos con sentido (las flechas) y una regla para encadenarlos.

Samuel Eilenberg y Saunders Mac Lane trabajaban en topología algebraica. Ahí aparecen a la vez muchas construcciones que a cada espacio le asignan un grupo, y a cada función continua un homomorfismo. Algunos isomorfismos (*isomorphisms*) entre esas construcciones se podían escribir sin elegir nada, y otros dependían de elegir una base o un generador. A los primeros los llamaban **naturales** (*natural*), y querían una definición precisa de esa palabra.

Su artículo de 1945, *General theory of natural equivalences*, la dio en tres escalones. Para decir qué es un isomorfismo natural hay que comparar dos construcciones; para decir qué es una construcción hay que decir de dónde sale y a dónde llega; y eso es una **categoría** (*category*). Las construcciones son los **funtores** (*functors*, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) y las comparaciones entre ellas, las **transformaciones naturales** (*natural transformations*, [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)). Las categorías nacieron, pues, como el suelo necesario para hablar de lo natural.

Después la teoría creció por su cuenta. Grothendieck la usó en 1957 para reorganizar el álgebra homológica; Daniel Kan definió las **adjunciones** (*adjunctions*, [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)) en 1958; y en los años sesenta William Lawvere propuso hacer lógica y conjuntos con categorías.

*Diagrama: **De dónde sale cada palabra.** Arriba, la línea de tiempo: el trabajo de 1945 sobre lo natural, el álgebra homológica de Grothendieck, las adjunciones de Kan y la lógica categórica de Lawvere. Abajo, los tres escalones en el orden en que se necesitan: primero la categoría, sobre ella el funtor y sobre este la transformación natural, que era lo que se quería definir.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-1))

Hoy las categorías son también una herramienta de ingeniería: la biblioteca mathlib del asistente de demostración (*proof assistant*) Lean tiene una clase `Category` sobre la que se escriben miles de teoremas; Haskell tiene `Control.Category` en su biblioteca base; Catlab.jl modela en Julia sistemas compuestos con categorías, y CQL (*Categorical Query Language*, lenguaje de consultas categórico) trata la migración de datos entre esquemas de bases de datos como funtores. Ojo al leer código: mathlib escribe la composición al revés que este curso, `f ≫ g` para «primero $f$, después $g$».

## La definición: objetos, morfismos, composición asociativa e identidades

**Definición 1.1** (categoría). Una **categoría** $\mathcal C$ consta de:

1. una clase $\operatorname{Ob}\mathcal C$ de **objetos** (*objects*);
2. para cada par de objetos $A,B$, una colección $\operatorname{Hom}_{\mathcal C}(A,B)$ de **morfismos** (*morphisms*) o **flechas** (*arrows*), que se escriben $f:A\to B$; $A$ es el **dominio** (*domain*) de $f$ y $B$ su **codominio** (*codomain*), y cada flecha tiene un solo dominio y un solo codominio;
3. una **composición** (*composition*): si $f:A\to B$ y $g:B\to C$, una flecha $g\circ f:A\to C$ («primero $f$, después $g$»);
4. para cada objeto $A$, una **identidad** (*identity*) $\operatorname{id}_A:A\to A$.

Deben cumplirse dos leyes. **Asociatividad**: si $f:A\to B$, $g:B\to C$ y $h:C\to D$,

$$
h\circ(g\circ f)=(h\circ g)\circ f.\tag{1.1}
$$

**Identidad**: para toda $f:A\to B$,

$$
f\circ\operatorname{id}_A=f=\operatorname{id}_B\circ f.\tag{1.2}
$$

Tres cosas que la definición **no** dice. No dice que los objetos tengan elementos, ni que las flechas sean funciones, ni que $g\circ f$ se calcule de alguna manera: solo que existe, con los extremos correctos, y que las dos leyes se cumplen. Y la composición solo está definida cuando el codominio de la primera flecha es el dominio de la segunda; $f\circ g$ puede no existir aunque $g\circ f$ exista.

Por la asociatividad [(1.1)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-asoc) se escribe $h\circ g\circ f$ sin paréntesis. Un **diagrama** de objetos y flechas **conmuta** (*commutes*) si dos caminos cualesquiera entre los mismos objetos dan la misma flecha al componer.

*Diagrama: **Las piezas de una categoría, sobre el triángulo.** Tres objetos, las flechas $f$, $g$ y $h=g\circ f$ (la composición, que cierra el triángulo y hace que conmute) y los tres lazos de identidad. Debajo, las dos leyes: asociatividad e identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-2))

**Proposición 1.2** (la identidad es única). En una categoría cada objeto $A$ tiene una sola identidad: si $e:A\to A$ cumple $f\circ e=f$ para toda flecha $f$ que sale de $A$ y $e\circ g=g$ para toda flecha $g$ que llega a $A$, entonces $e=\operatorname{id}_A$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-id-unica).** Por la propiedad de $e$ aplicada a la flecha $g=\operatorname{id}_A$, que llega a $A$: $e\circ\operatorname{id}_A=\operatorname{id}_A$. Por la ley [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad) aplicada a $f=e$: $e\circ\operatorname{id}_A=e$. Luego $e=\operatorname{id}_A$. $\blacksquare$

∎

Por eso basta con dar los objetos, las flechas y la composición: las identidades, si existen, están determinadas.

**Ejemplo 1.3** (el triángulo 𝒯). El **triángulo** $\mathcal T$ tiene objetos $A,B,C$, flechas $f:A\to B$, $g:B\to C$ y $h=g\circ f:A\to C$, y las tres identidades: 3 objetos y 6 flechas. Los pares componibles sin identidades se reducen a uno, $(g,f)$, y la asociatividad solo involucra ternas con alguna identidad, que se cumplen por [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad).

**Observación 1.4** (La galería). **El triángulo $\mathcal T$** (entra aquí; vuelve en los [caps. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), [3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) y [7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) es la categoría más pequeña donde una composición dice algo: $g\circ f$ es una flecha con nombre propio, $h$.

Un contraejemplo: tres puntos con solo $f:A\to B$ y $g:B\to C$ y las identidades **no** forman una categoría, porque falta $g\circ f$. No es un defecto del dibujo: es una flecha que la definición exige.

> **Laboratorio interactivo: El constructor de categorías: dibuja objetos y flechas, define las composiciones y mira qué falta**
>
> Elige un punto de partida y agrega objetos y flechas. Para cada par de flechas componibles, la tabla pide decir cuál es su composición (las identidades se componen solas). La lectura dice si ya es una categoría y, si no, qué composiciones faltan o qué terna incumple la asociatividad. El laboratorio arranca en el triángulo $\mathcal T$: 3 objetos y 6 flechas.
>
> Arrastra los objetos. Elige abajo la composición g∘f (primero f, después g) de cada par componible.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-1

El mismo procedimiento sirve para cualquier categoría finita, y se puede escribir como un algoritmo.

*Diagrama: **Verificar una categoría finita.** Primero los extremos, después que toda pareja componible tenga composición con los extremos correctos, luego las identidades y al final la asociatividad en cada terna encadenada. El primer fallo que aparece es el diagnóstico.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-3))

## Las grandes: Set, Grp, Ring, Top, Vect_K y las funciones continuas, lineales y homomorfismos

Las categorías de estructuras matemáticas se obtienen casi todas con la misma receta.

**Proposición 1.5** (conjuntos con estructura). Sea una clase de «conjuntos con estructura» y, para cada par de ellos, un conjunto de funciones **admisibles** tales que (i) la función identidad de cada uno es admisible y (ii) la composición de dos admisibles es admisible. Entonces esos objetos y esas funciones, con la composición de funciones, forman una categoría.

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-estructuradas).** La composición está definida y da flechas de la clase por (ii); las identidades están por (i). La asociatividad y la identidad son las de la composición de funciones: para todo $x$, $(h\circ(g\circ f))(x)=h(g(f(x)))=((h\circ g)\circ f)(x)$, y $f(\operatorname{id}(x))=f(x)=\operatorname{id}(f(x))$. $\blacksquare$

∎

Así que solo hay que comprobar, en cada caso, los puntos (i) y (ii).

| Categoría | Objetos | Flechas |
|---|---|---|
| $\mathbf{Set}$ | conjuntos | funciones |
| $\mathbf{Grp}$ | grupos | homomorfismos |
| $\mathbf{Ab}$ | grupos abelianos | homomorfismos |
| $\mathbf{Ring}$ | anillos con $1$ | homomorfismos que conservan $1$ |
| $\mathbf{Top}$ | espacios topológicos | funciones continuas |
| $\mathbf{Vect}_K$ | espacios sobre $K$ | funciones lineales |

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-estructuradas).** **Los casos de la tabla.** $\mathbf{Set}$: no hay condición. $\mathbf{Grp}$ (y $\mathbf{Ab}$, con los mismos homomorfismos): la identidad respeta la operación, y $(g\circ f)(xy)=g(f(x)f(y))=(g\circ f)(x)\,(g\circ f)(y)$. $\mathbf{Ring}$: además de eso para la suma y el producto, $(g\circ f)(1)=g(1)=1$. $\mathbf{Vect}_K$: $(g\circ f)(\lambda x+y)=g(\lambda f(x)+f(y))=\lambda(g\circ f)(x)+(g\circ f)(y)$. $\mathbf{Top}$: la identidad es continua, y si $U$ es abierto, $(g\circ f)^{-1}(U)=f^{-1}(g^{-1}(U))$ es abierto porque $g^{-1}(U)$ lo es. $\blacksquare$

∎

Fíjate en que la flecha **incluye** su codominio: la inclusión $\mathbb N\to\mathbb Z$ y la identidad de $\mathbb N$ tienen la misma tabla de valores y son flechas distintas. Fíjate también en la condición del $1$ en $\mathbf{Ring}$: sin ella, la función constante $0$ sería un homomorfismo y la categoría cambiaría (se ve en el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). El anillo cero, donde $1=0$, es un objeto de $\mathbf{Ring}$.

La cuarta categoría que acompaña todo el curso viene de la programación.

**Definición 1.6** (la categoría Tip). $\mathbf{Tip}$ es la categoría cuyos objetos son los **tipos** (*types*) de un lenguaje funcional y cuyas flechas $A\to B$ son las funciones **totales y puras** (*total*, *pure*: terminan para toda entrada y no hacen nada más que devolver un valor) de tipo $A\to B$. Dos flechas son iguales si devuelven lo mismo en cada entrada. La composición es la de funciones y la identidad es `id`.

Las funciones totales y puras cumplen (i) y (ii): `id` es total y pura, y la composición `g . f` de dos totales y puras también. Con tipos reales de Haskell hay un matiz: existen programas que no terminan (se denotan $\bot$), y con ellos y con la función `seq` se pueden distinguir funciones que aquí deberían ser iguales. Por eso en $\mathbf{Tip}$ se ignoran (el [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) vuelve a ello). Hay, por ejemplo, exactamente 4 flechas de `Bool` a `Bool`: la identidad, la negación y las dos constantes.

Los tipos parecen conjuntos y $\mathbf{Tip}$ se parece a una parte de $\mathbf{Set}$, pero no la tomamos como tal: solo tiene las funciones que se pueden programar. Los tipos algebraicos están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html).

*Diagrama: **Los cuatro mundos.** Conjuntos, grupos, espacios topológicos y tipos, con lo que es un objeto, lo que es una flecha y un ejemplo de composición en cada uno. Son los cuatro que se comparan a lo largo del curso: lo que cambia es la condición que se pide a las flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-4))

Una observación que da el tono del curso: **los elementos se recuperan con flechas**. En $\mathbf{Set}$, dar un elemento de $X$ es dar una función desde un conjunto de un punto $1=\{\ast\}$. En $\mathbf{Grp}$, dar un elemento $x\in G$ es dar el homomorfismo $\mathbb Z\to G$ con $1\mapsto x$, porque ese homomorfismo queda determinado por $x$ (manda $n\mapsto x^n$; ver [homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)). En $\mathbf{Top}$, un punto es una función continua desde el espacio de un punto. Una estructura se conoce por sus flechas.

## Las pequeñas: un orden parcial es una categoría y un monoide es una categoría con un objeto (los órdenes están en Lógica y conjuntos)

No todas las categorías son catálogos de estructuras. Una sola estructura puede **ser** una categoría.

### Un monoide es una categoría de un objeto

Un **monoide** (*monoid*) es un conjunto $M$ con una operación asociativa y un elemento neutro $e$. No se piden inversos: $(\mathbb N,+,0)$ es un monoide, y también las palabras sobre un alfabeto con la concatenación.

**Proposición 1.7** (monoides y categorías de un objeto). Dar un monoide $(M,\cdot,e)$ es lo mismo que dar una categoría con un solo objeto $\ast$ (con $\operatorname{Hom}(\ast,\ast)$ un conjunto): las flechas son los elementos de $M$, la composición es $x\circ y=x\cdot y$ y la identidad es $e$.

**Demostración · [Proposición 1.7](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-monoide).** De monoide a categoría: hay un solo objeto, así que toda pareja de flechas es componible, y $x\circ y=x\cdot y$ cae en $\operatorname{Hom}(\ast,\ast)=M$. La asociatividad y la identidad de la categoría son literalmente las del monoide. De categoría a monoide: si $\operatorname{Ob}=\{\ast\}$, la composición es una operación en $M=\operatorname{Hom}(\ast,\ast)$, asociativa por [(1.1)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-asoc) y con neutro $\operatorname{id}_\ast$ por [(1.2)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-unidad). Las dos construcciones se deshacen una a otra: cada una guarda el mismo conjunto, la misma operación y el mismo neutro. $\blacksquare$

∎

Un grupo $G$ es un monoide donde todo elemento tiene inverso; la categoría de un objeto que le corresponde se escribe $\mathbf BG$. En $\mathbf BG$ toda flecha es un isomorfismo, porque tiene una flecha inversa (los isomorfismos se estudian en el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). Los grupos se repasan en [Grupos](https://aaramirez.github.io/mate-algebra/01-grupos.html).

**Observación 1.8** (La galería). **Un grupo como categoría $\mathbf BG$** (entra aquí; vuelve en los [caps. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html), donde sus funtores a $\mathbf{Set}$ son las acciones, y [7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), donde el teorema de Cayley resulta ser un caso de Yoneda) es un solo objeto $\ast$ con una flecha por elemento del grupo.

*Diagrama: **Un monoide, dos dibujos.** Arriba, la tabla de multiplicar de $\mathbb Z/3$; debajo, la categoría de un objeto que le corresponde: los elementos son lazos sobre $\ast$, el neutro es la identidad y componer dos lazos es mirar la casilla de la tabla.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-5))

> **Laboratorio interactivo: La tabla de composición: llena la tabla de un monoide de tres elementos y mira cómo se vuelve una categoría de un objeto**
>
> Los elementos son $1$, $a$ y $b$, con $1$ neutro; tú decides los cuatro productos $aa$, $ab$, $ba$ y $bb$. La lectura comprueba la asociatividad en las 27 ternas, señala la primera que falla y, cuando hay categoría, dice si además es un grupo. El laboratorio arranca en $\mathbb Z/3$.
>
> Fila ∘ columna. La fila y la columna de 1 están fijas porque 1 es la identidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-2

**Observación 1.9** (La galería). **Los monoides de tres elementos $\{1,a,b\}$** (entran aquí; vuelven en el [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), con Cayley): de las $3^4=81$ tablas posibles con $1$ neutro, **11** son asociativas, y salvo cambiar los nombres de $a$ y $b$ quedan **7** monoides distintos. El único grupo es $\mathbb Z/3$.

### Un orden es una categoría con a lo sumo una flecha entre dos objetos

Un **preorden** (*preorder*) es una relación $\le$ reflexiva y transitiva; si además $x\le y$ y $y\le x$ obligan $x=y$, es un **orden parcial** (*partial order*). Los órdenes están en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html).

**Proposición 1.10** (preórdenes y categorías delgadas). Una categoría es **delgada** (*thin*) si cada $\operatorname{Hom}(x,y)$ tiene a lo sumo un elemento. Dar un preorden sobre un conjunto $P$ es lo mismo que dar una categoría delgada con conjunto de objetos $P$: hay flecha $x\to y$ exactamente cuando $x\le y$.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-preorden).** Dado el preorden, hay a lo sumo una flecha por par, así que la composición no tiene nada que elegir: de $x\le y$ y $y\le z$ sale $x\le z$ (transitividad), que es la única flecha posible $x\to z$; la reflexividad da las identidades. Las dos leyes de la categoría se cumplen solas, porque ambos miembros son flechas con los mismos extremos y solo hay una. Al revés, dada la categoría delgada, defina $x\le y$ si $\operatorname{Hom}(x,y)\ne\varnothing$: las identidades dan reflexividad y la composición da transitividad. Las dos construcciones son inversas. $\blacksquare$

∎

Un orden parcial es entonces una categoría delgada en la que dos objetos distintos no tienen flechas en ambos sentidos.

**Ejemplo 1.11** (los divisores de 12). $\operatorname{Div}(12)$ tiene por objetos $1,2,3,4,6,12$ y una flecha $a\to b$ si $a\mid b$. Con las identidades son **18 flechas**. El diagrama de Hasse (*Hasse diagram*) dibuja solo las 7 relaciones que no se deducen de otras: $1$–$2$, $1$–$3$, $2$–$4$, $2$–$6$, $3$–$6$, $4$–$12$ y $6$–$12$. Las $18-6-7=5$ restantes, como $1\to12$, existen como composiciones.

**Observación 1.12** (La galería). **$\operatorname{Div}(12)$** (entra aquí; vuelve en los [caps. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), [5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html), donde el producto es el máximo común divisor, y [8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)) es la categoría donde casi todo se calcula a mano.

*Diagrama: **El dibujo y la categoría.** A la izquierda, el diagrama de Hasse de $\operatorname{Div}(12)$, con 7 aristas. A la derecha, todas las flechas entre objetos distintos: las 7 de Hasse y las 5 que aporta la composición. Con las 6 identidades son 18.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-6))

> **Laboratorio interactivo: El orden como categoría: dibuja un diagrama de Hasse y mira las flechas implícitas que agrega la transitividad**
>
> Toca un elemento y después otro para poner o quitar la arista «el primero es menor que el segundo». El laboratorio calcula la clausura reflexiva y transitiva y dibuja las flechas que la composición obliga a tener. El laboratorio arranca en $\operatorname{Div}(12)$: 6 objetos y 18 flechas.
>
> Toca un elemento y después otro: pone (o quita) la arista «el primero es menor que el segundo». Lo menor va abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-3

La práctica siguiente lo hace en código, en un módulo que los demás capítulos reutilizan.

### Práctica (en la terminal): Categorías finitas en Python: verificar y romper una categoría

Crea la carpeta del curso, con su entorno virtual, y guarda en ella `catfin.py`.

```
# Windows
mkdir $HOME\categorias
cd $HOME\categorias
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install numpy

# macOS y Linux
mkdir -p ~/categorias
cd ~/categorias
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy
```

En Windows, si PowerShell no deja activar el entorno, ejecuta antes `Set-ExecutionPolicy -Scope Process RemoteSigned`. Guarda este archivo como `catfin.py` en la carpeta:

```
"""Categorías finitas con diccionarios. Módulo del curso «Teoría de categorías» (lo crea el capítulo 1)."""
from itertools import product

class Categoria:
    """flechas: {nombre: (dominio, codominio)}; comp: {(g, f): g∘f}. Las identidades se llaman id_A y se agregan solas."""

    def __init__(self, objetos, flechas, comp):
        self.objetos = list(objetos)
        self.flechas = {f"id_{a}": (a, a) for a in self.objetos}
        self.flechas.update(flechas)
        self.comp = dict(comp)
        for f, (a, b) in self.flechas.items():
            self.comp.setdefault((f, f"id_{a}"), f)
            self.comp.setdefault((f"id_{b}", f), f)

    def dom(self, f):
        return self.flechas[f][0]

    def cod(self, f):
        return self.flechas[f][1]

    def hom(self, a, b):
        return [f for f, (x, y) in self.flechas.items() if (x, y) == (a, b)]

    def componibles(self):
        return [(g, f) for g, f in product(self.flechas, repeat=2) if self.dom(g) == self.cod(f)]

def verificar(c):
    """Devuelve la lista de fallos; vacía si es una categoría."""
    fallos = []
    for g, f in c.componibles():
        h = c.comp.get((g, f))
        if h is None:
            fallos.append(f"falta {g}∘{f}")
        elif c.flechas[h] != (c.dom(f), c.cod(g)):
            fallos.append(f"{g}∘{f} = {h} tiene mal los extremos")
    for f, (a, b) in c.flechas.items():
        if c.comp.get((f, f"id_{a}")) != f or c.comp.get((f"id_{b}", f)) != f:
            fallos.append(f"la identidad falla en {f}")
    if fallos:
        return fallos
    for h, g in c.componibles():
        for f in c.flechas:
            if c.cod(f) == c.dom(g) and c.comp[c.comp[h, g], f] != c.comp[h, c.comp[g, f]]:
                fallos.append(f"({h}∘{g})∘{f} ≠ {h}∘({g}∘{f})")
    return fallos

def triangulo():
    return Categoria("ABC", {"f": ("A", "B"), "g": ("B", "C"), "h": ("A", "C")}, {("g", "f"): "h"})

def orden(elementos, menor):
    """El orden parcial como categoría: una flecha a→b si menor(a, b)."""
    el = list(elementos)
    fl = {f"{a}→{b}": (a, b) for a in el for b in el if a != b and menor(a, b)}
    nombre = lambda a, b: f"id_{a}" if a == b else f"{a}→{b}"
    comp = {(nombre(b, c), nombre(a, b)): nombre(a, c)
            for a in el for b in el for c in el if menor(a, b) and menor(b, c)}
    return Categoria(el, fl, comp)

def divisores(n):
    return orden([d for d in range(1, n + 1) if n % d == 0], lambda a, b: b % a == 0)

def monoide(elementos, op, neutro):
    """El monoide como categoría de un objeto «*». El neutro es la identidad id_*."""
    nombre = lambda x: "id_*" if x == neutro else str(x)
    fl = {str(x): ("*", "*") for x in elementos if x != neutro}
    return Categoria("*", fl, {(nombre(x), nombre(y)): nombre(op(x, y)) for x in elementos for y in elementos})

if __name__ == "__main__":
    import sys
    sys.stdout.reconfigure(encoding="utf-8")
    for nombre, c in [("triángulo", triangulo()), ("divisores de 12", divisores(12)),
                      ("Z/3", monoide(range(3), lambda x, y: (x + y) % 3, 0))]:
        print(f"{nombre}: {len(c.objetos)} objetos, {len(c.flechas)} flechas, fallos: {verificar(c)}")
    roto = triangulo()
    del roto.comp["g", "f"]
    print("sin g∘f:", verificar(roto))
```

El archivo tiene tres partes. La clase `Categoria` guarda objetos, flechas con sus extremos y la tabla de composición, y agrega sola las identidades. La función `verificar` recorre los pares componibles, las identidades y las ternas, en el orden del diagrama de flujo, y devuelve la lista de fallos. Las funciones `triangulo`, `orden`, `divisores` y `monoide` construyen las categorías de este capítulo. Ejecútalo:

```
python catfin.py
```

1. Comprueba que salen 3, 6 y 1 objetos, con 6, 18 y 3 flechas, y ningún fallo; la última línea dice `sin g∘f: ['falta g∘f']`.
2. Abre Python (`python`) y rompe otra composición: `from catfin import *`, luego `c = divisores(12)`, `del c.comp["2→4", "1→2"]` y `verificar(c)`.
3. Ahora rompe la asociatividad sin borrar nada: `z = monoide(range(3), lambda x, y: (x + y) % 3, 0)`, después `z.comp["1", "1"] = "1"` y `verificar(z)`.

El programa fija la codificación de salida y puedes redirigirlo a un archivo.

**Qué observar:** el paso 2 devuelve exactamente `['falta 2→4∘1→2']`, la composición que quitaste. El paso 3 no borra nada y aun así devuelve cuatro ternas que incumplen la asociatividad, por ejemplo `(1∘1)∘2 ≠ 1∘(1∘2)`: una tabla completa y bien tipada puede no ser una categoría.

## Categorías de relaciones, de matrices y de caminos en un grafo

En las categorías que siguen las flechas **no son funciones**, y aun así se componen.

### Relaciones

Una **relación** (*relation*) de $A$ a $B$ es un subconjunto $R\subseteq A\times B$; se escribe $a\,R\,b$ (ver [relaciones](https://aaramirez.github.io/mate-logica-y-conjuntos/05-producto-cartesiano-y-relaciones.html)).

**Definición 1.13** (la categoría Rel). $\mathbf{Rel}$ tiene por objetos los conjuntos y por flechas $A\to B$ las relaciones de $A$ a $B$. Si $R:A\to B$ y $S:B\to C$, entonces $S\circ R=\{(a,c): \text{existe } b\in B \text{ con } a\,R\,b \text{ y } b\,S\,c\}$; la identidad de $A$ es la diagonal $\{(a,a)\}$.

**Proposición 1.14** (Rel es una categoría). La composición de relaciones es asociativa y la diagonal es su identidad.

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-rel-cat).** Sean $R:A\to B$, $S:B\to C$ y $T:C\to D$. Tanto $(a,d)\in T\circ(S\circ R)$ como $(a,d)\in(T\circ S)\circ R$ equivalen a «existen $b\in B$ y $c\in C$ con $a\,R\,b$, $b\,S\,c$ y $c\,T\,d$»: en un lado se agrupa primero el $b$ y en el otro el $c$, y el orden de dos «existe» no importa. Para la identidad, $(a,b)\in R\circ\Delta_A$ quiere decir que hay $a'$ con $a=a'$ y $a'\,R\,b$, o sea $a\,R\,b$; igual por el otro lado. $\blacksquare$

∎

Toda función da una relación (su gráfica), y la gráfica de $g\circ f$ es la composición de las gráficas, así que $\mathbf{Set}$ vive dentro de $\mathbf{Rel}$. Pero $\mathbf{Rel}$ tiene más: cada relación $R:A\to B$ tiene una **recíproca** (*converse*) $R^{-1}:B\to A$, aunque $R$ no sea una biyección. No es una inversa: $R^{-1}\circ R$ puede no ser la identidad.

### Matrices

**Definición 1.15** (la categoría Mat_K). $\mathbf{Mat}_K$ tiene por objetos los números $0,1,2,\dots$ y por flechas $n\to m$ las matrices de $m$ filas y $n$ columnas con entradas en el cuerpo $K$. La composición $B\circ A$ es el producto de matrices $BA$ y la identidad de $n$ es $I_n$.

La asociatividad y la identidad son las del producto de matrices. Aquí los objetos no son conjuntos de nada: son tamaños. Que $\mathbf{Mat}_K$ sea «la misma» categoría que la de los espacios de dimensión finita se precisa en el [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

*Diagrama: **Componer sin funciones.** Arriba, dos relaciones encadenadas: hay flecha de $a$ a $c$ si existe algún punto intermedio. Abajo, matrices: la composición de $2\to 3$ con $3\to 2$ es el producto, una matriz $2\times2$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-7))

### Caminos en un grafo

Un **grafo dirigido** (*directed graph*) tiene vértices y aristas $u\to v$, con lazos y aristas múltiples permitidos. No es una categoría: faltan las composiciones. La manera más barata de convertirlo en una es inventarlas como **caminos**.

**Definición 1.16** (categoría libre sobre un grafo). Los objetos son los vértices; las flechas $u\to v$ son los **caminos** (*paths*) finitos de aristas de $u$ a $v$, incluido el camino vacío de cada vértice. La composición es la concatenación: si $p$ va de $u$ a $v$ y $q$ de $v$ a $w$, entonces $q\circ p$ recorre $p$ y luego $q$. La identidad de $v$ es el camino vacío.

**Proposición 1.17** (la categoría libre es una categoría). Con la concatenación y los caminos vacíos, los caminos de un grafo forman una categoría.

**Demostración · [Proposición 1.17](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-libre-cat).** Un camino de $u$ a $v$ es una sucesión $(a_1,\dots,a_k)$ de aristas donde el final de cada una es el principio de la siguiente, con $a_1$ desde $u$ y $a_k$ hasta $v$. Concatenar dos caminos que encajan vuelve a dar un camino. La concatenación de sucesiones es asociativa, y concatenar con la sucesión vacía no cambia nada. $\blacksquare$

∎

**Ejemplo 1.18** (el grafo Q). $Q$ tiene vértices $1,2,3$ y aristas $a:1\to2$, $b:2\to3$, $c:1\to3$. Sus caminos son los 3 vacíos, $a$, $b$, $c$ y $b\circ a$: **7** flechas. Ojo: $c$ y $b\circ a$ van de $1$ a $3$ y son flechas **distintas**, porque en una categoría libre no se identifica nada.

**Proposición 1.19** (contar caminos). Sea $M$ la **matriz de adyacencia** (*adjacency matrix*) del grafo, con $M_{uv}$ el número de aristas $u\to v$. El número de caminos de longitud $n$ de $u$ a $v$ es $(M^n)_{uv}$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-conteo).** Inducción en $n$. Para $n=0$, $M^0=I$: un camino vacío de $u$ a $u$ y ninguno entre vértices distintos. Un camino de longitud $n+1$ de $u$ a $v$ es un camino de longitud $n$ de $u$ a algún $w$ seguido de una arista $w\to v$, de manera única; luego el número es $\sum_w(M^n)_{uw}M_{wv}=(M^{n+1})_{uv}$. $\blacksquare$

∎

**Observación 1.20** (La galería). **El grafo $Q$** (entra aquí; vuelve en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) tiene 7 caminos. Si se le añade la arista $d:3\to1$, aparece un ciclo y hay infinitos: por longitud $0,1,2,\dots,8$ hay $3,4,5,7,9,12,16,21,28$.

*Diagrama: **De grafo a categoría.** Arriba, el grafo $Q$ con sus 3 aristas y, junto a él, las 7 flechas de la categoría libre, donde $c$ y $b\circ a$ siguen siendo distintas. Debajo, el número de caminos por longitud cuando se cierra el ciclo con $d$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-8))

> **Laboratorio interactivo: Caminos en un grafo: elige un grafo dirigido y mira la categoría libre que genera**
>
> Elige el grafo y construye un camino tocando aristas, una tras otra. La lectura escribe el camino como composición, cuenta cuántos caminos hay de cada longitud y dice si la categoría libre es finita. El laboratorio arranca en $Q$, con sus 7 caminos.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-4

## Construcciones: la categoría opuesta, el producto de categorías y las categorías coma

Dadas categorías, hay recetas para fabricar otras.

### La opuesta

**Definición 1.21** (categoría opuesta). La **categoría opuesta** (*opposite category*) $\mathcal C^{op}$ tiene los mismos objetos y $\operatorname{Hom}_{\mathcal C^{op}}(A,B)=\operatorname{Hom}_{\mathcal C}(B,A)$. Si $f:B\to A$ en $\mathcal C$, escribimos $f^{op}:A\to B$. La composición es

$$
f^{op}\circ g^{op}=(g\circ f)^{op},\tag{1.3}
$$

con $\operatorname{id}_A^{op}$ como identidad.

**Proposición 1.22** (la opuesta es una categoría). $\mathcal C^{op}$ es una categoría y $(\mathcal C^{op})^{op}=\mathcal C$.

**Demostración · [Proposición 1.22](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-op-cat).** Los extremos cuadran: con $f:A\to B$ y $g:B\to C$ en $\mathcal C$, $g^{op}:C\to B$ y $f^{op}:B\to A$, así que $f^{op}\circ g^{op}:C\to A$, igual que $(g\circ f)^{op}$. Asociatividad: por [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op) aplicada dos veces, $f^{op}\circ(g^{op}\circ h^{op})=((h\circ g)\circ f)^{op}$ y $(f^{op}\circ g^{op})\circ h^{op}=(h\circ(g\circ f))^{op}$, iguales por la asociatividad de $\mathcal C$. Identidad: $f^{op}\circ\operatorname{id}_B^{op}=(\operatorname{id}_B\circ f)^{op}=f^{op}$, e igual por el otro lado. Voltear dos veces devuelve objetos, flechas y composición originales. $\blacksquare$

∎

No se invierte ninguna función: $f^{op}$ es la misma $f$, leída al revés. Si $\mathcal C$ es un preorden, $\mathcal C^{op}$ es el orden contrario; en $\operatorname{Div}(12)^{op}$ hay flecha $x\to y$ cuando $y\mid x$. Para un monoide, $(\mathbf BM)^{op}$ es el monoide con el producto $x\ast y=yx$.

### El producto

**Definición 1.23** (producto de categorías). $\mathcal C\times\mathcal D$ tiene por objetos los pares $(C,D)$ y por flechas $(C,D)\to(C',D')$ los pares $(f,g)$ con $f:C\to C'$ y $g:D\to D'$. Se compone componente a componente: $(f',g')\circ(f,g)=(f'\circ f,\ g'\circ g)$, con identidad $(\operatorname{id}_C,\operatorname{id}_D)$.

Las leyes se cumplen porque cada componente las cumple. Contar es fácil: $\mathcal T\times\mathcal T$ tiene $3\cdot3=9$ objetos y $6\cdot6=36$ flechas. Y $\operatorname{Div}(12)$ es el producto de la cadena $\{1,2,4\}$ por la cadena $\{1,3\}$: la flecha $(d,e)\to(d',e')$ existe si $d\mid d'$ y $e\mid e'$, y corresponde a $d\,e\mid d'e'$, porque $12=4\cdot3$ con $4$ y $3$ coprimos. Se cuentan $6\cdot3=18$ flechas, las de antes.

### Categorías coma

Fijado un objeto $X$, las flechas que llegan a $X$ forman una categoría.

**Definición 1.24** (categoría rebanada). La **categoría rebanada** (*slice category*) $\mathcal C/X$ tiene por objetos las flechas $u:A\to X$, y por flechas de $u$ a $v:B\to X$ las $k:A\to B$ de $\mathcal C$ con $v\circ k=u$. Se componen como en $\mathcal C$. La **categoría bajo $X$** (*coslice category*) $X/\mathcal C$ es la misma idea con las flechas que salen de $X$: los objetos son $u:X\to A$ y las flechas $k:A\to B$ con $k\circ u=v$. En rigor, cada flecha es la terna $(k,u,v)$, para que tenga un solo dominio.

**Proposición 1.25** (la rebanada es una categoría). $\mathcal C/X$ es una categoría.

**Demostración · [Proposición 1.25](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-rebanada-cat).** Si $k:u\to v$ y $l:v\to w$ (con $w:C\to X$), entonces $w\circ(l\circ k)=(w\circ l)\circ k=v\circ k=u$, así que $l\circ k:u\to w$. La identidad $\operatorname{id}_A$ cumple $u\circ\operatorname{id}_A=u$, luego es flecha de $u$ a $u$. Asociatividad e identidad son las de $\mathcal C$. $\blacksquare$

∎

En $\mathbf{Set}/I$, un objeto es un conjunto $A$ repartido en «cajones» indexados por $I$ (la fibra $u^{-1}(i)$): equivale a una familia de conjuntos indexada por $I$. En $1/\mathbf{Set}$ los objetos son los **conjuntos con un punto marcado**. En un preorden, $\mathcal C/x$ es el conjunto de los elementos que están por debajo de $x$: $\operatorname{Div}(12)/4$ tiene los objetos $1,2,4$ y 6 flechas. Y $\mathcal T/C$ tiene tres objetos ($h$, $g$ e $\operatorname{id}_C$) y 6 flechas: las tres identidades, $f:h\to g$, $g:g\to\operatorname{id}_C$ y $h:h\to\operatorname{id}_C$.

La forma general es la **categoría coma** (*comma category*) $(F\downarrow G)$, que usa dos funtores $F:\mathcal A\to\mathcal C$ y $G:\mathcal B\to\mathcal C$ (un **funtor** asigna objetos y flechas respetando composición e identidades; [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): los objetos son ternas $(A,B,u:FA\to GB)$ y las flechas, pares $(a,b)$ con $u'\circ Fa=Gb\circ u$, que se componen par a par. La rebanada es el caso en que $F$ es la identidad y $G$ elige el objeto $X$.

*Diagrama: **Tres construcciones.** Arriba, la opuesta del triángulo: las mismas tres flechas, al revés. En el centro, el producto de dos cadenas, que es $\operatorname{Div}(12)$. Abajo, un objeto de la rebanada es una flecha a $X$ y una flecha entre dos objetos es un triángulo que conmuta.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-9))

> **Laboratorio interactivo: Dar vuelta las flechas: aplica «opuesta» a cualquier categoría dibujada y mira qué se convierte en qué**
>
> Elige una categoría y aprieta «Dar vuelta». Cada flecha cambia de sentido (y de nombre, si lo lleva escrito), y la lectura traduce cada composición a la de la opuesta, con la regla [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op). Toca un objeto para ver qué flechas salen y llegan, antes y después.
>
> Toca un objeto para ver qué flechas salen y llegan. Las identidades no se dibujan.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-lab-5

## Tamaño: categorías pequeñas, localmente pequeñas y grandes

$\mathbf{Set}$ tiene por objetos «todos los conjuntos», y esa colección no es un conjunto.

**Proposición 1.26** (no hay un conjunto de todos los conjuntos). No existe un conjunto $U$ cuyos elementos sean todos los conjuntos.

**Demostración · [Proposición 1.26](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-no-conjunto).** Si existiera, cada subconjunto de $U$ sería un conjunto y por lo tanto un elemento de $U$: $\mathcal P(U)\subseteq U$. La inclusión sería una función inyectiva $\mathcal P(U)\to U$, que contradice el teorema de Cantor ($\lvert\mathcal P(U)\rvert>\lvert U\rvert$). $\blacksquare$

∎

Por eso se habla de **clases** (*classes*), colecciones definidas por una propiedad que no siempre son conjuntos; las paradojas que obligan a distinguirlas están en [Paradojas y los axiomas de Zermelo-Fraenkel](https://aaramirez.github.io/mate-logica-y-conjuntos/11-paradojas-y-zfc.html). Otra salida, equivalente para nuestros fines, es fijar un **universo** (*universe*) de Grothendieck y llamar «pequeño» a lo que está dentro.

**Definición 1.27** (tamaño de una categoría). $\mathcal C$ es **pequeña** (*small*) si $\operatorname{Ob}\mathcal C$ es un conjunto y cada $\operatorname{Hom}(A,B)$ es un conjunto; es **localmente pequeña** (*locally small*) si cada $\operatorname{Hom}(A,B)$ es un conjunto, aunque los objetos formen una clase; y es **grande** (*large*) si no es pequeña.

| Categoría | Pequeña | Localmente pequeña |
|---|---|---|
| $\mathcal T$, $\operatorname{Div}(12)$, $\mathbf BG$, la libre sobre $Q$ | sí | sí |
| $\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Ring}$, $\mathbf{Top}$, $\mathbf{Vect}_K$, $\mathbf{Rel}$ | no | sí |
| $\mathbf{Mat}_K$ | sí | sí |
| $\mathbf{Tip}$ | sí, si los tipos forman un conjunto | sí |

$\mathbf{Set}$ es localmente pequeña porque las funciones $A\to B$ son un subconjunto de $\mathcal P(A\times B)$. Y es grande por [Proposición 1.26](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#cat01-no-conjunto). En este curso, salvo que se diga otra cosa, las categorías son localmente pequeñas. El tamaño importa cuando se arman categorías de categorías ($\mathbf{Cat}$, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)), en Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) y en el teorema del funtor adjunto ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)).

*Diagrama: **Tres tamaños.** Las categorías pequeñas están dentro de las localmente pequeñas, y éstas dentro de todas; las grandes siguen siendo localmente pequeñas. Los ejemplos del capítulo colocados en su sitio; fuera del recuadro azul quedan las categorías en las que algún Hom ya es una clase.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#01-diagrama-10))

> **En la práctica.** Un sistema de tipos, una base de datos o una tubería de datos (*data pipeline*) son categorías en potencia: los tipos o tablas son objetos, las funciones o claves foráneas (*foreign keys*) son flechas, y el requisito de componer sin ambigüedad es la asociatividad. CQL usa exactamente esta lectura para mover datos entre esquemas, y Catlab.jl para componer modelos. El vocabulario sirve cuando necesitas decir qué operación se puede encadenar con cuál.

## Ejercicios

**Ejercicio 1.1** ★☆☆. ¿Cuántas flechas tiene $\operatorname{Div}(30)$, contando identidades? ¿Y $\mathcal T\times\operatorname{Div}(12)$?

**Pista.** En $\operatorname{Div}(n)$ cuenta, para cada $d$, sus divisores. En el producto multiplica.

**Solución.** $\operatorname{Div}(30)$ tiene los 8 divisores $1,2,3,5,6,10,15,30$; cada divisor con $k$ primos distintos tiene $2^k$ divisores, así que hay $1+3\cdot2+3\cdot4+8=27$ flechas (es $3^3$, porque es el producto de tres cadenas de 2 elementos, cada una con 3 flechas). $\mathcal T\times\operatorname{Div}(12)$ tiene $6\cdot18=108$ flechas.

**Ejercicio 1.2** ★☆☆. Di cuáles de estas colecciones son categorías, con la composición usual: (a) conjuntos y funciones inyectivas; (b) conjuntos y funciones no inyectivas; (c) conjuntos finitos y funciones sobreyectivas; (d) grupos y homomorfismos con núcleo trivial.

**Pista.** Mira la identidad y si la composición se queda dentro.

**Solución.** (a) Sí: la identidad es inyectiva y la composición de inyectivas lo es. (b) No: la identidad de un conjunto es inyectiva, así que un objeto quedaría sin identidad. (c) Sí, por el mismo motivo que (a). (d) Sí: núcleo trivial es lo mismo que inyectivo, así que es el caso (a) restringido a grupos.

**Ejercicio 1.3** ★★☆. Con $\{1,a,b\}$ y $1$ neutro, considera la tabla $aa=b$, $ab=1$, $ba=a$, $bb=a$. Demuestra que no es un monoide.

**Pista.** Prueba la terna $(a,a,a)$.

**Solución.** $(aa)a=ba=a$, pero $a(aa)=ab=1$. Como $a\ne1$, la operación no es asociativa. El laboratorio 2 encuentra 6 ternas que fallan de las 27.

**Ejercicio 1.4** ★★☆. Sean $R=\{(1,a),(1,b),(2,b)\}$ de $\{1,2\}$ a $\{a,b\}$ y $S=\{(a,x),(b,y)\}$ de $\{a,b\}$ a $\{x,y\}$. Calcula $S\circ R$ y demuestra que si $f,g$ son funciones, la gráfica de $g\circ f$ es la composición de las gráficas.

**Pista.** Para la segunda parte, el intermediario $b$ es obligado: $b=f(a)$.

**Solución.** $S\circ R=\{(1,x),(1,y),(2,y)\}$: $1$ llega a $x$ por $a$ y a $y$ por $b$; $2$ solo llega a $y$. Para funciones: $(a,c)$ está en la composición de las gráficas si hay $b$ con $b=f(a)$ y $c=g(b)$; ese $b$ existe y es único, y la condición equivale a $c=g(f(a))$, o sea $(a,c)$ en la gráfica de $g\circ f$.

**Ejercicio 1.5** ★★☆. En $Q$ con la arista $d:3\to1$, escribe la matriz de adyacencia, comprueba que hay 7 caminos de longitud 3 y demuestra que hay infinitos caminos en total.

**Pista.** Calcula $M^3$ y suma sus entradas; para lo segundo busca un ciclo.

**Solución.** Con filas y columnas $1,2,3$: $M=\begin{pmatrix}0&1&1\\0&0&1\\1&0&0\end{pmatrix}$. Entonces $M^3=\begin{pmatrix}1&1&1\\0&1&1\\1&0&1\end{pmatrix}$, cuyas entradas suman $7$. Hay infinitos caminos porque $d\circ c$ es un ciclo $1\to1$ de longitud 2, y sus potencias $(d\circ c)^k$ son caminos de longitud $2k$, todos distintos.

**Ejercicio 1.6** ★★☆. Sea $\mathbf{Ring}$ la categoría de anillos con $1$. Demuestra que $\mathbb Z/\mathbf{Ring}$ tiene los mismos objetos y flechas que $\mathbf{Ring}$, en un sentido que debes precisar.

**Pista.** ¿Cuántos homomorfismos de anillos hay de $\mathbb Z$ en un anillo $R$?

**Solución.** Un homomorfismo $\mathbb Z\to R$ debe mandar $1\mapsto1_R$ y por la suma $n\mapsto n\cdot1_R$, así que hay exactamente uno, $u_R$. Cada objeto de $\mathbb Z/\mathbf{Ring}$ es un par $(R,u_R)$, que se identifica con $R$. Una flecha $k:u_R\to u_S$ es un homomorfismo $k:R\to S$ con $k\circ u_R=u_S$, condición que se cumple sola, porque $k\circ u_R$ es un homomorfismo $\mathbb Z\to S$ y solo hay uno. Objetos y flechas se corresponden uno a uno y la composición es la misma.

**Ejercicio 1.7** ★★★. Sea $\mathcal L$ la categoría libre sobre un grafo $\Gamma$ y $\mathcal C$ una categoría. Da a cada vértice $v$ un objeto $Fv$ y a cada arista $a:u\to v$ una flecha $Fa:Fu\to Fv$. Demuestra que hay **una sola** manera de extender esta asignación a todos los caminos de modo que identidades vayan a identidades y composiciones a composiciones.

**Pista.** Un camino de longitud $k$ es la composición de sus $k$ aristas.

**Solución.** Existencia: define $F$ del camino vacío en $v$ como $\operatorname{id}_{Fv}$, y de $(a_1,\dots,a_k)$ como $Fa_k\circ\dots\circ Fa_1$ (sin paréntesis, por asociatividad). Los extremos encajan porque los de las aristas encajan. Al concatenar dos caminos, el producto de flechas se concatena, así que $F(q\circ p)=Fq\circ Fp$, también cuando uno es vacío (por la ley de identidad). Unicidad: el camino $(a_1,\dots,a_k)$ es $a_k\circ\dots\circ a_1$ en $\mathcal L$, así que cualquier extensión que respete composición e identidades está obligada a dar la fórmula anterior. Esa es la propiedad universal de la categoría libre, que reaparece en los [caps. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) y [8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html).

**Ejercicio 1.8** ★★★. Demuestra que $(\mathcal C\times\mathcal D)^{op}$ y $\mathcal C^{op}\times\mathcal D^{op}$ tienen los mismos objetos, flechas y composición.

**Pista.** Escribe qué es una flecha $(C,D)\to(C',D')$ a cada lado.

**Solución.** Los objetos son los pares $(C,D)$ en los dos. Una flecha $(C,D)\to(C',D')$ en $(\mathcal C\times\mathcal D)^{op}$ es una flecha $(C',D')\to(C,D)$ de $\mathcal C\times\mathcal D$, es decir, un par $f:C'\to C$, $g:D'\to D$; y eso es un par $(f^{op},g^{op})$, o sea una flecha de $\mathcal C^{op}\times\mathcal D^{op}$. La composición en ambos lados es la de $\mathcal C$ y $\mathcal D$ con el orden invertido en cada componente, por [(1.3)](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html#eq:cat01-op) y la definición de producto. Las identidades coinciden.

## Con la IA

### Prompt para la IA: Ponme a prueba con categorías

```
Dame una colección de objetos y flechas (con algunas composiciones ya definidas) y pregúntame si es una categoría. Yo diré qué falta: composiciones, identidades o asociatividad. Corrige mi respuesta sin resolverla por mí y da otro caso más difícil cuando acierte.
```

### Prompt para la IA: Revisa mi demostración de que algo es una categoría

```
Te voy a pasar la definición de una categoría que inventé (objetos, flechas, composición e identidades) y mi demostración de las dos leyes. Revisa que las composiciones tengan los extremos correctos, que las identidades estén en la categoría y que la asociatividad no use nada que no haya demostrado. Señala el primer error.
```

## La idea clave

Para tener una categoría no hace falta que los objetos tengan elementos ni que las flechas sean funciones: basta con poder componer. Los conjuntos, los grupos, los espacios y los tipos lo son; también un orden, un monoide, las relaciones, las matrices y los caminos de un grafo. Voltear las flechas, multiplicar categorías o mirar las que llegan a un objeto fabrica categorías nuevas sin demostrar de nuevo las leyes desde cero. **Una categoría es cualquier cosa con flechas que se componen de manera asociativa y tienen identidades.**

## Pruébate

### Pruébate

- **¿Cuándo está definida $g\circ f$?**
  Respuesta: Cuando el codominio de $f$ es el dominio de $g$.
- **¿Por qué un grupo se puede ver como una categoría?**
  Respuesta: Con un solo objeto y una flecha por elemento; la composición es el producto del grupo y el neutro es la identidad.
- **¿Cuántas flechas tiene $\operatorname{Div}(12)$ contando identidades, y cuántas aristas su diagrama de Hasse?**
  Respuesta: 18 flechas y 7 aristas.
- **En la categoría libre sobre $Q$, ¿son $c$ y $b\circ a$ la misma flecha?**
  Respuesta: No: son dos caminos distintos de 1 a 3; no se identifica nada.
- **¿Qué es $f^{op}$?**
  Respuesta: La misma flecha $f:B\to A$ de $\mathcal C$, vista como $A\to B$; no es una inversa.
- **¿Es $\mathbf{Set}$ una categoría pequeña?**
  Respuesta: No: sus objetos no forman un conjunto, aunque cada $\operatorname{Hom}(A,B)$ sí.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace que `seq` en Haskell distinga `undefined` de `\x -> undefined`, y por qué eso rompe la ley de identidad en la «categoría» de los tipos de Haskell?
   Pista: busca «Hask is not a category seq».
2. ¿Qué es un grupoide (*groupoid*) y qué relación tiene con las categorías de un objeto donde toda flecha es invertible?
   Pista: busca «groupoid category theory».
3. ¿Qué pide un universo de Grothendieck y qué axioma de teoría de conjuntos garantiza que existen?
   Pista: busca «Grothendieck universe inaccessible cardinal».
4. ¿Qué es una categoría enriquecida (*enriched category*), donde los Hom son objetos de otra categoría y no conjuntos?
   Pista: busca «enriched category».
5. ¿Qué es una 2-categoría, donde además hay flechas entre flechas?
   Pista: busca «2-category».

## Para saber más

### Para saber más

- [Category (mathematics)](https://en.wikipedia.org/wiki/Category_%28mathematics%29) · la definición, ejemplos y la historia, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro introductorio de acceso libre, en inglés
- [Category, en el nLab](https://ncatlab.org/nlab/show/category) · la definición y sus variantes, en inglés
- [Category Theory, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/category-theory/) · historia y sentido filosófico, en inglés
- [Comma category](https://en.wikipedia.org/wiki/Comma_category) · la categoría coma general y sus casos, en inglés
- [Free category](https://en.wikipedia.org/wiki/Free_category) · la categoría libre sobre un grafo, en inglés
- [Samuel Eilenberg en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Eilenberg/) · vida y obra, en inglés
- [Saunders Mac Lane en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/MacLane/) · vida y obra, en inglés
- [Category en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Category/Basic.html) · la definición tal como está en el asistente de demostración Lean, en inglés
- [Control.Category](https://hackage.haskell.org/package/base/docs/Control-Category.html) · la clase de categorías en la biblioteca base de Haskell, en inglés
