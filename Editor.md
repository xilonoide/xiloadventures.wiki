# Editor de Mundos - Manual Completo

<p align="center">
  <b>Guia exhaustiva del editor visual de XiloAdventures</b>
</p>

---

## Indice

1. [Interfaz del Editor](#interfaz-del-editor)
2. [Menu Principal](#menu-principal)
3. [Barra de Herramientas](#barra-de-herramientas)
4. [Panel del Arbol de Entidades](#panel-del-arbol-de-entidades)
5. [Panel del Mapa Visual](#panel-del-mapa-visual)
6. [Editor de Propiedades](#editor-de-propiedades)
7. [Gestion de Salas](#gestion-de-salas)
8. [Gestion de Objetos](#gestion-de-objetos)
9. [Gestion de NPCs](#gestion-de-npcs)
10. [Gestion de Puertas](#gestion-de-puertas)
11. [Gestion de Misiones](#gestion-de-misiones)
12. [Sistema de Tiempo y Clima](#sistema-de-tiempo-y-clima)
13. [Gestion de Audio](#gestion-de-audio)
14. [Diccionario del Parser](#diccionario-del-parser)
15. [Exportar a Ejecutable](#exportar-a-ejecutable)
16. [Funciones de IA](#funciones-de-ia)
17. [Atajos de Teclado](#atajos-de-teclado)

---

## Interfaz del Editor

El editor se divide en tres paneles principales:

```
+------------------------------------------------------------------+
|  Archivo | Editar | Sonido | IA |  [Guardar] [Play] [Grid] [Snap]|
+---------+--------------------------------+-----------------------+
|         |                                |                       |
|  Arbol  |         Mapa                   |      Editor de        |
|  de     |         Visual                 |      Propiedades      |
| Entidad.|                                |                       |
|         |                                |                       |
+---------+--------------------------------+-----------------------+
```

### Panel Izquierdo: Arbol de Entidades
Muestra la estructura jerarquica del mundo con todas las entidades organizadas por tipo.

### Panel Central: Mapa Visual
Canvas interactivo donde se visualizan y editan las salas y sus conexiones.

### Panel Derecho: Editor de Propiedades
Muestra y permite editar las propiedades de la entidad seleccionada.

---

## Menu Principal

### Menu Archivo

| Opcion | Atajo | Descripcion |
|--------|-------|-------------|
| Nuevo | - | Crea un mundo vacio con una sala inicial |
| Abrir... | - | Abre un archivo `.xaw` existente |
| Guardar | `Ctrl+S` | Guarda el mundo actual |
| Guardar como... | - | Guarda con un nuevo nombre |
| Exportar como ejecutable... | - | Crea un `.exe` independiente |
| Cerrar | - | Cierra el editor |

**Ejemplo: Crear un nuevo mundo**
```
1. Menu Archivo -> Nuevo
2. Se crea un mundo con:
   - ID: "game"
   - Titulo: "Nuevo Mundo"
   - Una sala inicial llamada "Sala Inicial"
3. La sala inicial se coloca en coordenadas (0, 0) del mapa
```

### Menu Editar

| Opcion | Atajo | Descripcion |
|--------|-------|-------------|
| Deshacer | `Ctrl+Z` | Revierte el ultimo cambio |
| Rehacer | `Ctrl+Shift+Z` | Rehace el cambio deshecho |
| Cortar | `Ctrl+X` | Corta las salas seleccionadas |
| Copiar | `Ctrl+C` | Copia las salas seleccionadas |
| Pegar | `Ctrl+V` | Pega las salas copiadas |

**Ejemplo: Copiar y pegar salas**
```
1. Selecciona una o varias salas en el mapa (Ctrl+Clic para multiple)
2. Ctrl+C para copiar
3. Ctrl+V para pegar
4. Las salas copiadas aparecen con sufijo "_copia"
5. Los objetos y NPCs dentro de las salas tambien se copian
```

### Menu Sonido

| Opcion | Descripcion |
|--------|-------------|
| Musica | Abre el gestor de biblioteca de musica |
| FX | Abre el gestor de biblioteca de efectos de sonido |

### Menu IA

| Opcion | Descripcion |
|--------|-------------|
| Generar datos | Genera contenido con IA para multiples entidades |
| Generador de mundos | Crea prompts para generar mundos completos con LLM |

---

## Barra de Herramientas

| Icono | Atajo | Funcion | Ejemplo de uso |
|:-----:|:-----:|---------|----------------|
| Guardar | `Ctrl+S` | Guardar mundo | Guarda todos los cambios al archivo .xaw |
| Play | `Ctrl+P` | Probar el juego | Abre ventana de juego para probar |
| Grid | `G` | Mostrar/ocultar cuadricula | Ayuda a alinear salas visualmente |
| Snap | `H` | Snap a cuadricula | Las salas se alinean automaticamente |

### Botones de Creacion

| Boton | Funcion | Que crea |
|-------|---------|----------|
| **+ Sala** | Crear nueva sala | Sala vacia sin conexiones |
| **+ Objeto** | Crear nuevo objeto | Objeto generico sin ubicacion |
| **+ NPC** | Crear nuevo personaje | NPC sin ubicacion ni dialogo |
| **+ Mision** | Crear nueva mision | Mision sin objetivos |

**Ejemplo: Crear una sala nueva**
```
1. Clic en boton "+ Sala"
2. Se crea sala con ID automatico: "room_1", "room_2", etc.
3. La sala aparece en el mapa en una posicion libre
4. Seleccionala para editar sus propiedades
```

---

## Panel del Arbol de Entidades

Muestra la estructura jerarquica del mundo:

```
📁 Game
   └── 👤 Jugador (Player)
📁 Salas (5)
   ├── 🏠 Entrada del Castillo
   │   ├── 🚪 (Norte) Puerta Principal
   │   └── 🚪 (Este) Pasadizo
   ├── 🏠 Gran Salon
   │   └── 🚪 (Sur) Puerta Principal
   └── 🏠 Biblioteca
📁 Objetos (8)
   ├── ⚔️ Espada Oxidada
   │   └── 💎 Gema Roja (contenido)
   ├── 🔑 Llave Dorada
   └── 📜 Pergamino Antiguo
📁 NPCs (3)
   ├── 👨 Guardia
   └── 👩 Mercader
📁 Misiones (2)
   ├── 📋 La Llave Perdida
   └── 📋 El Tesoro del Dragon
```

### Iconos del Arbol

| Icono | Significado |
|:-----:|-------------|
| 📁 | Categoria/carpeta |
| 🏠 | Sala |
| 🚪 | Puerta (muestra direccion) |
| ⚔️ | Objeto |
| 💎 | Objeto dentro de contenedor |
| 🔑 | Llave |
| 👤 | NPC/Jugador |
| 📋 | Mision |

### Funciones del Arbol

| Accion | Como hacerlo | Resultado |
|--------|--------------|-----------|
| **Buscar** | Escribir en campo de busqueda | Filtra entidades por nombre |
| **Expandir todo** | Clic en icono [+] | Expande todas las categorias |
| **Contraer todo** | Clic en icono [-] | Contrae todas las categorias |
| **Seleccionar** | Clic simple | Muestra propiedades en panel derecho |
| **Centrar en mapa** | Doble clic | Centra el mapa en esa entidad |
| **Renombrar** | Clic derecho -> Renombrar | Cambia el nombre visible |
| **Eliminar** | Tecla Delete | Elimina la entidad |
| **Mover objeto** | Arrastrar y soltar | Mueve objeto a otro contenedor/sala |

**Ejemplo: Mover un objeto a un contenedor**
```
1. Tienes un objeto "Gema Roja" en la sala "Biblioteca"
2. Tienes un contenedor "Cofre de Madera" en la misma sala
3. Arrastra "Gema Roja" y sueltala sobre "Cofre de Madera"
4. La gema ahora esta dentro del cofre
5. El jugador debera abrir el cofre para verla
```

**Ejemplo: Buscar entidades**
```
1. Escribe "llave" en el campo de busqueda
2. Se muestran solo las entidades que contengan "llave":
   - "Llave Dorada" (objeto)
   - "Llave de Hierro" (objeto)
   - "Puerta con llave" (puerta)
3. Borra el texto para ver todo de nuevo
```

---

## Panel del Mapa Visual

El mapa muestra las salas y sus conexiones de forma grafica.

### Controles del Mapa

| Accion | Control | Ejemplo |
|--------|---------|---------|
| **Seleccionar sala** | Clic izquierdo | Selecciona una sala |
| **Seleccion multiple** | `Ctrl` + Clic | Selecciona varias salas |
| **Seleccionar rango** | `Shift` + Clic | Selecciona desde la ultima hasta esta |
| **Seleccionar area** | Arrastrar en vacio | Dibuja rectangulo de seleccion |
| **Mover sala** | Arrastrar sala | Cambia posicion en el mapa |
| **Crear sala** | Doble clic en vacio | Crea sala en esa posicion |
| **Zoom** | Rueda del raton | Zoom de 0.2x a 4.0x |
| **Desplazar vista** | Boton central + arrastrar | Mueve la vista del mapa |
| **Menu contextual** | Clic derecho en sala | Opciones de la sala |

### Representacion Visual de Salas

```
+------------------------+
| ★ Entrada del Castillo |  <- ★ indica sala inicial
|                        |
|    N    NE             |  <- Indicadores de salidas
|  O   E                 |
|    S    SE             |
|                        |
| [Obj] [NPC] [🔑]       |  <- Iconos de contenido
+------------------------+
```

| Elemento | Significado |
|:--------:|-------------|
| ★ | Esta es la sala inicial del juego |
| N/S/E/O | Hay salida en esa direccion |
| NE/NO/SE/SO | Hay salida diagonal |
| AR/AB | Hay salida arriba/abajo |
| [Obj] | La sala contiene objetos |
| [NPC] | La sala contiene NPCs |
| [🔑] | La sala contiene una llave |
| Linea solida | Conexion directa entre salas |
| Linea con candado | Conexion con puerta cerrada |

**Ejemplo: Crear conexion entre salas**
```
1. Tienes "Sala A" y "Sala B" sin conectar
2. En "Sala A", arrastra desde el puerto "Norte"
3. Suelta en el puerto "Sur" de "Sala B"
4. Se crea una conexion bidireccional:
   - Desde Sala A: "ir norte" lleva a Sala B
   - Desde Sala B: "ir sur" lleva a Sala A
```

**Ejemplo: Crear puerta en una conexion**
```
1. Tienes conexion entre "Vestibulo" y "Salon"
2. Doble clic en el puerto de salida del "Vestibulo"
3. Se abre dialogo "Crear Puerta"
4. Configura:
   - Nombre: "Puerta de Roble"
   - Cerrada con llave: Si
   - Llave: "llave_salon"
5. Ahora la conexion muestra un candado
```

### Direcciones de Salida

| Abreviatura | Direccion | Comando del jugador |
|:-----------:|-----------|---------------------|
| N | Norte | `ir norte`, `n` |
| S | Sur | `ir sur`, `s` |
| E | Este | `ir este`, `e` |
| O | Oeste | `ir oeste`, `o` |
| NE | Noreste | `ir noreste`, `ne` |
| NO | Noroeste | `ir noroeste`, `no` |
| SE | Sureste | `ir sureste`, `se` |
| SO | Suroeste | `ir suroeste`, `so` |
| AR | Arriba | `subir`, `arriba` |
| AB | Abajo | `bajar`, `abajo` |

---

## Editor de Propiedades

El panel derecho muestra las propiedades de la entidad seleccionada.

### Propiedades del Juego (GameInfo)

Selecciona el nodo "Game" en el arbol para ver estas propiedades:

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Titulo** | Texto | Nombre del juego | "La Mansion del Terror" |
| **ID** | Texto | Identificador unico | "mansion_terror" |
| **Tema** | Texto | Ambientacion para IA | "Horror gotico victoriano" |
| **Sala inicial** | Selector | Donde empieza el jugador | "entrada_mansion" |
| **Hora inicial** | Numero | Hora de inicio (0-23) | 21 (las 9 de la noche) |
| **Minutos por hora** | Numero | Tiempo real por hora de juego | 5 (5 min reales = 1h juego) |
| **Clima inicial** | Selector | Estado del tiempo inicial | "Tormenta" |
| **Musica del mundo** | Selector | Pista de fondo global | "musica_ambiente.mp3" |
| **Clave de encriptacion** | Texto | Protege el archivo (8 chars) | "MiClave1" |

#### Sistemas Opcionales

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Combate habilitado** | Checkbox | Activa el sistema de combate por turnos | ✓ |
| **Necesidades basicas** | Checkbox | Activa hambre, sed y cansancio | ✓ |
| **Mapa automatico** | Checkbox | Muestra mapa visual al jugador | ✓ |
| **Iluminacion requerida** | Checkbox | Salas oscuras requieren luz | ✓ |

> **COMBATE**: Cuando esta habilitado, los NPCs pueden tener estadisticas de combate (Salud, Fuerza, etc.) y el jugador puede atacar, defender y huir.

> **NECESIDADES BASICAS**: Cuando esta habilitado, el jugador tiene barras de Hambre, Sed y Cansancio que suben con el tiempo. Comer, beber y dormir las reducen.

**Ejemplo: Configurar un mundo de terror nocturno**
```
Titulo: "La Mansion Embrujada"
ID: "mansion_embrujada"
Tema: "Horror gotico, mansion abandonada, fantasmas"
Sala inicial: "entrada_jardin"
Hora inicial: 23 (las 11 de la noche)
Minutos por hora: 10 (el tiempo pasa lento)
Clima inicial: "Tormenta"
Musica del mundo: "ambient_horror.mp3"
```

### Propiedades del Jugador (PlayerDefinition)

Selecciona "Jugador" bajo el nodo "Game":

| Propiedad | Rango | Descripcion | Ejemplo |
|-----------|-------|-------------|---------|
| **Nombre** | Texto | Nombre del protagonista | "Elena" |
| **Edad** | 10-90 | Edad del personaje | 28 |
| **Peso** | 50-150 kg | Peso del personaje | 65 |
| **Altura** | 50-220 cm | Altura del personaje | 170 |
| **Fuerza** | 10-100 | Capacidad fisica | 15 |
| **Constitucion** | 10-100 | Resistencia | 20 |
| **Inteligencia** | 10-100 | Capacidad mental | 30 |
| **Destreza** | 10-100 | Agilidad | 20 |
| **Carisma** | 10-100 | Habilidad social | 15 |
| **Dinero inicial** | Numero | Oro al empezar | 50 |
| **Peso maximo inventario** | Numero | En gramos (-1 = ilimitado) | 50000 |
| **Volumen maximo inventario** | Numero | En cm³ (-1 = ilimitado) | -1 |

#### Equipamiento Inicial del Jugador

| Propiedad | Tipos aceptados | Descripcion |
|-----------|-----------------|-------------|
| **Mano derecha inicial** | Arma, Escudo | Objeto equipado al empezar |
| **Mano izquierda inicial** | Arma (1 mano), Escudo | Secundaria o escudo |
| **Torso inicial** | Armadura | Armadura equipada al empezar |
| **Cabeza inicial** | Casco | Casco equipado al empezar |
| **Inventario inicial** | Cualquier objeto | Lista de objetos con cantidad |

> **IMPORTANTE**: La suma de Fuerza + Constitucion + Inteligencia + Destreza + Carisma debe ser exactamente **100 puntos**.

**Ejemplo: Crear un personaje mago**
```
Nombre: "Aldric el Sabio"
Edad: 65
Peso: 60 kg
Altura: 175 cm
Fuerza: 10 (minimo, es anciano)
Constitucion: 15 (fragil)
Inteligencia: 40 (muy inteligente)
Destreza: 20 (normal)
Carisma: 15 (reservado)
Suma: 10+15+40+20+15 = 100 ✓
Dinero inicial: 100 (mago experimentado)
```

**Ejemplo: Crear un personaje guerrero**
```
Nombre: "Kira la Feroz"
Edad: 25
Peso: 80 kg
Altura: 185 cm
Fuerza: 35 (muy fuerte)
Constitucion: 30 (resistente)
Inteligencia: 10 (minimo)
Destreza: 15 (algo agil)
Carisma: 10 (poco social)
Suma: 35+30+10+15+10 = 100 ✓
Dinero inicial: 25 (mercenaria pobre)
```

---

## Gestion de Salas

### Propiedades de Sala (Room)

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Nombre** | Texto | Nombre visible | "Biblioteca Antigua" |
| **ID** | Texto | Identificador unico | "biblioteca_antigua" |
| **Descripcion** | Texto largo | Lo que ve el jugador | "Estantes polvorientos..." |
| **Sala inicial** | Checkbox | Si el juego empieza aqui | ✓ |
| **Interior** | Checkbox | Es interior (sin clima) | ✓ |
| **Iluminada** | Checkbox | Hay luz visible | ✓ |
| **Imagen** | Archivo | Imagen de fondo | biblioteca.png |
| **Musica** | Selector | Pista de la sala | "biblioteca.mp3" |
| **Mision requerida** | Selector | Solo accesible si... | "mision_llave" |
| **Estado requerido** | Selector | ...tiene este estado | "Completed" |

**Ejemplo: Sala exterior de noche sin luz**
```
Nombre: "Cementerio"
ID: "cementerio"
Descripcion: "Lapidas antiguas se alzan entre la niebla.
El viento silba entre los arboles muertos.
Una sensacion de frio te recorre la espalda."
Interior: NO (es exterior, afectado por clima)
Iluminada: NO (esta oscuro)
Imagen: cementerio_noche.png
Musica: "ambiente_cementerio.mp3"
```

**Ejemplo: Sala con acceso restringido por mision**
```
Nombre: "Camara del Tesoro"
ID: "camara_tesoro"
Descripcion: "Montanas de oro y joyas brillan bajo la luz de las antorchas."
Interior: SI
Iluminada: SI
Mision requerida: "derrotar_dragon"
Estado requerido: "Completed"
// El jugador solo puede entrar si completo la mision "derrotar_dragon"
```

### Crear y Conectar Salas

**Ejemplo: Crear un mapa de 5 salas en cruz**
```
Paso 1: Crear las salas
  - Doble clic en centro del mapa -> "Sala Central" (0, 0)
  - Doble clic arriba -> "Sala Norte" (0, -150)
  - Doble clic abajo -> "Sala Sur" (0, 150)
  - Doble clic derecha -> "Sala Este" (220, 0)
  - Doble clic izquierda -> "Sala Oeste" (-220, 0)

Paso 2: Conectar las salas
  - Arrastra desde puerto N de "Sala Central" a puerto S de "Sala Norte"
  - Arrastra desde puerto S de "Sala Central" a puerto N de "Sala Sur"
  - Arrastra desde puerto E de "Sala Central" a puerto O de "Sala Este"
  - Arrastra desde puerto O de "Sala Central" a puerto E de "Sala Oeste"

Resultado:
                 [Sala Norte]
                      |
                      S
                      |
[Sala Oeste] --E-- [Sala Central] --O-- [Sala Este]
                      |
                      N
                      |
                 [Sala Sur]
```

---

## Gestion de Objetos

### Propiedades Basicas de Objeto

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Nombre** | Texto | Nombre visible | "Espada de Plata" |
| **ID** | Texto | Identificador unico | "espada_plata" |
| **Descripcion** | Texto | Al examinar | "Una hoja reluciente..." |
| **Tipo** | Selector | Categoria del objeto | "Arma" |
| **Visible** | Checkbox | Aparece en la sala | ✓ |
| **Se puede coger** | Checkbox | El jugador puede tomarlo | ✓ |
| **Sala** | Selector | Ubicacion actual | "armeria" |
| **Etiquetas** | Lista | Tags para agrupar | "arma", "plata", "bendito" |

### Tipos de Objeto

| Tipo | Uso | Comandos relacionados | Slot de equipo |
|------|-----|----------------------|----------------|
| **Ninguno** | Objeto generico | examinar, coger, soltar | - |
| **Arma** | Para combate | equipar, atacar | Mano derecha/izquierda |
| **Armadura** | Proteccion torso | equipar | Torso |
| **Casco** | Proteccion cabeza | equipar | Cabeza |
| **Escudo** | Proteccion | equipar | Mano izquierda |
| **Comida** | Se puede comer | comer | - |
| **Bebida** | Se puede beber | beber | - |
| **Llave** | Abre puertas/contenedores | usar con, abrir con | - |

> **Nota**: Los objetos de tipo texto usan la propiedad `CanRead` y `TextContent` en lugar de un tipo especifico.

**Ejemplo: Crear una espada**
```
Nombre: "Espada de Fuego"
ID: "espada_fuego"
Descripcion: "Una espada con runas ardientes grabadas en la hoja.
Emana un calor reconfortante."
Tipo: Arma
Visible: SI
Se puede coger: SI
Sala: "forja_enana"
Peso: 1500 gramos
Precio: 500 monedas
Etiquetas: "arma", "fuego", "magico", "espada"
```

**Ejemplo: Crear un libro legible**
```
Nombre: "Diario del Explorador"
ID: "diario_explorador"
Descripcion: "Un diario encuadernado en cuero, lleno de anotaciones."
Tipo: Texto
TextContent: "Dia 15: He encontrado una entrada secreta detras
de la cascada. La llave esta escondida bajo la tercera piedra
del camino norte. Debo recordar: la puerta solo se abre de noche."
Visible: SI
Se puede coger: SI
Peso: 200 gramos
```

### Propiedades Fisicas

| Propiedad | Unidad | Descripcion | Ejemplo |
|-----------|--------|-------------|---------|
| **Peso** | Gramos | Peso del objeto | 1500 (1.5 kg) |
| **Volumen** | cm³ | Espacio que ocupa | 500 |
| **Precio** | Monedas | Valor comercial | 100 |

**Ejemplo: Objetos con diferentes pesos**
```
Pluma de escribir:
  Peso: 5 gramos
  Volumen: 2 cm³
  Precio: 1 moneda

Libro grueso:
  Peso: 800 gramos
  Volumen: 1500 cm³
  Precio: 25 monedas

Armadura completa:
  Peso: 25000 gramos (25 kg)
  Volumen: 50000 cm³
  Precio: 1000 monedas
```

### Propiedades Gramaticales

| Propiedad | Valores | Para que sirve | Ejemplo |
|-----------|---------|----------------|---------|
| **Genero** | Masculino/Femenino | Articulos el/la | "la espada", "el libro" |
| **Plural** | Si/No | Articulos los/las | "las monedas", "los anillos" |

**Ejemplo: Configurar genero correctamente**
```
"Espada": Femenino, Singular -> "la espada", "coges la espada"
"Escudo": Masculino, Singular -> "el escudo", "sueltas el escudo"
"Monedas": Femenino, Plural -> "las monedas", "coges las monedas"
"Guantes": Masculino, Plural -> "los guantes", "examinas los guantes"
```

### Propiedades de Contenedor

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Es contenedor** | Checkbox | Puede guardar objetos | ✓ |
| **Se puede abrir** | Checkbox | Tiene tapa/cierre | ✓ |
| **Esta abierto** | Checkbox | Estado actual | ✗ |
| **Cerrado con llave** | Checkbox | Requiere llave | ✓ |
| **Llave** | Selector | Objeto que lo abre | "llave_cofre" |
| **Capacidad maxima** | cm³ | Volumen maximo | 50000 |
| **Contenido visible** | Checkbox | Se ve sin abrir | ✗ |

### Propiedades de Fuente de Luz

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Es fuente de luz** | Checkbox | El objeto ilumina | ✓ |
| **Esta encendido** | Checkbox | Estado actual | ✗ |
| **Turnos de luz restantes** | Numero | -1 = infinito | 50 |
| **Se puede apagar** | Checkbox | Permite apagar | ✓ |
| **Se puede encender** | Checkbox | Permite encender | ✓ |
| **Objeto encendedor** | Selector | Necesario para encender | "cerillas" |

**Ejemplo: Crear una antorcha con duracion limitada**
```
Nombre: "Antorcha"
ID: "antorcha"
Descripcion: "Una antorcha de madera con resina inflamable."
Tipo: Ninguno
Es fuente de luz: SI
Esta encendido: NO
Turnos de luz restantes: 100 (dura 100 turnos)
Se puede apagar: SI
Se puede encender: SI
Objeto encendedor: "pedernal" (necesita pedernal para encender)

// Cuando el jugador entra en una sala oscura sin luz:
> examinar
"Esta muy oscuro, no puedes ver nada."

> encender antorcha
"Necesitas algo para encender la antorcha."

> encender antorcha con pedernal
"Enciendes la antorcha. La luz ilumina tu alrededor."
```

### Propiedades de Fabricacion

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Receta de fabricacion** | Lista | Ingredientes necesarios | [{"espada_rota", 1}, {"hierro", 2}] |

**Ejemplo: Crear un objeto fabricable**
```
Nombre: "Espada Reparada"
ID: "espada_reparada"
Descripcion: "Una espada que ha sido restaurada a su antigua gloria."
Tipo: Arma
Receta de fabricacion:
  - "espada_rota" x1
  - "hierro" x2
  - "martillo" x1 (no se consume si es herramienta)

// El jugador con los ingredientes:
> fabricar espada reparada
"Usas la espada rota, 2 lingotes de hierro y el martillo.
Has fabricado: Espada Reparada."
```

**Ejemplo: Crear un cofre cerrado con llave**
```
Paso 1: Crear la llave
  Nombre: "Llave del Cofre"
  ID: "llave_cofre"
  Tipo: Llave
  Genero: Femenino
  Sala: "habitacion_guardia"

Paso 2: Crear el cofre
  Nombre: "Cofre de Roble"
  ID: "cofre_roble"
  Tipo: Ninguno
  Genero: Masculino
  Sala: "sotano"
  Es contenedor: SI
  Se puede abrir: SI
  Esta abierto: NO
  Cerrado con llave: SI
  Llave: "llave_cofre"
  Capacidad maxima: 30000 cm³

Paso 3: Poner objetos dentro
  - Arrastra "Espada Legendaria" sobre "Cofre de Roble" en el arbol
  - Arrastra "Bolsa de Oro" sobre "Cofre de Roble"

Resultado: El jugador debe encontrar la llave en la habitacion
del guardia, llevarla al sotano, y abrir el cofre para obtener
la espada y el oro.
```

**Ejemplo: Crear una bolsa transparente**
```
Nombre: "Bolsa de Malla"
ID: "bolsa_malla"
Tipo: Ninguno
Es contenedor: SI
Se puede abrir: SI
Esta abierto: SI (siempre abierta)
Cerrado con llave: NO
Capacidad maxima: 5000 cm³
Contenido visible: SI (se ve el contenido sin abrir)

// El jugador puede ver "Dentro de la bolsa de malla ves: una manzana,
// una llave pequeña" sin necesidad de abrirla
```

---

## Gestion de NPCs

### Propiedades Basicas de NPC

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Nombre** | Texto | Nombre visible | "Viejo Ermitaño" |
| **ID** | Texto | Identificador unico | "ermitano" |
| **Descripcion** | Texto | Al examinar | "Un anciano de barba..." |
| **Visible** | Checkbox | Aparece en la sala | ✓ |
| **Genero** | Selector | Para gramatica | Masculino |
| **Sala** | Selector | Ubicacion | "cabana_bosque" |

### Estadisticas de Combate (CombatStats)

| Propiedad | Descripcion | Ejemplo |
|-----------|-------------|---------|
| **Nivel** | Nivel del NPC | 5 |
| **Fuerza** | Poder de ataque | 15 |
| **Destreza** | Precision/Evasion | 12 |
| **Inteligencia** | Habilidad magica | 20 |
| **Salud maxima** | Puntos de vida | 100 |
| **Oro** | Dinero que lleva | 50 |

**Ejemplo: Crear un guardia enemigo**
```
Nombre: "Guardia del Castillo"
ID: "guardia_castillo"
Descripcion: "Un hombre fornido con armadura de placas.
Te mira con desconfianza mientras sujeta su lanza."
Visible: SI
Genero: Masculino
Sala: "entrada_castillo"
Nivel: 3
Fuerza: 20
Destreza: 10
Inteligencia: 8
Salud maxima: 80
Oro: 15
```

### Sistema de Comercio

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Es comerciante** | Checkbox | Puede comprar/vender | ✓ |
| **Inventario de tienda** | Lista | Objetos a la venta | ["espada", "escudo"] |
| **Multiplicador compra** | Decimal | Precio al comprar del jugador | 0.5 (50%) |
| **Multiplicador venta** | Decimal | Precio al vender al jugador | 1.5 (150%) |
| **Inventario personal** | Lista | Objetos que posee | ["llave_trasera"] |
| **Equipado mano derecha** | Selector | Arma principal | "espada_guardia" |
| **Equipado mano izquierda** | Selector | Arma secundaria o escudo | "escudo_guardia" |
| **Equipado torso** | Selector | Armadura | "armadura_placas" |
| **Equipado cabeza** | Selector | Casco | "yelmo_guardia" |

**Ejemplo: Crear un mercader**
```
Nombre: "Marcus el Mercader"
ID: "marcus_mercader"
Descripcion: "Un hombre jovial con un delantal lleno de bolsillos.
Sonrie al verte entrar en su tienda."
Sala: "tienda_general"

Es comerciante: SI
Inventario de tienda:
  - "pocion_salud" (precio base: 20)
  - "antorcha" (precio base: 5)
  - "cuerda" (precio base: 10)
  - "raciones" (precio base: 8)

Multiplicador compra: 0.5
  // Compra objetos del jugador al 50% de su precio
  // Ejemplo: Si el jugador vende una espada de 100 monedas,
  // Marcus le paga 50 monedas

Multiplicador venta: 1.2
  // Vende objetos al 120% de su precio base
  // Ejemplo: La pocion de 20 monedas cuesta 24 al jugador
```

**Ejemplo: Interaccion de comercio**
```
> hablar con marcus
Marcus: "Bienvenido a mi humilde tienda! Que te puedo ofrecer?"
1. "Quiero ver tus productos"
2. "Quiero venderte algo"
3. "Adios"

> 1
[Se abre la tienda]
Tienes 150 monedas de oro.

Productos de Marcus el Mercader:
- Pocion de Salud: 24 oro
- Antorcha: 6 oro
- Cuerda: 12 oro
- Raciones: 10 oro

> comprar pocion de salud
Has comprado "Pocion de Salud" por 24 oro.
Te quedan 126 monedas.

> vender espada oxidada
Marcus te ofrece 15 oro por "Espada Oxidada".
Has vendido "Espada Oxidada" por 15 oro.
Ahora tienes 141 monedas.
```

### Sistema de Patrulla

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Esta patrullando** | Checkbox | Activar patrulla | ✓ |
| **Ruta de patrulla** | Lista | Salas a recorrer | ["sala_a", "sala_b", "sala_c"] |
| **Velocidad de patrulla** | Numero | Turnos entre movimientos | 2 |

**Ejemplo: Crear un guardia que patrulla**
```
Nombre: "Centinela Nocturno"
ID: "centinela"
Descripcion: "Un guardia vigilante que recorre los pasillos."
Sala: "pasillo_norte" (debe ser la primera de la ruta)

Esta patrullando: SI
Ruta de patrulla: ["pasillo_norte", "pasillo_central", "pasillo_sur"]
Velocidad de patrulla: 2 (se mueve cada 2 turnos)

Comportamiento:
  Turno 1: Esta en "pasillo_norte"
  Turno 2: Se mueve a "pasillo_central"
  Turno 3: (espera)
  Turno 4: Se mueve a "pasillo_sur"
  Turno 5: (espera)
  Turno 6: Se mueve a "pasillo_central" (vuelve)
  Turno 7: (espera)
  Turno 8: Se mueve a "pasillo_norte"
  ... (repite en modo ping-pong)
```

### Sistema de Seguimiento

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Siguiendo al jugador** | Checkbox | El NPC sigue al jugador | ✓ |
| **Velocidad de seguimiento** | Numero | 100=cada turno | 100 |

**Ejemplo: Crear un companero que sigue al jugador**
```
Nombre: "Lyra la Exploradora"
ID: "lyra"
Descripcion: "Una joven aventurera con un mapa en la mano.
Parece conocer bien estas tierras."
Sala: "encrucijada"

Siguiendo al jugador: NO (inicialmente)
Velocidad de seguimiento: 100 (cada turno)

// Usar un script para activar el seguimiento:
[Al hablar con Lyra]
  -> [Mostrar dialogo: "Te acompano!"]
  -> [Action: NPC_StartFollowing "lyra"]

// Ahora cuando el jugador se mueva:
> ir norte
Lyra la Exploradora te sigue hacia el norte.
[Bosque Oscuro]
Lyra dice: "Ten cuidado, este lugar me da mala espina."
```

**Ejemplo: Velocidades de seguimiento**
```
Velocidad 100: Sigue cada turno (mismo ritmo que el jugador)
  Turno 1: Jugador va al norte -> NPC va al norte
  Turno 2: Jugador va al este -> NPC va al este

Velocidad 50: Sigue cada 2 turnos (mas lento)
  Turno 1: Jugador va al norte -> NPC espera
  Turno 2: Jugador va al este -> NPC va al norte
  Turno 3: Jugador va al sur -> NPC espera
  Turno 4: Jugador espera -> NPC va al este

Velocidad 200: Sigue cada turno + alcanza (mas rapido)
  // Util para NPCs que deben alcanzar al jugador rapidamente
```

---

## Gestion de Puertas

### Propiedades de Puerta (Door)

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Nombre** | Texto | Nombre visible | "Puerta de Hierro" |
| **ID** | Texto | Identificador unico | "puerta_hierro" |
| **Descripcion** | Texto | Al examinar | "Una puerta oxidada..." |
| **Sala A** | Selector | Primera sala | "pasillo" |
| **Sala B** | Selector | Segunda sala | "mazmorra" |
| **Esta abierta** | Checkbox | Estado actual | ✗ |
| **Cerrada con llave** | Checkbox | Requiere llave | ✓ |
| **Objeto llave** | Selector | Llave necesaria | "llave_mazmorra" |
| **Abrir desde** | Selector | Restriccion de lado | Both |
| **Genero** | Selector | Para gramatica | Femenino |
| **Plural** | Checkbox | Nombre en plural | ✗ |

### Opciones de "Abrir desde"

| Valor | Comportamiento | Uso tipico |
|-------|----------------|------------|
| **Both** | Se abre desde ambos lados | Puerta normal |
| **FromAOnly** | Solo se abre desde Sala A | Puerta de salida de emergencia |
| **FromBOnly** | Solo se abre desde Sala B | Puerta que solo se abre por dentro |

**Ejemplo: Puerta que solo se abre desde dentro**
```
Nombre: "Puerta Atrancada"
ID: "puerta_atrancada"
Descripcion: "Una puerta de madera con una barra de hierro por dentro."
Sala A: "exterior_cabana"
Sala B: "interior_cabana"
Esta abierta: NO
Cerrada con llave: NO
Abrir desde: FromBOnly

Comportamiento:
  - Desde "exterior_cabana": "La puerta no se puede abrir desde este lado."
  - Desde "interior_cabana": "Quitas la barra y abres la puerta."
```

**Ejemplo: Sistema completo de puerta con llave**
```
Paso 1: Crear la llave
  Nombre: "Llave de la Cripta"
  ID: "llave_cripta"
  Tipo: Llave
  Sala: "altar_templo"

Paso 2: Crear la puerta
  Nombre: "Puerta de la Cripta"
  ID: "puerta_cripta"
  Descripcion: "Una pesada puerta de piedra con simbolos tallados."
  Sala A: "templo"
  Sala B: "cripta"
  Esta abierta: NO
  Cerrada con llave: SI
  Objeto llave: "llave_cripta"
  Abrir desde: Both
  Genero: Femenino

Interaccion del jugador:
  > abrir puerta
  "La puerta de la cripta esta cerrada con llave."

  > [va al altar y coge la llave]

  > abrir puerta
  "Usas la llave de la cripta. La puerta se abre con un chirrido."
```

### Crear Puerta entre Salas Existentes

**Ejemplo paso a paso:**
```
1. Tienes "Vestibulo" conectado al "Salon" (sin puerta)

2. Metodo A: Desde el mapa
   - Doble clic en el puerto de salida del "Vestibulo" hacia "Salon"
   - Se abre dialogo de creacion de puerta
   - Rellena las propiedades

3. Metodo B: Crear puerta manualmente
   - Clic en boton "+ Puerta" (no existe, hay que crearla desde conexion)
   - En realidad: clic derecho en la conexion -> "Crear puerta"

4. La conexion ahora muestra icono de puerta
   - Si esta cerrada: icono de candado
   - Si esta abierta: icono de puerta abierta
```

---

## Gestion de Misiones

### Propiedades de Mision (QuestDefinition)

| Propiedad | Tipo | Descripcion | Ejemplo |
|-----------|------|-------------|---------|
| **Nombre** | Texto | Nombre visible | "El Amuleto Perdido" |
| **ID** | Texto | Identificador unico | "mision_amuleto" |
| **Descripcion** | Texto | Contexto de la mision | "Encuentra el amuleto..." |
| **Sala de inicio** | Selector | Donde se activa | "plaza_pueblo" |
| **Objetivos** | Lista | Pasos a completar | ["Hablar con el anciano", "..."] |

### Estados de Mision

| Estado | Descripcion | Color en UI |
|--------|-------------|-------------|
| **NotStarted** | Mision no iniciada | Gris |
| **InProgress** | Mision activa | Amarillo |
| **Completed** | Mision completada con exito | Verde |
| **Failed** | Mision fallida | Rojo |

**Ejemplo: Crear una mision con objetivos**
```
Nombre: "La Reliquia del Templo"
ID: "reliquia_templo"
Descripcion: "El sacerdote necesita recuperar una reliquia
sagrada robada por los bandidos del bosque."
Sala de inicio: "templo_principal"
Objetivos:
  1. "Hablar con el sacerdote Aldric"
  2. "Encontrar el campamento de los bandidos"
  3. "Recuperar la reliquia sagrada"
  4. "Devolver la reliquia al sacerdote"

Scripts necesarios:
  - Al hablar con el sacerdote -> Quest_Start "reliquia_templo"
  - Al coger la reliquia -> Quest_SetObjective (objetivo 3)
  - Al hablar con sacerdote teniendo reliquia -> Quest_Complete
```

**Ejemplo: Mision con multiples finales**
```
Nombre: "El Dilema del Mercader"
ID: "dilema_mercader"
Descripcion: "Un mercader te pide que recuperes su mercancia robada,
pero el ladron resulta ser un padre desesperado."

Objetivos:
  1. "Hablar con el mercader"
  2. "Encontrar al ladron"
  3. "Decidir que hacer"

Finales posibles (via scripts):
  A. Devolver la mercancia al mercader -> Quest_Complete (recompensa: oro)
  B. Dejar que el ladron se quede con ella -> Quest_Complete (recompensa: karma)
  C. Atacar al ladron -> Quest_Fail (consecuencias negativas)
```

---

## Sistema de Tiempo y Clima

### Configurar Tiempo del Juego

En las propiedades del Juego:

| Propiedad | Rango | Descripcion | Ejemplo |
|-----------|-------|-------------|---------|
| **Hora inicial** | 0-23 | Hora de inicio | 8 (las 8 de la manana) |
| **Minutos por hora** | 1-60 | Tiempo real por hora de juego | 5 |

**Ejemplo: Juego que transcurre en un dia**
```
Hora inicial: 6 (amanecer)
Minutos por hora: 2 (cada 2 minutos reales = 1 hora de juego)

Timeline del jugador:
  0:00 min reales -> 6:00 (amanecer)
  2:00 min reales -> 7:00 (manana)
  12:00 min reales -> 12:00 (mediodia)
  24:00 min reales -> 18:00 (atardecer)
  36:00 min reales -> 0:00 (medianoche)
```

### Fases del Dia

| Fase | Horas | Descripcion |
|------|-------|-------------|
| **Madrugada** | 0:00 - 5:59 | Noche profunda, muy oscuro |
| **Manana** | 6:00 - 11:59 | Amanece, luz natural |
| **Tarde** | 12:00 - 17:59 | Plena luz del dia |
| **Noche** | 18:00 - 23:59 | Atardece y oscurece |

**Ejemplo: Eventos basados en hora (via scripts)**
```
[Evento: Cada hora]
  -> [Condicion: Hora == 12]
     True -> [Mostrar: "Las campanas del pueblo anuncian el mediodia"]
  -> [Condicion: Hora == 0]
     True -> [Mostrar: "Un buho ulula en la oscuridad de la medianoche"]
  -> [Condicion: Hora == 6]
     True -> [Mostrar: "Los primeros rayos del sol iluminan el horizonte"]
```

### Tipos de Clima

| Clima | Efecto visual | Afecta a... |
|-------|--------------|-------------|
| **Despejado** | Cielo limpio | Nada |
| **Nublado** | Cielo cubierto | Descripcion de exteriores |
| **Lluvioso** | Esta lloviendo | Descripcion, algunos NPCs |
| **Tormenta** | Lluvia + truenos | Descripcion, eventos especiales |

**Ejemplo: NPCs que reaccionan al clima (via scripts)**
```
[Evento: Al cambiar clima]
  -> [Condicion: Clima == "Tormenta"]
     True -> [NPC_Move: "campesino" a "taberna"]
             [Mostrar: "El campesino corre a refugiarse en la taberna"]
  -> [Condicion: Clima == "Despejado"]
     True -> [NPC_Move: "campesino" a "campo_trigo"]
```

> **Nota**: Los interiores (IsInterior = true) no se ven afectados por el clima.

---

## Gestion de Audio

### Gestor de Musica (Menu Sonido -> Musica)

Administra la biblioteca de musica del mundo:

| Accion | Descripcion |
|--------|-------------|
| **Importar** | Anade archivo de audio (MP3, WAV, OGG) |
| **Eliminar** | Quita pista de la biblioteca |
| **Reproducir** | Previsualizacion de la pista |
| **Asignar a mundo** | Establece como musica global |

**Ejemplo: Configurar musica por zonas**
```
1. Importar pistas:
   - "ambiente_bosque.mp3" (2:30 minutos, loop)
   - "ambiente_mazmorra.mp3" (3:00 minutos, loop)
   - "combate_epico.mp3" (1:45 minutos)
   - "pueblo_tranquilo.mp3" (2:00 minutos, loop)

2. Asignar musica global:
   - En propiedades del Juego: Musica = "pueblo_tranquilo.mp3"

3. Asignar musica por sala:
   - "Bosque Oscuro": Musica = "ambiente_bosque.mp3"
   - "Mazmorra": Musica = "ambiente_mazmorra.mp3"
   - "Plaza del Pueblo": (usa la global)

4. Comportamiento:
   - El jugador empieza en el pueblo: suena "pueblo_tranquilo.mp3"
   - Entra al bosque: fade automatico a "ambiente_bosque.mp3"
   - Vuelve al pueblo: fade a "pueblo_tranquilo.mp3"
```

### Gestor de Efectos (Menu Sonido -> FX)

Administra la biblioteca de efectos de sonido:

| Accion | Descripcion |
|--------|-------------|
| **Importar** | Anade archivo de efecto (MP3, WAV) |
| **Eliminar** | Quita efecto de la biblioteca |
| **Reproducir** | Previsualizacion del efecto |

**Ejemplo: Efectos para eventos comunes**
```
Importar efectos:
  - "puerta_abrir.wav" (0.5 segundos)
  - "cofre_abrir.wav" (1 segundo)
  - "monedas.wav" (0.8 segundos)
  - "espada_desenvainar.wav" (0.6 segundos)
  - "paso_piedra.wav" (0.3 segundos)

Usar en scripts:
  [Al abrir puerta] -> [Sound_PlayEffect: "puerta_abrir"]
  [Al abrir cofre] -> [Sound_PlayEffect: "cofre_abrir"]
  [Al recoger oro] -> [Sound_PlayEffect: "monedas"]
```

---

## Diccionario del Parser

Personaliza los sinonimos de comandos para tu mundo.

### Acceder al Diccionario

1. Selecciona el nodo "Game" en el arbol
2. Clic en "Editar diccionario del parser"
3. Se abre el editor de diccionario

### Formato del Diccionario

```json
{
  "verbs": {
    "verbo_canonico": ["sinonimo1", "sinonimo2"]
  },
  "nouns": {
    "sustantivo_canonico": ["sinonimo1", "sinonimo2"]
  }
}
```

**Ejemplo: Diccionario para un juego de piratas**
```json
{
  "verbs": {
    "atacar": ["abordar", "asaltar", "embestir"],
    "robar": ["saquear", "desvalijar", "birlar"],
    "navegar": ["zarpar", "partir", "surcar"],
    "beber": ["trincar", "empinar"]
  },
  "nouns": {
    "espada": ["sable", "acero", "alfanje", "cimitarra"],
    "barco": ["navio", "galeon", "bergatin", "embarcacion"],
    "oro": ["doblones", "tesoro", "botin"],
    "capitan": ["patron", "maestre"]
  }
}
```

**Ejemplo: Como lo usa el jugador**
```
Diccionario configurado:
  "atacar": ["abordar"]
  "barco": ["galeon"]

El jugador escribe:
  > abordar el galeon

El parser traduce internamente a:
  > atacar barco

Y ejecuta la accion correspondiente.
```

---

## Exportar a Ejecutable

Crea un archivo `.exe` independiente de tu aventura.

### Requisitos

- SDK de .NET 8 instalado en tu PC
- (Opcional) Archivo .ico para icono personalizado

### Proceso de Exportacion

1. **Menu Archivo** -> Exportar como ejecutable...
2. **(Opcional)** Selecciona un icono `.ico`
3. Elige la carpeta de destino
4. Espera la compilacion (~1-2 minutos)
5. El resultado es un archivo de ~80-100 MB

**Ejemplo: Estructura del EXE generado**
```
MiAventura/
├── MiAventura.exe          # Ejecutable principal (~80-100 MB)
└── (el mundo .xaw esta embebido dentro del .exe)

El jugador solo necesita:
  1. Descargar MiAventura.exe
  2. Doble clic para jugar
  3. No necesita instalar .NET ni nada mas
```

### Caracteristicas del EXE

| Caracteristica | Descripcion |
|----------------|-------------|
| **Self-contained** | Incluye runtime .NET 8 |
| **Single file** | Todo en un solo archivo |
| **Mundo embebido** | El .xaw esta dentro del .exe |
| **Sin dependencias** | No necesita instalacion previa |
| **Icono personalizado** | Puedes usar tu propio .ico |
| **Portable** | Se puede ejecutar desde USB |

---

## Funciones de IA

### Generador de Datos (Menu IA -> Generar datos)

Genera contenido automaticamente para tu mundo.

**Ejemplo: Generar descripciones para todas las salas**
```
1. Menu IA -> Generar datos
2. Asegurate de tener el "Tema" configurado en propiedades del Juego
   Ejemplo: "Fantasia medieval, castillo en ruinas"
3. Clic en "Crear descripciones"
4. Espera mientras Ollama genera cada descripcion

Antes:
  Sala: "Torre del Mago"
  Descripcion: (vacia)

Despues:
  Sala: "Torre del Mago"
  Descripcion: "Estantes repletos de tomos antiguos cubren las paredes
  circulares. Un atril de bronce sostiene un grimorio abierto, y restos
  de experimentos alquimicos yacen sobre una mesa de roble."
```

**Ejemplo: Corregir generos gramaticales**
```
1. Clic en "Corregir articulos"
2. La IA analiza cada nombre de objeto/puerta

Antes:
  "Espada Legendaria" - Genero: Masculino (incorrecto)
  "Llave de Oro" - Genero: Masculino (incorrecto)

Despues:
  "Espada Legendaria" - Genero: Femenino -> "la espada"
  "Llave de Oro" - Genero: Femenino -> "la llave"
```

**Ejemplo: Generar imagenes para salas**
```
1. Todas las salas deben tener descripcion
2. Clic en "Generar imagenes"
3. Stable Diffusion crea imagen pixel art para cada sala

Configuracion de generacion:
  - Estilo: pixel art, 16-bit, retro game
  - Tamano: 896x256 pixels (panoramico)
  - Modelo: Stable Diffusion v1.5
  - Tiempo: 30-60 segundos por imagen (con GPU)
```

### Generador de Mundos (Menu IA -> Generador)

Crea mundos completos con ChatGPT/Claude.

**Ejemplo de uso:**
```
1. Menu IA -> Generador de mundos
2. Configura:
   Tematica: "Nave espacial abandonada, horror sci-fi"
   Salas: 12
   Puertas: 4
   NPCs: 3
   Objetos: 20
   Misiones: 2
3. Clic en "Copiar prompt"
4. Pega en ChatGPT o Claude
5. Descarga el archivo .xaw generado
6. Importalo en XiloAdventures

El prompt incluye:
  - Estructura JSON exacta
  - Todos los tipos de nodos de scripts
  - Reglas de consistencia
  - Ejemplos de cada tipo de entidad
```

---

## Atajos de Teclado

### Generales

| Atajo | Funcion |
|-------|---------|
| `Ctrl+S` | Guardar mundo |
| `Ctrl+P` | Probar juego |
| `Ctrl+Z` | Deshacer |
| `Ctrl+Shift+Z` | Rehacer |
| `Ctrl+Y` | Rehacer (alternativo) |

### Edicion

| Atajo | Funcion |
|-------|---------|
| `Ctrl+X` | Cortar salas seleccionadas |
| `Ctrl+C` | Copiar salas seleccionadas |
| `Ctrl+V` | Pegar salas |
| `Ctrl+A` | Seleccionar todo (en mapa) |
| `Delete` | Eliminar seleccion |

### Mapa

| Atajo | Funcion |
|-------|---------|
| `G` | Mostrar/ocultar cuadricula |
| `H` | Activar/desactivar snap |
| `F` | Centrar vista |
| `+` / `-` | Zoom in/out |
| `Rueda raton` | Zoom |
| `Boton central + arrastrar` | Desplazar vista |

### Arbol de Entidades

| Atajo | Funcion |
|-------|---------|
| `Doble clic` | Centrar entidad en mapa |
| `Delete` | Eliminar entidad |
| `F2` | Renombrar entidad |

---

## Validaciones del Editor

El editor valida automaticamente antes de guardar/probar:

| Validacion | Requisito | Mensaje de error |
|------------|-----------|------------------|
| ID de juego | Debe estar definido | "El juego necesita un ID" |
| Al menos una sala | Minimo 1 sala | "El mundo necesita al menos una sala" |
| Sala inicial | Debe existir y ser valida | "La sala inicial no existe" |
| Atributos del jugador | Suma = 100, minimo 10 cada uno | "Los atributos deben sumar 100" |
| Puertas cerradas | Deben tener llave asignada | "La puerta X no tiene llave" |
| Accesibilidad de llaves | Las llaves deben ser alcanzables | "La llave de X esta inaccesible" |
| Clave de encriptacion | 8 caracteres si esta activada | "La clave debe tener 8 caracteres" |

---

## Enlaces Relacionados

- [Pagina Principal](Home) - Vision general del proyecto
- [Sistema de Scripts](Scripting) - Referencia completa de nodos
- [Ventana del Jugador](Player) - Comandos y funciones de juego
