# Corta Vidrio
 
Sistema de consola en Python para gestionar pedidos de cortes de vidrio: busca retazos reutilizables, calcula sobrantes y determina el precio según las reglas del negocio.
 
## Integrantes
 
- Gabriel Alejandro Onofre Murillo
 
## Asignatura
 
Lógica de Programación – Ingeniería en Sistemas, UIDE
Proyecto integrador: *El impacto de las nuevas tecnologías en la sociedad: desarrollo y proyección de soluciones informáticas*
 
## Fecha
 
22 de diciembre de 2026
 
## Objetivo del sistema
 
Reemplazar el cálculo manual de los cortes de vidrio en un negocio de aluminio y vidrio. Antes, cada pedido se dibujaba y calculaba a mano, lo que tomaba tiempo y provocaba desperdicio de material. El sistema ayuda a:
 
- Aprovechar los retazos que ya existen antes de cortar una plancha nueva.
- Decidir de forma automática si un sobrante se guarda o es desperdicio.
- Calcular el precio de forma rápida y con un criterio siempre igual.
 
## Funcionalidades
 
| Opción | Funcionalidad | Descripción |
|---|---|---|
| 1 | Ingresar pedido | Registra el largo y el ancho de la pieza en cm. Valida que ambas medidas sean mayores a 0 antes de guardarlas. |
| 2 | Buscar retazo | Recorre la lista de retazos y busca el primero donde la pieza cabe, ya sea en posición normal o girada. Si ninguno sirve, indica que se debe cortar de la plancha. |
| 3 | Calcular sobrante | Calcula lo que sobra al cortar la pieza a lo largo de la plancha (214 cm). Si el sobrante es menor a 10 cm se considera desperdicio; si no, se agrega automáticamente a la lista de retazos. |
| 4 | Ver precio | Calcula el precio por metro cuadrado. Si la pieza mide más de 160 cm de largo, se cobra el largo completo de la plancha (214 cm). Muestra el detalle del cálculo. |
| 5 | Salir | Termina el programa. |
 
### Reglas del negocio
 
- Largo de la plancha: **214 cm**.
- Sobrante menor a **10 cm** → desperdicio.
- Pieza con largo mayor a **160 cm** → se cobra como 214 cm.
- Las opciones 2, 3 y 4 requieren que primero exista un pedido.
 
## Contenidos de la asignatura aplicados
 
- **Variables y constantes:** medidas del pedido, largo de la plancha y precio por m².
- **Estructuras condicionales:** `if`, `elif`, `else` con operadores `and` / `or` para validar medidas y aplicar las reglas.
- **Estructuras repetitivas:** ciclo `while` para el menú y ciclo `for` para recorrer los retazos.
- **Listas:** inventario de retazos, con `append` para agregar sobrantes nuevos.
- **Bandera (`encontrado`) y `break`** para controlar la búsqueda.
 
## Estructura del repositorio
 
```
├── corta_vidrio.py   # Código del sistema
├── diagramas.md      # Casos de uso, diagramas de flujo y arquitectura
└── README.md
```
 
## Cómo ejecutarlo
 
Requiere Python 3.
 
```
python corta_vidrio.py
```
 
Luego elige una opción del menú escribiendo su número.
