---
titulo: "Adjunciones"
curso: "Teoría de categorías"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Adjunciones

*Convertir una función entre letras en un homomorfismo del grupo libre, pasar de una función de dos argumentos a una función que devuelve funciones, comparar la imagen de un subconjunto con la preimagen de otro: son la misma operación. Dos funtores en sentidos contrarios se corresponden flecha a flecha. Este capítulo define esa correspondencia de tres maneras, demuestra que son equivalentes y saca de ella qué funtores conservan límites.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) aparecieron funtores que van en sentidos contrarios: el que fabrica el grupo libre y el **olvidadizo** (*forgetful*), que olvida la estructura de grupo. No son inversos (olvidar un grupo libre no devuelve las letras), pero están atados: decir un homomorfismo que sale del grupo libre es lo mismo que decir una función que sale de las letras. Esa atadura se llama **adjunción** (*adjunction*) y la definió Daniel Kan en 1958. En todo el capítulo las categorías son localmente pequeñas ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) y se usan las transformaciones naturales del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html) y los elementos universales del [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html).

## Libre y olvidadizo: la flecha universal hacia el olvidadizo

> **Imagínalo así.** Una casa de cambio de enchufes vende un adaptador para cada maleta. La maleta trae sus aparatos, sueltos; el hotel tiene tomacorrientes con su norma. El adaptador libre es el que no impone nada propio: cualquier manera de enchufar los aparatos sueltos en el hotel se hace pasando por él, y de una sola manera.

El [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) demostró que, para todo grupo $G$ y toda función $f:X\to UG$, hay un único homomorfismo $\hat f:F(X)\to G$ con $U\hat f\circ\eta_X=f$, donde $\eta_X$ mete cada letra en el grupo libre. Esa frase no habla de palabras ni de grupos. Habla de una flecha desde un objeto hacia un funtor.

**Definición 8.1** (flecha universal). Sean $G:\mathcal D\to\mathcal C$ un funtor y $A$ un objeto de $\mathcal C$. Una **flecha universal** (*universal arrow*) de $A$ a $G$ es un par $(FA,\eta_A)$ con $FA$ en $\mathcal D$ y $\eta_A:A\to G(FA)$ tal que, para todo objeto $B$ de $\mathcal D$ y toda $f:A\to GB$, existe **una única** flecha $g:FA\to B$ con $Gg\circ\eta_A=f$.

Aquí $FA$ es solo el nombre de un objeto; que $F$ sea un funtor se demostrará. La definición dice dos cosas que ya conoces: que $(FA,\eta_A)$ es un objeto inicial de la categoría coma $(A\downarrow G)$ ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)), y que es un elemento universal del funtor $\operatorname{Hom}(A,G-)$, de $\mathcal D$ a $\mathbf{Set}$ ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html)). Por eso es única salvo un único isomorfismo.

*Diagrama: **La flecha universal hacia el olvidadizo.** Arriba, en $\mathbf{Set}$: la unidad $\eta_X$ mete las letras en el grupo libre, $f$ las manda a los elementos de $G$ y $U\hat f$ cierra el triángulo. Abajo, en $\mathbf{Grp}$: el homomorfismo $\hat f$ existe y es único.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-1))

**Ejemplo 8.2** (otros libres)

| Se olvida | Libre sobre $A$ | $\eta_A(a)$ |
|---|---|---|
| grupo | grupo libre | la palabra $a$ |
| monoide | listas | $[a]$ |
| espacio vectorial | base $A$ | $\delta_a$ |
| topología | discreta | $a$ |

**Observación 8.3** (La galería). **Los grupos pequeños** $\mathbb Z/2,\mathbb Z/3,\mathbb Z/4,\mathbb Z/6,V_4,S_3$ entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html). Con dos letras, $\operatorname{Hom}(F\{a,b\},S_3)$ tiene $\lvert S_3\rvert^2=36$ elementos: basta elegir, sin restricciones, adónde va cada letra.

> **Laboratorio interactivo: Libre y olvidadizo lado a lado: elige un conjunto y un grupo y mira la biyección entre funciones y homomorfismos**
>
> Elige las letras y el grupo, define $f$ letra por letra y escribe una palabra: la lectura calcula $\hat f$ de la palabra y recupera $f$ leyendo $\hat f$ en las letras. Arranca con $\{a,b\}$ y $S_3$, con 36 homomorfismos. Marca «imponer $a^2=1$» y mira qué funciones dejan de extenderse: eso es lo que significa que el grupo de la izquierda ya no sea libre.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-1

## La definición: Hom(F A, B) ≅ Hom(A, G B) natural en A y B

La flecha universal dice que $g\mapsto Gg\circ\eta_A$ es una biyección de $\operatorname{Hom}_{\mathcal D}(FA,B)$ sobre $\operatorname{Hom}_{\mathcal C}(A,GB)$. Si hay una para cada $A$, y todas encajan entre sí, se tiene la definición más usada.

**Definición 8.4** (adjunción). Una **adjunción** $F\dashv G$ son dos funtores $F:\mathcal C\to\mathcal D$ y $G:\mathcal D\to\mathcal C$ y, para cada $A$ de $\mathcal C$ y $B$ de $\mathcal D$, una biyección

$$
\begin{gathered}\varphi_{A,B}:\operatorname{Hom}_{\mathcal D}(FA,B)\\ \cong\operatorname{Hom}_{\mathcal C}(A,GB),\end{gathered}\tag{8.1}
$$

**natural en $A$ y en $B$**: para $a:A'\to A$, $b:B\to B'$ y $g:FA\to B$,

$$
\begin{aligned}&\varphi_{A',B'}(b\circ g\circ Fa)\\&\quad=Gb\circ\varphi_{A,B}(g)\circ a.\end{aligned}\tag{8.2}
$$

$F$ es el **adjunto izquierdo** (*left adjoint*) de $G$, y $G$ el **adjunto derecho** (*right adjoint*) de $F$. Las flechas $g$ y $\varphi(g)$ son **traspuestas** (*transposes*) una de otra; la inversa de $\varphi$ se escribe $\psi$.

El nombre viene de los operadores adjuntos, $\langle Tx,y\rangle=\langle x,T^*y\rangle$: aquí $\operatorname{Hom}$ hace de producto interno. Para no perderse con los lados: el **izquierdo** es el que aparece a la izquierda dentro del $\operatorname{Hom}$, $\operatorname{Hom}(FA,B)$, y lo que sale de $FA$ es fácil de describir. El derecho aparece en el segundo lugar, $\operatorname{Hom}(A,GB)$, y lo que llega a $GB$ es fácil de describir.

*Diagrama: **Qué quiere decir «natural».** La biyección $\varphi$ une las flechas de $\mathcal D$ con las de $\mathcal C$. Cambiar de objetos con $a:A'\to A$ y $b:B\to B'$ antes de trasponer o después de hacerlo da el mismo resultado: eso es la ecuación [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural).* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-2))

Las dos categorías pueden ser muy distintas. En el ejemplo del grupo libre, $\mathcal C=\mathbf{Set}$ y $\mathcal D=\mathbf{Grp}$; en el de currificar, más abajo, son la misma.

## Unidad, counidad y las identidades triangulares, y la equivalencia de las tres definiciones

Hay dos flechas que la biyección da gratis. Si en [(8.1)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-phi) se toma $B=FA$, la identidad de $FA$ tiene una traspuesta $\eta_A=\varphi(\operatorname{id}_{FA}):A\to GFA$, la **unidad** (*unit*). Si se toma $A=GB$, la identidad de $GB$ tiene una traspuesta $\varepsilon_B=\psi(\operatorname{id}_{GB}):FGB\to B$, la **counidad** (*counit*).

**Definición 8.5** (unidad, counidad e identidades triangulares). Dados $F:\mathcal C\to\mathcal D$ y $G:\mathcal D\to\mathcal C$, un par de transformaciones naturales $\eta:\operatorname{id}_{\mathcal C}\Rightarrow GF$ y $\varepsilon:FG\Rightarrow\operatorname{id}_{\mathcal D}$ cumple las **identidades triangulares** (*triangle identities*) si para todos $A$ y $B$

$$
\begin{gathered}\varepsilon_{FA}\circ F\eta_A=\operatorname{id}_{FA},\\ G\varepsilon_B\circ\eta_{GB}=\operatorname{id}_{GB}.\end{gathered}\tag{8.3}
$$

*Diagrama: **Los dos triángulos.** Primero, en $\mathcal D$: ir de $FA$ a $FGFA$ y volver deja todo como estaba. Segundo, en $\mathcal C$: lo mismo con $GB$. La unidad mete un envoltorio y la counidad lo quita.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-4))

Tenemos tres formas de describir la misma cosa. El teorema dice que no solo son equivalentes como afirmaciones de existencia: los datos de una determinan los de las otras.

**Teorema 8.6** (las tres definiciones de adjunción). Sea $G:\mathcal D\to\mathcal C$ un funtor. Se corresponden biyectivamente:

1. un funtor $F:\mathcal C\to\mathcal D$ con biyecciones $\varphi$ naturales en $A$ y $B$;
2. para cada objeto $A$ de $\mathcal C$, una flecha universal $(FA,\eta_A)$ de $A$ a $G$;
3. un funtor $F$ con $\eta:\operatorname{id}_{\mathcal C}\Rightarrow GF$ y $\varepsilon:FG\Rightarrow\operatorname{id}_{\mathcal D}$ naturales que cumplen las identidades triangulares.

(En 2, los objetos y las flechas $\eta_A$ son el dato; $F$ en flechas se deduce.)

*Diagrama: **El plan de la demostración.** De la biyección salen las flechas universales evaluando en la identidad; de las universales salen el funtor $F$ y la counidad; de la unidad y la counidad vuelve a salir la biyección.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-3))

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-equivalencia).** **(1) ⇒ (2).** Sea $\eta_A=\varphi(\operatorname{id}_{FA})$. Para $g:FA\to B$, la naturalidad [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) con $a=\operatorname{id}_A$ y $b=g$ da

$$
\begin{aligned}\varphi(g)&=\varphi(g\circ\operatorname{id}_{FA})\\&=Gg\circ\varphi(\operatorname{id}_{FA})\\&=Gg\circ\eta_A.\end{aligned}\tag{8.4}
$$

Como $\varphi$ es biyección, para cada $f:A\to GB$ hay exactamente un $g$ con $Gg\circ\eta_A=f$: $(FA,\eta_A)$ es universal. Además $\eta$ es natural: para $a:A'\to A$, por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave), $GFa\circ\eta_{A'}=\varphi(Fa)$, y por [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) con $g=\operatorname{id}_{FA}$, $\varphi(Fa)=\eta_A\circ a$.

**(2) ⇒ (3).** *El funtor.* Para $a:A'\to A$ se define $Fa:FA'\to FA$ como la única flecha con

$$
GFa\circ\eta_{A'}=\eta_A\circ a.\tag{8.5}
$$

La identidad de $FA$ cumple [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) para $a=\operatorname{id}_A$, así que $F\operatorname{id}_A=\operatorname{id}_{FA}$. Y si $a':A''\to A'$, entonces

$$
\begin{aligned}&G(Fa\circ Fa')\circ\eta_{A''}\\&\quad=GFa\circ GFa'\circ\eta_{A''}\\&\quad=GFa\circ\eta_{A'}\circ a'\\&\quad=\eta_A\circ a\circ a';\end{aligned}
$$

por unicidad, $F(a\circ a')=Fa\circ Fa'$. La ecuación [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) dice que $\eta$ es natural, y es la única forma de definir $F$ que lo consigue.

*La counidad.* $\varepsilon_B:FGB\to B$ es la única flecha con $G\varepsilon_B\circ\eta_{GB}=\operatorname{id}_{GB}$. Con esto ya vale el segundo triángulo.

*$\varepsilon$ es natural.* Sea $b:B\to B'$. Las flechas $b\circ\varepsilon_B$ y $\varepsilon_{B'}\circ FGb$ van de $FGB$ a $B'$. Basta ver que $G(-)\circ\eta_{GB}$ les da lo mismo. La primera da $Gb\circ G\varepsilon_B\circ\eta_{GB}=Gb$. La segunda, usando [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) con $a=Gb$, da

$$
\begin{aligned}&G\varepsilon_{B'}\circ GFGb\circ\eta_{GB}\\&\quad=G\varepsilon_{B'}\circ\eta_{GB'}\circ Gb=Gb.\end{aligned}
$$

Por la universalidad, son iguales.

*Primer triángulo.* Se tiene

$$
\begin{aligned}&G(\varepsilon_{FA}\circ F\eta_A)\circ\eta_A\\&\quad=G\varepsilon_{FA}\circ GF\eta_A\circ\eta_A\\&\quad=G\varepsilon_{FA}\circ\eta_{GFA}\circ\eta_A=\eta_A,\end{aligned}
$$

por la naturalidad de $\eta$ en la flecha $\eta_A$ y luego el segundo triángulo con $B=FA$. Como también $G(\operatorname{id}_{FA})\circ\eta_A=\eta_A$, la unicidad da $\varepsilon_{FA}\circ F\eta_A=\operatorname{id}_{FA}$.

**(3) ⇒ (1).** Se definen $\varphi(g)=Gg\circ\eta_A$ y $\psi(f)=\varepsilon_B\circ Ff$. Son inversas:

$$
\begin{aligned}\psi(\varphi g)&=\varepsilon_B\circ FGg\circ F\eta_A\\&=g\circ\varepsilon_{FA}\circ F\eta_A\\&=g,\end{aligned}\tag{8.6}
$$

$$
\begin{aligned}\varphi(\psi f)&=G\varepsilon_B\circ GFf\circ\eta_A\\&=G\varepsilon_B\circ\eta_{GB}\circ f\\&=f.\end{aligned}\tag{8.7}
$$

En [(8.6)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-ida) se usó la naturalidad de $\varepsilon$ y el primer triángulo; en [(8.7)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-vuelta), la naturalidad de $\eta$ y el segundo. La naturalidad de $\varphi$: $\varphi(b\circ g\circ Fa)=Gb\circ Gg\circ GFa\circ\eta_{A'}=Gb\circ Gg\circ\eta_A\circ a=Gb\circ\varphi(g)\circ a$.

**Las vueltas devuelven los mismos datos.** De (1), el $F$ original cumple [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha) (ya visto), así que es el que construye (2); la $\varepsilon_B$ de (2) es $\psi(\operatorname{id}_{GB})$ por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave); y la $\varphi$ que sale de (3) es la original, otra vez por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave). De (3) a (1) y de vuelta: $\varphi(\operatorname{id}_{FA})=\eta_A$ y $\psi(\operatorname{id}_{GB})=\varepsilon_B\circ F\operatorname{id}=\varepsilon_B$. $\blacksquare$

∎

Todo tiene un dual ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)): $F\dashv G$ equivale a $G^{op}\dashv F^{op}$. Por tanto, también se describe una adjunción dando $F$ y, para cada $B$, una flecha universal **desde** $F$, que es $\varepsilon_B$.

**Observación 8.7** (equivalencia adjunta). Una **equivalencia adjunta** (*adjoint equivalence*) es una adjunción cuya unidad y cuya counidad son isomorfismos. Toda equivalencia $F$, con casi inverso $G$ ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)), se puede mejorar a una: se conserva uno de los dos isomorfismos y se cambia el otro hasta que valgan las identidades triangulares ([nLab](https://ncatlab.org/nlab/show/adjoint+equivalence)).

**Teorema 8.8** (el adjunto es único salvo un único isomorfismo). Si $(F,\eta)$ y $(F',\eta')$ son adjuntos izquierdos de $G$, hay un único isomorfismo natural $\theta:F\Rightarrow F'$ con $G\theta_A\circ\eta_A=\eta'_A$. Lo mismo vale para adjuntos derechos.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-unico).** $(FA,\eta_A)$ y $(F'A,\eta'_A)$ son universales de $A$ a $G$, así que hay un único isomorfismo $\theta_A:FA\to F'A$ con $G\theta_A\circ\eta_A=\eta'_A$ ([cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), unicidad del representante). Para la naturalidad en $a:A'\to A$, se aplica $G(-)\circ\eta_{A'}$ a las dos flechas $FA'\to F'A$: $G(\theta_A\circ Fa)\circ\eta_{A'}=G\theta_A\circ\eta_A\circ a=\eta'_A\circ a$ y $G(F'a\circ\theta_{A'})\circ\eta_{A'}=GF'a\circ\eta'_{A'}=\eta'_A\circ a$. Son iguales, luego $\theta_A\circ Fa=F'a\circ\theta_{A'}$. El caso derecho es el dual. $\blacksquare$

∎

**Observación 8.9** (La galería). **$\operatorname{Div}(12)$** (entró en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores de 12 con $a\to b$ si $a\mid b$. El producto es el mcd y el coproducto el mcm ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)). El laboratorio que sigue usa en él la pareja formada por $\operatorname{mcd}(-,4)$ y su adjunto derecho.

> **Laboratorio interactivo: Las identidades triangulares: sigue el camino F → FGF → F en un ejemplo y mira cómo se anula**
>
> Elige la adjunción, la identidad y un elemento, y avanza paso a paso. Con las listas, $F\eta$ encierra cada letra en su propia lista y $\varepsilon$ concatena. Cambia a «una unidad equivocada» y busca un elemento donde el camino largo no vuelva al punto de partida: una unidad natural no basta. En la segunda identidad de las listas, el monoide $M$ es $\mathbb Z/4$ con la suma.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-2

## Ejemplos: el producto y la exponencial, la abelianización, Stone-Čech, la imagen y la preimagen

### Currificar

**Observación 8.10** (La galería). **Los conjuntos pequeños** $A=\{1,2,3\}$ y $B=\{x,y\}$ entraron en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html). Con ellos $\lvert B^A\rvert=8$ y $\lvert A^B\rvert=9$.

Una función de dos variables es lo mismo que una función de una variable que devuelve funciones. **Currificar** (*currying*) es esa conversión, por Haskell Curry, aunque Schönfinkel la usó antes.

**Teorema 8.11** (el producto y la exponencial en Set). Sea $B$ un conjunto. El funtor $-\times B:\mathbf{Set}\to\mathbf{Set}$ es adjunto izquierdo de $(-)^B$:

$$
\begin{gathered}\operatorname{Hom}(A\times B,C)\\\cong\operatorname{Hom}(A,C^B),\\\varphi(g)(a)(b)=g(a,b).\end{gathered}\tag{8.8}
$$

La unidad es $\eta_A(a)=(b\mapsto(a,b))$ y la counidad es la **evaluación** (*evaluation*) $\operatorname{ev}(h,b)=h(b)$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-curry).** $\psi(f)(a,b)=f(a)(b)$ deshace $\varphi$ y $\varphi$ deshace $\psi$, porque dos funciones son iguales si coinciden en todo argumento. Naturalidad: para $a:A'\to A$ y $c:C\to C'$, los dos lados de [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural) mandan $x\in A'$ a la función $b\mapsto c(g(a(x),b))$. Las fórmulas de $\eta$ y $\varepsilon$ son $\varphi(\operatorname{id}_{A\times B})$ y $\psi(\operatorname{id}_{C^B})$. $\blacksquare$

∎

Con $\lvert A\rvert=2$, $\lvert B\rvert=3$ y $\lvert C\rvert=2$, los dos lados tienen $64$ funciones: $2^{2\cdot3}=64=(2^3)^2$. Los exponenciales en otras categorías son el [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html).

*Diagrama: **Unidad y counidad de currificar.** La unidad convierte $a$ en la función que espera un $b$ y devuelve el par; la evaluación aplica una función a un argumento. Seguidas, sobre un par, devuelven el par: el primer triángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-5))

> **Laboratorio interactivo: Currificar: arrastra una función de dos variables y mira su versión de una variable que devuelve funciones**
>
> Arrastra la ficha $B$ de la izquierda de la flecha a la derecha (o usa el botón). La tabla de dos entradas se parte en una función $B\to C$ por cada $a$. Cambia casillas en cualquiera de las dos vistas. La lectura cuenta las funciones de cada lado: en el caso inicial, $64$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-3

### Práctica (en la terminal): `curry` y `uncurry`, inversas comprobadas

En la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado:

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `curry.py`, junto a `catfin.py`, y ejecútalo con `python curry.py`.

```
"""Currificar como adjunción y una conexión de Galois. Uso: python curry.py (junto a catfin.py)."""
import random
from itertools import product
from math import gcd

from catfin import divisores

azar = random.Random(2026)

def curry(g):
    return lambda a: lambda b: g(a, b)

def uncurry(h):
    return lambda a, b: h(a)(b)

# 1. Ida y vuelta sobre funciones de enteros
funciones = [lambda a, b: a + b, lambda a, b: a * b - 7, lambda a, b: a ** 2 % (abs(b) + 1)]
pares = [(azar.randrange(-50, 50), azar.randrange(-50, 50)) for _ in range(1000)]
print("uncurry(curry(g)) = g:", all(uncurry(curry(g))(a, b) == g(a, b) for g in funciones for a, b in pares))
h = lambda a: lambda b: 10 * a + b
print("curry(uncurry(h)) = h:", all(curry(uncurry(h))(a)(b) == h(a)(b) for a, b in pares))

# 2. La biyección completa sobre conjuntos finitos: una función es un diccionario
A, B, C = [1, 2], ["x", "y", "z"], [0, 1]

def todas(dom, cod):
    return [dict(zip(dom, v)) for v in product(cod, repeat=len(dom))]

izq = todas(list(product(A, B)), C)                      # A x B -> C
exponencial = [tuple(f.items()) for f in todas(B, C)]    # C^B, cada función congelada
der = todas(A, exponencial)                              # A -> C^B

def phi(g):
    return {a: tuple((b, g[a, b]) for b in B) for a in A}

imagenes = {tuple(sorted(phi(g).items())) for g in izq}
print(f"|Hom(A x B, C)| = {len(izq)}, |Hom(A, C^B)| = {len(der)}, imágenes distintas de phi: {len(imagenes)}")

# 3. Naturalidad en A: trasponer y precomponer dan lo mismo
a_ = {"p": 2, "q": 1, "r": 2}                            # a: A' -> A

def natural_en(g):
    pre = {(x, b): g[a_[x], b] for x in a_ for b in B}   # g ∘ (a x id)
    return {x: tuple((b, pre[x, b]) for b in B) for x in a_} == {x: phi(g)[a_[x]] for x in a_}

natural = all(natural_en(g) for g in izq)
print("naturalidad de phi en A:", natural)

# 4. Unidad, counidad y las identidades triangulares
def eta(a):
    return lambda b: (a, b)

def ev(par):
    f, b = par
    return f(b)

print("primer triángulo:", all(ev((eta(a), b)) == (a, b) for a in A for b in B))
segundo = all(ev(eta(dict(f).get)(b)) == dict(f)[b] for f in exponencial for b in B)
print("segundo triángulo:", segundo)

# 5. La conexión de Galois mcd(-, 4) en Div(12), con las categorías del capítulo 1
D = divisores(12)
f = {a: gcd(a, 4) for a in D.objetos}
g = {c: max(a for a in D.objetos if D.hom(f[a], c)) for c in D.objetos}
print("adjunción:", all(bool(D.hom(f[a], c)) == bool(D.hom(a, g[c])) for a in D.objetos for c in D.objetos))
cerrados = [a for a in D.objetos if g[f[a]] == a]
abiertos = [c for c in D.objetos if f[g[c]] == c]
print("cerrados:", cerrados, " abiertos:", abiertos)
print("f(cerrados):", [f[a] for a in cerrados])
```

2. La salida, en esta máquina:

```
uncurry(curry(g)) = g: True
curry(uncurry(h)) = h: True
|Hom(A x B, C)| = 64, |Hom(A, C^B)| = 64, imágenes distintas de phi: 64
naturalidad de phi en A: True
primer triángulo: True
segundo triángulo: True
adjunción: True
cerrados: [3, 6, 12]  abiertos: [1, 2, 4]
f(cerrados): [1, 2, 4]
```

3. Cambia `C` por `[0, 1, 2]` y predice antes de ejecutar cuántas funciones hay a cada lado.

**Qué observar:** `curry` y `uncurry` son la biyección $\varphi$ y su inversa $\psi$ de la adjunción entre $-\times B$ y las funciones desde $B$. En el caso finito se ve completa: 64 funciones a cada lado y 64 imágenes distintas. La última parte es una adjunción entre órdenes, la de la sección que sigue.

### La abelianización

Sea $i:\mathbf{Ab}\to\mathbf{Grp}$ la inclusión y $G^{ab}=G/[G,G]$ la **abelianización** (*abelianization*), con su proyección $\eta_G$ ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)).

**Proposición 8.12** (abelianizar es adjunto izquierdo de incluir). $(-)^{ab}\dashv i$, con unidad $\eta_G:G\to G^{ab}$.

**Demostración · [Proposición 8.12](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-ab).** Por el [Teorema 8.6](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-equivalencia) basta ver que $\eta_G$ es universal. Sea $A$ abeliano y $f:G\to A$. Como $f(xyx^{-1}y^{-1})=e$, $f$ se anula en $[G,G]$ y factoriza como $f=\bar f\circ\eta_G$; $\bar f$ es única porque $\eta_G$ es sobreyectiva. $\blacksquare$

∎

La counidad $\varepsilon_A:A^{ab}\to A$ es un isomorfismo, porque $[A,A]$ es trivial. Aquí, además, el adjunto derecho es la inclusión de una subcategoría plena. Una subcategoría plena cuya inclusión tiene adjunto izquierdo se llama **reflexiva** (*reflective*): cada objeto de la categoría grande tiene en ella una mejor aproximación. Con la galería: como $S_3^{ab}\cong\mathbb Z/2$, hay $\operatorname{Hom}(S_3,\mathbb Z/6)\cong\operatorname{Hom}(\mathbb Z/2,\mathbb Z/6)$, de $2$ elementos.

### Stone-Čech

**Teorema 8.13** (compactificación de Stone-Čech (Stone y Čech, 1937)). La inclusión de la categoría de los espacios compactos de Hausdorff en $\mathbf{Top}$ tiene un adjunto izquierdo $\beta$: hay $\eta_X:X\to\beta X$ continua tal que toda $f:X\to K$ continua, con $K$ compacto Hausdorff, es $\bar f\circ\eta_X$ para una única $\bar f:\beta X\to K$. [Wikipedia](https://en.wikipedia.org/wiki/Stone%E2%80%93%C4%8Cech_compactification) da la construcción, que usa [Tijonov](https://aaramirez.github.io/mate-topologia/08-compacidad.html).

La existencia se enuncia con referencia; lo que sí se calcula a mano es un caso. Sea $S=\{0,1\}$ el espacio de Sierpiński del [cap. 7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html), con abiertos $\varnothing,\{1\},S$. Una $f:S\to K$ continua con $K$ de Hausdorff es constante: si $V$ es abierto y contiene a $f(0)$, entonces $f^{-1}(V)$ es un abierto que contiene a $0$, así que es $S$, y $f(1)\in V$. En un espacio de Hausdorff eso fuerza $f(1)=f(0)$. Luego $\beta S$ es un punto: la mejor aproximación compacta de Hausdorff de $S$ olvida que tenía dos puntos. En el otro extremo, $\beta\mathbb N$ es enorme, de cardinal $2^{2^{\aleph_0}}$.

### Imagen y preimagen

Sea $f:X\to Y$. Los subconjuntos, ordenados por inclusión, forman categorías $\mathcal P(X)$ y $\mathcal P(Y)$, y la preimagen $f^{-1}:\mathcal P(Y)\to\mathcal P(X)$ es monótona. Para $S\subseteq X$ y $T\subseteq Y$,

$$
\begin{gathered}f_*S\subseteq T\iff S\subseteq f^{-1}T,\\ f^{-1}T\subseteq S\iff T\subseteq\forall_fS,\end{gathered}\tag{8.9}
$$

donde $f_*S$ es la imagen y $\forall_fS=\{y\mid f^{-1}(y)\subseteq S\}$. Es decir, $f_*\dashv f^{-1}\dashv\forall_f$. La primera equivalencia es la definición de imagen. La segunda: si $f^{-1}T\subseteq S$ y $y\in T$, toda la fibra de $y$ está en $f^{-1}T$, luego en $S$; al revés, si $x\in f^{-1}T$ entonces $f(x)\in T\subseteq\forall_fS$ y por tanto $x\in S$. Lawvere vio aquí los cuantificadores: $f_*$ es «existe» y $\forall_f$ es «para todo».

*Diagrama: **Una función y sus tres funtores.** Con $S=\{1,3\}$: la imagen es $\{u,v\}$; su preimagen contiene a $S$ (la unidad) y es mayor; y el «para todo» de $S$ solo contiene a $w$, cuya fibra vacía cabe en cualquier conjunto.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-6))

### Los cuatro mundos

En cada mundo del curso vive una pareja de adjuntos, y también un producto que falla.

*Diagrama: **Las adjunciones del capítulo, mundo por mundo.** En $\mathbf{Set}$, currificar. En $\mathbf{Grp}$, libre y olvidadizo, pero el producto con un grupo no tiene adjunto derecho. En $\mathbf{Top}$, la topología discreta y la indiscreta. En $\mathbf{Tip}$, las listas y `curry`.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-7))

**Proposición 8.14** (en Grp no se puede currificar). Si $H$ es un grupo no trivial, $-\times H:\mathbf{Grp}\to\mathbf{Grp}$ no tiene adjunto derecho.

**Demostración · [Proposición 8.14](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-grp).** Un adjunto izquierdo conserva los **colímites** (*colimits*), como demuestra más abajo el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites); en particular conserva el objeto inicial. El inicial de $\mathbf{Grp}$ es el grupo trivial $1$, pero $1\times H\cong H\ne1$. $\blacksquare$

∎

En $\mathbf{Top}$, $-\times Y$ tiene adjunto derecho para algunos espacios (por ejemplo, localmente compactos de Hausdorff, con la topología compacto-abierta) y no en general: $\mathbf{Top}$ no es cartesiana cerrada. En $\mathbf{Tip}$, `curry` y `uncurry` son totales y puras, así que $(-,b)\dashv(b\to-)$.

## Conexiones de Galois: adjunciones entre órdenes, y la correspondencia de Galois (en Álgebra abstracta)

Entre órdenes, cada $\operatorname{Hom}$ tiene a lo más un elemento. La naturalidad es automática y la adjunción es una sola equivalencia.

**Definición 8.15** (conexión de Galois). Sean $P$ y $Q$ órdenes parciales ([órdenes](https://aaramirez.github.io/mate-logica-y-conjuntos/08-ordenes.html)) y $f:P\to Q$, $g:Q\to P$ monótonas. Forman una **conexión de Galois** (*Galois connection*) $f\dashv g$ si

$$
f(p)\le q\iff p\le g(q).\tag{8.10}
$$

**Teorema 8.16** (toda conexión de Galois da clausuras). Si $f\dashv g$, entonces:

1. $p\le gfp$ (unidad) y $fgq\le q$ (counidad);
2. $fgfp=fp$ y $gfgq=gq$ (identidades triangulares);
3. $c=g\circ f$ es un **operador de clausura** (*closure operator*): es monótona, $p\le cp$ y $ccp=cp$; y $f\circ g$ es un operador de interior;
4. $g$ y $f$ son inversas entre los **cerrados** $\{p\mid cp=p\}$ y los **abiertos** $\{q\mid fgq=q\}$.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-clausura)**

1. Aplica [(8.10)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-galois) a $fp\le fp$ y a $gq\le gq$. 2. De $p\le gfp$ y $f$ monótona, $fp\le fgfp$; de la counidad en $q=fp$, $fgfp\le fp$. Por antisimetría son iguales, y lo mismo con $g$. 3. Es monótona por ser composición, $p\le cp$ es la unidad, y $ccp=g(fgfp)=gfp=cp$ por 2. Los de $f\circ g$ son duales. 4. Si $cp=p$ entonces $fg(fp)=fp$, así que $fp$ es abierto y $g(fp)=p$. Si $fgq=q$ entonces $gq$ es cerrado y $f(gq)=q$. $\blacksquare$

∎

**Ejemplo 8.17** (currificar en Div(12)). Sea $f(a)=\operatorname{mcd}(a,4)$. Su adjunto derecho $g(c)$ es el mayor $a$ con $\operatorname{mcd}(a,4)\mid c$: la «exponencial» $4\Rightarrow c$. Se calcula $g(1)=3$, $g(2)=6$, $g(3)=3$, $g(4)=12$, $g(6)=6$, $g(12)=12$. Los cerrados son $\{3,6,12\}$, los abiertos $\{1,2,4\}$, y se emparejan $3\leftrightarrow1$, $6\leftrightarrow2$, $12\leftrightarrow4$. La clausura de $1$ es $3$.

*Diagrama: **La conexión en los diagramas de Hasse.** A la izquierda, en color, los cerrados; a la derecha, los abiertos. La conexión es una biyección entre ellos, aunque $f$ y $g$ no sean inversas en todo $\operatorname{Div}(12)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-8))

### Conexiones que invierten el orden

Muchas conexiones famosas invierten el orden: son adjunciones entre $P$ y $Q^{op}$. Todas nacen de una relación.

**Teorema 8.18** (una relación da una conexión). Sea $R\subseteq X\times Y$. Para $Z\subseteq X$ sea $I(Z)=\{y\mid\forall z\in Z,\ z\mathrel Ry\}$, y para $S\subseteq Y$ sea $V(S)=\{x\mid\forall s\in S,\ x\mathrel Rs\}$. Entonces

$$
\begin{gathered}S\subseteq I(Z)\\\iff Z\subseteq V(S).\end{gathered}\tag{8.11}
$$

**Demostración · [Teorema 8.18](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-relacion).** Los dos lados dicen lo mismo: «para todo $z\in Z$ y todo $s\in S$, $z\mathrel Rs$». $\blacksquare$

∎

Con $z\mathrel Rp$ = «el polinomio $p$ se anula en el punto $z$», $V(S)$ son los ceros comunes e $I(Z)$ los polinomios que se anulan en $Z$: el diccionario entre [variedades y polinomios](https://aaramirez.github.io/mate-algebra/10-polinomios-en-varias-variables.html). La **correspondencia de Galois** ([Álgebra abstracta](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html)) sale igual, con $R$ = «el automorfismo $\sigma$ deja fijo el elemento $x$»: subgrupos y cuerpos intermedios. El teorema fundamental dice que, en una extensión de Galois finita, **todos** los subgrupos y todos los cuerpos intermedios son cerrados, de modo que la conexión es una biyección. En $\mathbb Q(\sqrt2,\sqrt3)$ sobre $\mathbb Q$ son $5$ y $5$.

> **Laboratorio interactivo: Una conexión de Galois: entre subconjuntos de un plano y polinomios que se anulan, mira cómo Z se cierra en V(I(Z))**
>
> Toca puntos para formar $Z$ y elige polinomios para $S$. La lectura muestra los dos lados de la equivalencia, $I(Z)$ y la clausura $V(I(Z))$, que se marca con anillos. El universo es finito (25 puntos y 11 polinomios), así que la clausura es la de ese catálogo, no la de Zariski. Con dos puntos de la diagonal, la clausura es la diagonal entera.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-4

## Los adjuntos derechos conservan límites, con demostración

Los límites y colímites son los del [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html). Un adjunto derecho no puede romperlos.

**Teorema 8.19** (los adjuntos derechos conservan límites). Sea $F\dashv G$ y $D:\mathcal J\to\mathcal D$ un diagrama con límite $(L,\pi_j)$. Entonces $(GL,G\pi_j)$ es límite de $G\circ D$. Dualmente, **los adjuntos izquierdos conservan colímites**.

*Diagrama: **Trasponer un cono.** Un cono sobre $G\circ D$ en $\mathcal C$ se convierte, traspuesto, en un cono sobre $D$ en $\mathcal D$; el límite da una sola flecha, que se traspone de vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-9))

**Demostración · [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites).** Como $G$ es funtor, $(GL,G\pi_j)$ es un cono sobre $G\circ D$. Sea $(N,\nu_j)$ otro cono, con $\nu_j:N\to GDj$. Las traspuestas $\psi(\nu_j):FN\to Dj$ forman un cono sobre $D$: para $u:j\to k$, la naturalidad en $B$ da $Du\circ\psi(\nu_j)=\psi(GDu\circ\nu_j)=\psi(\nu_k)$. Entonces hay una única $h:FN\to L$ con $\pi_j\circ h=\psi(\nu_j)$. Sea $k=\varphi(h):N\to GL$. Por [(8.2)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-natural), $G\pi_j\circ k=\varphi(\pi_j\circ h)=\varphi(\psi\nu_j)=\nu_j$. Unicidad: si $G\pi_j\circ k'=\nu_j$, entonces $\pi_j\circ\psi(k')=\psi(G\pi_j\circ k')=\psi(\nu_j)$, así que $\psi(k')=h$ y $k'=\varphi(h)=k$. La afirmación sobre colímites es este teorema en las opuestas. $\blacksquare$

∎

La regla (en inglés se abrevia RAPL, *right adjoints preserve limits*): **derecho, límites; izquierdo, colímites**. Lo que se obtiene:

- $U:\mathbf{Grp}\to\mathbf{Set}$ es derecho: el conjunto de un producto de grupos es el producto de los conjuntos, y lo mismo con ecualizadores y **productos fibrados** (*pullbacks*). No conserva coproductos: el de $\mathbb Z/2$ y $\mathbb Z/3$ es un grupo infinito ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)).
- El libre $F$ es izquierdo: $F(X\sqcup Y)\cong F(X)*F(Y)$. No conserva productos: $F(1\times1)=\mathbb Z$, pero $F(1)\times F(1)=\mathbb Z^2$.
- $(-)^B$ es derecho: $(C\times D)^B\cong C^B\times D^B$. $-\times B$ es izquierdo: $(A\sqcup A')\times B\cong A\times B\sqcup A'\times B$, la distributividad.
- $f^{-1}$ tiene adjuntos a los dos lados: conserva uniones e intersecciones. $f_*$ conserva uniones, no intersecciones.

Un adjunto derecho conserva además los monomorfismos, porque $m$ es mono exactamente cuando el cuadrado de dos identidades y dos $m$ es un producto fibrado. La abelianización, que es izquierda, no: manda el mono $\mathbb Z/3\hookrightarrow S_3$ a la flecha trivial $\mathbb Z/3\to\mathbb Z/2$. Ojo con el sentido del contraejemplo: un adjunto izquierdo **puede** conservar algunos límites ($-\times B$ conserva los fibrados); lo que no está garantizado es que los conserve.

> **Laboratorio interactivo: Adjunto derecho conserva límites: aplica un adjunto derecho a un producto fibrado y mira que sigue siéndolo; prueba con un adjunto izquierdo y mira que falla**
>
> Parte del producto fibrado del [cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html): $f$ es la paridad y $g(a)=0$, $g(b)=g(c)=1$, con 6 pares. Elige el funtor: la lectura calcula $GP$, aparte el límite $Q$ de las imágenes, y la comparación $\kappa:GP\to Q$. Compara $(-)^2$ con el espacio vectorial libre, y luego cambia a «producto» y prueba $-\times2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-lab-5

Con el espacio libre sobre $\mathbb F_2$ (el cuerpo de dos elementos), $\lvert FP\rvert=64$ y $\lvert Q\rvert=32$: la combinación $\delta_{1b}+\delta_{1c}+\delta_{3b}+\delta_{3c}$ no es cero y tiene proyecciones cero.

## El teorema del funtor adjunto, enunciado y un uso

Si un funtor tiene adjunto izquierdo, conserva límites. ¿Vale la vuelta? Casi: falta una condición de tamaño.

**Teorema 8.20** (teorema general del funtor adjunto (Freyd)). Sean $\mathcal D$ localmente pequeña y **completa** (tiene todos los límites pequeños), $\mathcal C$ localmente pequeña y $G:\mathcal D\to\mathcal C$. Entonces $G$ tiene adjunto izquierdo si y solo si conserva los límites pequeños y cumple la **condición del conjunto solución** (*solution set condition*): para cada $A$ hay un **conjunto** de flechas $f_i:A\to GB_i$ tal que toda $f:A\to GB$ es $Gh\circ f_i$ para algún $i$ y alguna $h:B_i\to B$.

La necesidad es inmediata: el conjunto de una sola flecha, $\{\eta_A\}$, sirve, y la conservación es el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites). La suficiencia se enuncia con referencia ([nLab](https://ncatlab.org/nlab/show/adjoint+functor+theorem)): se construye $FA$ como un límite de los $B_i$. La condición no sobra. El olvidadizo de las **álgebras de Boole completas** (*complete Boolean algebras*), con los homomorfismos que conservan supremos e ínfimos arbitrarios, a $\mathbf{Set}$ conserva límites y no tiene adjunto izquierdo: no hay álgebra de Boole completa libre sobre una cantidad numerable de generadores (teorema de Gaifman y Hales; [nLab](https://ncatlab.org/nlab/show/complete+Boolean+algebra)).

En órdenes completos no hace falta la condición, y la demostración cabe en dos líneas.

**Proposición 8.21** (el caso de los órdenes). Si $P$ es un **retículo completo** (*complete lattice*) y $g:P\to Q$ conserva todos los ínfimos, entonces $g$ tiene adjunto izquierdo $f(q)=\bigwedge\{p\mid q\le gp\}$.

**Demostración · [Proposición 8.21](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-freyd-orden).** Como $g$ conserva ínfimos, $g(fq)=\bigwedge\{gp\mid q\le gp\}\ge q$. Si $fq\le p$, entonces $q\le gfq\le gp$. Si $q\le gp$, entonces $p$ está en el conjunto y $fq\le p$. $\blacksquare$

∎

**Un uso: el grupo libre sin escribir palabras.** Para $U:\mathbf{Grp}\to\mathbf{Set}$: $\mathbf{Grp}$ es completa y $U$ conserva límites. Toda $f:X\to UG$ pasa por el subgrupo generado por $f(X)$, cuyo cardinal es a lo más $\max(\aleph_0,\lvert X\rvert)$. Salvo isomorfismo hay un conjunto de grupos de ese tamaño, y de funciones desde $X$ hacia ellos: es un conjunto solución. Luego el grupo libre existe. La demostración no dice cómo es; las palabras reducidas del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) sí.

*Diagrama: **Cómo reconocer una adjunción.** Si $G$ no conserva límites, no hay nada que buscar. Si los conserva, se intenta construir la flecha universal; si no se sabe, se miran las hipótesis del teorema de Freyd. Sin conjunto solución no hay adjunto; con $\mathcal D$ no completa, el teorema no decide.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#08-diagrama-10))

> **En la práctica.** **Adjunciones en herramientas.** Haskell trae `curry` y `uncurry` en el Prelude, y el paquete [`adjunctions`](https://hackage.haskell.org/package/adjunctions/docs/Data-Functor-Adjunction.html) declara la clase `Adjunction` con `unit`, `counit`, `leftAdjunct` y `rightAdjunct`: dos de las tres definiciones de este capítulo, la biyección y el par de unidad y counidad. En Python, [`functools.partial`](https://docs.python.org/3/library/functools.html) fija un argumento, el primer paso de currificar. En Lean, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Adjunction/Basic.html) define `CategoryTheory.Adjunction`, con los constructores `mkOfHomEquiv` y `mkOfUnitCounit`, y demuestra [`rightAdjoint_preservesLimits`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Adjunction/Limits.html). Cada adjunción produce además una mónada $GF$, el tema del [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html).

## Ejercicios

**Ejercicio 8.1** ★☆☆. En $\operatorname{Div}(12)$, para $f(a)=\operatorname{mcd}(a,6)$ calcula su adjunto derecho $g$ en $c=1,2,3,6$ y los cerrados de $g\circ f$.

**Pista.** $g(c)$ es el mayor $a$ con $\operatorname{mcd}(a,6)\mid c$.

**Solución.** $\operatorname{mcd}(a,6)$ vale $1,2,3,2,6,6$ para $a=1,2,3,4,6,12$. Entonces $g(1)=1$, $g(2)=4$, $g(3)=3$, $g(6)=12$. Como $f(\operatorname{Div}(12))=\{1,2,3,6\}$, los cerrados son los valores de $g$ en esa imagen: $\{1,3,4,12\}$.

**Ejercicio 8.2** ★☆☆. ¿Cuántos homomorfismos hay de $F\{a,b\}$ en $V_4$? ¿Y de $S_3$ en $\mathbb Z/4$?

**Pista.** Libre: cualquier función. Para $S_3$, pasa por la abelianización.

**Solución.** $4^2=16$. Y $\operatorname{Hom}(S_3,\mathbb Z/4)\cong\operatorname{Hom}(\mathbb Z/2,\mathbb Z/4)$: los elementos de orden 1 o 2 de $\mathbb Z/4$ son $0$ y $2$, así que hay $2$.

**Ejercicio 8.3** ★★☆. Sea $U:\mathbf{Top}\to\mathbf{Set}$, $D$ la topología discreta e $I$ la indiscreta. Demuestra $D\dashv U\dashv I$. ¿Qué conserva $U$?

**Pista.** ¿Qué funciones son continuas desde un discreto o hacia un indiscreto?

**Solución.** Toda función desde $DX$ es continua, así que $\operatorname{Hom}(DX,Y)=\operatorname{Hom}(X,UY)$. Toda función hacia $IX$ es continua, así que $\operatorname{Hom}(UY,X)=\operatorname{Hom}(Y,IX)$. La naturalidad es inmediata porque las biyecciones no cambian las funciones. Por el [Teorema 8.19](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#cat08-limites), $U$ conserva límites (por ser adjunto derecho de $D$) y colímites (por ser izquierdo de $I$).

**Ejercicio 8.4** ★★☆. Si $F\dashv G$ (entre $\mathcal C$ y $\mathcal D$) y $H\dashv K$ (entre $\mathcal D$ y $\mathcal E$), demuestra $HF\dashv GK$ y escribe la unidad.

**Pista.** Compón las dos biyecciones.

**Solución.** $\operatorname{Hom}_{\mathcal E}(HFA,E)\cong\operatorname{Hom}_{\mathcal D}(FA,KE)\cong\operatorname{Hom}_{\mathcal C}(A,GKE)$, cada una natural, así que la composición lo es. La unidad es la traspuesta de $\operatorname{id}_{HFA}$: $G\eta'_{FA}\circ\eta_A$, con $\eta'$ la de $H\dashv K$.

**Ejercicio 8.5** ★★☆. Da un ejemplo en que $f_*(S\cap T)\ne f_*S\cap f_*T$, y demuestra que $f^{-1}$ conserva uniones e intersecciones sin mirar elementos.

**Pista.** Dos puntos con la misma imagen. Para lo segundo, usa [(8.9)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-imagen).

**Solución.** Con $f:\{1,2\}\to\{u\}$, $S=\{1\}$, $T=\{2\}$: $f_*(S\cap T)=\varnothing$ y $f_*S\cap f_*T=\{u\}$. La preimagen es adjunto derecho de $f_*$, así que conserva ínfimos (intersecciones), y adjunto izquierdo de $\forall_f$, así que conserva supremos (uniones).

**Ejercicio 8.6** ★★☆. Demuestra que $U:\mathbf{Grp}\to\mathbf{Set}$ no tiene adjunto derecho.

**Pista.** ¿Qué colímite no conserva $U$?

**Solución.** El objeto inicial de $\mathbf{Grp}$ es $1$, con un elemento, pero el de $\mathbf{Set}$ es $\varnothing$. Un adjunto izquierdo conserva el inicial, así que $U$ no es adjunto izquierdo.

**Ejercicio 8.7** ★★★. Sea $F\dashv G$. Demuestra que $F$ es fiel y pleno si y solo si cada $\eta_A$ es un isomorfismo.

**Pista.** Compón $a\mapsto Fa$ con $\varphi$.

**Solución.** Por [(8.4)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-clave) y [(8.5)](https://aaramirez.github.io/mate-teoria-de-categorias/08-adjunciones.html#eq:cat08-fflecha), $\varphi(Fa)=GFa\circ\eta_{A'}=\eta_A\circ a$. Como $\varphi$ es biyección, $F$ es fiel en $\operatorname{Hom}(A',A)$ si y solo si $a\mapsto\eta_A\circ a$ es inyectiva, y pleno si y solo si es sobreyectiva. La fidelidad para todo $A'$ dice que $\eta_A$ es mono. La plenitud con $A'=GFA$ da $s$ con $\eta_A\circ s=\operatorname{id}$: $\eta_A$ se parte. Un mono con sección es iso ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). Al revés, si $\eta_A$ es iso, componer con ella es biyección.

**Ejercicio 8.8** ★★★. Demuestra que el olvidadizo de los grupos finitos, $U:\mathbf{FinGrp}\to\mathbf{Set}$, no tiene adjunto izquierdo.

**Pista.** Supón que $F1$ existe y es finito de orden $n$. Manda el generador a $1\in\mathbb Z/(n+1)$.

**Solución.** La función $1\to\mathbb Z/(n+1)$ que elige $1$ se extendería a $h:F1\to\mathbb Z/(n+1)$ con $h(\eta(\ast))=1$. La imagen de $h$ contiene a $1$, así que es todo $\mathbb Z/(n+1)$, de orden $n+1$. Pero la imagen de un grupo de orden $n$ tiene a lo más $n$ elementos. Contradicción. $\mathbf{FinGrp}$ no es completa (no tiene productos infinitos), y el grupo libre se sale de ella.

## Con la IA

### Prompt para la IA: Ponme a prueba con adjunciones

```
Dame un funtor conocido, uno por vez. Yo diré si creo que tiene adjunto izquierdo, derecho, ambos o ninguno, y con qué límite o colímite lo pruebo cuando digo que no. Corrige mi respuesta y pide que escriba la unidad cuando diga que sí; no me des la solución antes.
```

### Prompt para la IA: Revisa mis identidades triangulares

```
Te voy a escribir una adjunción con su unidad y su counidad. Comprueba los dominios y codominios de cada componente, la naturalidad de las dos y las dos identidades triangulares. Señala el primer error sin corregirlo por mí.
```

## La idea clave

Una adjunción es una traducción exacta entre flechas, $\operatorname{Hom}(FA,B)\cong\operatorname{Hom}(A,GB)$. Se puede dar como biyección, como una flecha universal por objeto o como unidad y counidad con dos triángulos, y las tres son lo mismo. De ahí que el adjunto sea único y que el derecho conserve límites y el izquierdo colímites. **Las adjunciones están en todas partes: cada construcción «libre» es un adjunto izquierdo de un olvido.**

## Pruébate

### Pruébate

- **¿Cuál es el adjunto izquierdo y cuál el derecho en $\operatorname{Hom}(FA,B)\cong\operatorname{Hom}(A,GB)$?**
  Respuesta: $F$ es el izquierdo y $G$ el derecho.
- **¿Qué es la unidad en términos de la biyección?**
  Respuesta: $\eta_A=\varphi(\operatorname{id}_{FA}):A\to GFA$.
- **¿Cuál es la fórmula de $\varphi$ a partir de la unidad?**
  Respuesta: $\varphi(g)=Gg\circ\eta_A$.
- **¿Qué conserva un adjunto derecho?**
  Respuesta: Los límites; el izquierdo, los colímites.
- **¿Por qué $-\times H$ no tiene adjunto derecho en $\mathbf{Grp}$ si $H\ne1$?**
  Respuesta: No manda el inicial al inicial: $1\times H\cong H$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los adjuntos de los funtores diagonales y cómo dan productos, coproductos y límites como adjunciones?
   Pista: busca «limits as adjoints diagonal functor».
2. ¿Qué dice el teorema especial del funtor adjunto y qué pide en vez del conjunto solución?
   Pista: busca «special adjoint functor theorem cogenerator».
3. ¿Qué es una adjunción relativa y en qué se diferencia de una corriente?
   Pista: busca «relative adjunction».
4. ¿Qué es la condición de Beck-Chevalley y qué dice sobre cuantificar y después sustituir?
   Pista: busca «Beck-Chevalley condition».

## Para saber más

### Para saber más

- [Adjoint functors en Wikipedia](https://en.wikipedia.org/wiki/Adjoint_functors) · las definiciones equivalentes y muchos ejemplos, en inglés
- [Adjoint functor en nLab](https://ncatlab.org/nlab/show/adjoint+functor) · la teoría general, en inglés
- [Galois connection](https://en.wikipedia.org/wiki/Galois_connection) · las conexiones entre órdenes y sus usos, en inglés
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf) · el libro de Emily Riehl, gratis; el capítulo 4 es adjunciones, en inglés
- [Basic Category Theory](https://arxiv.org/abs/1612.09375) · el libro de Tom Leinster; los capítulos 2 y 6 tratan adjunciones y límites, en inglés
