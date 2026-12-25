---
titulo: "Funtores representables y el lema de Yoneda"
curso: "Teoría de categorías"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funtores representables y el lema de Yoneda

*Un objeto se conoce por las flechas que llegan a él. Este capítulo lo vuelve teorema: las transformaciones naturales que salen de un funtor Hom(A, −) hacia un funtor F son exactamente los elementos de F(A). La demostración cabe en media página y sus consecuencias ocupan buena parte de la matemática: la inmersión de Yoneda, el teorema de Cayley, las propiedades universales como representabilidad y las codificaciones con funciones de los lenguajes de programación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html) cada objeto $A$ de una categoría dio dos funtores a $\mathbf{Set}$: $\operatorname{Hom}(A,-)$, que mira hacia fuera, y $\operatorname{Hom}(-,A)$, que mira hacia $A$. Este capítulo pregunta qué se pierde y qué se conserva al cambiar un objeto por lo que se ve de él. La respuesta es que no se pierde nada, y lo dice el **lema de Yoneda** (*Yoneda lemma*). En todo el capítulo las categorías son **localmente pequeñas** (*locally small*: entre dos objetos las flechas forman un conjunto; [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)) y las transformaciones naturales son las del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html).

## Funtores representables y elementos universales

> **Imagínalo así.** Para saber quién es una persona de un barrio puedes pedirle el documento, o puedes preguntar a cada vecino cómo se relaciona con ella: quién la llama, quién le lleva el pan, por dónde se llega a su casa. Si dos «personas» reciben exactamente las mismas respuestas, y las respuestas encajan entre sí del mismo modo, son la misma. Un funtor representable es una colección de respuestas que alguien concreto explica por completo.

**Definición 7.1** (funtor representable). Un funtor $F:\mathcal C\to\mathbf{Set}$ es **representable** (*representable functor*) si hay un objeto $A$ y un isomorfismo natural $F\cong\operatorname{Hom}(A,-)$; se dice que $A$ **representa** a $F$. Un funtor contravariante $G:\mathcal C^{op}\to\mathbf{Set}$ es representable si $G\cong\operatorname{Hom}(-,A)$ para algún $A$.

La definición pide un isomorfismo natural, que son muchas biyecciones a la vez. Hay una forma de decirlo con un solo elemento.

**Definición 7.2** (elemento universal). Sea $F:\mathcal C\to\mathbf{Set}$. Un **elemento universal** (*universal element*) de $F$ es un par $(A,u)$ con $u\in F(A)$ tal que para todo objeto $B$ y todo $y\in F(B)$ existe **una única** flecha $f:A\to B$ con $F(f)(u)=y$. Para $G:\mathcal C^{op}\to\mathbf{Set}$ se pide una única $f:B\to A$ con $G(f)(u)=y$.

**Proposición 7.3** (representar es tener un elemento universal). $F:\mathcal C\to\mathbf{Set}$ es representado por $A$ si y solo si hay un elemento universal $(A,u)$.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal).** (⇒) Sea $\tau:\operatorname{Hom}(A,-)\Rightarrow F$ un isomorfismo natural y $u=\tau_A(\operatorname{id}_A)$. Para $f:A\to B$, el cuadrado de naturalidad de $\tau$ en $f$, aplicado a $\operatorname{id}_A$, dice $\tau_B(f\circ\operatorname{id}_A)=F(f)(\tau_A(\operatorname{id}_A))$, es decir, $\tau_B(f)=F(f)(u)$. Como $\tau_B$ es biyección, cada $y\in F(B)$ es $F(f)(u)$ para una sola $f$: $(A,u)$ es universal.

(⇐) Dado $(A,u)$ universal, se define $\alpha_B:\operatorname{Hom}(A,B)\to F(B)$ por $\alpha_B(f)=F(f)(u)$. Cada $\alpha_B$ es biyección, por la universalidad. Es natural: para $m:B\to C$, $\alpha_C(m\circ f)=F(m\circ f)(u)=F(m)(F(f)(u))=F(m)(\alpha_B(f))$. $\blacksquare$

∎

**Proposición 7.4** (el representante es único salvo único isomorfismo). Si $(A,u)$ y $(A',u')$ son elementos universales de $F$, hay un único isomorfismo $\varphi:A\to A'$ con $F(\varphi)(u)=u'$.

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-unico).** Por universalidad de $u$ hay una única $\varphi:A\to A'$ con $F(\varphi)(u)=u'$, y por la de $u'$ una única $\psi:A'\to A$ con $F(\psi)(u')=u$. Entonces $F(\psi\circ\varphi)(u)=F(\psi)(u')=u=F(\operatorname{id}_A)(u)$, y la unicidad de la universalidad da $\psi\circ\varphi=\operatorname{id}_A$. Igual, $\varphi\circ\psi=\operatorname{id}_{A'}$. La unicidad de $\varphi$ ya estaba. $\blacksquare$

∎

*Diagrama: **Elemento universal.** Arriba, el objeto $A$ con su elemento $u\in F(A)$ y un objeto $B$ con $y\in F(B)$; la única flecha $f:A\to B$, con guiones, cumple $F(f)(u)=y$. Abajo, la misma frase como biyección: las flechas $A\to B$ y los elementos de $F(B)$ se emparejan, $f\leftrightarrow F(f)(u)$, y la identidad de $A$ corresponde a $u$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-1))

**Ejemplo 7.5** (un funtor sobre los divisores de 12). En $\operatorname{Div}(12)$ (hay flecha $a\to b$ si $a\mid b$) define $F(d)=\{\bullet\}$ si $4\mid d$ y $F(d)=\varnothing$ si no. Si $a\mid b$ y $4\mid a$, entonces $4\mid b$, así que hay función $F(a)\to F(b)$ y $F$ es funtor. El par $(4,\bullet)$ es universal: $F(d)$ tiene un elemento exactamente cuando hay una (única) flecha $4\to d$. Así $F\cong\operatorname{Hom}(4,-)$. En cambio, con $F'(d)=\{\bullet\}$ si $4\mid d$ o $6\mid d$ no hay representante: tendría que ser un $a$ con $F'(a)\neq\varnothing$ que divida a todos los demás de ese tipo, y $4$ y $6$ no se dividen entre sí.

**Observación 7.6** (La galería). **$\operatorname{Div}(12)$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): los divisores $1,2,3,4,6,12$ con una flecha $a\to b$ cuando $a\mid b$. Un orden es una categoría donde cada $\operatorname{Hom}$ tiene a lo más un elemento.

## El lema de Yoneda: Nat(Hom(A, −), F) ≅ F(A), con demostración completa

La proposición anterior usó solo una mitad de una idea más fuerte: una transformación natural que sale de $\operatorname{Hom}(A,-)$, sea o no un isomorfismo, está decidida por lo que hace con la identidad.

> **Imagínalo así.** Una fotocopiadora de sellos que solo sabe «copiar fielmente» queda decidida por el primer sello que le das: todos los demás son copias. Aquí el primer sello es $\operatorname{id}_A$ y «copiar fielmente» es la naturalidad.

Escribe $\operatorname{Nat}(P,Q)$ para el conjunto de transformaciones naturales $P\Rightarrow Q$.

**Teorema 7.7** (lema de Yoneda). Sean $\mathcal C$ localmente pequeña, $A$ un objeto y $F:\mathcal C\to\mathbf{Set}$ un funtor. La función

$$
\begin{gathered}\Phi:\operatorname{Nat}(\operatorname{Hom}(A,-),F)\\ \to F(A),\\ \Phi(\alpha)=\alpha_A(\operatorname{id}_A),\end{gathered}\tag{7.1}
$$

es una biyección, natural en $A$ y en $F$. Su inversa $\Psi$ envía $x\in F(A)$ a la transformación $\alpha^x$ con

$$
\alpha^x_B(f)=F(f)(x).\tag{7.2}
$$

para cada $f:A\to B$.

La idea: un $\alpha$ natural no tiene libertad. Para calcular $\alpha_B(f)$, escribe $f=f\circ\operatorname{id}_A$ y empuja la identidad a través del cuadrado de naturalidad.

*Diagrama: **El cuadrado que demuestra el lema.** Arriba, $\operatorname{Hom}(A,A)$ y $\operatorname{Hom}(A,B)$ unidos por «componer con $f$»; abajo, $F(A)$ y $F(B)$ unidos por $F(f)$; las verticales son $\alpha_A$ y $\alpha_B$. Persiguiendo $\operatorname{id}_A$ por los dos caminos: por arriba se llega a $f$ y luego a $\alpha_B(f)$; por abajo, a $\alpha_A(\operatorname{id}_A)=x$ y luego a $F(f)(x)$. Como el cuadrado conmuta, $\alpha_B(f)=F(f)(x)$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-2))

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda).** **1. $\Psi(x)=\alpha^x$ es natural.** Para $m:B\to C$ hay que ver que $\alpha^x_C\circ\operatorname{Hom}(A,m)=F(m)\circ\alpha^x_B$. Sea $f\in\operatorname{Hom}(A,B)$. A la izquierda, $\alpha^x_C(m\circ f)=F(m\circ f)(x)$. A la derecha, $F(m)(\alpha^x_B(f))=F(m)(F(f)(x))$. Son iguales porque $F$ conserva la composición.

**2. $\Phi\circ\Psi=\operatorname{id}$.** $\Phi(\alpha^x)=\alpha^x_A(\operatorname{id}_A)=F(\operatorname{id}_A)(x)=x$, porque $F$ conserva identidades.

**3. $\Psi\circ\Phi=\operatorname{id}$.** Sea $\alpha$ natural y $x=\alpha_A(\operatorname{id}_A)$. Para $f:A\to B$, la naturalidad de $\alpha$ en $f$ evaluada en $\operatorname{id}_A$ da

$$
\begin{aligned}&\alpha_B(f)\\&=\alpha_B(f\circ\operatorname{id}_A)\\&=F(f)(\alpha_A(\operatorname{id}_A))\\&=F(f)(x)\\&=\alpha^x_B(f).\end{aligned}\tag{7.3}
$$

Vale para todo $B$ y toda $f$, así que $\alpha=\alpha^x$.

**4. Tamaño.** $\operatorname{Nat}(\operatorname{Hom}(A,-),F)$ se define como familias indexadas por todos los objetos, que en principio podrían no formar un conjunto. Los pasos 1 a 3 lo ponen en biyección con $F(A)$, que sí lo es. $\blacksquare$

∎

*Diagrama: **Cómo se demuestra Yoneda, paso a paso.** Flujo de seis pasos: elegir $x\in F(A)$ y definir $\alpha^x_B(f)=F(f)(x)$; comprobar que es natural; evaluar en la identidad para ver que se recupera $x$; partir de un $\alpha$ cualquiera y usar la naturalidad en $f$ sobre $\operatorname{id}_A$ para ver que $\alpha=\alpha^{x}$; y comprobar la naturalidad de la biyección en $A$ y en $F$. Bajo cada paso, qué propiedad usa.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-3))

«Natural en $A$ y en $F$» quiere decir que la biyección no depende de elecciones: conmuta con cualquier cambio de objeto y de funtor.

**Teorema 7.8** (la biyección es natural). Sean $a:A\to A'$ una flecha y $\theta:F\Rightarrow G$ una transformación natural. Si $a^*:\operatorname{Hom}(A',-)\Rightarrow\operatorname{Hom}(A,-)$ es $k\mapsto k\circ a$, entonces

$$
\begin{aligned}&\Phi_{A'}(\alpha\circ a^*)\\&\quad=F(a)\big(\Phi_A(\alpha)\big),\\&\Phi_G(\theta\circ\alpha)\\&\quad=\theta_A\big(\Phi_F(\alpha)\big).\end{aligned}\tag{7.4}
$$

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-natural).** $a^*$ es natural porque componer por delante y por detrás conmuta: $(m\circ k)\circ a=m\circ(k\circ a)$. **En $A$:** $\Phi_{A'}(\alpha\circ a^*)=\alpha_{A'}(\operatorname{id}_{A'}\circ a)=\alpha_{A'}(a)$, y por [(7.3)](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#eq:cat07-clave) esto es $F(a)(\Phi_A(\alpha))$. **En $F$:** $\Phi_G(\theta\circ\alpha)=(\theta\circ\alpha)_A(\operatorname{id}_A)=\theta_A(\alpha_A(\operatorname{id}_A))=\theta_A(\Phi_F(\alpha))$. Como $\Phi$ es biyección, los dos cuadrados conmutan también para $\Psi$. $\blacksquare$

∎

*Diagrama: **Las dos naturalidades.** Arriba, cambiar de objeto con $a:A\to A'$: arriba van $\operatorname{Nat}(\operatorname{Hom}(A,-),F)$ y $\operatorname{Nat}(\operatorname{Hom}(A',-),F)$, unidos por «precomponer con $a^*$»; abajo, $F(A)$ y $F(A')$ unidos por $F(a)$. Abajo, cambiar de funtor con $\theta:F\Rightarrow G$: arriba, «componer con $\theta$»; abajo, $\theta_A$. En los dos, las verticales son $\Phi$ y los cuadrados conmutan.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-4))

**Observación 7.9** (La galería). **El triángulo $\mathcal T$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): objetos $A,B,C$ con $f:A\to B$, $g:B\to C$ y $h=g\circ f$. **El funtor de prueba** $F:\mathcal T\to\mathbf{Set}$ (entra aquí): $F(A)=\{1,2\}$, $F(B)=\{p,q,r\}$, $F(C)=\{u,v\}$, con $Ff:1\mapsto p,\;2\mapsto q$ y $Fg:p\mapsto u,\;q\mapsto u,\;r\mapsto v$. Por lo tanto $Fh$ manda $1$ y $2$ a $u$.

**Ejemplo 7.10** (contar en el triángulo). En $\mathcal T$, $\operatorname{Hom}(A,A)=\{\operatorname{id}_A\}$, $\operatorname{Hom}(A,B)=\{f\}$ y $\operatorname{Hom}(A,C)=\{h\}$. Con $x=1\in F(A)$ la transformación $\alpha^1$ es $\alpha_A(\operatorname{id}_A)=1$, $\alpha_B(f)=p$, $\alpha_C(h)=u$. Hay $2=\lvert F(A)\rvert$ transformaciones, una por cada $x$. Con $X=B$ hay $3$ y con $X=C$ hay $2$. Las tres cifras salen de probar todas las familias posibles, una a una, sin usar el teorema.

*Diagrama: **Todas las transformaciones del funtor de prueba.** Tres tablas, una por cada objeto de partida $X=A,B,C$. Cada columna es un elemento $x\in F(X)$ y sus filas dan los valores de $\alpha^x$ en cada flecha que sale de $X$: con $X=A$ hay 2 columnas, con $X=B$ hay 3 y con $X=C$ hay 2. La primera fila, la identidad, repite $x$: es la biyección del lema.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-5))

> **Laboratorio interactivo: Yoneda en una categoría finita: elige el funtor y un elemento, y mira la única transformación natural que genera**
>
> Elige el funtor (arranca en el de prueba de la galería), el objeto $X$ y un elemento $x\in F(X)$. La lectura da las componentes forzadas y cuenta, probando todas las familias, cuántas transformaciones $\operatorname{Hom}(X,-)\Rightarrow F$ hay. Cambia a mano cualquier valor de la tabla: la naturalidad se rompe, las flechas que no conmutan se pintan, y el botón «Forzar desde $x$» repara. Prueba a cambiar la fila de la identidad y repara después: estás eligiendo otro elemento.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-1

**Corolario 7.11** (la forma contravariante). Para $G:\mathcal C^{op}\to\mathbf{Set}$ y un objeto $A$ hay una biyección natural $\operatorname{Nat}(\operatorname{Hom}(-,A),G)\cong G(A)$, $\alpha\mapsto\alpha_A(\operatorname{id}_A)$, con inversa $x\mapsto\alpha^x$, donde $\alpha^x_B(f)=G(f)(x)$ para $f:B\to A$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-contra).** En $\mathcal C^{op}$ las flechas $A\to B$ son las flechas $B\to A$ de $\mathcal C$, así que $\operatorname{Hom}_{\mathcal C^{op}}(A,-)=\operatorname{Hom}_{\mathcal C}(-,A)$. Aplica el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) a $\mathcal C^{op}$ y al funtor $G$. $\blacksquare$

∎

## La inmersión de Yoneda es plena y fiel

Cada objeto $A$ da un funtor $\operatorname{Hom}(-,A)$, y cada flecha $m:A\to B$ da una transformación natural $m_*:\operatorname{Hom}(-,A)\Rightarrow\operatorname{Hom}(-,B)$, con $m_{*,X}(k)=m\circ k$. Así se forma la **inmersión de Yoneda** (*Yoneda embedding*)

$$
\begin{gathered}y:\mathcal C\to[\mathcal C^{op},\mathbf{Set}],\\ y(A)=\operatorname{Hom}(-,A),\\ y(m)=m_*.\end{gathered}\tag{7.5}
$$

Es covariante: $y(n\circ m)=y(n)\circ y(m)$. Con $\mathcal C$ pequeña, $[\mathcal C^{op},\mathbf{Set}]$ es localmente pequeña; con $\mathcal C$ grande, lo que sigue se lee objeto por objeto. La otra versión, $A\mapsto\operatorname{Hom}(A,-)$, es **contravariante**: $\mathcal C^{op}\to[\mathcal C,\mathbf{Set}]$.

**Teorema 7.12** (plena y fiel). Para todos los objetos $A,B$, la función $m\mapsto y(m)$ de $\operatorname{Hom}(A,B)$ a $\operatorname{Nat}(y(A),y(B))$ es biyectiva: $y$ es **plena** (*full*: toda flecha entre imágenes viene de una de $\mathcal C$) y **fiel** (*faithful*: flechas distintas tienen imágenes distintas), en el sentido del [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html).

**Demostración · [Teorema 7.12](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-plena).** Aplica el [Corolario 7.11](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-contra) con $G=\operatorname{Hom}(-,B)$: $\operatorname{Nat}(y(A),y(B))\cong\operatorname{Hom}(A,B)$. La inversa manda $m\in\operatorname{Hom}(A,B)$ a la transformación con componentes $\alpha_X(k)=G(k)(m)=m\circ k$, que es exactamente $y(m)_X$. Luego $m\mapsto y(m)$ es esa biyección. $\blacksquare$

∎

**Corolario 7.13** (objetos con las mismas vistas son isomorfos). Si $\operatorname{Hom}(-,A)\cong\operatorname{Hom}(-,B)$ como funtores, entonces $A\cong B$. Si además $\tau$ es el isomorfismo, $\tau_A(\operatorname{id}_A):A\to B$ es el isomorfismo.

**Demostración · [Corolario 7.13](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-iso).** Sea $\tau$ con inversa $\sigma$. Por plenitud, $\tau=y(m)$ y $\sigma=y(n)$ con $m:A\to B$ y $n:B\to A$. Entonces $y(n\circ m)=\sigma\circ\tau=y(\operatorname{id}_A)$, y la fidelidad da $n\circ m=\operatorname{id}_A$; igual $m\circ n=\operatorname{id}_B$. Además $m=m\circ\operatorname{id}_A=y(m)_A(\operatorname{id}_A)=\tau_A(\operatorname{id}_A)$. $\blacksquare$

∎

*Diagrama: **La inmersión.** A la izquierda, $\mathcal C$ con dos objetos $A,B$ y una flecha $m$. A la derecha, el mundo de los funtores $\mathcal C^{op}\to\mathbf{Set}$, mucho mayor, donde $y(A)$ y $y(B)$ son dos puntos y $y(m)=m\circ-$ la flecha entre ellos. Los funtores representables forman una copia exacta de $\mathcal C$; los demás objetos de ese mundo (los demás funtores) no vienen de ningún objeto de $\mathcal C$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-6))

## Corolario: el teorema de Cayley de grupos, visto como Yoneda (Cayley está en Álgebra abstracta)

**Observación 7.14** (La galería). **$\mathbf BG$** (entra en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html)): un grupo $G$ visto como categoría con un solo objeto $\ast$ y una flecha por elemento, con composición el producto: $\operatorname{Hom}(\ast,\ast)=G$. **Los monoides de 3 elementos** $\{1,a,b\}$ (también del cap. 1) son lo mismo sin inversos: 11 tablas asociativas, 7 salvo isomorfismo.

El [teorema de Cayley](https://aaramirez.github.io/mate-algebra/04-grupo-simetrico.html) dice que todo grupo es un grupo de permutaciones. Aquí sale como un caso de la inmersión.

**Teorema 7.15** (Cayley, desde Yoneda). Sea $G$ un grupo y $\lambda_g:G\to G$, $\lambda_g(k)=gk$. Entonces $g\mapsto\lambda_g$ es un homomorfismo **inyectivo** de $G$ en el grupo de permutaciones de $G$, y su imagen son exactamente las permutaciones $\sigma$ tales que $\sigma(kh)=\sigma(k)h$ para todos $k,h$.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-cayley).** La inmersión $y:\mathbf BG\to[(\mathbf BG)^{op},\mathbf{Set}]$ tiene un solo objeto en el origen. $y(\ast)=\operatorname{Hom}(-,\ast)$ es el conjunto $G$, donde una flecha $h$ actúa por $k\mapsto k\circ h$ (producto **a la derecha**). $y(g)=g\circ-=\lambda_g$. Ser natural es $\lambda_g(kh)=\lambda_g(k)h$: la asociatividad. Como $y$ es funtor, $\lambda_{gg'}=\lambda_g\circ\lambda_{g'}$ y $\lambda_1=\operatorname{id}$; en particular $\lambda_g\circ\lambda_{g^{-1}}=\operatorname{id}$, así que cada $\lambda_g$ es permutación. Por el [Teorema 7.12](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-plena), $g\mapsto\lambda_g$ es biyección de $G$ sobre las transformaciones naturales $y(\ast)\Rightarrow y(\ast)$, es decir, las funciones $\sigma$ con $\sigma(kh)=\sigma(k)h$. $\blacksquare$

∎

**Cuida el lado.** El funtor covariante $\operatorname{Hom}(\ast,-):\mathbf BG\to\mathbf{Set}$ manda $g$ a $k\mapsto g\circ k$: es la **acción regular izquierda** (*left regular action*) de [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html). Sus transformaciones naturales, por [(7.2)](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#eq:cat07-psi), son $\alpha^x(k)=k\circ x$: las traslaciones **por la derecha**, y se componen al revés, $\alpha^x\circ\alpha^y=\alpha^{y\circ x}$. La contravariancia de $A\mapsto\operatorname{Hom}(A,-)$ es eso mismo. Con un monoide $M$ todo vale salvo que las $\lambda_g$ no tienen por qué ser permutaciones: $M$ se incrusta en las funciones $M\to M$.

*Diagrama: **Cayley con $\mathbb Z/3$.** Arriba, la tabla de la operación; debajo, la columna de cada elemento $g$ dibujada como una función $k\mapsto g+k$ con flechas entre tres puntos: la identidad, un giro y el giro contrario. Debajo, la condición de naturalidad $\sigma(k+h)=\sigma(k)+h$: de las 27 funciones de tres puntos en sí mismos la cumplen exactamente 3.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-7))

> **Laboratorio interactivo: Cayley con Yoneda: elige un grupo pequeño y un elemento, y mira la permutación que le toca**
>
> Elige $G$ entre $\mathbb Z/2$, $\mathbb Z/3$, $\mathbb Z/4$, $\mathbb Z/6$, $V_4$ y $S_3$ y toca un elemento $g$: se ve su fila en la tabla y la permutación $k\mapsto g\circ k$. La lectura comprueba la naturalidad $\sigma(k\circ h)=\sigma(k)\circ h$ en todos los pares y cuenta cuántas permutaciones de las posibles la cumplen. Cambia a «producto por la derecha», $k\mapsto k\circ g$, y prueba en $S_3$: ¿para qué $g$ sigue siendo natural?
>
> Fila r y columna c: el producto r∘c.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-2

## Determinar un objeto por sus elementos generalizados

Una flecha $X\to A$ se llama **elemento generalizado** (*generalized element*) de $A$ con etapa $X$ ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)). El funtor $\operatorname{Hom}(-,A)$ es la colección de todos ellos, con lo que les pasa al cambiar de etapa. El corolario anterior dice: **los elementos generalizados, con sus cambios de etapa, determinan $A$**. En $\mathbf{Set}$ basta una sola etapa, el terminal $1$, porque $\operatorname{Hom}(1,A)\cong A$ y la cantidad de elementos decide un conjunto salvo isomorfismo. En otros mundos una sola etapa puede no bastar: en $\mathbf{Grp}$ el terminal es el grupo trivial y solo tiene una flecha hacia cualquier grupo, así que no distingue nada.

**Teorema 7.16** (los elementos generalizados determinan el objeto). Si hay biyecciones $\tau_X:\operatorname{Hom}(X,A)\to\operatorname{Hom}(X,B)$ para todo $X$, **naturales en $X$** (es decir, $\tau_{X'}(k\circ m)=\tau_X(k)\circ m$ para $m:X'\to X$), entonces $A\cong B$.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-elementos).** Las $\tau_X$ forman un isomorfismo natural $\operatorname{Hom}(-,A)\cong\operatorname{Hom}(-,B)$. Aplica el [Corolario 7.13](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-iso). $\blacksquare$

∎

La palabra «naturales» no se puede quitar, y el laboratorio es la mejor manera de ver por qué.

> **Laboratorio interactivo: La vista desde los demás: reconstruye un objeto oculto solo con los conjuntos Hom(−, A)**
>
> La categoría está dibujada, pero uno de sus objetos está oculto. Para cada objeto $X$ se ven los elementos de $\operatorname{Hom}(X,?)$ con nombres anónimos, y para cada flecha $m:X'\to X$ la función «precomponer con $m$». Busca un objeto $X$ y un elemento de su conjunto que sea universal: que cada elemento de cada otro conjunto salga de él por una sola flecha. Ese $X$ es el objeto oculto. Cambia de categoría y prueba la de los gemelos.
>
> Elige un elemento t del conjunto Hom(X, ?) de algún objeto X: el laboratorio comprueba si es universal.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-3

**Ejemplo 7.17** (gemelos que no son el mismo). Sea la categoría con dos objetos $A,B$ donde cada $\operatorname{Hom}$ tiene **dos** flechas: $\operatorname{id}_A,z_A$ en $\operatorname{Hom}(A,A)$; $\operatorname{id}_B,z_B$ en $\operatorname{Hom}(B,B)$; $u,z_u$ de $A$ a $B$; $v,z_v$ de $B$ a $A$. Todo compuesto de dos flechas distintas de las identidades es la flecha $z$ de sus extremos; así $v\circ u=z_A$ y $u\circ v=z_B$. Es una categoría (la práctica lo comprueba) y $\lvert\operatorname{Hom}(X,A)\rvert=\lvert\operatorname{Hom}(X,B)\rvert=2$ para todo $X$. Pero $A\not\cong B$: ningún par de flechas compone la identidad. Las biyecciones existen; **naturales**, ninguna, porque $\operatorname{id}_A$ es universal en $\operatorname{Hom}(-,A)$ y ningún elemento de $\operatorname{Hom}(A,B)$ lo es en $\operatorname{Hom}(-,B)$.

*Diagrama: **Los gemelos.** Dos tablas, una para lo que se ve de $A$ y otra para lo que se ve de $B$: en cada etapa $X$ hay dos elementos, así que los números coinciden. Las acciones de precomponer no: en la de $A$ la identidad de $A$ llega a todo por una sola flecha; en la de $B$, lo mismo ocurre con la identidad de $B$, en el otro objeto. Contar no basta; hay que mirar cómo se mueven los elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-8))

## Propiedades universales como representabilidad

Una **propiedad universal** ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) es la afirmación de que cierto funtor es representable. Para el producto, sea $G(X)=\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$, un funtor contravariante.

**Proposición 7.18** (el producto es un representante). $P$ con $\pi_1:P\to A$, $\pi_2:P\to B$ es un producto de $A$ y $B$ si y solo si $(P,(\pi_1,\pi_2))$ es un elemento universal de $G$; en ese caso $\operatorname{Hom}(X,P)\cong\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$, natural en $X$.

**Demostración · [Proposición 7.18](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-producto).** Universalidad de $(\pi_1,\pi_2)$ dice: para todo $X$ y todo $(f,g)\in G(X)$ hay una única $h:X\to P$ con $G(h)(\pi_1,\pi_2)=(\pi_1\circ h,\pi_2\circ h)=(f,g)$. Eso es, palabra por palabra, la propiedad del producto. El isomorfismo es la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal) en su versión contravariante. $\blacksquare$

∎

De aquí sale la unicidad del producto sin trabajo: es la [Proposición 7.4](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-unico). El mismo molde sirve para lo demás:

| Construcción | Funtor que representa | Elemento universal |
|---|---|---|
| terminal $1$ | $X\mapsto\{\bullet\}$, contravariante | $\bullet$ |
| producto $A\times B$ | $X\mapsto\operatorname{Hom}(X,A)\times\operatorname{Hom}(X,B)$ | las proyecciones |
| coproducto $A+B$ | $X\mapsto\operatorname{Hom}(A,X)\times\operatorname{Hom}(B,X)$, covariante | las inclusiones |
| ecualizador de $f,g:A\to B$ | $X\mapsto\{k:X\to A\mid f\circ k=g\circ k\}$ | la flecha $e$ |

Los límites y colímites en general ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)) son representantes de funtores de conos.

**Observación 7.19** (La galería). **Los funtores a $\mathbf{Set}$** (entran en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): partes $\mathcal P$ (covariante, imagen directa) y $\mathcal P^{op}$ (contravariante, preimagen), el «opcional» $\operatorname{Opc}(X)=1+X$ y la lista. Junto a ellos, el olvidadizo $U:\mathbf{Grp}\to\mathbf{Set}$, que deja el conjunto de elementos.

> **Laboratorio interactivo: Representable o no: elige un funtor, apuesta por un objeto que lo represente y comprueba**
>
> El laboratorio propone funtores (partes, olvidadizos, constantes y otros). Elige un candidato de la lista, o «ninguno», y pulsa «Comprobar»: la lectura compara, objeto de prueba por objeto de prueba, $\lvert\operatorname{Hom}(\text{candidato},X)\rvert$ con $\lvert F(X)\rvert$ (contravariante: al revés). Que los números coincidan no prueba nada por sí solo; si aciertas, la lectura da el elemento universal. Si fallas, muestra dónde se separan.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-4

Para **descartar** la representabilidad conviene una prueba que no tantee objetos: un funtor representable $\operatorname{Hom}(A,-)$ conserva límites ([cap. 6](https://aaramirez.github.io/mate-teoria-de-categorias/06-limites-y-colimites.html)), en particular manda el terminal a un conjunto de un elemento y los productos a productos. Si $F$ no lo hace, no es representable.

*Diagrama: **Los cuatro mundos.** Tabla con una fila por mundo (Set, Grp, Top y Tip) y tres columnas. Columna «un elemento» (el olvidadizo): lo representan el conjunto de un punto, $\mathbb Z$, el espacio de un punto y el tipo unidad. Columna «dos elementos» ($X\mapsto X\times X$): un conjunto de 2, el grupo libre en dos letras, dos puntos discretos y `Bool`. Columna «subconjuntos que se pueden clasificar» (contravariante): partes, representado por $\{0,1\}$; en Grp no hay, porque la preimagen del neutro es siempre un núcleo; en Top los abiertos, representados por el espacio de Sierpiński; en Tip los predicados, por `Bool`.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-9))

Las cuentas de la tabla salen de la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal): en $\mathbf{Grp}$, elegir un elemento $g\in G$ es elegir el homomorfismo $\mathbb Z\to G$, $n\mapsto g^n$, y el elemento universal es $1\in\mathbb Z$; dos elementos son un homomorfismo del grupo libre $F_2$ (sin relaciones entre las dos letras). En $\mathbf{Top}$, el **espacio de Sierpiński** (*Sierpiński space*) $S=\{0,1\}$ con abiertos $\varnothing,\{1\},S$ cumple que $f:X\to S$ es continua si y solo si $f^{-1}(1)$ es abierto, así que $\operatorname{Hom}(X,S)$ son los abiertos de $X$, y el elemento universal es $\{1\}$. En $\mathbf{Grp}$, si hubiera un clasificador de subgrupos $\Omega$ con punto $1\to\Omega$ (que en $\mathbf{Grp}$ es el homomorfismo trivial), la preimagen de ese punto por $\chi:G\to\Omega$ sería $\ker\chi$, siempre un subgrupo normal, y $S_3$ tiene subgrupos que no lo son. El clasificador en otras categorías es el tema del [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html).

## Yoneda en programación: la codificación de Church y las continuaciones

En $\mathbf{Tip}$ (tipos y funciones totales y puras) el funtor identidad es `id`, y $\operatorname{Hom}(A,-)$ manda $R$ al tipo de funciones $A\to R$. Una transformación natural $\operatorname{Hom}(A,-)\Rightarrow\operatorname{Id}$ es una función genérica $h:\forall R.\,(A\to R)\to R$. Yoneda dice que hay tantas como elementos de $A$.

**Teorema 7.20** (∀R. (A → R) → R es A). Las familias $h_R:\operatorname{Hom}(A,R)\to R$ (en $\mathbf{Set}$, una por cada conjunto $R$) naturales en $R$ son exactamente las $h_R(k)=k(a)$, con $a\in A$; así $\operatorname{Nat}(\operatorname{Hom}(A,-),\operatorname{Id})\cong A$.

**Demostración · [Teorema 7.20](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-church).** Es el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) con $F=\operatorname{Id}$: $x\in F(A)=A$ y $\alpha^x_R(k)=F(k)(x)=k(x)$. La naturalidad en $R$ se lee $g(h_R(k))=h_{R'}(g\circ k)$, y la inversa es $h\mapsto h_A(\operatorname{id}_A)$. $\blacksquare$

∎

En los lenguajes reales, «natural» se consigue con **polimorfismo paramétrico** (*parametric polymorphism*, una función genérica que trata el tipo como una caja cerrada; [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html)): para funciones totales y paramétricas, el teorema de parametricidad de Reynolds, popularizado por Wadler en [«Theorems for free!»](https://people.mpi-sws.org/~dreyer/tor/papers/wadler.pdf), da la naturalidad sin demostrarla caso por caso ([cap. 11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html)).

Con dos ideas más salen las **codificaciones de Church** (*Church encodings*; las del [cálculo lambda](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html), sin tipos allí): un dato es la función que dice qué hacer con él.

- **Par.** $\operatorname{Hom}(A\times B,R)\cong\operatorname{Hom}(A,\operatorname{Hom}(B,R))$ (currificar, [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html)). Luego $\forall R.\,(A\to B\to R)\to R\cong A\times B$, y el par $(a,b)$ es $\lambda s.\,s\,a\,b$.
- **Booleanos.** $2=\{\text{sí},\text{no}\}$ y $\operatorname{Hom}(2,R)\cong R\times R$. Luego $\forall R.\,R\to R\to R\cong 2$: solo dos funciones genéricas de ese tipo, $\lambda t\,f.\,t$ y $\lambda t\,f.\,f$.

La función $\mathrm{hacia}(a)=\lambda k.\,k(a)$ se lee también como **paso de continuaciones** (*continuation-passing style*, CPS): en vez de devolver $a$, se entrega a la **continuación** (*continuation*) $k$ que dice qué hacer después ([continuaciones](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html)). Y $\mathrm{desde}(h)=h(\operatorname{id})$ saca el valor. En Haskell el tipo $\forall r.\,(a\to r)\to r$ se escribe así (compilado y ejecutado en [play.haskell.org](https://play.haskell.org/); imprime `7`, `"7"` y `[7,7,7]`):

```
{-# LANGUAGE RankNTypes #-}
newtype Cps a = Cps { correr :: forall r. (a -> r) -> r }

hacia :: a -> Cps a
hacia a = Cps (\k -> k a)

desde :: Cps a -> a
desde h = correr h id

main :: IO ()
main = do
  print (desde (hacia 7))
  print (correr (hacia (desde (hacia 7))) show)
  print (correr (hacia 7) (\n -> replicate 3 n))
```

*Diagrama: **Ida y vuelta.** A la izquierda un valor $a\in A$; a la derecha una función genérica $h$. La flecha de arriba es «hacia»: $h=\lambda k.\,k(a)$. La de abajo, «desde»: $h(\operatorname{id})$. Debajo, las dos identidades: $\mathrm{desde}(\mathrm{hacia}(a))=a$ siempre, y $\mathrm{hacia}(\mathrm{desde}(h))=h$ **solo si $h$ es natural** en $R$; en Python nada lo obliga.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-diagrama-10))

> **Laboratorio interactivo: Church en el navegador: pares, booleanos y por qué ∀R. (A → R) → R equivale a A**
>
> Primero arma un booleano o un par como función y aplícale un selector. Luego elige el tamaño de $A$ y de $R$: el laboratorio cuenta las funciones $(A\to R)\to R$ y cuántas de ellas conmutan con todas las funciones $R\to R$. Antes de mirar, predice si coincide siempre con $\lvert A\rvert$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#07-lab-5

### Práctica (en la terminal): Yoneda a mano: la categoría finita, los gemelos y el viaje de ida y vuelta

Vas a correr `yoneda.py`, que reutiliza `catfin.py`. Ya tienes la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html); actívala y guarda el programa dentro.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Guarda este programa como `yoneda.py` y ejecútalo con `python yoneda.py`.

```
"""Yoneda en una categoría finita y en Python. Uso: python yoneda.py (junto a catfin.py)."""
import random
from itertools import product

from catfin import Categoria, triangulo, verificar

azar = random.Random(2026)

# 1. El funtor de prueba F: T -> Set
T = triangulo()
F_obj = {"A": [1, 2], "B": ["p", "q", "r"], "C": ["u", "v"]}
F_fl = {"f": {1: "p", 2: "q"}, "g": {"p": "u", "q": "u", "r": "v"}}
F_fl["h"] = {x: F_fl["g"][F_fl["f"][x]] for x in F_obj["A"]}
for o in T.objetos:
    F_fl[f"id_{o}"] = {x: x for x in F_obj[o]}

def naturales(X):
    """Todas las transformaciones Hom(X,-) => F, probando cada familia de valores."""
    claves = [(Y, k) for Y in T.objetos for k in T.hom(X, Y)]
    for valores in product(*[F_obj[Y] for Y, _ in claves]):
        a = dict(zip(claves, valores))
        if all(F_fl[m][a[T.dom(m), k]] == a[T.cod(m), T.comp[m, k]]
               for m in T.flechas for k in T.hom(X, T.dom(m))):
            yield a

for X in T.objetos:
    halladas = list(naturales(X))
    imagenes = [a[X, f"id_{X}"] for a in halladas]
    forzadas = all(v == F_fl[k][a[X, f"id_{X}"]] for a in halladas for (Y, k), v in a.items())
    print(f"X={X}: {len(halladas)} naturales, alfa(id) = {imagenes}, |F(X)| = {len(F_obj[X])}, forzadas: {forzadas}")

# 2. Dos objetos que cada sonda cuenta igual y que no son isomorfos
def gemelos():
    fl = {"zA": ("A", "A"), "zB": ("B", "B"), "u": ("A", "B"), "zu": ("A", "B"),
          "v": ("B", "A"), "zv": ("B", "A")}
    base = {"id_A": ("A", "A"), "id_B": ("B", "B"), **fl}
    ceros = {("A", "A"): "zA", ("B", "B"): "zB", ("A", "B"): "zu", ("B", "A"): "zv"}
    comp = {}
    for g, (b, c) in base.items():
        for f, (a, bb) in base.items():
            if bb != b:
                continue
            if g.startswith("id_"):
                comp[g, f] = f
            elif f.startswith("id_"):
                comp[g, f] = g
            else:
                comp[g, f] = ceros[a, c]
    return Categoria("AB", fl, comp)

G = gemelos()
print("gemelos, fallos:", verificar(G))
for X in "AB":
    print(f"  |Hom({X},A)| = {len(G.hom(X, 'A'))}, |Hom({X},B)| = {len(G.hom(X, 'B'))}")
isos = [(f, g) for f in G.hom("A", "B") for g in G.hom("B", "A")
        if G.comp[g, f] == "id_A" and G.comp[f, g] == "id_B"]
print("  isomorfismos entre A y B:", isos)

# 3. Yoneda con el funtor identidad: A <-> (para todo R) (A -> R) -> R
def hacia(a):
    return lambda k: k(a)

def desde(h):
    return h(lambda x: x)

pruebas = [lambda n: n + 1, lambda n: str(n), lambda n: [n] * 3, lambda n: n % 7 == 0]
datos = [azar.randrange(1000) for _ in range(200)]
print("desde(hacia(a)) == a:", all(desde(hacia(a)) == a for a in datos))
print("hacia(desde(hacia(a)))(k) == hacia(a)(k):",
      all(hacia(desde(hacia(a)))(k) == hacia(a)(k) for a in datos for k in pruebas))

# 4. Python no obliga a que h sea paramétrica: estas h rompen la vuelta
tramposas = {
    "ignora k": lambda k: 42,
    "retoca el resultado": lambda k: k(5) + 1 if isinstance(k(5), int) else k(5),
    "mira el tipo": lambda k: k(5) if isinstance(k(5), int) else k(0),
}
for nombre, h in tramposas.items():
    k = str
    print(f"{nombre}: h(str) = {h(k)!r}, hacia(desde(h))(str) = {hacia(desde(h))(k)!r}")
```

2. La salida, en esta máquina:

```
X=A: 2 naturales, alfa(id) = [1, 2], |F(X)| = 2, forzadas: True
X=B: 3 naturales, alfa(id) = ['p', 'q', 'r'], |F(X)| = 3, forzadas: True
X=C: 2 naturales, alfa(id) = ['u', 'v'], |F(X)| = 2, forzadas: True
gemelos, fallos: []
  |Hom(A,A)| = 2, |Hom(A,B)| = 2
  |Hom(B,A)| = 2, |Hom(B,B)| = 2
  isomorfismos entre A y B: []
desde(hacia(a)) == a: True
hacia(desde(hacia(a)))(k) == hacia(a)(k): True
ignora k: h(str) = 42, hacia(desde(h))(str) = '42'
retoca el resultado: h(str) = '5', hacia(desde(h))(str) = '6'
mira el tipo: h(str) = '0', hacia(desde(h))(str) = '5'
```

3. Cambia el valor de $Fg$ en `q` de `u` a `v` y vuelve a correr: sigue habiendo una transformación por cada elemento, con otros valores.

**Qué observar:** las dos primeras comprobaciones de la ida y vuelta son el lema de Yoneda para la identidad. Las tres últimas líneas son el reverso: en Python **nada obliga a que `h` sea paramétrica**. Puede ignorar `k`, retocar lo que `k` devuelve o mirar el tipo del resultado, y entonces `hacia(desde(h))` no es `h`. La vuelta vale solo para las `h` que sí son paramétricas; las que no lo son no son transformaciones naturales, así que el lema no habla de ellas.

> **En la práctica.** **Yoneda en herramientas reales.** En Haskell, el paquete `kan-extensions` trae [`Data.Functor.Yoneda`](https://hackage.haskell.org/package/kan-extensions/docs/Data-Functor-Yoneda.html): guardar un valor de un funtor como `forall b. (a -> b) -> f b` hace que muchos `fmap` seguidos se vuelvan una sola composición de funciones. En Lean, [mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Yoneda.html) tiene `CategoryTheory.yoneda`, `CategoryTheory.yonedaEquiv`, `CategoryTheory.coyonedaEquiv` y `CategoryTheory.Functor.IsRepresentable`. El paso de continuaciones es una representación intermedia clásica en compiladores (Appel, *Compiling with Continuations*), y el patrón «visitante» de la programación orientada a objetos es la codificación de Church de un tipo suma.

## Ejercicios

**Ejercicio 7.1** ★☆☆. En $\operatorname{Div}(12)$, sea $F(d)=\{\bullet\}$ si $6\mid d$ y $\varnothing$ si no. ¿Qué objeto lo representa? Sea $G(d)=\{\bullet\}$ si $d\mid 4$ y $d\mid 6$, contravariante. ¿Y a $G$?

**Pista.** Busca el menor $d$ con $F(d)\ne\varnothing$ y el mayor con $G(d)\ne\varnothing$.

**Solución.** $F$ lo representa $6$: $F(d)$ tiene un punto exactamente cuando $6\mid d$, que es cuando hay flecha $6\to d$. $G(d)$ es no vacío cuando $d\mid\gcd(4,6)=2$, así que $G\cong\operatorname{Hom}(-,2)$. Es el producto de $4$ y $6$ en este orden parcial.

**Ejercicio 7.2** ★☆☆. Con el funtor de prueba, escribe $\alpha^q:\operatorname{Hom}(B,-)\Rightarrow F$ y comprueba la naturalidad en $g$.

**Pista.** $\operatorname{Hom}(B,A)$ es vacío.

**Solución.** $\alpha_B(\operatorname{id}_B)=q$, $\alpha_C(g)=Fg(q)=u$, y $\alpha_A$ es la función vacía. Naturalidad en $g$: por un camino $\alpha_C(g\circ\operatorname{id}_B)=u$; por el otro $Fg(\alpha_B(\operatorname{id}_B))=Fg(q)=u$.

**Ejercicio 7.3** ★★☆. Demuestra que un funtor representable $\operatorname{Hom}(A,-)$ manda el terminal a un conjunto de un elemento, y deduce que ni el funtor constante $2$ ni el de partes covariante $\mathcal P$ en $\mathbf{Set}$ son representables.

**Pista.** ¿Cuántas flechas van de $A$ a $1$? ¿Cuántos subconjuntos tiene un conjunto de un punto?

**Solución.** Por definición de terminal hay una sola flecha $A\to 1$, así que $\lvert\operatorname{Hom}(A,1)\rvert=1$. El constante vale $2$ en $1$, y $\mathcal P(1)$ tiene $2$ elementos ($\varnothing$ y $1$). Como un isomorfismo natural daría biyecciones en cada objeto, ninguno es representable.

**Ejercicio 7.4** ★★☆. Demuestra que $F(X)=X\times X$ en $\mathbf{Set}$ es representado por $2=\{0,1\}$ y da el elemento universal.

**Pista.** Una función $2\to X$ es un par de elementos.

**Solución.** Sea $u=(0,1)\in 2\times2$. Dado $(x,y)\in X\times X$, hay una sola $f:2\to X$ con $(f(0),f(1))=(x,y)$. Entonces $(2,u)$ es universal y $F\cong\operatorname{Hom}(2,-)$ por la [Proposición 7.3](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-rep-universal).

**Ejercicio 7.5** ★★☆. Sea $G$ un grupo y $X$ un conjunto con una acción izquierda (un funtor $\mathbf BG\to\mathbf{Set}$). Describe las transformaciones naturales de la acción regular izquierda en $X$. ¿Cuántas hay si $G=\mathbb Z/3$ gira $3$ puntos? ¿Y si $X$ es un punto?

**Pista.** Es el [Teorema 7.7](https://aaramirez.github.io/mate-teoria-de-categorias/07-lema-de-yoneda.html#cat07-yoneda) con $A=\ast$.

**Solución.** $\operatorname{Nat}(\operatorname{Hom}(\ast,-),X)\cong X$: cada $x\in X$ da $\alpha^x(g)=g\cdot x$, la función «órbita de $x$», y toda función equivariante $G\to X$ es de esa forma. Con $3$ puntos hay $3$; con un punto, $1$.

**Ejercicio 7.6** ★★☆. Demuestra que $m:A\to B$ es mono si y solo si $y(m)_X$ es inyectiva para todo $X$.

**Pista.** Escribe qué hace $y(m)_X$ con una flecha.

**Solución.** $y(m)_X(k)=m\circ k$. Que sea inyectiva para todo $X$ es: $m\circ k=m\circ k'\Rightarrow k=k'$ para todas las $k,k':X\to A$, que es la definición de mono ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)).

**Ejercicio 7.7** ★★★. Rehaz con el lema de Yoneda el [Ejercicio 4.4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html#cat04-ejr-4) del [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html): la única transformación natural $\operatorname{Id}_{\mathbf{Set}}\Rightarrow\operatorname{Id}_{\mathbf{Set}}$ es la identidad.

**Pista.** $\operatorname{Id}\cong\operatorname{Hom}(1,-)$.

**Solución.** Los elementos de $X$ son las funciones $1\to X$, naturalmente: $\operatorname{Id}\cong\operatorname{Hom}(1,-)$. Por Yoneda, $\operatorname{Nat}(\operatorname{Hom}(1,-),\operatorname{Id})\cong\operatorname{Id}(1)=1$. Como la identidad es natural, es la única. En Tip: la única función genérica `a -> a` total y pura es `id`.

**Ejercicio 7.8** ★★★. ¿Cuántas familias naturales $\forall R.\,R\to R\to R\to R$ hay en $\mathbf{Set}$? Escríbelas.

**Pista.** $\operatorname{Hom}(3,R)\cong R\times R\times R$.

**Solución.** Currificando, son $\operatorname{Nat}(\operatorname{Hom}(3,-),\operatorname{Id})\cong\operatorname{Id}(3)$, así que hay $3$: las tres proyecciones $\lambda a\,b\,c.\,a$, $\lambda a\,b\,c.\,b$ y $\lambda a\,b\,c.\,c$.

## Con la IA

### Prompt para la IA: Ponme a prueba con funtores representables

```
Dame un funtor de una categoría conocida a Set (covariante o contravariante), uno por vez. Yo diré si es representable; si digo que sí, daré el objeto y el elemento universal, y si digo que no, daré la razón (por ejemplo, que no conserva el terminal). Corrige cada paso y no me des la respuesta antes de que conteste.
```

### Prompt para la IA: Revisa mi demostración de Yoneda

```
Te voy a escribir la demostración del lema de Yoneda con mis palabras. Revisa que defina las dos asignaciones, que pruebe que la segunda es natural, que las dos composiciones sean la identidad y que la naturalidad en el objeto y en el funtor esté justificada. Señala el primer hueco sin completarlo por mí.
```

## La idea clave

El lema de Yoneda convierte transformaciones naturales en elementos: $\operatorname{Nat}(\operatorname{Hom}(A,-),F)\cong F(A)$, y la biyección es evaluar en la identidad. De ahí salen la inmersión plena y fiel, el teorema de Cayley, la unicidad de todo lo que se define por una propiedad universal y la equivalencia entre un dato y la función genérica que lo consume. **Un objeto queda determinado por cómo lo ven todos los demás: las flechas hacia él lo describen por completo.**

## Pruébate

### Pruébate

- **¿Qué es un elemento universal de $F$?**
  Respuesta: Un par $(A,u)$ con $u\in F(A)$ tal que todo $y\in F(B)$ es $F(f)(u)$ para una única $f:A\to B$.
- **¿Cuál es la inversa de $\alpha\mapsto\alpha_A(\operatorname{id}_A)$?**
  Respuesta: $x\mapsto\alpha^x$, con $\alpha^x_B(f)=F(f)(x)$.
- **¿La inmersión $A\mapsto\operatorname{Hom}(-,A)$ es covariante o contravariante?**
  Respuesta: Covariante; $A\mapsto\operatorname{Hom}(A,-)$ es contravariante.
- **¿Por qué no basta que $\lvert\operatorname{Hom}(X,A)\rvert=\lvert\operatorname{Hom}(X,B)\rvert$ para todo $X$?**
  Respuesta: Porque las biyecciones tienen que ser naturales en $X$; en los gemelos los números coinciden y los objetos no son isomorfos.
- **¿Cuántas funciones genéricas totales y puras tiene el tipo `∀R. R → R → R`?**
  Respuesta: Dos, como los booleanos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Lovász sobre contar homomorfismos entre grafos finitos?
   Pista: busca «Lovász homomorphism counts isomorphism».
2. ¿Quién fue Nobuo Yoneda y en qué conversación con Mac Lane se hizo famoso el lema?
   Pista: busca «Yoneda Mac Lane Gare du Nord».
3. ¿Qué es la categoría de elementos de un funtor y cómo dice «representable» con ella?
   Pista: busca «category of elements initial object representable».
4. ¿Qué quiere decir que la inmersión de Yoneda es densa, y por qué todo prehaz es un colímite de representables?
   Pista: busca «density theorem presheaf colimit of representables».

## Para saber más

### Para saber más

- [Yoneda lemma en nLab](https://ncatlab.org/nlab/show/Yoneda+lemma) · el enunciado, las variantes enriquecidas y las consecuencias, en inglés
- [Yoneda lemma en Wikipedia](https://en.wikipedia.org/wiki/Yoneda_lemma) · la demostración y Cayley, en inglés
- [Representable functor](https://en.wikipedia.org/wiki/Representable_functor) · elementos universales y ejemplos, en inglés
- [Category Theory in Context](https://emilyriehl.github.io/files/context.pdf) · el libro de Emily Riehl, gratis; el capítulo 2 es Yoneda, en inglés
- [Basic Category Theory](https://arxiv.org/abs/1612.09375) · el libro de Tom Leinster; el capítulo 4 trata representables y Yoneda, en inglés
- [The Yoneda lemma](https://bartoszmilewski.com/2015/09/01/the-yoneda-lemma/) · el lema contado para programadores por Bartosz Milewski, en inglés
- [Church encoding](https://en.wikipedia.org/wiki/Church_encoding) · números, booleanos y pares como funciones, en inglés
