# Acuerdo sobre flujo de trabajo
Se hará mediante **GitFlow** vía *pull requests*, en la modalidad *squash and merge*.

## Repositorios
__Nombre__ | __Ubicación (url/directorio)__ | __Propósito__
---|---|---
 Backend de Vinilos | https://github.com/gromeron/BackVynils | Repositorio de trabajo con el backend del proyecto el cual es un fork del repositorio suministrado por el tutor del curso
 Frontend Principal | https://github.com/gromeron/MISW-4203-Aplicaciones-moviles | Repositorio principal de trabajo con el frontend del proyecto
 Wiki del proyecto | https://github.com/gromeron/MISW-4203-Aplicaciones-moviles/wiki | Wiki con la documentación e información pertinente del proyecto y de las entregas del equipo

## Ramas

__Nombre rama__ | __Propósito__
---|---
master | Rama principal
develop | Rama de desarrollo utilizada para recibir los avances de cada desarrollador
release | Rama release utilizada para los despliegues a partir de `develop`
featNombre-del-feature | Rama del feature: Nombre del feature a partir de `develop`


## Acuerdos
__Acción__ | __Quién__ | __Cuándo__ | __Dónde__
---|---|---|---
Creación | Gustavo Romero | Semana 1 | Repositorio remoto
Clonación | Todos | Al iniciar el proyecto con control de versiones | Repositorio local en la máquina de trabajo
Actualización | Todos | Periodicamente cuando se tenga vance | En la rama feat*** de trabajo de cada integrante del equipo
Creación rama `develop` | Gustavo Romero | Semana 2 | En el repositorio remoto
Creación IC/CD Workflow | Gustavo Romero | Semana 2 | En el repositorio remoto
Creación ramas `feat****` | Cada desarrollador | Semana 2 | En el repositorio local y remoto
Integracion de `feat****` a `develop` | Todos | Cada vez de tenga una funcionalidad lista y con pruebas | Desde la rama `feat****` por medio de la palabra `[MERGE2DEVELOP]` ó `[MERGE2DEV]` via Pull Request 
Integracion de `develop` a `release` | Todos | Cuando se defina un grupo de funcionalidades por el grupo | Desde cualquiera de las ramas de los desarrolladores del equipo  por medio de la palabra `[MERGE2RELEASE]`
Integracion de `release` a `master` | Todos | Cuando lo defina el grupo | Desde cualquiera de las ramas de los desarrolladores del equipo por medio de la palabra `[MERGE2MASTER]`
Integración | Github Action | Al terminar cada ciclo de IC | A la rama `release` y de `release` a `main`

## Flujo
![image](https://user-images.githubusercontent.com/98790008/186203439-3ae81df9-3128-4a62-ba06-c2c57c2829ce.png)