Código rails
## Manejar la base de datos desde terminal
> rails console

### Hacer cambios momentáneos 
> rails console --sandbox

## Obtener datos por get
Dado que se quiera obtener los datos mandados por el método get, con el parámetro ejemplo, con el dato almacenado "uno"
> ?ejemplo=uno

Colocar en el controlador:
> @nombreDeVariable = params[:ejemplo]

Colocar en vista:
> <%= @nombreDeVariable %>

##Rutas para renderizar una acción
###Index
Para acceder al index de ServiceRequest, sería de esta manera:
>service_requests?parametros=loquesea

###Show
Para acceder al show de ServiceRequest, sería de esta manera:
>service_requests/loquesea 