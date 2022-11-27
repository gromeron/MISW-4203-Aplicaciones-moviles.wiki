## Product Backlog

| Identificador  | Épica | Nombre               | Descripción     | Responsables      | 
|----------------|----------------------|-----------------|------------------|---|
| [HU03](HU03) | Gestión de artistas | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan | GR - HI  |
| [HU04](HU04) | Gestión de artistas | Consultar la información detallada de un artista | Como usuario visitante quiero vel el detalle de un artista para ampliar la infoirmación sobre él | EM - LC |
| [HU05](HU05) | Gestión de coleccionistas | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de colecciones para seleccionar el que más me interese | EM - HI |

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
* [Estrategia de pruebas Sprint 2](Estrategia-de-pruebas-sprint-2)

## APK del proyecto
- [Vynils-APK](https://github.com/gromeron/MISW-4203-Aplicaciones-moviles/releases/download/v2.0/app-vynils-v2.0.apk)

## Grafica de velocidad del sprint 1

![Burn-down-chart](https://user-images.githubusercontent.com/98790008/202938119-253313d7-e0c3-405e-97be-9a806a9d4d14.png)

## Reflexión de la estimación del sprint 1
Después de analizar los avances del sprint 1 llegamos la conclusión que lo estimado estuvo cercano a lo estimado, aunque en el sprint 2 hubo necesidad de mejorar la arquitectura de la aplicación ya que al comienzo no se tenia muy clara la distribución de los paquetes ni la aplicación del patrón seleccionado.

Se espera que en esta nueva iteración tengamos un avance en lo que respecta a la iteración pasada.

## Micro optimizaciones realizadas

- Mejoramiento de la arquitectura MVVM
- Paqueteria de archivos reorganizada
- Avance con las primeras historias de usuario del segundo sprint
- Inicio del uso de corutinas para mejoramiento en el performance de la aplicación
- Inclusión de observables en el ViewModel para mejorar el comportamiento de la vista ante cambios que vienen de la API

## Reporte de perfilamiento de la App

1. La aplicación cumple con el concepto de vistas recicladas, ya que hace uso del módulo `RecyclerView` el cual permite reciclar las vistas en los componentes de listar elementos, y los consume nuevamente.
2. Se hizo la implementación del concepto de Data Binding, el cual permite optimizar memoria en la aplicación ya que los llamados a las variables no se hacen de manera repetitiva y solamente se renuevan las peticiones de los datos que hayan cambiado.


## Reuniones
- [Miercoles 16NOV22](https://uniandes.sharepoint.com/:v:/s/Ingenieria_de_Software_para_aplicaciones_moviles/EaOb8Csmsr5EtFugJ1O1XFgBkMkK9VYcnGH0GzQtZ26baQ?e=4aKDnV)
- [Sabado 19NOV22](https://uniandes.sharepoint.com/:v:/s/Ingenieria_de_Software_para_aplicaciones_moviles/ET66o7AZD11Itd9jVIiHUTYBDR3gytu0egN42EITzzdmKA?e=DV5qA8)
