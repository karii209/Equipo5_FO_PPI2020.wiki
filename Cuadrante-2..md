GEMAS DE APRENDIZAJE.

## *Prototipo de baja fidelidad*
![](https://github.com/karii209/Equipo5_FO_PPI2020/blob/master/Prototipo_Baja_Fidelidad.jpg?raw=true)

## *Prototipo Mediana fidelidad*
![](https://github.com/karii209/Equipo5_FO_PPI2020/blob/master/Prototipo%20de%20baja%20fodelidad..png?raw=true)
https://marvelapp.com/prototype/63a82g8

# Historia de usuarios
![](https://github.com/karii209/Equipo5_FO_PPI2020/blob/master/historia.PNG?raw=true)
# Criterios de aceptación
![](https://github.com/karii209/Equipo5_FO_PPI2020/blob/master/criterios.PNG)
![](https://github.com/karii209/Equipo5_FO_PPI2020/blob/master/criterios1.PNG)

## Historias de Usuario y Criterios de Aceptación
<table>
  <tr>
    <th>ID</th>
    <th>Rol</th>
    <th>Caracteristica/Funcionalidad</th>
    <th>Razon/Resultado</th>
    <th>Escenario</th>
    <th>Criterio de aceptacion</th>
    <th>Contexto</th>
    <th>Evento</th>
    <th>Resultado/Comportamiento esperado</th>
  </tr>
  <tr> 
    <td rowspan = "2">1</td>
    <td rowspan = "2">Como un conductor previamente registrado en la aplicación movil</td>
    <td rowspan = "2">Requiero ver el estado de los buses</td>
    <td rowspan = "2">Para movilizarme puntal  y seguro a cada estacion</td>
    <td >1</td>
    <td>Visualizacion exitosa</td>
    <td>Cuando el conductor y el bus estan previamente registrados </td>
    <td>Al presionar el boton " ver estado"</td>
    <td>El sistema muestra el estado de los componentes del bus que tengan sensores o alguna forma de saber su estado(baterias,etc)</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Visualizacion no exitosa</td>
    <td>Cuando el conductor y/o el bus no estan previamente registrados</td>
    <td>Al presionar el boton " ver estado" se validan los datos y se encuentran inconsistencias</td>
    <td>El sistema muestra una alerta la cual dice lo siguiente: "El conductor y/o bus no estan previamente registrados"</td>
</tr>

<tr> 
    <td rowspan = "2">2</td>
    <td rowspan = "2">Como un gerente </td>
    <td rowspan = "2">Quiero estar al tanto de la información de los buses</td>
    <td rowspan = "2">Para poder actuar dependiendo la situación que se presente con respecto a estos</td>
    <td >1</td>
    <td>Inicio de transferencia de informacion de el estado del bus exitoso</td>
    <td>Cuando el gerente requiere ver los datos de un bus correctamente registrado</td>
    <td>Al presionar el boton "ver estado"- "transferencia de datos" se validan los datos del gerente y del bus, 
     luego le envian todos los datos del bus al gerente</td>
    <td>El sistema permite el acceso a las funcionalidades de la aplicación</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Inicio de transferencia de informacion de el estado del bus no exitoso</td>
    <td>Cuando el gerente requiere ver los datos de un bus que no hace parte de su compañia</td>
    <td>Al presionar el boton  "ver estado"- "transferencia de datos" se validan los datos del gerente y del bus, se 
     nota una incosistencia debido a que el gerente no hace parte de la compañia del bus</td>
    <td>El sistema muestra una alerta diciendo "Usted no tiene permisos para visualizar el estado de este bus"</td>
</tr>

<tr>
    <td>3</td>
    <td>Como un usuario nuevo</td>
    <td>Requiero registrarme</td>
    <td>Para darle un uso a la aplicacion movil</td>
    <td>1</td>
    <td>Registro exitoso</td>
    <td>El nuevo usuario llena todos los datos correctamente.</td>
    <td>Da click en el boton "registrarse" y llena sus datos</td>
    <td>Muestra un mensaje diciendo: "Registro exitoso"</td>
</tr>

<tr>
    <td>4</td>
    <td>Como un cliente</td>
    <td>Requiero ver la informacion de la bateria </td>
    <td>Para que el viaje sea mucho más seguro y rápido para mi y para los usuarios.</td>
    <td>1</td>
    <td>Visualizacion exitosa</td>
    <td>Cuando el cliente y el bus estan previamente registrados</td>
    <td>Al presionar el boton " ver estado"- "ver informacion detallada"-"bateria"</td>
    <td>El sistema muestra la informacion de la bateria que esta disponible</td>
</tr>

<tr>
    <td>5</td>
    <td>Como un conductor previamente registrado</td>
    <td>Requiero contactarme por chat de voz con mi gerente</td>
    <td>Para poder trabajar de manera óptima e iniciar con mi labor.</td>
    <td>2</td>
    <td>Contacto con gerente no exitoso</td>
    <td>El usuario envia correctamente el audio de voz, pero el gerente no se encuentra conectado a internet</td>
    <td>Presionar el "chat de voz"- elegir a la persona a enviar el audio de voz, grabar el audio de voz y presionar 
     el boton "enviar"</td>
    <td>El sistema no entrega correctamente el mensaje y le da un aviso a la persona que lo envio diciendo "no se pudo enviar el mensaje debido a que "nombre de la persona a recibir mensaje" no se encuentra conectado a internet"</td>
</tr>
</table>

## Historias de Usuario y Criterios de Aceptación
<table>
  <tr>
    <th>ID</th>
    <th>Rol</th>
    <th>Caracteristica/Funcionalidad</th>
    <th>Razon/Resultado</th>
    <th>Escenario</th>
    <th>Criterio de aceptacion</th>
    <th>Contexto</th>
    <th>Evento</th>
    <th>Resultado/Comportamiento esperado</th>
  </tr>
  <tr> 
    <td rowspan = "2">1</td>
    <td rowspan = "2">Como un conductor previamente registrado en la aplicación movil</td>
    <td rowspan = "2">Requiero ver el estado de los buses</td>
    <td rowspan = "2">Para movilizarme puntal  y seguro a cada estacion</td>
    <td >1</td>
    <td>Visualizacion exitosa</td>
    <td>Cuando el conductor y el bus estan previamente registrados </td>
    <td>Al presionar el boton " ver estado"</td>
    <td>El sistema muestra el estado de los componentes del bus que tengan sensores o alguna forma de saber su estado(baterias,etc)</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Visualizacion no exitosa</td>
    <td>Cuando el conductor y/o el bus no estan previamente registrados</td>
    <td>Al presionar el boton " ver estado" se validan los datos y se encuentran inconsistencias</td>
    <td>El sistema muestra una alerta la cual dice lo siguiente: "El conductor y/o bus no estan previamente registrados"</td>
</tr>

<tr> 
    <td rowspan = "2">2</td>
    <td rowspan = "2">Como un gerente </td>
    <td rowspan = "2">Quiero estar al tanto de la información de los buses</td>
    <td rowspan = "2">Para poder actuar dependiendo la situación que se presente con respecto a estos</td>
    <td >1</td>
    <td>Inicio de transferencia de informacion de el estado del bus exitoso</td>
    <td>Cuando el gerente requiere ver los datos de un bus correctamente registrado</td>
    <td>Al presionar el boton "ver estado"- "transferencia de datos" se validan los datos del gerente y del bus, 
     luego le envian todos los datos del bus al gerente</td>
    <td>El sistema permite el acceso a las funcionalidades de la aplicación</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Inicio de transferencia de informacion de el estado del bus no exitoso</td>
    <td>Cuando el gerente requiere ver los datos de un bus que no hace parte de su compañia</td>
    <td>Al presionar el boton  "ver estado"- "transferencia de datos" se validan los datos del gerente y del bus, se 
     nota una incosistencia debido a que el gerente no hace parte de la compañia del bus</td>
    <td>El sistema muestra una alerta diciendo "Usted no tiene permisos para visualizar el estado de este bus"</td>
</tr>

<tr>
    <td>3</td>
    <td>Como un usuario nuevo</td>
    <td>Requiero registrarme</td>
    <td>Para darle un uso a la aplicacion movil</td>
    <td>1</td>
    <td>Registro exitoso</td>
    <td>El nuevo usuario llena todos los datos correctamente.</td>
    <td>Da click en el boton "registrarse" y llena sus datos</td>
    <td>Muestra un mensaje diciendo: "Registro exitoso"</td>
</tr>

<tr>
    <td>4</td>
    <td>Como un cliente</td>
    <td>Requiero ver la informacion de la bateria </td>
    <td>Para que el viaje sea mucho más seguro y rápido para mi y para los usuarios.</td>
    <td>1</td>
    <td>Visualizacion exitosa</td>
    <td>Cuando el cliente y el bus estan previamente registrados</td>
    <td>Al presionar el boton " ver estado"- "ver informacion detallada"-"bateria"</td>
    <td>El sistema muestra la informacion de la bateria que esta disponible</td>
</tr>

<tr>
    <td>5</td>
    <td>Como un conductor previamente registrado</td>
    <td>Requiero contactarme por chat de voz con mi gerente</td>
    <td>Para poder trabajar de manera óptima e iniciar con mi labor.</td>
    <td>2</td>
    <td>Contacto con gerente no exitoso</td>
    <td>El usuario envía correctamente el audio de voz, pero el gerente no se encuentra conectado a internet</td>
    <td>Presionar el "chat de voz"- elegir a la persona a enviar el audio de voz, grabar el audio de voz y presionar 
     el botón "enviar"</td>
    <td>El sistema no entrega correctamente el mensaje y le da un aviso a la persona que lo envio diciendo "no se pudo enviar el mensaje debido a que "nombre de la persona a recibir mensaje" no se encuentra conectado a internet"</td>
</tr>
</table>

## Mapa de Historias de Usuario
![](https://raw.githubusercontent.com/SebasRpox/Equipo6_FO_PPI2020/master/map.JPG)
Link: https://miro.com/app/board/o9J_koWZ74w=/