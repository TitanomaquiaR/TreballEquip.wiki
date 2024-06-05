# Distinciones

Es importante, antes de explicar antes la relevancia de la implementación, entender las diferentes escenas (Casillas) y elementos a tener en cuenta. Al tener 3 apartados muy marcados, se ha decidido dividir en 3 el juego:
1. MainScene.js: Archivo que centraliza todo el código. Mueve jugadores, los actualiza, gestiona el menú de pausa y gestiona las otras escenas
2. DuelScene.js: Gestiona toda la lógica de los duelos: dados, apuestas...
3. StoreScene.js: Gestiona toda la lógica de la tienda

# Pre-Escenas

Antes de empezar un juego nuevo, es importante recalcar en la obtención de los usuarios: nombres y dioses. Se genera una lista de inputs según el nombre introducido. Dejando un espacio para el nombre y un selector de opciones entre dioses/titanes. Una vez guardado todo, entra en juego la lógica del juego.

# MainScene:

Gestión general de todo el juego. Las partes más relevantes es la inicialización de todas las listas, imágenes, fichas, botones, tablero... Una vez inicializado, entra en juego el roll del dado. Y es que cada vez que se tira el dado se verifica diferentes cosas: el movimiento de la ficha y la casilla caída. Al final, se debe verificar en cada iteración de tirada dónde está el jugador, si consigue una victoria o si hay que activar Duelo/Tienda. 

# DuelScene:

Habiendo centralizado el juego, esta escena se encarga de verificar la economía de ambos jugadores y generar una media aritmética de monedas, sugiriendo un duelo justo y equilibrado. También, se da a los jugadores la oportunidad de modificar la cantidad a apostar, impidiendo posibles errores como números negativos o apostar más dinero del que un jugador tenga. Más allá de allí, se tiran los dados y verifica los 3 posibles resultados: victoria / derrota o empate. Al empatar se reinicia la batalla y vuelta a empezar.

# StoreScene:

Aún más sencillo que el duelo, se encarga de comprobar la economía del jugador y verificar si puede o no comprar una pieza de armadura. Al apretar comprar hace esa verificación, comprobando y precaviendo que el jugador pueda comprar más de una con dos barreras: ocultando el botón y aplicando una variable que cambia al comprar

# Otros archivos:

Los demás archivos como el menú o las opciones no son muy relevantes, al final son muy similares a prácticas anteriores y el único trabajo que deben hacer es funcionar con los botones o guardar las variables de las opciones.