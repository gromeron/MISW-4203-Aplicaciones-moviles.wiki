# Sprint 2

### Producto y version a probar
The sofware design company (TSDC) solicita la creación de la versión para dispositivos móviles de la aplicación de Vinilos. Por lo que la estrategia de pruebas estará enfocada en crear una cobertura de pruebas automatizadas para dicha versión móvil nativa de Android la cual sera clasificada como V.1.0 . Realizando un conjunto de pruebas automatizadas de carácter instrumental en las que sera necesario hacer pruebas en una interfaz en donde se este ejecutando la aplicacion en un dispositivo fisico o uno virtualizado.

Funcionalidades bajo prueba 
1. Consultar catálogo de álbumes
2. Consultar la información detallada de un álbum
#3. Consultar el listado de artistas
#4. Consultar la información detallada de un artista
#5. Consultar listado de coleccionistas
#6. Consultar la información detallada de coleccionista
#7. Crear un álbum
#8. Asociar tracks con un álbum

--- 
### Objetivos

1. Realizar un set de pruebas automatizadas E2E (end two end) con [Spreso](https://developer.android.com/training/testing/espresso). 
2. Realizar de forma iterativa al finalizar las implementaciones de las historias de usuario antes de terminar el spring, las pruebas automatizadas.  
3. Mantener una cobertura de pruebas automatizadas por historia de usuario mayor al 80%
4. Crear un set de pruebas automatizadas que pueda ser ejecutado para diferentes versiones de Android que sean L o superiores.
5. Verificación funcional 
6. Validación funcional 
7. Enfocarnos en pruebas automatizadas

--- 
### Duracion
Dado que los Spring tienen una duracion de 2 semanas y que se cuenta con un equipo de 4 desarrolladores que haran tanto el desarrollo de las histtorias de usuario como las pruebas, con una dedicación de 8 horas por semana por persona. Dando como tal 64 horas hombre de trabajo. De este total se plantea que las ultimas 16 horas que corresponden al 25% del total asignadas para el spring sean utilizadas de forma exclusiva para el desarrollo de las pruebas.

### Presupuesto de pruebas
--- 
#### Recursos humanos
Dado el grado de experiencia que poseen los desarrolladores ya contratados y la habilidad que ellos tienen actualmente. Se plantea que la hora de trabajo este en 60 USD lo que nos daría 960 USD por persona por spring, así como un total de 3840 USD por el equipo de 4 integrantes por spring.
Este presupuesto integra tanto el presupuesto necesario para la creación de las funcionalidades como para las pruebas sin embargo como se habla que solo se destinara el 25% del tiempo en hacer las pruebas el presupuesto especifico para estas por Spring estará en 960 USD. El tipo de contratación no es por terminable entregado por lo que podría existir variaciones aceptables de un 25% que equivale a 4 horas adicionales para cada Spring por lo que quedaría finalmente un presupuesto por Spring de 1200 USD.

#### Recursos computacionales
Relacionado a la infraestructura necesaria para ejecutar las pruebas, para ahorrar costos se plantea que sean ejecutadas de forma local por parte de cada integrante. Por lo que no generaría sobre costos en el presupuesto de pruebas.

### Tecnicas, Niveles y Tipos
--- 
| Nivel       | Tipo        | Tecnica                      | Objetivo      |
|---------    |---------    |---------------------------   |---------      |
| Integracion | Funcionales | Pruebas automatizadas de API | 1,2,3,4,5,6,7 |
| Integracion | Negativas   | Pruebas automatizadas de API | 1,2,3,4,5,6,7 |
| Integracion | Positivas   | Pruebas automatizadas de API | 1,2,3,4,5,6,7 |

### Distribucion de esfuerzos
--- 
Se hará uso de la distribución de esfuerzos tipo Pirámide de Alister Scott, sin embargo, por el tiempo necesario para poder cumplir a cabalidad con dicha distribución se acota esta, enfocándonos en las pruebas automatizadas de API y las pruebas de componentes para poder validar que las funcionalidades cumplen con lo requerido, así como identificar posibles fallos evaluando escenarios negativos y poco comunes donde dicha funcionalidad puede verse afectada.

### Resultados de la estrategia de pruebas
--- 
[en este link podras acceder al set de pruebas realizadas desglozadas 1 por 1 ](https://uniandes.sharepoint.com/:x:/s/Ingenieria_de_Software_para_aplicaciones_moviles/EbWdM2iwkRpEnRTbPRgtVVQBsLSgUUpjbbdTPwcoZLhEyA?e=CnxeA2)