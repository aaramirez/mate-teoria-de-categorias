---
titulo: "Morfismos especiales, objetos universales y dualidad"
curso: "Teoría de categorías"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Morfismos especiales, objetos universales y dualidad

*En conjuntos se dice «inyectiva» mirando elementos. En una categoría no hay elementos que mirar, solo flechas y composición, y aun así se puede decir cuándo una flecha no pierde información, cuándo dos objetos son el mismo y cuándo un objeto es especial frente a todos los demás. Este capítulo define monomorfismos, epimorfismos, isomorfismos, secciones y retracciones, demuestra qué son en conjuntos, grupos, espacios y tipos, presenta los objetos iniciales y terminales y los elementos generalizados, y termina con el principio de dualidad, que entrega un teorema nuevo por cada uno demostrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) quedó el lenguaje: objetos, flechas, una composición asociativa e identidades. Con tan poco material parece que no se puede decir casi nada de una flecha concreta, porque no hay elementos ni fórmulas. Sí se puede: se dice **cómo se comporta al componerla con las demás**. Esa es la manera de hablar de todo el curso. Aquí se aplica a las primeras propiedades, se reconoce cada una en los cuatro mundos ($\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Top}$ y $\mathbf{Tip}$) y se ve que casi todo viene de a pares.

## Isomorfismos: la noción correcta de «el mismo»

> **Imagínalo así.** Dos planos de una red de metro pueden tener las estaciones dibujadas en lugares distintos y con letras distintas, y ser el mismo plano: hay una manera de traducir estaciones de uno al otro, y otra de volver, sin que se pierda ni se invente ninguna conexión. Lo que importa no es que las estaciones se llamen igual, sino que se pueda ir y volver respetando la estructura.

**Definición 2.1** (isomorfismo). Una flecha $f:A\to B$ es un **isomorfismo** (*isomorphism*) si existe $g:B\to A$ con

$$
g\circ f=\operatorname{id}_A,\quad f\circ g=\operatorname{id}_B .\tag{2.1}
$$

La flecha $g$ es una **inversa** (*inverse*) de $f$. Si hay un isomorfismo $A\to B$, los objetos son **isomorfos** (*isomorphic*) y se escribe $A\cong B$.

Las dos igualdades hacen falta: una sola dice bastante menos, como se ve en la sección sobre secciones y retracciones.

*Diagrama: **Ida y vuelta.** Dos objetos con una flecha $f$ de $A$ a $B$ y otra $g$ de vuelta. Los dos recorridos cerrados son la identidad: salir de $A$, ir a $B$ y volver es no moverse, y lo mismo desde $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-1))

**Proposición 2.2** (unicidad de identidades e inversas). (a) Cada objeto tiene una sola identidad. (b) Si $f$ tiene una inversa, es única y se escribe $f^{-1}$. (c) Las identidades son isomorfismos, $(f^{-1})^{-1}=f$, y si $f:A\to B$ y $k:B\to C$ son isomorfismos, $k\circ f$ lo es, con $(k\circ f)^{-1}=f^{-1}\circ k^{-1}$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-inversa-unica).** (a) Es la proposición del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html): si $e$ y $e'$ son identidades de $A$, entonces $e=e\circ e'=e'$: la primera igualdad usa que $e'$ es identidad y la segunda que $e$ lo es. (b) Sean $g$ y $g'$ inversas de $f$. Por asociatividad,

$$
g=g\circ\operatorname{id}_B=g\circ(f\circ g')=(g\circ f)\circ g'=\operatorname{id}_A\circ g'=g'.
$$

(c) $\operatorname{id}_A$ es su propia inversa; las ecuaciones [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso) son simétricas en $f$ y $g$, así que $g=f^{-1}$ tiene inversa $f$. Para la composición, $(f^{-1}\circ k^{-1})\circ(k\circ f)=f^{-1}\circ(k^{-1}\circ k)\circ f=f^{-1}\circ f=\operatorname{id}_A$, y del otro lado igual, $(k\circ f)\circ(f^{-1}\circ k^{-1})=\operatorname{id}_C$. $\blacksquare$

∎

Por (c), «ser isomorfos» es reflexivo, simétrico y transitivo: una relación de equivalencia. En los cuatro mundos se ve así.

**Conjuntos.** Los isomorfismos son las biyecciones. Si $f$ tiene inversa, $f(a)=f(a')$ implica $a=g(f(a))=g(f(a'))=a'$, y todo $b$ es $f(g(b))$. Si $f$ es biyectiva, la función que manda cada $b$ a su única preimagen cumple [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso).

**Grupos.** Son los homomorfismos biyectivos: la inversa de uno de ellos respeta el producto, porque $f\big(f^{-1}(x)f^{-1}(y)\big)=xy$ y aplicando $f^{-1}$ sale $f^{-1}(xy)=f^{-1}(x)f^{-1}(y)$ (los [homomorfismos](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html) son de Álgebra abstracta).

**Espacios.** Son los **homeomorfismos** (*homeomorphisms*): continuas, biyectivas y con inversa continua. La última condición no sale gratis. La función $[0,1)\to S^1$, $t\mapsto e^{2\pi it}$, es continua y biyectiva, pero $S^1$ es compacto y $[0,1)$ no, así que no son homeomorfos ([compacidad](https://aaramirez.github.io/mate-topologia/08-compacidad.html)).

**Tipos.** Son dos funciones del lenguaje inversas entre sí. Por ejemplo, el tipo de los pares `(a, b)` es isomorfo a `(b, a)`, con `swap` de ida y de vuelta, y `Either () ()` es isomorfo a `Bool` ([tipos algebraicos](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)). Que exista la inversa como función matemática no basta: hay que poder escribirla.

**Observación 2.3** (La galería). **$\operatorname{Div}(12)$** (entró en el cap. 1): los divisores $1,2,3,4,6,12$, con una flecha $a\to b$ cuando $a$ divide a $b$. Son 18 flechas contando las identidades. Sus únicos isomorfismos son las 6 identidades: un isomorfismo $a\to b$ pide una flecha de vuelta, o sea $a\mid b$ y $b\mid a$, y entonces $a=b$.

Un isomorfismo es la noción correcta de «el mismo» porque todo lo que se diga con flechas se traslada por él: si $u:A\cong A'$, las flechas que entran o salen de $A'$ se corresponden con las de $A$ componiendo con $u$ o $u^{-1}$, y la composición se conserva. Por eso los objetos se describen «salvo isomorfismo» (*up to isomorphism*).

## Monomorfismos y epimorfismos: inyectivo y sobreyectivo sin elementos

«Inyectiva» dice que no hay dos elementos con la misma imagen. Sin elementos, la idea se traslada a flechas: en lugar de dos puntos, se toman dos flechas que llegan a $A$, y se pregunta si $f$ puede confundirlas.

**Definición 2.4** (monomorfismo y epimorfismo). Una flecha $f:A\to B$ es un **monomorfismo** (*monomorphism*, o **mono**) si para todo objeto $T$ y todo par $g,h:T\to A$,

$$
f\circ g=f\circ h\ \Longrightarrow\ g=h .\tag{2.2}
$$

Es un **epimorfismo** (*epimorphism*, o **epi**) si para todo objeto $W$ y todo par $g,h:B\to W$,

$$
g\circ f=h\circ f\ \Longrightarrow\ g=h .\tag{2.3}
$$

En palabras: un mono se cancela por la izquierda y un epi se cancela por la derecha.

*Diagrama: **Las dos cancelaciones.** Arriba, el caso mono: dos flechas paralelas $g$ y $h$ entran a $A$ y después va $f$; si los dos recorridos compuestos coinciden, $g=h$. Abajo, el caso epi: primero va $f$ y luego dos flechas paralelas salen de $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-2))

Para **refutar** basta un par: dos flechas distintas con la misma composición. Para **demostrar** hay que razonar sobre todos los pares posibles. Prueba las dos cosas antes de seguir.

**Observación 2.5** (La galería). El laboratorio adelanta dos piezas de la galería: los grupos pequeños $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/4$ (enteros módulo 2, 3 y 4) y $S_3$ (las permutaciones de tres cosas), que entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html), y los conjuntos $A=\{1,2,3\}$ y $B=\{x,y\}$, que entran en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html).

> **Laboratorio interactivo: ¿Mono o epi? Elige una flecha en Set, Grp, Ring o Top y prueba pares de flechas paralelas hasta que el laboratorio confirme o refute**
>
> Elige la categoría, la flecha $f$ y la pregunta. Para «mono», $g$ y $h$ llegan al dominio de $f$ desde un objeto de prueba ($1$, $\mathbb Z$, $\mathbb Z[x]$ o el punto, según el mundo); para «epi», salen del codominio hacia un objeto $W$ que eliges. Pulsa «Probar este par»: si $g\neq h$ dan la misma composición, $f$ queda refutada. Tras tres pares distintos (o todos, si hay menos) puedes pedir «Revisar todos los pares», que confirma o avisa de que aún hay un par que la refuta. La primera flecha de $\mathbf{Set}$ es de $A=\{1,2,3\}$ a $B=\{x,y\}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-1

Ahora las propiedades generales, que valen en cualquier categoría.

**Proposición 2.6** (iso, mono, epi y composición). (a) Todo isomorfismo es mono y epi. (b) Si $f$ y $k$ son monos, $k\circ f$ es mono; si $k\circ f$ es mono, $f$ es mono. (c) Si $f$ y $k$ son epis, $k\circ f$ es epi; si $k\circ f$ es epi, $k$ es epi.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-composicion).** (a) Si $f\circ g=f\circ h$, componiendo a la izquierda con $f^{-1}$ queda $g=h$; si $g\circ f=h\circ f$, componiendo a la derecha con $f^{-1}$, también. (b) Si $(k\circ f)\circ g=(k\circ f)\circ h$, por asociatividad $k\circ(f\circ g)=k\circ(f\circ h)$; como $k$ es mono, $f\circ g=f\circ h$, y como $f$ es mono, $g=h$. Para la segunda parte: si $f\circ g=f\circ h$, entonces $(k\circ f)\circ g=(k\circ f)\circ h$ y $g=h$. (c) Si $g\circ(k\circ f)=h\circ(k\circ f)$, entonces $(g\circ k)\circ f=(h\circ k)\circ f$, de donde $g\circ k=h\circ k$ ($f$ epi) y $g=h$ ($k$ epi). Si $g\circ k=h\circ k$, se compone con $f$ a la derecha y se usa que $k\circ f$ es epi. $\blacksquare$

∎

La recíproca de (a) es falsa en general: **mono y epi no implica iso**. $\operatorname{Div}(12)$ lo muestra de una vez: entre dos divisores hay a lo más una flecha, así que dos flechas paralelas siempre son iguales y **toda** flecha es mono y epi, aunque solo las identidades sean isos. Lo mismo pasa en todo orden visto como categoría ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)).

**Teorema 2.7** (en Set, mono es inyectiva y epi es sobreyectiva). Una función $f:A\to B$ es mono si y solo si es inyectiva, y es epi si y solo si es sobreyectiva.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-set).** **Mono.** Si $f$ es inyectiva y $f\circ g=f\circ h$, para cada $t\in T$ se tiene $f(g(t))=f(h(t))$, luego $g(t)=h(t)$. Si $f$ es mono y $f(a)=f(a')$, sean $g,h:\{\ast\}\to A$ las funciones con valor $a$ y $a'$: $f\circ g=f\circ h$, así que $g=h$ y $a=a'$.

**Epi.** Si $f$ es sobreyectiva y $g\circ f=h\circ f$, cada $b\in B$ es $f(a)$ y $g(b)=g(f(a))=h(f(a))=h(b)$. Si $f$ no es sobreyectiva, hay $b_0$ fuera de la imagen. Sean $g,h:B\to\{0,1\}$ con $g$ constante $0$ y $h$ igual a $1$ en $b_0$ y $0$ en el resto. Son distintas y $g\circ f=h\circ f=0$: $f$ no es epi. $\blacksquare$

∎

En $\mathbf{Grp}$ la parte mono usa el mismo truco con $\mathbb Z$ en lugar del punto; la parte epi pide una idea nueva.

**Teorema 2.8** (en Grp, mono es inyectivo y epi es sobreyectivo). Un homomorfismo $f:G\to K$ es mono si y solo si es inyectivo, y es epi si y solo si es sobreyectivo.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-grp).** En las dos partes, la implicación desde inyectivo o sobreyectivo se prueba como en $\mathbf{Set}$, porque dos homomorfismos son iguales si lo son como funciones.

**Mono implica inyectivo.** Para cada $a\in G$ hay un homomorfismo $\hat a:\mathbb Z\to G$, $n\mapsto a^n$, y es el único con $1\mapsto a$. Si $f(a)=f(a')$, los homomorfismos $f\circ\hat a$ y $f\circ\hat a'$ coinciden en $1$, luego son iguales. Como $f$ es mono, $\hat a=\hat a'$ y $a=a'$.

**Epi implica sobreyectivo.** Sea $H=f(G)$ y supón $H\neq K$. Sea $X$ el conjunto de las [clases laterales](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html) (*cosets*) $Hx$ más un símbolo extra $\ast$, y $\operatorname{Sym}(X)$ el grupo de sus permutaciones. Define $\varphi_1:K\to\operatorname{Sym}(X)$ por $\varphi_1(k)(Hx)=Hxk^{-1}$ y $\varphi_1(k)(\ast)=\ast$. Es un homomorfismo: $\varphi_1(k_1)\big(\varphi_1(k_2)(Hx)\big)=Hxk_2^{-1}k_1^{-1}=\varphi_1(k_1k_2)(Hx)$. Sea $\sigma$ la transposición (*transposition*, intercambio de dos elementos) que intercambia la clase $H$ con $\ast$, y $\varphi_2(k)=\sigma\circ\varphi_1(k)\circ\sigma^{-1}$, que también es un homomorfismo.

Si $h\in H$, $\varphi_1(h)$ deja fijas la clase $H$ (porque $Hh^{-1}=H$) y $\ast$, así que conmuta con $\sigma$: $\varphi_2(h)=\varphi_1(h)$. Por lo tanto $\varphi_1\circ f=\varphi_2\circ f$. Si en cambio $k\notin H$, $\varphi_1(k)(H)=Hk^{-1}\neq H$, mientras que

$$
\varphi_2(k)(H)=\sigma\big(\varphi_1(k)(\ast)\big)=\sigma(\ast)=H .
$$

Luego $\varphi_1\neq\varphi_2$, y $f$ no es epi. $\blacksquare$

∎

*Diagrama: **La demostración de que epi implica sobreyectivo en grupos.** Las clases laterales de la imagen $H$ y un punto extra $\ast$ forman un conjunto $X$. El grupo $K$ lo permuta de dos maneras: la natural, que fija $\ast$, y la misma después de intercambiar $H$ con $\ast$. Coinciden en $H$ y difieren fuera de $H$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-3))

En los otros mundos el criterio cambia según qué objetos de prueba haya.

**Proposición 2.9** (en Top, mono es inyectiva y epi es sobreyectiva). Una continua $f:A\to B$ es mono si y solo si es inyectiva, y epi si y solo si es sobreyectiva.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-top).** Los sentidos «inyectiva $\Rightarrow$ mono» y «sobreyectiva $\Rightarrow$ epi» son los de $\mathbf{Set}$. Si $f$ es mono y $f(a)=f(a')$, las dos funciones del espacio de un punto a $A$ (continuas) dan la misma composición: $a=a'$. Si $f$ no es sobreyectiva, se usan las $g,h:B\to\{0,1\}$ del [Teorema 2.7](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-set), con $\{0,1\}$ con la **topología indiscreta** (*indiscrete topology*: solo el vacío y el total son abiertos), donde toda función es continua. $\blacksquare$

∎

Así, en $\mathbf{Top}$ una biyección continua es mono y epi y no tiene por qué ser iso, como muestra $[0,1)\to S^1$. En $\mathbf{Tip}$ las flechas son funciones, de modo que inyectiva implica mono y sobreyectiva implica epi. La vuelta mono $\Rightarrow$ inyectiva usa las constantes `() -> A` y vale cuando cada valor se puede escribir; la vuelta epi $\Rightarrow$ sobreyectiva necesita programar la prueba de pertenencia a la imagen, lo que se puede con tipos finitos como `Bool`.

En anillos con $1$, mono también equivale a inyectivo: el objeto de prueba es $\mathbb Z[x]$, porque un homomorfismo $\mathbb Z[x]\to R$ es lo mismo que elegir el elemento al que va $x$ ([polinomios](https://aaramirez.github.io/mate-algebra/06-anillos-e-ideales.html)), y se repite la prueba de grupos. La parte epi falla, y es la sección siguiente.

*Diagrama: **Los cuatro mundos (y anillos).** Una ficha por mundo con lo que son mono, epi e isomorfismo en conjuntos, grupos, espacios, tipos y anillos, y el objeto de prueba que detecta los monos en cada uno.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-4))

*Diagrama: **Cómo estudiar una flecha.** Un diagrama de flujo: primero se pregunta si tiene inversa de los dos lados (si la tiene, es iso, mono y epi); si no, se buscan pares paralelos que la confundan por cada lado, y si no los hay se busca una razón general.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-5))

## Un epimorfismo que no es sobreyectivo: Z → Q en la categoría de anillos

En $\mathbf{Ring}$, los anillos son con $1$ y los homomorfismos conservan suma, producto y $1$. Hay una inclusión $i:\mathbb Z\to\mathbb Q$ que claramente no es sobreyectiva: $\tfrac12$ no es un entero. Antes de leer la demostración, intenta construir dos homomorfismos que la separen.

> **Laboratorio interactivo: La inclusión Z → Q: dos homomorfismos de anillos que coinciden en Z y la página demuestra que coinciden en Q**
>
> Elige el anillo de llegada $R$ y una fracción $p/q$. $g$ es la inclusión evidente y tú propones el valor de $h(1/q)$ con los deslizadores, intentando que sea distinto de $g(1/q)$. La lectura comprueba si tu $h$ puede ser un homomorfismo, y «Paso siguiente» recorre la cadena de igualdades con tus números. En $M_2(\mathbb Q)$ los números no conmutan, para que se vea que la conmutatividad no se usa.
>
> g es la inclusión evidente (g(x) = x en ℚ, x·I en las matrices). Tú propones el valor de h(1/q), intentando que sea distinto de g(1/q). En los enteros h no tiene elección: h(n) = g(n).
>
> Tu h(1/q) es (1/q) veces la matriz con estas entradas:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-2

**Teorema 2.10** (Z → Q es epi en Ring). La inclusión $i:\mathbb Z\to\mathbb Q$ es mono y epi en $\mathbf{Ring}$, y no es isomorfismo.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-zq).** Es mono porque es inyectiva: si $i\circ u=i\circ v$, entonces $u=v$. Para ver que es epi, sean $g,h:\mathbb Q\to R$ con $g\circ i=h\circ i$, es decir $g(n)=h(n)$ para todo entero $n$. Para $q\neq0$,

$$
g(1/q)=g(1/q)\,h(q)\,h(1/q)=g(1/q)\,g(q)\,h(1/q)=g(1)\,h(1/q)=h(1/q).\tag{2.4}
$$

La primera igualdad usa $h(q)h(1/q)=h(1)=1$; la segunda, que $g$ y $h$ coinciden en el entero $q$; la tercera, que $g$ conserva el producto. Entonces, para toda fracción, $g(p/q)=g(p)\,g(1/q)=h(p)\,h(1/q)=h(p/q)$, o sea $g=h$. Finalmente, no es iso: una inversa $\mathbb Q\to\mathbb Z$ tendría que mandar $\tfrac12$ a un entero $y$ con $2y=1$, que no existe. $\blacksquare$

∎

La razón es que un homomorfismo desde $\mathbb Q$ queda determinado por lo que hace en $\mathbb Z$: la inversa de un elemento, si existe, es única. No se dice que $g$ exista para todo $R$; para $R=\mathbb Z/7$ no hay ningún homomorfismo desde $\mathbb Q$, porque $7$ tendría que ser invertible y es cero. Epi es una afirmación sobre **pares**, y con cero o un homomorfismo no hay par que separar. La misma cuenta sirve para la [propiedad universal del cuerpo de fracciones](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html): invertir elementos produce epimorfismos.

Otro epi no sobreyectivo, en espacios: entre espacios de [Hausdorff](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), una continua $f:A\to B$ con imagen **densa** (*dense*: toda vecindad de todo punto la corta) es epi. Si $g,h:B\to W$ coinciden sobre la imagen y $g(b)\neq h(b)$, sean $U,V$ abiertos disjuntos que separan los dos valores; $g^{-1}(U)\cap h^{-1}(V)$ es un abierto que contiene a $b$, así que corta a la imagen en un $y$, y entonces $g(y)=h(y)$ estaría en $U$ y en $V$. Por eso $\mathbb Q\to\mathbb R$ es epi en la categoría de Hausdorff. No contradice la [Proposición 2.9](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-top): el espacio indiscreto de dos puntos que separaba allí no es de Hausdorff.

## Secciones, retracciones y epimorfismos que se parten (el axioma de elección en Set)

Una sola de las ecuaciones [(2.1)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-iso) ya es interesante.

**Definición 2.11** (sección y retracción). Sean $s:A\to B$ y $r:B\to A$ con $r\circ s=\operatorname{id}_A$. Se dice que $s$ es una **sección** (*section*) de $r$ y que $r$ es una **retracción** (*retraction*) de $s$. Una sección se llama también **mono partido** (*split monomorphism*) y una retracción, **epi partido** (*split epimorphism*).

**Teorema 2.12** (las secciones son monos y las retracciones epis). (a) Toda sección es mono y toda retracción es epi. (b) Una sección que además es epi es un isomorfismo. (c) Una retracción que además es mono es un isomorfismo.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-partidos).** (a) Sea $r\circ s=\operatorname{id}$. Si $s\circ g=s\circ h$, componiendo con $r$ queda $g=h$: $s$ es mono. Si $g\circ r=h\circ r$, componiendo a la derecha con $s$ queda $g=h$: $r$ es epi. (b) $s$ sección y epi. Se tiene $(s\circ r)\circ s=s\circ(r\circ s)=s=\operatorname{id}_B\circ s$; como $s$ es epi, $s\circ r=\operatorname{id}_B$, y con $r\circ s=\operatorname{id}_A$ es iso. (c) $r$ retracción y mono: $r\circ(s\circ r)=(r\circ s)\circ r=r=r\circ\operatorname{id}_B$; como $r$ es mono, $s\circ r=\operatorname{id}_B$. $\blacksquare$

∎

La pregunta inversa es cuándo un mono o un epi **se parte**. En $\mathbf{Set}$ casi siempre:

- Una inyectiva $s:A\to B$ con $A\neq\varnothing$ tiene retracción, sin elecciones raras: se fija $a_0\in A$, y $r(b)$ es la única preimagen de $b$ si la hay, y $a_0$ si no.
- La única excepción es $\varnothing\to B$ con $B\neq\varnothing$, que es mono y no tiene retracción, porque no hay funciones $B\to\varnothing$.

**Teorema 2.13** (partir epis en Set es el axioma de elección). Son equivalentes: (a) toda función sobreyectiva tiene una sección; (b) el [axioma de elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html) (*axiom of choice*): de toda familia de conjuntos no vacíos $(X_i)_{i\in I}$ se puede elegir un elemento de cada uno.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-eleccion).** (b) $\Rightarrow$ (a): si $p:E\to B$ es sobreyectiva, la familia de fibras (*fibers*) $X_b=p^{-1}(b)$ es de conjuntos no vacíos; una elección $s(b)\in X_b$ es una función con $p\circ s=\operatorname{id}_B$. (a) $\Rightarrow$ (b): sea $E=\{(i,x):i\in I,\ x\in X_i\}$ y $p:E\to I$, $p(i,x)=i$, sobreyectiva porque cada $X_i$ es no vacío. Una sección $s$ de $p$ tiene $s(i)=(i,x_i)$ con $x_i\in X_i$: es la elección. $\blacksquare$

∎

*Diagrama: **Una sección elige un representante por fibra.** Una función sobreyectiva aplasta grupos de puntos (las fibras) sobre los puntos de abajo. Una sección va en sentido contrario y toma un punto de cada grupo, de modo que bajar después de elegir devuelve el punto de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-6))

En los demás mundos no basta elegir, porque la sección tiene que respetar la estructura.

- **Grupos.** $\mathbb Z/4\to\mathbb Z/2$, $x\mapsto x\bmod 2$, es epi y **no** se parte: una sección mandaría $1$ a un elemento de orden 1 o 2 de $\mathbb Z/4$ que sea impar, y los de orden 1 o 2 son $0$ y $2$. En cambio el signo $S_3\to\mathbb Z/2$ sí se parte: basta mandar $1$ a una transposición.
- **Espacios.** $p:[0,1]\to S^1$, $t\mapsto e^{2\pi it}$, es sobreyectiva y no tiene sección continua. Si $s$ lo fuera, sería inyectiva (porque $p\circ s=\operatorname{id}$), y como $S^1$ es compacto y conexo, $s(S^1)$ sería un intervalo $[a,b]$ y $s:S^1\to[a,b]$ un homeomorfismo. Quitar un punto interior desconecta $[a,b]$ y no desconecta el círculo ([conexidad](https://aaramirez.github.io/mate-topologia/07-conexidad.html)). No existe tampoco una retracción del disco sobre su borde: es el teorema de Brouwer del [cap. 12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html).
- **Tipos.** Una sección es un par `codificar :: A -> B` y `decodificar :: B -> A` con `decodificar . codificar = id`: serializar y leer de vuelta.
- **Espacios vectoriales.** En $\mathbf{Vect}_K$ todo mono y todo epi se parten, porque hay bases (otra vez con elección en dimensión infinita).

## Objetos iniciales y terminales, y su unicidad salvo único isomorfismo, con demostración

Ahora las propiedades son de **objetos**, y dicen cómo se relaciona uno con todos los demás a la vez.

**Definición 2.14** (objeto inicial, terminal y cero). Un objeto $1$ es **terminal** (*terminal object*) si desde cada objeto $A$ hay exactamente una flecha $A\to1$, que se escribe $!_A$. Un objeto $0$ es **inicial** (*initial object*) si hacia cada objeto $A$ hay exactamente una flecha $0\to A$. Un objeto que es inicial y terminal a la vez es un **objeto cero** (*zero object*).

**Observación 2.15** (La galería). **El triángulo $\mathcal T$** (entró en el cap. 1): objetos $A,B,C$, con $f:A\to B$, $g:B\to C$ y $h=g\circ f$, seis flechas contando las identidades. **$\mathbf B G$** (también del cap. 1) es un grupo $G$ visto como categoría de un objeto $\ast$ con una flecha por elemento. En el laboratorio aparece $\mathbf B(\mathbb Z/2)$.

> **Laboratorio interactivo: Buscar el terminal: en una categoría dibujada, señala un objeto y mira si de cada otro llega exactamente una flecha**
>
> Elige una categoría (arranca en $\operatorname{Div}(12)$) y señala un candidato. El laboratorio marca las flechas que llegan y cuenta, para cada objeto $Y$, cuántas hay en $\operatorname{Hom}(Y,\text{candidato})$; las compuestas e identidades cuentan aunque no estén dibujadas al empezar. Si crees que no hay ninguno, dilo con el botón. También puedes buscar iniciales.
>

>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-3

**Teorema 2.16** (unicidad salvo único isomorfismo). Si $T$ y $T'$ son terminales de la misma categoría, hay un isomorfismo $T\cong T'$, y es el único. Lo mismo para dos objetos iniciales.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-unicidad).** Como $T'$ es terminal, hay una única $u:T\to T'$; como $T$ es terminal, hay una única $v:T'\to T$. La composición $v\circ u:T\to T$ es una flecha que llega a $T$, y también lo es $\operatorname{id}_T$; como hay **exactamente una** flecha $T\to T$, $v\circ u=\operatorname{id}_T$. Del mismo modo $u\circ v=\operatorname{id}_{T'}$. Así $u$ es un isomorfismo, y es el único porque hay una sola flecha $T\to T'$. Para los iniciales el argumento es el mismo con las flechas al revés (es la sección de dualidad). $\blacksquare$

∎

*Diagrama: **Unicidad de un objeto terminal.** Dos candidatos $T$ y $T'$ con una flecha única en cada sentido. Las dos composiciones son flechas de un terminal a sí mismo y tienen que ser la identidad, porque solo hay una.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-7))

En los cuatro mundos:

- **Conjuntos.** $\varnothing$ es inicial (la función vacía es la única) y cualquier conjunto de un punto es terminal. No hay objeto cero.
- **Grupos.** El grupo trivial $\{e\}$ es inicial y terminal: es un objeto cero.
- **Espacios.** El espacio vacío es inicial y el de un punto, terminal.
- **Tipos.** El tipo sin valores (`Void` en Haskell) es inicial, con la función `absurd`; `()` es terminal.
- **Anillos.** $\mathbb Z$ es inicial, porque un homomorfismo tiene que mandar $1$ a $1$ y por lo tanto $n$ a $n\cdot 1_R$, que respeta las operaciones. El anillo cero es terminal. No salen homomorfismos del anillo cero a uno donde $1\neq0$, porque tendrían que mandar $0=1$ a la vez a $0$ y a $1$.
- **Órdenes.** En $\operatorname{Div}(12)$, $1$ es inicial y $12$ terminal; en general son el mínimo y el máximo.

*Diagrama: **Iniciales y terminales en los cuatro mundos.** Una tabla con el objeto inicial, el terminal y si hay objeto cero en conjuntos, grupos, espacios, tipos, anillos y un orden.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-8))

**Proposición 2.17** (las flechas que salen de un terminal son secciones). Si $1$ es terminal, toda flecha $x:1\to A$ es una sección, y por lo tanto es mono.

**Demostración · [Proposición 2.17](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-salen-terminal).** La flecha $!_A\circ x:1\to1$ es una flecha que llega al terminal, y solo hay una, $\operatorname{id}_1$. Entonces $!_A\circ x=\operatorname{id}_1$, y el [Teorema 2.12](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-partidos) da que $x$ es mono. $\blacksquare$

∎

### Práctica (en la terminal): Detectores de mono, epi, inicial y terminal en una categoría finita

Vas a escribir funciones que revisan **todos** los pares de una categoría finita. Se reutiliza `catfin.py`, el módulo de la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html). Activa su entorno:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `morfismos.py` junto a `catfin.py` y ejecútalo con `python morfismos.py`.

```
"""Monomorfismos, epimorfismos, isomorfismos y objetos universales en una categoría finita.

Uso: python morfismos.py   (en la misma carpeta que catfin.py)
"""
import sys
from itertools import product

from catfin import Categoria, verificar, triangulo, divisores, monoide

def es_mono(c, f):
    """f∘g = f∘h implica g = h, para todo par g, h que llegue al dominio de f."""
    entran = [g for g in c.flechas if c.cod(g) == c.dom(f)]
    return all(g == h or c.dom(g) != c.dom(h) or c.comp[f, g] != c.comp[f, h]
               for g, h in product(entran, repeat=2))

def es_epi(c, f):
    """g∘f = h∘f implica g = h, para todo par g, h que salga del codominio de f."""
    salen = [g for g in c.flechas if c.dom(g) == c.cod(f)]
    return all(g == h or c.cod(g) != c.cod(h) or c.comp[g, f] != c.comp[h, f]
               for g, h in product(salen, repeat=2))

def es_iso(c, f):
    a, b = c.dom(f), c.cod(f)
    return any(c.comp[g, f] == f"id_{a}" and c.comp[f, g] == f"id_{b}" for g in c.hom(b, a))

def iniciales(c):
    return [a for a in c.objetos if all(len(c.hom(a, x)) == 1 for x in c.objetos)]

def terminales(c):
    return [a for a in c.objetos if all(len(c.hom(x, a)) == 1 for x in c.objetos)]

def informe(nombre, c):
    assert verificar(c) == []
    fl = list(c.flechas)
    print(f"{nombre}: {len(fl)} flechas")
    print(f"  mono: {sum(es_mono(c, f) for f in fl)}  epi: {sum(es_epi(c, f) for f in fl)}"
          f"  iso: {sum(es_iso(c, f) for f in fl)}")
    print(f"  ni mono ni epi: {[f for f in fl if not es_mono(c, f) and not es_epi(c, f)]}")
    print(f"  iniciales: {iniciales(c)}  terminales: {terminales(c)}")

if __name__ == "__main__":
    sys.stdout.reconfigure(encoding="utf-8")
    informe("triángulo", triangulo())
    informe("divisores de 12", divisores(12))
    informe("Z/3", monoide(range(3), lambda x, y: (x + y) % 3, 0))
    informe("{1, a} con a∘a = a", monoide([1, 0], lambda x, y: x * y, 1))
    paralelas = Categoria("ABC", {"s": ("A", "B"), "t": ("A", "B"), "g": ("B", "C"), "k": ("A", "C")},
                          {("g", "s"): "k", ("g", "t"): "k"})
    informe("flechas paralelas", paralelas)
    print("  g es mono:", es_mono(paralelas, "g"), "(g∘s = g∘t con s ≠ t)")
```

2. La salida en esta máquina fue:

```
triángulo: 6 flechas
  mono: 6  epi: 6  iso: 3
  ni mono ni epi: []
  iniciales: ['A']  terminales: ['C']
divisores de 12: 18 flechas
  mono: 18  epi: 18  iso: 6
  ni mono ni epi: []
  iniciales: [1]  terminales: [12]
Z/3: 3 flechas
  mono: 3  epi: 3  iso: 3
  ni mono ni epi: []
  iniciales: []  terminales: []
{1, a} con a∘a = a: 2 flechas
  mono: 1  epi: 1  iso: 1
  ni mono ni epi: ['0']
  iniciales: []  terminales: []
flechas paralelas: 7 flechas
  mono: 6  epi: 7  iso: 3
  ni mono ni epi: []
  iniciales: []  terminales: ['C']
  g es mono: False (g∘s = g∘t con s ≠ t)
```

**Qué observar:** en los dos órdenes (triángulo y divisores de 12) las 6 y las 18 flechas son mono y epi, y sin embargo solo las identidades son isos. En el monoide $\{1,a\}$ la flecha `'0'` (el elemento $a$) no es mono ni epi, porque $a\circ a=a\circ 1$. Y en $\mathbb Z/3$ todo es iso, porque es un grupo. Cambia `paralelas` borrando la igualdad `g∘t = k` (con una flecha nueva) y mira cómo `g` pasa a ser mono.

## Elementos generalizados: flechas desde un objeto de prueba

Un elemento de un conjunto $A$ es lo mismo que una función $1\to A$. La idea de **elemento generalizado** (*generalized element*) es no conformarse con $1$: una flecha $x:T\to A$ es un «elemento de $A$ visto desde $T$», y una $f:A\to B$ actúa sobre él componiendo, $f\circ x$. El objeto $T$ es la **forma** (*shape*) del elemento: un punto, una curva, un intervalo.

Elegir bien el objeto de prueba importa. En $\mathbf{Grp}$ hay un solo homomorfismo $1\to G$, así que los elementos **globales** (*global elements*, los desde el terminal) no distinguen nada; desde $\mathbb Z$, en cambio, cada $a\in G$ aparece una vez. En $\mathbf{Ring}$ es peor: desde el terminal, el anillo cero, no sale ningún homomorfismo a un anillo no nulo, y el objeto de prueba es $\mathbb Z[x]$. Un objeto $T$ que basta para distinguir cualquier par de flechas paralelas se llama **separador** (*separator*): $1$ en $\mathbf{Set}$ y en $\mathbf{Top}$, $\mathbb Z$ en $\mathbf{Grp}$, `()` en tipos cuyos valores se pueden escribir.

*Diagrama: **Ver un objeto desde otro.** Las flechas desde un objeto de prueba $T$ hacia $A$ son los elementos generalizados de $A$; componer con $f$ las lleva a elementos de $B$. Debajo, el objeto de prueba que funciona en cada mundo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-9))

Con esta mirada, las definiciones del capítulo son frases sobre la función $f\circ-:\operatorname{Hom}(T,A)\to\operatorname{Hom}(T,B)$: $f$ es mono si y solo si es inyectiva para todo $T$. También se dice así el isomorfismo.

**Teorema 2.18** (iso se ve en los elementos generalizados). $f:A\to B$ es un isomorfismo si y solo si, para todo objeto $T$, la función $x\mapsto f\circ x$ de $\operatorname{Hom}(T,A)$ en $\operatorname{Hom}(T,B)$ es biyectiva.

**Demostración · [Teorema 2.18](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-iso-elementos).** Si $f$ es iso, $y\mapsto f^{-1}\circ y$ es la inversa de esa función. Recíprocamente, con $T=B$ la sobreyectividad da una $g:B\to A$ con $f\circ g=\operatorname{id}_B$. Con $T=A$, las flechas $g\circ f$ e $\operatorname{id}_A$ tienen la misma imagen: $f\circ(g\circ f)=(f\circ g)\circ f=f=f\circ\operatorname{id}_A$. Por inyectividad, $g\circ f=\operatorname{id}_A$. $\blacksquare$

∎

Es el primer paso de una idea que se cumple entera en el [lema de Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html): un objeto queda determinado por lo que ven de él los demás.

## El principio de dualidad: cada teorema demostrado regala otro

Las definiciones del capítulo vienen de a pares: mono y epi, sección y retracción, inicial y terminal. Todos los pares se obtienen de la misma manera, **invirtiendo las flechas**. La [categoría opuesta](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) $\mathcal C^{op}$ tiene los mismos objetos y las mismas flechas, con dominio y codominio intercambiados y la composición en el orden contrario.

**Definición 2.19** (enunciado dual). El **dual** (*dual statement*) de un enunciado sobre una categoría, escrito con objetos, flechas, dominios, codominios, composición e identidades, es el que se obtiene intercambiando «dominio» y «codominio» y escribiendo $g\circ f$ donde decía $f\circ g$.

**Teorema 2.20** (principio de dualidad). Si un enunciado es verdadero en **todas** las categorías, su dual también.

**Demostración · [Teorema 2.20](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-dualidad).** Sea $\varphi$ verdadero en toda categoría y $\varphi^{op}$ su dual. Por construcción, $\varphi^{op}$ es verdadero en $\mathcal C$ exactamente cuando $\varphi$ lo es en $\mathcal C^{op}$, porque en $\mathcal C^{op}$ se invierten precisamente las cosas que el dual cambia. Como $\mathcal C^{op}$ es una categoría, $\varphi$ vale en ella y por lo tanto $\varphi^{op}$ vale en $\mathcal C$. Además $(\mathcal C^{op})^{op}=\mathcal C$, de modo que dualizar dos veces devuelve el enunciado original. $\blacksquare$

∎

> **Laboratorio interactivo: El espejo de la dualidad: escribe un enunciado con flechas y mira su dual traducido palabra por palabra**
>
> Elige un enunciado de partida o escribe el tuyo: declara flechas como `f: A → B`, compón con ∘ y usa palabras como mono, sección o terminal. A la derecha aparece el dual, con lo que cambió resaltado, y los dos diagramas de flechas lado a lado. Con «Pasar el dual a la caja» vuelves a dualizar y compruebas que regresas al original.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-lab-4

*Diagrama: **El espejo.** Una tabla con los pares de conceptos duales (mono y epi, sección y retracción, inicial y terminal) y un teorema demostrado a un lado con el que se obtiene gratis al otro.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#02-diagrama-10))

Así quedan demostradas sin trabajo adicional muchas cosas de este capítulo. La segunda mitad de la [Proposición 2.6](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-composicion) es la dual de la primera: de «si $k\circ f$ es mono, $f$ es mono» sale «si $f\circ k$ es epi, $f$ es epi», que con los nombres cambiados es lo que allí se probó aparte. La unicidad del inicial es la dual de la del terminal. Y la dual de la [Proposición 2.17](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-salen-terminal) dice que toda flecha $A\to0$ hacia un inicial es una retracción, y por tanto epi.

**Observación 2.21**. Dualidad habla de **todas** las categorías. No permite pasar una verdad de una categoría concreta a sí misma. En $\mathbf{Set}$ todo epi se parte (con el axioma de elección), pero no todo mono: $\varnothing\to\{\ast\}$ no se parte. Lo que sí vale es que en $\mathbf{Set}^{op}$ todo mono se parte, que es otra categoría.

> **En la práctica.** **Las mismas palabras en software.** La biblioteca matemática de Lean, mathlib, tiene `CategoryTheory.Mono` y `CategoryTheory.Epi` para las cancelaciones, `IsIso` para los isomorfismos, `IsSplitMono` e `IsSplitEpi` para las secciones y retracciones, y `Limits.IsTerminal` e `IsInitial`; los teoremas vienen con su versión para la categoría opuesta (`op`), que es el principio de dualidad puesto en el código. En Haskell, el tipo `Void` y su función `absurd` son el objeto inicial de los tipos. Y en ingeniería de datos, comprobar que una serialización es una sección (`decodificar` después de `codificar` devuelve lo mismo) es una prueba de ida y vuelta (*round-trip test*).

## Ejercicios

**Ejercicio 2.1** ★☆☆. En el triángulo $\mathcal T$, di qué flechas son mono, epi e iso, y cuál es el inicial y cuál el terminal. Justifica en general para cualquier categoría con a lo más una flecha entre cada par de objetos.

**Pista.** ¿Qué pasa con dos flechas paralelas en un orden?

**Solución.** Si entre cada par hay a lo más una flecha, dos flechas paralelas son iguales y la cancelación se cumple siempre: las 6 flechas son mono y epi. Los isos necesitan una flecha de vuelta, así que solo las 3 identidades. $A$ es inicial (hay una flecha a cada objeto: $\operatorname{id}_A$, $f$, $h$) y $C$ terminal ($h$, $g$, $\operatorname{id}_C$).

**Ejercicio 2.2** ★☆☆. Con $A=\{1,2,3\}$ y $B=\{x,y\}$, cuenta los monos $B\to A$ y los epis $A\to B$ de $\mathbf{Set}$.

**Pista.** Cuenta inyectivas y sobreyectivas.

**Solución.** Monos $B\to A$: inyectivas de 2 elementos en 3: $3\cdot 2=6$. Epis $A\to B$: de las $2^3=8$ funciones, se quitan las 2 constantes: $6$.

**Ejercicio 2.3** ★★☆. Demuestra que si $f:A\to B$ y $k:B\to C$ son flechas tales que $f$ y $k\circ f$ son isomorfismos, entonces $k$ es un isomorfismo.

**Pista.** Escribe $k$ en función de $k\circ f$ y $f^{-1}$.

**Solución.** $k=(k\circ f)\circ f^{-1}$, composición de dos isomorfismos, que es iso por la [Proposición 2.2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-inversa-unica). Con los dos sentidos, de dos de las tres flechas $f$, $k$, $k\circ f$ isos sale la tercera.

**Ejercicio 2.4** ★★☆. En la categoría de un objeto $(\mathbb N,+)$, donde las flechas son los naturales y componer es sumar, ¿qué flechas son mono, epi e iso?

**Pista.** Escribe $f\circ g=f\circ h$ como una ecuación de naturales.

**Solución.** Mono: $f+g=f+h\Rightarrow g=h$, cierto para toda $f$; epi: $g+f=h+f\Rightarrow g=h$, también. Iso: hace falta $g$ con $g+f=0$, así que solo $f=0$. Otra categoría donde todo es mono y epi sin ser iso.

**Ejercicio 2.5** ★★☆. Demuestra que no hay ninguna retracción del homomorfismo $\mathbb Z/2\to\mathbb Z/4$, $x\mapsto 2x$, aunque sea mono.

**Pista.** Un homomorfismo $r:\mathbb Z/4\to\mathbb Z/2$ queda fijado por $r(1)$.

**Solución.** Los homomorfismos $\mathbb Z/4\to\mathbb Z/2$ son $x\mapsto 0$ y $x\mapsto x\bmod 2$. Los dos mandan $2$ a $0$, así que $r(2\cdot 1)=0\neq 1$: ninguno cumple $r\circ s=\operatorname{id}$.

**Ejercicio 2.6** ★★☆. Demuestra que la categoría de los cuerpos con homomorfismos de anillos no tiene objeto inicial ni terminal.

**Pista.** ¿Hay homomorfismos entre cuerpos de distinta característica?

**Solución.** Un homomorfismo de cuerpos $f$ es inyectivo: si $x\neq0$, $f(x)f(x^{-1})=f(1)=1\neq0$, así que $f(x)\neq0$. Como conserva $1$, $p\cdot1$ es cero en el dominio exactamente cuando lo es en el codominio: los dos cuerpos tienen la misma característica. Un inicial tendría flechas hacia $\mathbb Q$ (característica 0) y hacia $\mathbb F_2$ (característica 2), y necesitaría las dos características. Lo mismo para un terminal, con flechas que llegan desde ambos.

**Ejercicio 2.7** ★★★. Demuestra que la inclusión $\mathbb Z\to\mathbb Z[\tfrac12]$ (las fracciones con denominador potencia de 2) es epi en $\mathbf{Ring}$.

**Pista.** Repite la cadena [(2.4)](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#eq:cat02-zq) con $q=2^k$.

**Solución.** Sean $g,h:\mathbb Z[\tfrac12]\to R$ iguales en $\mathbb Z$. Para $q=2^k$, $h(q)h(1/q)=1$ y $g(q)=h(q)$, así que $g(1/q)=g(1/q)g(q)h(1/q)=h(1/q)$. Todo elemento es $p\cdot(1/q)$, de modo que $g=h$. El mismo argumento vale para cualquier anillo obtenido invirtiendo elementos.

**Ejercicio 2.8** ★★★. Sea $\mathcal C$ una categoría con objeto inicial $0$ y terminal $1$. Demuestra que tiene objeto cero si y solo si existe una flecha $1\to0$. ¿Qué concluyes para $\mathbf{Set}$?

**Pista.** Con $f:1\to0$ y la única $g:0\to1$, mira las dos composiciones.

**Solución.** Si $Z$ es un objeto cero, $1\cong Z\cong0$ por el [Teorema 2.16](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html#cat02-unicidad), y hay una flecha $1\to0$. Recíprocamente, sean $f:1\to0$ y $g:0\to1$. La composición $f\circ g$ sale del inicial y llega a él, así que es $\operatorname{id}_0$; $g\circ f$ sale del terminal y llega a él, así que es $\operatorname{id}_1$. Luego $0\cong1$, y $0$ también es terminal: es un objeto cero. En $\mathbf{Set}$ no hay ninguna función $\{\ast\}\to\varnothing$, así que no tiene objeto cero.

## Con la IA

### Prompt para la IA: Refuta o confirma conmigo

```
Dame una categoría pequeña (con objetos, flechas y tabla de composición) y una flecha. Yo diré si es monomorfismo, epimorfismo o isomorfismo. Si digo que no, debo dar un par de flechas paralelas que lo prueben; si digo que sí, debo justificar. Corrígeme paso por paso sin adelantar la respuesta.
```

### Prompt para la IA: Traducir al dual

```
Te doy un enunciado sobre flechas y su demostración. Pídeme primero que escriba el enunciado dual y su demostración, y luego revisa si invertí la composición en todos los sitios y si la demostración dual está bien.
```

## La idea clave

En una categoría no se mira dentro de los objetos: se mira cómo se componen las flechas. Mono y epi son cancelaciones; iso es tener inversa; inicial y terminal son tener exactamente una flecha hacia o desde cada objeto. Y como cada definición se puede leer con las flechas al revés, cada teorema cierto en toda categoría viene con su gemelo. **En una categoría las propiedades se dicen con flechas, y cada enunciado tiene un dual que también es verdadero.**

## Pruébate

### Pruébate

- **¿Qué pide ser monomorfismo?**
  Respuesta: Que $f\circ g=f\circ h$ implique $g=h$, para todo objeto de prueba $T$ y todo par $g,h:T\to A$.
- **¿Es siempre iso una flecha mono y epi? Da un contraejemplo.**
  Respuesta: No: en un orden parcial toda flecha es mono y epi, y $1\to 2$ en $\operatorname{Div}(12)$ no tiene inversa.
- **¿Por qué $\mathbb Z\to\mathbb Q$ es epi en anillos?**
  Respuesta: Porque un homomorfismo desde $\mathbb Q$ queda fijado por sus valores en $\mathbb Z$, ya que la inversa de $q$ es única.
- **¿Qué afirmación sobre $\mathbf{Set}$ equivale al axioma de elección?**
  Respuesta: Que toda función sobreyectiva tiene una sección.
- **¿Cuál es el objeto inicial de $\mathbf{Ring}$ y cuál el terminal?**
  Respuesta: $\mathbb Z$ y el anillo cero.
- **¿Cuántos isomorfismos hay entre dos objetos terminales?**
  Respuesta: Exactamente uno.
- **¿Cuál es el dual de «toda sección es mono»?**
  Respuesta: «Toda retracción es epi».

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un monomorfismo regular y un epimorfismo extremal, y por qué en algunas categorías no todo mono es «bueno»?
   Pista: busca «regular monomorphism» y «extremal epimorphism».
2. ¿Cómo se define un subobjeto como clase de monomorfismos?
   Pista: busca «subobject as equivalence class of monomorphisms».
3. ¿Qué es una **categoría balanceada** (*balanced category*), y lo son la de grupos abelianos y la de espacios de Hausdorff compactos?
   Pista: busca «balanced category mono epi isomorphism».
4. ¿Qué es un objeto **proyectivo** (*projective object*) y qué tiene que ver con partir epimorfismos?
   Pista: busca «projective object category theory».

## Para saber más

### Para saber más

- [Monomorphism](https://en.wikipedia.org/wiki/Monomorphism) · definición, ejemplos y el caso de las categorías algebraicas, en inglés
- [Epimorphism](https://en.wikipedia.org/wiki/Epimorphism) · los epimorfismos que no son sobreyectivos en anillos y espacios, en inglés
- [Initial and terminal objects](https://en.wikipedia.org/wiki/Initial_and_terminal_objects) · ejemplos en muchas categorías, en inglés
- [Section (category theory)](https://en.wikipedia.org/wiki/Section_%28category_theory%29) · secciones y retracciones, en inglés
- [nLab: generalized element](https://ncatlab.org/nlab/show/generalized+element) · elementos desde un objeto de prueba, en inglés
- [Leinster, Basic Category Theory](https://arxiv.org/abs/1612.09375) · libro introductorio de acceso libre, en inglés
- [mathlib4: EpiMono](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/EpiMono.html) · monos y epis partidos formalizados en Lean, en inglés
- [Data.Void en Haskell](https://hackage.haskell.org/package/base/docs/Data-Void.html) · el tipo sin valores y la función absurd, en inglés
