Los formularios de QPR se crean y modifican en:

**/src/flavors/quepasa/config.json**

Ahora existen algunos formularios, por ejemplo el de calidad de agua tiene el siguiente formato (sin todos los inputs):

    "place":{
       ...
       {
          "category": "agua-calidad",
          "formId": "agua-calidad",
          "includeOnForm": true,
          "includeOnList": true,
          "name": "location_type",
          "datasetSlug": "quepasa-input",
          "icon_url": "/static/css/images/markers/marker-agua.svg",
          "value": "agua-calidad",
          "label": "Calidad Del Agua",
          "geospatialAnalysis": [
            {
              "name": "subbasin_name",
              "type": "pointInPolygon",
              "analysisTarget": "riachuelo-subbasins.geojson",
              "propertiesToPluck": [
                {
                   "name": "NOMBRE"
                }
              ]
            }
          ],
          "visibleLayerGroupIds": [
            "riachuelo-subbasins"
          ],
          "multi_stage": [{
              "start_field_index": 1,
              "end_field_index": 2,
              "header": "Calidad del Agua",
              "description": ""
            },{
              "start_field_index": 3,
              "end_field_index": 4,
              "header": "Calidad del Agua",
              "description": ""
            }
          ],
          "fields": [
            {
              "name": "lng-lat",
              "type": "lng_lat"
            },
            {
              "name": "intro-calidad-agua",
              "type": "informational_html",
              "content": "<h3>¿Querés compartir una situación vinculada a la calidad de agua en la cuenca Matanza-Riachuelo?</h1><br><h4>¡Completá el siguiente formulario!</h3><br><br>"
            },
          ]
       }
    }

# Crear un formulario

En la sección **place** dentro de la lista **place_detail** se debe crear un nuevo "objeto":

    "place": {
      "place_detail": [{
        ...
      }]
    }

Los atributos iniciales de ese objeto, tienen información general del formulario:

    "category": "agua-calidad",
    "formId": "agua-calidad",
    "includeOnForm": true,
    "includeOnList": true,
    "name": "location_type",
    "datasetSlug": "quepasa-input",
    "icon_url": "/static/css/images/markers/marker-agua.svg",
    "value": "agua-calidad",
    "label": "Calidad Del Agua",
    "geospatialAnalysis": [
      {
        "name": "subbasin_name",
        "type": "pointInPolygon",
        "analysisTarget": "riachuelo-subbasins.geojson",
        "propertiesToPluck": [
          {
            "name": "NOMBRE"
          }
         ]
       }
     ]

- **Category** y **formId** son identificadores dentro de la interfáz de usuario.
- **datasetSlug** es el identificador en relación a los datasets guardados en la API.

## Formulario por etapas

El formulario puede ser dividido en etapas:

    "multi_stage": [{
        "start_field_index": 1,
        "end_field_index": 2,
        "header": "Calidad del Agua",
        "description": ""
    },{
        "start_field_index": 3,
        "end_field_index": 4,
        "header": "Calidad del Agua",
        "description": ""
    }]

Se debe agregar **Multi stage**, que es una lista de objetos con propiedades que indican:

- **Start Field Index** es el índice que indica a partir de que campo de la lista de campos se debe mostrar.
- **End Field Index** es el índice que indica el último de los campos de la lista de campos se debe mostrar.

Entonces, si tenemos 4 campos divididos en 2 etapas, puede ser representado como el ejemplo anterior.

## Campos del formulario

Los campos son objetos que van dentro de la lista **fields**:

    "place": {
      "place_detail": [{
         "fields": [{
            ...
         }]
      }]
    }

- **Name**: identificador para el campo
- **Type**: tipo de campo:
    -  **text**: indica que es un campo de tipo input text.
    -  **textarea**: indica que es un área de campo.
    -  **dropdown**: indica que es un campo de selección.
    -  **big_checkbox**: indica que es un combo múltiple.
    -  **big_radio**: indica que es un combo de tipo radio.
    -  **informational_html**: indica que es un elemento de texto abierto.
- **Prompt**: texto título del campo, solo se muestra en el formulario, no se incluye en la base de datos.
- **Display Prompt**: texto título del campo que solo se guarda en la base de datos y se muestra en la visualización del reporte.
- **Hidden Default**: Activa ó desactiva por defecto el ocultamiento. Esto se utiliza como trigger de otro campo.
- **Optional**: Declara si el campo es requerido o no.
- **Content**: Es el contenido incluido para el tipo de campo en el formulario. Por ejemplo, para **dropdown** va una lista de opciones y para **informational_html** un texto abierto.

#### Contenido del campo

**big_checkbox**

Necesita que agregue una lista de opciónes:

    {
        "name": "proteccion",
        "type": "big_checkbox",
        "prompt": "¿Por qué motivos crees que este espacio cuenta con algún tipo de protección o reconocimiento por parte de las autoridades?",
        "hidden_default": true,
        "display_prompt": "Motivos de espacio",
        "optional": false,
        "content": [
          {
            "label": "Porque es un área natural importante para el ecosistema",
            "value": "porque-natural-ecosistema"
          },{
            "label": "Por su biodiversidad",
            "value": "por-biodiversidad"
          },{
            "label": "Porque es un espacio recreativo y social frecuentado por la comunidad",
            "value": "porque-espacio-recreativo"
          }
         ]
    }

**dropdown**

Es igual que big_checkbox:

    {
        "name": "proteccion",
        "type": "dropdown",
        "prompt": "¿Por qué motivos crees que este espacio cuenta con algún tipo de protección o reconocimiento por parte de las autoridades?",
        "hidden_default": true,
        "display_prompt": "Motivos de espacio",
        "optional": false,
        "content": [
          {
            "label": "Porque es un área natural importante para el ecosistema",
            "value": "porque-natural-ecosistema"
          },{
            "label": "Por su biodiversidad",
            "value": "por-biodiversidad"
          },{
            "label": "Porque es un espacio recreativo y social frecuentado por la comunidad",
            "value": "porque-espacio-recreativo"
          }
         ]
    }

**big_radio**

Es igual que big_checkbox:


    {
        "name": "proteccion",
        "type": "big_checkbox",
        "prompt": "¿Por qué motivos crees que este espacio cuenta con algún tipo de protección o reconocimiento por parte de las autoridades?",
        "hidden_default": true,
        "display_prompt": "Motivos de espacio",
        "optional": false,
        "content": [
          {
            "label": "Porque es un área natural importante para el ecosistema",
            "value": "porque-natural-ecosistema"
          },{
            "label": "Por su biodiversidad",
            "value": "por-biodiversidad"
          },{
            "label": "Porque es un espacio recreativo y social frecuentado por la comunidad",
            "value": "porque-espacio-recreativo"
          }
         ]
    }

**informational_html**

    {
        "name": "proteccion",
        "type": "informational_html",
        "prompt": "",
        "content": "<p>Mensaje</p>"
    }

#### Triggers

Los triggers son funciones que tiene un campo para activar o desactivar otros campos. 

Si tenemos un multiplechoice con dos elementos, **Si** y **No**, y al seleccionar una opción debería responder otra pregunta, agregamos la relacion de campos por el nombre (name):

    {
        "name": "proteccion",
        "type": "big_checkbox",
        "prompt": "Pregunta",
        "display_prompt": "Pregunta",
        "triggers": [
          {
            "value": "si",
            "targets": [
               "si-respuesta"
            ]
          }
        ],
        "content": [
          {
            "label": "Si",
            "value": "si"
          },{
            "label": "No",
            "value": "no"
          }
         ]
    },{
        "name": "si-respuesta",
        "type": "text",
        "prompt": "Pregunta 2",
        "display_prompt": "Pregunta 2",
        "hidden_default": true
    }

En el caso del campo **si-respuesta**, siempre debe tener el campo **hidden_default** en *true*.

