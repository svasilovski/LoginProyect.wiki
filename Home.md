
# SWIFT - Login project
15.04.2018

## Lista de Vistas
Listo las vistas en el primer nivel, los tipos de elementos que vamos a utilizar en el segundo nivel y los textos que contendrán en el tercer nivel para facilitar el resto del documento.
Protected Page
Label
Protected Page
Button
Change Password
Block User
LogOut
Delete User

Login
Label
Login
Email:
Password:
Or
Textbox
Email
Password
Button
Login
Register


Register Page
Label
Register Page
Email:
Password:
Repeat Password:
Textbox
Email:
Password:
Repeat Password:
Button
Register
I have account. Let me login.
Tener en cuenta que el orden de los elementos es lo menos importante y seria bueno que lo realices con el orden que desees y los nombres que desees a cada elemento así vas a aprender con errores que te pueden salir ya que esta es la mejor manera de aprender. Luego de terminar con lo que se encuentra en este tutorial y tengas estos conceptos agregar algo más al proyecto que se te ocurra investigando en internet como realizar lo que deseas hacer.
Explicación del proyecto
Al iniciar la aplicación ingresa a la vista Protected Page si no se encuentra logueado pasa a la vista Login, en caso de no estar logeado esta inicia la vista Login, si no estamos registrados hacemos clic en el botón Register y esta inicia la vista Register Page en esta agregamos los datos de los textbox y luego hacemos clic en Register el cual valida y si esta todo bien guarda y nos lleva a la vista Login, en caso de querer volver sin ningún registro hacemos clic en I have account. Let me login y retorna a la vista Login. Una vez registrados y logeados desde la vista Protected Page podemos cambiar nuestra password, bloquear nuestro usuario, darnos de baja o desloguearse. Tener en cuenta que no se agrega en este proyecto el habilitar usuario.
Para realizar estas tareas utilizamos un web server que se comparte junto con este instructivo titulado “Web Server con Python y SQLite” el cual se creó para este proyecto.

## Agregar Vistas
	Para agregar una vista activamos el panel derecho y en el filtro inferior escribimos “view controller” y  obtendremos:

Para nuestro ejemplo agregamos el primero de las vistas listadas ().

Si queremos agregar botones solo buscamos Button, si queremos agregar un textbox buscamos text y así por cada elemento a agregar.

### Código
Extender la clase UIViewController
Para extender la clase usamos extensión seguido del nombre de la clase que deseamos extender, en este caso la extensión lo que realiza es agregar un método para realizar los mensajes de alerta de toda la aplicación que se podría haber puesto en otra clase e instanciarla la cual lo habría complicado más ya que preciso que le llegue el controller o repetir el código en cada vista.
El método displayMyAlertMessage recibe por parámetro un mensaje y un booleano que por defecto es true, el cual no es necesario enviarlo siempre, la acción de de este booleano es simplemente decirle al mensaje que agregue un botón sin acción al mensaje que muestra en pantalla, en caso que le enviemos un false ese botón lo debemos agregar nosotros, esto seguramente lo haremos si queremos que cuando presione el botón realice una acción determinada, o por ahí simplemente queremos ponerle otro mensaje al botón.
Este método nos va a retornar un controller del tipo UIAlertController, para poder mostrarlo en pantalla debemos agregar la siguiente línea luego de haberlo instanciado
self.present([mi UIAlertController]], animated: true, completion: nil);
Esta línea lo que realiza es renderizar en la pantalla el mensaje que armamos llamando a nuestro método. Para lo que fue creado es para facilitarnos la mayor parte de los alerta que muestra solo un mensaje por algun error o de información, ya si deseamos una confirmación como ya lo tenemos creado seguí utilizando este método para que en todos lados lo realice de la misma manera.

## CallWsClass
En esta clase heredó de la clase UIViewController, la misma que realizamos la extensión anteriormente, en esta clase lo que realizaremos es una conexión genérica a un web server (WS) en el cual tendremos los métodos:
connection el cual recibe la url del WS, los datos a enviar y el método que se llamara.
dataProcess realiza el parseo genérico de los datos obtenidos, en caso de parsearlo distinto este método lo podremos reescribir en la vista que precisemos. a este método lo instancia connection y a la vez este instancia a resultProcess
resultProcess éste recibe por parámetro el estado, el usuario y el listado que significa ese estado obtenido para que pueda realizar lo que corresponda según lo retornado y si queremos realizar algún proceso más este llama a tratamientoAccionUsuario que es libre para que el usuario (desarrollador) pueda realizar otras acciones luego de haber terminado lo que se definió por defecto.

## connection
En la variable request creamos la conexión, esto no significa que ya realiza la llamada, solo seteamos la url a donde va a llamar, luego con JSONSerialization.data recibe los datos a enviar al WS en forma de array y los convierte en un JSON para agrega al body del request preparado, si este falla por algún motivo muestra un mensaje de error y finaliza el proceso.
Con URLSession.shared.DataTask enviamos el request creado, en este punto se conectó al ws y recibe los datos si obtuvo un resultado, otro valor response, y si fallo el error. Lo primero que realiza es ver si retorno algún error, en caso afirmativo muestra un mensaje y finaliza la ejecución. Siguiente paso válida que haya retornado algo, en caso contrario finaliza el proceso, en caso de retorno un dato lo guarda en la variable data y luego llama al método dataProcess enviando el dato obtenido.

## dataProcess
Este método recibe los datos por parámetro y los parsea. Como el ejemplo dado a continuación es la misma estructura que recibimos en la mayoría de los retornos y no quería repetirlo por cada llamada, si debemos repetir una parte de código varias veces es porque algo hacemos mal y para hacerlo bien se pasa a una funcion o metodo que lo utilizare tantas veces como lo necesite.
Lo primero que realizamos es convertir lo que retorno en un string con formato utf8 y esto lo guardamos en datos que es el primer if que encontramos, si salio todo bien lo convierte en un JSON para poder acceder al primer nivel que se encuentra data y references, luego realiza lo mismo para el segundo nivel de data que se encuentra status y usuario, esos datos los guardamos en variables creadas al iniciar intEstado, txtUsuario, arrReferencia. En cualquier falla en esta obtención de datos obtendremos un mensaje de error y finaliza la ejecución del proceso.

Cuando ya tenemos todos los datos validamos que el valor obtenido en intEstado se encuentre en el rango de valores de arrReferencias, en caso contrario mostramos un mensaje y finaliza la ejecución del proceso. Si paso todo sin problema llama al método resultProcess y le envía estos datos.

## resultProcess
Este método lo vamos a sobreescribir para agregar que acciones realiza luego de obtener los datos.

## loguinUserAction
Crea formularios de tipo modal. Recibe por parámetro el usuario logeado y en caso de que precise la confirmación de la password se envía el segundo parámetro en falso.


Para crear un alerta con formulario utilizamos el UIAlertControler de igual manera que un alert común a diferencia que le agregamos controles de texto para que el usuario pueda ingresar la información necesaria.
Para inicializar el alert utilizamos esta línea de código:
    func resultProcess(intEstado: Int, txtUsuario: String?, arrReferencia: [String]){}
Le agregamos la acción de cancelar:
   alert.addAction(UIAlertAction(title: "Cancel", style: .cancel, handler: nil));
Luego para agregar los textbox utilizamos:
        alert.addTextField(configurationHandler: {UITextField in
Con la siguiente línea es lo que vamos a ver dentro del campo de texto para no agregar un label
            UITextField.placeholder = "Input your password ...";
La siguiente line hace que nuestro textbox oculte lo que escribimos, en este caso lo utilizamos para cuando agregamos la password
            UITextField.isSecureTextEntry = true;
 
Luego agregamos como el cancelar el botón “OK” al cual le agregamos una acción en el handler:
alert.addAction(UIAlertAction(title: "OK", style: .default, handler: { action in
Aquí obtenemos los datos de los textbox agregados, para obtener el elemento 0, osea el primer elemento utilizamos alert.textFields?.first?.text, para el elemento de indice 1 alert.textFields?[1].text y así sucesivamente, luego de obtener los datos llamamos al método tratamientoaccionUsuario enviando todos los datos obtenidos del usuario.
tratanientoAccionUsuario
Este método se sobreescribe en cada formulario para que realice lo que precise en ese momento dependiendo de quien lo llamó.

Todos los métodos explicados más arriba serán utilizados en las vistas que vamos a crear más adelante.
Protected page
En la vista está relacionada con la lógica ubicada en el archivo ViewControlle.swif en primer lugar cambiamos la herencia que se agregó al crearse que es la UIViewController por la creada anteriormente CallWsClass la cual estamos heredando ya la vista. Una vez realizado esto pasaremos a explicar que realiza, entre los primeros método que ejecuta esta el viewDidAppear el cual deberá crear así:
 
Lo que está realizando en la primer línea es obtener el dato isUserLoggedIn el cual obtiene un valor booleano. Para obtener este dato utilizamos UserDefaults.standard en el cual poseemos varios tipos de datos a obtener en este caso obtenemos un valor booleano. Lugo si el valor es falso lo que realizo es redirigir a la vista LoginView, para redirigirlo utilizamos prformSegue, su explicacion completa la podemos ver en https://developer.apple.com/documentation/uikit/uiviewcontroller/1621413-performsegue, en este caso lo que le decimos es traducido a un lenguaje entendible agarra esta vista, entregale este paquete (send) y luego mostrala.
En caso de que este logueado el usuario sigue cargando la página actual. la cual agregaremos los elementos listados al inicio quedándonos de la siguiente manera, regresar a los puntos anteriores las veces necesarias hasta que recuerde y lo realice intuitivamente.
Para agregar los eventos a los botones lo que realizamos es presionar ctrl y hacemos clic sin soltarlo y arrastramos el hasta la posición del codigo donde lo queremos agregar. Para eso hacemos clic sobre el botón  y veremos la vista a un lado de la pantalla y el código al otro, asegurarse de que el código es el que corresponde, una vez que lo posicionamos veremos el cartel siguiente al cual le damos un nombre le damos connect y ya esta agregado.

En el caso de perder una referencia realizar el paso contrario, buscamos el método y arrastramos hacia el botón desde el link que se rompió. 

## El código de cada botón es el siguiente:

Lo que realiza cada botón es setear a la variable login el valor de loginUser, luego seteamos al igual que realizamos con el login del usuario el registerUser para saber qué acción queremos realizar el cual listamos a continuación:
du: Borrar usuario
cp: Cambiar passwd
bk: bloquear usuario
Como se dijo más arriba esta es la lógica que utilizó, lo que guardamos en la variable puede ser lo que se le ocurra. Para setear utilizamos UserDefault.Standard.set en el cual el primer parámetro es el valor a recordar y el segundo es el nombre de la variable con el cual lo voy a recuperar. Cuando tenemos esto llamamos a loginUserAction y le envio el dato de login obtenido, esto se explicó en la clase CallWsClass.
Ahora realizamos la sobreescritura del método tratamientoAccionUsuario de la siguiente manera:

Como podemos observar estamos utilizando un switch en el cual dependiendo de lo seteado en la variable registerUser que seteamos en cada botón anteriormente realiza una acción, en este caso setea los parámetros que se debe enviar al ws y la url a donde llamar, estas url podrían estar ubicadas en una db propia del sistema y de alguna forma similar agregar que parametros enviar, y si no se fue por el default realiza la llamada a la base de datos, si se fue por el default muestra un mensaje que indica que el proceso ha fallado y termina.

Si realiza la consulta a base de datos tenemos que tener preparado el método resultProcess en este caso lo arme de la siguiente manera:

En la imagen anterior vemos la primera parte en la cual si el resultado obtenido es OK mostrará un mensaje acorde a la acción que realizó, esto tambien lo podriamos tener prearmado en una db, en caso contrario mostrará un mensaje del array recibido, en la segunda parte muestra el mensaje ya sea que salio todo bien o el error que obtuvo.


## Login
En el View controller del login al igual que en la vista anterior heredamos de CallWsClass la cual posee todo lo que necesitamos para utilizar la UI, además de la conexión al WS y la extensión de la UI con el sistema de mensajes.
Ni bien comenzamos la clase obtenemos los controles de usuario y passwd, al igual que se explicó en el proceso de agregar los botones en este caso es lo mismo para los controles de texto, nos posicionamos sobre el primer textbox hacemos ctrl + clic sin soltarlo y lo arrastramos al código le damos un nombre y aceptamos, al igual si perdemos la referencia podemos hacerlo a la inversa parandonos sobre el código al igual que se explicó en el botón anteriormente. Nos quedará el código similar a esto:

Una vez obtenido estos datos agregaremos la acción del botón el cual el código es el siguiente:

Como vemos estamos utilizando los datos de los controles obtenidos al inicio de la clase con los nombres de las variables y los guardamos en userEmail y userPassword los datos correspondientes, seguido validamos que estos no se encuentren vacíos en caso de estarlos finaliza el proceso. En caso de que tener datos al igual que los botones del control anterior prepara el array de datos y setea la url donde enviarlo y realiza la conexión y valida el usuario.
En caso que todo termine bien se ejecuta el método resultProcess que lo llama la conexión, recordemos que es una sobreescritura del proceso. En caso de retornar un “OK” ó “Password correcta”, un bug al crear el ws que no viene al caso, seteamos los valores de isUserLoggedIn en true y guardamos el usuario en logginUser que es lo que utilizamos cuando queremos darnos de baja cambiar nuestra password o darnos de baja y nos envía al view ProtectedPage. En caso de que haya retornado algún otro valor mostrará un mensaje con el error que retorno el WS, como vemos es similar al código del view anterior. El código completo de este método es el siguiente:

En este ejemplo el campo de password puede quedar en modo texto pero para activar el modo privado vamos a las propiedades y activamos el check Secure.

## Register Page
Al igual que el anterior heredamos de CallWsClass y obtenemos los controles del mismo modo que vimos en el view anterior.

Como veremos el control del botón de registro es similar al de login, la única diferencia es que verifica que la password y la confirmación sean iguales antes de enviarlo, y a que método del ws lo envía, el resto es similar.

Luego debemos realizar el manejo del retorno del ws, en este caso muestra el mensaje que el usuario se logeo correctamente cambia el botón que agrega y retorna a la vista del login, en caso contrario solo muestra el mensaje de error.
Como parte importante del alerta podemos ver que cuando arma el mensaje envía la variable isUserRegister negado en displayMayAlertMessage, en este caso si es true envía un false y no agrega al mensaje que arma el botón y si es false lo agrega el cual no realizará ninguna acción, pero en la pantalla solo veremos un botón que dirá OK y no notaremos que no se trata del mismo.

## Interacción entre vistas
Para finalizar realizaremos lo más sencillo, agregaremos la interacción del botón Register en la vista de Login y del mensaje “(...)Let me login.” de la vista de registro. Para el registro nos posicionamos sobre el botón hacemos clic y arrastramos la flecha hacia la vista de Registro, luego realizamos lo mismo pero desde el botón de Let me login hacia la vista de login.

Como podemos notar al crear una vista y acomodar bien la lógica el resto de las vistas continúan la misma lógica. Al terminar esta parte seguramente hay muchas cosas que se pueden realizar distinto, por ejemplo la página de login que sea la inicial y esta se comunique con la de registro o la inicial de la aplicación. En este caso precisamos estar conectados al 100% con el ws sino la aplicación no funciona y esto es algo que no debería suceder, una posible mejora es que al loguearse que guarde los datos de login en una db dentro del móvil y que se actualice esta cuando se conecte al servicio, que se pueda bajar lo que precise luego para trabajar sin conexión, esto hay que tener en cuenta para aplicaciones funcionales que aunque no aplica a lo básico de este tutorial hay que tenerlo presente.

## Nota Importante
Tener en cuenta que si se toma este tutorial luego de un determinado tiempo puede est## desactualizadoado, va a servir como guía básica pero puede ser que varias cosas de las que se utilizan se encuentren deprecadas, si llega a ser el caso será decisión de quien lo lea tener la iniciativa de arriesgarse a buscar que modificar para que la aplicación funcione como es esperado.
