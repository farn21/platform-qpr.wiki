Las capas se aplican a mapbox como **vector** o como **raster**.

Para agregar una nueva capa hay que editar **config.json**.

#### Agregar la fuente al proyecto

La fuente tiene que estar accesible en una fuente de assets y posteriormente registrada en la sección **mapStyle**/**mapboxSources**. 

    "mapStyle": {
      "mapboxSources": {
        "renabap": {
          "type": "vector",
          "tiles": [
            "https://vector-tiles.mapseed.org/renabap-polygons/{z}/{x}/{y}.pbf"
          ],
          "maxzoom": 16
        }
      }
    }

- **mapStyle**: contiene la configuración de las capas, **mapboxSources** para la fuentes y **layersGroups** para la aplicación de esas fuentes en el mapa.
- **mapboxSources**: los objetos con las fuentes de capas.

La configuración de cada fuente es un objeto con:

- Nombre para identificarlo. En el ejemplo es renabap.
- El tipo de fuente (vector o raster)
- Los tiles son las capas, tienen que estar disponibles por url.
- Maxzoom para la visualización inicial.
     
      "renabap": {  
        "type": "vector",
        "tiles": [
          "https://vector-tiles.mapseed.org/renabap-polygons/{z}/{x}/{y}.pbf"
        ],
        "maxzoom": 16
      }

#### Agregar la capa al mapa

Agregamos la capa al mapa en **layerGroups**, donde se encuentran todas las capas.

    "layerGroups": [
        ...
        {
          "id": "renabap",
          "interactive": true,
          "popupContent": "<p style='color: #aaa; display: block; font-family: Montserrat, sans-serif; margin: 0; padding: 0 1rem 0 0;font-size:.875rem;'>ID: {{id_renabap}}</p><h3 style='font-family: Montserrat, sans-serif; font-weight: 400; margin: 0;font-size:1rem;'>{{nombre_bar}}</h3>",
          "mapboxLayers": [
            {
              "id": "renabap",
              "type": "fill",
              "source": "renabap",
              "source-layer": "renabap-polygons",
              "paint": {
                "fill-color": "#ff7043",
                "fill-opacity": 0.4
              }
            },
            {
              "id": "renabap-outlines",
              "type": "line",
              "source": "renabap",
              "source-layer": "renabap-polygons",
              "paint": {
                "line-color": "#ff7043",
                "line-opacity": 0.7,
                "line-width": 2
              }
            }
          ]
        }
        ....
    ]

