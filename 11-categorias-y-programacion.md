---
titulo: "Categorías y programación funcional: funtores, álgebras iniciales y recursión"
curso: "Teoría de categorías"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Categorías y programación funcional: funtores, álgebras iniciales y recursión

*Cuando escribes un bucle que recorre un árbol y va acumulando un resultado, casi todo el código es siempre igual: visita los hijos, combina lo que devuelven, sube. Solo cambia cómo se combina. La teoría de categorías explica por qué: un tipo recursivo es un objeto inicial, y recorrerlo es la única flecha que sale de él. De ahí salen leyes que el compilador no ve y tú puedes usar, como fundir dos recorridos en uno, y se entiende por qué un tipo que nunca termina, un flujo, es el caso opuesto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores mencionaron a los tipos como uno de los cuatro mundos. Aquí son el protagonista: qué categoría forman, qué funtores viven en ella, qué leyes salen gratis de la firma de una función y, sobre todo, qué es un **tipo recursivo**. La respuesta, el **álgebra inicial** (*initial algebra*), convierte el patrón «recorrer y combinar» en un teorema.

## La categoría de los tipos y las funciones de un lenguaje funcional

> **Imagínalo así.** Una cadena de montaje: cada estación toma una pieza de cierto tipo y devuelve otra de otro. Dos estaciones se pueden poner seguidas cuando la salida de una es la entrada de la otra, y la cinta que no toca nada es una estación más. Si además cada estación siempre termina y no tiene efectos secundarios, solo importa qué entra y qué sale.

La categoría $\mathbf{Tip}$ se definió en el [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html): los objetos son tipos, las flechas son funciones **totales y puras** (*total*, *pure*: terminan para toda entrada y solo devuelven un valor), y dos flechas son iguales si devuelven lo mismo en cada entrada. La composición es `(.)` y la identidad es `id`. Lo que sigue usa lo que $\mathbf{Tip}$ comparte con $\mathbf{Set}$:

| En Haskell | En categorías | Dónde se define |
|---|---|---|
| `()` | objeto terminal $1$ | [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) |
| `Void` | objeto inicial $0$ | [cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html) |
| `(a, b)` | producto $A\times B$ | [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) |
| `Either a b` | coproducto $A+B$ | [cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html) |
| `a -> b` | exponencial $B^A$ | [cap. 9](https://aaramirez.github.io/mate-teoria-de-categorias/09-cartesianas-cerradas-y-topos.html) |

Con esta tabla, un **tipo algebraico** (*algebraic data type*) se escribe como una expresión con $+$ y $\times$. `Maybe a` es $1+A$; `data Arbol a = Hoja | Nodo (Arbol a) a (Arbol a)` mezcla los dos y además se menciona a sí mismo. Esa mención es el tema del capítulo. (Los tipos algebraicos están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html).)

### El elefante en la sala: los programas que no terminan

Haskell real tiene un valor más en cada tipo: $\bot$, «no termina» (o lanza `undefined`). Con $\bot$ y la función `seq`, que fuerza la evaluación de su primer argumento, la ley de identidad deja de valer: $f\circ\operatorname{id}$ es una función lambda, y una lambda ya está evaluada aunque $f$ no lo esté.

```
f :: Int -> Int
f = undefined

main :: IO ()
main = do
  print (seq (f . id) "f . id está definida")
  print (seq f "esto no se imprime")
```

Ejecutado en [play.haskell.org](https://play.haskell.org/) (con el compilador GHC, *Glasgow Haskell Compiler*, 9.4.8), imprime la primera línea y falla en la segunda con `Prelude.undefined`. Es decir, `f . id` y `f` se distinguen: no son la misma flecha, y con $\bot$ los tipos de Haskell no forman una categoría con la igualdad usual. La salida del curso es la del capítulo 1: trabajar en el fragmento **total**, donde $\bot$ no existe. Un resultado que solo valga ahí se dice.

## Los funtores de la biblioteca: lista, opcional, árbol; y las mónadas como herramienta (en Lenguajes de programación)

Un **funtor** (*functor*, [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) manda objetos a objetos y flechas a flechas, respetando identidad y composición. En Haskell es un constructor de tipos con `fmap :: (a -> b) -> f a -> f b`.

**Observación 11.1** (La galería). **Los funtores a $\mathbf{Set}$** (entraron en el [cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)): $\operatorname{List}$, que aplica $f$ a cada elemento, y $\operatorname{Opc}(X)=1+X$, el opcional (*Maybe*), que aplica $f$ si hay elemento. Se les suma el funtor árbol.

El árbol binario con datos en los nodos es $\operatorname{Arb}(A)$: o una hoja vacía, o un nodo con un subárbol izquierdo, un dato y un subárbol derecho. Su `fmap` cambia cada dato y deja la forma.

**Observación 11.2** (La galería). **El árbol de ejemplo** (entra aquí): la raíz es $5$; su hijo izquierdo, $3$; el derecho, $4$, que tiene un hijo izquierdo $1$. Hoja quiere decir árbol vacío: hay 4 nodos y 5 hojas.

*Diagrama: **Tres fmap con la misma función.** La lista conserva su longitud, el opcional conserva su caso y el árbol conserva su forma: solo cambian los valores. Esa es la intuición de «funtor contenedor».* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-2))

**Proposición 11.3** (el árbol es un funtor). El `fmap` de árboles cumple $\operatorname{Arb}(\operatorname{id})=\operatorname{id}$ y $\operatorname{Arb}(g\circ f)=\operatorname{Arb}(g)\circ\operatorname{Arb}(f)$.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-arbol-funtor).** Inducción sobre el árbol $t$, que es finito. Si $t$ es la hoja, ambos lados de las dos igualdades dan la hoja. Si $t=\text{nodo}(i,v,d)$, por definición $\operatorname{Arb}(f)(t)=\text{nodo}(\operatorname{Arb}f(i),f(v),\operatorname{Arb}f(d))$. Con $f=\operatorname{id}$, por hipótesis de inducción $\operatorname{Arb}f(i)=i$, $\operatorname{Arb}f(d)=d$ y $f(v)=v$, así que sale $t$. Para la composición, $\operatorname{Arb}g(\operatorname{Arb}f(t))=\text{nodo}(\operatorname{Arb}g(\operatorname{Arb}f(i)),g(f(v)),\operatorname{Arb}g(\operatorname{Arb}f(d)))$ y por hipótesis esto es $\operatorname{Arb}(g\circ f)(t)$. $\blacksquare$

∎

Más abajo esta demostración desaparece: las leyes salen de la unicidad del catamorfismo sin escribir inducciones.

Las **mónadas** (*monads*) son funtores con dos operaciones más, para componer funciones que devuelven «algo más» (un fallo, un estado, una lista de resultados). La teoría está en el [cap. 10](https://aaramirez.github.io/mate-teoria-de-categorias/10-monadas.html), y su uso como herramienta de programa, en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html). Aquí basta con que toda mónada es, antes que nada, un funtor.

## La naturalidad como parametricidad: teoremas gratis de Wadler

Una función como `reverse` no sabe de qué tipo son los elementos de la lista: su firma es $\forall a.\,[a]\to[a]$. No puede mirarlos, ni inventar un valor de tipo `a`. Solo puede reordenar, copiar o tirar. Entonces da igual cambiar los elementos antes o después: $\operatorname{reverse}\circ\operatorname{map}f=\operatorname{map}f\circ\operatorname{reverse}$. Eso es exactamente la condición de **naturalidad** (*naturality*, [cap. 4](https://aaramirez.github.io/mate-teoria-de-categorias/04-transformaciones-naturales.html)) para una transformación $\operatorname{List}\Rightarrow\operatorname{List}$.

*Diagrama: **El cuadrado de naturalidad de reverse.** Cambiar cada número por «par» o «impar» y luego dar vuelta, o primero dar vuelta y luego cambiar, da lo mismo. La función no puede distinguir los dos caminos porque no sabe qué son los elementos.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-3))

La idea general se llama **parametricidad** (*parametricity*): una función **polimórfica** (*polymorphic*: sirve para cualquier tipo) trata sus parámetros de tipo de manera uniforme. John Reynolds la formuló en 1983, y Philip Wadler la convirtió en 1989 en una receta, *Theorems for free!*: del tipo de una función, sin mirar su cuerpo, sale una ley que cumple.

**Teorema 11.4** (parametricidad, caso de funtores (Reynolds, Wadler)). Sean $F$ y $G$ funtores covariantes definibles en un cálculo con polimorfismo puro y total (System F), y $t:\forall a.\,Fa\to Ga$ un término. Entonces, para toda $f:A\to B$,

$$
Gf\circ t_A=t_B\circ Ff,\tag{11.1}
$$

es decir, $t$ es una transformación natural $F\Rightarrow G$.

No se demuestra aquí: es un corolario del **teorema de abstracción** de Reynolds (el enlace está en «Para saber más»). Lo que sí se demuestra completo es su versión en $\mathbf{Set}$ para las listas, donde la naturalidad sola dice qué funciones hay.

**Proposición 11.5** (las transformaciones naturales de lista a lista). Una familia $r_X:\operatorname{List}X\to\operatorname{List}X$ es natural si y solo si hay, para cada $n\ge0$, una lista $\varphi(n)$ de posiciones en $\{0,\dots,n-1\}$ tal que, si $xs$ tiene largo $n$,

$$
\begin{gathered}r_X(xs)=\\ \operatorname{map}(xs\,!!)\;\varphi(n),\end{gathered}\tag{11.2}
$$

donde $xs\,!!\,i$ es el elemento en la posición $i$.

**Demostración · [Proposición 11.5](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-listas-naturales).** ($\Rightarrow$) Sea $n$ y $N=\{0,\dots,n-1\}$. Define $\varphi(n)=r_N([0,\dots,n-1])$, una lista de elementos de $N$. Para $xs$ de largo $n$, sea $g:N\to X$ con $g(i)=xs\,!!\,i$. Entonces $xs=\operatorname{map}g\,[0,\dots,n-1]$, y por naturalidad

$$
r_X(xs)=r_X(\operatorname{map}g\,[0..n-1])=\operatorname{map}g\,(r_N[0..n-1])=\operatorname{map}g\;\varphi(n).
$$

($\Leftarrow$) Sea $f:X\to Y$. Como $\operatorname{map}f$ conserva el largo y $(\operatorname{map}f\,xs)\,!!\,i=f(xs\,!!\,i)$, resulta $r_Y(\operatorname{map}f\,xs)=\operatorname{map}(f\circ(xs\,!!))\,\varphi(n)=\operatorname{map}f\,(r_X\,xs)$. $\blacksquare$

∎

Así, `reverse` es $\varphi(n)=[n-1,\dots,0]$; duplicar es $[0..n-1]$ dos veces; quitar el primero es $[1..n-1]$. Una función natural de listas **no es más que una regla sobre posiciones**, según el largo. El tipo $\forall a.\,a\to a$ es aún más estrecho.

**Corolario 11.6** (solo hay una función de a en a). La única transformación natural $\eta:\operatorname{id}\Rightarrow\operatorname{id}$ en $\mathbf{Set}$ es la identidad.

**Demostración · [Corolario 11.6](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-solo-id).** Sea $a\in X$ y $g:1\to X$ con $g(\ast)=a$. La naturalidad da $\eta_X(g(\ast))=g(\eta_1(\ast))$, y $\eta_1(\ast)=\ast$ porque $1$ tiene un elemento. Luego $\eta_X(a)=a$. $\blacksquare$

∎

Antes de seguir leyendo, prueba cada función en el laboratorio.

> **Laboratorio interactivo: Teoremas gratis: elige una función polimórfica y el laboratorio genera la ley que cumple sin mirar su código**
>
> El laboratorio deduce la ley solo del tipo escrito arriba y la prueba con una lista al azar (semilla 2026). Cambia $f$ y la semilla, y busca qué funciones dejan un cuadrado que no conmuta: el dibujo se pinta de otro color.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-1

Hay dos límites. Si la firma tiene una restricción como `Ord a`, la función puede comparar elementos: `ordenar` no conmuta con cualquier $f$, solo con las que conservan el orden. Y `misteriosa` mira el signo de los números: en un lenguaje donde se puede preguntar qué es un valor en tiempo de ejecución, una función puede tener la firma $\forall a$ y no cumplir la ley. Ninguna contradice el teorema: una tiene una hipótesis extra y la otra no es un término puro de System F.

## F-álgebras, el álgebra inicial y el lema de Lambek, con demostración

Un tipo recursivo como `data Nat = Z | S Nat` dice dos cosas: cómo se **construye** un natural (con `Z` o aplicando `S`) y cómo se **usa** (dando un valor para `Z` y una función para `S`). Las dos se capturan con el funtor $F(X)=1+X$, que describe «una capa» de la construcción.

**Definición 11.7** (F-álgebra). Sea $F:\mathcal C\to\mathcal C$ un endofuntor. Una **F-álgebra** (*F-algebra*) es un par $(A,a)$ con $a:FA\to A$; $A$ es el **portador** (*carrier*). Un **morfismo** $h:(A,a)\to(B,b)$ es una flecha $h:A\to B$ con

$$
h\circ a=b\circ Fh.\tag{11.3}
$$

Las F-álgebras y sus morfismos forman una categoría, $\mathbf{Alg}(F)$: $\operatorname{id}_A$ es un morfismo porque $F\operatorname{id}=\operatorname{id}$, y si $h,k$ son morfismos, $k\circ h\circ a=k\circ b\circ Fh=c\circ Fk\circ Fh=c\circ F(k\circ h)$; la asociatividad y las identidades son las de $\mathcal C$.

**Definición 11.8** (álgebra inicial). Un **álgebra inicial** (*initial algebra*) es un objeto inicial de $\mathbf{Alg}(F)$, que se escribe $(\mu F,\text{in})$: para toda álgebra $(A,a)$ existe **un único** morfismo $(\mu F,\text{in})\to(A,a)$.

Como todo inicial ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), si existe es único salvo un único isomorfismo.

*Diagrama: **Morfismos de álgebras e inicialidad.** Arriba, el cuadrado que hace de $h$ un morfismo. Abajo, el álgebra inicial: hacia cualquier otra hay exactamente una flecha, dibujada con guiones y marcada «∃!».* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-4))

Lambek descubrió en 1968 que la estructura del álgebra inicial no puede ser cualquiera: es un isomorfismo.

**Teorema 11.9** (lema de Lambek). Si $(\mu F,\text{in})$ es un álgebra inicial, entonces $\text{in}:F(\mu F)\to\mu F$ es un isomorfismo.

La idea: $F\mu F$ también es un álgebra, con estructura $F(\text{in})$, así que hay una flecha desde la inicial hacia ella, candidata a inversa.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-lambek).** El par $(F\mu F,\,F\,\text{in})$ es una álgebra, porque $F\,\text{in}:FF\mu F\to F\mu F$. Por inicialidad hay un único $h:\mu F\to F\mu F$ con

$$
h\circ\text{in}=F\,\text{in}\circ Fh.\tag{11.4}
$$

Además $\text{in}$ es un morfismo $(F\mu F,F\,\text{in})\to(\mu F,\text{in})$, porque la condición [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo) dice $\text{in}\circ F\,\text{in}=\text{in}\circ F(\text{in})$. Entonces $\text{in}\circ h$ es un morfismo de $(\mu F,\text{in})$ en sí misma, y la identidad también lo es; por unicidad, $\text{in}\circ h=\operatorname{id}_{\mu F}$. Sustituyendo en [(11.4)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-lambek-h) y usando que $F$ es un funtor,

$$
h\circ\text{in}=F\,\text{in}\circ Fh=F(\text{in}\circ h)=F(\operatorname{id}_{\mu F})=\operatorname{id}_{F\mu F}.
$$

Así $h$ es la inversa de $\text{in}$. $\blacksquare$

∎

*Diagrama: **La demostración en un dibujo.** El cuadrado de la izquierda dice que $h$ es un morfismo; el de la derecha, que $\text{in}$ lo es. Al pegarlos, $\text{in}\circ h$ va de la inicial a sí misma y por eso es la identidad.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-5))

Lambek dice que $\mu F$ es un **punto fijo** de $F$: $F(\mu F)\cong\mu F$. Para $1+X$, el tipo de los naturales es «o cero, o el sucesor de otro natural», y nada más. También sirve para descartar:

**Corolario 11.10** (el conjunto de partes no tiene álgebra inicial). En $\mathbf{Set}$, el funtor $\mathcal P$ (imagen directa) no tiene álgebra inicial.

**Demostración · [Corolario 11.10](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-sin-partes).** Si la tuviera, por [Teorema 11.9](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-lambek) sería $\mathcal P(\mu)\cong\mu$, contra el teorema de Cantor: ningún conjunto es biyectivo con su conjunto de partes. $\blacksquare$

∎

### ¿Cuándo existe? Los funtores polinomiales

Un **funtor polinomial** (*polynomial functor*) en $\mathbf{Set}$ es $F(X)=\sum_{s\in S}X^{n_s}$: un sumando por cada constructor $s$, con $n_s$ huecos (finitos). $1+X$ tiene dos constructores, con 0 y 1 huecos; $1+X^2$, con 0 y 2.

**Teorema 11.11** (los polinomiales tienen álgebra inicial). Sea $F$ polinomial y $\mu=\bigcup_{n\ge0}F^n\varnothing$. Entonces $F\mu=\mu$ y $(\mu,\operatorname{id})$ es un álgebra inicial.

**Demostración · [Teorema 11.11](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-polinomial).** Un elemento de $FX$ es una etiqueta $s$ con una tupla $(x_1,\dots,x_{n_s})$ de elementos de $X$; si $X\subseteq Y$, entonces $FX\subseteq FY$. **Cadena.** $\varnothing\subseteq F\varnothing$, y si $F^n\varnothing\subseteq F^{n+1}\varnothing$, aplicando $F$ sale $F^{n+1}\varnothing\subseteq F^{n+2}\varnothing$. **Punto fijo.** Un elemento de $F\mu$ tiene finitas entradas, cada una en algún $F^m\varnothing$; por ser una cadena, todas están en un mismo $F^M\varnothing$, así que el elemento está en $F^{M+1}\varnothing\subseteq\mu$. Al revés, cada $F^{n+1}\varnothing$ está en $F\mu$. Luego $F\mu=\mu$. **Inicialidad.** Dada $a:FA\to A$, define $h_0:\varnothing\to A$ (la función vacía) y $h_{n+1}=a\circ Fh_n:F^{n+1}\varnothing\to A$. Por inducción, $h_{n+1}$ extiende a $h_n$: para $n=0$ no hay nada que comprobar, y si $h_{n+1}$ extiende a $h_n$, entonces $Fh_{n+1}$ extiende a $Fh_n$ y por tanto $h_{n+2}$ extiende a $h_{n+1}$. La unión $h:\mu\to A$ cumple $h=a\circ Fh$, que es [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo). **Unicidad.** Si $k$ cumple lo mismo, $k$ coincide con $h_0$ en $\varnothing$; si coincide con $h_n$ en $F^n\varnothing$, en $x\in F^{n+1}\varnothing$ es $k(x)=a(Fk(x))=a(Fh_n(x))=h_{n+1}(x)$. $\blacksquare$

∎

El mismo argumento, con colímites, funciona en toda categoría con objeto inicial y colímites de $\omega$-cadenas (cadenas indexadas por $\mathbb N$) cuando $F$ conserva el colímite de $0\to F0\to F^20\to\cdots$ (teorema de Adámek, 1974). La cadena se puede ver.

*Diagrama: **La cadena de niveles de $1+X^2$.** Cada nivel contiene al anterior y su tamaño es $1$ más el cuadrado del anterior: $0,1,2,5,26,677,458\,330$.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-6))

> **Laboratorio interactivo: Un tipo recursivo como punto fijo: elige un funtor polinomial y mira desplegarse los valores del tipo inicial nivel por nivel**
>
> Cada fila es un nivel $F^n\varnothing$: se muestran los términos nuevos, y puedes tocar uno para ver en qué nivel apareció. Arranca en los naturales ($1+X$); prueba los árboles ($1+X^2$) y el funtor sin constante $X^2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-2

## Los naturales, las listas y los árboles como álgebras iniciales

Cada tipo recursivo de todos los días es un caso del teorema.

*Diagrama: **Los cuatro mundos.** El álgebra inicial de $X\mapsto1+X$ en conjuntos, grupos, espacios y tipos. En grupos el resultado sorprende: el terminal y el inicial coinciden y $1+X$ no añade nada.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-1))

**Los naturales.** $F(X)=1+X$. Un álgebra es un par $(z,s)$ con $z\in A$ y $s:A\to A$. El álgebra inicial es $(\mathbb N,0,\text{suc})$.

**Proposición 11.12** (los naturales son iniciales). Para todo $A$, $z\in A$ y $s:A\to A$ existe una única $h:\mathbb N\to A$ con $h(0)=z$ y $h(n+1)=s(h(n))$.

**Demostración · [Proposición 11.12](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-nat).** Existencia y unicidad son el teorema de recursión: se define $h(n)=s^n(z)$, que cumple las dos ecuaciones; y si $k$ las cumple, por inducción $k(n)=h(n)$ porque coinciden en $0$ y $k(n+1)=s(k(n))=s(h(n))=h(n+1)$. Las dos ecuaciones son justamente [(11.3)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-morfismo) para $F=1+X$. $\blacksquare$

∎

Los cuatro mundos de este resultado:

- En $\mathbf{Set}$, $\mu F=\mathbb N$.
- En $\mathbf{Top}$, $\mathbb N$ con la topología discreta: toda función que sale de un espacio discreto es continua, así que la $h$ de arriba lo es.
- En $\mathbf{Grp}$, el coproducto es el producto libre ([cap. 5](https://aaramirez.github.io/mate-teoria-de-categorias/05-productos-y-coproductos.html)) y $1$, el grupo trivial, es su neutro: $1+X\cong X$. Un álgebra es un grupo $A$ con un endomorfismo $s$, y la inicial es el grupo trivial: la única flecha que sale de él conmuta con cualquier $s$. Si se usa $\mathbb Z+X$ en su lugar, el álgebra lleva además un elemento $z=$ imagen de $1\in\mathbb Z$, y la inicial es el **grupo libre** ([cap. 3](https://aaramirez.github.io/mate-teoria-de-categorias/03-funtores.html)) en $x_0,x_1,x_2,\dots$, con $x_0$ como $z$ y $x_n\mapsto x_{n+1}$: el morfismo $x_n\mapsto s^n(z)$ es el único.
- En $\mathbf{Tip}$, `data Nat = Z | S Nat`, y el morfismo se llama `foldNat z s`.

**Las listas** de elementos de $A$ son el álgebra inicial de $F(X)=1+A\times X$: un álgebra es un valor $e$ y una operación $\otimes:A\times B\to B$, y el morfismo es `foldr`. **Los árboles** con datos de $A$ son el álgebra inicial de $F(X)=1+X\times A\times X$. Los dos casos son polinomiales: en $1+A\times X$ hay un constructor `nil` y uno `a ∷` por cada $a\in A$, con un hueco.

En código genérico, un punto fijo de cualquier funtor es `newtype Fix f = In (f (Fix f))`: `In` es $\text{in}$, y el lema de Lambek es la existencia de `out`.

## Catamorfismos (*fold*) y anamorfismos (*unfold*), y la fusión

**Definición 11.13** (catamorfismo). Dada $a:FA\to A$, el único morfismo $(\mu F,\text{in})\to(A,a)$ se llama **catamorfismo** (*catamorphism*, *fold*) de $a$ y se escribe $\operatorname{cata}(a)$.

**Proposición 11.14** (unicidad del catamorfismo). Para $h:\mu F\to A$: $h=\operatorname{cata}(a)$ si y solo si $h\circ\text{in}=a\circ Fh$. En particular $\operatorname{cata}(\text{in})=\operatorname{id}_{\mu F}$.

**Demostración · [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico).** Si $h=\operatorname{cata}(a)$, es un morfismo, y eso es la igualdad. Al revés, la igualdad dice que $h$ es un morfismo $(\mu F,\text{in})\to(A,a)$, y por inicialidad hay uno solo, que es $\operatorname{cata}(a)$. Para el final: $\operatorname{id}\circ\text{in}=\text{in}\circ F\operatorname{id}$. $\blacksquare$

∎

Como $\text{in}$ es iso, la igualdad se reescribe como el programa `cata a = a . fmap (cata a) . out`: desarmar una capa, recorrer los hijos, combinar. Un solo programa sirve para todos los tipos recursivos. Lo único que escribes es $a$, el **álgebra**.

*Diagrama: **Cómo escribir un catamorfismo.** El punto delicado es el rombo: si el resultado de un nodo depende de algo más que los resultados de sus hijos, hay que devolver una pareja.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-7))

*Diagrama: **El fold de la suma sobre el árbol de ejemplo.** Las hojas valen 0; cada nodo suma lo que traen sus hijos y su dato. La raíz vale 13.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-8))

> **Laboratorio interactivo: El catamorfismo: define un álgebra (suma, longitud, altura) y mira el fold recorrer un árbol que dibujas**
>
> Elige el álgebra, avanza paso a paso (siempre los hijos antes que el padre) y cambia el árbol tocando nodos y hojas. Al cargar está el árbol de ejemplo: suma 13, altura 3, 4 nodos y 5 hojas.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-3

La primera práctica es la versión en código: un solo `cata` y cuatro álgebras.

### Práctica (en la terminal): Un cata, cuatro álgebras: suma, altura, hojas y nodos en Python

Trabaja en la carpeta `categorias` del [cap. 1](https://aaramirez.github.io/mate-teoria-de-categorias/01-categorias.html), con el entorno activado.

```
# Windows
cd $HOME\categorias
.venv\Scripts\activate

# macOS y Linux
cd ~/categorias
source .venv/bin/activate
```

1. Antes de ejecutar, dibuja el árbol `OTRO` del programa (raíz 7; a la izquierda 2, con hijo izquierdo 8; a la derecha 6, con hijo derecho 9, que tiene hijo izquierdo 4) y calcula a mano su suma, su altura y su número de hojas.
2. Guarda el programa como `cata.py` y ejecútalo con `python cata.py`.

```
"""Un solo cata para árboles binarios. Uso: python cata.py"""
import sys

sys.stdout.reconfigure(encoding="utf-8")

def fmap(g, capa):
    """El funtor F(X) = 1 + X × A × X en las flechas: None es la hoja; un nodo es (izq, valor, der)."""
    if capa is None:
        return None
    izq, valor, der = capa
    return (g(izq), valor, g(der))

def cata(phi):
    """El único morfismo del álgebra inicial (los árboles) al álgebra phi."""
    def recorrer(arbol):
        return phi(fmap(recorrer, arbol))
    return recorrer

def suma(capa):
    return 0 if capa is None else capa[0] + capa[1] + capa[2]

def altura(capa):
    return 0 if capa is None else 1 + max(capa[0], capa[2])

def hojas(capa):
    return 1 if capa is None else capa[0] + capa[2]

def nodos(capa):
    return 0 if capa is None else capa[0] + 1 + capa[2]

def hoja_o_nodo(izq=None, valor=None, der=None):
    return None if valor is None else (izq, valor, der)

# El árbol de la galería: raíz 5; a la izquierda 3; a la derecha 4, con hijo izquierdo 1.
ARBOL = hoja_o_nodo(hoja_o_nodo(valor=3), 5, hoja_o_nodo(hoja_o_nodo(valor=1), 4))
# Otro árbol, para predecir antes de ejecutar: raíz 7; a la izquierda 2, con hijo izquierdo 8;
# a la derecha 6, con hijo derecho 9, que tiene hijo izquierdo 4.
OTRO = hoja_o_nodo(hoja_o_nodo(hoja_o_nodo(valor=8), 2), 7,
                   hoja_o_nodo(None, 6, hoja_o_nodo(hoja_o_nodo(valor=4), 9)))

if __name__ == "__main__":
    for nombre, phi in [("suma", suma), ("altura", altura), ("hojas", hojas), ("nodos", nodos)]:
        print(f"{nombre}: {cata(phi)(ARBOL)}")
    print("otro árbol:", ", ".join(f"{n} {cata(phi)(OTRO)}" for n, phi in [("suma", suma), ("altura", altura), ("hojas", hojas)]))

    # Reconstruir: el álgebra que vuelve a poner cada nodo es la identidad.
    print("cata(estructura) es la identidad:", cata(lambda capa: capa)(ARBOL) == ARBOL)

    # map es un cata, y fold después de map es un solo fold (fusión).
    def mapa(f):
        return cata(lambda c: None if c is None else (c[0], f(c[1]), c[2]))

    def cuadrado(x):
        return x * x

    dos_pasadas = cata(suma)(mapa(cuadrado)(ARBOL))
    una_pasada = cata(lambda c: 0 if c is None else c[0] + cuadrado(c[1]) + c[2])(ARBOL)
    print(f"suma de cuadrados: dos pasadas {dos_pasadas}, una pasada {una_pasada}")

    # Fusión con h después del fold: solo vale si h es un morfismo de álgebras.
    def doble(x):
        return 2 * x

    def suma_doble(capa):
        return 0 if capa is None else capa[0] + 2 * capa[1] + capa[2]

    print(f"doble(suma) = {doble(cata(suma)(ARBOL))}, cata(suma_doble) = {cata(suma_doble)(ARBOL)}")

    def mas_uno(x):
        return x + 1

    def intento(capa):
        return 1 if capa is None else capa[0] + capa[1] + capa[2]

    print(f"suma(árbol) + 1 = {mas_uno(cata(suma)(ARBOL))}, cata(intento) = {cata(intento)(ARBOL)}")

    def correcto(capa):
        return 1 if capa is None else capa[0] + capa[1] + capa[2] - 1

    print(f"con el álgebra corregida: cata(correcto) = {cata(correcto)(ARBOL)}")
```

El árbol es una tupla `(izq, valor, der)` o `None`: es literalmente un elemento de $F(\mu F)$, así que `out` no hace nada. `fmap` recorre los dos huecos y `cata` es `phi ∘ fmap(cata phi)`. La salida:

```
suma: 13
altura: 3
hojas: 5
nodos: 4
otro árbol: suma 36, altura 4, hojas 7
cata(estructura) es la identidad: True
suma de cuadrados: dos pasadas 51, una pasada 51
doble(suma) = 26, cata(suma_doble) = 26
suma(árbol) + 1 = 14, cata(intento) = 18
con el álgebra corregida: cata(correcto) = 14
```

**Qué observar:** las cuatro funciones solo difieren en el álgebra; `cata` hace toda la recursión. La línea de `doble` es la fusión, que se demuestra abajo. Las dos últimas muestran su condición. `intento` suma 1 en la hoja y repite el nodo de la suma: cuenta un 1 por cada una de las 5 hojas (18), y `mas_uno` no es un morfismo hacia esa álgebra. Sí lo es hacia `correcto`, que además resta 1 en cada nodo: $(i+1)+v+(d+1)-1=(i+v+d)+1$.

### La fusión

**Teorema 11.15** (ley de fusión). Si $h:(A,a)\to(B,b)$ es un morfismo de álgebras, es decir $h\circ a=b\circ Fh$, entonces

$$
h\circ\operatorname{cata}(a)=\operatorname{cata}(b).\tag{11.5}
$$

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion).** La composición $h\circ\operatorname{cata}(a)$ es un morfismo $(\mu F,\text{in})\to(B,b)$, porque los morfismos de álgebras se componen: $h\circ\operatorname{cata}(a)\circ\text{in}=h\circ a\circ F\operatorname{cata}(a)=b\circ Fh\circ F\operatorname{cata}(a)=b\circ F(h\circ\operatorname{cata}(a))$. Por [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico) es $\operatorname{cata}(b)$. $\blacksquare$

∎

*Diagrama: **La fusión.** Dos cuadrados que conmutan, pegados. La composición de abajo es entonces un morfismo desde la inicial, y solo hay uno.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-9))

Lo que se gana es eficiencia: un recorrido en vez de dos, y sin construir la estructura intermedia. El caso más usado es `fold` después de `map`. Con $F(A,X)=1+A\times X$, el mapa de $f:A\to B$ es un catamorfismo, $\operatorname{map}f=\operatorname{cata}(\text{in}_B\circ F(f,\operatorname{id}))$. En general, sea $F$ un **bifuntor** (*bifunctor*: un funtor de dos argumentos) tal que cada $F(A,-)$ tiene álgebra inicial, como $1+A\times X$ o el de los árboles, $1+X\times A\times X$.

**Corolario 11.16** (fold después de map). Para $\varphi:F(B,C)\to C$, $\operatorname{cata}(\varphi)\circ\operatorname{map}f=\operatorname{cata}(\varphi\circ F(f,\operatorname{id}_C))$. Además $\operatorname{map}$ es un funtor.

**Demostración · [Corolario 11.16](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fold-map).** Sea $h=\operatorname{cata}(\varphi)$, que cumple $h\circ\text{in}_B=\varphi\circ F(\operatorname{id},h)$. Como $F$ es un bifuntor, $F(\operatorname{id},h)\circ F(f,\operatorname{id})=F(f,\operatorname{id})\circ F(\operatorname{id},h)$, así que

$$
h\circ\big(\text{in}_B\circ F(f,\operatorname{id})\big)=\big(\varphi\circ F(f,\operatorname{id})\big)\circ F(\operatorname{id},h).
$$

Eso es la condición de [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion) con $b=\varphi\circ F(f,\operatorname{id})$: sale la igualdad. Funtorialidad: $\operatorname{map}\operatorname{id}=\operatorname{cata}(\text{in})=\operatorname{id}$, y con $\varphi=\text{in}_C\circ F(g,\operatorname{id})$,

$$
\operatorname{map}g\circ\operatorname{map}f=\operatorname{cata}(\text{in}_C\circ F(g,\operatorname{id})\circ F(f,\operatorname{id}))=\operatorname{cata}(\text{in}_C\circ F(g\circ f,\operatorname{id}))=\operatorname{map}(g\circ f).
$$

$\blacksquare$

∎

Es la demostración prometida para el árbol, ahora sin una sola inducción: toda la inducción está metida en la inicialidad.

> **Laboratorio interactivo: La fusión: compara fold después de map con un solo fold, paso a paso, sobre la misma lista**
>
> Arriba, dos pasadas con una lista intermedia; abajo, un solo recorrido que aplica $f$ mientras combina. Avanza y mira que los acumuladores coinciden casilla por casilla. Con la lista inicial $[3,1,4,1,5]$, $f$ el doble y la suma, ambos dan 28.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-4

### Anamorfismos

Invierte todas las flechas. Una **F-coálgebra** (*coalgebra*) es $c:S\to FS$: desde un estado $S$, dice qué capa se observa y en qué estados quedan los huecos. La **coálgebra final** (*final coalgebra*) $(\nu F,\text{out})$ es el objeto final de las coálgebras, y el morfismo único $S\to\nu F$ es el **anamorfismo** (*anamorphism*, *unfold*) de $c$. Por dualidad ([cap. 2](https://aaramirez.github.io/mate-teoria-de-categorias/02-morfismos-y-dualidad.html)), $\text{out}$ es un isomorfismo (ejercicio 8). Cuando $\mu F$ y $\nu F$ coinciden, como en Haskell (y entonces puede no terminar), o cuando la coálgebra siempre termina (una **coálgebra recursiva**, *recursive coalgebra*), se puede encadenar `ana` y luego `cata`: es un **hilomorfismo** (*hylomorphism*), que despliega y pliega sin guardar la estructura, como el factorial (generar $n,n-1,\dots,1$ y multiplicar).

En $\mathbf{Set}$, $\mu F$ y $\nu F$ suelen ser distintos: para $1+A\times X$, $\mu F$ son las listas finitas y $\nu F$, las finitas e infinitas. En Haskell son **el mismo** tipo `Fix (ListF a)`: como se evalúa solo lo que se pide, un valor infinito es legítimo. La razón de fondo es que los tipos de Haskell no se modelan con conjuntos, sino con dominios con $\bot$. El precio: `cata` sobre una lista infinita puede no terminar, así que en $\mathbf{Tip}$ (total) hay que separar los datos **inductivos** (*inductive*: finitos, se construyen) de los **coinductivos** (*coinductive*: pueden no acabar, se observan), como hacen Agda y Rocq.

*Diagrama: **El mismo funtor, dos extremos.** El álgebra inicial se construye y se consume con `cata`; la coálgebra final se observa y se llena con `ana`. En Haskell comparten tipo.* ([ver el diagrama](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-diagrama-10))

### Práctica (en el navegador): ListF, Fix y cata en Haskell

Abre [play.haskell.org](https://play.haskell.org/) (sin registro), pega el programa y pulsa **Run**.

1. Antes de ejecutar, decide qué imprime la tercera línea, `(suma (mapa (* 2) ys), ...)`, que usa otra lista, `ys`.
2. Pégalo y ejecútalo.

```
-- Listas como punto fijo, con cata y ana.
data ListF a r = Nil | Cons a r

instance Functor (ListF a) where
  fmap _ Nil        = Nil
  fmap g (Cons a r) = Cons a (g r)

newtype Fix f = In { out :: f (Fix f) }

cata :: Functor f => (f b -> b) -> Fix f -> b
cata phi = phi . fmap (cata phi) . out

ana :: Functor f => (s -> f s) -> s -> Fix f
ana psi = In . fmap (ana psi) . psi

desde :: [a] -> Fix (ListF a)
desde = ana (\xs -> case xs of [] -> Nil; y : ys -> Cons y ys)

largo :: Fix (ListF a) -> Int
largo = cata (\l -> case l of Nil -> 0; Cons _ n -> n + 1)

suma :: Fix (ListF Int) -> Int
suma = cata (\l -> case l of Nil -> 0; Cons a s -> a + s)

mapa :: (a -> b) -> Fix (ListF a) -> Fix (ListF b)
mapa f = cata (\l -> case l of Nil -> In Nil; Cons a r -> In (Cons (f a) r))

aLista :: Fix (ListF a) -> [a]
aLista = cata (\l -> case l of Nil -> []; Cons a r -> a : r)

-- Una coálgebra que nunca dice Nil: el estado es un par de Fibonacci.
fibonacci :: Fix (ListF Integer)
fibonacci = ana (\(a, b) -> Cons a (b, a + b)) (0, 1)

tomar :: Int -> Fix (ListF a) -> [a]
tomar 0 _ = []
tomar n (In l) = case l of Nil -> []; Cons a r -> a : tomar (n - 1) r

primero :: Fix (ListF a) -> Maybe a
primero = cata (\l -> case l of Nil -> Nothing; Cons a _ -> Just a)

main :: IO ()
main = do
  let xs = desde [3, 1, 4, 1, 5]
      ys = desde [6, 2, 9, 5]
  print (largo xs, suma xs)
  print (aLista (mapa (* 2) xs))
  print (suma (mapa (* 2) ys), cata (\l -> case l of Nil -> 0; Cons a s -> 2 * a + s) ys)
  print (tomar 10 fibonacci)
  print (primero fibonacci)
```

3. La salida, probada con GHC 9.4.8:

```
(5,14)
[6,2,8,2,10]
(44,44)
[0,1,1,2,3,5,8,13,21,34]
Just 0
```

4. Cambia la última línea a `print (largo fibonacci)` y ejecuta: el recorrido no acaba nunca, así que el sitio corta el programa a los pocos segundos con un error, quizá sin mostrar siquiera las líneas anteriores.

**Qué observar:** `largo` y `suma` caben en una línea cada uno, porque solo escriben el álgebra. La pareja `(44,44)` es la fusión. `tomar 10 fibonacci` termina aunque `fibonacci` sea infinita, y `primero fibonacci` también, porque su álgebra no mira la cola: la pereza deja que un `cata` termine sobre un flujo cuando no lo recorre entero. `largo`, que sí lo necesita entero, no termina.

## Coálgebras, flujos infinitos y comónadas en una sección

Una coálgebra es una **máquina de estados** vista desde fuera: cada vez que se le pregunta, entrega algo y pasa a otro estado. Los flujos (*streams*) son el caso más puro.

**Teorema 11.17** (los flujos son la coálgebra final). En $\mathbf{Set}$, para $F(X)=A\times X$: el álgebra inicial es $\varnothing$, y la coálgebra final son las sucesiones $A^{\mathbb N}$ con $\text{out}(s)=(s_0,\;n\mapsto s_{n+1})$.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-flujos).** **Inicial.** Un álgebra es $a:A\times X\to X$, y $\varnothing$ con la función vacía $A\times\varnothing\to\varnothing$ es una. La única función $\varnothing\to X$ es un morfismo (la condición se comprueba sobre el conjunto vacío), así que es inicial. **Final.** Una coálgebra es $c=\langle o,n\rangle:S\to A\times S$. Un morfismo $h:S\to A^{\mathbb N}$ cumple $\text{out}\circ h=(\operatorname{id}\times h)\circ c$, es decir $h(x)_0=o(x)$ y $h(x)_{k+1}=h(n(x))_k$. Existencia: $h(x)_k=o(n^k(x))$ cumple las dos. Unicidad: por inducción en $k$, $h(x)_0=o(x)$ queda fijado, y $h(x)_{k+1}=h(n(x))_k=o(n^k(n(x)))=o(n^{k+1}(x))$. $\blacksquare$

∎

Fibonacci es la coálgebra $S=\mathbb N^2$, $(a,b)\mapsto(a,(b,a+b))$; su anamorfismo desde $(0,1)$ es la sucesión $0,1,1,2,3,5,\dots$. Los primos son otra: el estado guarda el candidato y los primos hallados.

> **Laboratorio interactivo: Un flujo infinito: arma una coálgebra (Fibonacci, los primos) y mira el unfold producir términos bajo pedido**
>
> Cada botón llama a la coálgebra una vez más: calcula un término y guarda el estado. Elige otra regla y sus semillas; «bits» muestra una rama de $1+A\times X$ que termina. Marca «extend» para ver la comónada de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#11-lab-5

Las mónadas envuelven resultados; las **comónadas** (*comonads*) envuelven **contextos**. Son el dual: se puede extraer un valor y repetir el contexto.

**Definición 11.18** (comónada). Una **comónada** $(W,\varepsilon,\delta)$ en $\mathcal C$ es un endofuntor $W$ con $\varepsilon:W\Rightarrow\operatorname{id}$ (extraer) y $\delta:W\Rightarrow WW$ (duplicar) tales que, para cada $A$,

$$
\begin{gathered}\varepsilon_{WA}\circ\delta_A=\operatorname{id},\\ W\varepsilon_A\circ\delta_A=\operatorname{id},\\ \delta_{WA}\circ\delta_A=W\delta_A\circ\delta_A.\end{gathered}\tag{11.6}
$$

**Proposición 11.19** (los flujos son una comónada). Con $WA=A^{\mathbb N}$, $Wf(s)=f\circ s$, $\varepsilon(s)=s_0$ y $\delta(s)_n=(k\mapsto s_{n+k})$, $(W,\varepsilon,\delta)$ es una comónada.

**Demostración · [Proposición 11.19](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-str).** $W$ es un funtor porque componer funciones es asociativo. $\varepsilon$ y $\delta$ son naturales porque $f$ se aplica término a término: $f(s_0)$ y $f(s_{n+k})$ son lo mismo antes o después. $\varepsilon\delta(s)=\delta(s)_0=(k\mapsto s_k)=s$, y $W\varepsilon\,\delta(s)$ tiene término $n$ igual a $\delta(s)_{n,0}=s_n$. Coasociatividad: $\delta_{WA}(\delta s)_{m,n,k}=\delta(s)_{m+n,k}=s_{m+n+k}$ y $(W\delta)(\delta s)_{m,n,k}=\delta(\delta(s)_m)_{n,k}=\delta(s)_{m,n+k}=s_{m+n+k}$. $\blacksquare$

∎

La operación útil es **extender** (*extend*): dada $g:WA\to B$, una regla local que mira el futuro del flujo, $\operatorname{extend}(g)=Wg\circ\delta:WA\to WB$ la aplica en cada posición. Con $g(s)=s_0+s_1$, el flujo de Fibonacci se vuelve $1,2,3,5,8,\dots$: el mismo, corrido dos lugares. Las medias móviles, los autómatas celulares y los filtros de imágenes (con un foco en una cuadrícula) son `extend`. Uustalu y Vene usaron comónadas para dar semántica al cálculo dependiente del contexto.

> **En la práctica.** **Dónde vive esto.** En Haskell, el paquete [`recursion-schemes`](https://hackage.haskell.org/package/recursion-schemes) trae `cata`, `ana` e `hylo` sobre una clase de funtores base, y [`comonad`](https://hackage.haskell.org/package/comonad) la clase `Comonad` con `extract`, `duplicate` y `extend`. Fuera de Haskell, el mismo patrón aparece como [`Iterator::fold`](https://doc.rust-lang.org/std/iter/trait.Iterator.html) en Rust, [`functools.reduce`](https://docs.python.org/3/library/functools.html) en Python, [`Array.prototype.reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) en JavaScript y [`Aggregate`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.aggregate) en LINQ (*Language Integrated Query*, las consultas integradas de C#), y el `unfold` perezoso como los generadores. En Lean, mathlib define las álgebras de un endofuntor y prueba el lema de Lambek como [`CategoryTheory.Endofunctor.Algebra.Initial.str_isIso`](https://leanprover-community.github.io/mathlib4_docs/Mathlib/CategoryTheory/Endofunctor/Algebra.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Para $F(X)=2+X^2$, calcula $\lvert F^n\varnothing\rvert$ con $n=0,\dots,4$.

**Pista.** El tamaño de $F(X)$ es $2+\lvert X\rvert^2$.

**Solución.** $0$, $2+0=2$, $2+4=6$, $2+36=38$, $2+1444=1446$.

**Ejercicio 11.2** ★☆☆. Escribe el álgebra que da el producto de los datos de un árbol y calcula el resultado en el árbol de ejemplo.

**Pista.** El neutro del producto es el valor de la hoja.

**Solución.** $\varphi(\text{hoja})=1$, $\varphi(i,v,d)=i\cdot v\cdot d$. Desde abajo: el nodo 1 vale 1, el nodo 4 vale $1\cdot4\cdot1=4$, el nodo 3 vale 3 y la raíz $3\cdot5\cdot4=60$.

**Ejercicio 11.3** ★★☆. Demuestra que las transformaciones naturales $\eta_X:X\times X\to X$ en $\mathbf{Set}$ son solo las dos proyecciones.

**Pista.** Usa el conjunto $2=\{1,2\}$ y $g:2\to X$ con $g(1)=x$ y $g(2)=y$.

**Solución.** Por naturalidad, $\eta_X(x,y)=\eta_X(g1,g2)=g(\eta_2(1,2))$. El valor $\eta_2(1,2)$ es $1$ o $2$ y no depende de $X$, $x$ ni $y$. Si es $1$, $\eta_X(x,y)=x$ para todo $X$; si es $2$, $\eta_X(x,y)=y$. Ambas son naturales.

**Ejercicio 11.4** ★★☆. Halla el álgebra inicial y la coálgebra final del funtor constante $F(X)=B$ y del funtor identidad en $\mathbf{Set}$.

**Pista.** Para el constante, un álgebra es una función $B\to X$; para la identidad, una función $X\to X$.

**Solución.** Constante: la inicial es $(B,\operatorname{id})$, pues un morfismo a $(X,a)$ debe ser $h=a$; dualmente la final es $(B,\operatorname{id})$. Identidad: la inicial es $\varnothing$ con la función vacía (hay una sola función desde $\varnothing$ y conmuta). La final es $1$ con la identidad: la única función $X\to1$ conmuta.

**Ejercicio 11.5** ★★☆. Con la fusión, demuestra que para todo árbol $t$ de enteros, el doble de la suma de $t$ es la suma del árbol con cada dato duplicado.

**Pista.** Toma $h(x)=2x$, $a$ el álgebra de la suma, y $b(i,v,d)=i+2v+d$.

**Solución.** $h(a(i,v,d))=2i+2v+2d$ y $b(Fh(i,v,d))=b(2i,v,2d)=2i+2v+2d$; en la hoja, $2\cdot0=0$. Luego $h$ es un morfismo y $h\circ\operatorname{cata}a=\operatorname{cata}b$. Por [Corolario 11.16](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fold-map), $\operatorname{cata}b$ es la suma después de duplicar cada dato.

**Ejercicio 11.6** ★★★. Demuestra que $\langle\operatorname{cata}a,\operatorname{cata}b\rangle=\operatorname{cata}\langle a\circ F\pi_1,\;b\circ F\pi_2\rangle$ y úsalo para calcular en un recorrido el promedio de $[3,1,4,1,5]$.

**Pista.** Comprueba que la pareja es un morfismo, componente a componente, y usa [Proposición 11.14](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-cata-unico).

**Solución.** Sea $h=\langle\operatorname{cata}a,\operatorname{cata}b\rangle$. Entonces $\pi_1h\,\text{in}=a\,F(\operatorname{cata}a)=a\,F\pi_1\,Fh$ y $\pi_2h\,\text{in}=b\,F\pi_2\,Fh$. Por la unicidad del producto, $h\,\text{in}=\langle a\,F\pi_1,b\,F\pi_2\rangle\,Fh$, y por la unicidad del cata, $h$ es ese catamorfismo. Con la suma y la longitud, la pareja en $[3,1,4,1,5]$ es $(14,5)$: promedio $2{,}8$.

**Ejercicio 11.7** ★★★. El espejo de un árbol es $\operatorname{cata}(\text{in}\circ\sigma)$, con $\sigma(i,v,d)=(d,v,i)$ y la hoja fija. Demuestra que el espejo del espejo es la identidad.

**Pista.** Comprueba que el espejo es un morfismo de $(\mu F,\text{in}\circ\sigma)$ en $(\mu F,\text{in})$ y usa la fusión.

**Solución.** Sea $e$ el espejo: $e\,\text{in}=\text{in}\,\sigma\,Fe$. Como $\sigma$ es natural, $\sigma\,Fe=Fe\,\sigma$, y $\sigma\circ\sigma=\operatorname{id}$. Entonces $e\,\text{in}\,\sigma=\text{in}\,\sigma\,Fe\,\sigma=\text{in}\,\sigma\sigma\,Fe=\text{in}\,Fe$: es un morfismo de $(\mu F,\text{in}\,\sigma)$ a $(\mu F,\text{in})$. Por [Teorema 11.15](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#cat11-fusion), $e\circ e=e\circ\operatorname{cata}(\text{in}\,\sigma)=\operatorname{cata}(\text{in})=\operatorname{id}$.

**Ejercicio 11.8** ★★★. Demuestra que en una coálgebra final $(\nu F,\text{out})$, la flecha $\text{out}$ es un isomorfismo.

**Pista.** Dualiza la demostración de Lambek: $(F\nu F,F\,\text{out})$ es una coálgebra.

**Solución.** Hay un único $h:F\nu F\to\nu F$ con $\text{out}\circ h=Fh\circ F\,\text{out}$. $\text{out}$ es un morfismo de $(\nu F,\text{out})$ en $(F\nu F,F\text{out})$, así que $h\circ\text{out}$ es un morfismo de la final en sí misma y por tanto es $\operatorname{id}$. Entonces $\text{out}\circ h=Fh\circ F\text{out}=F(h\circ\text{out})=\operatorname{id}$.

**Ejercicio 11.9** ★★☆. Comprueba que $WX=E\times X$, con $\varepsilon(e,x)=x$ y $\delta(e,x)=(e,(e,x))$, es una comónada.

**Pista.** Escribe las tres igualdades de [(11.6)](https://aaramirez.github.io/mate-teoria-de-categorias/11-categorias-y-programacion.html#eq:cat11-comonada) sobre un elemento $(e,x)$.

**Solución.** $\varepsilon_{W}\delta(e,x)=\varepsilon(e,(e,x))=(e,x)$. $W\varepsilon\,\delta(e,x)=(e,\varepsilon(e,x))=(e,x)$. $\delta_W\delta(e,x)=(e,(e,(e,x)))=W\delta\,\delta(e,x)$. Es la comónada del **entorno**: un valor junto a una configuración que se puede leer en cualquier momento.

## Con la IA

### Prompt para la IA: Ayúdame a escribir álgebras

```
Dame un problema sobre un árbol o una lista (por ejemplo, «está ordenado» o «la mayor profundidad de un dato dado») y pregúntame cuál es el portador y el álgebra. Si el resultado de un nodo no se puede calcular de los resultados de sus hijos, no me des la solución: pregúntame qué dato extra debe devolver cada hijo.
```

### Prompt para la IA: Revisa mi teorema gratis

```
Te paso una firma polimórfica y la ley que creo que se deduce de ella. Comprueba cuál es el funtor de la entrada y el de la salida, si hay parámetros contravariantes o restricciones, y dame un contraejemplo si la ley es falsa.
```

## La idea clave

Un tipo recursivo no es una construcción ingeniosa del lenguaje: es la solución más pequeña de $X\cong FX$, y la «más pequeña» tiene una propiedad precisa, de la que sale todo. Recorrer es la única flecha; las leyes de fusión son la unicidad; y lo que no termina es el dual, la coálgebra final. **Un tipo recursivo es un álgebra inicial, y toda función definida por recursión estructural es su único morfismo a otra álgebra.**

## Pruébate

### Pruébate

- **¿Qué dice el lema de Lambek?**
  Respuesta: La estructura $\text{in}$ de un álgebra inicial es un isomorfismo.
- **¿Por qué $\mathcal P$ no tiene álgebra inicial?**
  Respuesta: Lambek daría $\mathcal P(\mu)\cong\mu$, contra Cantor.
- **¿Qué se necesita para escribir $h\circ\operatorname{cata}(a)=\operatorname{cata}(b)$?**
  Respuesta: Que $h$ sea un morfismo de álgebras: $h\circ a=b\circ Fh$.
- **¿Cuántas funciones naturales $a\to a$ hay en $\mathbf{Set}$?**
  Respuesta: Una, la identidad.
- **¿Qué son $\mu F$ y $\nu F$ para $A\times X$?**
  Respuesta: El vacío y los flujos $A^{\mathbb N}$.
- **¿Por qué `sort` no es natural para toda función?**
  Respuesta: Porque mira el orden; conmuta solo con las que lo conservan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un esquema de recursión más fuerte que `cata`, como el paramorfismo, y cuándo hace falta?
   Pista: busca «paramorphism recursion schemes».
2. ¿Cómo garantiza un comprobador de totalidad que una definición recursiva termina, y en qué se diferencia de la productividad?
   Pista: busca «productivity corecursion guarded».
3. ¿Qué dice el teorema de coincidencia de límites y colímites de Smyth y Plotkin sobre los tipos recursivos?
   Pista: busca «limit colimit coincidence domain theory».
4. ¿Qué es la bisimulación (*bisimulation*) y cómo se usa para probar que dos flujos son iguales?
   Pista: busca «coinduction bisimulation streams».
5. ¿Cómo cambian los teoremas gratis cuando el lenguaje tiene `seq`?
   Pista: busca «free theorems in the presence of seq».

## Para saber más

### Para saber más

- [Theorems for free! (Wadler)](https://homepages.inf.ed.ac.uk/wadler/topics/parametricity.html) · la página del autor sobre parametricidad, con el artículo de 1989, en inglés
- [Initial algebra of an endofunctor, nLab](https://ncatlab.org/nlab/show/initial+algebra+of+an+endofunctor) · definición, Lambek y el teorema de Adámek, en inglés
- [F-coalgebra](https://en.wikipedia.org/wiki/F-coalgebra) · coálgebras y coálgebra final, en inglés
- [Functional Programming with Bananas, Lenses, Envelopes and Barbed Wire](https://maartenfokkinga.github.io/utwente/mmf91m.pdf) · Meijer, Fokkinga y Paterson, donde se nombran cata y ana, en inglés
- [Hask, en la wiki de Haskell](https://wiki.haskell.org/Hask) · por qué los tipos de Haskell no son del todo una categoría, en inglés
- [Comonad, nLab](https://ncatlab.org/nlab/show/comonad) · definición y ejemplos, en inglés
- [Data.Functor.Foldable](https://hackage.haskell.org/package/recursion-schemes/docs/Data-Functor-Foldable.html) · la documentación de recursion-schemes, en inglés
