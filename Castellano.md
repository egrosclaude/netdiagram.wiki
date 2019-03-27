# netdiagram

Una herramienta de línea de comandos para preparar diagramas de topologías de red rápidamente

## Abstract

Escribiendo exactamente esto:

`S1-H1..H3;   S1-R1;   R1-S2;   S2-H1..H3;  R1/(S1,S2)/(H1..H3)`

obtengo exactamente esto:

![test0](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/test0.png)

## Idea

Los programas WYSIWYG son muy útiles, pero a veces **decir** lo que uno quiere es más rápido que **dibujarlo**.

Yo soy docente de Redes de Computadoras, y soy obsesivo. Preparo cientos de diagramas de topologías de redes para ejemplos, exámenes, etc., y después me paso **horas** alineando y distribuyendo uniformemente los íconos de cada diagrama. Nunca he encontrado una herramienta de diagramación que aliviara esta tarea. Siempre quise contar con una manera rápida de **declarar** la estructura general del diagrama, y dejar que la herramienta se hiciera cargo de centrar, alinear, etc. 
 
Cuando uno ya tiene decidido cuál es la topología, y tiene la imagen mental de cómo debe verse el diagrama: ¿cómo **escribir** de la manera más concisa posible la **estructura visual** del diagrama? O, con más generalidad, ¿cómo describir la estructura de cualquier documento bidimensional?


## Algoritmo

Pensé en dos operaciones de composición para los diagramas: **apilar** y **reunir** (**stack** & **array**). Uno apila las cosas que van una encima de la otra, y reúne cosas que van lado a lado. Eso es todo. Apilar (**stack**) y reunir (**array**) se usan como operadores. Con estas dos primitivas uno puede linealizar la estructura de un documento bidimensional. Para esto se asignan unos símbolos a los operadores y se asocia con paréntesis. Yo elegí el símbolo `/` para apilar y `,` para reunir (además de sus abreviaturas para muchos operandos indexados, i.e. `A1/A2/A3 = A1//A3` y `A1,A2,A3 = A1..A3`). El diagrama ejemplo, arriba, puede verse como un apilamiento de tres capas, donde tenemos un elemento (R1) en la cima, una reunión de dos (S1, S2) en el medio, y una reunión de tres (H1..H3) abajo. Entonces, puedo escribir `R1/(S1,S2)/(H1..H3)` para describir sin ambigüedad mi diseño.

La parte especial de esto es que necesitamos tratar esta estructura como árbol. Mi script conoce la gramática de las expresiones lineales. El script analiza la expresión y elabora el árbol de sintaxis abstracta (AST). Por ejemplo, el ejemplo anterior `R1/(S1,S2)/(H1..H3)` tiene el siguiente árbol de sintaxis abstracta:

![AST](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/ast.png)

Las hojas de este árbol son los bloques que van a ser representados gráficamente. Los nodos interiores son las operaciones de apilado o reunión. **Nótese que este árbol no tiene nada que ver con la forma como están conectados los nodos en la topología de red**, sino que solamente describe cómo se organizan visualmente los bloques gráficos. Podría diagramar con la misma técnica cualquier cosa que involucrara bloques de contenido gráfico arbitrario. Así que el árbol AST de más arriba en verdad describe una clase de documentos que se parecen estructuralmente entre sí y sólo difieren en las hojas.

Cada bloque hoja tiene asociada una forma gráfica rectangular con su propio ancho y alto, conocidos. El algoritmo que computa el contenedor (bounding box) de cada subárbol procede desde abajo hacia arriba, partiendo de las hojas. Si soy una operación de apilado, mi altura es igual a la suma de las alturas de mis hijos, y mi ancho es igual al máximo de los anchos de mis hijos. Si soy una operación de reunión, mi ancho es igual a la suma de los anchos de mis hijos, y mi altura es igual al máximo de las alturas de mis hijos. El ejemplo anterior da la siguiente estructura de árbol treemap:

![ditaa](https://raw.githubusercontent.com/egrosclaude/netdiagram/master/ditaa.png)


Una vez computados todos los contenedores para los nodos internos, se dibuja el árbol en forma top-down.

## Lenguaje

* El script toma un string argumento declarando los enlaces entre los nodos, y su ubicación relativa deseada en el diagrama.
* Los nombres de los nodos son letra+número. R para router, S para switch, H para host.
* Los enlaces se declaran con un guión. R1-S1 significa que el Router 1 está conectado al Switch 1.
* Los enlaces desde un nodo a varios otros nodos pueden abreviarse con elipsis como S1-H1..H4.
* La topología completa es una secuencia de enlaces separados por punto y coma.
* El último componente en el argumento del script es la estructura del diagrama.
  * Nodo A encima de B se escribe A/B.
  * Nodos A y B, lado a lado, se escribe A,B.
  * Nodos A hasta D, ubicados lado a lado, se escribe A,B,C,D o A..D.
  * Nodos A hasta D, apilados, se escribe A/B/C/D o A//D.

## Ejemplos

Aquí hay algunos [ejemplos visualmente interesantes](https://github.com/egrosclaude/netdiagram/wiki/Examples).



## Status y TODO

Experimental, y más desprolijo que el Rancho de la Cambicha. Faltan muchas cosas. Entre ellas:

* Mejorar el código que es deplorable
* Implementar otras estrategias de rendering (SVG, Libre Office Draw, TikZ)
* Ofrecer la capacidad de nombrar y referenciar bloques: e.g. "R1-S1, S1-H1..H3; B1:(R1,S1); B2:(H1..H3); B1/B2"
* Hacer más cómodo el estilo de input (opciones, o leer un archivo de texto)
* Más íconos
* Elegir entre diferentes conjuntos de íconos para diagramar diferentes entidades
* Módulo GUI
* Parametrizar fuente, tamaño de letras, colores, etc.
* Tal vez incluir un bloque VOID para tener mayor control sobre el diseño del diagrama
* Desacoplar el módulo de diseño, para poder declarar templates de diagramas de cualquier cosa, como documentos de texto, páginas HTML...

## Pruébelo

* Se necesita Perl
* `sudo apt-get install libgd-perl`
* `sudo cpan Marpa::R2 GD::Simple Tree::Simple`
* `git clone https://github.com/egrosclaude/netdiagram; cd netdiagram; ./netdiagram.pl "R1-S1; R1/S1" > a.png` y después visualizar a.png
* O bien descargar https://github.com/egrosclaude/netdiagram/archive/master.zip 

## Agradecimientos
* La idea de apilar y reunir (stack/array) puede haber sido sugerida por la interfaz de Glade  (https://glade.gnome.org) 
* Los íconos de equipamiento de red están tomados de la extensión para Libre Office de VRT (http://extensions.libreoffice.org/extension-center/vrt-network-equipment/releases/1.2.0)
* Estoy en deuda con Jeffrey Kegler por su módulo Marpa para Perl, para generación y análisis de AST (http://search.cpan.org/~jkegl/Marpa-R2-3.000000/pod/Marpa_R2.pod)
* La buena gente de Perl Monks me orientó hacia Marpa (http://www.perlmonks.org/?node_id=1151415)
