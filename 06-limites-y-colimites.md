---
titulo: "Límites y colímites"
curso: "Teoría de categorías"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Límites y colímites

*Los pares de filas que un JOIN devuelve, dos discos cosidos por su borde que forman una esfera, un número de dígitos infinitos hacia la izquierda y los racionales armados con fracciones son dos construcciones repetidas: recortar lo que es compatible y pegar lo que debe coincidir. Este capítulo las define de una vez para cualquier diagrama, demuestra que con productos y ecualizadores se tienen todos los límites, y muestra qué funtores respetan la construcción y cuáles la rompen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [producto](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) se definió con una propiedad universal: un objeto con dos flechas hacia los factores, por el que todo otro objeto así pasa de forma única. La misma frase sirve para mucho más. Si en lugar de dos objetos sueltos se dan objetos **unidos por flechas**, y se pide que las patas hacia ellos respeten esas flechas, aparece el **límite** (*limit*). Si se dan vuelta todas las flechas, aparece el **colímite** (*colimit*). De esa única definición salen todos los ejemplos del capítulo.

> **Imagínalo así.** Armar una mudanza con condiciones es un límite: se piden todas las combinaciones de camión, chofer y horario que **cumplen a la vez** cada restricción, y nada más. Coser una pelota es un colímite: se toman piezas sueltas y se declara qué borde de una es el mismo que qué borde de otra. En el primer caso se recorta, en el segundo se pega.

## Diagramas como funtores y conos sobre un diagrama

Para hablar de «unos objetos unidos por flechas» sin escribirlos uno por uno, se usa una categoría pequeña $\mathcal J$, la **categoría índice** (*index category*), que dibuja la forma, y un funtor que la copia.

**Definición 6.1** (diagrama y cono). Un **diagrama** (*diagram*) de forma $\mathcal J$ en $\mathcal C$ es un funtor $D:\mathcal J\to\mathcal C$ con $\mathcal J$ pequeña. Un **cono** (*cone*) sobre $D$ con vértice $N$ es una familia de flechas $\nu_j:N\to Dj$, una por objeto $j$ de $\mathcal J$, tal que para toda flecha $u:i\to j$

$$
Du\circ\nu_i=\nu_j .\tag{6.1}
$$

Un **cocono** (*cocone*) con vértice $N$ es una familia $\kappa_j:Dj\to N$ con $\kappa_j\circ Du=\kappa_i$.

Las flechas $\nu_j$ son las **patas** (*legs*) del cono. No hace falta comprobar [(6.1)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-cono) en todas las flechas: si vale para $u$ y para $v$ componibles, vale para $v\circ u$, porque $D(v\circ u)\circ\nu_i=Dv\circ Du\circ\nu_i=Dv\circ\nu_j=\nu_k$. Basta con las flechas que generan $\mathcal J$, así que un diagrama se puede dibujar como un grafo, con la [categoría libre](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) de sus caminos como $\mathcal J$.

**Definición 6.2** (límite y colímite). Un **límite** de $D$ es un cono $(L,\pi_j)$ tal que para todo cono $(N,\nu_j)$ existe una única flecha $h:N\to L$ con $\pi_j\circ h=\nu_j$ para todo $j$. Un **colímite** es un cocono $(C,\iota_j)$ tal que para todo cocono $(N,\kappa_j)$ existe una única $h:C\to N$ con $h\circ\iota_j=\kappa_j$. Se escriben $\lim D$ y $\operatorname{colim}D$.

*Diagrama: **Un diagrama y sus conos.** Arriba, la forma $\mathcal J$; el funtor $D$ la copia abajo, en $\mathcal C$. Las patas del límite $L$ están en verde; todo otro cono, con vértice $N$, pasa por $L$ mediante la única flecha punteada $N\to L$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-1))

**Proposición 6.3** (el límite es único salvo un único isomorfismo). Si $(L,\pi_j)$ y $(L',\pi'_j)$ son límites de $D$, hay un único isomorfismo $\varphi:L'\to L$ con $\pi_j\circ\varphi=\pi'_j$ para todo $j$. Lo mismo vale para colímites.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-unicidad).** Como $(L,\pi_j)$ es límite, hay una única $\varphi:L'\to L$ con $\pi_j\circ\varphi=\pi'_j$. Como $L'$ también lo es, hay una única $\psi:L\to L'$ con $\pi'_j\circ\psi=\pi_j$. Entonces $\varphi\circ\psi:L\to L$ cumple $\pi_j\circ(\varphi\circ\psi)=\pi'_j\circ\psi=\pi_j$, igual que $\operatorname{id}_L$. La unicidad de la flecha del cono $(L,\pi_j)$ a sí mismo da $\varphi\circ\psi=\operatorname{id}_L$, y del mismo modo $\psi\circ\varphi=\operatorname{id}_{L'}$. Para colímites es el enunciado dual, en $\mathcal C^{op}$. $\blacksquare$

∎

Dos flechas $h,h'$ hacia un límite con $\pi_j\circ h=\pi_j\circ h'$ para todo $j$ son iguales, porque son la flecha del mismo cono.

## Ecualizadores y coecualizadores: el núcleo y el cociente

El diagrama más chico que no es un producto tiene dos flechas **paralelas** (*parallel*) $f,g:X\rightrightarrows Y$. Un cono sobre él es una flecha $h:N\to X$ con $f\circ h=g\circ h$ (la pata hacia $Y$ es $f\circ h$).

**Definición 6.4** (ecualizador y coecualizador). El **ecualizador** (*equalizer*) de $f,g:X\to Y$ es una flecha $e:E\to X$ con $f\circ e=g\circ e$ y universal: todo $h:N\to X$ con $f\circ h=g\circ h$ se escribe $h=e\circ\bar h$ con $\bar h$ única. El **coecualizador** (*coequalizer*) es una flecha $q:Y\to Q$ con $q\circ f=q\circ g$ y universal: todo $h:Y\to Z$ con $h\circ f=h\circ g$ se escribe $h=\bar h\circ q$ con $\bar h$ única.

**Proposición 6.5** (ecualizadores son monos, coecualizadores son epis). Todo ecualizador es un [monomorfismo](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) y todo coecualizador es un epimorfismo.

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-epi).** Sea $e:E\to X$ el ecualizador de $f,g$ y $a,b:N\to E$ con $e\circ a=e\circ b$. La flecha $h=e\circ a$ cumple $f\circ h=f\circ e\circ a=g\circ e\circ a=g\circ h$, así que se escribe de forma única como $e\circ\bar h$. Tanto $a$ como $b$ sirven de $\bar h$, luego $a=b$. El caso de los coecualizadores es el dual. $\blacksquare$

∎

*Diagrama: **Recortar y pegar.** Arriba, el ecualizador $E$ es la parte de $X$ donde $f$ y $g$ coinciden. Abajo, el coecualizador $Q$ es $Y$ con $f(x)$ y $g(x)$ identificados. En los dos, la flecha punteada es la única que completa el triángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-2))

**En conjuntos**, el ecualizador es $E=\{x\in X: f(x)=g(x)\}$ con la inclusión: un $h$ con $f\circ h=g\circ h$ toma sus valores en $E$, y $\bar h$ es el mismo $h$ con codominio recortado. **En grupos**, ese conjunto es un subgrupo y el mismo argumento vale con homomorfismos. **En espacios**, es el subconjunto con la [topología de subespacio](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), que hace continua a $\bar h$. El caso especial $g=1$, el homomorfismo trivial, es el **núcleo** (*kernel*): $\ker f=\operatorname{eq}(f,1)$.

**El coecualizador pide más trabajo**, porque los pares $(f(x),g(x))$ no forman una relación de equivalencia. En $\mathbf{Set}$ se toma la menor equivalencia $\sim$ de $Y$ que los contiene (cerrarla por reflexividad, simetría y transitividad, ver [relaciones de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)) y $Q=Y/{\sim}$.

**Proposición 6.6** (el coecualizador en conjuntos, grupos y espacios). En $\mathbf{Set}$, $q:Y\to Y/{\sim}$ es el coecualizador. En $\mathbf{Grp}$, es el cociente $H/N$ por el menor subgrupo normal $N$ de $H=Y$ que contiene todos los $f(x)g(x)^{-1}$. En $\mathbf{Top}$, es $Y/{\sim}$ con la topología cociente.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-coeq-set).** **Conjuntos.** $q\circ f=q\circ g$ por construcción. Si $h\circ f=h\circ g$, la relación $y\approx y'\iff h(y)=h(y')$ es una equivalencia que contiene los pares $(f(x),g(x))$, luego contiene $\sim$. Así $h$ es constante en cada clase y define $\bar h[y]=h(y)$, la única con $\bar h\circ q=h$ porque $q$ es sobreyectiva.

**Grupos.** $q\circ f=q\circ g$ porque $f(x)g(x)^{-1}\in N=\ker q$. Si $h\circ f=h\circ g$, cada $f(x)g(x)^{-1}$ está en $\ker h$, que es [normal](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html), luego $N\subseteq\ker h$ y $h$ factoriza de forma única por $H/N$.

**Espacios.** Como en conjuntos se obtiene una única $\bar h$; es continua porque, para $U$ abierto de $Z$, $q^{-1}(\bar h^{-1}U)=h^{-1}U$ es abierto, que es la definición de la topología cociente. $\blacksquare$

∎

El **conúcleo** (*cokernel*) $\operatorname{coeq}(f,1)$ de $f:G\to H$ es $H/N$ con $N$ el subgrupo normal generado por la imagen (que por sí sola no tiene por qué ser normal): si $G=\mathbb Z/2$ entra en $S_3$ como una transposición, $N=S_3$.

> **Laboratorio interactivo: El coecualizador: dos funciones paralelas y el cociente que identifica sus imágenes, con las clases coloreadas**
>
> Define $f$ y $g$ de tres a cinco elementos y mira las clases en que se parte $Y$. Toca los puntos de $Y$ para elegir una función $h$ de $Y$ en $\{0,1\}$: la lectura dice si $h\circ f=h\circ g$ y, en ese caso, la única $\bar h$ sobre el cociente. Arranca con $f=(1,2,4)$ y $g=(2,3,5)$, cuyas clases son $\{1,2,3\}$ y $\{4,5\}$.
>
> Cambia f y g con las listas. Toca los puntos de Y para definir una función h: Y → {0, 1} y mira cuándo pasa por Q.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-1

## Productos fibrados y sumas amalgamadas: la intersección, la preimagen y el pegado de espacios

**Definición 6.7** (producto fibrado y suma amalgamada). El **producto fibrado** (*pullback*) de $X\xrightarrow{f}Z\xleftarrow{g}Y$ es el límite de ese diagrama: un objeto $P$ con $p:P\to X$, $q:P\to Y$, $f\circ p=g\circ q$, universal. La **suma amalgamada** o pegado (*pushout*) de $X\xleftarrow{f}C\xrightarrow{g}Y$ es el colímite dual, y se escribe $X\sqcup_CY$.

En $\mathbf{Set}$ el producto fibrado es el conjunto de pares que coinciden en el destino:

$$
\begin{gathered}
X\times_Z Y=\\
\{(x,y): f(x)=g(y)\} .
\end{gathered}\tag{6.2}
$$

**Demostración.** Las proyecciones cumplen $f\circ p=g\circ q$. Un cono $(a:N\to X,\ b:N\to Y)$ con $f\circ a=g\circ b$ da $n\mapsto(a(n),b(n))$, que cae en el conjunto de [(6.2)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-fibrado) y es la única flecha que compone con $p$ y $q$ a $a$ y $b$. $\blacksquare$

∎

En $\mathbf{Grp}$ es el mismo conjunto, subgrupo de $X\times Y$; en $\mathbf{Top}$, el subespacio de $X\times Y$. Dos casos tienen nombre propio. Si $g$ es la inclusión de un subconjunto $S\subseteq Z$, el producto fibrado es la **preimagen** (*preimage*) $f^{-1}(S)$. Si $f$ y $g$ son inclusiones de $S$ y $T$, es la **intersección** (*intersection*) $S\cap T$.

**Ejemplo 6.8** (pares que coinciden). Sea $f:\{1,2,3,4\}\to\{0,1\}$ la paridad ($f(1)=f(3)=1$) y $g:\{a,b,c\}\to\{0,1\}$ con $g(a)=0$, $g(b)=g(c)=1$. El producto fibrado son los $6$ pares $(1,b)$, $(1,c)$, $(2,a)$, $(3,b)$, $(3,c)$ y $(4,a)$.

Eso es un `JOIN` por igualdad de **SQL** (*Structured Query Language*, lenguaje de consulta estructurado): la tabla $X$ con su columna $f$, la tabla $Y$ con $g$, y la condición `ON X.f = Y.g`.

*Diagrama: **El producto fibrado como tabla.** Abajo, los doce pares de $X\times Y$; los seis marcados son los que cumplen $f(x)=g(y)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-3))

**Proposición 6.9** (el producto fibrado de un mono es un mono). Si $g:Y\to Z$ es mono y $P$ es el producto fibrado de $f$ y $g$, entonces $p:P\to X$ es mono.

**Demostración · [Proposición 6.9](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-fibrado).** Sean $a,b:N\to P$ con $p\circ a=p\circ b$. Entonces $g\circ q\circ a=f\circ p\circ a=f\circ p\circ b=g\circ q\circ b$, y como $g$ es mono, $q\circ a=q\circ b$. Las dos flechas tienen las mismas componentes $p$ y $q$, así que $a=b$. $\blacksquare$

∎

El lema siguiente permite pegar cuadrados.

**Teorema 6.10** (pegado de productos fibrados). En dos cuadrados conmutativos adyacentes, con arriba $A\xrightarrow{f}B\xrightarrow{g}C$, abajo $D\xrightarrow{h}E\xrightarrow{k}F$ y verticales $a,b,c$, suponga que el derecho es un producto fibrado. Entonces el izquierdo es un producto fibrado si y solo si el rectángulo completo (de lados $g\circ f$, $a$, $c$, $k\circ h$) lo es.

*Diagrama: **El lema de pegado.** Si el cuadrado 2 es fibrado, comprobar el cuadrado 1 es lo mismo que comprobar el rectángulo completo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-4))

**Demostración · [Teorema 6.10](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-pegado).** (⇒) Sean $x:T\to C$ y $y:T\to D$ con $c\circ x=k\circ h\circ y$. Como el derecho es fibrado, el cono $(x,h\circ y)$ da un único $z:T\to B$ con $g\circ z=x$ y $b\circ z=h\circ y$. Como el izquierdo es fibrado, el cono $(z,y)$ (pues $b\circ z=h\circ y$) da un único $w:T\to A$ con $f\circ w=z$ y $a\circ w=y$. Entonces $g\circ f\circ w=x$. Si $w'$ también cumple $g\circ f\circ w'=x$ y $a\circ w'=y$, entonces $g\circ(f\circ w')=x$ y $b\circ(f\circ w')=h\circ a\circ w'=h\circ y$, así que $f\circ w'=z$ por la unicidad en el derecho; luego $w'=w$ por la del izquierdo.

(⇐) Sean $z:T\to B$ y $y:T\to D$ con $b\circ z=h\circ y$. Entonces $c\circ g\circ z=k\circ b\circ z=k\circ h\circ y$, y el rectángulo da un único $w$ con $g\circ f\circ w=g\circ z$ y $a\circ w=y$. Falta $f\circ w=z$: las dos tienen $g\circ(f\circ w)=g\circ z$ y $b\circ(f\circ w)=h\circ a\circ w=h\circ y=b\circ z$, y el derecho, fibrado, dice que hay una sola flecha con esas componentes. Si $w'$ cumple $f\circ w'=z$ y $a\circ w'=y$, entonces $g\circ f\circ w'=g\circ z$, y la unicidad del rectángulo da $w'=w$. $\blacksquare$

∎

**La suma amalgamada** pega. En $\mathbf{Set}$ es $X\sqcup Y$ con $f(c)$ identificado con $g(c)$ para cada $c\in C$: es el coecualizador de las dos flechas $C\rightrightarrows X\sqcup Y$, y por la [Proposición 6.6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-coeq-set) tiene la propiedad universal. En $\mathbf{Top}$ es ese cociente con la topología cociente, y en $\mathbf{Grp}$ es el **producto libre amalgamado** (*amalgamated free product*) $(X*Y)/N$, con $N$ el normal generado por los $f(c)g(c)^{-1}$. Si $C$ es el grupo trivial queda el coproducto.

**Observación 6.11** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entra en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)): el producto libre de los dos cíclicos, con palabras reducidas en $a$ y $b,b^2$. Es el pegado de $\mathbb Z/2\leftarrow1\to\mathbb Z/3$.

**Teorema 6.12** (la circunferencia es un pegado de dos intervalos). Sean $I_1,I_2$ dos copias de $[0,1]$ y $C=\{0,1\}$ con las dos inclusiones de los extremos. Entonces $I_1\sqcup_CI_2\cong S^1$.

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-circulo).** Sean $u(t)=(\cos\pi t,\sin\pi t)$ en $I_1$ y $v(t)=(\cos\pi t,-\sin\pi t)$ en $I_2$. Coinciden en $t=0$ y $t=1$, así que por la propiedad universal dan una continua $\varphi:I_1\sqcup_CI_2\to S^1$. Es sobreyectiva (arco superior e inferior) e inyectiva, porque los dos arcos solo comparten sus extremos, que ya están identificados. La suma es [compacta](https://aaramirez.github.io/mate-topologia/08-compacidad.html) (imagen continua de $I_1\sqcup I_2$) y $S^1$ es [de Hausdorff](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html); una biyección continua de un compacto a un Hausdorff es un homeomorfismo. $\blacksquare$

∎

Dos discos pegados por su borde dan una esfera con el mismo argumento, mandando un disco al hemisferio norte y otro al sur. Una advertencia: el pegado no respeta las deformaciones. Si en $D^2\leftarrow S^1\to D^2$ se cambia cada disco, **contraíble** (*contractible*: se puede encoger de forma continua hasta un punto), por un punto, la suma de $\ast\leftarrow S^1\to\ast$ es un solo punto, no una esfera.

*Diagrama: **Dos pegados.** Con $C$ dos puntos, dos intervalos cierran una circunferencia; con $C$ una circunferencia, dos discos cierran una esfera.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-5))

> **Laboratorio interactivo: El pegado de espacios: elige dos espacios y una parte común y mira la suma amalgamada**
>
> Elige qué se pega y arrastra el deslizador de la unión disjunta al espacio pegado. Las líneas punteadas unen los puntos que se vuelven uno. La lectura lleva la **característica de Euler** (*Euler characteristic*: en una figura armada con celdas, vértices menos aristas más caras, y así alternando) $\chi(A)+\chi(B)-\chi(C)$, que para piezas pegadas así, **complejos celulares** (*cell complexes*, espacios armados pegando discos de distintas dimensiones), da la del resultado: $0$ para la circunferencia y $2$ para la esfera.
>
> Las líneas punteadas unen los puntos que la suma amalgamada vuelve uno solo. Mueve el deslizador de 0 (unión disjunta) a 100 (pegado).
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-2

Los dos límites y los dos colímites, en los cuatro mundos:

*Diagrama: **Los cuatro mundos.** En $\mathbf{Tip}$, los tipos con funciones totales del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), el ecualizador pediría un tipo «los $x$ con $f(x)=g(x)$» y los coecualizadores un tipo cociente. Lenguajes con tipos dependientes, como Lean, tienen `Subtype` y `Quot`; en un lenguaje como Haskell no hay una manera general de escribirlos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-6))

## El límite y el colímite en general

Cambiando la forma de $\mathcal J$ se obtienen todas las construcciones anteriores y más.

*Diagrama: **La forma decide el nombre.** El límite y el colímite de cada forma. En la forma «llegan», el colímite es el propio objeto de llegada; en «salen», el límite es el objeto de salida.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-7))

**Proposición 6.13** (cuando la forma tiene un extremo). Si $\mathcal J$ tiene un objeto inicial $i_0$, entonces $\lim D\cong Di_0$. Si tiene un objeto terminal $t$, entonces $\operatorname{colim}D\cong Dt$.

**Demostración · [Proposición 6.13](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inicial).** Sea $u_j:i_0\to j$ la única flecha. Las $Du_j$ forman un cono con vértice $Di_0$. Todo cono $(N,\nu_j)$ cumple $\nu_j=Du_j\circ\nu_{i_0}$, así que $h=\nu_{i_0}$ es la flecha buscada; y es única porque $\pi_{i_0}=Du_{i_0}=\operatorname{id}$. El segundo enunciado es el dual. $\blacksquare$

∎

**Observación 6.14** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) tiene una flecha $a\to b$ si $a\mid b$. En un orden, los diagramas conmutan solos y un cono es una cota inferior: **el límite es el ínfimo** de los objetos (aquí, el máximo común divisor) y el colímite es el supremo (el mínimo común múltiplo). El producto fibrado de $4\to12\leftarrow 6$ es $2$, igual que el producto $4\times 6$.

**Observación 6.15** (La galería). **El grupo como categoría $\mathbf BG$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). Un funtor $X:\mathbf BG\to\mathbf{Set}$ es un conjunto con una [acción](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html) de $G$. Un cono con vértice $N$ es una función $\nu:N\to X$ con $g\cdot\nu(n)=\nu(n)$, así que $\lim X$ son los **puntos fijos** (*fixed points*). Un cocono es una función constante en las órbitas, así que $\operatorname{colim}X$ es el **conjunto de órbitas** (*orbits*). Para $S_3$ actuando en $\{1,2,3\}$: ningún punto fijo y una sola órbita.

> **Laboratorio interactivo: El constructor de diagramas: dibuja un diagrama en Set con conjuntos pequeños y mira su límite y su colímite calculados**
>
> Elige la forma, el tamaño de cada conjunto y el valor de cada función; arrastra los objetos. La lectura da las familias compatibles (el límite) y las clases de la unión disjunta (el colímite). Arranca con el producto fibrado de la paridad del ejemplo de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-3

### Práctica (en la terminal): Límites y colímites de diagramas finitos de conjuntos como familias compatibles y clases

Vas a calcular el límite de un diagrama como el subconjunto del producto de las familias compatibles, y el colímite como la unión disjunta con lo identificado. Usa la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con `catfin.py` y el entorno activado.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `limites.py` y ejecútalo con `python limites.py`. La forma $\mathcal J$ es una categoría de `catfin.py`; el diagrama son los diccionarios `X` (conjuntos) y `D` (funciones).

```
"""Límites y colímites de diagramas finitos de conjuntos. Usa catfin.py (capítulo 1)."""
import sys
from itertools import product

from catfin import Categoria

sys.stdout.reconfigure(encoding="utf8")

def flechas_propias(J):
    return [u for u in J.flechas if not u.startswith("id_")]

def limite(J, X, D):
    """Familias (x_j) compatibles: D[u](x_i) == x_j para cada flecha u: i → j."""
    res = []
    for fam in product(*(X[j] for j in J.objetos)):
        x = dict(zip(J.objetos, fam))
        if all(D[u][x[J.dom(u)]] == x[J.cod(u)] for u in flechas_propias(J)):
            res.append(x)
    return res

def colimite(J, X, D):
    """Clases de la unión disjunta: se pega (i, x) con (j, D[u](x))."""
    padre = {(j, x): (j, x) for j in J.objetos for x in X[j]}

    def raiz(a):
        while padre[a] != a:
            a = padre[a]
        return a

    for u in flechas_propias(J):
        for x in X[J.dom(u)]:
            padre[raiz((J.dom(u), x))] = raiz((J.cod(u), D[u][x]))
    clases = {}
    for a in padre:
        clases.setdefault(raiz(a), []).append(a)
    return list(clases.values())

# Producto fibrado: el diagrama X → Z ← Y
cospan = Categoria("XYZ", {"f": ("X", "Z"), "g": ("Y", "Z")}, {})
X = {"X": [1, 2, 3, 4], "Y": ["a", "b", "c"], "Z": [0, 1]}
D = {"f": {1: 1, 2: 0, 3: 1, 4: 0}, "g": {"a": 0, "b": 1, "c": 1}}
L = limite(cospan, X, D)
pares = [(x["X"], x["Y"]) for x in L]
print("producto fibrado:", pares)
directo = [(x, y) for x in X["X"] for y in X["Y"] if D["f"][x] == D["g"][y]]
print("es el conjunto de pares con f(x) = g(y):", pares == directo)
print("colímite del mismo diagrama:", len(colimite(cospan, X, D)), "clases (tantas como Z)")

# Ecualizador y coecualizador: dos flechas paralelas
par = Categoria("XY", {"f": ("X", "Y"), "g": ("X", "Y")}, {})
X2 = {"X": [1, 2, 3], "Y": [1, 2, 3, 4, 5]}
D2 = {"f": {1: 1, 2: 2, 3: 4}, "g": {1: 2, 2: 3, 3: 5}}
D3 = {"f": D2["f"], "g": {1: 1, 2: 3, 3: 4}}
print("ecualizador de f y g′ = (1, 3, 4):", [x["X"] for x in limite(par, X2, D3)])
clases = colimite(par, X2, D2)
print("coecualizador:", sorted(sorted(y for o, y in c if o == "Y") for c in clases))

# Límite inverso finito: Z/5 ← Z/25 ← Z/125 con las reducciones
cadena = Categoria([1, 2, 3], {"r21": (2, 1), "r32": (3, 2), "r31": (3, 1)},
                   {("r21", "r32"): "r31"})
Xp = {k: list(range(5 ** k)) for k in (1, 2, 3)}
Dp = {"r21": {a: a % 5 for a in Xp[2]}, "r32": {a: a % 25 for a in Xp[3]},
      "r31": {a: a % 5 for a in Xp[3]}}
hilos = limite(cadena, Xp, Dp)
print("límite de la torre hasta 5^3:", len(hilos), "hilos")
raiz = [(h[1], h[2], h[3]) for h in hilos if (h[3] ** 2 + 1) % 125 == 0]
print("hilos con x² = −1:", raiz)

# Hom(T, -) conserva el límite: contar flechas desde T = {1, 2}
T = [1, 2]
desde_T = list(product(L, repeat=len(T)))
compatibles = [(a, b, c) for a in product(X["X"], repeat=2) for b in product(X["Y"], repeat=2)
               for c in product(X["Z"], repeat=2)
               if all(D["f"][a[t]] == c[t] and D["g"][b[t]] == c[t] for t in range(2))]
print("|Hom(T, lim D)| =", len(desde_T), "; |lim Hom(T, D)| =", len(compatibles))
```

2. La salida en esta máquina:

```
producto fibrado: [(1, 'b'), (1, 'c'), (2, 'a'), (3, 'b'), (3, 'c'), (4, 'a')]
es el conjunto de pares con f(x) = g(y): True
colímite del mismo diagrama: 2 clases (tantas como Z)
ecualizador de f y g′ = (1, 3, 4): [1, 3]
coecualizador: [[1, 2, 3], [4, 5]]
límite de la torre hasta 5^3: 125 hilos
hilos con x² = −1: [(2, 7, 57), (3, 18, 68)]
|Hom(T, lim D)| = 36 ; |lim Hom(T, D)| = 36
```

**Qué observar:** el producto fibrado de dos funciones a un mismo conjunto es exactamente el conjunto de pares que coinciden en el destino; la torre finita tiene tantos hilos como elementos su último nivel ($125$), porque los otros se obtienen reduciendo, y la [Proposición 6.13](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inicial) lo explica.

## Teorema: con productos y ecualizadores hay todos los límites, con demostración

La idea es siempre la misma: tomar todo el producto y **recortar** con un ecualizador las familias que respetan las flechas.

**Teorema 6.16** (límites a partir de productos y ecualizadores). Sea $\mathcal C$ una categoría con ecualizadores y con productos de familias indexadas por $\operatorname{Ob}\mathcal J$ y por $\operatorname{Mor}\mathcal J$. Entonces todo diagrama $D:\mathcal J\to\mathcal C$ tiene límite.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-existencia).** Sean

$$
\begin{gathered}
P=\prod_{j\in\operatorname{Ob}\mathcal J}Dj,\\
Q=\prod_{u:i\to j}Dj ,
\end{gathered}
$$

con proyecciones $\pi_j$ de $P$ y $\rho_u$ de $Q$. Las flechas $s,t:P\rightrightarrows Q$ se definen por sus componentes:

$$
\begin{gathered}
\rho_u\circ s=\pi_j,\\
\rho_u\circ t=Du\circ\pi_i\\
(u:i\to j).
\end{gathered}\tag{6.3}
$$

Sea $e:E\to P$ el ecualizador de $s$ y $t$, y $\lambda_j=\pi_j\circ e$.

**Las $\lambda_j$ forman un cono.** Para $u:i\to j$: $Du\circ\lambda_i=Du\circ\pi_i\circ e=\rho_u\circ t\circ e=\rho_u\circ s\circ e=\pi_j\circ e=\lambda_j$.

**Es universal.** Sea $(N,\nu_j)$ un cono y $n=\langle\nu_j\rangle:N\to P$ la flecha del producto. Para cada $u$, $\rho_u\circ s\circ n=\pi_j\circ n=\nu_j$ y $\rho_u\circ t\circ n=Du\circ\pi_i\circ n=Du\circ\nu_i$; por [(6.1)](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#eq:cat06-cono) son iguales. Como las $\rho_u$ determinan las flechas a $Q$, $s\circ n=t\circ n$, y la propiedad del ecualizador da $h:N\to E$ única con $e\circ h=n$, es decir $\lambda_j\circ h=\nu_j$. Si $h'$ también cumple $\lambda_j\circ h'=\nu_j$, entonces $\pi_j\circ(e\circ h')=\pi_j\circ n$ para todo $j$, luego $e\circ h'=n$ y $h'=h$ porque $e$ es mono ([Proposición 6.5](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-mono-epi)). $\blacksquare$

∎

*Diagrama: **Construir un límite.** Los pasos del teorema, en orden, con la condición que hay que comprobar al principio.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-8))

**Corolario 6.17** (límites finitos). Una categoría tiene todos los límites finitos si tiene objeto terminal, productos binarios y ecualizadores; también si tiene objeto terminal y productos fibrados.

**Demostración · [Corolario 6.17](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-finitos).** Con terminal y productos binarios se forman por inducción todos los productos finitos ($n=0$ es el terminal), y para $\mathcal J$ finita basta el teorema. Con terminal $1$ y productos fibrados, $X\times Y$ es el producto fibrado de $X\to1\leftarrow Y$. El ecualizador de $f,g:X\to Y$ es el producto fibrado de $\langle f,g\rangle:X\to Y\times Y$ y la diagonal $\Delta:Y\to Y\times Y$: un cono es un par $n:N\to X$, $m:N\to Y$ con $\langle f,g\rangle\circ n=\Delta\circ m$, es decir $f\circ n=m=g\circ n$, que es una flecha $n$ que iguala $f$ y $g$. $\blacksquare$

∎

Dicho al revés: $\mathbf{Set}$, $\mathbf{Grp}$ y $\mathbf{Top}$ tienen productos y ecualizadores de cualquier tamaño pequeño, así que tienen **todos los límites pequeños**. Son categorías **completas** (*complete*). El dual del teorema (coproductos y coecualizadores dan colímites) las hace también **cocompletas** (*cocomplete*): uniones disjuntas y cocientes en conjuntos, productos libres y cocientes en grupos, sumas y topología cociente en espacios. En mathlib, la biblioteca de Lean, el teorema es `has_limits_of_hasEqualizers_and_products`.

> **Laboratorio interactivo: El límite con productos y ecualizadores: sigue la demostración sobre un diagrama concreto y mira el subconjunto que se recorta**
>
> Avanza por los cuatro pasos. En el diagrama puedes ver la familia elegida en cada objeto y, desde el paso 3, qué flechas cumple. Arranca con el producto fibrado: $4\cdot3\cdot2=24$ familias de las que quedan $6$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-4

## Límites dirigidos e inversos: los enteros p-ádicos como límite y Q como colímite

Un **conjunto dirigido** (*directed set*) es un conjunto ordenado no vacío en el que dos elementos cualesquiera tienen una cota superior, como los naturales, o los enteros positivos con la divisibilidad. Sobre él se arman dos clases de diagramas, y sus nombres se cruzan:

| Flechas | Nombre del libro clásico | Qué es en categorías |
|---|---|---|
| $X_i\to X_j$ si $i\le j$ | límite directo, inductivo o **dirigido** (*direct limit*) | un **colímite** |
| $X_j\to X_i$ si $i\le j$ | límite **inverso** o proyectivo (*inverse limit*) | un **límite** |

Cuidado: «límite dirigido» suele nombrar un **colímite**, y «límite inverso», un límite.

### Los enteros p-ádicos

Fije un primo $p$. Las reducciones $\mathbb Z/p^{k+1}\to\mathbb Z/p^k$ forman una torre $\dots\to\mathbb Z/p^3\to\mathbb Z/p^2\to\mathbb Z/p$.

**Definición 6.18** (enteros p-ádicos). El anillo de los **enteros $p$-ádicos** (*p-adic integers*) es $\mathbb Z_p=\lim_k\mathbb Z/p^k$. Un elemento es un **hilo** (*thread*) $(x_1,x_2,\dots)$ con $x_k\in\mathbb Z/p^k$ y $x_{k+1}\equiv x_k\pmod{p^k}$.

Por el teorema de existencia, en conjuntos es el conjunto de hilos; las operaciones componente a componente lo hacen un anillo, y con ellas es el límite en $\mathbf{Ring}$, porque la flecha que sale de un cono es un homomorfismo. Los enteros entran: $n\mapsto(n\bmod p^k)_k$ es inyectiva, pues un $n\ne0$ no es divisible por todas las potencias de $p$. El número $-1$ en $\mathbb Z_2$ es $(1,3,7,15,31,63,\dots)$: todos los dígitos binarios en $1$. Cada hilo es una sucesión de dígitos $d_i\in\{0,\dots,p-1\}$ con $x_k=\sum_{i<k}d_ip^i$, así que $\mathbb Z_p$ es **no numerable** (*uncountable*).

*Diagrama: **La torre 2-ádica.** Cada nodo tiene dos hijos, los que se reducen a él. Un entero 2-ádico es un camino infinito que baja; el de $-1$ está resaltado.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-9))

**Proposición 6.19** (quién tiene inverso). Un $a\in\mathbb Z_p$ es invertible si y solo si $a_1\ne0$ en $\mathbb Z/p$.

**Demostración · [Proposición 6.19](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-inverso).** Si $ab=1$, entonces $a_1b_1=1$ y $a_1\ne0$. Al revés, si $a_1\ne0$, cada $a_k$ es primo con $p$ y tiene un inverso $b_k$ en $\mathbb Z/p^k$. Reducir $a_{k+1}b_{k+1}=1$ módulo $p^k$ da un inverso de $a_k$, que es único: $b_{k+1}$ se reduce a $b_k$. El hilo $b$ es el inverso. $\blacksquare$

∎

Con $p=5$, el $3$ es invertible y $1/3$ es un entero $5$-ádico: $(2,17,42,417,1042,10417,\dots)$. También hay raíces de ecuaciones que $\mathbb Q$ no tiene.

**Teorema 6.20** (levantar una raíz cuadrada). Sea $p$ un primo impar, $c\in\mathbb Z$ no divisible por $p$ y $x_1$ con $x_1^2\equiv c\pmod p$. Hay un único $x\in\mathbb Z_p$ con $x^2=c$ y primera componente $x_1$.

**Demostración · [Teorema 6.20](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-hensel).** Supongamos construido $x_k$ con $x_k^2\equiv c\pmod{p^k}$, único entre los que se reducen a $x_1$. Los levantamientos son $x_k+tp^k$ con $t\in\mathbb Z/p$, y

$$
\begin{gathered}
(x_k+tp^k)^2\equiv\\
x_k^2+2x_ktp^k\pmod{p^{k+1}},
\end{gathered}
$$

porque $p^{2k}$ es divisible por $p^{k+1}$. Escribiendo $x_k^2=c+mp^k$, la condición es $m+2x_kt\equiv0\pmod p$. Como $p$ es impar y $x_k\equiv x_1\not\equiv0$, el número $2x_k$ es invertible y hay un $t$ y solo uno. El hilo resultante está en $\mathbb Z_p$ y su cuadrado es $c$. $\blacksquare$

∎

Con $p=5$ y $c=-1$, desde $x_1=2$ salen $2,7,57,182,2057,14557$: hay en $\mathbb Z_5$ un número cuyo cuadrado es $-1$. Con $p=7$ y $c=2$, desde $3$: $3,10,108,2166,4567,38181$. El teorema es el caso más simple del **lema de Hensel** (*Hensel's lemma*).

> **Laboratorio interactivo: Los p-ádicos como límite: elige p y mira la torre Z/p, Z/p², Z/p³ y un entero p-ádico como hilo que la recorre**
>
> Elige el primo y qué número buscar, o toca las casillas para armar un hilo dígito a dígito. Cada fila muestra los $p$ elementos que se reducen al elegido de arriba. Arranca con la raíz de $-1$ en $\mathbb Z_5$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-lab-5

### Q como colímite

Para cada $n\ge1$ sea $\frac1n\mathbb Z=\{a/n:a\in\mathbb Z\}\subset\mathbb Q$. Si $n\mid m$, hay una inclusión $\frac1n\mathbb Z\hookrightarrow\frac1m\mathbb Z$. El índice (los positivos con la divisibilidad) es dirigido: $n$ y $m$ tienen la cota $nm$.

**Proposición 6.21** (los racionales son un colímite). $\mathbb Q=\operatorname{colim}_n\frac1n\mathbb Z$ en la categoría $\mathbf{Ab}$ de grupos abelianos.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-q).** Sean $\varphi_n:\frac1n\mathbb Z\to H$ homomorfismos compatibles con las inclusiones. Se define $\varphi(a/n)=\varphi_n(a/n)$. Está bien definida: si $a/n=b/m$, las dos fracciones están en $\frac1{nm}\mathbb Z$ y por compatibilidad $\varphi_n(a/n)=\varphi_{nm}(a/n)=\varphi_{nm}(b/m)=\varphi_m(b/m)$. Es un homomorfismo porque dos racionales están juntos en algún $\frac1N\mathbb Z$ y allí $\varphi=\varphi_N$. Y es la única, porque todo racional está en algún $\frac1n\mathbb Z$. $\blacksquare$

∎

Las mismas piezas con otras flechas dan otra cosa: con las inclusiones $\mathbb Z/p\to\mathbb Z/p^2\to\cdots$ (multiplicar por $p$) el colímite es el **grupo de Prüfer** (*Prüfer group*) $\mathbb Z(p^\infty)$; con las reducciones, el límite es $\mathbb Z_p$. El [cuerpo de fracciones](https://aaramirez.github.io/mate-algebra/07-cuerpo-de-fracciones.html) da otra propiedad universal de $\mathbb Q$.

## Los funtores hom conservan límites; qué funtores conmutan con qué

**Teorema 6.22** (Hom(A, −) conserva límites). Si $(L,\pi_j)$ es un límite de $D:\mathcal J\to\mathcal C$ (localmente pequeña), entonces $\operatorname{Hom}(A,L)$ con las funciones $h\mapsto\pi_j\circ h$ es el límite de $\operatorname{Hom}(A,D-):\mathcal J\to\mathbf{Set}$.

**Demostración · [Teorema 6.22](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-hom).** El límite en conjuntos son las familias compatibles: $(\nu_j\in\operatorname{Hom}(A,Dj))$ con $Du\circ\nu_i=\nu_j$, que son exactamente los conos con vértice $A$. Por la propiedad universal de $L$, cada uno es $(\pi_j\circ h)_j$ para un único $h:A\to L$. $\blacksquare$

∎

Por dualidad, $\operatorname{Hom}(-,B)$ convierte colímites en límites: $\operatorname{Hom}(\operatorname{colim}D,B)\cong\lim\operatorname{Hom}(D-,B)$. En cambio, un funtor hom **no** conserva colímites: $\operatorname{Hom}(2,1+1)$ tiene $4$ elementos y $\operatorname{Hom}(2,1)+\operatorname{Hom}(2,1)$ tiene $2$.

**Observación 6.23** (La galería). **Los grupos pequeños** (entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)). Como $V_4=\mathbb Z/2\times\mathbb Z/2$, el teorema dice que $|\operatorname{Hom}(G,V_4)|=|\operatorname{Hom}(G,\mathbb Z/2)|^2$: para $G=\mathbb Z/2,\mathbb Z/3,\mathbb Z/4,\mathbb Z/6,V_4,S_3$, los conteos $2,1,2,2,4,2$ se elevan a $4,1,4,4,16,4$. Y como $\mathbb Z/6\cong\mathbb Z/2\times\mathbb Z/3$, $|\operatorname{Hom}(V_4,\mathbb Z/6)|=4\cdot1=4$.

**Límites con límites.** Se puede calcular un límite de dos variables una variable a la vez.

**Proposición 6.24** (los límites conmutan entre sí). Sea $D:\mathcal I\times\mathcal J\to\mathcal C$ y suponga que existen los límites en cada variable: $\lim_jD(i,j)$ para cada $i$ y $\lim_iD(i,j)$ para cada $j$. Si existe uno de $\lim_i\lim_jD(i,j)$, $\lim_j\lim_iD(i,j)$ o $\lim_{\mathcal I\times\mathcal J}D$, existen los tres y son isomorfos.

**Demostración · [Proposición 6.24](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-fubini).** Sea $L_i=\lim_jD(i,j)$, un funtor de $i$ por la propiedad universal. Un cono sobre $D$ en $\mathcal I\times\mathcal J$ con vértice $N$ es, para cada $i$, un cono sobre $D(i,-)$, o sea una flecha $\nu_i:N\to L_i$, y la compatibilidad en la variable $i$ dice que las $\nu_i$ forman un cono sobre $i\mapsto L_i$. Las dos clases de conos se corresponden una a una, luego sus límites son el mismo objeto. El mismo argumento, con las variables cambiadas y los límites $\lim_iD(i,j)$, da el otro orden. $\blacksquare$

∎

**Colímites con límites.** En general no conmutan: $(A+B)\times(C+D)$ tiene cuatro bloques y $(A\times C)+(B\times D)$ solo dos. Pero los **colímites dirigidos** sí conmutan con los límites finitos en conjuntos.

**Teorema 6.25** (colímites dirigidos y límites finitos en conjuntos). Sea $I$ dirigido y $\mathcal J$ finita. Para diagramas $X_i(j)$ en $\mathbf{Set}$, funtoriales en $i\in I$ y en $j\in\mathcal J$, la flecha natural $\operatorname{colim}_i\lim_{\mathcal J}X_i\to\lim_{\mathcal J}\operatorname{colim}_iX_i$ es biyectiva.

**Demostración · [Teorema 6.25](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-dirigido).** En $\operatorname{colim}_iY_i$, $(i,y)\sim(i',y')$ significa que en algún $k\ge i,i'$ sus imágenes coinciden; la dirección de $I$ da la transitividad. Por el [Corolario 6.17](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#cat06-finitos) basta comprobarlo para el terminal, productos binarios y ecualizadores, porque la construcción del teorema de existencia es natural.

**Terminal:** con todos los $Y_i$ de un punto, todos se identifican ($I$ no es vacío) y queda un punto.

**Productos:** $[i,(x,y)]\mapsto([i,x],[i,y])$ es sobreyectiva, porque $[i,x]$ y $[j,y]$ se llevan a un $k$ común. Es inyectiva, porque si $[i,x]=[j,x']$ y $[i,y]=[j,y']$, hay $k_1$ y $k_2$ donde coinciden y una cota de ambos donde coinciden las parejas.

**Ecualizadores:** sea $E_i=\operatorname{eq}(f_i,g_i)\subseteq X_i$. La flecha $\operatorname{colim}E_i\to\operatorname{colim}X_i$ es inyectiva (la igualdad en $X_k$ es igualdad en $E_k$) y su imagen iguala $f$ y $g$. Y si $f[i,x]=g[i,x]$ en el colímite, en algún $k$ las imágenes coinciden, así que la imagen de $x$ en $X_k$ está en $E_k$. $\blacksquare$

∎

El teorema vale igual en grupos y anillos, donde estos colímites y límites se calculan sobre los conjuntos de base. Con límites infinitos falla: si $X_n=\{1,\dots,n\}$, el colímite de los productos numerables $X_n^{\mathbb N}$ son las sucesiones **acotadas** de naturales, mientras que $(\operatorname{colim}X_n)^{\mathbb N}$ son todas. Por otra parte, los [adjuntos derechos](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html), como el olvidadizo $U:\mathbf{Grp}\to\mathbf{Set}$, conservan todos los límites, y $\operatorname{Hom}(A,-)$ es la base del [lema de Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html).

*Diagrama: **Qué conmuta con qué.** En verde lo que siempre conmuta; en naranja los contraejemplos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html#06-diagrama-10))

> **En la práctica.** **Las construcciones que ya se usan.** El `JOIN` por igualdad de una base de datos relacional es un producto fibrado, con dos matices: SQL trabaja con **multiconjuntos** (*multisets*, con filas repetidas) y una clave `NULL` no iguala a ninguna, ni a otra `NULL`. **CQL** (*Categorical Query Language*, lenguaje de consultas categórico) migra e integra datos entre esquemas tratando la base de datos entera (una instancia) como un funtor, en el que cada tabla es la imagen de un objeto del esquema. Catlab.jl, de AlgebraicJulia, calcula productos fibrados y sumas amalgamadas de conjuntos finitos y de grafos, y con ellas reescribe redes. Y el pegado de complejos celulares, que es una suma amalgamada, es como se construyen en [topología algebraica](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html) los espacios cuyos grupos se calculan con van Kampen.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Sean $f:\{1,2,3\}\to\{x,y\}$ con $f(1)=f(2)=x$, $f(3)=y$, y $g:\{x,y\}\to\{x,y\}$ la identidad. Calcula el producto fibrado. ¿Qué es $p$?

**Pista.** Para cada $x\in\{1,2,3\}$, cuenta los $y$ con $g(y)=f(x)$.

**Solución.** Los pares son $(1,x),(2,x),(3,y)$: tres. Como $g$ es la identidad, $p$ es una biyección, con inversa $a\mapsto(a,f(a))$: el producto fibrado de una flecha con una identidad es el dominio.

**Ejercicio 6.2** ★☆☆. En $\operatorname{Div}(12)$, calcula el producto fibrado de $4\to12\leftarrow 6$ y la suma amalgamada de $4\leftarrow 2\to 6$. ¿Qué es el ecualizador de dos flechas paralelas?

**Pista.** En un orden, el límite es un ínfimo y entre dos objetos hay a lo sumo una flecha.

**Solución.** El fibrado es $\operatorname{mcd}(4,6)=2$ y el pegado es $\operatorname{mcm}(4,6)=12$. Dos flechas paralelas en un orden son iguales, así que su ecualizador es la identidad del dominio.

**Ejercicio 6.3** ★★☆. Demuestra que una flecha $m:X\to Y$ es mono si y solo si el cuadrado con $p=q=\operatorname{id}_X$ y los dos lados inferiores iguales a $m$ es un producto fibrado.

**Pista.** Un cono sobre $X\xrightarrow{m}Y\xleftarrow{m}X$ es un par $a,b$ con $m\circ a=m\circ b$.

**Solución.** El cuadrado es fibrado si y solo si todo par $a,b:N\to X$ con $m\circ a=m\circ b$ se escribe $a=\operatorname{id}\circ h$ y $b=\operatorname{id}\circ h$ con un único $h$, es decir $a=b=h$. Eso equivale a que $m\circ a=m\circ b$ implique $a=b$, o sea a que $m$ sea mono.

**Ejercicio 6.4** ★★☆. Un ecualizador que además es epi es un isomorfismo. Demuéstralo.

**Pista.** Si $e$ es epi y $f\circ e=g\circ e$, ¿qué relación hay entre $f$ y $g$?

**Solución.** $e$ es epi y $f\circ e=g\circ e$, luego $f=g$. Entonces $\operatorname{id}_X$ también cumple $f\circ\operatorname{id}=g\circ\operatorname{id}$ y factoriza: $\operatorname{id}_X=e\circ\bar h$. Así $e$ es una retracción y, por ser mono, $e\circ\bar h\circ e=e$ da $\bar h\circ e=\operatorname{id}_E$. Es un isomorfismo.

**Ejercicio 6.5** ★★☆. En $\mathbf{Grp}$, calcula el coecualizador de $f,g:\mathbb Z/3\to S_3$ con $f$ la inclusión de $A_3$ y $g$ el homomorfismo trivial. ¿Y si $f:\mathbb Z/2\to S_3$ manda el generador a una transposición y $g:\mathbb Z/2\to S_3$ es trivial?

**Pista.** El coecualizador con $g$ trivial es el cociente por el normal generado por la imagen de $f$.

**Solución.** $A_3$ es normal en $S_3$, así que el cociente es $S_3/A_3\cong\mathbb Z/2$. Para una transposición, sus conjugadas generan todo $S_3$, así que el normal generado es $S_3$ y el cociente es el grupo trivial.

**Ejercicio 6.6** ★★☆. Calcula a mano los tres primeros términos del hilo de $\sqrt2$ en $\mathbb Z_7$ que empieza en $3$.

**Pista.** Con $x_k^2=2+m\,7^k$, resuelve $m+2x_kt\equiv0\pmod 7$.

**Solución.** $x_1=3$: $9=2+1\cdot7$, $1+6t\equiv0$ da $t=1$ y $x_2=3+7=10$. $100=2+2\cdot49$, $2+20t\equiv0$, o sea $2+6t\equiv0$, da $t=2$ y $x_3=10+2\cdot49=108$.

**Ejercicio 6.7** ★★★. Demuestra que el colímite de un diagrama $D:\mathcal J\to\mathbf{Set}$ es $\bigsqcup_jDj$ cocientado por la menor equivalencia con $(i,x)\sim(j,Du\,x)$.

**Pista.** Es el dual del teorema de existencia: coecualizador de dos flechas entre coproductos.

**Solución.** Un cocono con vértice $N$ es una función $\kappa$ sobre $\bigsqcup Dj$ con $\kappa(j,Du\,x)=\kappa(i,x)$, es decir, constante en las parejas generadoras y por tanto en las clases de la menor equivalencia. Entonces factoriza de forma única por el cociente, que además es él mismo un cocono con $\iota_j(x)=[j,x]$.

**Ejercicio 6.8** ★★★. Sea $X$ un conjunto con acción de $G$. Explica por qué $\operatorname{Hom}(\operatorname{colim}X,B)\cong\lim\operatorname{Hom}(X,B)$ dice que las funciones $X/G\to B$ son las funciones $X\to B$ invariantes.

**Pista.** $\operatorname{Hom}(X,B)$ es un funtor de $\mathbf BG^{op}$: sus puntos fijos son las funciones $h$ con $h(g\cdot x)=h(x)$.

**Solución.** El colímite de $X$ es $X/G$ (conjunto de órbitas). El funtor $\operatorname{Hom}(X,B)$ lleva la acción $h\mapsto h\circ g$, y su límite son sus puntos fijos, las $h$ invariantes. La igualdad del teorema es la biyección entre funciones sobre las órbitas y funciones invariantes.

## Con la IA

### Prompt para la IA: Ponme a prueba con límites

```
Dame un diagrama finito de conjuntos (forma, conjuntos y funciones). Yo calcularé su límite como familias compatibles y su colímite como clases. Corrige cada paso y, cuando me equivoque, dime qué flecha no respeta mi familia sin darme la respuesta completa.
```

### Prompt para la IA: Revisa mi demostración universal

```
Te voy a pasar una demostración de que cierto objeto es un producto fibrado o una suma amalgamada. Comprueba que construí las patas, que conmutan, que la flecha única existe, y que demostré la unicidad. Señala el primer hueco sin completarlo.
```

## La idea clave

Un límite es el cono universal y un colímite es el cocono universal; cambiando la forma se obtienen ecualizadores, productos fibrados, coproductos, hilos $p$-ádicos y $\mathbb Q$. Con productos y ecualizadores están todos los límites, y con sus duales, todos los colímites. **Todo lo que se construye «con lo que es compatible» es un límite y todo lo que se construye «pegando» es un colímite.**

## Pruébate

### Pruébate

- **¿Qué condición cumple un cono sobre un diagrama?**
  Respuesta: Para cada $u:i\to j$, $Du\circ\nu_i=\nu_j$.
- **¿Qué es en conjuntos el producto fibrado de $f:X\to Z$ y $g:Y\to Z$?**
  Respuesta: Los pares $(x,y)$ con $f(x)=g(y)$.
- **¿Qué se necesita para tener todos los límites pequeños?**
  Respuesta: Productos pequeños y ecualizadores.
- **¿Cuál es el colímite de dos flechas que llegan a un mismo objeto $Z$?**
  Respuesta: $Z$, que es terminal en la forma.
- **¿«Límite dirigido» es un límite o un colímite?**
  Respuesta: Suele ser un colímite; el límite es el «inverso».
- **¿Por qué $\operatorname{Hom}(A,-)$ conserva límites?**
  Respuesta: Porque una familia compatible de flechas $A\to Dj$ es un cono con vértice $A$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una categoría filtrante y por qué generaliza a un conjunto dirigido?
   Pista: busca «filtered category definition».
2. ¿Qué es un límite homotópico y por qué repara que el pegado no respete deformaciones?
   Pista: busca «homotopy pushout».
3. ¿Cómo se define el anillo de enteros profinitos $\hat{\mathbb Z}$ y qué relación tiene con los $\mathbb Z_p$?
   Pista: busca «profinite integers product of p-adic».
4. ¿Qué devuelve un `LEFT JOIN` y por qué no es un producto fibrado?
   Pista: busca «outer join relational algebra».
5. ¿Qué es un límite ponderado y para qué hace falta en categorías enriquecidas?
   Pista: busca «weighted limit enriched category».

## Para saber más

### Para saber más

- [Limit (category theory)](https://en.wikipedia.org/wiki/Limit_%28category_theory%29) · conos, límites y colímites con ejemplos, en inglés
- [Pullback](https://en.wikipedia.org/wiki/Pullback_%28category_theory%29) · el producto fibrado y el lema de pegado, en inglés
- [Pushout](https://en.wikipedia.org/wiki/Pushout_%28category_theory%29) · la suma amalgamada en conjuntos, grupos y espacios, en inglés
- [p-adic number](https://en.wikipedia.org/wiki/P-adic_number) · la construcción y las propiedades de los números p-ádicos, en inglés
- [Hensel's lemma](https://en.wikipedia.org/wiki/Hensel%27s_lemma) · levantar raíces de módulo p a módulo p elevado a k, en inglés
- [Commutativity of limits and colimits](https://ncatlab.org/nlab/show/commutativity+of+limits+and+colimits) · cuándo conmutan, en el nLab, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro completo de acceso libre; el capítulo 5 trata los límites, en inglés
- [Límites a partir de productos y ecualizadores en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Constructions/LimitsOfProductsAndEqualizers.html) · el teorema de este capítulo formalizado en Lean, en inglés
- [CQL](https://categoricaldata.net/) · consultas y migración de datos basadas en teoría de categorías, en inglés
- [Catlab.jl](https://algebraicjulia.github.io/Catlab.jl/stable/) · categorías aplicadas en Julia, en inglés
