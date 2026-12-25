---
titulo: "Propiedades universales: productos y coproductos"
curso: "Teoría de categorías"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Propiedades universales: productos y coproductos

*El par ordenado, el producto de grupos, la topología producto y el tipo par de un lenguaje parecen cuatro construcciones distintas. Son una sola: la de un objeto que, entre todos los que apuntan a A y a B, es el mejor. Este capítulo convierte «el mejor» en una definición precisa, la propiedad universal, demuestra que fija el objeto salvo un único isomorfismo y la sigue hasta su reflejo, el coproducto: la unión disjunta, el producto libre de grupos, el supremo de un orden y el tipo suma. También muestra cuándo no existen.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) dio objetos, flechas y composición; el [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), los isomorfismos, los objetos iniciales y terminales y el principio de dualidad. Con eso se puede hacer algo que a primera vista suena imposible: **definir un objeto sin decir de qué está hecho**, solo diciendo qué flechas tiene con todos los demás. Los cuatro mundos del curso, $\mathbf{Set}$, $\mathbf{Grp}$, $\mathbf{Top}$ y $\mathbf{Tip}$, van a dar cuatro respuestas a la misma pregunta.

## Una propiedad universal define un objeto salvo único isomorfismo

> **Imagínalo así.** Una ciudad busca su punto de encuentro. No pide «un edificio de tres pisos con techo rojo», pide un lugar que cumpla una condición frente a **todos** los que puedan llegar: desde cualquier barrio hay exactamente un camino hasta él que respeta los dos buses que la gente necesita tomar. No importa de qué material esté hecho. Si dos lugares cumplen la condición, desde cada uno se llega al otro por ese camino único, ida y vuelta, así que para la ciudad son el mismo lugar.

Eso es una **propiedad universal** (*universal property*): se fija una colección de **candidatos**, objetos equipados con ciertas flechas, y se pide uno que sea el mejor de todos, en el sentido de que cada candidato tenga **una y solo una** flecha hacia él (o desde él) que respete sus flechas. La definición tiene dos mitades, y las dos son necesarias:

- **existencia**: para cada candidato hay una flecha que hace lo pedido;
- **unicidad**: no hay ninguna otra que lo haga.

**Definición 5.1** (propiedad universal). Sea $\mathcal K$ una categoría cuyos objetos son los candidatos (cada uno un objeto de $\mathcal C$ junto con ciertas flechas) y cuyas flechas son las de $\mathcal C$ que respetan esos datos. Un candidato tiene la **propiedad universal** si es un objeto terminal de $\mathcal K$ (desde todo candidato le llega exactamente una flecha) o, en la versión dual, un objeto inicial (de él sale exactamente una flecha a cada candidato).

Esta definición no inventa nada: reutiliza los objetos terminales e iniciales del [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html), en una categoría hecha a la medida del problema. De allí sale gratis el resultado que justifica el nombre «el» objeto: si dos objetos son terminales, hay un único isomorfismo entre ellos.

*Diagrama: **El mejor candidato.** Cada candidato tiene una flecha a $A$ y otra a $B$. El que gana recibe de cada uno exactamente una flecha que respeta las dos. Las flechas discontinuas son las que la propiedad universal promete.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-1))

## El producto: el par ordenado, el producto de grupos y la topología producto (en Topología)

El ejemplo central: los candidatos son los objetos que «miran» a la vez hacia $A$ y hacia $B$.

> **Imagínalo así.** Una ficha de inventario debe permitir leer dos cosas: el color y la talla. Muchos sistemas pueden hacerlo, con fichas que guardan datos de más o de menos. La ficha **mínima y completa** es el par (color, talla): cualquier otro sistema que lea color y talla se traduce a pares de una única manera.

**Definición 5.2** (producto). Un **producto** (*product*) de $A$ y $B$ en $\mathcal C$ es un objeto $A\times B$ con dos flechas $\pi_1:A\times B\to A$ y $\pi_2:A\times B\to B$, las **proyecciones**, tales que para todo objeto $X$ y todo par de flechas $f:X\to A$, $g:X\to B$ existe **una única** flecha $u:X\to A\times B$ con

$$
\begin{gathered}\pi_1\circ u=f,\\ \pi_2\circ u=g.\end{gathered}\tag{5.1}
$$

Esa flecha se escribe $\langle f,g\rangle$.

En el lenguaje de la definición anterior, los candidatos son los triples $(X,f,g)$, a los que se llama **conos** (*cone*) sobre $A$ y $B$ (el nombre vuelve en el [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)). Una flecha de $(X,f,g)$ a $(Y,f',g')$ es un $h:X\to Y$ con $f'\circ h=f$ y $g'\circ h=g$, y el producto es el cono terminal.

*Diagrama: **La propiedad universal del producto.** La flecha discontinua $u=\langle f,g\rangle$ existe, es única y hace conmutar los dos triángulos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-2))

**Observación 5.3** (La galería). **Conjuntos pequeños** (entran aquí; vuelven en el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)): $A=\{1,2,3\}$ y $B=\{x,y\}$, con $\lvert A\times B\rvert=6$ y $\lvert A\sqcup B\rvert=5$.

> **Laboratorio interactivo: El producto como cono: arrastra el objeto de prueba, elige sus dos flechas y mira aparecer la flecha única**
>
> Con los conjuntos de la galería, $A=\{1,2,3\}$ y $B=\{x,y\}$. Elige cuántos elementos tiene $X$ y qué valen $f$ y $g$: la flecha $u$ se calcula sola. Cambia $u$ a mano y la lectura cuenta, entre las $6^{\lvert X\rvert}$ funciones posibles, cuántas hacen conmutar los dos triángulos.
>
> Cambia f y g en cada elemento de X. Cambia también u a mano: el diagrama se pone naranja cuando alguno de los dos triángulos deja de conmutar. Los objetos se arrastran.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-1

La condición «una única $u$» se puede decir sin dibujar flechas sueltas, como una correspondencia entre conjuntos.

**Proposición 5.4** (producto y conjuntos hom). Sean $p:P\to A$ y $q:P\to B$. Entonces $(P,p,q)$ es un producto si y solo si, para todo objeto $X$, la función

$$
\begin{gathered}\operatorname{Hom}(X,P)\\ \to\operatorname{Hom}(X,A)\\ \times\operatorname{Hom}(X,B),\\ u\mapsto(p\circ u,\\ q\circ u)\end{gathered}\tag{5.2}
$$

es biyectiva. (Se supone $\mathcal C$ localmente pequeña, para que sean conjuntos.)

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-hom).** La función está definida para cualquier $(P,p,q)$. Es sobreyectiva exactamente cuando para cada par $(f,g)$ hay al menos una $u$ con $p\circ u=f$ y $q\circ u=g$, y es inyectiva exactamente cuando hay a lo sumo una. Las dos cosas juntas para todo $X$ son la definición de producto.

∎

En $\mathbf{Set}$ los elementos de $P$ son las flechas $1\to P$ desde un conjunto de un punto, así que [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom) con $X=1$ dice que un elemento de $A\times B$ es un elemento de $A$ y uno de $B$.

**Teorema 5.5** (el producto es único salvo un único isomorfismo). Si $(P,\pi_1,\pi_2)$ y $(Q,q_1,q_2)$ son productos de $A$ y $B$, hay una única flecha $u:Q\to P$ con $\pi_i\circ u=q_i$, y es un isomorfismo.

La idea: cada uno es un candidato para el otro, y la composición de ida y vuelta compite con la identidad.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad).** Como $P$ es producto, el cono $(Q,q_1,q_2)$ da una única $u:Q\to P$ con $\pi_i\circ u=q_i$. Como $Q$ es producto, el cono $(P,\pi_1,\pi_2)$ da una única $v:P\to Q$ con $q_i\circ v=\pi_i$. La flecha $u\circ v:P\to P$ cumple $\pi_i\circ(u\circ v)=(\pi_i\circ u)\circ v=q_i\circ v=\pi_i$. La identidad $\operatorname{id}_P$ cumple también $\pi_i\circ\operatorname{id}_P=\pi_i$. Por la unicidad en la propiedad de $P$ aplicada al cono $(P,\pi_1,\pi_2)$, $u\circ v=\operatorname{id}_P$. El mismo argumento con $Q$ da $v\circ u=\operatorname{id}_Q$.

∎

*Diagrama: **La demostración en un dibujo.** $u$ y $v$ salen de las dos propiedades universales, y la unicidad las obliga a ser inversas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-3))

El teorema dice más que «son isomorfos»: hay **un solo** isomorfismo que respeta las proyecciones. Puede haber muchos isomorfismos que no las respeten. Con $A=\{1,2\}$, el conjunto $A\times A$ tiene $4!=24$ biyecciones consigo mismo, y solo la identidad cumple $\pi_i\circ h=\pi_i$; el intercambio $(a,b)\mapsto(b,a)$ es otra, pero cambia $\pi_1$ por $\pi_2$. Vale también el recíproco.

**Proposición 5.6** (lo isomorfo al producto es producto). Si $(P,\pi_1,\pi_2)$ es producto y $h:Q\to P$ es un isomorfismo, entonces $(Q,\pi_1\circ h,\pi_2\circ h)$ es producto.

**Demostración · [Proposición 5.6](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-transporte).** Dados $f:X\to A$ y $g:X\to B$, sea $w=\langle f,g\rangle:X\to P$. La flecha $h^{-1}\circ w$ cumple $(\pi_i\circ h)\circ h^{-1}\circ w=\pi_i\circ w$, que es $f$ o $g$. Si $u:X\to Q$ cumple $(\pi_i\circ h)\circ u$ igual a $f$ y $g$, entonces $h\circ u$ cumple las ecuaciones de $w$, así que $h\circ u=w$ y $u=h^{-1}\circ w$.

∎

> **Laboratorio interactivo: La unicidad salvo isomorfismo: construye dos productos distintos del mismo par y busca el isomorfismo canónico entre ellos**
>
> $P$ es el conjunto de pares. $Q$ es otro conjunto de seis etiquetas con proyecciones repartidas según la semilla. Construye $u:Q\to P$ eligiendo a qué par va cada etiqueta: la lectura cuenta, entre las 720 biyecciones, cuántas respetan las proyecciones. Con la opción «Q defectuoso» dos etiquetas comparten proyecciones y $Q$ deja de ser un producto.
>
> P es el producto de pares. Q es otro conjunto de seis elementos con sus propias proyecciones q₁ y q₂. Elige a qué par manda u cada etiqueta de Q hasta que las proyecciones coincidan en las seis.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-2

El siguiente dibujo resume cómo se comprueba a mano que algo es un producto.

*Diagrama: **Comprobar un candidato.** Los dos fallos posibles son distintos: que no haya flecha (existencia) o que haya varias (unicidad).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-4))

Ahora los cuatro mundos. En los cuatro la construcción empieza por el conjunto de pares, pero hay que ganarse las flechas.

**Teorema 5.7** (el producto en los cuatro mundos). (a) En $\mathbf{Set}$, $A\times B=\{(a,b)\}$ con las proyecciones. (b) En $\mathbf{Grp}$, el mismo conjunto con $(g,h)(g',h')=(gg',hh')$. (c) En $\mathbf{Top}$, el mismo conjunto con la topología producto. (d) En $\mathbf{Tip}$, el tipo par `(A, B)` con `fst` y `snd`. En los cuatro casos es un producto.

**Demostración · [Teorema 5.7](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-mundos).** (a) Dadas $f:X\to A$ y $g:X\to B$, la función $u(x)=(f(x),g(x))$ cumple [(5.1)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-conmutan). Si $u'$ también la cumple, $u'(x)=(\pi_1(u'(x)),\pi_2(u'(x)))=(f(x),g(x))$, porque un par queda determinado por sus componentes.

(b) Con esa operación $G\times H$ es un grupo (el neutro y los inversos se toman componente a componente) y las proyecciones son homomorfismos. Si $f,g$ son homomorfismos, $u(xy)=(f(x)f(y),g(x)g(y))=u(x)\,u(y)$. La unicidad es la de (a), porque dos homomorfismos iguales como funciones son iguales.

(c) La **topología producto** (*product topology*; en [Topología](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) tiene por base los «rectángulos» $U\times V$ con $U,V$ abiertos. Las proyecciones son continuas, porque $\pi_1^{-1}(U)=U\times B$. Si $f,g$ son continuas, $u^{-1}(U\times V)=f^{-1}(U)\cap g^{-1}(V)$ es abierto, y la preimagen de una unión es la unión de las preimágenes: $u$ es continua. La unicidad vuelve a ser la de (a).

(d) `u x = (f x, g x)` es una función total si `f` y `g` lo son, y cumple $\operatorname{fst}\circ u=f$, $\operatorname{snd}\circ u=g$. Si $u'$ cumple lo mismo, para cada $x$ el valor $u'(x)$ es un par $p$, y $p=(\operatorname{fst}p,\operatorname{snd}p)$; luego $u'(x)=(f(x),g(x))$. Dos funciones de $\mathbf{Tip}$ con los mismos valores son iguales.

∎

**Observación 5.8** (Lo que se esconde en los tipos reales). El paso $p=(\operatorname{fst}p,\operatorname{snd}p)$ vale para valores definidos. En Haskell, un programa que no termina ($\bot$) como par se distingue de $(\bot,\bot)$, y la unicidad falla. Por eso $\mathbf{Tip}$ usa funciones totales; el [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) vuelve sobre ello.

*Diagrama: **Los cuatro mundos.** El mismo par de proyecciones, con lo que cada categoría exige a las flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-5))

**Observación 5.9** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html); vuelve en el [cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)): los divisores de 12, con una flecha $a\to b$ si $a$ divide a $b$. Aquí entra como cuarto ejemplo del laboratorio; la sección sobre órdenes demuestra lo que allí se ve.

> **Laboratorio interactivo: Un mismo diagrama en cuatro mundos: el producto en Set, Grp, Top y un orden parcial, lado a lado**
>
> Cambia el objeto de prueba y las flechas en cada panel. En grupos, $X$ puede ser $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/6$ o $S_3$; en espacios, $S$ es el espacio de Sierpiński (dos puntos, con un solo abierto no trivial). La lectura compara $\lvert\operatorname{Hom}(X,P)\rvert$ con el producto de los dos conteos, como pide [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom).
>
> En los cuatro paneles el dibujo es el mismo: un objeto de prueba X con dos flechas y la flecha única u hacia el producto. Cambia X, f y g.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-3

La propiedad universal tiene además consecuencias que se demuestran una sola vez para los cuatro mundos.

**Proposición 5.10** (el producto es conmutativo). Si existen los productos, $A\times B\cong B\times A$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-simetria).** El objeto $A\times B$ con las flechas $(\pi_2,\pi_1)$ es un producto de $B$ y $A$: la única $u$ para el par $(g,f)$ es $\langle f,g\rangle$, porque las dos ecuaciones son las mismas en otro orden. Por el [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad), es isomorfo a $B\times A$.

∎

Igual de rutinarias son la asociatividad y $A\times 1\cong A$ si hay terminal $1$ (ejercicios 3 y 4). Además, $\times$ actúa en flechas: dadas $f:A\to A'$ y $g:B\to B'$, se define $f\times g=\langle f\circ\pi_1,\;g\circ\pi_2\rangle:A\times B\to A'\times B'$.

## El coproducto: unión disjunta, producto libre de grupos y suma directa

El principio de dualidad del [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) dice que dar vuelta todas las flechas de una definición da otra definición, y que cada teorema regala su dual.

> **Imagínalo así.** Un producto pregunta «¿cómo se lee de aquí?»; un coproducto pregunta «¿cómo se entra aquí?». Una ventanilla única recibe solicitudes de dos oficinas. Para decidir qué hacer con cualquier solicitud basta decir qué hacer con las de la primera y qué con las de la segunda, y con eso queda todo decidido.

**Definición 5.11** (coproducto). Un **coproducto** (*coproduct*) de $A$ y $B$ es un objeto $A+B$ con **inclusiones** $\iota_1:A\to A+B$ y $\iota_2:B\to A+B$ tales que para todo par $f:A\to X$, $g:B\to X$ existe una única $[f,g]:A+B\to X$ con $[f,g]\circ\iota_1=f$ y $[f,g]\circ\iota_2=g$.

Es el producto en la categoría opuesta $\mathcal C^{op}$. Por tanto es único salvo un único isomorfismo, sin demostrar nada de nuevo, y $\operatorname{Hom}(A+B,X)\cong\operatorname{Hom}(A,X)\times\operatorname{Hom}(B,X)$.

*Diagrama: **El coproducto es el producto al revés.** A la derecha, la **unión disjunta** (*disjoint union*) de los conjuntos de la galería.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-6))

**Teorema 5.12** (coproductos en Set, Top y Tip). (a) En $\mathbf{Set}$, $A\sqcup B=\{(a,1)\}\cup\{(b,2)\}$. (b) En $\mathbf{Top}$, $A\sqcup B$ con los abiertos $W$ tales que $\iota_1^{-1}(W)$ e $\iota_2^{-1}(W)$ son abiertos. (c) En $\mathbf{Tip}$, `Either A B` con `Left` y `Right`.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-coprod-sencillos).** (a) Las etiquetas $1,2$ hacen disjuntas las dos copias aunque $A$ y $B$ se solapen. Cada elemento es de una sola forma, así que $[f,g](a,1)=f(a)$ y $[f,g](b,2)=g(b)$ define una función, y las dos ecuaciones la obligan: es única.

(b) Las inclusiones son continuas por la definición de la topología. Si $f,g$ son continuas y $O\subseteq X$ es abierto, $\iota_1^{-1}([f,g]^{-1}O)=f^{-1}(O)$ e $\iota_2^{-1}([f,g]^{-1}O)=g^{-1}(O)$ son abiertos, así que $[f,g]^{-1}O$ es abierto.

(c) Todo valor de `Either A B` es `Left a` o `Right b`, de una sola forma. La función que decide por casos es total y es la única que cumple las ecuaciones.

∎

### El producto libre de grupos

En $\mathbf{Grp}$ la unión disjunta no es un grupo: falta multiplicar un elemento de $G$ con uno de $H$, y no hay ninguna relación que deba cumplirse entre ellos.

**Definición 5.13** (palabra reducida). Con $G$ y $H$ disjuntos, una **palabra reducida** (*reduced word*) es una sucesión finita (puede ser vacía) de elementos distintos del neutro de $G$ o de $H$ en la que dos letras seguidas son de grupos distintos.

**Teorema 5.14** (el producto libre es el coproducto en Grp). El conjunto $W$ de las palabras reducidas es un grupo, el **producto libre** (*free product*) $G*H$, y con las inclusiones de $G$ y $H$ como palabras de una letra es su coproducto en $\mathbf{Grp}$.

La idea: probar la asociatividad de «juntar y reducir» es engorroso. El truco de van der Waerden la evita: se hace actuar cada grupo sobre las palabras y se toma el grupo de permutaciones que generan.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-libre).** Cada palabra $w$ se escribe de una sola manera como $xv$, con $x\in G$ y $v$ una palabra reducida que no empieza con letra de $G$ (si $x=1$, se entiende que no hay letra y $w=v$). Para $g\in G$ sea $\lambda_g(xv)=(gx)v$: «multiplicar por $g$ a la izquierda». Entonces $\lambda_g(\lambda_{g'}(xv))=(gg'x)v=\lambda_{gg'}(xv)$ y $\lambda_1=\operatorname{id}$, de modo que $g\mapsto\lambda_g$ es un homomorfismo de $G$ al grupo de permutaciones de $W$. Lo mismo para $H$. Sea $\Gamma$ el grupo de permutaciones generado por todas las $\lambda_g$ y $\lambda_h$.

Un elemento de $\Gamma$ es un producto $\lambda_{x_1}\circ\dots\circ\lambda_{x_n}$. Juntando las letras seguidas del mismo grupo (por ser homomorfismos) y quitando las identidades, las veces que haga falta (cada paso acorta la sucesión), se llega a $\lambda_{w_1}\circ\dots\circ\lambda_{w_m}$ con $w=w_1\cdots w_m$ reducida. Aplicado a la palabra vacía da exactamente $w$. Por tanto cada elemento de $\Gamma$ corresponde a una sola palabra reducida: $W\leftrightarrow\Gamma$ es una biyección y $W$ hereda la estructura de grupo de $\Gamma$.

Universalidad: sean $f:G\to K$ y $k:H\to K$. A una sucesión de letras $x_1,\dots,x_n$ se le asigna el producto en $K$ de sus imágenes por $f$ o $k$. Los dos pasos de reducción (juntar letras del mismo grupo y borrar neutros) no cambian ese producto, porque $f$ y $k$ son homomorfismos. Entonces $\varphi(x_1\cdots x_n)$, definido como el producto de las imágenes, depende solo del elemento de $\Gamma$ y es multiplicativo: es un homomorfismo $G*H\to K$ que extiende a $f$ y $k$. Es el único, porque las letras generan $G*H$.

∎

**Observación 5.15** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entra aquí; vuelve en el [cap. 12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html)): letras $a$ (con $a^2=1$) y $b,b^2$ (con $b^3=1$). Es isomorfo a $\operatorname{PSL}_2(\mathbb Z)$, el [grupo modular](https://en.wikipedia.org/wiki/Modular_group).

*Diagrama: **Reducir y contar.** Arriba, cómo se reduce una palabra. Abajo, cuántas palabras reducidas hay de cada longitud: 1, 3, 4, 6, 8, 12, 16, 24, 32.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-7))

> **Laboratorio interactivo: El producto libre de grupos: combina generadores de ℤ/2 y ℤ/3 y mira crecer las palabras reducidas**
>
> Teclea letras y mira cómo se reducen. El árbol tiene una rama por palabra reducida, hasta la longitud que elijas, y resalta el camino de la tuya. La lectura compara con lo que pasaría si $a$ y $b$ conmutaran.
>
> Letras tecleadas:
>
> Palabra reducida:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-4

### La suma directa

En los grupos abelianos la historia cambia. La **suma directa** (*direct sum*) $G\oplus H$ es el grupo de pares, el mismo que el producto.

**Proposición 5.16** (la suma directa es el coproducto en Ab). En $\mathbf{Ab}$, con $\iota_1(g)=(g,0)$ e $\iota_2(h)=(0,h)$, $G\oplus H$ es un coproducto de $G$ y $H$.

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-suma-directa).** Dadas $f:G\to K$, $k:H\to K$ con $K$ abeliano, $u(g,h)=f(g)+k(h)$ es homomorfismo porque en $K$ se puede reordenar la suma, y cumple $u\circ\iota_1=f$, $u\circ\iota_2=k$. Toda $u'$ así cumple $u'(g,h)=u'(\iota_1(g))+u'(\iota_2(h))=f(g)+k(h)$.

∎

En $\mathbf{Grp}$ la suma directa **no** es el coproducto, y los conteos de homomorfismos de la galería lo muestran. Si $\mathbb Z/6\cong\mathbb Z/2\oplus\mathbb Z/3$ fuera el coproducto, habría tantos homomorfismos $\mathbb Z/6\to S_3$ como pares de homomorfismos desde $\mathbb Z/2$ y $\mathbb Z/3$. Hay 6 de los primeros y $4\cdot3=12$ pares. El coproducto correcto es $\mathbb Z/2*\mathbb Z/3$, infinito, con 12 homomorfismos a $S_3$.

**Observación 5.17** (La galería). **Grupos pequeños** (entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): las cifras $\lvert\operatorname{Hom}(\mathbb Z/6,S_3)\rvert=6$, $\lvert\operatorname{Hom}(\mathbb Z/2,S_3)\rvert=4$ y $\lvert\operatorname{Hom}(\mathbb Z/3,S_3)\rvert=3$ salen de la tabla de la galería.

Entonces «el» coproducto no es una construcción fija: depende de la categoría. $\mathbb Z/2$ y $\mathbb Z/3$ tienen coproducto $\mathbb Z/6$ entre los abelianos y $\mathbb Z/2*\mathbb Z/3$ entre todos los grupos, porque en $\mathbf{Ab}$ los candidatos son menos.

## En un orden parcial: el producto es el ínfimo y el coproducto el supremo

Un orden parcial (los órdenes están en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)) es una categoría con a lo sumo una flecha entre dos objetos. La unicidad de $u$ es entonces automática, y queda la existencia.

**Proposición 5.18** (producto = ínfimo, coproducto = supremo). En un orden parcial visto como categoría, $p$ es producto de $a$ y $b$ si y solo si $p$ es su **ínfimo** (*infimum*, o *meet*). Dualmente, el coproducto es el **supremo** (*supremum*, o *join*).

**Demostración · [Proposición 5.18](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-orden).** Las proyecciones $p\to a$, $p\to b$ dicen $p\le a$ y $p\le b$. Un cono $(x,f,g)$ es un $x$ con $x\le a$ y $x\le b$, y la flecha $x\to p$ dice $x\le p$. La propiedad universal dice entonces que $p$ es cota inferior y que es mayor o igual que toda cota inferior: es el ínfimo. La unicidad de la flecha está garantizada. El caso del supremo es el dual.

∎

En $\operatorname{Div}(12)$ el ínfimo es el máximo común divisor y el supremo el mínimo común múltiplo: para 4 y 6 el producto es $2$ y el coproducto $12$. El mcd aparece sin hacer cuentas con los números: basta mirar las flechas.

*Diagrama: **Productos y coproductos en un orden.** $1$ también es una cota inferior de 4 y 6, pero no la mayor: pasa por 2.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-8))

Si dos elementos tienen varias cotas inferiores y ninguna es mayor que las demás, no hay ínfimo, y entonces tampoco producto. Los órdenes en que todo par tiene ínfimo y supremo se llaman **retículos** (*lattices*).

## Productos y coproductos infinitos, y cuándo no existen

La definición sirve igual para una familia $(A_i)_{i\in I}$: un producto $\prod_iA_i$ tiene una proyección $\pi_i$ por índice, y para toda familia $f_i:X\to A_i$ hay una única $u$ con $\pi_i\circ u=f_i$. Con $I=\varnothing$ no hay condiciones: $u:X\to\prod$ es única para todo $X$. Luego el **producto vacío es el objeto terminal** y, dualmente, el coproducto vacío es el inicial.

En $\mathbf{Set}$, $\prod_iA_i$ son las funciones de elección $i\mapsto a_i\in A_i$; que no sea vacío cuando todos los $A_i$ son no vacíos es el [axioma de elección](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html). En $\mathbf{Grp}$ también hay productos infinitos, componente a componente. En $\mathbf{Top}$ hay que elegir bien la topología: la de las «cajas» $\prod_iU_i$, con todos los $U_i$ abiertos cualesquiera, **no** da el producto.

**Ejemplo 5.19** (la topología de cajas no sirve). En $\mathbb R^{\mathbb N}$ sea $\Delta(t)=(t,t,t,\dots)$. Cada $\pi_n\circ\Delta=\operatorname{id}$ es continua, así que en el producto $\Delta$ debe ser continua. Con la topología de cajas, $\prod_n(-\tfrac1n,\tfrac1n)$ es abierto, pero su preimagen es $\bigcap_n(-\tfrac1n,\tfrac1n)=\{0\}$, que no es abierto en $\mathbb R$. La topología producto pide que solo finitos $U_i$ sean distintos del total, y entonces las preimágenes son intersecciones finitas.

Y a veces no existe nada. Tres casos, con sus demostraciones.

**Teorema 5.20** (los grupos finitos no tienen todos los coproductos). En la categoría de grupos finitos no existe el coproducto de $\mathbb Z/2$ y $\mathbb Z/2$.

**Demostración · [Teorema 5.20](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-sin-finitos).** Supón que $(P,i_1,i_2)$ lo es. El grupo **diedral** (*dihedral*) $D_n$, de orden $2n$, se genera con dos reflexiones $s$ y $sr$. Los homomorfismos $1\mapsto s$ y $1\mapsto sr$ desde $\mathbb Z/2$ dan $h:P\to D_n$. Su imagen contiene $s$ y $sr$, y por tanto $r=s(sr)$: es todo $D_n$. Así $\lvert P\rvert\ge2n$ para todo $n\ge3$, imposible si $P$ es finito.

∎

En $\mathbf{Grp}$ sí existe: es el producto libre $\mathbb Z/2*\mathbb Z/2$, el diedral infinito. Para los productos: en los conjuntos finitos no hay un producto de una cantidad numerable de copias de $\{0,1\}$, porque sus puntos, las flechas $1\to P$, serían las sucesiones de ceros y unos, que no son numerables. En los cuerpos, $\mathbb F_2\times\mathbb F_3$ no existe: un morfismo de cuerpos $K\to\mathbb F_2$ obliga a que $K$ tenga característica 2, y $K\to\mathbb F_3$ a que tenga característica 3, así que no hay ni un solo cono.

*Diagrama: **Tres maneras de no existir.** Falta tamaño, faltan puntos o no hay candidatos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-9))

¿Podría una categoría **pequeña** tener todos los productos? Sí, pero solo si es un **preorden** (*preorder*).

**Teorema 5.21** (Freyd: pequeña y completa en productos implica preorden). Si $\mathcal C$ es pequeña y tiene todos los productos indexados por conjuntos, entre dos objetos hay a lo sumo una flecha.

**Demostración · [Teorema 5.21](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-freyd).** Supón $f\ne g:A\to B$ y sea $I$ el conjunto de todas las flechas de $\mathcal C$. Sea $P=\prod_{i\in I}B$. Las familias con cada componente igual a $f$ o a $g$ dan flechas distintas $A\to P$, así que $\lvert\operatorname{Hom}(A,P)\rvert\ge2^{\lvert I\rvert}$. Pero $\operatorname{Hom}(A,P)\subseteq I$, y por Cantor $2^{\lvert I\rvert}>\lvert I\rvert$: contradicción.

∎

Antes de leer más, prueba el buscador. Arranca en una categoría nueva, con una flecha de más. También son nuevos el orden de cinco objetos y el preorden; en el triángulo del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) todavía no se ha calculado ningún producto, y $\operatorname{Div}(12)$, ya resuelta, sirve de control.

> **Laboratorio interactivo: ¿Hay producto? En una categoría finita dibujada, elige dos objetos y el laboratorio busca el candidato o el contraejemplo**
>
> Toca objetos para elegir $A$, $B$ y un candidato $P$ con sus proyecciones. Si $P$ no sirve, la lectura muestra el objeto de prueba $X$ y el par de flechas que lo refutan, con cuántas flechas $u$ aparecen. El botón «Buscar» recorre toda la categoría. Predice antes de pulsarlo.
>
> Toca un objeto para elegirlo. Para el candidato P, elige también sus dos proyecciones. Las identidades no se dibujan y hay una por objeto. En los órdenes solo se dibujan las flechas directas del diagrama de Hasse; las compuestas también existen.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-lab-5

### Práctica (en la terminal): Construir el producto y el coproducto en Python y contar las flechas que conmutan

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

Guarda este programa como `productos.py` junto a `catfin.py` y ejecútalo con `python productos.py`. Las funciones entre conjuntos finitos son diccionarios; el programa cuenta **por fuerza bruta** todas las funciones que hacen conmutar los triángulos, y al final busca productos en una categoría de `catfin`.

```
import sys
from itertools import product

from catfin import divisores, triangulo

sys.stdout.reconfigure(encoding="utf-8")  # catfin usa «→»

def funciones(X, Y):
    """Todas las funciones X → Y, como diccionarios."""
    for valores in product(Y, repeat=len(X)):
        yield dict(zip(X, valores))

def producto(A, B):
    P = [(a, b) for a in A for b in B]
    return P, {p: p[0] for p in P}, {p: p[1] for p in P}

def par(f, g):
    """⟨f, g⟩ : X → A×B."""
    return {x: (f[x], g[x]) for x in f}

def coproducto(A, B):
    S = [(1, a) for a in A] + [(2, b) for b in B]
    return S, {a: (1, a) for a in A}, {b: (2, b) for b in B}

def copar(f, g):
    """[f, g] : A+B → Y."""
    return {**{(1, a): y for a, y in f.items()}, **{(2, b): y for b, y in g.items()}}

def tras(g, f):
    """La composición g ∘ f."""
    return {x: g[f[x]] for x in f}

A, B, X, Y = [1, 2, 3], ["x", "y"], ["s", "t"], [0, 1]
P, p1, p2 = producto(A, B)
S, i1, i2 = coproducto(A, B)
print("|AxB| =", len(P), " |A+B| =", len(S))

f, g = {"s": 1, "t": 3}, {"s": "y", "t": "x"}
u = par(f, g)
print("<f, g> =", u)
buenas = [h for h in funciones(X, P) if tras(p1, h) == f and tras(p2, h) == g]
print("funciones X -> AxB:", len(P) ** len(X), "; hacen conmutar:", len(buenas), buenas == [u])

h, k = {1: 0, 2: 1, 3: 1}, {"x": 1, "y": 0}
v = copar(h, k)
buenas = [w for w in funciones(S, Y) if tras(w, i1) == h and tras(w, i2) == k]
print("funciones A+B -> Y:", len(Y) ** len(S), "; hacen conmutar:", len(buenas), buenas == [v])

# para TODOS los pares (f, g), no solo para uno
todos = all(sum(tras(p1, w) == f and tras(p2, w) == g for w in funciones(X, P)) == 1
            for f in funciones(X, A) for g in funciones(X, B))
print("unicidad para los", len(A) ** len(X) * len(B) ** len(X), "pares (f, g):", todos)

def productos(c, a, b):
    """Todos los (P, p, q) que son producto de a y b en la categoría finita c."""
    def sirve(P, p, q):
        return all(sum(c.comp[p, w] == f and c.comp[q, w] == g for w in c.hom(X, P)) == 1
                   for X in c.objetos for f in c.hom(X, a) for g in c.hom(X, b))
    return [(P, p, q) for P in c.objetos for p in c.hom(P, a) for q in c.hom(P, b) if sirve(P, p, q)]

print("Div(12), 4 y 6:", productos(divisores(12), 4, 6))
print("triángulo, A y B:", productos(triangulo(), "A", "B"))
```

La salida es:

```
|AxB| = 6  |A+B| = 5
<f, g> = {'s': (1, 'y'), 't': (3, 'x')}
funciones X -> AxB: 36 ; hacen conmutar: 1 True
funciones A+B -> Y: 32 ; hacen conmutar: 1 True
unicidad para los 36 pares (f, g): True
Div(12), 4 y 6: [(2, '2→4', '2→6')]
triángulo, A y B: [('A', 'id_A', 'f')]
```

Qué observar: de las 36 funciones posibles exactamente una conmuta, y es la que se arma con las dos componentes; la flecha única queda determinada por $f$ y $g$ y por ninguna otra cosa. En el triángulo del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html) el producto de $A$ y $B$ es $A$ mismo: cambia `"A", "B"` por `"B", "C"` y predice antes de correrlo.

## Objetos cero y categorías con biproductos: los espacios vectoriales

Un **objeto cero** (*zero object*) $0$ es a la vez inicial y terminal. Entonces entre cada par de objetos hay una flecha distinguida $0_{AB}:A\to0\to B$. $\mathbf{Set}$ no tiene cero (su inicial es $\varnothing$ y su terminal un punto); $\mathbf{Grp}$, $\mathbf{Ab}$ y $\mathbf{Vect}_K$ sí.

**Definición 5.22** (biproducto). En una categoría con objeto cero, un **biproducto** (*biproduct*) de $A$ y $B$ es un objeto $A\oplus B$ con $\iota_1,\iota_2,\pi_1,\pi_2$ tal que $(A\oplus B,\pi_1,\pi_2)$ es producto, $(A\oplus B,\iota_1,\iota_2)$ es coproducto, $\pi_i\circ\iota_i=\operatorname{id}$ y $\pi_j\circ\iota_i=0$ si $i\ne j$.

**Teorema 5.23** (en Vect la suma directa es biproducto). En $\mathbf{Vect}_K$, $V\oplus W$ con $\iota_1(v)=(v,0)$, $\iota_2(w)=(0,w)$ y las proyecciones es un biproducto.

**Demostración · [Teorema 5.23](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-vect).** Producto: $\langle f,g\rangle(x)=(fx,gx)$ es lineal y única, como en (a) del [Teorema 5.7](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-mundos). Coproducto: dadas lineales $f:V\to Z$, $g:W\to Z$, la aplicación $[f,g](v,w)=fv+gw$ es lineal, cumple $[f,g]\circ\iota_1=f$ y $[f,g]\circ\iota_2=g$, y es la única porque $(v,w)=\iota_1(v)+\iota_2(w)$. Las ecuaciones de $\pi_j\circ\iota_i$ se leen de las fórmulas.

∎

*Diagrama: **Biproducto y matrices.** Las cuatro ecuaciones y la forma que toma una flecha entre biproductos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#05-diagrama-10))

Como $A_1\oplus A_2$ es coproducto, una flecha que sale de él se determina por sus restricciones; como $B_1\oplus B_2$ es producto, una que llega se determina por sus componentes. Luego $h:A_1\oplus A_2\to B_1\oplus B_2$ equivale a la **matriz** de las cuatro flechas $h_{ij}=\pi_i\circ h\circ\iota_j:A_j\to B_i$. En $\mathbf{Vect}_K$ la composición es el producto de matrices: como $\iota_1\circ\pi_1+\iota_2\circ\pi_2=\operatorname{id}$,

$$
\begin{aligned}(k\circ h)_{il}&=\pi_i\circ k\circ h\circ\iota_l\\ &=\sum_{j}(\pi_i\circ k\circ\iota_j)\\ &\qquad\circ(\pi_j\circ h\circ\iota_l)\\ &=\sum_{j}k_{ij}\circ h_{jl}.\end{aligned}\tag{5.3}
$$

También la suma de aplicaciones se reconstruye solo con flechas: $f+g=[\operatorname{id},\operatorname{id}]\circ(f\oplus g)\circ\langle\operatorname{id},\operatorname{id}\rangle$, porque envía $x$ a $(x,x)$, luego a $(fx,gx)$ y por fin a $fx+gx$.

Haya o no biproductos, cuando hay objeto cero, productos y coproductos existe una flecha canónica $G+H\to G\times H$: la de matriz con identidades en la diagonal y ceros fuera. En $\mathbf{Grp}$, para $\mathbb Z/2$ y $\mathbb Z/3$ es $\mathbb Z/2*\mathbb Z/3\to\mathbb Z/6$: sobreyectiva y no iso, porque el dominio es infinito y el codominio no. (Si un factor es el grupo trivial, sí es iso.) Tener biproductos es pedir que esa flecha sea iso. Con infinitos sumandos la igualdad se rompe incluso en $\mathbf{Vect}_K$: la suma directa $\bigoplus_{\mathbb N}K$ son las sucesiones con finitos términos no nulos y es el coproducto; el producto $K^{\mathbb N}$ son todas. La sucesión constante $1$ está en una y no en la otra.

## Los tipos producto y suma de un lenguaje (los tipos algebraicos están en Lenguajes de programación)

Los lenguajes llaman a estas construcciones por otros nombres. Un **tipo producto** es un par, una tupla, un registro o una `struct`; un **tipo suma** es un `enum` con datos, un `Either`, una unión etiquetada (*tagged union*). La tabla es la de los [tipos algebraicos](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html):

| Tipo | Haskell y Rust | Construir y consumir |
|---|---|---|
| $A\times B$ | `(a, b)` · `(A, B)` | $\langle f,g\rangle$ · `fst`, `snd` |
| $A+B$ | `Either` · `Result` | `Left`, `Right` · $[f,g]$ |
| $1$ | `()` · `()` | un valor · nada |
| $0$ | `Void` · `Infallible` | imposible · `absurd` |

El nombre «algebraico» viene de que los tamaños se suman y multiplican: con $\lvert A\rvert=3$ y $\lvert B\rvert=2$, $\lvert A\times B\rvert=6$ y $\lvert A+B\rvert=5$. Algunas leyes del álgebra son isomorfismos de $\mathbf{Set}$ y de $\mathbf{Tip}$.

**Proposición 5.24** (distributividad en Set y Tip). $A\times(B+C)\cong(A\times B)+(A\times C)$.

**Demostración · [Proposición 5.24](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-distributiva).** De izquierda a derecha: `(a, Left b)` va a `Left (a, b)` y `(a, Right c)` a `Right (a, c)`. De derecha a izquierda: `Left (a, b)` va a `(a, Left b)` y `Right (a, c)` a `(a, Right c)`. Las dos son totales y componerlas en cualquier orden devuelve el valor inicial caso por caso.

∎

No es general: en $\mathbf{Vect}_K$ con $\oplus$ como producto y coproducto, $\dim A\oplus(B\oplus C)=a+b+c$ y $\dim(A\oplus B)\oplus(A\oplus C)=2a+b+c$. Una categoría con productos y coproductos donde esta ley vale se llama **distributiva**.

En $\mathbf{Tip}$ la propiedad universal es un contrato de refactorización: si una función devuelve un par, da lo mismo calcular dos funciones por separado, porque solo hay una forma de juntarlas. Y el `match` obliga a tratar cada caso de la suma, que es la otra mitad del mismo contrato.

> **En la práctica.** Rust usa `Option` y `Result` como sumas, y su operador `?` propaga el caso de error. TypeScript modela sumas con [uniones discriminadas](https://www.typescriptlang.org/docs/handbook/2/narrowing.html), que estrechan el tipo según una etiqueta. En Lean, la biblioteca mathlib define las propiedades universales con los nombres [`CategoryTheory.Limits.BinaryFan`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Shapes/BinaryProducts/BinaryFan.html) para los conos, y [`prod.lift` y `coprod.desc`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Limits/Shapes/BinaryProducts/BinaryProducts.html) para $\langle f,g\rangle$ y $[f,g]$.

## Ejercicios

**Ejercicio 5.1** ★☆☆. En $\operatorname{Div}(12)$, calcula el producto y el coproducto de $3$ y $4$, de $2$ y $6$, y di cuál es el objeto terminal.

**Pista.** Producto es el mcd, coproducto el mcm.

**Solución.** De $3$ y $4$: producto $1$, coproducto $12$. De $2$ y $6$: producto $2$, coproducto $6$. El terminal es $12$, que es el producto vacío.

**Ejercicio 5.2** ★☆☆. Con $X$ de 4 elementos, $A=\{1,2,3\}$ y $B=\{x,y\}$, ¿cuántas funciones $X\to A\times B$ hay? Comprueba [(5.2)](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#eq:cat05-hom) contando los pares.

**Pista.** $\lvert\operatorname{Hom}(X,Y)\rvert=\lvert Y\rvert^{\lvert X\rvert}$.

**Solución.** $6^4=1296$, y $3^4\cdot2^4=81\cdot16=1296$. Cada función corresponde a un solo par.

**Ejercicio 5.3** ★★☆. Demuestra que si $1$ es terminal, $(A,\operatorname{id}_A,!_A)$ es un producto de $A$ y $1$.

**Pista.** Dados $f:X\to A$ y $g:X\to1$, ¿qué puede ser $g$?

**Solución.** Sea $!_A:A\to1$ la única flecha. Como $1$ es terminal, $g=!_X$. La flecha $u=f$ cumple $\operatorname{id}\circ u=f$ y $!_A\circ f=!_X$. Cualquier $u'$ con $\operatorname{id}\circ u'=f$ es $f$. Por el [Teorema 5.5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html#cat05-unicidad), $A\times1\cong A$.

**Ejercicio 5.4** ★★☆. Demuestra que $(A\times B)\times C\cong A\times(B\times C)$.

**Pista.** Muestra que los dos son productos de la familia de tres objetos.

**Solución.** $(A\times B)\times C$ con $\pi_1\circ\pi_1$, $\pi_2\circ\pi_1$ y $\pi_2$ es un producto de $A,B,C$: dadas $f,g,h$ desde $X$, la única $u$ es $\langle\langle f,g\rangle,h\rangle$, por aplicar dos veces la propiedad. Análogamente $A\times(B\times C)$. Y un producto de una familia es único salvo único iso, con la misma demostración que para dos factores.

**Ejercicio 5.5** ★★☆. En $\mathbf{Set}$, ¿cuándo es sobreyectiva $\pi_1:A\times B\to A$? Da un ejemplo donde no lo sea.

**Pista.** Mira $B=\varnothing$.

**Solución.** Es sobreyectiva si y solo si $B\ne\varnothing$ o $A=\varnothing$. Con $B\ne\varnothing$, dado $a$ toma $(a,b)$. Con $B=\varnothing$ y $A\ne\varnothing$, $A\times B=\varnothing$ y no cubre $A$. Las proyecciones no tienen por qué ser epimorfismos.

**Ejercicio 5.6** ★★☆. Reduce en $\mathbb Z/2*\mathbb Z/3$ la palabra $a\,b\,a\,a\,b\,b\,a$. Después demuestra que hay $3\cdot2^m$ palabras reducidas de longitud $2m+1$.

**Pista.** Las letras alternan entre $a$ y una de $b,b^2$.

**Solución.** $a\,b\,a\,a\,b\,b\,a\to a\,b\,b\,b\,a\to a\,a\to$ vacía: es el neutro. Longitud $2m+1$ con alternancia: si empieza en $a$ hay $m$ posiciones de $\{b,b^2\}$, $2^m$ palabras; si empieza en $b$ hay $m+1$ posiciones, $2^{m+1}$. En total $3\cdot2^m$. Para $m=0,1,2,3$ da $3,6,12,24$.

**Ejercicio 5.7** ★★☆. El grupo de Klein $V_4=\mathbb Z/2\times\mathbb Z/2$ no es el coproducto de $\mathbb Z/2$ consigo mismo en $\mathbf{Grp}$. Usa que $\lvert\operatorname{Hom}(V_4,S_3)\rvert=10$.

**Pista.** ¿Cuántos pares de homomorfismos $\mathbb Z/2\to S_3$ hay?

**Solución.** Si fuera el coproducto, $\lvert\operatorname{Hom}(V_4,S_3)\rvert=\lvert\operatorname{Hom}(\mathbb Z/2,S_3)\rvert^2=4^2=16\ne10$. Los 6 pares que faltan son los de dos transposiciones distintas, que no conmutan.

**Ejercicio 5.8** ★★★. Demuestra que en $\mathbf{Ab}$ la suma directa infinita $\bigoplus_{n\in\mathbb N}\mathbb Z/2$ es el coproducto y que **no** es isomorfa al producto $\prod_{n}\mathbb Z/2$.

**Pista.** Cuenta cardinales.

**Solución.** Dados $f_n:\mathbb Z/2\to K$, $u(x)=\sum_nf_n(x_n)$ es una suma finita (casi todos los $x_n$ son $0$), es homomorfismo y cumple $u\circ\iota_n=f_n$; es única porque los $\iota_n(1)$ generan. La suma directa es numerable (unión numerable de conjuntos finitos) y el producto tiene $2^{\aleph_0}$ elementos, no numerable: no hay biyección.

**Ejercicio 5.9** ★★★. Demuestra que en una categoría con objeto cero y biproductos, $[\operatorname{id},0]:A\oplus B\to A$ coincide con $\pi_1$.

**Pista.** Usa la unicidad del coproducto: ¿qué hacen ambas flechas tras $\iota_1$ y $\iota_2$?

**Solución.** $\pi_1\circ\iota_1=\operatorname{id}$ y $\pi_1\circ\iota_2=0$, que son las ecuaciones que definen $[\operatorname{id},0]$. Por unicidad en la propiedad del coproducto, $\pi_1=[\operatorname{id},0]$.

## Con la IA

### Prompt para la IA: Ponme una propiedad universal

```
Elige una categoría concreta (conjuntos finitos, grupos pequeños, un orden dibujado o tipos) y dos objetos, y pídeme el producto o el coproducto. Yo daré el objeto y las flechas. Después dame un objeto de prueba con dos flechas y pídeme la flecha única. Corrige señalando si me falla la existencia o la unicidad.
```

### Prompt para la IA: Revisa mi demostración de unicidad

```
Te voy a pasar una demostración de que dos objetos con la misma propiedad universal son isomorfos. Comprueba que construyo las dos flechas con las propiedades correctas, que uso la unicidad para identificar cada composición con la identidad y que no supongo lo que quiero probar. Señala el primer error sin escribir la solución.
```

## La idea clave

Una propiedad universal describe un objeto por las flechas que todos los demás tienen hacia él (o desde él): se pide existencia y unicidad, y con eso queda determinado. El producto es el cono terminal, el coproducto su dual, y la misma frase produce el par ordenado, el producto de grupos, la topología producto, el ínfimo, el producto libre y los tipos de un lenguaje. Que exista es otra cosa, y depende de la categoría. **Un objeto definido por una propiedad universal queda determinado salvo un único isomorfismo.**

## Pruébate

### Pruébate

- **¿Qué dos cosas pide la propiedad universal del producto?**
  Respuesta: Para todo $X$ y todo par $f,g$, que exista una flecha $u$ con $\pi_1\circ u=f$ y $\pi_2\circ u=g$, y que sea la única.
- **¿Por qué dos productos son isomorfos?**
  Respuesta: Cada uno da una flecha única al otro; las composiciones respetan las proyecciones, igual que la identidad, así que son la identidad.
- **¿Cuál es el coproducto de $\mathbb Z/2$ y $\mathbb Z/3$ en $\mathbf{Ab}$ y en $\mathbf{Grp}$?**
  Respuesta: $\mathbb Z/6$ en $\mathbf{Ab}$ y el producto libre infinito $\mathbb Z/2*\mathbb Z/3$ en $\mathbf{Grp}$.
- **En un orden parcial, ¿qué son el producto y el coproducto?**
  Respuesta: El ínfimo y el supremo.
- **¿Qué es el producto de una familia vacía?**
  Respuesta: El objeto terminal.
- **¿Por qué la topología de cajas no da el producto infinito?**
  Respuesta: La diagonal tiene componentes continuas y no es continua para ella.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una categoría extensiva y por qué las uniones disjuntas de $\mathbf{Set}$ se comportan mejor que los coproductos de grupos?
   Pista: busca «extensive category coproducts pullback stable».
2. Si los dos lados de una unión de TypeScript comparten valores, como `'a' | 'b'` con `'b' | 'c'`, ¿sigue siendo un coproducto?
   Pista: busca «tagged vs untagged union».
3. ¿Cómo se prueba que un producto de compactos es compacto, y por qué usa el axioma de elección?
   Pista: busca «Tychonoff theorem axiom of choice».
4. ¿Qué es un álgebra libre y en qué se parece al producto libre?
   Pista: busca «free algebra coproduct».
5. ¿Qué son las categorías aditivas?
   Pista: busca «additive category biproducts enriched over abelian groups».

## Para saber más

### Para saber más

- [Product (category theory)](https://en.wikipedia.org/wiki/Product_%28category_theory%29) · definición, ejemplos y el diagrama del producto, en inglés
- [Coproduct](https://en.wikipedia.org/wiki/Coproduct) · el dual en muchas categorías, en inglés
- [Universal property](https://en.wikipedia.org/wiki/Universal_property) · la noción general con flechas universales, en inglés
- [Free product](https://en.wikipedia.org/wiki/Free_product) · palabras reducidas y producto libre de grupos, en inglés
- [Product topology](https://en.wikipedia.org/wiki/Product_topology) · la topología producto y su propiedad universal, en inglés
- [Basic Category Theory, de Tom Leinster](https://arxiv.org/abs/1612.09375) · libro de acceso libre con propiedades universales desde el primer capítulo, en inglés
- [Seven Sketches in Compositionality, de Fong y Spivak](https://arxiv.org/abs/1803.05316) · categorías aplicadas, con órdenes y productos, en inglés
- [Data.Either](https://hackage.haskell.org/package/base/docs/Data-Either.html) · el coproducto en la biblioteca de Haskell, en inglés
- [std::result en Rust](https://doc.rust-lang.org/std/result/) · el tipo suma para errores, en inglés
