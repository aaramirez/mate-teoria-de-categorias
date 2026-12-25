---
titulo: "Categorías cartesianas cerradas y topos"
curso: "Teoría de categorías"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Categorías cartesianas cerradas y topos

*En conjuntos, las funciones de A a B forman a su vez un conjunto. Este capítulo convierte esa frase en una propiedad universal (el exponencial) y sigue sus consecuencias: las categorías que la tienen hablan el cálculo lambda tipado, sus versiones delgadas y con sumas son las álgebras de la lógica intuicionista y, si además tienen un objeto de valores de verdad, son topos, universos donde se puede hacer matemática y donde «p o no p» no siempre vale.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una función de dos variables $g(c,a)$ se puede leer como una máquina que, al recibir $c$, devuelve **otra función**, la que espera $a$. Los programadores lo llaman currificar; en [adjunciones](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html) es una correspondencia entre flechas. Este capítulo la toma como definición de «la categoría tiene sus propias funciones como objetos». El capítulo se apoya en cuatro ejemplos concretos: los conjuntos, los abiertos de un espacio de tres puntos, los grafos y los conjuntos que cambian en etapas. Se usan productos ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)), límites ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)), Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) y adjunciones ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)).

## Objetos exponenciales y la evaluación

> **Imagínalo así.** Una fábrica de sellos recibe un encargo de dos datos: el diseño y el papel. En vez de imprimir de una vez, puede fabricar primero un sello con el diseño y guardarlo en el almacén; después, cualquiera estampa el sello sobre el papel. El almacén de sellos es el exponencial y el acto de estampar es la evaluación.

Empieza en $\mathbf{Set}$. Para conjuntos $A$ y $B$, las funciones $A\to B$ forman un conjunto $B^A$, y hay una función que las usa: la **evaluación** (*evaluation*) $\operatorname{ev}:B^A\times A\to B$, $\operatorname{ev}(f,a)=f(a)$. Lo que hace especial a $B^A$ no es que sus elementos sean funciones, sino esto: toda función $g:C\times A\to B$ se escribe de una sola manera como $g(c,a)=\operatorname{ev}(\lambda g(c),a)$, con $\lambda g:C\to B^A$.

**Observación 9.1** (La galería). **Los conjuntos pequeños** (entran en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) son $A=\{1,2,3\}$ y $B=\{x,y\}$: $\lvert B^A\rvert=8$ y $\lvert A^B\rvert=9$.

> **Laboratorio interactivo: La evaluación: elige conjuntos A y B, arma el exponencial Bᴬ y mira la flecha de evaluación por casos**
>
> Cada botón es una función del exponencial, escrita por sus valores. Elige una función y un punto, y la tabla de ev marca la casilla. Abajo defines a tu gusto una función $g$ de dos variables, con $C=\{★,◇\}$, y el laboratorio te dice qué función del exponencial es $\lambda g(★)$ y cuál $\lambda g(◇)$.
>
> Elige una función del exponencial y un punto: la evaluación ev devuelve el valor.
>
> Ahora al revés: define g(c, a) con C = {★, ◇}. La tabla de abajo da la única λg : C → exponencial.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-1

Ahora la definición con flechas. Fija una categoría $\mathcal C$ con **productos finitos** (*finite products*: un objeto terminal $1$ y productos binarios). Para flechas $f:X\to Y$ y $g:X'\to Y'$ escribe $f\times g=\langle f\circ\pi_1,g\circ\pi_2\rangle:X\times X'\to Y\times Y'$.

**Definición 9.2** (objeto exponencial). Un **exponencial** (*exponential object*) de $B$ con $A$ es un objeto $B^A$ con una flecha $\operatorname{ev}:B^A\times A\to B$, la **evaluación**, tal que para todo objeto $C$ y toda flecha $g:C\times A\to B$ hay **una única** flecha $\lambda g:C\to B^A$ (la **transpuesta** o currificada, *curry*) con

$$
\operatorname{ev}\circ(\lambda g\times\operatorname{id}_A)=g.\tag{9.1}
$$

*Diagrama: **La propiedad universal del exponencial.** Para cada $g:C\times A\to B$ existe una sola $\lambda g:C\to B^A$ (con guiones) que hace conmutar el triángulo formado por $g$, $\lambda g\times\operatorname{id}_A$ y $\operatorname{ev}$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-1))

**Proposición 9.3** (el exponencial es único salvo único isomorfismo). Si $(E,\operatorname{ev})$ y $(E',\operatorname{ev}')$ son exponenciales de $B$ con $A$, hay un único isomorfismo $\varphi:E\to E'$ con $\operatorname{ev}'\circ(\varphi\times\operatorname{id}_A)=\operatorname{ev}$.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-unico).** La universalidad de $E'$ da la única $\varphi$ con esa ecuación, y la de $E$, la única $\psi:E'\to E$ con $\operatorname{ev}\circ(\psi\times\operatorname{id})=\operatorname{ev}'$. Entonces $\operatorname{ev}\circ((\psi\circ\varphi)\times\operatorname{id})=\operatorname{ev}\circ(\psi\times\operatorname{id})\circ(\varphi\times\operatorname{id})=\operatorname{ev}'\circ(\varphi\times\operatorname{id})=\operatorname{ev}$. Como $\operatorname{id}_E$ también lo cumple, la unicidad da $\psi\circ\varphi=\operatorname{id}_E$. Igual, $\varphi\circ\psi=\operatorname{id}_{E'}$. $\blacksquare$

∎

**Teorema 9.4** (el exponencial es adjunto del producto). Si $B^A$ existe, $g\mapsto\lambda g$ es una biyección

$$
\begin{gathered}\operatorname{Hom}(C\times A,B)\\ \cong\operatorname{Hom}(C,B^A),\end{gathered}\tag{9.2}
$$

natural en $C$ y, entre los $B$ que tienen exponencial con $A$, en $B$. Si $B^A$ existe para todo $B$, entonces $(-)^A$ es un funtor y $(-\times A)\dashv(-)^A$, con la evaluación como counidad.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-adjunta).** La inversa de $g\mapsto\lambda g$ es $h\mapsto\operatorname{ev}\circ(h\times\operatorname{id}_A)$: una vuelta es [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) y la otra es la unicidad, porque $h$ es la única flecha que cumple [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) para $g=\operatorname{ev}\circ(h\times\operatorname{id})$.

**Natural en $C$.** Sea $u:C'\to C$. Como $(\lambda g\circ u)\times\operatorname{id}=(\lambda g\times\operatorname{id})\circ(u\times\operatorname{id})$, al aplicar $\operatorname{ev}$ sale $g\circ(u\times\operatorname{id})$. Por unicidad, $\lambda(g\circ(u\times\operatorname{id}))=\lambda g\circ u$.

**Natural en $B$.** Para $b:B\to B'$, si también existe $B'^A$, define $b^A=\lambda(b\circ\operatorname{ev}):B^A\to B'^A$. Entonces $\operatorname{ev}'\circ((b^A\circ\lambda g)\times\operatorname{id})=\operatorname{ev}'\circ(b^A\times\operatorname{id})\circ(\lambda g\times\operatorname{id})=b\circ\operatorname{ev}\circ(\lambda g\times\operatorname{id})=b\circ g$, así que $\lambda(b\circ g)=b^A\circ\lambda g$. Con $g=b'\circ\operatorname{ev}$ esto da $(b\circ b')^A=b^A\circ b'^A$, y con $b=\operatorname{id}$, $\lambda(\operatorname{ev})=\operatorname{id}$: $(-)^A$ es funtor. La biyección natural es la definición de adjunción ([cap. 8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html)), y la flecha que corresponde a $\operatorname{id}_{B^A}$ es $\operatorname{ev}$. $\blacksquare$

∎

Poniendo $C=1$ y usando $1\times A\cong A$ salen $\operatorname{Hom}(1,B^A)\cong\operatorname{Hom}(A,B)$: los **puntos** del exponencial son las flechas $A\to B$. Una flecha se ha vuelto un elemento de un objeto.

*Diagrama: **Los cuatro mundos del exponencial.** En $\mathbf{Set}$ y en $\mathbf{Tip}$ existe siempre; en $\mathbf{Top}$ solo para algunos $A$; en $\mathbf{Grp}$ prácticamente nunca. Las pruebas están en la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-2))

| Mundo | ¿Qué es $B^A$? |
|---|---|
| $\mathbf{Set}$ | el conjunto de funciones $A\to B$; $\operatorname{ev}(f,a)=f(a)$ |
| $\mathbf{Grp}$ | no existe salvo en casos triviales (ver abajo) |
| $\mathbf{Top}$ | no siempre; existe, por ejemplo, con la topología compacto-abierta (*compact-open*) si $A$ es localmente compacto y Hausdorff |
| $\mathbf{Tip}$ | el tipo función `a -> b`; $\lambda$ es `curry` y $\operatorname{ev}$ es `\(f, x) -> f x` |

## Categorías cartesianas cerradas: Set, Cat y los conjuntos parcialmente ordenados con implicación

**Definición 9.5** (categoría cartesiana cerrada). Una categoría es **cartesiana cerrada** (*cartesian closed*, se abrevia CCC) si tiene objeto terminal, productos binarios y un exponencial $B^A$ para cada par de objetos.

**Proposición 9.6** (Set es cartesiana cerrada). $\mathbf{Set}$ es cartesiana cerrada.

**Demostración · [Proposición 9.6](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-set).** El terminal es un punto y el producto es el cartesiano. Sea $B^A$ el conjunto de funciones y $\operatorname{ev}(f,a)=f(a)$. Dada $g:C\times A\to B$, la ecuación [(9.1)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-ev) dice $\lambda g(c)(a)=g(c,a)$ para todo $c$ y $a$: esa fórmula define una $\lambda g$ y obliga a que sea la única. $\blacksquare$

∎

La cuenta $\lvert B^A\rvert=\lvert B\rvert^{\lvert A\rvert}$ vale también con conjuntos vacíos: $\lvert B^{\varnothing}\rvert=1$ (hay una sola función vacía) y $\lvert\varnothing^A\rvert=0$ si $A\ne\varnothing$.

### Un conjunto ordenado con implicación

Los órdenes son categorías **delgadas** (*thin*: a lo más una flecha entre dos objetos; [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). Ahí el producto es el ínfimo $a\wedge b$, el terminal es el máximo $\top$, y todo diagrama conmuta.

**Proposición 9.7** (órdenes cartesianos cerrados). Un orden con máximo e ínfimos binarios es cartesiano cerrado si y solo si para todo $a,b$ hay un elemento $a\to b$ tal que, para todo $x$,

$$
\begin{gathered}x\wedge a\le b\\ \iff x\le a\to b.\end{gathered}\tag{9.3}
$$

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-poset).** El exponencial $b^a$ es un objeto con flecha $\operatorname{ev}$, es decir con $b^a\wedge a\le b$, tal que de cada $x$ con $x\wedge a\le b$ sale una flecha $x\to b^a$, es decir $x\le b^a$. Si $b^a$ existe, la vuelta de [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp) sale de que $x\le b^a$ implica $x\wedge a\le b^a\wedge a\le b$. Si existe $a\to b$ con [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), al poner $x=a\to b$ sale la evaluación, y la flecha única es automática porque el orden es delgado. $\blacksquare$

∎

La flecha $\operatorname{ev}$ es el **modus ponens**: $(a\to b)\wedge a\le b$. Tres ejemplos. En una cadena con máximo, $a\to b$ es $\top$ si $a\le b$ y $b$ si no. En el conjunto de partes $\mathcal P(S)$, $a\to b=(S\setminus a)\cup b$. Y en $\operatorname{Div}(12)$ el ínfimo es el máximo común divisor y $a\to b$ es el mayor $x$ con $\operatorname{mcd}(x,a)\mid b$. Como el máximo es 12 y la negación se define como $\neg a=a\to1$, donde 1 es el mínimo, sale $\neg2=3$, $\neg3=4$ y $\neg\neg2=4\ne2$.

**Observación 9.8** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) es el orden de divisibilidad de 1, 2, 3, 4, 6, 12, con producto $\operatorname{mcd}$ y coproducto $\operatorname{mcm}$ ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).

*Diagrama: **$\operatorname{Div}(12)$ como cartesiana cerrada.** El diagrama de Hasse, la regla de la implicación y algunas negaciones. $2\vee\neg2=\operatorname{mcm}(2,3)=6$, que no es el máximo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-3))

### Cat

**Teorema 9.9** (Cat es cartesiana cerrada). En $\mathbf{Cat}$, las categorías pequeñas y los funtores, el exponencial $\mathcal D^{\mathcal C}$ es la categoría de funtores $[\mathcal C,\mathcal D]$ ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)).

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-cat).** El terminal es la categoría con un objeto y su identidad, y el producto es $\mathcal E\times\mathcal C$. Define $\operatorname{ev}:[\mathcal C,\mathcal D]\times\mathcal C\to\mathcal D$ por $\operatorname{ev}(F,c)=Fc$ y, para $(\alpha,f):(F,c)\to(F',c')$, $\operatorname{ev}(\alpha,f)=F'f\circ\alpha_c$; es un funtor por la naturalidad de $\alpha$. Sea $H:\mathcal E\times\mathcal C\to\mathcal D$. Para cada $e$, $\lambda H(e)=H(e,-)$ es un funtor $\mathcal C\to\mathcal D$. Para $u:e\to e'$, las flechas $H(u,\operatorname{id}_c)$ forman una transformación natural $\lambda H(u)$, porque $H(\operatorname{id},f)\circ H(u,\operatorname{id})=H(u,f)=H(u,\operatorname{id})\circ H(\operatorname{id},f)$. La funtorialidad de $H$ hace que $\lambda H$ sea funtor, y $\operatorname{ev}\circ(\lambda H\times\operatorname{id})$ da $H(\operatorname{id}_{e'},f)\circ H(u,\operatorname{id}_c)=H(u,f)$. Si $K:\mathcal E\to[\mathcal C,\mathcal D]$ cumple $\operatorname{ev}\circ(K\times\operatorname{id})=H$, entonces $K(e)(c)=H(e,c)$, $K(e)(f)=H(\operatorname{id}_e,f)$ (evaluando en $(\operatorname{id},f)$) y $K(u)_c=H(u,\operatorname{id}_c)$ (evaluando en $(u,\operatorname{id})$): $K=\lambda H$. $\blacksquare$

∎

### Dos consecuencias y dos que no lo son

En una CCC valen las leyes de los exponentes de la escuela. Por ejemplo, $(B\times C)^A\cong B^A\times C^A$: para todo $X$,

$$
\begin{gathered}
\operatorname{Hom}(X,(B\times C)^A)\\
\cong\operatorname{Hom}(X\times A,B\times C)\\
\cong\operatorname{Hom}(X\times A,B)\\
\times\operatorname{Hom}(X\times A,C),
\end{gathered}
$$

y el último término es $\operatorname{Hom}(X,B^A\times C^A)$; todas las biyecciones son naturales en $X$, así que Yoneda ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)) da el isomorfismo. Si además hay objeto inicial $0$, entonces $0\times A\cong0$, porque $\operatorname{Hom}(0\times A,B)\cong\operatorname{Hom}(0,B^A)$ tiene exactamente un elemento para todo $B$.

**Proposición 9.10** (Grp no es cartesiana cerrada). $\mathbf{Grp}$ no es cartesiana cerrada.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-grp).** El grupo trivial $1$ es a la vez terminal e inicial. Si $\mathbf{Grp}$ fuera CCC, por lo anterior $1\times A\cong1$ para todo $A$. Pero $1\times A\cong A$. Luego todo grupo sería trivial, y $\mathbb Z/2$ no lo es. $\blacksquare$

∎

El mismo argumento sirve en cualquier categoría con **objeto cero** (*zero object*, inicial y terminal a la vez) y algún objeto no isomorfo a él, como $\mathbf{Ab}$ o $\mathbf{Vect}_K$. Tienen otra estructura de «funciones», la de las flechas lineales, pero es adjunta del producto **tensorial**, no del cartesiano ([cap. 13](https://aaramirez.github.io/mate-teoria-de-categorias/13-categorias-monoidales.html)).

**$\mathbf{Top}$ tampoco es cartesiana cerrada** (se enuncia con referencia): con $S$ el espacio de Sierpiński y $\mathbb Q$ los racionales, no existe el exponencial $S^{\mathbb Q}$; la demostración está en la página sobre [categorías cómodas de espacios](https://ncatlab.org/nlab/show/convenient+category+of+topological+spaces). Por eso en topología algebraica se trabaja con subcategorías, como los espacios compactamente generados, que sí son cerradas. Los cocientes están en [Topología](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html).

## El cálculo lambda tipado como lenguaje de una cartesiana cerrada (el cálculo lambda está en Lenguajes de programación)

El [cálculo lambda](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html) con tipos describe funciones sin nombre. Sus **tipos** (*types*) son unos tipos base, $1$, $A\times B$ y $A\to B$; sus **términos** (*terms*) son variables $x$, el par vacío $\langle\rangle$, pares $\langle s,t\rangle$, proyecciones $\pi_1t,\pi_2t$, abstracciones $\lambda x{:}A.\,t$, aplicaciones $s\,t$ y constantes $f\,t$ para funciones dadas $f:A\to B$. Un **contexto** $\Gamma=x_1{:}A_1,\dots,x_n{:}A_n$ lista las variables libres con su tipo, y $\Gamma\vdash t:B$ dice que $t$ tiene tipo $B$ en ese contexto.

La idea: **un término es una flecha** del producto de los tipos de su contexto a su tipo. En una CCC $\mathcal C$, donde cada tipo base y cada constante tienen un objeto y una flecha asignados, se define $\llbracket t\rrbracket:\llbracket\Gamma\rrbracket\to\llbracket B\rrbracket$, con $\llbracket A\to B\rrbracket=\llbracket B\rrbracket^{\llbracket A\rrbracket}$ y el producto de los tipos del contexto, asociado así: $\llbracket\varnothing\rrbracket=1$ y $\llbracket\Gamma,x{:}A\rrbracket=\llbracket\Gamma\rrbracket\times\llbracket A\rrbracket$:

| Término | Flecha |
|---|---|
| $x_i$ | $\pi_i$ |
| $\langle\rangle$ | la única flecha a $1$ |
| $\langle s,t\rangle$, $\pi_it$ | $\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$, $\pi_i\circ\llbracket t\rrbracket$ |
| $f\,t$ | $f\circ\llbracket t\rrbracket$ |
| $s\,t$ | $\operatorname{ev}\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$ |
| $\lambda x{:}A.\,t$ | $\lambda\llbracket t\rrbracket$, con $t$ en el contexto $\Gamma,x{:}A$ |

*Diagrama: **Interpretar un término como flecha.** Según la forma del término se elige la operación categórica y se interpretan antes sus partes.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-4))

> **Laboratorio interactivo: Diagrama a lambda término: combina flechas en una cartesiana cerrada y mira el término del cálculo lambda que les corresponde**
>
> La bandeja trae las flechas de una CCC de conjuntos finitos. Elige $u$ y $v$ y combínalas: componer, emparejar, currificar o aplicar. Cada flecha nueva sale dibujada (los objetos se arrastran con el dedo) con su término, antes y después de reducir, y el laboratorio comprueba entrada por entrada que la flecha y el término calculan lo mismo. Arranca currificando $k:A\times B\to C$.
>
> Toca una flecha de la bandeja para ponerla en u, y otra para v. Luego elige cómo combinarlas. Los tipos son A = {1, 2, 3}, B = {x, y} y C = {0, 1}. Y⇒Z es el exponencial de Z con Y, el objeto de las funciones de Y a Z.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-2

Que la traducción sea buena es un teorema: los términos que el cálculo considera iguales dan la misma flecha. Las igualdades son la **β-reducción** (*β-reduction*) $(\lambda x.\,t)\,s=t[s/x]$, la **η** (*η-conversion*) $\lambda x.\,f\,x=f$ (con $x$ no libre en $f$), las de pares y la η del tipo $1$: todo término $t:1$ es igual a $\langle\rangle$. La pieza clave es que sustituir es componer.

**Lema 9.11** (sustitución). Si $\Gamma=x_1{:}A_1,\dots$ y $t$ está en el contexto $\Gamma$, y $\sigma_i$ son términos de tipo $A_i$ en el contexto $\Delta$, entonces $\llbracket t[\sigma]\rrbracket=\llbracket t\rrbracket\circ\langle\llbracket\sigma_1\rrbracket,\dots,\llbracket\sigma_n\rrbracket\rangle$.

**Demostración · [Lema 9.11](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sustitucion).** Escribe $s=\langle\llbracket\sigma_1\rrbracket,\dots\rangle$. Primero para sustituciones de variables por variables (renombres), por inducción en $t$. Variable: $\pi_i\circ s=\llbracket\sigma_i\rrbracket$. Par, proyección, constante y aplicación salen de la hipótesis de inducción y de $\langle a,b\rangle\circ s=\langle a\circ s,b\circ s\rangle$. Abstracción: dentro de $\lambda x$ el renombre se extiende con $x\mapsto x$, cuya flecha es $s\times\operatorname{id}$; la inducción da $\llbracket t\rrbracket\circ(s\times\operatorname{id})$, y $\lambda(\llbracket t\rrbracket\circ(s\times\operatorname{id}))=\lambda\llbracket t\rrbracket\circ s$ por la naturalidad en $C$ de [Teorema 9.4](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-adjunta). Esto incluye el **debilitamiento** (*weakening*): ver $t$ en $\Delta,y$ es componer con la proyección $\pi_1$. Ya con él, la misma inducción vale para sustituciones generales: en el caso $\lambda x$ la sustitución extendida es $(\sigma_i \text{ debilitada}, x)$, cuya flecha es $\langle s\circ\pi_1,\pi_2\rangle=s\times\operatorname{id}$. $\blacksquare$

∎

**Teorema 9.12** (corrección). En toda CCC, los términos iguales por β, η y las leyes de pares tienen la misma interpretación.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-correccion).** **β.** Sea $h=\llbracket t\rrbracket:\llbracket\Gamma\rrbracket\times A\to B$ y $a=\llbracket s\rrbracket$. Entonces $\llbracket(\lambda x.t)s\rrbracket=\operatorname{ev}\circ\langle\lambda h,a\rangle=\operatorname{ev}\circ(\lambda h\times\operatorname{id})\circ\langle\operatorname{id},a\rangle=h\circ\langle\operatorname{id},a\rangle$, que es $\llbracket t[s/x]\rrbracket$ por [Lema 9.11](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sustitucion). **η.** Si $\llbracket f\rrbracket=m$, el cuerpo $f\,x$ es $\operatorname{ev}\circ(m\times\operatorname{id})$ (debilitamiento), cuya transpuesta es $m$ por unicidad. **Pares.** $\pi_1\circ\langle a,b\rangle=a$, $\pi_2\circ\langle a,b\rangle=b$ y $\langle\pi_1\circ m,\pi_2\circ m\rangle=m$; para el tipo $1$, todas las flechas a $1$ son iguales. Las igualdades se conservan dentro de un término más grande porque la interpretación se define por partes. $\blacksquare$

∎

Hay también la vuelta, que se enuncia sin demostración: los tipos y los términos, módulo estas igualdades, forman una CCC (la **categoría sintáctica**, *syntactic category*), y dos términos iguales en todas las CCC son iguales en el cálculo. Es el teorema de Lambek y Scott ([cartesianas cerradas](https://ncatlab.org/nlab/show/cartesian+closed+category)). El [cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html) sigue con $\mathbf{Tip}$. La idea tiene usos en compiladores: la máquina abstracta categórica (*categorical abstract machine*) evalúa combinadores de CCC y dio nombre a Caml, y Conal Elliott propuso [compilar a categorías](http://conal.net/papers/compiling-to-categories/): reinterpretar un programa en otra CCC, como circuitos o derivadas.

## La lógica intuicionista y las álgebras de Heyting (Curry-Howard está en Lógica simbólica)

El ejemplo concreto es el **espacio de tres puntos**: $X=\{1,2,3\}$ con abiertos $\varnothing$, $\{1\}$, $\{2\}$, $\{1,2\}$ y $X$.

**Observación 9.13** (La galería). **El espacio de tres puntos** (entra aquí) es ese $X$. Los conjuntos abiertos, ordenados por inclusión, son una categoría delgada; los espacios están en [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html).

Imagina cada abierto como una afirmación que se puede comprobar con observaciones finitas: «el punto está en $U$». El «y» es la intersección y el «o», la unión. ¿Qué es la implicación? Por [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), $U\to V$ debe ser el mayor abierto $W$ con $W\cap U\subseteq V$. La negación es $\neg U=U\to\varnothing$.

> **Laboratorio interactivo: El álgebra de Heyting de los abiertos: en un espacio pequeño, calcula la negación de un abierto y mira que su doble negación no lo devuelve**
>
> Elige una topología de partida o marca tú mismo qué subconjuntos de $\{1,2,3\}$ son abiertos (el laboratorio comprueba que sea una topología). Después elige $U$, $V$ y la operación: el resultado se resalta en el **retículo** (*lattice*: aquí, los abiertos ordenados por inclusión, con su ínfimo y su supremo) y, en la implicación y la negación, se listan los abiertos que la definen. La tabla de abajo resume cada abierto.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-3

*Diagrama: **El espacio y sus abiertos.** A la izquierda, los tres puntos con los abiertos como óvalos; a la derecha, el retículo, donde la negación de $\{1\}$ es $\{2\}$. El punto 3 no está en ningún abierto pequeño, y por eso $\{1\}\cup\neg\{1\}$ no llega a $X$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-5))

*Diagrama: **Calcular una implicación.** Se recorren los abiertos, se guardan los que cumplen $W\cap U\subseteq V$ y se unen.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-6))

**Definición 9.14** (álgebra de Heyting). Un **álgebra de Heyting** (*Heyting algebra*) es un orden con mínimo $0$, máximo $1$, ínfimos $a\wedge b$, supremos $a\vee b$ y una implicación $a\to b$ que cumple [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp). Es una CCC delgada con coproductos finitos. La **negación** es $\neg a=a\to0$, y es un **álgebra de Boole** si además $a\vee\neg a=1$ para todo $a$ ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)).

**Proposición 9.15** (los abiertos son Heyting). Los abiertos de un espacio $X$ forman un álgebra de Heyting con $U\to V$ igual a la unión de todos los abiertos $W$ con $W\cap U\subseteq V$.

**Demostración · [Proposición 9.15](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-abiertos).** Las uniones e intersecciones finitas de abiertos son abiertas, así que hay $\varnothing$, $X$, $\wedge$ y $\vee$. Sea $W^*$ la unión de los $W$ con $W\cap U\subseteq V$. Es abierto, y $W^*\cap U=\bigcup(W\cap U)\subseteq V$. Luego si $Y\subseteq W^*$, $Y\cap U\subseteq V$; y si $Y\cap U\subseteq V$, $Y$ es uno de los $W$ y $Y\subseteq W^*$. $\blacksquare$

∎

Por tanto $\neg U$ es el **interior** del complemento. En el espacio de tres puntos: $\neg\{1\}=\{2\}$ y $\{1\}\cup\neg\{1\}=\{1,2\}\ne X$. Además $\neg\{1,2\}=\varnothing$ y $\neg\neg\{1,2\}=X\ne\{1,2\}$.

**Teorema 9.16** (la doble negación). En un álgebra de Heyting, para todo $u$: $u\le\neg\neg u$ y $\neg\neg\neg u=\neg u$.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-doble).** Por [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp), $u\wedge\neg u\le0$, o sea $\neg u\wedge u\le0$, o sea $u\le\neg u\to0=\neg\neg u$. La negación invierte el orden: si $u\le v$, entonces $\neg v\wedge u\le\neg v\wedge v\le0$, así que $\neg v\le\neg u$. Aplicada a $u\le\neg\neg u$ da $\neg\neg\neg u\le\neg u$; y la primera parte aplicada a $\neg u$ da $\neg u\le\neg\neg\neg u$. $\blacksquare$

∎

**Proposición 9.17** (distributividad y De Morgan). En un álgebra de Heyting, $a\wedge(b\vee c)=(a\wedge b)\vee(a\wedge c)$ y $\neg(a\vee b)=\neg a\wedge\neg b$.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-distributiva).** «$\ge$» es claro. Sea $d=(a\wedge b)\vee(a\wedge c)$. Como $b\wedge a\le d$, sale $b\le a\to d$, y lo mismo $c$; luego $b\vee c\le a\to d$, es decir $(b\vee c)\wedge a\le d$. (Es «$-\wedge a$ es adjunto izquierdo y conserva supremos».) Para De Morgan: $x\le\neg(a\vee b)$ equivale a $x\wedge(a\vee b)=0$, que por distributividad equivale a $x\wedge a=0$ y $x\wedge b=0$, es decir, a $x\le\neg a\wedge\neg b$. $\blacksquare$

∎

**Proposición 9.18** (cuándo es de Boole). Un álgebra de Heyting es de Boole si y solo si $\neg\neg u=u$ para todo $u$.

**Demostración · [Proposición 9.18](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-boole).** (⇒) $\neg\neg u=\neg\neg u\wedge(u\vee\neg u)=(\neg\neg u\wedge u)\vee(\neg\neg u\wedge\neg u)=u\vee0=u$, usando $u\le\neg\neg u$. (⇐) Por De Morgan $\neg(u\vee\neg u)=\neg u\wedge\neg\neg u=0$, así que $\neg\neg(u\vee\neg u)=1$, y por hipótesis $u\vee\neg u=1$. $\blacksquare$

∎

Ahora la lógica. La **lógica intuicionista** (*intuitionistic logic*) es la de las pruebas que construyen: «$p\vee q$» exige dar una prueba de una de las dos. Sus reglas de [deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html) (*natural deduction*), los tipos son proposiciones y los términos, pruebas: el cálculo de la sección anterior, con sumas, es el lenguaje de las pruebas, y un álgebra de Heyting es lo que queda cuando solo importa **si** hay prueba.

### Práctica (en la terminal): Heyting en Python: los abiertos sin tercero excluido

Entra en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), que ya tiene `catfin.py`, y activa su entorno.

```
# Windows
cd $HOME\categorias
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `heyting.py`.

```
"""Operaciones de Heyting sobre los abiertos de una topología finita."""
import sys
from itertools import combinations

from catfin import orden, verificar

sys.stdout.reconfigure(encoding="utf-8")

def conjunto(u):
    return "{" + ",".join(str(p) for p in sorted(u)) + "}" if u else "∅"

def es_topologia(puntos, abiertos):
    return (frozenset() in abiertos and frozenset(puntos) in abiertos
            and all(u & v in abiertos and u | v in abiertos for u, v in combinations(abiertos, 2)))

def implica(abiertos, u, v):
    """U → V: la unión de todos los abiertos W con W ∩ U ⊆ V."""
    return frozenset().union(*[w for w in abiertos if w & u <= v])

def analizar(titulo, puntos, abiertos):
    ab = [frozenset(u) for u in abiertos]
    assert es_topologia(puntos, ab), "no es una topología"
    x, vacio = frozenset(puntos), frozenset()
    nombre = {conjunto(u): u for u in ab}
    cat = orden(nombre, lambda a, b: nombre[a] <= nombre[b])
    assert verificar(cat) == []
    # La propiedad universal de la exponencial: W ∩ U ⊆ V  si y solo si  W ⊆ (U → V).
    ternas = [(w, u, v) for w in ab for u in ab for v in ab]
    assert all((w & u <= v) == (w <= implica(ab, u, v)) for w, u, v in ternas)
    print(f"\n{titulo}: {len(ab)} abiertos, {len(cat.flechas)} flechas, "
          f"{len(ternas)} ternas cumplen la adjunción")
    print(f"{'U':<8}{'¬U':<8}{'¬¬U':<8}{'U∨¬U':<8}")
    malos = []
    for u in ab:
        no_u = implica(ab, u, vacio)
        doble = implica(ab, no_u, vacio)
        print(f"{conjunto(u):<8}{conjunto(no_u):<8}{conjunto(doble):<8}{conjunto(u | no_u):<8}")
        assert u <= doble and implica(ab, doble, vacio) == no_u
        if u | no_u != x:
            malos.append(conjunto(u))
    print("U ∨ ¬U no es todo el espacio para:", ", ".join(malos) or "ninguno (es booleana)")
    print(f"{'U':<8}{'V':<8}{'U∧V':<8}{'U∨V':<8}{'U→V':<8}")
    for u, v in ((ab[1], ab[min(2, len(ab) - 1)]), (ab[-2], ab[1])):
        fila = (u, v, u & v, u | v, implica(ab, u, v))
        print("".join(f"{conjunto(w):<8}" for w in fila))

if __name__ == "__main__":
    analizar("Tres puntos", {1, 2, 3}, [(), (1,), (2,), (1, 2), (1, 2, 3)])
    analizar("Sierpiński", {1, 2}, [(), (1,), (1, 2)])
    analizar("Discreto de dos puntos", {1, 2}, [(), (1,), (2,), (1, 2)])
```

El programa construye con `orden` la categoría de abiertos, comprueba sobre todas las ternas la adjunción [(9.3)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-imp) calcula la tabla de negaciones y, para dos pares de abiertos, $U\wedge V$, $U\vee V$ y $U\to V$. Ejecútalo:

```
python heyting.py
```

2. La salida, en esta máquina:

```
Tres puntos: 5 abiertos, 14 flechas, 125 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2,3} ∅       {1,2,3}
{1}     {2}     {1}     {1,2}
{2}     {1}     {2}     {1,2}
{1,2}   ∅       {1,2,3} {1,2}
{1,2,3} ∅       {1,2,3} {1,2,3}
U ∨ ¬U no es todo el espacio para: {1}, {2}, {1,2}
U       V       U∧V     U∨V     U→V
{1}     {2}     ∅       {1,2}   {2}
{1,2}   {1}     {1}     {1,2}   {1}

Sierpiński: 3 abiertos, 6 flechas, 27 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2}   ∅       {1,2}
{1}     ∅       {1,2}   {1}
{1,2}   ∅       {1,2}   {1,2}
U ∨ ¬U no es todo el espacio para: {1}
U       V       U∧V     U∨V     U→V
{1}     {1,2}   {1}     {1,2}   {1,2}
{1}     {1}     {1}     {1}     {1,2}

Discreto de dos puntos: 4 abiertos, 9 flechas, 64 ternas cumplen la adjunción
U       ¬U      ¬¬U     U∨¬U
∅       {1,2}   ∅       {1,2}
{1}     {2}     {1}     {1,2}
{2}     {1}     {2}     {1,2}
{1,2}   ∅       {1,2}   {1,2}
U ∨ ¬U no es todo el espacio para: ninguno (es booleana)
U       V       U∧V     U∨V     U→V
{1}     {2}     ∅       {1,2}   {2}
{2}     {1}     ∅       {1,2}   {1}
```

3. Añade al final una topología tuya, por ejemplo `analizar("Mía", {1, 2, 3}, [(), (1,), (1, 2), (1, 3), (1, 2, 3)])`, y vuelve a ejecutar. Si le quitas un abierto necesario, el programa avisa que no es una topología.

La segunda tabla de cada bloque muestra las otras operaciones: en los tres puntos, $\{1\}\to\{2\}$ es $\{2\}$ y $\{1,2\}\to\{1\}$ es $\{1\}$.

**Qué observar:** los abiertos $U$ para los que $U\vee\neg U$ no es todo el espacio. En los tres puntos son $\{1\}$, $\{2\}$ y $\{1,2\}$; en la topología discreta, ninguno, porque cada abierto tiene su complemento abierto.

## El clasificador de subobjetos y los topos elementales

En $\mathbf{Set}$, un subconjunto $S\subseteq X$ se describe igual de bien con una función $X\to\{0,1\}$ que dice quién está dentro. Para generalizarlo, un **subobjeto** (*subobject*) de $X$ es una clase de monomorfismos $m:S\to X$ ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), donde $m$ y $m'$ son el mismo si $m=m'\circ k$ con $k$ un isomorfismo; $\operatorname{Sub}(X)$ es su conjunto, ordenado por inclusión.

**Definición 9.19** (clasificador de subobjetos). Sea $\mathcal C$ con terminal y límites finitos. Un **clasificador de subobjetos** (*subobject classifier*) es un objeto $\Omega$ con una flecha $\mathrm{true}:1\to\Omega$ tal que para cada mono $m:S\to X$ hay una **única** $\chi_m:X\to\Omega$ que hace de $S$ el producto fibrado ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)) de $\mathrm{true}$ a lo largo de $\chi_m$:

$$
\begin{CD}
S @>{!}>> 1\\
@VmVV @VV{\mathrm{true}}V\\
X @>>{\chi_m}> \Omega
\end{CD}
$$

*Diagrama: **El cuadrado del clasificador.** La flecha característica $\chi_m$ (con guiones) es la única que vuelve $S$ el producto fibrado. Dar un subobjeto es dar una flecha a $\Omega$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-7))

Con $\chi$ se escribe $\operatorname{Sub}(X)\cong\operatorname{Hom}(X,\Omega)$: el funtor $\operatorname{Sub}$ es representable ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)).

**Proposición 9.20** (en Set, Ω = {0, 1}). $\Omega=\{0,1\}$ y $\mathrm{true}=1$ clasifican en $\mathbf{Set}$.

**Demostración · [Proposición 9.20](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-omega-set).** Para $S\subseteq X$, pon $\chi(x)=1$ si $x\in S$ y $0$ si no. El producto fibrado de $\mathrm{true}$ es $\{x:\chi(x)=1\}=S$. Unicidad: cualquier $\chi'$ con ese producto fibrado cumple $\chi'^{-1}(1)=S$, y una función a $\{0,1\}$ queda determinada por la preimagen de $1$. $\blacksquare$

∎

**Definición 9.21** (topos elemental). Un **topos elemental** (*elementary topos*) es una categoría con límites finitos, exponenciales para todo par de objetos (es cartesiana cerrada) y clasificador de subobjetos.

De esos axiomas se deduce que también hay colímites finitos (es un teorema de Paré, que no demostramos). La noción la aislaron Lawvere y Tierney hacia 1970; antes, Grothendieck había usado los topos de haces en geometría algebraica ([topos](https://ncatlab.org/nlab/show/topos)). $\mathbf{Set}$ es el topos modelo. $\mathbf{Grp}$ y $\mathbf{Top}$ no lo son (no son CCC).

> **Laboratorio interactivo: El clasificador de subobjetos: en Set es {0, 1}; en la categoría de grafos mira los cinco valores de verdad que aparecen**
>
> Elige $S$ dentro de $X$ tocando sus elementos (vértices y aristas, o puntos). El laboratorio pinta la flecha $\chi:X\to\Omega$: qué valor recibe cada elemento. Cambia a «En Set» para comparar.
>
> Toca para poner o quitar del subobjeto S (en color). Una arista arrastra consigo sus extremos; quitar un vértice quita sus aristas.
>
> El objeto X:
>
> El clasificador Ω, con los valores que usa χ en color:
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-4

Un **grafo dirigido** (*directed graph*) con lazos y flechas múltiples es un conjunto de vértices $V$, uno de aristas $E$ y dos funciones $s,t:E\to V$; un morfismo manda vértices a vértices y aristas a aristas respetando $s$ y $t$. Un subgrafo es un par de subconjuntos cerrado por extremos.

**Observación 9.22** (La galería). **El grafo $Q$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)), con vértices 1, 2, 3 y aristas $a:1\to2$, $b:2\to3$, $c:1\to3$, es un objeto de esta categoría; allí generaba caminos, aquí tiene subgrafos.

*Diagrama: **El clasificador de grafos.** $\Omega$ tiene dos vértices, «fuera» y «dentro», y cinco flechas; $\mathrm{true}$ elige «dentro» con su lazo marcado.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-8))

**Proposición 9.23** (el clasificador de grafos). El grafo $\Omega$ con vértices $\{\text{fuera},\text{dentro}\}$ y cinco aristas, descritas por las tres preguntas «¿está el inicio en $S$?, ¿el final?, ¿la arista?» (nada; solo el final; solo el inicio; los dos extremos sin la arista; la arista), y con $\mathrm{true}$ eligiendo «dentro» y la arista «arista dentro», clasifica los subgrafos.

**Demostración · [Proposición 9.23](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-omega-grafos).** Las cinco combinaciones son las posibles, porque una arista en $S$ tiene sus extremos en $S$. Dado $S\subseteq G$, define $\chi$ en los vértices con «dentro» si está en $S$ y en cada arista con la combinación de sus tres respuestas; respeta $s$ y $t$ por construcción, y la preimagen de $\mathrm{true}$ es $S$. Unicidad: sea $\chi'$ con preimagen de $\mathrm{true}$ igual a $S$. En vértices queda fijada. En una arista $e$, $\chi'(e)$ es una arista de $\Omega$ entre $\chi'(se)$ y $\chi'(te)$. Si no son ambos «dentro», hay una sola. Si lo son, hay dos, y la de $\mathrm{true}$ corresponde a $e\in S$. $\blacksquare$

∎

Así, las aristas tienen cinco valores de verdad y los vértices dos. El terminal de los grafos es el lazo (un vértice, una arista), y sus subgrafos son tres: nada, el vértice y el lazo entero. Esos son los **valores de verdad globales**, las flechas $1\to\Omega$: hay uno intermedio, «existe pero no está conectado consigo mismo».

## Ejemplos: los haces sobre un espacio y los conjuntos que varían en el tiempo

### Haces

Piensa en las funciones continuas reales: a cada abierto $U$ le corresponde el conjunto $F(U)$ de funciones continuas $U\to\mathbb R$; si $V\subseteq U$, se restringen; y funciones definidas en los trozos de un cubrimiento, que coinciden en los solapes, se pegan en una sola.

**Definición 9.24** (haz). Un **prehaz** (*presheaf*) sobre $X$ es un funtor contravariante $F$ de los abiertos a $\mathbf{Set}$. Es un **haz** (*sheaf*) si para todo abierto $U$, todo cubrimiento $U=\bigcup U_i$ y toda familia $s_i\in F(U_i)$ que coincide en cada $U_i\cap U_j$, hay un **único** $s\in F(U)$ que restringe a cada $s_i$.

El prehaz de las funciones **acotadas** no es un haz en $\mathbb R$: $f(x)=x$ es acotada en cada intervalo $(-n,n)$ pero no en la unión. Los morfismos de haces son las transformaciones naturales y forman la categoría $\mathbf{Sh}(X)$.

**Proposición 9.25** (haces sobre tres puntos). Un haz sobre el espacio de tres puntos es lo mismo que un diagrama $Q\xleftarrow{\rho_1}P\xrightarrow{\rho_2}R$ de conjuntos: $P=F(X)$, $Q=F(\{1\})$, $R=F(\{2\})$.

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-sh-tres).** El vacío se cubre con la familia vacía, así que $F(\varnothing)$ es un punto. $\{1,2\}$ se cubre con $\{1\}$ y $\{2\}$, que no se cortan: el pegado dice $F(\{1,2\})\cong Q\times R$. Todo cubrimiento de $X$ contiene a $X$ (es el único abierto con el punto 3), así que no impone nada sobre $F(X)$; y los cubrimientos que contienen a $U$ mismo se cumplen solos. Luego un haz queda dado por $P$, $Q$, $R$ y la restricción $P\to Q\times R$, que es un par de funciones; y cada tal diagrama define un haz con esas reglas. Un morfismo es una terna de funciones que conmuta con $\rho_1$ y $\rho_2$. $\blacksquare$

∎

*Diagrama: **El haz como diagrama.** $F(\{1,2\})$ está forzado y $F(\varnothing)$ es un punto; queda un diagrama con dos flechas que salen de $F(X)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-9))

Para un espacio cualquiera, $\mathbf{Sh}(X)$ es un topos y su clasificador es $\Omega(U)=\{\text{abiertos }W\subseteq U\}$ (con referencia: [haces](https://ncatlab.org/nlab/show/sheaf)). En el de tres puntos da $2$ valores en $\{1\}$, $2$ en $\{2\}$, $4=2\times2$ en $\{1,2\}$ y $5$ en $X$. Los valores de verdad globales $1\to\Omega$ son **los cinco abiertos**: el álgebra de Heyting del laboratorio 3 es la lógica de este universo.

### Conjuntos que varían en el tiempo

Un **conjunto en etapas** (o que varía en el tiempo) es $X_0\to X_1\to X_2$: conjuntos y funciones que dicen en qué se convierte cada elemento. Puede haber fusiones (dos elementos distintos que se vuelven uno) y elementos que aparecen. Un subobjeto es una parte $S_n\subseteq X_n$ **cerrada**: lo que entra, se queda. Es como el saber en el tiempo: una vez establecido, no se olvida.

> **Laboratorio interactivo: Conjuntos en el tiempo: arma un conjunto que cambia en tres etapas y mira por qué «p o no p» no vale en la etapa inicial**
>
> Cada columna es una etapa y las flechas dicen en qué se convierte cada elemento. Toca un elemento para marcar que cumple $p$ (desde ahí en adelante) y cambia las flechas con los selectores. La tabla da, para cada elemento, el valor de $p$, $\neg p$, $p\vee\neg p$ y $\neg\neg p$.
>
> Un elemento que cumple p la sigue cumpliendo en las etapas siguientes.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-lab-5

**Teorema 9.26** (el clasificador en etapas). En conjuntos en tres etapas, $\Omega_n=\{\text{desde }k: n\le k\le2\}\cup\{\text{nunca}\}$, con las transiciones que mandan «desde $k$» a «desde $\max(k,n+1)$» y «nunca» a «nunca», clasifica los subobjetos con $\mathrm{true}_n$ = «desde $n$».

**Demostración · [Teorema 9.26](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-etapas).** Sea $S\subseteq X$ cerrada. Para $x\in X_n$, sea $\chi_n(x)$ «desde la primera etapa $m\ge n$ en que la imagen de $x$ está en $S$», o «nunca». Conmuta con las transiciones: la primera etapa para la imagen $x'$ de $x$ es la de $x$ si era mayor que $n$, y $n+1$ si $x$ ya estaba en $S$ (por cierre), que es la fórmula. La preimagen de $\mathrm{true}$ es $\{x:\chi_n(x)=\text{desde }n\}=S_n$. Unicidad: si $\chi'$ natural tiene esa preimagen, $\chi'_n(x)=\text{desde }k$ si y solo si la imagen de $x$ en la etapa $k$ está en $S$ y en ninguna anterior, porque $\chi'$ conmuta con las transiciones y «desde $k$» llega a $\mathrm{true}$ exactamente en la etapa $k$. $\blacksquare$

∎

Hay 4 valores en la etapa 0, 3 en la 1 y 2 en la 2. Las operaciones son las de un álgebra de Heyting de «conjuntos de etapas cerrados hacia el futuro». Si $p$ se vuelve cierta en la etapa 2, entonces $\neg p$ (que dice «no lo será nunca») es **nunca** y $p\vee\neg p$ es «desde la 2», no «desde la 0».

*Diagrama: **Los valores de verdad en el tiempo.** En cada etapa, los valores posibles; las flechas llevan «desde 0» a «desde 1» y «desde 1» a «desde 2». Lo cierto ahora sigue cierto después.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#09-diagrama-10))

Los tres ejemplos (grafos, haces de tres puntos y etapas) son categorías de funtores a $\mathbf{Set}$ desde una categoría pequeña: dos flechas paralelas, un diagrama con dos flechas que salen de un punto y la cadena $0\to1\to2$. **Toda** categoría de funtores de ese tipo es un topos (con referencia: [clasificador](https://ncatlab.org/nlab/show/subobject+classifier)); el exponencial se calcula con Yoneda, $B^A(c)=\operatorname{Nat}(\operatorname{Hom}(c,-)\times A,B)$, y no punto a punto.

## Un topos donde el tercero excluido falla

Un topos es **booleano** (*boolean*) si cada $\operatorname{Sub}(X)$ es un álgebra de Boole. $\mathbf{Set}$ lo es: $S\cup(X\setminus S)=X$.

**Teorema 9.27** (tres topos que no son booleanos). Ni los haces sobre el espacio de tres puntos, ni los grafos, ni los conjuntos en tres etapas son booleanos.

**Demostración · [Teorema 9.27](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#cat09-no-boole).** En los tres basta un subobjeto $S$ con $S\vee\neg S\ne X$, donde $\neg S$ es el mayor subobjeto disjunto de $S$.

**Haces.** Los subobjetos del haz terminal $1$ (un punto en cada abierto) son los abiertos; el subhaz $\{1\}$ tiene $\neg\{1\}=\{2\}$ y $\{1\}\vee\{2\}=\{1,2\}\ne X$.

**Grafos.** En el grafo de una arista $e:u\to v$, sea $S=\{u\}$. Un subgrafo disjunto de $S$ no puede tener $u$, ni $e$; el mayor es $\{v\}$. Entonces $S\vee\neg S=\{u,v\}$, sin la arista.

**Etapas.** Con $X_n$ un punto en cada etapa y $S$ el que entra en la etapa 2: $\neg S=\varnothing$, porque un subobjeto cerrado disjunto de $S$ que tuviera un elemento en la etapa 0 lo tendría también en la 2. Luego $S\vee\neg S=S$, que no tiene nada en las etapas 0 y 1. $\blacksquare$

∎

¿Qué se aprende? Que en un topos se puede razonar con objetos, subobjetos y flechas como en conjuntos, **con la condición** de que las pruebas sean intuicionistas: lo que se demuestra intuicionistamente, sin elección (y sin suponer los números naturales, salvo que el topos los tenga), vale en todos los topos a la vez, y lo que usa el tercero excluido puede fallar en algunos (con referencia: Mac Lane y Moerdijk, [topos](https://en.wikipedia.org/wiki/Topos)). Hay más: el **axioma de elección** implica el tercero excluido en cualquier topos (**teorema de Diaconescu**, con [referencia](https://ncatlab.org/nlab/show/Diaconescu-Goodman-Myhill+theorem)), así que en estos tres tampoco vale la elección. Y $\mathbf{Sh}(X)$ es booleano exactamente cuando todo abierto es también cerrado: la necesidad se ve arriba (un abierto cuyo complemento no es abierto da $U\vee\neg U\ne X$), y la suficiencia se cita.

> **En la práctica.** El asistente de demostración Lean tiene en mathlib las dos piezas del capítulo: las cartesianas cerradas son categorías con `CartesianMonoidalCategory` y `MonoidalClosed` (la antigua clase `CartesianClosed` está marcada como obsoleta), y el clasificador está en `CategoryTheory.Subobject.Classifier`. En Haskell, `curry` y `uncurry` son la biyección [(9.2)](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html#eq:cat09-curry) y vienen en la biblioteca estándar. Lean permite además razonar de forma clásica: el tercero excluido entra como consecuencia de un axioma de elección, igual que en el teorema de Diaconescu.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Con $A=\{1,2,3\}$ y $B=\{x,y\}$: ¿cuántos elementos tienen $B^A$, $A^B$, $(B^A)^B$ y $B^{A\times B}$?

**Pista.** Usa $\lvert Y^X\rvert=\lvert Y\rvert^{\lvert X\rvert}$ y la ley $(C^B)^A\cong C^{A\times B}$.

**Solución.** $\lvert B^A\rvert=2^3=8$, $\lvert A^B\rvert=3^2=9$, $\lvert(B^A)^B\rvert=8^2=64$ y $\lvert B^{A\times B}\rvert=2^6=64$: coinciden, como debe.

**Ejercicio 9.2** ★☆☆. En $\operatorname{Div}(12)$ calcula $6\to4$, $\neg6$ y di cuáles $a$ cumplen $a\vee\neg a=12$.

**Pista.** $6\to4$ es el mayor $x$ con $\operatorname{mcd}(x,6)\mid4$. Recuerda que $\neg a=a\to1$.

**Solución.** $6\to4$: los $x$ con $\operatorname{mcd}(x,6)\in\{1,2\}$ son $1,2,4$, así que vale $4$. $\neg6=1$. $a\vee\neg a$ es $12,6,12,12,6,12$ para $a=1,2,3,4,6,12$: cumplen $1,3,4,12$.

**Ejercicio 9.3** ★★☆. Demuestra que en una CCC $A^1\cong A$ y $1^A\cong1$.

**Pista.** Calcula $\operatorname{Hom}(X,A^1)$ y $\operatorname{Hom}(X,1^A)$ y usa Yoneda.

**Solución.** $\operatorname{Hom}(X,A^1)\cong\operatorname{Hom}(X\times1,A)\cong\operatorname{Hom}(X,A)$, natural en $X$, así que $A^1\cong A$. $\operatorname{Hom}(X,1^A)\cong\operatorname{Hom}(X\times A,1)$, que tiene un solo elemento para todo $X$: $1^A$ es terminal.

**Ejercicio 9.4** ★★☆. Escribe el término $\lambda p.\,\langle\pi_2p,\pi_1p\rangle$ como flecha de una CCC, y explica por qué la flecha correspondiente $A\times B\to B\times A$ es un isomorfismo.

**Pista.** Interpreta primero el cuerpo en el contexto $p:A\times B$.

**Solución.** El cuerpo es $\sigma=\langle\pi_2,\pi_1\rangle$, y el término cerrado es su currificación $\lambda(\sigma\circ\pi_2):1\to(B\times A)^{A\times B}$. $\sigma$ tiene inversa $\sigma'=\langle\pi_2,\pi_1\rangle:B\times A\to A\times B$, porque $\pi_1\circ\sigma'\circ\sigma=\pi_2\circ\sigma=\pi_1$ y $\pi_2\circ\sigma'\circ\sigma=\pi_2$. Luego $\sigma'\circ\sigma=\operatorname{id}$, y lo mismo al revés.

**Ejercicio 9.5** ★★☆. En el espacio de Sierpiński (abiertos $\varnothing,\{1\},\{1,2\}$) calcula $\neg\{1\}$ y $\neg\neg\{1\}$, y demuestra que $\neg\neg(p\vee\neg p)$ vale en toda álgebra de Heyting.

**Pista.** Para la segunda, usa De Morgan para calcular $\neg(p\vee\neg p)$.

**Solución.** $\neg\{1\}=\varnothing$ (el complemento $\{2\}$ no contiene abiertos no vacíos) y $\neg\neg\{1\}=\{1,2\}$. Por De Morgan, $\neg(p\vee\neg p)=\neg p\wedge\neg\neg p=0$, así que $\neg\neg(p\vee\neg p)=\neg0=1$. Intuicionistamente no puede **negarse** el tercero excluido; solo no se puede afirmar.

**Ejercicio 9.6** ★★☆. ¿Cuántos morfismos hay del grafo de una arista $u\to v$ a $\Omega$? ¿Y del grafo $Q$?

**Pista.** Cada morfismo a $\Omega$ es un subgrafo.

**Solución.** Del grafo de una arista, tantos como sus subgrafos: $\varnothing$, $\{u\}$, $\{v\}$, $\{u,v\}$, todo: 5. En $Q$ cuenta los subgrafos: para cada conjunto $W$ de vértices, $2^{k}$ donde $k$ es el número de aristas con ambos extremos en $W$. $W=\varnothing$ y los tres de un vértice dan $1$ cada uno (4); $\{1,2\},\{2,3\},\{1,3\}$ dan $2$ cada uno (6); $\{1,2,3\}$ da $2^3=8$. Total $18$.

**Ejercicio 9.7** ★★★. Demuestra que si $\mathcal C$ es una CCC con inicial $0$, toda flecha $A\to0$ es un isomorfismo.

**Pista.** Usa $A\times0\cong0$ y la flecha $\langle\operatorname{id},f\rangle:A\to A\times0$.

**Solución.** Sea $f:A\to0$. Se sabe $A\times0\cong0\times A\cong0$, así que $A\times0$ es inicial. La flecha $\langle\operatorname{id}_A,f\rangle:A\to A\times0$ seguida de $\pi_1$ es $\operatorname{id}_A$. Y $\langle\operatorname{id},f\rangle\circ\pi_1:A\times0\to A\times0$ es la identidad, porque de un inicial sale una sola flecha. Luego $A\cong A\times0\cong0$, y $f$, la única flecha de ese inicial a $0$, es un isomorfismo.

**Ejercicio 9.8** ★★★. En conjuntos en etapas $X_0\to X_1$, con $X_0=\{a,a'\}$, $X_1=\{b\}$, describe $\Omega$ y calcula el número de subobjetos de $X$.

**Pista.** Un subobjeto es un par cerrado: si $a\in S_0$ entonces $b\in S_1$.

**Solución.** $\Omega_0=\{\text{desde }0,\text{desde }1,\text{nunca}\}$ y $\Omega_1=\{\text{desde }1,\text{nunca}\}$. Los subobjetos: si $b\notin S_1$, $S_0=\varnothing$ (1); si $b\in S_1$, $S_0$ es cualquier subconjunto de $\{a,a'\}$ (4). En total 5, que es el número de morfismos $X\to\Omega$.

## Con la IA

### Prompt para la IA: Pregúntame si es cartesiana cerrada

```
Dame una categoría (un orden finito, una categoría pequeña o una de estructuras) y pregúntame si es cartesiana cerrada. Yo responderé con el exponencial o con un argumento de que no puede existir. Corrige mi respuesta sin darme la solución y sube la dificultad cuando acierte.
```

### Prompt para la IA: Traduce mi prueba a términos lambda

```
Te voy a escribir una demostración en deducción natural intuicionista. Tradúcela a un término del cálculo lambda tipado, di qué flecha de una CCC representa y señala si en algún paso usé el tercero excluido.
```

## La idea clave

Cuando entre dos objetos hay un tercer objeto que representa las flechas de uno al otro, la categoría tiene variables, abstracción y aplicación: es un lenguaje. Delgada y con coproductos finitos, es la lógica intuicionista; con un objeto de valores de verdad, es un topos, un universo de conjuntos con su propia lógica. **Si las funciones entre objetos son a su vez objetos, la categoría ya habla el idioma del cálculo lambda.**

## Pruébate

### Pruébate

- **¿Qué dice la propiedad universal de $B^A$?**
  Respuesta: Que cada $g:C\times A\to B$ es $\operatorname{ev}\circ(\lambda g\times\operatorname{id})$ para una sola $\lambda g:C\to B^A$.
- **¿Por qué $\mathbf{Grp}$ no es cartesiana cerrada?**
  Respuesta: Porque tiene objeto cero, y en una CCC con inicial $0\times A\cong0$, lo que haría triviales todos los grupos.
- **¿A qué flecha corresponde una aplicación $s\,t$?**
  Respuesta: A $\operatorname{ev}\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle$.
- **En el espacio de tres puntos, ¿cuánto es $\neg\neg\{1,2\}$?**
  Respuesta: $X$, que no es $\{1,2\}$.
- **¿Cuántas flechas tiene el $\Omega$ de los grafos?**
  Respuesta: Cinco, sobre dos vértices.
- **¿Es booleano el topos de conjuntos en tres etapas?**
  Respuesta: No: con $p$ cierta desde la 2, $p\vee\neg p$ no vale antes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un álgebra de Heyting **completa** o marco (*frame*), y cómo se habla de espacios sin puntos?
   Pista: busca «pointless topology locale».
2. ¿Qué hace que la teoría de modelos de Kripke sea un caso de prehaces sobre un orden?
   Pista: busca «Kripke semantics intuitionistic logic presheaf».
3. ¿Qué es el método de forzado de Cohen visto con haces, y qué prueba sobre la hipótesis del continuo?
   Pista: busca «forcing sheaf topos Lawvere Tierney».
4. ¿Qué es el topos efectivo, donde toda función total $\mathbb N\to\mathbb N$ es computable?
   Pista: busca «effective topos».
5. ¿Qué es una topología de Grothendieck y en qué se parece a un cubrimiento de abiertos?
   Pista: busca «Grothendieck topology sieve».

## Para saber más

### Para saber más

- [Cartesian closed category](https://en.wikipedia.org/wiki/Cartesian_closed_category) · definición, ejemplos y relación con el cálculo lambda, en inglés
- [Heyting algebra](https://en.wikipedia.org/wiki/Heyting_algebra) · las álgebras de la lógica intuicionista, en inglés
- [Intuitionistic Logic, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/logic-intuitionistic/) · la lógica y sus semánticas, en inglés
- [Topos en el nLab](https://ncatlab.org/nlab/show/topos) · el concepto y sus variantes, en inglés
- [Subobject classifier en el nLab](https://ncatlab.org/nlab/show/subobject+classifier) · el clasificador con ejemplos de prehaces, en inglés
- [An informal introduction to topos theory, de John Baez](https://math.ucr.edu/home/baez/topos.html) · una vista panorámica y corta, en inglés
- [Categorical abstract machine](https://en.wikipedia.org/wiki/Categorical_abstract_machine) · la máquina que dio nombre a Caml, en inglés
- [Cartesian closed categories en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Monoidal/Closed/Cartesian.html) · cómo están definidas en Lean, en inglés
- [Subobject classifier en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Subobject/Classifier/Defs.html) · la definición formal, en inglés
