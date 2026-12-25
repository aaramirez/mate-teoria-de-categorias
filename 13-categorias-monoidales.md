---
titulo: "Categorías monoidales y diagramas de cuerdas"
curso: "Teoría de categorías"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Categorías monoidales y diagramas de cuerdas

*Componer es poner una cosa después de otra. Los circuitos, los espacios de estados de dos partículas y los experimentos con dos monedas piden además poner una cosa al lado de otra. Una categoría monoidal tiene las dos operaciones, y sus ecuaciones se pueden demostrar deformando dibujos: cuerdas, cajas, cruces y lazos. Este es el último capítulo del curso, y termina mirando hacia atrás y hacia adelante.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los doce capítulos anteriores la forma principal de juntar flechas fue la composición $g\circ f$. El [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) agregó el producto, que permite hablar de dos cosas a la vez, pero con proyecciones: siempre se puede recuperar cada parte y copiar un dato. Hay situaciones donde «dos cosas a la vez» no permite ni una ni otra. Este capítulo aísla la operación «poner al lado», le pide lo mínimo y descubre que sus ecuaciones se pueden leer en un dibujo.

**Convención de todo el capítulo:** los diagramas de cuerdas se leen **de abajo hacia arriba**; lo que está en paralelo, de izquierda a derecha.

## El producto tensorial abstracto: asociador, unidades y los diagramas de coherencia

> **Imagínalo así.** En una cocina hay recetas en serie (picar y después freír) y en paralelo (mientras hierve el agua, se pela la verdura). «En paralelo» no significa que se mezclen: cada tarea tiene sus ingredientes y su resultado. Y si hay tres tareas, da lo mismo pensar «(las dos primeras) y la tercera» que «la primera y (las otras dos)»: son la misma cocina, descrita con distintos paréntesis. Una categoría monoidal formaliza ese «al lado de» y exige que los cambios de paréntesis no den problemas.

La palabra clave es que $(A\otimes B)\otimes C$ y $A\otimes(B\otimes C)$ casi nunca son **iguales**: son **isomorfos**, por un isomorfismo que hay que dar y que debe ser natural.

**Definición 13.1** (categoría monoidal). Una **categoría monoidal** (*monoidal category*) es una categoría $\mathcal C$ con un funtor $\otimes:\mathcal C\times\mathcal C\to\mathcal C$, el **producto tensorial** (*tensor product*), un objeto $I$, la **unidad** (*unit object*), e isomorfismos naturales

$$
\begin{aligned}\alpha_{A,B,C}&:(A\otimes B)\otimes C\to A\otimes(B\otimes C),\\ \lambda_A&:I\otimes A\to A,\\ \rho_A&:A\otimes I\to A,\end{aligned}\tag{13.1}
$$

el **asociador** (*associator*) y las unidades izquierda y derecha, tales que conmutan el **pentágono**

$$
\begin{aligned}&\alpha_{A,B,C\otimes D}\circ\alpha_{A\otimes B,C,D}\\ &=(\operatorname{id}_A\otimes\alpha_{B,C,D})\\ &\quad\circ\alpha_{A,B\otimes C,D}\\ &\quad\circ(\alpha_{A,B,C}\otimes\operatorname{id}_D)\end{aligned}\tag{13.2}
$$

y el **triángulo**

$$
\begin{gathered}(\operatorname{id}_A\otimes\lambda_B)\circ\alpha_{A,I,B}\\ =\rho_A\otimes\operatorname{id}_B.\end{gathered}\tag{13.3}
$$

Es **estricta** (*strict*) si $\alpha$, $\lambda$ y $\rho$ son identidades.

Que $\otimes$ sea un funtor ya dice mucho. Actúa en objetos y en flechas, y respeta la composición, que en $\mathcal C\times\mathcal C$ se hace componente a componente. De ahí sale la **ley de intercambio** (*interchange law*).

**Teorema 13.2** (ley de intercambio). Para flechas componibles $h:A\to B$, $f:B\to C$, $k:A'\to B'$ y $g:B'\to C'$,

$$
\begin{gathered}(f\otimes g)\circ(h\otimes k)\\ =(f\circ h)\otimes(g\circ k),\end{gathered}\tag{13.4}
$$

y $\operatorname{id}_A\otimes\operatorname{id}_B=\operatorname{id}_{A\otimes B}$.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-intercambio).** En $\mathcal C\times\mathcal C$ es $(f,g)\circ(h,k)=(f\circ h,g\circ k)$. Aplicar el funtor $\otimes$ a los dos lados y usar que respeta la composición da [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio). La identidad de $(A,B)$ es $(\operatorname{id}_A,\operatorname{id}_B)$, y un funtor manda identidades a identidades. $\blacksquare$

∎

**Corolario 13.3** (deslizar). Para $f:A\to B$ y $g:C\to D$,

$$
\begin{aligned}f\otimes g&\\ =(f&\otimes\operatorname{id}_D)\circ(\operatorname{id}_A\otimes g)\\ =(\operatorname{id}_B&\otimes g)\circ(f\otimes\operatorname{id}_C).\end{aligned}\tag{13.5}
$$

**Demostración · [Corolario 13.3](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-deslizar).** En cada igualdad se aplica [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio) y se simplifican las identidades: $(f\circ\operatorname{id}_A)\otimes(\operatorname{id}_D\circ g)=f\otimes g$, y del mismo modo la segunda. $\blacksquare$

∎

Ejemplos de categorías monoidales, todos conocidos:

| $\mathcal C$ | $\otimes$ | $I$ | $\alpha$ |
|---|---|---|---|
| $\mathbf{Set}$ | $\times$ | $\{\ast\}$ | reagrupa |
| $\mathbf{Set}$ | $\sqcup$ | $\varnothing$ | reetiqueta |
| $\mathbf{Vect}_K$ | $\otimes_K$ | $K$ | reagrupa |
| $\mathbf{Mat}_K$ | Kronecker | $1$ | identidad |
| $\mathbf{Rel}$ | $\times$ | $\{\ast\}$ | reagrupa |
| $[\mathcal C,\mathcal C]$ | $\circ$ | $\operatorname{Id}$ | identidad |

En $\mathbf{Mat}_K$ el tensor de objetos es $m\cdot n$; $[\mathcal C,\mathcal C]$ son los endofuntores de $\mathcal C$, con la composición; $\mathbf{Mat}_K$ y $[\mathcal C,\mathcal C]$ son estrictas.

El último conecta con el [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Un **monoide** (*monoid object*) en una categoría monoidal es un objeto $M$ con $\mu:M\otimes M\to M$ y $\eta:I\to M$, asociativos y unitarios. En $(\mathbf{Set},\times)$ es un monoide corriente; en los endofuntores con la composición es exactamente una mónada. De ahí la frase «una mónada es un monoide en la categoría de endofuntores».

**Observación 13.4** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores de 12 con una flecha $a\to b$ si $a\mid b$. Es monoidal con $a\otimes b=\operatorname{mcm}(a,b)$ e $I=1$: si $a\mid c$ y $b\mid d$, entonces $\operatorname{mcm}(a,b)\mid\operatorname{mcm}(c,d)$, así que $\otimes$ actúa en flechas. Como hay a lo sumo una flecha entre dos objetos, todo diagrama conmuta: el pentágono y el triángulo salen solos.

En los **cuatro mundos** del curso el producto categórico da una estructura monoidal; el asociador es el reagrupamiento de pares y el pentágono se comprueba mirando elementos. Hazlo en $\mathbf{Set}$: partiendo de $(((a,b),c),d)$, los dos lados de [(13.2)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-pentagono) terminan en $(a,(b,(c,d)))$. El triángulo también: $((a,\ast),b)$ va a $(a,b)$ por los dos caminos.

*Diagrama: **Los cuatro mundos.** En conjuntos, grupos, espacios y tipos, el producto categórico es un tensor. Hay además otro tensor, la suma; en grupos, esa suma es el producto libre del [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-1))

*Diagrama: **El pentágono.** Las cinco maneras de poner paréntesis a cuatro objetos y los asociadores que las unen. El camino de arriba usa dos pasos y el de abajo, tres: el axioma dice que dan la misma flecha.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-2))

*Diagrama: **Verificar una estructura monoidal.** Cuatro comprobaciones, en orden. El primer «no» es un contraejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-3))

## El teorema de coherencia de Mac Lane: todos los diagramas razonables conmutan

Con cuatro objetos hay cinco paréntesis; con cinco hay 14, unidos por 21 asociadores. ¿Hace falta pedir un axioma nuevo para cada tamaño? No: el pentágono y el triángulo bastan. Es el teorema de **coherencia** (*coherence theorem*).

**Teorema 13.5** (coherencia de Mac Lane). En una categoría monoidal, sean $v$ y $w$ dos expresiones formales hechas de variables, $\otimes$ e $I$. Dos flechas $v\to w$ construidas **formalmente** con $\alpha$, $\lambda$, $\rho$, sus inversas, identidades, $\circ$ y $\otimes$ son iguales al sustituir las variables por objetos cualesquiera.

La demostración (Mac Lane, 1963, con más axiomas sobre la unidad, que Kelly redujo en 1964; también en el capítulo VII de *Categories for the Working Mathematician*) reduce cada expresión a una forma normal con los paréntesis a un lado y muestra, por inducción, que todos los caminos hacia ella coinciden. No la repetimos: [nLab la desarrolla](https://ncatlab.org/nlab/show/coherence+theorem+for+monoidal+categories).

La frase del temario, «todos los diagramas razonables conmutan», hay que leerla con cuidado. «Razonable» quiere decir **formal**: las flechas se construyen a partir de expresiones con variables, no de objetos concretos que por casualidad coinciden.

**Ejemplo 13.6** (una coincidencia que no cuenta). En una categoría puede ocurrir que $(A\otimes A)\otimes A$ y $A\otimes(A\otimes A)$ sean **el mismo objeto** $X$. Entonces $\alpha_{A,A,A}$ y $\operatorname{id}_X$ son dos flechas $X\to X$, y la coherencia no dice que sean iguales, porque $\operatorname{id}_X$ no sale de ninguna expresión formal que vaya de $(a\otimes b)\otimes c$ a $a\otimes(b\otimes c)$. Un argumento de Isbell muestra que en un esqueleto de $\mathbf{Set}$, donde un conjunto infinito numerable $D$ cumple $D\times D=D$, no se puede tomar $\alpha=\operatorname{id}$: forzaría a que funciones arbitrarias $D\to D$ fueran iguales.

Para ver que los axiomas mandan algo, conviene un asociador que no sea el obvio. El ejercicio 3 construye uno con signos: con un asociador que vale $-1$ en una sola terna el pentágono se cumple, y con $-1$ constante falla.

Consecuencia práctica: toda categoría monoidal es equivalente, por un funtor que respeta $\otimes$, a una **estricta** (teorema de estrictificación, *strictification*). Por eso desde ahora escribimos $A\otimes B\otimes C$ sin paréntesis y $I\otimes A=A$, y por eso se pueden dibujar cuerdas, que no saben de paréntesis. Las demostraciones que siguen se hacen en el caso estricto.

**Proposición 13.7** (los escalares conmutan). Las flechas $I\to I$ de una categoría monoidal, los **escalares** (*scalars*), conmutan entre sí.

La idea: en el dibujo, un escalar es una caja sin cuerdas, que puede moverse libremente y pasar por el costado de otra.

**Demostración · [Proposición 13.7](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-escalares).** Sean $s,t:I\to I$. En el caso estricto $s\otimes\operatorname{id}_I=s$ e $\operatorname{id}_I\otimes t=t$. Por [(13.5)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-deslizar), $s\otimes t=(s\otimes\operatorname{id}_I)\circ(\operatorname{id}_I\otimes t)=s\circ t$, y también $s\otimes t=(\operatorname{id}_I\otimes t)\circ(s\otimes\operatorname{id}_I)=t\circ s$. $\blacksquare$

∎

En $\mathbf{Vect}_K$ los escalares $K\to K$ son los números de $K$, y la proposición dice que se multiplican en cualquier orden.

## Categorías monoidales simétricas y trenzadas

> **Imagínalo así.** Dos cintas transportadoras que se cruzan. En una fábrica plana el cruce es un intercambio: si se cruzan dos veces, todo vuelve a como estaba. Con cintas en el espacio, una pasa **por encima** de la otra, y dos cruces seguidos en el mismo sentido dejan las cintas enredadas: no se deshacen sin cortar.

**Definición 13.8** (categoría trenzada y simétrica). Una **trenza** (*braiding*) en una categoría monoidal es un isomorfismo natural $\sigma_{A,B}:A\otimes B\to B\otimes A$ que cumple dos **hexágonos**. El primero mueve $A$ más allá de $B\otimes C$ y el segundo, $A\otimes B$ más allá de $C$:

$$
\begin{aligned}&\alpha_{B,C,A}\circ\sigma_{A,B\otimes C}\circ\alpha_{A,B,C}\\ &\ =(\operatorname{id}_B\otimes\sigma_{A,C})\circ\alpha_{B,A,C}\circ(\sigma_{A,B}\otimes\operatorname{id}_C),\\ &\alpha^{-1}_{C,A,B}\circ\sigma_{A\otimes B,C}\circ\alpha^{-1}_{A,B,C}\\ &\ =(\sigma_{A,C}\otimes\operatorname{id}_B)\circ\alpha^{-1}_{A,C,B}\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}
$$

En el caso estricto los asociadores desaparecen y quedan

$$
\begin{aligned}&\sigma_{A,B\otimes C}\\ &\ =(\operatorname{id}_B\otimes\sigma_{A,C})\circ(\sigma_{A,B}\otimes\operatorname{id}_C),\\ &\sigma_{A\otimes B,C}\\ &\ =(\sigma_{A,C}\otimes\operatorname{id}_B)\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}\tag{13.6}
$$

La categoría es **trenzada** (*braided*). Es **simétrica** (*symmetric*) si además $\sigma_{B,A}\circ\sigma_{A,B}=\operatorname{id}_{A\otimes B}$.

$\mathbf{Set}$, $\mathbf{Vect}_K$ (con $\otimes_K$), $\mathbf{Rel}$ y todos los ejemplos con producto categórico son simétricos, con $\sigma(a,b)=(b,a)$ o $\sigma(u\otimes v)=v\otimes u$. El caso trenzado sin simetría aparece en los grupos cuánticos (*quantum groups*) y en la teoría de nudos. Sale de matrices como la siguiente, sobre $V=K^2$ con la base $e_1\otimes e_1, e_1\otimes e_2, e_2\otimes e_1, e_2\otimes e_2$:

$$
R=\begin{pmatrix}q&0&0&0\\0&0&1&0\\0&1&q-q^{-1}&0\\0&0&0&q\end{pmatrix}.\tag{13.7}
$$

Para $q=1$ es el intercambio. Para $q=2$ cumple $R^2=1{,}5\,R+\operatorname{id}$, que no es la identidad.

La propiedad más famosa de una trenza no es un axioma: se **deduce**.

**Teorema 13.9** (Yang-Baxter). En una categoría trenzada estricta, para todos $A,B,C$,

$$
\begin{aligned}&(\sigma_{B,C}\otimes\operatorname{id}_A)\circ(\operatorname{id}_B\otimes\sigma_{A,C})\\ &\quad\circ(\sigma_{A,B}\otimes\operatorname{id}_C)\\ &=(\operatorname{id}_C\otimes\sigma_{A,B})\circ(\sigma_{A,C}\otimes\operatorname{id}_B)\\ &\quad\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{aligned}\tag{13.8}
$$

La idea: el hexágono agrupa dos cruces en uno solo de $A$ con el bloque $B\otimes C$, y la naturalidad deja deslizar $\sigma_{B,C}$ a través de ese cruce.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-yb).** Por el primer hexágono, el lado izquierdo es $(\sigma_{B,C}\otimes\operatorname{id}_A)\circ\sigma_{A,B\otimes C}$. La trenza es natural en su segundo argumento, aplicada a $\sigma_{B,C}:B\otimes C\to C\otimes B$:

$$
\begin{gathered}(\sigma_{B,C}\otimes\operatorname{id}_A)\circ\sigma_{A,B\otimes C}\\ =\sigma_{A,C\otimes B}\circ(\operatorname{id}_A\otimes\sigma_{B,C}).\end{gathered}
$$

El primer hexágono, con $B$ y $C$ cambiados, da $\sigma_{A,C\otimes B}=(\operatorname{id}_C\otimes\sigma_{A,B})\circ(\sigma_{A,C}\otimes\operatorname{id}_B)$. Sustituyendo queda el lado derecho. $\blacksquare$

∎

Con un solo objeto $V$ y una matriz $R$ que cumple [(13.8)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-yb), cada palabra en los generadores $\sigma_i$ (cruzar las posiciones $i$ e $i+1$) da una matriz en $V^{\otimes n}$: una representación del **grupo de trenzas** (*braid group*) $B_n$. Las relaciones son $\sigma_1\sigma_2\sigma_1=\sigma_2\sigma_1\sigma_2$ y la conmutación de cruces separados. En una categoría simétrica se agrega $\sigma_i^2=1$ y queda el grupo de permutaciones.

*Diagrama: **Yang-Baxter como dibujo.** Las dos trenzas se deforman una en la otra sin cortar cuerdas; cada cuerda conserva su color y su número. La matriz $R$ comprueba la misma igualdad con números.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-4))

> **Laboratorio interactivo: Trenzas: cruza cuerdas en un diagrama trenzado y compáralo con el caso simétrico, donde cruzar dos veces es no cruzar**
>
> Agrega cruces σ₁ y σ₂ y sus inversos; el primer cruce que agregas queda abajo. La lectura dice si la matriz de la trenza, con $R$ y $V=K^2$, es la identidad, y también si lo es la permutación de las cuerdas, que es todo lo que ve el caso simétrico. Cambia $q$ y observa qué pasa cuando vale 1. Matrices distintas prueban que las trenzas son distintas; matrices iguales no prueban que lo sean.
>
> Las cuerdas se leen de abajo hacia arriba: el primer cruce que agregas queda abajo. σ₁ cruza las posiciones 1 y 2; σ₂, las posiciones 2 y 3. La cuerda que pasa por encima se dibuja entera. Máximo 8 cruces.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-1

## Diagramas de cuerdas: componer en serie y en paralelo dibujando

En un **diagrama de cuerdas** (*string diagram*) los papeles del dibujo de flechas se invierten: los objetos son **cuerdas** y las flechas son **cajas**. Componer es apilar, tensorizar es poner al lado, $\operatorname{id}_A$ es una cuerda sin cajas y $I$ es no dibujar nada.

*Diagrama: **El vocabulario.** Serie, paralelo, identidad y un estado $I\to A$ (una caja sin cuerda debajo).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-5))

Lo que antes había que demostrar, ahora se ve. La ley de intercambio [(13.4)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-intercambio) deja de ser una ecuación: es un solo dibujo agrupado de dos maneras. Y [(13.5)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-deslizar) dice que una caja se mueve por su cuerda sin cambiar el valor, mientras no atraviese otra caja de la misma cuerda.

**Teorema 13.10** (Joyal y Street). Dos expresiones construidas con $\circ$, $\otimes$, identidades y variables son iguales en toda categoría monoidal si y solo si sus diagramas se pueden deformar uno en el otro dentro de un rectángulo del plano, con las cuerdas sujetas a sus bordes, sin cruzarlas ni romper conexiones, sin girar las cajas y manteniendo todas las cuerdas de abajo hacia arriba (deformaciones **progresivas**, *progressive*). En el caso simétrico basta que los diagramas tengan la misma manera de conectar las cajas.

El enunciado preciso y las variantes (trenzado, con duales) están en la [guía de Selinger](https://arxiv.org/abs/0908.3347); el artículo original es de Joyal y Street (1991). Es un teorema de **completitud**: demostrar deformando dibujos no solo es intuitivo, es correcto.

**Ejemplo 13.11** (las matrices del capítulo). En $\mathbf{Mat}_{\mathbb R}$ el objeto $A$ es el número $2$, y tomamos

$$
\begin{gathered}f=\begin{pmatrix}1&2\\0&1\end{pmatrix},\ g=\begin{pmatrix}0&1\\1&0\end{pmatrix},\\ h=\begin{pmatrix}1&0\\1&1\end{pmatrix},\ k=\begin{pmatrix}2&0\\0&1\end{pmatrix}.\end{gathered}
$$

Componer es multiplicar y $\otimes$ es el **producto de Kronecker** (*Kronecker product*). Calculando,

$$
\begin{gathered}(f\otimes g)\circ(h\otimes k)\\ =(f\circ h)\otimes(g\circ k)\\ =\begin{pmatrix}0&3&0&2\\6&0&4&0\\0&1&0&1\\2&0&2&0\end{pmatrix}.\end{gathered}
$$

> **Laboratorio interactivo: El editor de diagramas de cuerdas: conecta cajas en serie y en paralelo y mira la expresión algebraica que corresponde**
>
> Arranca con las matrices del capítulo, $(f\otimes g)\circ(h\otimes k)$: la capa de abajo es $h\otimes k$. Elige cada caja de cada capa; prueba σ, Δ y μ. La lectura escribe la expresión (la capa de arriba va a la izquierda), su tipo y su matriz.
>
> La capa 1 es la de abajo y se aplica primero. En paralelo, de izquierda a derecha. Cajas: f, g, h, k son las matrices 2 × 2 del texto; σ cruza dos cuerdas; Δ abre una en dos (eᵢ ↦ eᵢ ⊗ eᵢ); μ junta dos en una (eᵢ ⊗ eⱼ ↦ eᵢ si i = j, y 0 si no). Máximo 3 cuerdas y 4 capas.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-2

*Diagrama: **El intercambio es agrupar distinto.** Las cajas punteadas son los paréntesis; el dibujo no cambia.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-6))

> **Laboratorio interactivo: La ley de intercambio dibujada: desliza una caja hacia arriba por su cuerda y mira que el diagrama es el mismo**
>
> Cuatro cajas en dos cuerdas. Desliza $f$, $g$, $h$ y $k$ con los controles o con el dedo: la expresión cambia de forma, la matriz se mantiene. Con el botón se fuerza a que $f$ y $h$ cambien de orden en su cuerda, lo que ningún deslizamiento permite.
>
> Desliza las cajas con los controles o arrastrándolas. Una caja sube y baja por su cuerda, pero no puede atravesar a la otra caja de la misma cuerda: para eso está el botón.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-3

### Práctica (en la terminal): Comprueba con NumPy que los dibujos son álgebra de matrices

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado y NumPy instalado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

Guarda el programa como `cuerdas.py` y ejecútalo con `python cuerdas.py`. `serie` compone de abajo hacia arriba y `par` es `np.kron`. Los apartados 2 y 4 del programa adelantan lo que viene (el zigzag, la traza y el copiado) y el 3 repasa la trenza $R$.

```
"""Diagramas de cuerdas como matrices. Cap. 13 de «Teoría de categorías». Uso: python cuerdas.py"""
import random
import sys

import numpy as np

sys.stdout.reconfigure(encoding="utf-8")

def serie(*cajas):
    """Composición de abajo hacia arriba: serie(a, b) es b ∘ a."""
    total = cajas[0]
    for caja in cajas[1:]:
        total = caja @ total
    return total

def par(*cajas):
    """Poner en paralelo, de izquierda a derecha: el producto de Kronecker."""
    total = np.eye(1, dtype=int)
    for caja in cajas:
        total = np.kron(total, caja)
    return total

I = np.eye(2, dtype=int)
f, g = np.array([[1, 2], [0, 1]]), np.array([[0, 1], [1, 0]])
h, k = np.array([[1, 0], [1, 1]]), np.array([[2, 0], [0, 1]])

# 1. intercambio: con las matrices del texto y con 1000 cuartetos al azar
izq = serie(par(h, k), par(f, g))
print("(f⊗g)∘(h⊗k) =", izq.tolist())
print("igual a (f∘h)⊗(g∘k):", np.array_equal(izq, par(f @ h, g @ k)))
azar = random.Random(2026)

def al_azar():
    return np.array([[azar.randint(-3, 3) for _ in range(2)] for _ in range(2)])

buenos = 0
for _ in range(1000):
    a, b, c, d = al_azar(), al_azar(), al_azar(), al_azar()
    buenos += np.array_equal(serie(par(c, d), par(a, b)), par(a @ c, b @ d))
print("intercambio en 1000 cuartetos al azar:", buenos)
print("en otro orden, (f∘h) = (h∘f):", np.array_equal(f @ h, h @ f))

# 2. zigzag y traza
copa = np.array([[1], [0], [0], [1]])        # η : K → V*⊗V
tapa = copa.T                                # ε : V⊗V* → K
sigma = np.eye(4, dtype=int)[[0, 2, 1, 3]]   # σ : intercambia dos cuerdas
print("zigzag:", serie(par(I, copa), par(tapa, I)).tolist())

def traza(m):
    return int(serie(copa, sigma, par(m, I), tapa)[0, 0])

print("traza de f por cuerdas:", traza(f), " np.trace:", np.trace(f))
print("Tr(f∘h), Tr(h∘f):", traza(f @ h), traza(h @ f))
print("Tr(f⊗k) = Tr f · Tr k:", np.trace(par(f, k)), "=", traza(f) * traza(k))

# 3. trenzas: la matriz R con q = 2 frente al intercambio
q = 2
R = np.array([[q, 0, 0, 0], [0, 0, 1, 0], [0, 1, q - 1 / q, 0], [0, 0, 0, q]])
R1, R2 = par(R, I), par(I, R)
print("σ² = id:", np.array_equal(sigma @ sigma, np.eye(4)), "  R² = id:", np.allclose(R @ R, np.eye(4)))
print("R² = 1,5·R + id:", np.allclose(R @ R, (q - 1 / q) * R + np.eye(4)))
print("Yang-Baxter:", np.allclose(R1 @ R2 @ R1, R2 @ R1 @ R2))

# 4. copiar: la aplicación lineal e_i ↦ e_i⊗e_i no es natural
delta = np.array([[1, 0], [0, 0], [0, 0], [0, 1]])
print("copiar después de f:", (delta @ f).tolist())
print("f en cada copia:    ", (par(f, f) @ delta).tolist())
```

La salida es:

```
(f⊗g)∘(h⊗k) = [[0, 3, 0, 2], [6, 0, 4, 0], [0, 1, 0, 1], [2, 0, 2, 0]]
igual a (f∘h)⊗(g∘k): True
intercambio en 1000 cuartetos al azar: 1000
en otro orden, (f∘h) = (h∘f): False
zigzag: [[1, 0], [0, 1]]
traza de f por cuerdas: 2  np.trace: 2
Tr(f∘h), Tr(h∘f): 4 4
Tr(f⊗k) = Tr f · Tr k: 6 = 6
σ² = id: True   R² = id: False
R² = 1,5·R + id: True
Yang-Baxter: True
copiar después de f: [[1, 2], [0, 0], [0, 0], [0, 1]]
f en cada copia:     [[1, 4], [0, 2], [0, 2], [0, 1]]
```

**Qué observar:** el intercambio se cumple en las mil pruebas porque `np.kron` es un funtor; las cajas se pueden mover en paralelo, pero en serie el orden importa (`f∘h` no es `h∘f`, aunque sus trazas coinciden). Los diagramas de cuerdas son un dibujo de esta álgebra de matrices.

## Dualidad compacta: dobleces de cuerda y la traza

Hasta ahora las cuerdas solo suben. ¿Qué pasa si las dejamos doblar?

**Definición 13.12** (dual y categoría compacta). En una categoría monoidal estricta, un **dual** (*dual*) de $A$ es un objeto $A^*$ con dos flechas, la **copa** (*unit*, *cup*) $\eta:I\to A^*\otimes A$ y la **tapa** (*counit*, *cap*) $\varepsilon:A\otimes A^*\to I$, que cumplen las **identidades zigzag**:

$$
\begin{gathered}(\varepsilon\otimes\operatorname{id}_A)\circ(\operatorname{id}_A\otimes\eta)\\ =\operatorname{id}_A,\\ (\operatorname{id}_{A^*}\otimes\varepsilon)\circ(\eta\otimes\operatorname{id}_{A^*})\\ =\operatorname{id}_{A^*}.\end{gathered}\tag{13.9}
$$

Una categoría simétrica en la que todo objeto tiene dual es **compacta cerrada** (*compact closed*).

Dibujada de abajo hacia arriba, $\eta$ tiene forma de $\cup$ (nacen dos cuerdas) y $\varepsilon$ de $\cap$ (mueren dos).

**Teorema 13.13** (los espacios de dimensión finita son compactos). En $\mathbf{Vect}_K$, si $V$ tiene base $e_1,\dots,e_n$ con base dual $e^1,\dots,e^n$, entonces $V^*$ es dual de $V$ con $\eta(1)=\sum_ie^i\otimes e_i$ y $\varepsilon(v\otimes\varphi)=\varphi(v)$.

**Demostración · [Teorema 13.13](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-vect-zigzag).** Para $v=\sum_jv_je_j$: $(\operatorname{id}\otimes\eta)(v)=\sum_iv\otimes e^i\otimes e_i$, y aplicar $\varepsilon$ a los dos primeros da $\sum_ie^i(v)\,e_i=\sum_iv_ie_i=v$. Para $\varphi\in V^*$: $(\eta\otimes\operatorname{id})(\varphi)=\sum_ie^i\otimes e_i\otimes\varphi$, y $\varepsilon$ en los dos últimos da $\sum_i\varphi(e_i)e^i=\varphi$. $\blacksquare$

∎

La dimensión finita es necesaria.

**Teorema 13.14** (un espacio con dual tiene dimensión finita). Si $V\in\mathbf{Vect}_K$ tiene un dual, $\dim V<\infty$.

**Demostración · [Teorema 13.14](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-infinito).** El elemento $\eta(1)\in W\otimes V$ es una suma **finita** $\sum_{i=1}^nw_i\otimes v_i$. La primera zigzag dice que para todo $x\in V$, $x=(\varepsilon\otimes\operatorname{id})(x\otimes\eta(1))=\sum_{i=1}^n\varepsilon(x\otimes w_i)\,v_i$. Luego $v_1,\dots,v_n$ generan $V$. $\blacksquare$

∎

En cambio, en $\mathbf{Set}$ con $\times$ casi nada tiene dual, y lo mismo pasa en cualquier categoría con producto cartesiano.

**Teorema 13.15** (lo cartesiano no es compacto). Si $\otimes$ es el producto categórico, $I=1$ el terminal y $A$ tiene un dual, entonces $\operatorname{id}_A$ factoriza por $1$: entre dos flechas $X\to A$ no hay diferencia.

**Demostración · [Teorema 13.15](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-cartesiana).** La primera zigzag es $(\varepsilon\times\operatorname{id}_A)\circ(\operatorname{id}_A\times\eta)=\operatorname{id}_A$, sin escribir los isomorfismos de unidad. Como $\varepsilon:A\times A^*\to1$ es la única flecha, la composición solo conserva la última componente de $\eta$: es $a_0\circ!_A$, con $a_0=\pi_2\circ\eta:1\to A$ y $!_A:A\to1$. Por tanto $\operatorname{id}_A=a_0\circ!_A$, y para $f,g:X\to A$: $f=a_0\circ!_A\circ f=a_0\circ!_X=g$. $\blacksquare$

∎

En $\mathbf{Set}$ solo un conjunto de un elemento tiene dual. La «cuerda doblada» de un bit es imposible en un circuito clásico: un circuito que copia bits vive en una categoría cartesiana, y el zigzag vive en otra.

### La traza

Cerrando una caja en un lazo se obtiene un escalar.

**Definición 13.16** (traza). En una categoría compacta cerrada, la **traza** (*trace*) de $f:A\to A$ es

$$
\begin{gathered}\operatorname{Tr}(f):I\to I,\\ \operatorname{Tr}(f)=\varepsilon\circ(f\otimes\operatorname{id}_{A^*})\circ\sigma_{A^*,A}\circ\eta.\end{gathered}\tag{13.10}
$$

En $\mathbf{Vect}_K$, $\eta(1)=\sum e^i\otimes e_i$ pasa por $\sigma$ a $\sum e_i\otimes e^i$, luego a $\sum fe_i\otimes e^i$ y por fin a $\sum_ie^i(fe_i)$: la **traza de matriz** de siempre, la suma de la diagonal. Para $f$ es $1+1=2$.

**Teorema 13.17** (la traza es cíclica). Para $f:A\to B$ y $g:B\to A$, $\operatorname{Tr}(g\circ f)=\operatorname{Tr}(f\circ g)$.

La idea: se empuja la caja $g$ alrededor del lazo. Para doblarla se necesita su **transpuesta** $g^*=(\operatorname{id}_{B^*}\otimes\varepsilon_A)\circ(\operatorname{id}_{B^*}\otimes g\otimes\operatorname{id}_{A^*})\circ(\eta_B\otimes\operatorname{id}_{A^*})$, una flecha $A^*\to B^*$.

**Demostración · [Teorema 13.17](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-ciclica).** De las zigzag [(13.9)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-zigzag) y del intercambio salen dos reglas para pasar $g:B\to A$ por un doblez:

$$
\begin{aligned}(g^*\otimes\operatorname{id}_A)\circ\eta_A&=(\operatorname{id}_{B^*}\otimes g)\circ\eta_B,\\ \varepsilon_A\circ(g\otimes\operatorname{id}_{A^*})&=\varepsilon_B\circ(\operatorname{id}_B\otimes g^*).\end{aligned}
$$

La primera: al sustituir $g^*$, la tapa $\varepsilon_A$ y la copa $\eta_A$ quedan sobre el mismo hilo formando un zigzag, que se reemplaza por una identidad, y solo sobrevive $g$ sobre $\eta_B$. La segunda es igual con la copa $\eta_B$ y la tapa $\varepsilon_B$. Ahora, escribiendo $g\circ f$ en la traza y usando la segunda regla:

$$
\operatorname{Tr}(g\circ f)=\varepsilon_B\circ(f\otimes g^*)\circ\sigma_{A^*,A}\circ\eta_A.
$$

Por intercambio $f\otimes g^*=(f\otimes\operatorname{id}_{B^*})\circ(\operatorname{id}_A\otimes g^*)$, y la naturalidad de $\sigma$ da $(\operatorname{id}_A\otimes g^*)\circ\sigma_{A^*,A}=\sigma_{B^*,A}\circ(g^*\otimes\operatorname{id}_A)$. La primera regla convierte $(g^*\otimes\operatorname{id}_A)\circ\eta_A$ en $(\operatorname{id}_{B^*}\otimes g)\circ\eta_B$. Por naturalidad otra vez, $\sigma_{B^*,A}\circ(\operatorname{id}_{B^*}\otimes g)=(g\otimes\operatorname{id}_{B^*})\circ\sigma_{B^*,B}$. Queda $\varepsilon_B\circ(f\circ g\otimes\operatorname{id}_{B^*})\circ\sigma_{B^*,B}\circ\eta_B=\operatorname{Tr}(f\circ g)$. $\blacksquare$

∎

Con las matrices del capítulo, $f\circ h$ y $h\circ f$ son distintas y ambas tienen traza 4.

*Diagrama: **Zigzag y traza.** A la izquierda, el serpenteo se endereza; a la derecha, una caja cerrada en un lazo es un número.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-7))

> **Laboratorio interactivo: El serpenteo: dobla una cuerda en una categoría compacta y mira cómo se endereza (la identidad zigzag)**
>
> Elige una copa $\eta$ y una tapa $\varepsilon$ sobre $K^2$: la lectura calcula el valor del serpenteo y solo si es la identidad deja estirar la cuerda. Con la copa y la tapa canónicas, que es el valor inicial, sale $I$. Abajo, cierra en un lazo una matriz y lee su traza.
>
> Aquí A = K² y el dual A* se identifica con K² por la base canónica. La copa es η(1) = Σ Mᵢⱼ eᵢ ⊗ eⱼ y la tapa ε(eᵢ ⊗ eⱼ) = Nᵢⱼ. El lazo usa la copa y la tapa canónicas (M = N = I).
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-4

## Usos: circuitos, redes de procesos, probabilidad categórica y el cálculo ZX de la computación cuántica

El mismo lenguaje sirve para cosas muy distintas según qué sea la categoría.

### Circuitos clásicos

Un circuito booleano es un diagrama en $(\mathbf{Set},\times)$: las cuerdas son bits, $\{0,1\}$, y las cajas son compuertas. Como el tensor es el producto categórico, hay dos cajas gratis: **copiar** $\Delta_X:X\to X\times X$, $x\mapsto(x,x)$, y **borrar** $!:X\to1$.

**Proposición 13.18** (copiar es natural en lo cartesiano). Para toda $f:X\to Y$, $\Delta_Y\circ f=(f\times f)\circ\Delta_X$.

**Demostración · [Proposición 13.18](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-copiar).** Los dos lados mandan $x$ a $(f(x),f(x))$. En general, los dos tienen proyecciones $f$ y $f$, y son iguales por la unicidad del producto ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)). $\blacksquare$

∎

Es decir, «calcular y luego copiar» es lo mismo que «copiar y calcular dos veces». Eso permite que un circuito reparta una señal. En $\mathbf{Vect}_K$ con $K=\mathbb R$ no hay un copiado así:

**Proposición 13.19** (no hay copiado lineal natural). Sobre $K=\mathbb R$, si $\Delta_V:V\to V\otimes V$ es lineal y natural en $V$, entonces $\Delta=0$.

**Demostración · [Proposición 13.19](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-nocopia).** La naturalidad con la flecha $2\operatorname{id}_V$ dice $\Delta_V\circ(2\operatorname{id})=(2\operatorname{id}\otimes2\operatorname{id})\circ\Delta_V$, o sea $2\Delta_V=4\Delta_V$, así que $\Delta_V=0$. $\blacksquare$

∎

Es la versión algebraica del [teorema de no clonación](https://en.wikipedia.org/wiki/No-cloning_theorem). La aplicación $e_i\mapsto e_i\otimes e_i$ existe (es la Δ del editor), pero copia una base elegida, no cualquier vector.

> **Laboratorio interactivo: Un circuito como diagrama: arma compuertas con cuerdas y compara la evaluación del diagrama con la tabla de verdad**
>
> Las entradas $x$ e $y$ se copian (Δ), los hilos del medio se cruzan (σ) y alimentan dos compuertas, $P$ y $Q$, cuyas salidas entran en una compuerta final $S$. Elige las tres y una función buscada: la tabla compara, fila por fila, el diagrama con la función.
>
> Se lee de abajo hacia arriba. Los puntos copian un bit; el cruce del centro reordena los hilos. Un hilo grueso de color lleva un 1 y uno gris lleva un 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-lab-5

### Probabilidad y redes de procesos

Las matrices estocásticas (columnas no negativas de suma 1) con $\otimes$ de Kronecker forman la categoría de los procesos al azar finitos: es la categoría de Kleisli de la mónada de distribuciones del [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Componer es encadenar, y $\otimes$ es lanzar de forma independiente. Tiene copiar y borrar, pero copiar no es natural:

**Proposición 13.20** (copiar detecta el azar). Un proceso $p:X\to Y$ cumple $\Delta_Y\circ p=(p\otimes p)\circ\Delta_X$ si y solo si es determinista: cada $p(y\mid x)$ es $0$ o $1$.

**Demostración · [Proposición 13.20](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-determinista).** El lado izquierdo da a $(y,y')$, con entrada $x$, el valor $p(y\mid x)$ si $y=y'$ y $0$ si no; el derecho da $p(y\mid x)\,p(y'\mid x)$. Con $y=y'$ exige $p=p^2$, así que $p\in\{0,1\}$. Recíprocamente, si cada columna tiene un único 1, las dos fórmulas coinciden. $\blacksquare$

∎

Fritz llama **categorías de Markov** (*Markov categories*) a las simétricas donde cada objeto tiene copiar y borrar (un **comonoide** conmutativo, *comonoid*, compatible con $\otimes$) y se exige que borrar sea natural, pero no copiar: allí se escriben condicionales, independencia y estadísticos suficientes con dibujos ([Fritz, 2020](https://arxiv.org/abs/1908.07021)).

*Diagrama: **Copiar no es inocente.** Copiar una moneda ya lanzada da dos caras iguales; lanzar dos monedas, no.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-8))

Las **redes de procesos** (*process networks*) siguen la misma idea: redes de Petri (*Petri nets*), diagramas de flujo de señales y tuberías de datos se componen en serie y en paralelo.

### El cálculo ZX

En computación cuántica las cuerdas son **qubits** y el tensor es el [producto tensorial](https://aaramirez.github.io/computacion-cuantica/04-varios-qubits.html). El **cálculo ZX** (*ZX-calculus*, de Coecke y Duncan) usa solo dos tipos de cajas, las **arañas** (*spiders*) verdes Z y rojas X. La araña Z con fase $\alpha$, de $m$ entradas a $n$ salidas, es

$$
\begin{aligned}Z_\alpha={}&|0^n\rangle\langle0^m|\\ &+e^{i\alpha}\,|1^n\rangle\langle1^m|,\end{aligned}\tag{13.11}
$$

y la X es la misma con la base $|+\rangle,|-\rangle$.

**Proposición 13.21** (fusión de arañas). Dos arañas del mismo color unidas por una cuerda se funden sumando fases.

**Demostración · [Proposición 13.21](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#cat13-fusion).** Con $Z_\alpha:m\to1$ y $Z_\beta:1\to n$, $Z_\beta\circ Z_\alpha$ es $\big(|0^n\rangle\langle0|+e^{i\beta}|1^n\rangle\langle1|\big)\big(|0\rangle\langle0^m|+e^{i\alpha}|1\rangle\langle1^m|\big)$. Los productos cruzados se anulan porque $\langle0|1\rangle=0$, y queda $|0^n\rangle\langle0^m|+e^{i(\alpha+\beta)}|1^n\rangle\langle1^m|$. Para la araña X es la misma cuenta en otra base. Con más patas en cualquiera de las dos, se llega a este caso doblando cuerdas. $\blacksquare$

∎

Una araña Z copia el control, y una araña X (sin fase, de dos a una) lo combina con el blanco: el resultado es la puerta **CNOT** salvo el factor $1/\sqrt2$ (ejercicio 7). Con copas y tapas, las cuerdas se doblan sin problema, porque los espacios de dimensión finita son compactos. La [teleportación cuántica](https://aaramirez.github.io/computacion-cuantica/05-entrelazamiento.html) es, dibujada, una zigzag ([Abramsky y Coecke](https://arxiv.org/abs/quant-ph/0402130)): el par entrelazado es la copa, la medición es la tapa, y la corrección que hace Beto, con los dos bits que le envía Alicia, arregla los otros resultados.

*Diagrama: **Dos reglas ZX.** La fusión de arañas y la CNOT como diagrama.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-9))

> **En la práctica.** [PyZX](https://pyzx.readthedocs.io/en/latest/) reescribe circuitos cuánticos con reglas ZX para reducir puertas. [DisCoPy](https://github.com/discopy/discopy) crea y evalúa diagramas de cuerdas en Python. [AlgebraicJulia](https://www.algebraicjulia.org/) (con la biblioteca Catlab.jl) usa categorías monoidales para componer modelos. En Lean, mathlib define [`MonoidalCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Category.html) con su `pentagon`, [`BraidedCategory` y `SymmetricCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Braided/Basic.html) con `yang_baxter`, y los duales como [`ExactPairing` y `RigidCategory`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Rigid/Basic.html).

## Hacia dónde sigue la teoría: categorías superiores y teoría de tipos homotópica, en una mirada

Una categoría monoidal es, vista de otro modo, una **bicategoría** (*bicategory*) con un solo objeto: sus objetos son las flechas de la bicategoría, $\otimes$ es componerlas, y sus flechas son flechas **entre flechas**. En el [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html) ya apareció un caso: categorías, funtores y transformaciones naturales, con composición vertical y horizontal y la misma ley de intercambio.

Subiendo niveles aparecen las **categorías superiores** (*higher categories*). En las $\infty$-categorías hay flechas entre flechas entre flechas, y la composición solo está definida salvo una flecha del nivel siguiente. El ejemplo que se ve venir es el [grupoide fundamental](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html): puntos, caminos, homotopías, homotopías entre homotopías. Aquella estrictificación que aquí salió gratis en una dimensión deja de salir gratis en las superiores.

La **teoría de tipos homotópica** (*homotopy type theory*, HoTT) lee un tipo como un espacio y una prueba de igualdad $x=y$ como un camino. Su **axioma de univalencia** (*univalence*, de Voevodsky) dice que los tipos equivalentes son iguales, que es la manera precisa de no distinguir lo isomorfo, algo que este curso hizo desde el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html). El [libro de HoTT](https://homotopytypetheory.org/book/) es de acceso libre, y los asistentes de demostración están en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html).

### Lo que recorrió el curso

Empezaste con [flechas que se componen](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) y propiedades dichas solo con ellas: [mono, epi y dualidad](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html). Las flechas entre categorías ([funtores](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) y entre funtores ([naturalidad](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)) dieron sentido preciso a «sin elegir». Las construcciones universales reunieron [productos](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) y [límites](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html). [Yoneda](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html) dijo que un objeto es lo que ven de él los demás, y las [adjunciones](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html) explicaron los libres, las [exponenciales](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html) y las [mónadas](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html). Las [álgebras iniciales](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) explicaron la recursión y la [topología algebraica](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html) volvió al lugar donde todo empezó. Hoy, cuando dos construcciones de áreas distintas se parezcan, tienes una pregunta útil: ¿qué flechas tienen y qué propiedad universal cumplen?

*Diagrama: **El mapa del curso.** Cinco partes; cada una se apoya en las anteriores.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#13-diagrama-10))

## Ejercicios

**Ejercicio 13.1** ★☆☆. Con las matrices del capítulo, calcula $g\otimes k$ y comprueba que $\operatorname{Tr}(g\otimes k)=\operatorname{Tr}(g)\operatorname{Tr}(k)$.

**Pista.** $g\otimes k$ tiene un bloque $g_{ij}k$ en la posición $(i,j)$.

**Solución.** Los bloques de la diagonal de $g\otimes k$ son $g_{11}k=0$ y $g_{22}k=0$; los de fuera, $k$. Así $g\otimes k$ tiene filas $(0,0,2,0)$, $(0,0,0,1)$, $(2,0,0,0)$, $(0,1,0,0)$, con traza $0$, y $\operatorname{Tr}g\cdot\operatorname{Tr}k=0\cdot3=0$.

**Ejercicio 13.2** ★☆☆. En $\operatorname{Div}(12)$ con $a\otimes b=\operatorname{mcm}(a,b)$, calcula $4\otimes6$, halla la unidad y decide si $\otimes=\operatorname{mcd}$ también da una estructura monoidal.

**Pista.** ¿Qué elemento $e$ cumple $\operatorname{mcd}(a,e)=a$ para todo divisor $a$?

**Solución.** $4\otimes6=12$ y la unidad del mcm es $1$. El mcd es monótono, asociativo y tiene unidad $12$, porque $\operatorname{mcd}(a,12)=a$. Sí: es la estructura del producto categórico ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).

**Ejercicio 13.3** ★★★. Sea $\mathcal C$ con objetos $0,1$, sin flechas entre objetos distintos y con $\operatorname{Hom}(a,a)=\{1,-1\}$. El tensor suma objetos módulo 2 y multiplica flechas, y $\lambda=\rho=1$. Toma $\alpha_{a,b,c}=(-1)^{abc}$. Demuestra el pentágono y el triángulo, y comprueba que con $\alpha\equiv-1$ el pentágono falla.

**Pista.** Todo es multiplicar signos: compara exponentes módulo 2.

**Solución.** La naturalidad es automática porque las flechas conmutan. El exponente del lado izquierdo de [(13.2)](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html#eq:cat13-pentagono) es $ab(c+d)+(a+b)cd$; el del derecho, $bcd+a(b+c)d+abc$. Ambos valen $abc+abd+acd+bcd$ módulo 2. El triángulo pide $(-1)^{a\cdot0\cdot b}=1$. Con $\alpha\equiv-1$, un lado tiene $(-1)^2=1$ y el otro $(-1)^3=-1$.

**Ejercicio 13.4** ★★☆. En $\mathbf{Rel}$ todo conjunto $X$ es su propio dual, con $\eta=\{(\ast,(x,x))\}$ y $\varepsilon=\{((x,x),\ast)\}$. Comprueba la zigzag.

**Pista.** Compón las relaciones: $a$ se relaciona con $b$ si hay un intermedio.

**Solución.** $\operatorname{id}\times\eta$ relaciona $a$ con las ternas $(a,x,x)$. Luego $\varepsilon\times\operatorname{id}$ relaciona $(a,x,y)$ con $y$ solo si $a=x$. La composición relaciona $a$ con $y$ si existe $x$ con $a=x=y$: es la identidad. La otra zigzag es simétrica.

**Ejercicio 13.5** ★★☆. Demuestra que en una categoría monoidal estricta el dual de $A$ es único salvo isomorfismo.

**Pista.** Con dos duales $(A^*,\eta,\varepsilon)$ y $(A',\eta',\varepsilon')$, construye $u:A^*\to A'$ con una copa del segundo y una tapa del primero.

**Solución.** Sean $u=(\operatorname{id}_{A'}\otimes\varepsilon)\circ(\eta'\otimes\operatorname{id}_{A^*})$ y $v=(\operatorname{id}_{A^*}\otimes\varepsilon')\circ(\eta\otimes\operatorname{id}_{A'})$. En $v\circ u$, por intercambio se puede juntar $\eta'$ con $\varepsilon'$: forman la zigzag $(\varepsilon'\otimes\operatorname{id}_A)\circ(\operatorname{id}_A\otimes\eta')=\operatorname{id}_A$ y queda $(\operatorname{id}_{A^*}\otimes\varepsilon)\circ(\eta\otimes\operatorname{id}_{A^*})=\operatorname{id}_{A^*}$. Simétricamente $u\circ v=\operatorname{id}_{A'}$.

**Ejercicio 13.6** ★★★. Demuestra que si $A$ tiene dual, $\operatorname{Hom}(A\otimes C,B)\cong\operatorname{Hom}(C,A^*\otimes B)$. ¿Qué relación tiene con el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)?

**Pista.** En una dirección usa $\eta$; en la otra, $\varepsilon$.

**Solución.** Sean $\Phi(u)=(\operatorname{id}_{A^*}\otimes u)\circ(\eta\otimes\operatorname{id}_C)$ y $\Psi(v)=(\varepsilon\otimes\operatorname{id}_B)\circ(\operatorname{id}_A\otimes v)$. Entonces $\Psi(\Phi(u))=(\varepsilon\otimes\operatorname{id}_B)\circ(\operatorname{id}_{A\otimes A^*}\otimes u)\circ(\operatorname{id}_A\otimes\eta\otimes\operatorname{id}_C)$; por intercambio $\varepsilon$ baja, forma la zigzag con $\eta$ y queda $u$. El otro sentido usa la segunda zigzag. Así $A^*\otimes B$ es un **hom interno** (*internal hom*): una compacta cerrada es cerrada, aunque no necesariamente cartesiana.

**Ejercicio 13.7** ★★☆. Comprueba que $(\operatorname{id}\otimes X)\circ(Z\otimes\operatorname{id})$, con $Z:|c\rangle\mapsto|cc\rangle$ y $X:|ct\rangle\mapsto\tfrac{1}{\sqrt2}|c\oplus t\rangle$, es la CNOT salvo un factor.

**Pista.** Aplica la composición a $|c\,t\rangle$.

**Solución.** $Z\otimes\operatorname{id}$ manda $|ct\rangle$ a $|cct\rangle$; $\operatorname{id}\otimes X$ aplica $X$ a los dos últimos y da $\tfrac1{\sqrt2}|c,\,c\oplus t\rangle$. Es la CNOT por $1/\sqrt2$.

**Ejercicio 13.8** ★★☆. Usando $R^2=(q-q^{-1})R+\operatorname{id}$, halla $R^{-1}$ y comprueba que $R^2=\operatorname{id}$ solo si $q=\pm1$.

**Pista.** Multiplica por $R^{-1}$. Para la segunda parte, usa que $R\neq0$.

**Solución.** Multiplicando, $R=(q-q^{-1})\operatorname{id}+R^{-1}$, así que $R^{-1}=R-(q-q^{-1})\operatorname{id}$. $R^2=\operatorname{id}$ equivale a $(q-q^{-1})R=0$; como $R\ne0$, pide $q=q^{-1}$.

## Con la IA

### Prompt para la IA: Ponme a deformar diagramas

```
Dame una expresión con ∘ y ⊗ y pídeme otra distinta que valga lo mismo en toda categoría monoidal, dibujada con los diagramas leídos de abajo hacia arriba. Yo diré qué caja deslicé o qué regla usé. Comprueba cada paso y señala si atravesé una caja o crucé cuerdas sin tener una trenza.
```

### Prompt para la IA: Cartesiana, simétrica o compacta

```
Proponme una categoría con un tensor (conjuntos, relaciones, espacios vectoriales, procesos al azar) y pregúntame si tiene copiar natural, si tiene duales y qué dibujos quedan permitidos. Corrige mis respuestas con un contraejemplo concreto.
```

## La idea clave

Una categoría monoidal agrega a la composición una operación en paralelo, y la coherencia de Mac Lane permite olvidar los paréntesis. Con eso las expresiones se vuelven dibujos: la ley de intercambio es agrupar distinto, la trenza es un cruce, el dual es un doblez y la traza es un lazo. Qué deformaciones valen depende de la estructura: un cruce doble se deshace solo si la categoría es simétrica, y una cuerda se dobla solo si hay duales. **En una categoría monoidal las ecuaciones se demuestran deformando dibujos.**

## Pruébate

### Pruébate

- **¿Qué dos diagramas deben conmutar en una categoría monoidal?**
  Respuesta: El pentágono (cuatro objetos) y el triángulo (dos objetos y la unidad).
- **¿Qué quiere decir «razonable» en la coherencia?**
  Respuesta: Que las flechas se construyen formalmente con α, λ y ρ, no a partir de coincidencias entre objetos.
- **¿Qué distingue una categoría trenzada de una simétrica?**
  Respuesta: En la simétrica, cruzar dos veces es la identidad.
- **¿Qué es la traza en $\mathbf{Vect}_K$?**
  Respuesta: La suma de la diagonal, que se dibuja cerrando la cuerda en un lazo.
- **¿Por qué $(\mathbf{Set},\times)$ no es compacta?**
  Respuesta: Porque un objeto con dual tendría su identidad factorizando por el terminal.
- **¿Cuándo un proceso al azar conmuta con copiar?**
  Respuesta: Cuando es determinista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el invariante de Jones de un nudo y cómo sale de una trenza y una traza?
   Pista: busca «Jones polynomial braid trace Temperley-Lieb».
2. ¿Cómo se enuncia la coherencia simétrica cuando las variables se permutan o se repiten?
   Pista: busca «symmetric monoidal coherence permutation Mac Lane».
3. ¿Qué son las álgebras de Frobenius y por qué las arañas obedecen sus leyes?
   Pista: busca «special commutative Frobenius algebra spider».
4. ¿Qué es la lógica lineal y por qué sus modelos son categorías monoidales cerradas?
   Pista: busca «linear logic star-autonomous category».
5. ¿Qué es una tricategoría y por qué no se puede estrictificar del todo?
   Pista: busca «Gray category strictification tricategory».

## Para saber más

### Para saber más

- [Monoidal category](https://en.wikipedia.org/wiki/Monoidal_category) · definición, ejemplos y coherencia, en inglés
- [Teorema de coherencia en nLab](https://ncatlab.org/nlab/show/coherence+theorem+for+monoidal+categories) · el enunciado preciso y su demostración, en inglés
- [A survey of graphical languages for monoidal categories](https://arxiv.org/abs/0908.3347) · Selinger: qué dibujos valen en cada clase de categoría, en inglés
- [Yang-Baxter equation](https://en.wikipedia.org/wiki/Yang%E2%80%93Baxter_equation) · la ecuación y sus soluciones, en inglés
- [A categorical semantics of quantum protocols](https://arxiv.org/abs/quant-ph/0402130) · Abramsky y Coecke: la teleportación como zigzag, en inglés
- [ZX-calculus for the working quantum computer scientist](https://arxiv.org/abs/2012.13966) · una introducción completa al cálculo ZX, en inglés
- [zxcalculus.com](https://zxcalculus.com/) · recursos y artículos sobre ZX, en inglés
- [A synthetic approach to Markov kernels](https://arxiv.org/abs/1908.07021) · Fritz: las categorías de Markov, en inglés
- [Seven Sketches in Compositionality](https://arxiv.org/abs/1803.05316) · Fong y Spivak: redes y categorías monoidales aplicadas, en inglés
- [Homotopy Type Theory](https://homotopytypetheory.org/book/) · el libro de la teoría de tipos homotópica, en inglés
- [numpy.kron](https://numpy.org/doc/stable/reference/generated/numpy.kron.html) · el producto de Kronecker en NumPy, en inglés
