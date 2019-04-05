### 1. Lista de features e historias de usuario identificados de la especificación.
#### 1.1. Hisorias de Usuario.
```
1.1.1 Como usuario, deseo que se tenga una interfaz gráfica para el juego
    Como usuario, deseo poder poner fichas en una malla de juego
    Como usuario, deseo poder ver el puntaje obtenido por la palabra creada
    Como usuario, deseo poder verificar si la palabra creada existe por medio de un experto en palabras
    Como usuario, deseo remplazar las fichas que utilizé en el turno por nuevas fichas
1.1.2 Como usuario, deseo poder jugar con otras personas
    Como usuario, deseo poder jugar multijugador con mínimo 2 personas y máximo 4 personas
    Como usuario, deseo poder crear una partida o unirme a una partida por medio de un código
    Como usuario, deseo poder ver las letras de los otros jugadores en la malla de juego
    Como usuario, deseo poder crear palabras con las letras de otras personas que ya están en la malla de juego
    Como usuario, deseo poder ver al ganador de la partida
    Como usuario, deseo poder elegir mi nombre en el juego
```

### 2. Distribución de historias de usuario por criticalidad y secuencia.
#### 2.1. Historias de usuario por Criticalidad.
```
2.1.1 Alta
    Como usuario, deseo poder jugar multijugador con mínimo 2 personas y máximo 4 personas
    Como usuario, deseo poder poner fichas en una malla de juego
    Como usuario, deseo remplazar las fichas que utilizé en el turno por nuevas fichas
    Como usuario, deseo poder ver las letras de los otros jugadores en la malla de juego
2.1.2 Media
    Como usuario, deseo poder ver el puntaje obtenido por la palabra creada
    Como usuario, deseo poder crear una partida o unirme a una partida por medio de un código
    Como usuario, deseo poder crear palabras con las letras de otras personas que ya están en la malla de juego
2.1.3 Baja
    Como usuario, deseo poder verificar si la palabra creada existe por medio de un experto en palabras
```

#### 2.2. Historias de usuario por Secuencia.
```
2.2.1 Muy a Menudo
    Como usuario, deseo poder jugar multijugador con mínimo 2 personas y máximo 4 personas
    Como usuario, deseo poder poner fichas en una malla de juego
    Como usuario, deseo remplazar las fichas que utilizé en el turno por nuevas fichas
    Como usuario, deseo poder ver las letras de los otros jugadores en la malla de juego
    Como usuario, deseo poder crear palabras con las letras de otras personas que ya están en la malla de juego
2.2.2 A Menudo
    Como usuario, deseo poder ver el puntaje obtenido por la palabra creada
    Como usuario, deseo poder crear una partida o unirme a una partida por medio de un código
2.2.3 Rara Vez
    Como usuario, deseo poder verificar si la palabra creada existe por medio de un experto en palabras
```

### 3. Plan de iteraciones en forma dedesarrollo incremental.

<a href = ""><img src="https://res.cloudinary.com/dbxmfax2g/image/upload/v1554507257/Plan_de_Iteraciones_Proyecto_1_Datos_2.png" />

 

### 4. Descomposición de cada user story en tareas.
```
Servidor
    Reconocer palabras
    Guardar el diccionario en un archivo
    Actualizar la malla de juego a todos los jugadores conectados
    Mandar Puntuación por palabra creada
    Mandar fichas de juego a los jugadores
    Mandar ganador de la partida
    Conectarse con el cliente por medio de un socket
    Mandarle un SMS al experto en palabras y agregarla al diccionario si la palabra existe
Cliente
    Actualizar malla del jugador mientras pone fichas
    Mandar palabra creada al servidor por una lista enlazada
    Actualizar matriz de juego cuando se termine el turno
    Interfaz gráfica con malla de juego, cola de jugadores e instrucciones del juego
    Mostrar puntaje obtenido por la palabra creada
    Poder crear o unirse a una partida por medio de un código (Cola de jugadores)
```


