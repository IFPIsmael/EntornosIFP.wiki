**El software está implementado en 3 clases:**

Tetris, es la clase principal, que contiene el método main.
Shape, es la encargada de la gestión de las piezas. En ella se definen los tipos de piezas, su composición, operaciones de rotación, etc.
Board, es la encargada de gestionar el tablero y la lógica de juego. En ella se guarda el estado del tablero con la colocación de todas las piezas, se indica cuándo generar una pieza, cómo se realiza el efecto de caída, cuándo borrar una línea completa, etc.