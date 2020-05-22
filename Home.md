Nuestro proyecto consiste en una página web de compra y venta de productos químicos en la que hay dos rutas, por un lado están los clientes y por otro los operadores, que son los que se encargan de gestionar dicha web, llamada "EtsidiChemistLab". 
Para comenzar, hemos creado una serie de estructuras las cuales tienen cada una la función de englobar diferentes cosas: 
* El Registro y dentro de él la estructura TFecha para que el usuario inserte la fecha de nacimiento de manera correcta.
* El TProducto, dentro de la cual se almacenan los mismos, con su nombre, cantidad, y precio.
Además, hemos considerado necesaria la realización de tres funciones, para el registro de los clientes, los operadores, y en el caso de los primeros, los productos, para que puedan acceder a su compra.

**FUNCIONES**

`int registroCliente(struct Registro cliente, int dimension)`

`int registroOperador(struct Registro operador, int dimension)`

`int compraProducto (struct TProducto pedido[], int dimension)`


**FUNCIÓN PRINCIPAL**
El cuerpo de la función principal (int main) va a contener una serie de variables importantes: 
1. El tipo de usuario que corresponda
2. La opción (en cuanto accedemos a la web nos pregunta qué queremos hacer).
3. Una serie de ficheros, en los que hemos almacenado cada producto en uno diferente con sus correspondientes características (fórmula, concentración, volumen, precio, etc).
4. Un vector de estructuras denonimado pedido con una dimensión de 5 correspondiente a cada producto de la tienda, declarado así: 

`struct TProducto pedido[5] = {{"AB", 10, 30}, {"BC", 20, 53}, {"CD", 30, 27}, {"DE", 40, 33}, {"EF", 50, 86}}`

Nada más acceder a la web, se pregunta qué se desea realizar. No da la posibilidad de elegir entre registrarse, consultar el stock y comprar.


 Si elegimos la primera opción, en el caso de identificarse como operador, se le pedirá una clave de acceso asignada previamente por la empresa. Una vez que esta haya sido introducida correctamente se procede a seguir con los siguientes pasos de la página web. Si elegimos consultar el stock, se nos mostrará el listado de productos disponibles en nuestra tienda y se nos dará la posibilidad de comprarlo, para ello se requerirá resgistro si no se ha hecho previamente. Por último, la opción de compra permite acceder a su venta y nuevamente requerirá previo registro.

A partir de aquí, en nuestro programa hacemos un switch case con las tres opciones mencionadas anteriormente, es decir, registro, acceso, salida o compra en el caso de acceder como cliente.
Dentro de cada caso, invocamos a la función correspondiente (las explicadas en la parte superior de esta wiki).
Si el usuario elige la opción de registro, el main llama a la función regristroCliente o registroOperador (según se haya seleccionado previamente).

//REVISAR ESTE TEXTO, NO HEMOS CONSEGUIDO QUE SE AÑADAN NUEVOS CLIENTES//
*En `int registroCliente`, solicita por pantalla los datos personales del cliente, los cuales se van almacenando en un fichero, y cada vez que se cierre y se abra el programa, y un nuevo usuario introduzca sus datos, se guardarán consecutivamente en dicho fichero, denominado "datosdelcliente.txt".*

De la misma manera, si el registro lo realiza un operador realizará un esquema parecido al anterior.
Hemos considerado importante en nuestra pequeña empresa introducir el registro del operador, pues consideramos que su identificación y por ende su seguridad es importante para nosotros. Cada trabajador, deberá registrarse cada vez que acceda a la web para tener un control de asistencia y de movimientos por la misma.
Dentro del registro del operador, ya que este tiene que controlar la cantidad de productos, hemos introducido una opción en la que te permite consultar los productos de esta tienda on-line.

La cantidad del stock está inicializada en el vector de estructuras pedido.
En la función `compraProducto`se introduce una cadena correspondiente al código de un producto buscado, la cual si coincide con el vector de estructuras anterior, comunica si queda stock o si no hay suficiente. En el caso de no haber stock suficiente, a parte de comunicarlo, vuelve a solicitar elegir un producto.

Cada compuesto tiene un código, si se introduce correctamente nos da información, si no, se repite la cadena hasta que estas coincidan.

Los códigos asignados por la empresa a cada producto son los siguientes:

AB- Ácido Clorhídrico

BC- Hidróxido de Sodio

CD- Ácido Sulfúrico

DE- Ácido Nítrico 

EF- Ácido Fosfórico

//PRUEBA DE FOTOS

![](https://github.com/aigora/twQ103_1920-twq103-elena-aitana/blob/master/Sin%20t%C3%ADtulo.png)