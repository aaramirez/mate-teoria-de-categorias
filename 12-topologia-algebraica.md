---
titulo: "Categorías en topología algebraica"
curso: "Teoría de categorías"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Categorías en topología algebraica

*¿Se puede alisar un disco de goma entero sobre su borde sin romperlo y sin mover el borde? La respuesta es no, y la razón cabe en una línea de álgebra: la identidad de los enteros no puede pasar por el grupo de un solo elemento. Para llegar a esa línea hace falta un funtor que convierta espacios en grupos y funciones continuas en homomorfismos. Este capítulo lo construye, calcula el grupo del círculo con todos los detalles, pega grupos como se pegan espacios y termina con la homología.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html.

El material de Matemática está en proceso de curado: puede tener errores.

La teoría de categorías nació aquí, para decir con precisión que ciertas construcciones de grupos a partir de espacios son **naturales** ([cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)). La topología algebraica es el mejor ejemplo de lo que puede hacer un [funtor](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html).

## La idea: convertir espacios en grupos y funciones continuas en homomorfismos

> **Imagínalo así.** A simple vista, dos piezas que se pueden estirar y doblar engañan. Para saber que no son la misma, conviene medir algo que no cambie al estirar ni doblar, por ejemplo cuántos agujeros atraviesan cada una. Si las medidas difieren, las piezas son distintas. Un invariante topológico es esa medida, y aquí la medida no es un número sino un grupo, con la ventaja de que también mide **las funciones** entre las piezas.

Un **invariante** (*invariant*), como el número de componentes, asigna un dato a cada espacio. Un funtor pide más: a cada función continua $f:X\to Y$ le asigna un homomorfismo $Ff:FX\to FY$, respetando composiciones e identidades. De eso se sigue la herramienta de todo el capítulo:

$$
\begin{gathered}r\circ i=\operatorname{id}_A\quad\text{(espacios)}\\ \Longrightarrow\quad Fr\circ Fi=\operatorname{id}_{FA}\quad\text{(grupos)}\end{gathered}\tag{12.1}
$$

Un diagrama que existe entre espacios tiene que existir entre grupos. Si entre grupos es imposible, entre espacios también lo es. Los funtores conservan isomorfismos, secciones y retracciones ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)), así que dos espacios homeomorfos dan grupos isomorfos y, si los grupos no son isomorfos, los espacios no son homeomorfos.

*Diagrama: **El puente entre los dos mundos.** Arriba, espacios con un punto marcado y funciones continuas; abajo, grupos y homomorfismos. El funtor $\pi_1$ lleva cada espacio a un grupo y cada función a un homomorfismo, de modo que un triángulo conmutativo de espacios se vuelve un triángulo conmutativo de grupos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-1))

Un **espacio con punto base** (*pointed space*) $(X,x_0)$ es un [espacio topológico](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) con un punto elegido; una flecha $f:(X,x_0)\to(Y,y_0)$ es una función continua con $f(x_0)=y_0$. Con la composición habitual forman la categoría $\mathbf{Top}_*$.

## Homotopía de caminos y el grupoide fundamental (los espacios y los cocientes están en Topología)

Un **camino** (*path*) en $X$ de $x$ a $y$ es una función continua $\alpha:[0,1]\to X$ con $\alpha(0)=x$ y $\alpha(1)=y$. Un **lazo** (*loop*) es un camino con $x=y$. La existencia de caminos es la [conexidad por caminos](https://aaramirez.github.io/mate-topologia/07-conexidad.html). Aquí interesa cuándo dos caminos con los mismos extremos se pueden deformar uno en otro sin soltar los extremos.

**Definición 12.1** (homotopía de caminos). Sean $\alpha_0,\alpha_1$ caminos de $x$ a $y$. Una **homotopía de caminos** (*path homotopy*) entre ellos es una función continua $H:[0,1]^2\to X$, escrita $H(s,t)$, con $H(s,0)=\alpha_0(s)$, $H(s,1)=\alpha_1(s)$, $H(0,t)=x$ y $H(1,t)=y$. Se escribe $\alpha_0\simeq\alpha_1$. La variable $s$ recorre el camino y $t$ es el tiempo de la deformación.

*Diagrama: **Una deformación es un cuadrado.** A la izquierda, el cuadrado $[0,1]^2$: el lado de abajo es el camino inicial, el de arriba el final, y los lados verticales van enteros a los extremos $x$ e $y$. A la derecha, la imagen en el espacio: una familia de caminos que se desliza de $\alpha_0$ a $\alpha_1$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-2))

Se usa sin comentario el **lema del pegado**: si $A$ y $B$ son cerrados con $A\cup B$ todo el dominio y $f$ es continua en $A$ y en $B$, es continua en todo el dominio.

**Proposición 12.2** (es una relación de equivalencia). La homotopía de caminos de $x$ a $y$ es reflexiva, simétrica y transitiva. La clase de $\alpha$ se escribe $[\alpha]$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-equivalencia).** Reflexiva: $H(s,t)=\alpha(s)$. Simétrica: si $H$ va de $\alpha_0$ a $\alpha_1$, $H(s,1-t)$ va de $\alpha_1$ a $\alpha_0$. Transitiva: si $H$ va de $\alpha_0$ a $\alpha_1$ y $K$ de $\alpha_1$ a $\alpha_2$, pon $L(s,t)=H(s,2t)$ para $t\le\tfrac12$ y $L(s,t)=K(s,2t-1)$ para $t\ge\tfrac12$. En $t=\tfrac12$ las dos valen $\alpha_1(s)$, así que $L$ es continua por el pegado, y deja fijos los extremos. $\blacksquare$

∎

Dos caminos se recorren seguidos. Si $\alpha$ va de $x$ a $y$ y $\beta$ de $y$ a $z$, la **concatenación** (*concatenation*) $\alpha\cdot\beta$ va de $x$ a $z$: es $\alpha(2s)$ para $s\le\tfrac12$ y $\beta(2s-1)$ para $s\ge\tfrac12$.

**Observación 12.3** (el orden de la concatenación). En este curso $\alpha\cdot\beta$ recorre **primero $\alpha$ y después $\beta$**, como en casi toda la topología, mientras que $g\circ f$ aplica primero $f$. En el grupoide que viene, la clase de un camino de $x$ a $y$ es una flecha $x\to y$ y la composición se define por

$$
[\beta]\circ[\alpha]=[\alpha\cdot\beta].\tag{12.2}
$$

Es la misma regla $g\circ f$: primero la flecha de la derecha.

La concatenación no es asociativa como función, porque $(\alpha\cdot\beta)\cdot\gamma$ gasta la mitad del tiempo en $\gamma$ y $\alpha\cdot(\beta\cdot\gamma)$ solo un cuarto. Lo es salvo homotopía, y un solo lema lo explica.

**Lema 12.4** (cambiar la velocidad no cambia la clase). Si $\varphi:[0,1]\to[0,1]$ es continua con $\varphi(0)=0$ y $\varphi(1)=1$, entonces $\alpha\circ\varphi\simeq\alpha$.

**Demostración · [Lema 12.4](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-reparam).** $H(s,t)=\alpha\big((1-t)\varphi(s)+ts\big)$. El argumento está en $[0,1]$ porque es un promedio de dos puntos de $[0,1]$. Para $t=0$ es $\alpha\circ\varphi$, para $t=1$ es $\alpha$, y en $s=0$ y $s=1$ el argumento es $0$ y $1$. $\blacksquare$

∎

**Teorema 12.5** (el grupoide fundamental). Para todo espacio $X$ hay una categoría $\Pi_1(X)$ cuyos objetos son los puntos de $X$ y cuyas flechas $x\to y$ son las clases de homotopía de caminos de $x$ a $y$, con la composición [(12.2)](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#eq:cat12-orden). Todas sus flechas son isomorfismos.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-grupoide).** **La composición está bien definida.** Si $H$ es una homotopía de $\alpha$ a $\alpha'$ y $K$ de $\beta$ a $\beta'$, la función que vale $H(2s,t)$ para $s\le\tfrac12$ y $K(2s-1,t)$ para $s\ge\tfrac12$ es continua (en $s=\tfrac12$ ambas valen $y$) y deforma $\alpha\cdot\beta$ en $\alpha'\cdot\beta'$.

**Asociatividad.** $(\alpha\cdot\beta)\cdot\gamma=(\alpha\cdot(\beta\cdot\gamma))\circ\varphi$, donde $\varphi$ es lineal a trozos con $\varphi(0)=0$, $\varphi(\tfrac14)=\tfrac12$, $\varphi(\tfrac12)=\tfrac34$ y $\varphi(1)=1$. Se comprueba en cada tramo: $[0,\tfrac14]$ recorre $\alpha$, $[\tfrac14,\tfrac12]$ recorre $\beta$ y $[\tfrac12,1]$ recorre $\gamma$ a ambos lados. El lema [Lema 12.4](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-reparam) da la homotopía.

**Identidades.** Sea $c_x$ el camino constante. $c_x\cdot\alpha=\alpha\circ\varphi$ con $\varphi(s)=\max(0,2s-1)$, y $\alpha\cdot c_y=\alpha\circ\psi$ con $\psi(s)=\min(2s,1)$.

**Inversas.** Sea $\bar\alpha(s)=\alpha(1-s)$. La función $H(s,t)=\alpha\big(2s(1-t)\big)$ para $s\le\tfrac12$ y $\alpha\big((2-2s)(1-t)\big)$ para $s\ge\tfrac12$ deforma $\alpha\cdot\bar\alpha$ en $c_x$: en $t=0$ es $\alpha\cdot\bar\alpha$, en $t=1$ es constante igual a $x$, en $s=\tfrac12$ las dos fórmulas dan $\alpha(1-t)$, y los extremos quedan en $x$. Cambiando $\alpha$ por $\bar\alpha$ se obtiene $\bar\alpha\cdot\alpha\simeq c_y$. Así $[\bar\alpha]$ es inversa de $[\alpha]$. $\blacksquare$

∎

Una categoría en la que todas las flechas son isomorfismos se llama **grupoide** (*groupoid*). Un grupo es un grupoide con un solo objeto; $\Pi_1(X)$ tiene tantos objetos como puntos.

**Definición 12.6** (grupo fundamental). El **grupo fundamental** (*fundamental group*) de $(X,x_0)$ es el grupo de automorfismos de $x_0$ en $\Pi_1(X)$:

$$
\pi_1(X,x_0)=\operatorname{Aut}_{\Pi_1(X)}(x_0).
$$

Sus elementos son las clases de lazos en $x_0$, con $[\beta]\circ[\alpha]=[\alpha\cdot\beta]$ y neutro $[c_{x_0}]$.

Muchos libros usan el producto $[\alpha][\beta]=[\alpha\cdot\beta]$: es el grupo **opuesto** al nuestro, isomorfo a él por $g\mapsto g^{-1}$, así que las presentaciones y los cálculos no cambian. En las palabras de lazos de más abajo se escribe el orden en que se recorren.

*Diagrama: **Dos órdenes, la misma cosa.** Arriba, dos caminos $\alpha:x\to y$ y $\beta:y\to z$ y su concatenación $\alpha\cdot\beta$, que recorre primero $\alpha$. Abajo, las mismas clases como flechas del grupoide, donde la composición se escribe $[\beta]\circ[\alpha]$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-3))

En $\mathbb R^n$, o en cualquier conjunto **convexo** (*convex*), dos caminos con los mismos extremos son homótopos por la línea recta $H(s,t)=(1-t)\alpha_0(s)+t\,\alpha_1(s)$. Por eso $\Pi_1$ tiene una sola flecha entre cada par de puntos y $\pi_1$ es trivial.

> **Laboratorio interactivo: Caminos que se deforman: arrastra un lazo en el plano con agujeros y mira cuándo se puede contraer y cuándo no**
>
> Arrastra los puntos del lazo (o enfoca uno y usa las flechas del teclado). El cuadrado es el punto base y no se mueve. La lectura traduce el lazo a una palabra, recorriéndolo desde el punto base: cada vez que cruza hacia la izquierda la línea punteada de un agujero se anota su letra, $a$ o $b$ (ese es el sentido positivo, contrario a las agujas del reloj); si la cruza hacia la derecha, la letra con exponente $-1$. Luego se cancelan los pares $xx^{-1}$. Si mueves un punto y un lado pasa sobre un agujero, se avisa: ese movimiento no es una deformación. El deslizador «encoger» prueba a contraer el lazo hacia el punto base. Prueba los cuatro lazos de ejemplo, en particular el último.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-1

El laboratorio calcula con una afirmación que se justifica después, con van Kampen: el plano menos $k$ puntos tiene por grupo fundamental el [grupo libre](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) en $k$ letras. El cuarto ejemplo muestra algo que el número de vueltas no ve: se enreda alrededor de dos agujeros con vuelta total **cero** alrededor de cada uno, y sin embargo su palabra $a\,b\,a^{-1}b^{-1}$ no es trivial. El grupo recuerda el orden de los giros; los números solo recuerdan cuántos hubo.

## El grupo fundamental como funtor; el del círculo es Z, con demostración por levantamiento

**Proposición 12.7** (funtorialidad). Una función continua $f:X\to Y$ induce un funtor $\Pi_1f:\Pi_1X\to\Pi_1Y$, con $x\mapsto f(x)$ y $[\alpha]\mapsto[f\circ\alpha]$, y por tanto un homomorfismo $f_*:\pi_1(X,x_0)\to\pi_1(Y,f(x_0))$. Además $(\operatorname{id})_*=\operatorname{id}$ y $(g\circ f)_*=g_*\circ f_*$. Así, $\pi_1:\mathbf{Top}_*\to\mathbf{Grp}$ y $\Pi_1:\mathbf{Top}\to\mathbf{Grpd}$ (grupoides y funtores) son funtores.

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-funtor).** Si $H$ es una homotopía de $\alpha$ a $\alpha'$, $f\circ H$ lo es de $f\circ\alpha$ a $f\circ\alpha'$: está bien definido. Como $f\circ(\alpha\cdot\beta)=(f\circ\alpha)\cdot(f\circ\beta)$ y $f\circ c_x=c_{f(x)}$, respeta composición e identidades. Las igualdades $(g\circ f)\circ\alpha=g\circ(f\circ\alpha)$ e $\operatorname{id}\circ\alpha=\alpha$ dan la funtorialidad en $f$. $\blacksquare$

∎

El punto base importa, pero solo por componentes. Si $\gamma$ va de $x$ a $y$, la flecha $[\gamma]$ es un isomorfismo de $\Pi_1X$, y $g\mapsto[\gamma]\circ g\circ[\gamma]^{-1}$ es un isomorfismo $\pi_1(X,x)\cong\pi_1(X,y)$. En un espacio conexo por caminos se puede escribir $\pi_1(X)$, con la advertencia de que el isomorfismo depende de $\gamma$: dos elecciones difieren en una conjugación.

Sea $S^1=\{z\in\mathbb C:|z|=1\}$ y

$$
\begin{gathered}p:\mathbb R\to S^1,\qquad p(t)=e^{2\pi it},\\ p(t)=(\cos 2\pi t,\ \operatorname{sen}2\pi t).\end{gathered}\tag{12.3}
$$

Se tiene $p(t)=p(t')$ exactamente cuando $t-t'\in\mathbb Z$, y $p(t+n)=p(t)$. La idea es deshacer un lazo del círculo sobre la recta, donde no hay agujeros.

*Diagrama: **La recta enrollada sobre el círculo.** Arriba, la recta dibujada como una hélice; abajo, el círculo. La función $p$ baja en vertical. Sobre un arco abierto $U$ del círculo hay una pila de copias disjuntas, una por cada entero, y cada copia va a $U$ de forma biyectiva.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-4))

**Lema 12.8** (sobre cada arco hay hojas). Sea $z_0=p(t_0)$ y $U=S^1\setminus\{-z_0\}$. Entonces $p^{-1}(U)$ es la unión disjunta de los intervalos abiertos $V_n=(t_0+n-\tfrac12,\ t_0+n+\tfrac12)$, $n\in\mathbb Z$, y cada $p:V_n\to U$ es un homeomorfismo.

**Demostración · [Lema 12.8](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hojas).** $p(t)=-z_0$ justo cuando $t-t_0-\tfrac12\in\mathbb Z$, de donde sale la primera afirmación. En $S^1\setminus\{-1\}$ la función $\operatorname{Arg}(x+iy)=2\arctan\dfrac{y}{1+x}$ es continua, toma valores en $(-\pi,\pi)$ y cumple $e^{i\operatorname{Arg}w}=w$, porque si $w=\cos\theta+i\,\operatorname{sen}\theta$ con $|\theta|<\pi$ entonces $y/(1+x)=\tan(\theta/2)$. Así, la inversa de $p|_{V_n}$ es $z\mapsto t_0+n+\operatorname{Arg}(z/z_0)/2\pi$, continua. $\blacksquare$

∎

Un **levantamiento** (*lift*) de $F:Y\to S^1$ es $\tilde F:Y\to\mathbb R$ continua con $p\circ\tilde F=F$.

**Lema 12.9** (unicidad de los levantamientos). Si $Y$ es [conexo](https://aaramirez.github.io/mate-topologia/07-conexidad.html) y $\tilde F,\hat F$ son levantamientos de $F$ que coinciden en un punto, son iguales.

**Demostración · [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico).** Como $p\tilde F=p\hat F$, la función $h=\tilde F-\hat F$ toma valores enteros. Es continua en un conexo, así que es constante, y vale $0$ en el punto de coincidencia. $\blacksquare$

∎

Para la existencia hay que partir el dominio en trozos pequeños que caigan en un arco con hojas. La [compacidad](https://aaramirez.github.io/mate-topologia/08-compacidad.html) garantiza el tamaño.

**Lema 12.10** (número de Lebesgue). Sea $K$ un espacio métrico compacto y $\{W_1,W_2\}$ un cubrimiento por abiertos. Existe $\delta>0$ (**número de Lebesgue**, *Lebesgue number*) tal que todo subconjunto de diámetro menor que $\delta$ está contenido en $W_1$ o en $W_2$.

**Demostración · [Lema 12.10](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-lebesgue).** Si no, para cada $n\ge1$ hay un conjunto $S_n$ de diámetro menor que $1/n$ que no cabe en ninguno; toma $x_n\in S_n$. Por compacidad secuencial, una subsucesión $x_{n_k}$ converge a $x$. Ese $x$ está en algún $W_j$, que contiene una bola de centro $x$ y radio $r$. Para $k$ grande, $d(x_{n_k},x)<r/2$ y $1/n_k<r/2$, así que todo $S_{n_k}$ está a menos de $r$ de $x$, dentro de $W_j$: contradicción. $\blacksquare$

∎

El cubrimiento será siempre el mismo: $U_+=S^1\setminus\{-1\}$ y $U_-=S^1\setminus\{1\}$, que juntos cubren el círculo y a los que se aplica [Lema 12.8](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hojas).

**Teorema 12.11** (levantamiento de caminos). Sea $\gamma:[0,1]\to S^1$ un camino y $t_0\in\mathbb R$ con $p(t_0)=\gamma(0)$. Hay un único levantamiento $\tilde\gamma$ con $\tilde\gamma(0)=t_0$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-caminos).** La unicidad es [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico), porque $[0,1]$ es conexo. Existencia: sea $\delta$ un número de Lebesgue de $\{\gamma^{-1}U_+,\gamma^{-1}U_-\}$ y $0=s_0<s_1<\dots<s_N=1$ con $s_k-s_{k-1}<\delta$. Se define $\tilde\gamma$ tramo a tramo. Supón $\tilde\gamma$ definido en $[0,s_{k-1}]$. El tramo $I_k=[s_{k-1},s_k]$ cumple $\gamma(I_k)\subseteq U$, con $U$ uno de los dos arcos. El punto $\tilde\gamma(s_{k-1})$ está en $p^{-1}U$, o sea en exactamente una hoja $V$. Pon $\tilde\gamma=(p|_V)^{-1}\circ\gamma$ en $I_k$. Coincide en $s_{k-1}$ con lo ya definido, así que por el pegado $\tilde\gamma$ es continuo en $[0,s_k]$. $\blacksquare$

∎

**Teorema 12.12** (levantamiento de homotopías). Sea $H:[0,1]^2\to S^1$ continua y $t_0$ con $p(t_0)=H(0,0)$. Hay un único levantamiento $\tilde H$ con $\tilde H(0,0)=t_0$.

**Demostración · [Teorema 12.12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-homotopias).** La unicidad es otra vez [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico). Existencia: toma $\delta$ para $\{H^{-1}U_+,H^{-1}U_-\}$ y divide el cuadrado en $N\times N$ cuadritos de diámetro menor que $\delta$. Recórrelos fila por fila desde abajo y de izquierda a derecha, $R_1,R_2,\dots$. En $R_1$ se define como en los caminos, con la hoja que contiene a $t_0$. Para $R_{k+1}$, la parte $A$ que ya está definida es su lado izquierdo, su lado inferior o la unión de ambos: es **conexa**. Elige un punto $a\in A$ (una esquina), el arco $U$ que contiene a $H(R_{k+1})$ y la hoja $V$ que contiene a $\tilde H(a)$, y sea $G=(p|_V)^{-1}\circ H$ en $R_{k+1}$. En $A$, tanto $G$ como $\tilde H$ son levantamientos de $H$ que coinciden en $a$; por [Lema 12.9](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-unico) coinciden en todo $A$. El pegado extiende $\tilde H$ a $R_1\cup\dots\cup R_{k+1}$. $\blacksquare$

∎

*Diagrama: **La demostración en una cuadrícula.** El cuadrado partido en cuadritos con diámetro menor que el número de Lebesgue, numerados en el orden en que se levantan. Al llegar a uno nuevo, lo ya levantado lo toca en una L conexa, y por eso basta elegir la hoja en una sola esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-5))

Cada lazo $\gamma$ en $1$ tiene un entero: se levanta empezando en $0$ y, como $p(\tilde\gamma(1))=1$, el final $\tilde\gamma(1)$ es un entero, el **grado** (*degree*) o **número de vueltas** (*winding number*) $\deg\gamma$.

> **Laboratorio interactivo: El número de vueltas: dibuja un lazo alrededor del origen y mira el levantamiento a la recta y su entero**
>
> Elige un lazo de ejemplo o dibuja uno con el dedo o el ratón (se cierra solo). La curva de abajo es el levantamiento $\tilde\gamma$, medido en vueltas. Mueve el deslizador $s$: el punto rojo recorre el lazo y la curva a la vez. «Otra semilla» genera lazos al azar.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-2

**Teorema 12.13** (el grupo fundamental del círculo). $\deg:\pi_1(S^1,1)\to\mathbb Z$ está bien definido y es un isomorfismo de grupos.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-circulo).** **Bien definido.** Sea $H$ una homotopía de lazos de $\gamma_0$ a $\gamma_1$ en $1$, y $\tilde H$ su levantamiento con $\tilde H(0,0)=0$. Como $H(0,t)=1$, la función $t\mapsto\tilde H(0,t)$ es continua y entera, luego constante igual a $0$. Igual, $H(1,t)=1$ hace que $\tilde H(1,t)$ sea una constante $n$. Entonces $\tilde H(\cdot,0)$ y $\tilde H(\cdot,1)$ son levantamientos de $\gamma_0$ y $\gamma_1$ que empiezan en $0$: por unicidad son $\tilde\gamma_0$ y $\tilde\gamma_1$, y ambos terminan en $n$.

**Homomorfismo.** Sean $\alpha,\beta$ lazos y $m=\tilde\alpha(1)$. El camino $\tilde\alpha\cdot(m+\tilde\beta)$ es continuo, porque $m+\tilde\beta(0)=m$; levanta $\alpha\cdot\beta$, porque $p(m+t)=p(t)$; y empieza en $0$. Por unicidad es el levantamiento de $\alpha\cdot\beta$ y termina en $m+\deg\beta$. Así $\deg([\beta]\circ[\alpha])=\deg[\alpha\cdot\beta]=\deg\alpha+\deg\beta$, y como $\mathbb Z$ es conmutativo, el orden no afecta.

**Sobreyectivo.** $\omega_n(s)=p(ns)$ tiene levantamiento $ns$ y grado $n$.

**Inyectivo.** Si $\deg\gamma=0$, $\tilde\gamma$ es un lazo en $0$ en la recta. $\tilde H(s,t)=(1-t)\tilde\gamma(s)$ lo deforma al constante dejando fijos los extremos, y $p\circ\tilde H$ deforma $\gamma$ en $c_1$. Entonces $[\gamma]=1$. $\blacksquare$

∎

La integral $\frac1{2\pi i}\oint dz/z$ calcula el mismo entero para lazos suaves ([variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html)).

### Práctica (en la terminal): ¿Cuántas vueltas da un lazo y cuándo cambia ese número?

Vas a calcular el número de vueltas de polígonos sumando ángulos, a trasladar un círculo hasta que cruce el origen y a deformarlo al azar, una vez evitando el punto y otra cruzándolo. Trabaja en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado (NumPy se instaló allí).

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, decide: ¿para qué valor del centro, entre $0$ y $3$, cambia el entero del círculo de radio $1$ trasladado?
2. Guarda el programa como `vueltas.py` y ejecútalo con `python vueltas.py`.

```
"""Número de vueltas de un lazo poligonal alrededor de un punto. Uso: python vueltas.py"""
import random
import sys

import numpy as np

sys.stdout.reconfigure(encoding="utf-8")
ORIGEN = np.array([0.0, 0.0])

def cruz(u, v):
    """Componente z del producto vectorial de dos vectores del plano."""
    return u[..., 0] * v[..., 1] - u[..., 1] * v[..., 0]

def vueltas(lazo, p=ORIGEN):
    """Suma los ángulos, entre -180° y 180°, con que se ve cada lado desde p."""
    u = lazo - p
    v = np.roll(u, -1, axis=0)
    angulos = np.arctan2(cruz(u, v), (u * v).sum(axis=1))
    return angulos.sum() / (2 * np.pi)

def circulo(k=1, centro=(0, 0), n=24):
    """Polígono de n lados sobre una circunferencia recorrida k veces."""
    t = 2 * np.pi * k * np.arange(n) / n
    return np.c_[np.cos(t), np.sin(t)] + centro

def en_triangulo(p, a, b, c):
    s = [cruz(b - a, p - a), cruz(c - b, p - b), cruz(a - c, p - c)]
    return min(s) >= 0 or max(s) <= 0

def deformar(lazo, pasos, respetar):
    """Mueve vértices al azar. Con respetar=True rechaza los movimientos que barren el origen."""
    azar = random.Random(2026)
    lazo = lazo.copy()
    vistos, rechazados = set(), 0
    for _ in range(pasos):
        i = azar.randrange(len(lazo))
        nuevo = lazo[i] + [azar.uniform(-0.6, 0.6), azar.uniform(-0.6, 0.6)]
        antes, despues = lazo[i - 1], lazo[(i + 1) % len(lazo)]
        cruza = (en_triangulo(ORIGEN, antes, lazo[i], nuevo)
                 or en_triangulo(ORIGEN, despues, lazo[i], nuevo))
        if respetar and cruza:
            rechazados += 1
            continue
        lazo[i] = nuevo
        vistos.add(int(round(vueltas(lazo))))
    lejos = np.abs(lazo).max()
    return sorted(vistos), rechazados, lejos

if __name__ == "__main__":
    casos = [("círculo", circulo()), ("dos veces", circulo(2)),
             ("al revés", circulo(-1)), ("centrado en (3, 0)", circulo(centro=(3, 0)))]
    for nombre, lazo in casos:
        w = vueltas(lazo)
        print(f"{nombre:20s} suma/2π = {w:+.6f}   vueltas = {int(round(w))}")

    print("\nTrasladar el círculo hacia la derecha:")
    for c in [0, 0.5, 0.9, 0.98, 1.02, 1.5, 3]:
        print(f"  centro ({c}, 0): vueltas = {int(round(vueltas(circulo(centro=(c, 0)))))}")

    for respetar in (True, False):
        vistos, rechazados, lejos = deformar(circulo(), 4000, respetar)
        print(f"\n4000 movimientos, {'sin cruzar' if respetar else 'cruzando'} el origen:")
        print(f"  enteros vistos {vistos}, rechazados {rechazados}, coordenada máxima {lejos:.1f}")
```

La salida (en esta máquina) es:

```
círculo              suma/2π = +1.000000   vueltas = 1
dos veces            suma/2π = +2.000000   vueltas = 2
al revés             suma/2π = -1.000000   vueltas = -1
centrado en (3, 0)   suma/2π = +0.000000   vueltas = 0

Trasladar el círculo hacia la derecha:
  centro (0, 0): vueltas = 1
  centro (0.5, 0): vueltas = 1
  centro (0.9, 0): vueltas = 1
  centro (0.98, 0): vueltas = 1
  centro (1.02, 0): vueltas = 0
  centro (1.5, 0): vueltas = 0
  centro (3, 0): vueltas = 0

4000 movimientos, sin cruzar el origen:
  enteros vistos [1], rechazados 56, coordenada máxima 11.8

4000 movimientos, cruzando el origen:
  enteros vistos [-3, -2, -1, 0, 1, 2], rechazados 0, coordenada máxima 11.8
```

**Qué observar:** el entero cambia solo cuando un lado del polígono pasa por el origen, entre el centro $0{,}98$ y el $1{,}02$. Con $4000$ movimientos al azar que evitan el punto se rechazaron $56$ y el número de vueltas fue siempre $1$, aunque el polígono creció hasta coordenadas de casi $12$. Con los mismos movimientos sin la restricción se vieron los enteros de $-3$ a $2$. Ese invariante es el dato que el funtor conserva.

## Funtorialidad en acción: el teorema del punto fijo de Brouwer en el disco

Sea $D^2=\{x\in\mathbb R^2:|x|\le1\}$ y $S^1$ su borde. Una **retracción** (*retraction*) de $D^2$ sobre el borde sería una continua $r:D^2\to S^1$ con $r\circ i=\operatorname{id}_{S^1}$, donde $i$ es la inclusión. Antes de leer el teorema, intenta construir una.

> **Laboratorio interactivo: Brouwer por funtores: intenta retraer el disco sobre su borde y mira el diagrama de grupos que lo prohíbe**
>
> Tu candidata es proyectar desde un punto $c$: cada $x$ va adonde la semirrecta de $c$ a $x$ toca el borde. Arrastra $c$. Un círculo de centro $q$ y radio $\rho$ dentro del disco se manda por $r$ a un lazo en el borde; cambia $\rho$ y $q$ y sigue el número de vueltas de la imagen. Abajo, el triángulo de grupos con los homomorfismos que tendría una retracción.
>
> El triángulo de abajo es lo que π₁ haría con una retracción r: la composición de i∗ y r∗ tendría que ser la identidad de ℤ.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-3

**Teorema 12.14** (el disco no se retrae sobre su borde). No existe una retracción continua $r:D^2\to S^1$.

**Demostración · [Teorema 12.14](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-noretrae).** Si existiera, $r\circ i=\operatorname{id}_{S^1}$, y por la funtorialidad de $\pi_1$ (con punto base $1$, que $r$ fija) $r_*\circ i_*=\operatorname{id}_{\pi_1S^1}$. Pero $\pi_1(S^1)\cong\mathbb Z$ y $\pi_1(D^2)$ es trivial porque el disco es convexo. La identidad de $\mathbb Z$ se factorizaría por el grupo trivial, es decir, sería constante. Imposible. $\blacksquare$

∎

*Diagrama: **De una función sin puntos fijos a una retracción.** Arriba, la semirrecta que sale de $f(x)$, pasa por $x$ y corta el borde en $r(x)$. Abajo, los dos triángulos: el de espacios, que se vuelve en grupos $\mathbb Z\to0\to\mathbb Z$, donde la composición no puede ser la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-6))

**Teorema 12.15** (punto fijo de Brouwer). Toda función continua $f:D^2\to D^2$ tiene un punto $x$ con $f(x)=x$.

**Demostración · [Teorema 12.15](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-brouwer).** Supón $f(x)\ne x$ siempre y sea $v=x-f(x)\ne0$. La semirrecta $x+\lambda v$, $\lambda\ge0$, corta el borde donde $|x+\lambda v|^2=1$, una cuadrática $|v|^2\lambda^2+2(x\cdot v)\lambda+|x|^2-1=0$. Como $|x|\le1$, su término independiente es $\le0$ y la raíz no negativa es

$$
\lambda(x)=\frac{-x\cdot v+\sqrt{(x\cdot v)^2+|v|^2(1-|x|^2)}}{|v|^2},
$$

continua en $x$. Define $r(x)=x+\lambda(x)v$, continua y con $|r(x)|=1$. Si $|x|=1$, por Cauchy-Schwarz $x\cdot v=1-x\cdot f(x)\ge0$, con igualdad solo si $f(x)=x$, excluido; entonces la raíz vale $|x\cdot v|=x\cdot v$ y $\lambda=0$, o sea $r(x)=x$. Así $r$ es una retracción, contra [Teorema 12.14](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-noretrae). $\blacksquare$

∎

El mismo argumento en dimensión $1$ usa el funtor «componentes conexas»: no hay retracción de $[0,1]$ sobre sus dos extremos porque no se factoriza la identidad de un conjunto de dos elementos por uno de uno (ejercicio 3). En dimensión $n$ se usa la homología, al final del capítulo.

## Seifert-van Kampen como suma amalgamada de grupos

Si un espacio se arma pegando dos piezas, su grupo fundamental se arma pegando los de las piezas. «Pegar» es la [suma amalgamada](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html) (*pushout*), el colímite de $B\leftarrow C\to A$.

**Teorema 12.16** (Seifert-van Kampen). Sea $X=U\cup V$ con $U$, $V$ abiertos, y $x_0\in U\cap V$. Si $U$, $V$ y $U\cap V$ son conexos por caminos, el cuadrado de homomorfismos inducidos por las inclusiones es una suma amalgamada en $\mathbf{Grp}$:

$$
\pi_1(X)\cong\pi_1(U)\ast_{\pi_1(U\cap V)}\pi_1(V).
$$

No se demuestra aquí; la demostración completa está en el [libro de Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html), teorema 1.20. La parte fácil es ver que las imágenes de $\pi_1U$ y $\pi_1V$ generan: se parte un lazo de $X$ con el número de Lebesgue en trozos que caen en $U$ o en $V$. La difícil es que no haya más relaciones que las que impone $U\cap V$. Recuerda que el pegado de grupos es el producto libre (*free product*) $\pi_1U*\pi_1V$ módulo el subgrupo normal generado por $j_*(c)\,k_*(c)^{-1}$ ($j,k$ las inclusiones de $U\cap V$).

*Diagrama: **Cómo calcular un grupo fundamental con van Kampen.** Elegir dos abiertos, comprobar que ellos y su intersección sean conexos por caminos, calcular los tres grupos, escribir las dos imágenes de cada generador de la intersección y poner una relación por generador. Si la intersección no es conexa, se cambia de abiertos o se pasa al grupoide.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-7))

**La figura ocho** (dos círculos unidos en un punto). $U$ es un círculo más un trozo del otro cerca del punto, $V$ al revés. Cada uno se contrae a un círculo ($\pi_1=\mathbb Z$) y la intersección, una cruz, es contraíble (*contractible*: se encoge hasta un punto). Sin relaciones queda el grupo libre $F(a,b)=\mathbb Z*\mathbb Z$, con las palabras reducidas $1,4,12,36,108$ por longitud ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)).

**La esfera** $S^2$. $U$ y $V$ son dos casquetes un poco más grandes que los hemisferios. Son discos, con grupo trivial, y la intersección es un anillo, conexo. El pegado de dos grupos triviales es trivial.

**El toro** $T$, el cuadrado con lados opuestos identificados ([cocientes](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). Toma $U=T$ menos un punto del centro y $V$ un disco abierto alrededor. $U$ se deforma sobre los lados del cuadrado, que forman una figura ocho: $\pi_1U=F(a,b)$. $V$ es contraíble y $U\cap V$ es un disco sin centro, con $\pi_1=\mathbb Z$. El generador, al deformarse sobre el borde, recorre $a$, luego $b$, luego $a$ al revés, luego $b$ al revés. Queda

$$
\begin{gathered}\pi_1(T)=\langle a,b\mid aba^{-1}b^{-1}\rangle\\ \cong\mathbb Z^2 .\end{gathered}\tag{12.4}
$$

La suma amalgamada con un grupo trivial a un lado es el cociente por el normal que genera la imagen: es el [coecualizador](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html) (*coequalizer*) de grupos. El $\mathbb Z^2$ del toro coincide con el del ejercicio 4. Si se identifican los puntos opuestos del borde de un disco se obtiene el **plano proyectivo** $\mathbb{RP}^2$, y el mismo método da un generador $a$ y la relación $a^2$: $\pi_1=\mathbb Z/2$. Pegando un disco a un círculo dando tres vueltas se obtiene $\mathbb Z/3$.

*Diagrama: **Dos pegados.** Izquierda, la figura ocho, con los dos abiertos coloreados (cada uno es un círculo más un trozo del otro) y la intersección en forma de cruz. Derecha, el cuadrado del toro con sus lados marcados $a$ y $b$, el disco central $V$ y la curva de la intersección que se empuja al borde.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-8))

**Observación 12.17** (La galería). **$\mathbb Z/2*\mathbb Z/3$** (entró en el [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)): palabras reducidas en $a$ (con $a^2=1$) y en $b,b^2$ (con $b^3=1$). Es el grupo fundamental de la unión en un punto del plano proyectivo y del disco pegado con tres vueltas, por van Kampen con intersección contraíble. Por longitud, de $0$ a $8$ hay $1,3,4,6,8,12,16,24,32$ palabras, y es isomorfo a $\operatorname{PSL}_2(\mathbb Z)$.

> **Laboratorio interactivo: Van Kampen: pega dos espacios por una parte común y mira cómo se pegan sus grupos fundamentales (la figura ocho, el toro)**
>
> Elige el espacio. Se ve el cuadrado de grupos que van Kampen declara suma amalgamada, con las relaciones que salen de la intersección. Escribe una palabra con los botones: se reduce a su forma normal en el grupo resultante. La lectura cuenta las palabras distintas por longitud. La última opción usa un par de abiertos con intersección desconectada.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-4

**¿Y el círculo?** Si $U$ y $V$ son dos arcos abiertos que cubren $S^1$, $U\cap V$ tiene **dos** componentes: la hipótesis falla. De aplicar la fórmula con descuido saldría el grupo trivial, porque $\pi_1U$ y $\pi_1V$ lo son. La versión con grupoides sí funciona: se toman varios puntos base $A$, uno en cada componente de la intersección, y el grupoide $\Pi_1(X,A)$ de caminos entre puntos de $A$. Si $U$, $V$ y $U\cap V$ tienen un punto de $A$ en cada componente, el cuadrado de grupoides es una suma amalgamada (R. Brown; [nLab](https://ncatlab.org/nlab/show/van+Kampen+theorem), en inglés). En el círculo, con $A=\{p,q\}$, $\Pi_1(U,A)$ tiene un isomorfismo $u:p\to q$ (y su inverso), $\Pi_1(V,A)$ otro, $v:p\to q$, y la intersección solo identidades. La suma es el grupoide libre sobre dos flechas paralelas, y $\operatorname{Aut}(p)$ está formado por las potencias de $v^{-1}\circ u$: es $\mathbb Z$, como tenía que ser.

*Diagrama: **El círculo con dos puntos base.** El círculo cubierto por dos arcos que se solapan en dos zonas, con un punto en cada una. Al lado, el grupoide resultante: dos objetos y dos flechas paralelas $u$ y $v$, cuyo lazo $v^{-1}\circ u$ genera $\mathbb Z$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-9))

## La categoría de homotopía y las equivalencias homotópicas

La deformación de caminos se extiende a funciones. $f,g:X\to Y$ son **homótopas** (*homotopic*), $f\simeq g$, si hay $H:X\times[0,1]\to Y$ continua con $H(x,0)=f(x)$ y $H(x,1)=g(x)$. Es de equivalencia, con la misma demostración de [Proposición 12.2](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-equivalencia) sin extremos fijos.

**Proposición 12.18** (la categoría de homotopía). Si $f\simeq f'$ (de $X$ a $Y$) y $g\simeq g'$ (de $Y$ a $Z$), entonces $g\circ f\simeq g'\circ f'$. Por tanto hay una categoría $\mathbf{hTop}$ con los espacios como objetos y las clases de homotopía de funciones como flechas.

**Demostración · [Proposición 12.18](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-htop).** Si $H$ va de $f$ a $f'$ y $K$ de $g$ a $g'$, entonces $(x,t)\mapsto K(H(x,t),t)$ es continua y va de $g\circ f$ a $g'\circ f'$. Las leyes de categoría se heredan de $\mathbf{Top}$. $\blacksquare$

∎

Un isomorfismo en $\mathbf{hTop}$ es una **equivalencia homotópica** (*homotopy equivalence*): $f:X\to Y$ con $g$ tal que $g\circ f\simeq\operatorname{id}_X$ y $f\circ g\simeq\operatorname{id}_Y$. El disco es equivalente a un punto, el anillo y el plano menos un punto al círculo, y el plano menos dos puntos a la figura ocho. No son homeomorfos, pero en $\mathbf{hTop}$ son isomorfos. Que $\Pi_1$ respete esa relación se prueba con [naturalidad](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

**Teorema 12.19** (una homotopía es un isomorfismo natural). Si $H$ es una homotopía de $f$ a $g$, los caminos $\eta_x(t)=H(x,t)$ dan un isomorfismo natural $[\eta]:\Pi_1f\Rightarrow\Pi_1g$.

**Demostración · [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural).** Cada $\eta_x$ va de $f(x)$ a $g(x)$ y su clase es un isomorfismo del grupoide. Naturalidad en $[\gamma]:x\to y$ significa $[\eta_y]\circ[f\circ\gamma]=[g\circ\gamma]\circ[\eta_x]$, es decir $(f\circ\gamma)\cdot\eta_y\simeq\eta_x\cdot(g\circ\gamma)$. Sea $K(s,t)=H(\gamma(s),t)$ en el cuadrado. El primer camino es la imagen por $K$ del camino «lado de abajo y luego lado derecho» del cuadrado, y el segundo, de «lado izquierdo y luego lado de arriba». Los dos van de $(0,0)$ a $(1,1)$ en un convexo, así que son homótopos, y $K$ transporta esa homotopía. $\blacksquare$

∎

**Corolario 12.20** (invariancia homotópica). Si $f:X\to Y$ es una equivalencia homotópica, $\Pi_1f$ es una equivalencia de categorías y $f_*:\pi_1(X,x)\to\pi_1(Y,f(x))$ es un isomorfismo para todo $x$. Si $f\simeq g$ son de $(X,x_0)$ a $(Y,y_0)$ con $H(x_0,t)=y_0$, entonces $f_*=g_*$.

**Demostración · [Corolario 12.20](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-invariante).** Con $g$ inversa homotópica, [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural) da $\Pi_1g\circ\Pi_1f\cong\operatorname{id}$ y $\Pi_1f\circ\Pi_1g\cong\operatorname{id}$: $\Pi_1f$ es una equivalencia, luego fiel y pleno ([cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)), y por eso $f_*$, que es la función entre $\operatorname{Aut}(x)$ y $\operatorname{Aut}(fx)$, es biyectiva. En el caso con punto base fijo, $\eta_{x_0}$ es constante y la naturalidad en un lazo dice $f_*=g_*$. $\blacksquare$

∎

Por eso $\pi_1(S^1)=\mathbb Z$ vale también para el anillo y para el plano sin un punto, y el grupo libre del primer laboratorio es el de la figura ocho (con dos agujeros) y, en general, de un ramo (*wedge*) de $k$ círculos.

## Complejos de cadenas y la homología como funtor, en una mirada

$\pi_1$ solo ve lazos. La esfera tiene un hueco que ningún lazo detecta. La **homología** (*homology*) cuenta huecos de cada dimensión con álgebra lineal. Un **complejo simplicial** (*simplicial complex*) finito es un conjunto de vértices ordenados con una familia de subconjuntos no vacíos, los **símplices** (*simplices*), cerrada bajo subconjuntos no vacíos y con cada $\{v\}$: vértices, aristas, triángulos, tetraedros. Sea $C_n$ el grupo abeliano libre sobre los símplices de dimensión $n$, escritos $[v_0\dots v_n]$ en orden creciente, y el **borde** (*boundary*), con $C_{-1}=0$ y $\partial_0=0$,

$$
\begin{gathered}\partial_n[v_0\dots v_n]\\ =\sum_{i=0}^{n}(-1)^i\,[v_0\dots\widehat{v_i}\dots v_n],\end{gathered}\tag{12.5}
$$

donde el sombrero quita ese vértice. Para una arista, $\partial[v_0v_1]=v_1-v_0$; para un triángulo, $\partial[v_0v_1v_2]=[v_1v_2]-[v_0v_2]+[v_0v_1]$.

**Teorema 12.21** (el borde de un borde es cero). $\partial_{n}\circ\partial_{n+1}=0$.

**Demostración · [Teorema 12.21](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-dd).** En $\partial\partial[v_0\dots v_{n+1}]$ cada cara que quita $v_i$ y $v_j$, con $i<j$, aparece dos veces. Quitando primero $v_j$ (signo $(-1)^j$) y después $v_i$, cuya posición sigue siendo $i$ (signo $(-1)^i$), da $(-1)^{i+j}$. Quitando primero $v_i$ (signo $(-1)^i$) y después $v_j$, que ahora está en la posición $j-1$, da $(-1)^{i+j-1}$. Se cancelan. $\blacksquare$

∎

Un **complejo de cadenas** (*chain complex*) es una sucesión de grupos abelianos $C_n$ y homomorfismos $\partial_n:C_n\to C_{n-1}$ con $\partial\partial=0$. Una **aplicación de cadenas** (*chain map*) $\varphi:C\to C'$ es una familia $\varphi_n$ con $\partial'\varphi_n=\varphi_{n-1}\partial$. Forman una categoría $\mathbf{Ch}$. Los **ciclos** (*cycles*) $Z_n=\ker\partial_n$ contienen a los **bordes** $B_n=\operatorname{im}\partial_{n+1}$, por [Teorema 12.21](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-dd), y la homología es el cociente $H_n=Z_n/B_n$: ciclos que no encierran nada relleno.

**Proposición 12.22** (la homología es un funtor). Para cada $n$, $H_n:\mathbf{Ch}\to\mathbf{Ab}$ es un funtor.

**Demostración · [Proposición 12.22](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-hn).** Sea $\varphi$ una aplicación de cadenas. Si $\partial z=0$, $\partial'\varphi z=\varphi\partial z=0$: ciclos a ciclos. Si $z=\partial c$, $\varphi z=\partial'\varphi c$: bordes a bordes. Entonces $H_n\varphi[z]=[\varphi z]$ está bien definido y es un homomorfismo. Claramente $H_n\operatorname{id}=\operatorname{id}$ y $H_n(\psi\varphi)[z]=[\psi\varphi z]=H_n\psi(H_n\varphi[z])$. $\blacksquare$

∎

Las funciones entre complejos que importan son las **simpliciales** (*simplicial*): mandan vértices a vértices y cada símplice a un símplice. Si además respetan el orden de los vértices, definen $\varphi_\#[v_0\dots v_n]=[f(v_0)\dots f(v_n)]$ si no hay repetidos y $0$ si los hay.

**Proposición 12.23** (inducen aplicaciones de cadenas). $\partial\varphi_\#=\varphi_\#\partial$.

**Demostración · [Proposición 12.23](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-simplicial).** Si $f$ es inyectiva en el símplice, los dos lados son la misma suma término a término. Si no, como $f$ respeta el orden, los repetidos son vecinos, y $\varphi_\#\sigma=0$. Si $f(v_i)=f(v_{i+1})$ es la única coincidencia, en $\varphi_\#\partial\sigma$ sobreviven solo la cara que omite $v_i$ y la que omite $v_{i+1}$, que van al mismo símplice con signos $(-1)^i$ y $(-1)^{i+1}$: suman $0$. Con dos o más coincidencias, toda cara conserva alguna y todo término es $0$. $\blacksquare$

∎

El rango de $H_n$ es el **número de Betti** (*Betti number*) $b_n$. Con coeficientes racionales es pura álgebra lineal: $b_n=\dim C_n-\operatorname{rg}\partial_n-\operatorname{rg}\partial_{n+1}$. Dos triángulos huecos que comparten un lado tienen $4$ vértices y $5$ aristas, $\operatorname{rg}\partial_1=3$ y ningún triángulo, así que $b_0=1$ y $b_1=2$. Al llenar uno de ellos, $\operatorname{rg}\partial_2=1$ y $b_1=1$.

*Diagrama: **Números de Betti de complejos pequeños.** Seis dibujos con $(b_0,b_1,b_2)$: triángulo hueco $(1,1,0)$, lleno $(1,0,0)$, dos huecos con un lado común $(1,2,0)$, uno lleno $(1,1,0)$, tetraedro hueco $(1,0,1)$ y toro de $7$ vértices $(1,2,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-diagrama-10))

> **Laboratorio interactivo: La homología de un complejo pequeño: elige triángulos y aristas y mira los ciclos que no son bordes**
>
> Elige una plantilla y toca aristas o triángulos para quitarlos o ponerlos (poner un triángulo pone sus lados). La lectura calcula las matrices $\partial_1,\partial_2$, comprueba que su producto es cero y da $b_0,b_1,b_2$. El selector muestra, uno a uno, ciclos que generan $H_1$, resaltados en el dibujo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#12-lab-5

Con coeficientes enteros aparece la **torsión** (*torsion*): en $\mathbb{RP}^2$, $H_1=\mathbb Z/2$, que desaparece sobre $\mathbb Q$. Hay un puente con lo anterior (teorema de Hurewicz en grado $1$): para un espacio conexo por caminos, $H_1$ es la [abelianización](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) (*abelianization*) de $\pi_1$. Por eso el toro tiene $b_1=2$ y el plano proyectivo $b_1=0$. Para un espacio cualquiera se usa la homología singular, con símplices $\Delta^n\to X$, que se demuestra invariante por homotopía y coincide con la simplicial en los complejos ([Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html), capítulo 2). Con ella, $H_{n-1}(S^{n-1})=\mathbb Z$ para $n\ge2$ y $H_{n-1}(D^n)=0$, y el argumento de Brouwer vale en toda dimensión. En dimensión 2 o menos, la característica de Euler (*Euler characteristic*) $\chi=V-E+F$ es $b_0-b_1+b_2$.

> **En la práctica.** **Análisis topológico de datos.** Dada una nube de puntos, se conectan los que están a distancia menor que $\varepsilon$, se rellena cada símplice cuyos vértices estén todos conectados (**complejo de Vietoris-Rips**, *Vietoris–Rips complex*) y se calcula la homología al variar $\varepsilon$: los huecos que persisten mucho tiempo son señal y los fugaces, ruido (**homología persistente**, *persistent homology*). Las inclusiones entre complejos inducen aplicaciones de cadenas, así que persistencia es, literalmente, funtorialidad. GUDHI (*Geometry Understanding in Higher Dimensions*, [sitio](https://gudhi.inria.fr/)) la implementa en C++ y Python, y [Ripser](https://github.com/Ripser/ripser) la calcula para nubes de puntos. En los asistentes de demostración, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/AlgebraicTopology/FundamentalGroupoid/Basic.html) define `FundamentalGroupoid` y el levantamiento de caminos ([`IsCoveringMap.liftPath`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Homotopy/Lifting.html)).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Demuestra que si $X\subseteq\mathbb R^n$ es **estrellado** (*star-shaped*) respecto de $c$ (todo segmento de $c$ a un punto de $X$ está en $X$), entonces $\pi_1(X,c)$ es trivial.

**Pista.** Deforma cada lazo hacia $c$ por segmentos.

**Solución.** Para un lazo $\alpha$ en $c$, $H(s,t)=(1-t)\alpha(s)+tc$ está en $X$ porque es un punto del segmento de $c$ a $\alpha(s)$. Vale $\alpha$ en $t=0$, $c$ en $t=1$ y $c$ en $s=0,1$. Luego $[\alpha]=[c_c]$.

**Ejercicio 12.2** ★☆☆. Calcula $(b_0,b_1,b_2)$ para un cuadrado con sus cuatro lados y una diagonal (a) sin triángulos y (b) con un triángulo lleno.

**Pista.** Cuenta $V$, $E$ y los rangos; $\operatorname{rg}\partial_1=V-b_0$.

**Solución.** $V=4$, $E=5$, conexo, $\operatorname{rg}\partial_1=3$. Sin triángulos, $b_1=5-3=2$: $(1,2,0)$. Con uno, $\operatorname{rg}\partial_2=1$ y $b_1=1$: $(1,1,0)$.

**Ejercicio 12.3** ★★☆. Con el funtor $\pi_0:\mathbf{Top}\to\mathbf{Set}$ (componentes conexas por caminos), demuestra que no hay retracción de $[0,1]$ sobre $\{0,1\}$ y deduce el teorema del punto fijo en $[0,1]$.

**Pista.** Si $f(x)\ne x$ siempre, define $r(x)=0$ o $1$ según el signo de $x-f(x)$.

**Solución.** Una retracción daría $\pi_0r\circ\pi_0i=\operatorname{id}$ en un conjunto de dos elementos que pasa por $\pi_0[0,1]$, de un elemento: imposible. Si $f$ no tiene punto fijo, $r(x)=1$ si $x>f(x)$ y $0$ si $x<f(x)$ es continua (el signo de una continua sin ceros es localmente constante), $r(0)=0$ porque $f(0)>0$ y $r(1)=1$ porque $f(1)<1$: sería una retracción.

**Ejercicio 12.4** ★★☆. Demuestra que $\pi_1(X\times Y,(x_0,y_0))\cong\pi_1(X,x_0)\times\pi_1(Y,y_0)$, y deduce $\pi_1(S^1\times S^1)\cong\mathbb Z^2$.

**Pista.** Una función hacia un producto es continua si y solo si lo son sus componentes. Usa las proyecciones.

**Solución.** Toma $\Phi=\langle(\mathrm{pr}_1)_*,(\mathrm{pr}_2)_*\rangle$, que es homomorfismo por ser la flecha al producto de grupos. Sobreyectiva: dados lazos $\alpha,\beta$, $s\mapsto(\alpha(s),\beta(s))$ es un lazo. Inyectiva: si $H_1,H_2$ contraen las dos componentes, $(H_1,H_2)$ contrae el lazo. Con $X=Y=S^1$, [Teorema 12.13](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-circulo) da $\mathbb Z^2$.

**Ejercicio 12.5** ★★☆. Sea $f_n(z)=z^n$ en $S^1$. Calcula $(f_n)_*$ en $\pi_1(S^1,1)\cong\mathbb Z$ y deduce que $f_2$ no es homótopa a $\operatorname{id}$.

**Pista.** Levanta $f_n\circ\omega_1$.

**Solución.** $f_n\circ\omega_1(s)=p(ns)$, de grado $n$; así $(f_n)_*$ multiplica por $n$. Las funciones $f_2$ e $\operatorname{id}$ fijan $1$. Si $H$ fuera una homotopía de una a otra, los puntos $H(1,t)$ forman un lazo $\mu$, y la naturalidad de [Teorema 12.19](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-natural) dice que $(f_2)_*$ y $\operatorname{id}$ difieren por conjugación con $[\mu]$. Como $\mathbb Z$ es abeliano, $(f_2)_*=\operatorname{id}$, pero $2\ne1$.

**Ejercicio 12.6** ★★☆. El plano proyectivo tiene $\pi_1=\mathbb Z/2$. ¿Existe una retracción de $\mathbb{RP}^2$ sobre el círculo que es la imagen del borde del disco?

**Pista.** ¿Cuántos homomorfismos hay de $\mathbb Z/2$ a $\mathbb Z$?

**Solución.** No: $\operatorname{id}_{\mathbb Z}=r_*i_*$ pasaría por $\mathbb Z/2$, y el único homomorfismo $\mathbb Z/2\to\mathbb Z$ es cero, así que la composición sería cero.

**Ejercicio 12.7** ★★★. Demuestra que todo polinomio $P(z)=z^n+a_{n-1}z^{n-1}+\dots+a_0$ con $n\ge1$ tiene una raíz compleja.

**Pista.** Si no la tuviera, considera los lazos $s\mapsto P(Re^{2\pi is})/|P(Re^{2\pi is})|$ y compara $R=0$ con $R$ enorme.

**Solución.** Sin raíces, $\gamma_R(s)=P(Rp(s))/|P(Rp(s))|$ es continua en $(s,R)$, así que al levantar esa función de $(s,R)$ con [Teorema 12.12](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-homotopias) (reescalando el cuadrado) el número $\tilde\gamma_R(1)-\tilde\gamma_R(0)$ es continuo y entero en $R$, luego constante. Para $R=0$ es constante: grado $0$. Para $R>1+\sum|a_k|$, $P_t(z)=z^n+t(a_{n-1}z^{n-1}+\dots+a_0)$ no se anula en $|z|=R$ para $t\in[0,1]$, porque $|z^n|=R^n>\sum|a_k|R^{n-1}\ge t\,|\sum a_kz^k|$. Deformando $t$ de $1$ a $0$, el grado es el de $z^n$, que es $n$. Luego $n=0$: contradicción.

**Ejercicio 12.8** ★★★. Usa van Kampen para calcular $\pi_1$ de un disco con su borde pegado a un círculo dando $m$ vueltas, y verifica que $H_1=\mathbb Z/m$ sobre $\mathbb Z$.

**Pista.** $U$ es el espacio menos el centro del disco; $V$, un disco interior.

**Solución.** $U$ se deforma al círculo ($\pi_1=\mathbb Z=\langle a\rangle$), $V$ es contraíble y $U\cap V$ es un anillo con generador que va a $a^m$ en $U$ y a $1$ en $V$. Por [Teorema 12.16](https://aaramirez.github.io/mate-teoria-de-categorias/12-topologia-algebraica.html#cat12-vk), $\pi_1=\langle a\mid a^m\rangle=\mathbb Z/m$. Como ya es abeliano, su abelianización es $\mathbb Z/m=H_1$.

## Con la IA

### Prompt para la IA: Sé mi contraejemplo de van Kampen

```
Voy a proponer una descomposición de un espacio en dos abiertos. Comprueba conmigo, una por una, las hipótesis de Seifert-van Kampen (abiertos, conexos por caminos, intersección conexa por caminos) y, si alguna falla, muéstrame con un grupo concreto qué resultado falso saldría.
```

### Prompt para la IA: Revisa mi cálculo de homología

```
Te daré un complejo simplicial pequeño con sus vértices ordenados. Yo escribiré las matrices de borde y los rangos; corrige signos y rangos, y pídeme que encuentre un ciclo que no sea borde antes de decirme cuál es.
```

## La idea clave

Un funtor de espacios a grupos convierte un problema de topología en uno de álgebra, y lo que el álgebra prohíbe, la topología también. La retracción del disco muere porque $\mathbb Z\to0\to\mathbb Z$ no puede ser la identidad. **Para demostrar que algo no existe entre espacios, basta un funtor y un diagrama que no pueda existir entre grupos.**

## Pruébate

### Pruébate

- **¿En qué orden se recorren los caminos de $\alpha\cdot\beta$?**
  Respuesta: Primero $\alpha$ y después $\beta$; en el grupoide se escribe $[\beta]\circ[\alpha]$.
- **¿Qué hace que $\pi_1(S^1)$ sea $\mathbb Z$ y no solo un invariante vago?**
  Respuesta: Levantar a la recta: el extremo del levantamiento es un entero que no cambia al deformar.
- **¿Qué parte de la demostración usa el número de Lebesgue?**
  Respuesta: Partir el intervalo o el cuadrado en trozos que caigan en un arco con hojas.
- **¿Por qué un disco no se retrae sobre su borde?**
  Respuesta: Porque $\operatorname{id}_{\mathbb Z}$ pasaría por el grupo trivial.
- **¿Qué pide van Kampen de la intersección?**
  Respuesta: Que sea conexa por caminos (o usar grupoides con un punto base por componente).
- **¿Qué es $H_n$?**
  Respuesta: Ciclos de dimensión $n$ módulo bordes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un espacio de cubrimiento en general y cómo generaliza la recta sobre el círculo?
   Pista: busca «covering space fundamental group classification».
2. ¿Qué son los grupos de homotopía superiores $\pi_n$ y por qué cuesta tanto calcularlos para las esferas?
   Pista: busca «homotopy groups of spheres».
3. ¿Cómo se demuestra la parte difícil de van Kampen?
   Pista: busca «Seifert van Kampen proof subdivision of the square».
4. ¿Qué es un complejo CW (*closure-finite, weak topology*: un espacio armado pegando celdas) y por qué calcula grupos fundamentales?
   Pista: busca «CW complex presentation complex».
5. ¿Qué es un código de barras y por qué cambia poco cuando los datos cambian poco?
   Pista: busca «persistence barcode stability».

## Para saber más

### Para saber más

- [Algebraic Topology, de Allen Hatcher](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) · libro completo de acceso libre; el capítulo 1 es el grupo fundamental y el 2 la homología, en inglés
- [Fundamental group](https://en.wikipedia.org/wiki/Fundamental_group) · definición, ejemplos y el círculo, en inglés
- [Seifert-van Kampen theorem](https://en.wikipedia.org/wiki/Seifert%E2%80%93Van_Kampen_theorem) · el enunciado con grupos y con grupoides, en inglés
- [Fundamental groupoid](https://ncatlab.org/nlab/show/fundamental+groupoid) · en el nLab, en inglés
- [Winding number](https://en.wikipedia.org/wiki/Winding_number) · definiciones por levantamiento, integral y algoritmos, en inglés
- [Brouwer fixed-point theorem](https://en.wikipedia.org/wiki/Brouwer_fixed-point_theorem) · pruebas y consecuencias, en inglés
- [Chain complex](https://en.wikipedia.org/wiki/Chain_complex) · complejos de cadenas y aplicaciones, en inglés
- [GUDHI](https://gudhi.inria.fr/) · biblioteca de análisis topológico de datos, en inglés
- [Ripser](https://github.com/Ripser/ripser) · homología persistente de nubes de puntos, en inglés
