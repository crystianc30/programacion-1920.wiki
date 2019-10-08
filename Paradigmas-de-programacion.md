# Paradigmas de programación
<img src="https://raw.githubusercontent.com/crystianc30/programacion-1920/master/PARADIGMASutpl.jpg" width="500">

   * Un paradigma de programación indica un método de realizar cómputos y la manera en que se deben estructurar y organizar tareas que debe llevar a cabo un programa.
   * Los lenguajes de programación suelen implementar, a menudo de forma parcial, varios paradigmas.
## Tipos de paradigmas
* ### Paradigma Imperativo
  1. Describe cómo debe realizar el cálculo, no el porqué.
  2. Un computo consiste en una serie de sentencias, ejecutadas según un control de flujo ecplícito, que modifican el estado del programa.
  3. Las variables son celdas de memoria que contienen datos (o referencias), pueden ser modificadas, y representan el estado de programa.
  4. Es el estado **_de facto_**
     * Asociados al paradigma imperativo se encuentran los paradigmas procedural, modular, y la programación estructurada.
     * El lenguaje representativo sería FORTRAN-77, junto con COBOL,
BASIC, PASCAL, C, ADA.
     * También lo implementan Java, C++, C#, Eiffel, Python, etc.
* ### Paradigma Declarativo
  1. Describe que se debe cálcular, sin explicitar el cómo.
  2. Las variables son nombres asociados a definiciones, y una vez instanciadas son inmutables.
  3. El control de flujo suele estar asociado a la compsición funcional, la recursividad y/o técnicas de reescritura y unificación.
      * Existen distintos grados de pureza en las variantes del paradigma.
      * Las principales variantes son los paradigmas funcional, lógico, la programación reactiva y los lenguajes descriptivos.
* ### Programación Funcional
   1. Basado en los modelos de cómputo cálculo lambda (Lisp, Scheme) y lógica combinatoria (familia ML, Haskell)
   2. Las funciones son elementos de primer orden
   3. Evaluación por reducción funcional. Técnicas: recursividad, perámetros acumuladores, CPS, Mónadas.
   4. Familia LISP (Common-Lisp, Scheme):
      
      * Basados en **s-expresiones**.
      * Tipado debil.
      * Meta-programación
    5. Familia ML (Miranda, Haskell, Scala):
       * Sistema estricto de tipos (**tipado algebraico**)
       * Concordacia de patrones.
       * Transparencia referencial.
       * Evaluacion perezosa (estructura de datos infinitas)
* ### Programación Lógica
     1. Basado en la lógica de predicados de primer orden.
     

