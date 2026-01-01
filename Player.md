# Ventana del Jugador

<p align="center">
  <b>Guia completa de la interfaz de juego de XiloAdventures</b>
</p>

---

## Interfaz de Juego

```
+------------------------------------------------------------------+
|  Reiniciar  Guardar  Cargar  Opciones  Info    [x] Usar IA       |
+-----------------------------------------+-----------------------+
|              Imagen de Sala             |  Atributos            |
|                                         |  FUE: 15  CON: 12     |
|       [Imagen panoramica de la          |  INT: 10  DES: 14     |
|        sala actual si existe]           |  CAR: 8               |
|                                         +-----------------------+
+-----------------------------------------|  Oro: 150             |
|                                         +-----------------------+
|           Area de Texto                 |  Hora: 14:30          |
|                                         |  Tarde - Despejado    |
|  [Descripciones, dialogos,              +-----------------------+
|   resultados de comandos,               |  Inventario:          |
|   mensajes del juego]                   |  - Espada oxidada     |
|                                         |  - Llave dorada       |
|                                         |  - Pocion de vida     |
+-----------------------------------------+-----------------------+
|                                         |  Mapa (si activo)     |
|                                         |  +---+                |
|                                         |  | X |---[ ]          |
|                                         |  +---+                |
+-----------------------------------------+-----------------------+
| > [Escribe tu comando aqui...]                                   |
+------------------------------------------------------------------+
```

---

## Barra de Herramientas

| Icono | Funcion | Descripcion |
|:-----:|---------|-------------|
| Reiniciar | **Reiniciar** | Reinicia la partida desde el principio |
| Guardar | **Guardar** | Guarda el estado actual (`.xas`) |
| Cargar | **Cargar** | Carga una partida guardada |
| Opciones | **Opciones** | Abre configuracion de sonido, IA y fuente |
| Info | **Info** | Muestra informacion del juego |

**Ejemplo de uso de la barra:**
```
Situacion: Acabas de resolver un puzzle importante.

1. Clic en "Guardar"
2. Aparece dialogo para elegir ubicacion
3. Nombre sugerido: "MiMundo_partida.xas"
4. Clic en "Guardar"
5. Mensaje: "Partida guardada correctamente"

Mas tarde, si necesitas volver:
1. Clic en "Cargar"
2. Selecciona tu archivo .xas
3. Continuas exactamente donde lo dejaste
```

### Checkbox "Usar IA"

Ubicado en la esquina superior derecha:

| Estado | Comportamiento |
|--------|----------------|
| **Activado** | Comandos naturales, TTS activo, requiere Docker |
| **Desactivado** | Solo comandos estandar, sin voz, no requiere Docker |

**Ejemplo con IA activada:**
```
> quiero coger eso que brilla ahi
(Consultando a la IA)...
-> Interpretado como: coger gema
Has cogido la gema brillante.
```

**Ejemplo sin IA (comando estandar):**
```
> coger gema
Has cogido la gema brillante.
```

---

## Comandos del Jugador

### Movimiento

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `ir` | `ve`, `andar`, `caminar` | Movimiento general |
| `norte` | `n` | Ir hacia el norte |
| `sur` | `s` | Ir hacia el sur |
| `este` | `e` | Ir hacia el este |
| `oeste` | `o` | Ir hacia el oeste |
| `noreste` | `ne` | Ir hacia el noreste |
| `noroeste` | `no` | Ir hacia el noroeste |
| `sureste` | `se` | Ir hacia el sureste |
| `suroeste` | `so` | Ir hacia el suroeste |
| `arriba` | `subir`, `a` | Subir escaleras, etc. |
| `abajo` | `bajar`, `b` | Bajar escaleras, etc. |

**Ejemplo 1 - Movimiento simple:**
```
> norte
Caminas hacia el norte...

Bosque Oscuro
Un denso bosque donde la luz apenas penetra.
Puedes ir al sur o al este.
```

**Ejemplo 2 - Usando alias:**
```
> n
Caminas hacia el norte...

> s
Caminas hacia el sur...

> subir
Subes las escaleras...

Torre del Mago
Una habitacion circular llena de libros y artefactos magicos.
```

**Ejemplo 3 - Movimiento bloqueado:**
```
> ir norte
No puedes ir hacia el norte. La puerta esta cerrada.

> ir oeste
No hay salida hacia el oeste.
```

**Ejemplo 4 - Movimiento con descripcion:**
```
> ve al este
Te adentras en el pasillo oscuro...

Pasillo de las Estatuas
Estatuas de antiguos reyes te observan desde ambos lados.
Puedes ir al norte, sur u oeste.
Hay una puerta al este.
```

---

### Exploracion

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `examinar` | `x`, `mirar`, `ex` | Examina cualquier cosa |
| `leer` | `lee` | Lee textos (libros, carteles) |
| `mirar` | `ver` | Mira alrededor (describe la sala) |

**Ejemplo 1 - Examinar objeto:**
```
> examinar espada
La espada oxidada ha visto mejores dias.
Aunque oxidada, todavia podria servir en un combate.
Es un arma de una mano.
Peso: 1500 gramos
Valor: 15 monedas
```

**Ejemplo 2 - Examinar NPC:**
```
> x guardian
El guardian es un hombre corpulento con armadura de placas.
Tiene una expresion seria y vigila la entrada con atencion.
Lleva una alabarda y un escudo con el emblema del rey.
```

**Ejemplo 3 - Examinar puerta:**
```
> examinar puerta
Una pesada puerta de roble reforzada con hierro.
Esta cerrada con llave.
Parece que necesitas una llave especial para abrirla.
```

**Ejemplo 4 - Examinar la sala:**
```
> mirar
Taberna del Dragon Rojo
El aroma a cerveza y estofado llena el aire.
Varios parroquianos beben en las mesas de madera.
Hay una barra al norte y una escalera al este.
Puedes ver: una jarra de cerveza, una moneda en el suelo.
El tabernero esta detras de la barra.
```

**Ejemplo 5 - Leer un texto:**
```
> leer pergamino
Desenrollas el pergamino y lees:

"Al valiente aventurero que encuentre este mensaje:
La llave del tesoro esta oculta donde los muertos
descansan. Busca bajo la luz de la luna llena."

Firmado: Aldric el Sabio
```

**Ejemplo 6 - Leer un cartel:**
```
> leer cartel
El cartel dice:

"TABERNA DEL DRAGON ROJO
Abierto de 6:00 a 22:00
Habitaciones disponibles - 10 monedas/noche
No se admiten orcos"
```

---

### Inventario

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `inventario` | `inv`, `i` | Muestra tus objetos |
| `coger` | `tomar`, `recoger`, `agarrar` | Recoge un objeto |
| `soltar` | `dejar`, `tirar` | Suelta un objeto |
| `dar` | `entregar`, `regalar` | Da objeto a NPC |

**Ejemplo 1 - Ver inventario:**
```
> inventario
Llevas:
- La espada oxidada
- Una llave dorada
- Dos pociones de vida
- El mapa antiguo

Total: 4 objetos
Peso: 2.3 kg
```

**Ejemplo 2 - Inventario vacio:**
```
> inv
No llevas nada.
```

**Ejemplo 3 - Coger objeto:**
```
> coger llave
Has cogido la llave dorada.
```

**Ejemplo 4 - Coger todo:**
```
> coger todo
Has cogido la moneda de plata.
Has cogido el pergamino.
Has cogido la vela.
```

**Ejemplo 5 - Coger todo menos algo:**
```
> coger todo menos la piedra
Has cogido la antorcha.
Has cogido el hueso.
Dejas la piedra donde estaba.
```

**Ejemplo 6 - No puedes coger:**
```
> coger estatua
La estatua esta fijada al suelo. No puedes cogerla.

> coger tabernero
No puedes coger al tabernero!
```

**Ejemplo 7 - Soltar objeto:**
```
> soltar antorcha
Has dejado la antorcha en el suelo.
```

**Ejemplo 8 - Dar objeto a NPC:**
```
> dar gema al mercader
Le das la gema brillante al mercader.

El mercader la examina con atencion.
Mercader: "Hmm, una gema de buena calidad.
Te doy 50 monedas por ella."
```

**Ejemplo 9 - Dar objeto de mision:**
```
> dar llave al guardian
Le das la llave del calabozo al guardian.

Guardian: "Por fin! Esta es la llave que buscaba.
Como agradecimiento, toma esta recompensa."

Has recibido 100 monedas de oro.
MISION COMPLETADA: Recuperar la llave
```

---

### Interaccion con Puertas

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `abrir` | `abre` | Abre puerta/contenedor |
| `cerrar` | `cierra` | Cierra puerta/contenedor |
| `bloquear` | `cerrar con llave`, `trancar` | Cierra con llave |
| `desbloquear` | `abrir con llave`, `destrancar` | Abre con llave |
| `llamar` | `tocar`, `golpear` | Llama a una puerta |

**Ejemplo 1 - Abrir puerta normal:**
```
> abrir puerta
Abres la puerta de madera.
Chirrrrr... La puerta se abre lentamente.
```

**Ejemplo 2 - Puerta ya abierta:**
```
> abrir puerta
La puerta ya esta abierta.
```

**Ejemplo 3 - Puerta cerrada con llave:**
```
> abrir puerta
La puerta esta cerrada con llave.
Necesitas la llave correcta para abrirla.
```

**Ejemplo 4 - Desbloquear puerta:**
```
> desbloquear puerta
Usas la llave dorada en la cerradura.
Click! La puerta se desbloquea.

> abrir puerta
Abres la pesada puerta.
```

**Ejemplo 5 - Bloquear puerta:**
```
> bloquear puerta
Cierras la puerta con llave.
Ahora esta bloqueada.
```

**Ejemplo 6 - Llamar a puerta:**
```
> llamar puerta
Golpeas la puerta con los nudillos.
TOC TOC TOC

Una voz responde desde el interior:
"Quien es? Que quieres?"
```

**Ejemplo 7 - Nadie responde:**
```
> llamar puerta
Golpeas la puerta repetidamente.
TOC TOC TOC

Nadie responde. La casa parece vacia.
```

**Ejemplo 8 - Puerta de un solo lado:**
```
> abrir puerta
Esta puerta solo se puede abrir desde el otro lado.
Tendras que encontrar otra forma de entrar.
```

---

### Equipamiento

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `equipar` | `eq` | Equipa arma, armadura, casco o escudo |
| `desequipar` | `deseq` | Quita objeto equipado |

**Ranuras de equipamiento:**

| Ranura | Tipos aceptados | Comando ejemplo |
|--------|-----------------|-----------------|
| **Mano derecha** | Arma, Escudo | `equipar espada` |
| **Mano izquierda** | Arma (1 mano), Escudo | `equipar escudo` |
| **Torso** | Armadura | `equipar armadura` |
| **Cabeza** | Casco | `equipar casco` |

**Ejemplo 1 - Equipar arma:**
```
> equipar espada
Te equipas la espada de hierro en la mano derecha.
```

**Ejemplo 2 - Equipar casco:**
```
> equipar yelmo
Te pones el yelmo de acero en la cabeza.
```

**Ejemplo 3 - Equipar directamente desde la sala:**
```
> equipar escudo
(El escudo no esta en tu inventario, pero esta en la sala)
Coges el escudo y te lo equipas en la mano izquierda.
```

**Ejemplo 4 - Equipar desde contenedor abierto:**
```
> abrir cofre
Abres el cofre de madera.

> equipar armadura
(La armadura esta dentro del cofre abierto)
Sacas la armadura del cofre y te la equipas en el torso.
```

**Ejemplo 5 - Desequipar objeto:**
```
> desequipar espada
Te quitas la espada de la mano derecha.
La espada ahora esta en tu inventario.
```

**Ejemplo 6 - Arma de dos manos:**
```
> equipar mandoble
El mandoble requiere ambas manos.
Te lo equipas ocupando mano derecha e izquierda.
```

---

### Iluminacion

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `encender` | - | Enciende fuente de luz |
| `apagar` | - | Apaga fuente de luz |

**Ejemplo 1 - Encender antorcha:**
```
> encender antorcha
Enciendes la antorcha. La luz ilumina tu alrededor.
```

**Ejemplo 2 - Necesita objeto encendedor:**
```
> encender vela
Necesitas algo para encender la vela.

> encender vela con cerillas
Usas las cerillas para encender la vela.
```

**Ejemplo 3 - Antorcha se agota:**
```
La antorcha comienza a parpadear...
La antorcha se ha apagado. Te has quedado en la oscuridad.
```

**Ejemplo 4 - Sala oscura sin luz:**
```
> examinar
Esta muy oscuro, no puedes ver nada.
Necesitas una fuente de luz.
```

---

### Uso de Objetos

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `usar` | `utilizar`, `emplear` | Usa un objeto |
| `comer` | `come` | Come comida |
| `beber` | `tomar` | Bebe bebida |

**Ejemplo 1 - Usar objeto simple:**
```
> usar palanca
Tiras de la palanca hacia abajo.
Se oye un ruido de engranajes...
Una puerta secreta se abre en la pared!
```

**Ejemplo 2 - Usar objeto con otro:**
```
> usar llave con puerta
Insertas la llave en la cerradura.
Click! La puerta se desbloquea.
```

**Ejemplo 3 - Usar objeto con NPC:**
```
> usar pocion con mercenario
Le das la pocion al mercenario herido.
Mercenario: "Gracias... me siento mejor."
```

**Ejemplo 4 - Comer comida:**
```
> comer manzana
Te comes la jugosa manzana.
Estaba deliciosa y te sientes renovado.
```

**Ejemplo 5 - Beber pocion:**
```
> beber pocion de vida
Bebes la pocion de vida de un trago.
Sientes como la energia recorre tu cuerpo.
Te sientes mucho mejor.
```

**Ejemplo 6 - Beber bebida normal:**
```
> beber cerveza
Bebes la jarra de cerveza de un trago.
Estaba fresca y refrescante.
```

**Ejemplo 7 - Vestir armadura:**
```
> vestir armadura de cuero
Te pones la armadura de cuero.
Ahora estas mejor protegido.
```

**Ejemplo 8 - Sugerencias del comando usar:**
```
> usar espada
La espada no se usa asi. Quizas quieres atacar a alguien?

> usar armadura
La armadura no se usa asi. Quizas quieres equipartela?

> usar manzana
La manzana no se usa asi. Quizas quieres comer?

> usar pocion
La pocion no se usa asi. Quizas quieres beber?

> usar piedra
No parece que puedas hacer nada especial con la piedra.
```

**Ejemplo 9 - Errores de consumibles:**
```
> comer espada
No puedes comerte la espada!

> beber mapa
El mapa no es una bebida!
```

---

### Contenedores

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `meter` | `poner`, `colocar`, `guardar` | Pone objeto en contenedor |
| `sacar` | `quitar`, `extraer` | Saca objeto de contenedor |
| `ver en` | `ver dentro`, `mirar en` | Mira contenido |

**Ejemplo 1 - Ver contenido de contenedor:**
```
> ver en cofre
Abres el cofre y miras dentro.
El cofre contiene:
- Una bolsa de monedas
- Un anillo de plata
- Un pergamino enrollado
```

**Ejemplo 2 - Cofre vacio:**
```
> mirar en baul
El baul esta vacio.
```

**Ejemplo 3 - Sacar objeto:**
```
> sacar anillo del cofre
Sacas el anillo de plata del cofre.
Ahora lo llevas en tu inventario.
```

**Ejemplo 4 - Meter objeto:**
```
> meter espada en cofre
Guardas la espada en el cofre.
```

**Ejemplo 5 - Contenedor cerrado:**
```
> ver en cofre
El cofre esta cerrado. Debes abrirlo primero.

> abrir cofre
Abres el cofre de madera.

> ver en cofre
El cofre contiene:
- Una gema roja
```

**Ejemplo 6 - Contenedor bloqueado:**
```
> abrir caja fuerte
La caja fuerte esta cerrada con llave.
Necesitas una llave o la combinacion.
```

**Ejemplo 7 - Contenedor lleno:**
```
> meter armadura en bolsa
La bolsa esta llena. No cabe nada mas.
```

**Ejemplo 8 - Mochila del jugador:**
```
> ver en mochila
Tu mochila contiene:
- Raciones de viaje (3)
- Cuerda (10 metros)
- Pedernal y yesca
```

---

### Conversacion

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `hablar` | `charlar`, `conversar` | Inicia dialogo |
| `decir` | `di` | Selecciona opcion |
| `opcion` | `responder`, `contestar` | Elige respuesta |

**Ejemplo 1 - Iniciar conversacion:**
```
> hablar con tabernero
Te acercas al tabernero.

Tabernero: "Bienvenido a mi taberna, viajero!
Que puedo ofrecerte hoy?"

1. "Una cerveza, por favor."
2. "Busco informacion."
3. "Tienes habitaciones?"
4. "Nada, gracias. Adios."
```

**Ejemplo 2 - Elegir opcion:**
```
> 2
Tu: "Busco informacion."

Tabernero: "Informacion, eh? Bueno, escucho muchas
cosas aqui. Que quieres saber?"

1. "Has visto a un hombre encapuchado?"
2. "Donde puedo encontrar trabajo?"
3. "Cuentame rumores del pueblo."
4. "Olvidalo, no es nada."
```

**Ejemplo 3 - Opcion con consecuencias:**
```
> 1
Tu: "Has visto a un hombre encapuchado?"

Tabernero: (nervioso) "Un hombre encapuchado...
Si, estuvo aqui hace unas horas. Pregunto por
el camino al cementerio viejo. Ten cuidado
si piensas seguirlo, viajero."

NUEVA MISION: Seguir al encapuchado
Objetivo: Ir al cementerio viejo
```

**Ejemplo 4 - Conversacion con tienda:**
```
> hablar con mercader
El mercader te saluda con una sonrisa.

Mercader: "Bienvenido a mi humilde tienda!
Tengo los mejores productos del reino."

1. "Quiero ver tu mercancia."
2. "Tengo cosas para vender."
3. "Solo estoy mirando."

> 1
Se abre la interfaz de tienda...
```

**Ejemplo 5 - NPC que no quiere hablar:**
```
> hablar con guardia
El guardia te mira con desconfianza.

Guardia: "No tengo nada que decirte.
Circula, ciudadano."
```

**Ejemplo 6 - Conversacion con emocion:**
```
> hablar con anciana
La anciana te mira con tristeza.

Anciana: (Triste) "Mi gato ha desaparecido...
Llevaba un collar azul. Si lo encuentras,
te recompensare."

1. "Lo buscare por ti."
2. "Lo siento, estoy ocupado."
```

---

### Tienda

Cuando un NPC abre su tienda:

| Comando | Descripcion |
|---------|-------------|
| `comprar [objeto]` | Compra un articulo |
| `vender [objeto]` | Vende un articulo |
| `ver` / `tienda` | Muestra inventario de tienda |
| `salir` / `adios` | Sale de la tienda |

**Ejemplo 1 - Entrar a tienda:**
```
> hablar con herrero
Herrero: "Bienvenido a mi forja!
Las mejores armas de la region."

> comprar

=== FORJA DEL HERRERO ===
Tu oro: 250 monedas

ARMAS DISPONIBLES:
- Espada de hierro .......... 80 oro
- Hacha de guerra ........... 120 oro
- Daga de plata ............. 45 oro
- Maza de combate ........... 95 oro

Escribe "comprar [objeto]" o "salir" para irte.
```

**Ejemplo 2 - Comprar objeto:**
```
> comprar espada de hierro
Herrero: "Excelente eleccion!"

Has comprado "Espada de hierro" por 80 oro.
Tu oro restante: 170 monedas
```

**Ejemplo 3 - No tienes suficiente oro:**
```
> comprar hacha de guerra
No tienes suficiente oro.
El hacha de guerra cuesta 120 monedas
y solo tienes 70.
```

**Ejemplo 4 - Vender objeto:**
```
> vender daga oxidada
Herrero: "Hmm, esta bastante gastada,
pero te doy 15 monedas por ella."

Has vendido "Daga oxidada" por 15 oro.
Tu oro: 185 monedas
```

**Ejemplo 5 - Ver tienda:**
```
> ver
PRODUCTOS DISPONIBLES:
- Pocion de vida ............ 25 oro (5 en stock)
- Antidoto .................. 15 oro (3 en stock)
- Pocion de fuerza .......... 40 oro (2 en stock)
```

**Ejemplo 6 - Salir de tienda:**
```
> salir
Herrero: "Vuelve cuando quieras!"

Sales de la tienda.
```

**Ejemplo 7 - Objeto agotado:**
```
> comprar pocion de fuerza
Lo siento, no quedan mas pociones de fuerza.
```

---

### Misiones

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `misiones` | `mision`, `quest`, `quests` | Muestra misiones |

**Ejemplo 1 - Ver misiones activas:**
```
> misiones

=== TUS MISIONES ===

EN PROGRESO:
* La llave perdida
  Encuentra la llave del sotano del castillo.
  Objetivos:
  [x] Hablar con el mayordomo
  [ ] Buscar en la torre norte
  [ ] Entregar la llave al rey

* Caza de bandidos
  Elimina a los bandidos del camino real.
  Objetivos:
  [ ] Encontrar el campamento (0/1)
  [ ] Derrotar bandidos (2/5)

COMPLETADAS:
* El gato perdido - Recompensa: 20 oro
* Entrega al herrero - Recompensa: Daga de hierro
```

**Ejemplo 2 - Sin misiones:**
```
> misiones
No tienes ninguna mision activa.
Habla con los habitantes del pueblo para
encontrar trabajo.
```

**Ejemplo 3 - Mision fallida:**
```
> misiones

FALLIDAS:
* Rescate urgente
  No llegaste a tiempo para salvar al prisionero.

EN PROGRESO:
* Venganza del prisionero
  Encuentra a los responsables de su muerte.
```

**Ejemplo 4 - Completar objetivo:**
```
> dar llave al mayordomo
Le entregas la llave al mayordomo.

Mayordomo: "Excelente trabajo! El rey estara
muy complacido."

OBJETIVO COMPLETADO: Entregar la llave al rey
MISION COMPLETADA: La llave perdida

Has recibido:
- 100 monedas de oro
- Anillo del rey (objeto)
- +10 reputacion con el reino
```

---

### Combate

Si el mundo tiene el sistema de combate habilitado, puedes entrar en combates con NPCs hostiles.

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `atacar` | `golpear`, `luchar` | Ataca al enemigo en combate |
| `defender` | `defensa`, `bloquear` | Adopta postura defensiva |
| `huir` | `escapar`, `correr` | Intenta escapar del combate |
| `usar habilidad` | `habilidad` | Usa una habilidad especial |

**Ejemplo 1 - Iniciar combate:**
```
> atacar bandido
Inicias combate con el Bandido!

=== COMBATE ===
Tu: 100/100 HP | Bandido: 50/50 HP
Ronda 1

> atacar
Atacas al Bandido con tu Espada de Hierro.
Causas 12 puntos de dano!

Bandido: 38/50 HP
```

**Ejemplo 2 - Defenderse:**
```
> defender
Te preparas para bloquear el proximo ataque.
Tu defensa aumenta temporalmente.

El Bandido te ataca pero bloqueas parcialmente.
Recibes solo 3 puntos de dano (reducido de 8).
```

**Ejemplo 3 - Golpe critico:**
```
> atacar
GOLPE CRITICO!
Atacas al Bandido con tu Espada de Hierro.
Causas 24 puntos de dano!

Bandido: 14/50 HP
El Bandido parece debilitado.
```

**Ejemplo 4 - Usar habilidad:**
```
> usar habilidad tajo potente
Usas Tajo Potente! (-15 Mana)
Un golpe devastador alcanza al Bandido.
Causas 30 puntos de dano!

Bandido derrotado!
=== VICTORIA ===

Has ganado:
- 25 puntos de experiencia
- 15 monedas de oro
```

**Ejemplo 5 - Huir del combate:**
```
> huir
Intentas escapar...
Tu destreza (14) te permite huir con exito!

Has escapado del combate.
Te encuentras en el Camino del Bosque.
```

**Ejemplo 6 - Fallar al huir:**
```
> huir
Intentas escapar...
El Bandido te bloquea el paso!
No puedes huir.

El Bandido aprovecha y te ataca.
Recibes 10 puntos de dano.
```

**Ejemplo 7 - Derrota:**
```
El Bandido te ataca furiosamente.
Recibes 15 puntos de dano.

Tu: 0/100 HP

=== DERROTA ===
Has sido derrotado por el Bandido.

[El juego puede reiniciarse o cargar desde
el ultimo punto de guardado segun la
configuracion del mundo]
```

---

### Utilidades

| Comando | Alias | Descripcion |
|---------|-------|-------------|
| `ayuda` | `help`, `?` | Muestra ayuda |
| `verbos` | `comandos` | Lista comandos |
| `limpiar` | `cls`, `clear` | Limpia pantalla |
| `salir` | `exit`, `quit` | Sale del juego |

**Ejemplo 1 - Pedir ayuda:**
```
> ayuda
=== AYUDA DE XILIADVENTURES ===

Comandos basicos:
- MOVIMIENTO: norte, sur, este, oeste, arriba, abajo
- EXPLORAR: mirar, examinar [objeto]
- INVENTARIO: inventario, coger, soltar, usar
- DIALOGOS: hablar con [npc]
- PUERTAS: abrir, cerrar, bloquear

Escribe "verbos" para ver todos los comandos.
Escribe "ayuda [comando]" para ayuda especifica.
```

**Ejemplo 2 - Ayuda de comando especifico:**
```
> ayuda coger
COGER / TOMAR / RECOGER

Uso: coger [objeto]
      coger todo
      coger todo menos [objeto]

Ejemplos:
- coger espada
- coger todo
- coger todo menos piedra
```

**Ejemplo 3 - Ver todos los verbos:**
```
> verbos
COMANDOS DISPONIBLES:

Movimiento: ir, norte, sur, este, oeste,
            noreste, noroeste, sureste, suroeste,
            arriba, abajo, subir, bajar

Exploracion: mirar, examinar, leer

Inventario: inventario, coger, soltar, dar,
            usar, comer, beber, vestir

Contenedores: abrir, cerrar, meter, sacar

Puertas: abrir, cerrar, bloquear, desbloquear, llamar

Dialogo: hablar, decir, opcion

Tienda: comprar, vender

Utilidad: ayuda, verbos, limpiar, salir, misiones
```

**Ejemplo 4 - Limpiar pantalla:**
```
> limpiar
[La pantalla se limpia]

Bosque Oscuro
Un denso bosque donde la luz apenas penetra.
>
```

**Ejemplo 5 - Salir del juego:**
```
> salir
Estas seguro de que quieres salir?
Los cambios no guardados se perderan.

1. Si, salir
2. No, seguir jugando
3. Guardar y salir

> 3
Guardando partida...
Partida guardada. Hasta pronto!
```

---

### Comandos Compuestos

El parser entiende comandos encadenados con conectores:

**Conectores validos:** `y`, `y luego`, `y despues`, `, y despues`, `. luego`

**Ejemplo 1 - Comandos simples encadenados:**
```
> coger llave y abrir puerta
Has cogido la llave dorada.
Abres la puerta con la llave.
```

**Ejemplo 2 - Secuencia de acciones:**
```
> ir norte y hablar con guardia
Caminas hacia el norte...

Puerta del Castillo
Un imponente porton custodiado por guardias.

Te acercas al guardia.
Guardia: "Alto! Quien va?"
```

**Ejemplo 3 - Acciones mas complejas:**
```
> sacar espada del cofre y luego ir al sur
Sacas la espada del cofre.
Caminas hacia el sur...

Armeria
Una habitacion llena de armas y armaduras.
```

**Ejemplo 4 - Multiples objetos:**
```
> coger todo y despues ir al este
Has cogido la antorcha.
Has cogido la cuerda.
Has cogido el pico.
Caminas hacia el este...
```

### Pronombres Encliticos

El parser reconoce pronombres como parte del verbo:

| Pronombre | Genero | Ejemplo |
|-----------|--------|---------|
| `-lo` | Masculino singular | cogerlo, meterlo |
| `-la` | Femenino singular | cogerla, meterla |
| `-los` | Masculino plural | cogerlos |
| `-las` | Femenino plural | cogerlas |

**Ejemplo 1 - Referencia a ultimo objeto:**
```
> examinar espada
La espada oxidada ha visto mejores dias.

> cogerla
Has cogido la espada oxidada.
```

**Ejemplo 2 - Meter en contenedor:**
```
> examinar gema
Una gema brillante de color rojo.

> meterla en cofre
Guardas la gema brillante en el cofre.
```

**Ejemplo 3 - Dar a NPC:**
```
> examinar pocion
Una pocion de vida de color verde.

> darsela al herido
Le das la pocion de vida al herido.
```

---

## Panel de Estado

### Atributos del Jugador

Los atributos determinan las capacidades de tu personaje:

| Atributo | Abreviatura | Uso en el juego |
|----------|:-----------:|-----------------|
| **Fuerza** | FUE | Mover objetos pesados, forzar puertas |
| **Constitucion** | CON | Resistencia, aguante |
| **Inteligencia** | INT | Resolver puzzles, dialogos |
| **Destreza** | DES | Agilidad, robo, sigilo |
| **Carisma** | CAR | Persuasion, comercio |

**Ejemplo de uso de Fuerza:**
```
> mover roca
Tu fuerza (15) es suficiente.
Con esfuerzo, empujas la roca a un lado.
Revela una entrada secreta!

--- vs ---

> mover roca
Tu fuerza (8) no es suficiente.
La roca es demasiado pesada para ti.
```

**Ejemplo de uso de Carisma:**
```
> hablar con mercader
(Tu carisma de 14 mejora los precios)

Mercader: "Para un cliente tan distinguido,
te hago precio especial: 10% de descuento!"
```

### Sistema de Necesidades Basicas

Si el mundo tiene las necesidades basicas activadas, veras barras de estado:

| Necesidad | Descripcion | Consecuencia al llegar a 100 |
|-----------|-------------|------------------------------|
| **Hambre** | Sube con el tiempo | Muerte por inanicion |
| **Sed** | Sube con el tiempo | Muerte por deshidratacion |
| **Sueno** | Sube con el tiempo | Muerte por agotamiento |

**Reducir necesidades:**
```
> comer manzana
Te comes la manzana.
Tu hambre disminuye.

> beber agua
Bebes el agua fresca.
Tu sed disminuye.
```

> **IMPORTANTE**: Las necesidades basicas solo suben cuando ejecutas comandos exitosos. Los errores del parser o intentos fallidos no consumen turnos ni aumentan las necesidades.

### Oro

Muestra la cantidad actual de monedas:

```
+----------------+
| Oro: 250       |
+----------------+
```

**Ejemplo de transacciones:**
```
> comprar espada
Has comprado "Espada de hierro" por 80 oro.

Panel actualizado:
+----------------+
| Oro: 170       |
+----------------+
```

### Hora y Clima

| Elemento | Descripcion | Ejemplo |
|----------|-------------|---------|
| **Hora** | Tiempo de juego (24h) | 14:30 |
| **Periodo** | Fase del dia | Tarde |
| **Clima** | Estado del tiempo | Despejado |

```
+---------------------+
| Hora: 14:30         |
| Tarde - Despejado   |
+---------------------+
```

#### Fases del Dia

| Fase | Horas | Efectos tipicos |
|------|-------|-----------------|
| **Madrugada** | 0:00 - 5:59 | Tiendas cerradas, NPCs duermen |
| **Manana** | 6:00 - 11:59 | Todo abierto, NPCs activos |
| **Tarde** | 12:00 - 17:59 | Actividad normal |
| **Noche** | 18:00 - 23:59 | Tiendas cierran, peligros nocturnos |

**Ejemplo de efecto por hora:**
```
> hablar con mercader
(Hora: 22:30 - Noche)

La tienda esta cerrada.
Un cartel dice: "Horario: 8:00 - 20:00"
Vuelve durante el dia.
```

#### Tipos de Clima

| Clima | Descripcion | Posibles efectos |
|-------|-------------|------------------|
| **Despejado** | Cielo limpio | Ninguno |
| **Nublado** | Cielo cubierto | Menor visibilidad |
| **Lluvioso** | Lluvia | NPCs buscan refugio |
| **Tormenta** | Lluvia + truenos | Algunos caminos intransitables |

**Ejemplo de cambio de clima:**
```
El cielo se oscurece y comienza a llover...

Clima actualizado:
+---------------------+
| Hora: 16:45         |
| Tarde - Lluvioso    |
+---------------------+
```

> **Nota:** Los interiores no muestran efectos del clima.

### Inventario en Panel

Lista los objetos que llevas con articulos correctos:

```
+----------------------+
| Inventario:          |
| - La espada oxidada  |
| - Una llave dorada   |
| - Dos pociones       |
| - El mapa antiguo    |
+----------------------+
```

**Ejemplo de inventario vacio:**
```
+----------------------+
| Inventario:          |
| (No llevas nada)     |
+----------------------+
```

---

## Mapa Interactivo

El mapa visual (activable en Opciones) muestra las salas visitadas:

### Colores del Mapa

| Color | Significado |
|:-----:|-------------|
| **Azul** | Sala actual donde estas |
| **Gris** | Salas que has visitado |
| **Negro** | Salas no visitadas (ocultas) |

### Colores de Flechas de Direccion

| Color | Significado |
|:-----:|-------------|
| **Verde** | Puerta abierta o salida libre |
| **Naranja** | Puerta cerrada (se puede abrir) |
| **Rojo** | Puerta cerrada con llave |

**Ejemplo de mapa:**
```
        +---+
        |   |  <- Sala visitada (gris)
        +---+
          |    <- Puerta abierta (verde)
+---+   +---+   +---+
|   |---|[X]|---|   |  <- Sala actual (azul con X)
+---+   +---+   +---+
          |    <- Puerta cerrada (rojo)
        +---+
        |???|  <- Sala no visitada (oculta)
        +---+
```

### Brujula de Navegacion

Botones direccionales para moverse sin escribir:

```
      [NO] [N] [NE]
         \ | /
      [O]- X -[E]
         / | \
      [SO] [S] [SE]

      [Arriba]
      [Abajo]
```

**Ejemplo de uso:**
```
Haces clic en [N] (Norte)

Caminas hacia el norte...

Sala del Trono
El majestuoso salon del trono se extiende ante ti.
```

> Los botones se desactivan si no hay salida en esa direccion.

### Controles del Mapa

| Accion | Control |
|--------|---------|
| **Zoom in** | Rueda del raton hacia arriba |
| **Zoom out** | Rueda del raton hacia abajo |
| **Mover vista** | Boton central + arrastrar |
| **Ver info sala** | Pasar cursor sobre sala |

**Ejemplo de tooltip al pasar cursor:**
```
+------------------------+
| Taberna del Dragon     |
| Visitada: Si           |
| Objetos: 2             |
| NPCs: 1 (Tabernero)    |
+------------------------+
```

---

## Ventana de Opciones

### Sonido

| Control | Rango | Descripcion |
|---------|:-----:|-------------|
| **Sonido activado** | On/Off | Activa/desactiva todo el audio |
| **Volumen general** | 0-100 | Control maestro |
| **Volumen musica** | 0-100 | Musica ambiental |
| **Volumen efectos** | 0-100 | Efectos de sonido |
| **Volumen voz** | 0-100 | Narracion TTS |

**Ejemplo de configuracion:**
```
+---------------------------+
| [x] Sonido activado       |
|                           |
| Volumen general:  [====80]|
| Volumen musica:   [===70] |
| Volumen efectos:  [====90]|
| Volumen voz:      [==50]  |
+---------------------------+
```

### Caracteristicas de Audio

| Caracteristica | Descripcion |
|----------------|-------------|
| **Fade automatico** | Transicion suave entre pistas (0.5 seg) |
| **Talkover** | Reduce musica al 50% durante narracion |
| **Cache de voz** | Voces generadas se almacenan |
| **Musica por sala** | Cada sala puede tener su musica |

**Ejemplo de talkover:**
```
[Musica de taberna sonando al 100%]

> ir norte

[Musica baja al 50%]
Narrador TTS: "Entras en el bosque oscuro.
Los arboles bloquean la luz del sol..."
[Musica vuelve al 100%]

[Musica cambia a tema de bosque con fade]
```

### Fuente y Visualizacion

| Control | Rango | Descripcion |
|---------|:-----:|-------------|
| **Tamano de fuente** | 8-26pt | Ajusta el texto |
| **Mostrar mapa** | On/Off | Activa mapa visual |

**Ejemplo:**
```
+---------------------------+
| Tamano de fuente:         |
| [8] [10] [12] [14] [16]   |
|                [18] [20]   |
|                           |
| [x] Mostrar mapa          |
+---------------------------+
```

---

## Funciones de IA

### Interpretacion de Comandos

Cuando la IA esta activa, puedes escribir de forma natural:

**Ejemplo 1 - Comando coloquial:**
```
> dame eso que brilla en el suelo
(Consultando a la IA)...
-> Interpretado como: coger gema
Has cogido la gema brillante.
```

**Ejemplo 2 - Descripcion de accion:**
```
> quiero salir de esta habitacion por la puerta del fondo
(Consultando a la IA)...
-> Interpretado como: ir norte
Caminas hacia el norte...
```

**Ejemplo 3 - Comando ambiguo:**
```
> necesito hablar con alguien aqui
(Consultando a la IA)...
-> Interpretado como: hablar con tabernero
Te acercas al tabernero.
```

**Ejemplo 4 - La IA no entiende:**
```
> hazme un cafe
(Consultando a la IA)...
-> No se encontro un comando equivalente.
Escribe "ayuda" para ver los comandos disponibles.
```

### Voz Narrativa (TTS)

Con el volumen de voz activado:

| Caracteristica | Descripcion |
|----------------|-------------|
| **Lectura automatica** | Descripciones de sala se leen |
| **Pre-cache** | Voces de salas cercanas se preparan |
| **Talkover** | Musica baja durante narracion |
| **Modelo** | Coqui TTS en espanol |

**Ejemplo de TTS en accion:**
```
> ir norte

[Aparece texto en pantalla]
Bosque Oscuro
Un denso bosque donde la luz apenas penetra.
Puedes ir al sur o al este.

[Simultaneamente, se escucha la voz]
Narrador: "Bosque Oscuro. Un denso bosque donde
la luz apenas penetra. Puedes ir al sur o al este."
```

**Requisitos para TTS:**
- Docker Desktop ejecutandose
- Contenedor xilo-tts activo (puerto 5002)
- Volumen de voz > 0 en opciones

---

## Guardar y Cargar

### Guardar Partida

**Ejemplo de guardar:**
```
1. Clic en boton "Guardar"

+-----------------------------------+
| Guardar Partida                   |
|-----------------------------------|
| Ubicacion: saves/                 |
| Nombre: [MiMundo_partida.xas]     |
|                                   |
| [Cancelar]        [Guardar]       |
+-----------------------------------+

2. Clic en "Guardar"

"Partida guardada correctamente en:
saves/MiMundo_partida.xas"
```

### Cargar Partida

**Ejemplo de cargar:**
```
1. Clic en boton "Cargar"

+-----------------------------------+
| Cargar Partida                    |
|-----------------------------------|
| Archivos disponibles:             |
| > MiMundo_partida.xas (Hoy 14:30) |
| > MiMundo_backup.xas (Ayer 20:15) |
|                                   |
| [Cancelar]        [Cargar]        |
+-----------------------------------+

2. Selecciona archivo y clic "Cargar"

"Cargando partida..."
"Partida cargada correctamente."

[El juego continua donde lo dejaste]
```

### Datos Guardados

La partida guarda TODO el estado del juego:

| Dato | Descripcion |
|------|-------------|
| **Posicion** | Sala actual del jugador |
| **Inventario** | Todos los objetos que llevas |
| **Misiones** | Estado de todas las misiones |
| **Flags** | Variables booleanas del juego |
| **Contadores** | Variables numericas del juego |
| **Hora/Clima** | Tiempo y clima actuales |
| **Puertas** | Estado abierto/cerrado/bloqueado |
| **Contenedores** | Contenido de cada contenedor |
| **NPCs** | Posicion y estado de cada NPC |
| **Oro** | Cantidad de monedas |

**Ejemplo de recuperacion completa:**
```
Estado al guardar:
- Sala: Bosque Oscuro
- Oro: 150
- Mision "Rescate" al 50%
- Puerta del castillo abierta
- Guardian siguiendote

Al cargar, TODO se restaura exactamente igual.
```

---

## Atajos de Teclado

| Tecla | Funcion | Ejemplo |
|-------|---------|---------|
| `Enter` | Ejecutar comando | Enviar "ir norte" |
| `Flecha arriba` | Comando anterior | Recuperar "coger todo" |
| `Flecha abajo` | Comando siguiente | Navegar historial |
| `Page Up` | Scroll arriba | Ver texto anterior |
| `Page Down` | Scroll abajo | Ver texto reciente |
| `Escape` | Cancelar entrada | Borrar texto escrito |

**Ejemplo de historial de comandos:**
```
> ir norte
> coger todo
> examinar puerta
> _

[Presiona flecha arriba]
> examinar puerta

[Presiona flecha arriba]
> coger todo

[Presiona flecha abajo]
> examinar puerta

[Presiona Enter para ejecutar de nuevo]
```

---

## Area de Texto

El area principal muestra todo lo que sucede en el juego:

### Tipos de Mensajes

| Tipo | Descripcion | Ejemplo |
|------|-------------|---------|
| **Descripcion** | Al entrar en sala | Nombre y descripcion de la sala |
| **Resultado** | Respuesta a comandos | "Has cogido la llave" |
| **Dialogo** | Conversaciones | NPC: "Bienvenido!" |
| **Sistema** | Informacion del juego | "MISION COMPLETADA" |
| **Error** | Comandos invalidos | "No entiendo ese comando" |

**Ejemplo de area de texto completa:**
```
================================================
Taberna del Dragon Rojo
El aroma a cerveza y estofado llena el aire.
Hay una barra al norte y una escalera al este.
================================================

> examinar tabernero
Un hombre corpulento con delantal manchado.
Limpia vasos detras de la barra.

> hablar con tabernero
Tabernero: "Bienvenido a mi taberna!
Que te sirvo hoy?"

1. "Una cerveza"
2. "Busco trabajo"

> 2

Tu: "Busco trabajo."

Tabernero: "Pues estas de suerte! Los bandidos
han estado atacando las caravanas. El alcalde
paga bien por cada bandido eliminado."

NUEVA MISION: Caza de bandidos
Objetivo: Eliminar 5 bandidos del camino real

> _
```

### Formato del Texto

| Caracteristica | Descripcion |
|----------------|-------------|
| **Fuente** | Consolas (monoespaciada) |
| **Fondo** | Oscuro para mejor lectura |
| **Separadores** | Lineas entre acciones importantes |
| **Auto-scroll** | Siempre muestra el texto mas reciente |

---

## Consejos de Juego

### Exploracion

| Consejo | Ejemplo |
|---------|---------|
| Examina TODO | `examinar cuadro` puede revelar pistas |
| Lee textos | `leer libro` a menudo tiene informacion |
| Mira contenedores | `ver en armario` encuentra objetos ocultos |
| Observa la sala | `mirar` da pistas sobre salidas |

**Ejemplo de exploracion efectiva:**
```
> mirar
Biblioteca Antigua
Estantes polvorientos llenos de libros.
Hay un escritorio en el centro.
Un cuadro torcido cuelga de la pared.

> examinar cuadro
El cuadro esta ligeramente inclinado...
Parece ocultar algo detras.

> mover cuadro
Detras del cuadro hay una caja fuerte!
```

### Conversaciones

| Consejo | Beneficio |
|---------|-----------|
| Habla con todos | Descubre misiones y pistas |
| Prueba opciones | Diferentes respuestas dan resultados diferentes |
| Observa emociones | Indica como reacciona el NPC |
| Vuelve despues | NPCs pueden tener nuevo dialogo |

**Ejemplo:**
```
Primera visita:
Herrero: "Ahora estoy muy ocupado."

[Completas una mision]

Segunda visita:
Herrero: "He oido que ayudaste al pueblo.
Tengo algo especial para ti."
[Te da una espada mejorada]
```

### Puzzles

| Tipo | Solucion tipica |
|------|-----------------|
| Puerta cerrada | Busca llave o palanca |
| Objeto oculto | Examina contenedores y muebles |
| NPC bloqueando | Completa su mision o dale objeto |
| Puzzle mecanico | Usa objetos en orden correcto |

**Ejemplo de puzzle:**
```
> ir norte
La puerta esta cerrada.

> examinar puerta
Una puerta de roble con una cerradura dorada.

> usar llave con puerta
Esta llave no encaja.
Necesitas una llave dorada.

[Buscas en otras salas]
> ver en cofre
Encuentras una llave dorada!

> coger llave dorada
Has cogido la llave dorada.

> ir norte
> usar llave dorada con puerta
Click! La puerta se abre.
```

### Tiempo y Clima

| Situacion | Consejo |
|-----------|---------|
| Tienda cerrada | Espera hasta la manana |
| NPC ausente | Puede estar en otra ubicacion segun hora |
| Evento nocturno | Algunos eventos solo ocurren de noche |
| Tormenta | Algunos NPCs buscan refugio |

**Ejemplo de efecto temporal:**
```
[Hora: 22:00 - Noche]
> ir al cementerio
Ves una figura encapuchada cerca de las tumbas...
(Este encuentro solo ocurre de noche)

[Hora: 10:00 - Manana]
> ir al cementerio
El cementerio esta tranquilo y solitario.
(La figura no aparece de dia)
```

---

## Resumen de Comandos

| Categoria | Comandos principales |
|-----------|---------------------|
| **Movimiento** | `ir`, `n/s/e/o`, `ne/no/se/so`, `arriba/abajo` |
| **Exploracion** | `examinar`, `mirar`, `leer` |
| **Inventario** | `inventario`, `coger`, `coger todo`, `soltar`, `dar` |
| **Equipamiento** | `equipar`, `desequipar` |
| **Objetos** | `usar`, `comer`, `beber` |
| **Iluminacion** | `encender`, `apagar` |
| **Puertas** | `abrir`, `cerrar`, `bloquear`, `desbloquear`, `llamar` |
| **Contenedores** | `meter`, `sacar`, `ver en` |
| **Dialogo** | `hablar`, `decir`, `opcion`, numeros (1-4) |
| **Tienda** | `comprar`, `vender`, `ver`, `salir` |
| **Combate** | `atacar`, `defender`, `huir`, `usar habilidad` |
| **Info** | `misiones`, `ayuda`, `verbos` |
| **Sistema** | `limpiar`, `salir` |

---

## Gramatica del Parser

### Articulos Reconocidos

El parser elimina automaticamente los articulos:

| Tipo | Articulos |
|------|-----------|
| **Definidos** | el, la, los, las |
| **Indefinidos** | un, una, unos, unas |

**Ejemplo:**
```
> coger la espada
= coger espada

> usar el mapa
= usar mapa
```

### Preposiciones

| Preposicion | Uso |
|-------------|-----|
| `a`, `al` | Destino: "dar X a NPC" |
| `con` | Instrumento: "usar X con Y" |
| `de`, `del` | Origen: "sacar X del Y" |
| `en` | Ubicacion: "meter X en Y" |

**Ejemplos:**
```
> dar espada al herrero
> usar llave con puerta
> sacar libro del estante
> meter gema en bolsa
```

### Genero Gramatical

Los objetos tienen genero asignado para articulos correctos:

| Genero | Articulo | Ejemplo |
|--------|----------|---------|
| Masculino singular | el | el mapa |
| Femenino singular | la | la espada |
| Masculino plural | los | los libros |
| Femenino plural | las | las monedas |

**Ejemplo en inventario:**
```
Llevas:
- El mapa antiguo (masculino)
- La espada oxidada (femenino)
- Los documentos (plural masculino)
- Las llaves (plural femenino)
```

---

## Resolucion de Problemas

| Problema | Causa | Solucion |
|----------|-------|----------|
| "No entiendo" | Comando mal escrito | Usa `verbos` para ver comandos |
| "No puedes ir" | Camino bloqueado | Busca puerta o llave |
| "No tienes eso" | Objeto no en inventario | Usa `inventario` para verificar |
| TTS no funciona | Docker no activo | Inicia Docker Desktop |
| IA no responde | Contenedor offline | Verifica xilo-ollama |
| Tienda cerrada | Fuera de horario | Espera o vuelve mas tarde |

---

## Enlaces Relacionados

- [Pagina Principal](Home)
- [Editor de Mundos](Editor)
- [Sistema de Scripts](Scripting)

