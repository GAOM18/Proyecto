# Diagramas – Corta Vidrio

## 1. Diagrama de casos de uso

```mermaid
flowchart LR
    V(("👤 Vendedor"))
    subgraph S["Sistema Corta Vidrio"]
        UC1(["Ingresar pedido"])
        UC2(["Buscar retazo"])
        UC3(["Calcular sobrante"])
        UC4(["Ver precio"])
        UC5(["Validar que exista pedido"])
    end
    V --> UC1
    V --> UC2
    V --> UC3
    V --> UC4
    UC2 -.->|"incluye"| UC5
    UC3 -.->|"incluye"| UC5
    UC4 -.->|"incluye"| UC5
```

## 2. Diagrama de flujo general (menú)

```mermaid
flowchart TD
    A(["Inicio"]) --> B["Inicializar variables, constantes y lista de retazos"]
    B --> C{"¿seguir == True?"}
    C -- No --> Z(["Fin"])
    C -- Sí --> D[/"Mostrar menú y leer opción"/]
    D --> E{"¿Qué opción eligió?"}
    E -- "1" --> O1["Ingresar pedido"]
    E -- "2" --> O2["Buscar retazo"]
    E -- "3" --> O3["Calcular sobrante"]
    E -- "4" --> O4["Ver precio"]
    E -- "5" --> O5["seguir = False"]
    E -- "Otra" --> X[/"Mostrar: opción inválida"/]
    O1 --> C
    O2 --> C
    O3 --> C
    O4 --> C
    O5 --> C
    X --> C
```

## 3. Diagrama de flujo – Opción 2: Buscar retazo

```mermaid
flowchart TD
    A(["Inicio opción 2"]) --> B{"¿largo == 0?"}
    B -- Sí --> C[/"Mostrar: ingrese un pedido primero"/]
    C --> Z(["Volver al menú"])
    B -- No --> D["encontrado = False"]
    D --> E{"¿Quedan retazos por revisar?"}
    E -- Sí --> F["Tomar el siguiente retazo"]
    F --> G{"¿Cabe normal o girado?"}
    G -- No --> E
    G -- Sí --> H[/"Mostrar retazo encontrado"/]
    H --> I["encontrado = True"]
    I --> J["break: salir del ciclo"]
    J --> K{"¿encontrado == False?"}
    E -- No --> K
    K -- Sí --> L[/"Mostrar: no hay retazo, cortar de la plancha"/]
    L --> Z
    K -- No --> Z
```

## 4. Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph I["Capa de interfaz (consola)"]
        M["Menú principal: print / input"]
    end
    subgraph L["Capa de lógica"]
        O1["Ingresar pedido: validar medidas mayores a 0"]
        O2["Buscar retazo: recorrer lista, normal o girado"]
        O3["Calcular sobrante: regla de 10 cm"]
        O4["Ver precio: regla de 160 cm"]
    end
    subgraph D["Capa de datos (en memoria)"]
        P["Pedido: largo, ancho"]
        R["Lista de retazos"]
        K["Constantes: plancha_largo = 214, precio_m2"]
    end
    M --> O1
    M --> O2
    M --> O3
    M --> O4
    O1 --> P
    O2 --> P
    O2 --> R
    O3 --> P
    O3 -->|"append"| R
    O4 --> P
    O3 --> K
    O4 --> K
```
