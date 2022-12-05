## Product Backlog

| Identificador  | Épica | Nombre               | Descripción     | Responsables      | 
|----------------|----------------------|-----------------|------------------|---|
| [HU06](HU06) | Gestión de coleccionista | Consultar la información detallada de coleccionista | Como usuario vistante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | GR |
| [HU07](HU07) | Gestión de álbumes | Crear un álbum | Como coleccionista quiero agregar un álbum al listado | HI |
| [HU08](HU08) | Gestión de álbumes | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | EM |

## Diseño Arquitectónico
### Diagrama de clases
![image](https://user-images.githubusercontent.com/98790008/198898542-cd37e8ba-247b-486a-8825-db0adcb006c1.png)

### Diagrama de componentes
![image](https://user-images.githubusercontent.com/99194608/198924996-770f10b7-2040-4f40-a80d-db519399a8cf.png)

### Diagrama de paquetes
![image](https://user-images.githubusercontent.com/98790008/198926520-1b3d26c6-cda3-4521-9f30-a1b66b89e495.png)
```
.
├── data
│   ├── db
│   │   ├── AlbumMock.kt
│   │   ├── ArtistMock.kt
│   │   └── CollectorMock.kt
│   ├── model
│   │   ├── Album.kt
│   │   ├── CollectorAlbum.kt
│   │   ├── Collector.kt
│   │   ├── Comment.kt
│   │   ├── FavoritePerformer.kt
│   │   ├── Performer.kt
│   │   ├── PerformerPrize.kt
│   │   └── Track.kt
│   ├── repository
│   │   ├── AlbumRepository.kt
│   │   ├── ArtistRepository.kt
│   │   └── CollectorRepository.kt
│   └── service
│       ├── AlbumApi.kt
│       ├── ApiClient.kt
│       ├── ArtistApi.kt
│       ├── CollectorApi.kt
│       ├── RetrofitBroker.kt
│       └── VolleyBroker.kt
├── view
│   ├── album
│   │   ├── AlbumAdapter.kt
│   │   ├── AlbumDetailActivity.kt
│   │   ├── AlbumListActivity.kt
│   │   └── AlbumViewHolder.kt
│   ├── artist
│   │   ├── ArtistAdapter.kt
│   │   ├── ArtistDetailActivity.kt
│   │   ├── ArtistListActivity.kt
│   │   └── ArtistViewHolder.kt
│   └── collector
│       ├── CollectorAdapter.kt
│       ├── CollectorListActivity.kt
│       └── CollectorViewHolder.kt
└── viewmodel
    ├── AlbumViewModel.kt
    ├── ArtistViewModel.kt
    └── CollectorViewModel.kt
```

## Estrategia de pruebas
* [Estrategia de pruebas Sprint 3](Estrategia-de-pruebas-sprint-3)

## APK del proyecto
- [Vynils-APK](https://github.com/gromeron/MISW-4203-Aplicaciones-moviles/releases/download/v3.0/app-vynils-v3.0.apk)

## Grafica de velocidad del sprint 2

![Burn-down-chart](https://user-images.githubusercontent.com/98790008/202938119-253313d7-e0c3-405e-97be-9a806a9d4d14.png)

## Reflexión de la estimación del sprint 2
Después de analizar los avances del sprint 2 llegamos la conclusión que tiempos de desarrollo alcanzados estuvieron bastante cercanos a los estimados, incluso por debajo.  En el sprint 2 hubo necesidad de mejorar la arquitectura de la aplicación ya que al comienzo no se tenia muy clara la distribución de los paquetes ni la aplicación del patrón MVVM el cual fue el seleccionado.  Se nos pasó por alto incluir los datos del perfilamiento, los cuales van a ser incluidos en la entrega del Sprint 3.

Se espera que en esta nueva iteración tengamos un avance en lo que respecta a la iteración pasada.

## Micro optimizaciones realizadas

- Mejoramiento de la arquitectura MVVM
- Paqueteria de archivos reorganizada
- Avance con las primeras historias de usuario del segundo sprint
- Inicio del uso de corutinas para mejoramiento en el performance de la aplicación
- Inclusión de observables en el ViewModel para mejorar el comportamiento de la vista ante cambios que vienen de la API
- La aplicación cumple con el concepto de vistas recicladas, ya que hace uso del módulo `RecyclerView` el cual permite reciclar las vistas en los componentes de listar elementos, y los consume nuevamente.
- Se hizo la implementación del concepto de Data Binding, el cual permite optimizar memoria en la aplicación ya que los llamados a las variables no se hacen de manera repetitiva y solamente se renuevan las peticiones de los datos que hayan cambiado.
- Se incluyo el uso de variables en el documento `strings.xml` asi como las de `colors.xml`

## Reporte de perfilamiento de la App

1. Se hizo el perfilamiento de la aplicación y se pudo probar el funcionamiento de la misma asi como el uso de recursos que presenta, tal y como se puede observar en el [reporte de perfilamiento](Reporte-de-perfilamiento).

## Buenas prácticas en accesibilidad

1. Se hizo uso del `code inspecor` para inspeccionar la aplicación y se pudo observar que hacian falta las mejoras referentes a los tags de las imágenes los cuales son atributos `contentDescrption`.

![Screenshot from 2022-11-29 21-46-52](https://user-images.githubusercontent.com/98790008/205537967-ac5bea09-7501-4ca1-be65-4bbfec480fdc.png)

Finalmente tras haber corregido los errores sugeridos de accesibilidad vemos que el reporte no presenta errores.
![Screenshot from 2022-12-04 21-37-51](https://user-images.githubusercontent.com/98790008/205538055-151a2d38-c41f-4572-9ca9-f3784593c001.png)



## Reuniones
- [Domingo 27NOV22](https://uniandes-my.sharepoint.com/:v:/g/personal/g_romeron2_uniandes_edu_co/EQV4hcBT0ydGoXVzBGbKUUkBC8KuyBPwb8uDdfjSGsw1Pw?e=FHZkoX)
- [Domingo 04DIC22](https://uniandes.sharepoint.com/:v:/s/Ingenieria_de_Software_para_aplicaciones_moviles/EUEOgGlW_cpDvaoxCr7Y47IBbaRbSeP9nYQPedUflpZ4Bw?e=BvzieO)

