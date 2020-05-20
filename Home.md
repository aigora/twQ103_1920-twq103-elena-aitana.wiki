Nuestro proyecto consiste en una página web de venta y compra de productos químicos en la que hay dos rutas, por un lado están los clientes y por otro los operadores, que son los encargan de gestionar dicha web, llamada "EtsidiChemistLab". 
Para comenzar, hemos creado una serie de estructuras las cuales tienen cada una la función de englobar diferentes cosas : 
* El Registro y dentro de él la estructura TFecha para que el usuario inserte la fecha de nacimiento.
* El Producto, dentro de la cual se almacenan los mismos, con su nombre, cantidad, y precio.
Además, hemos considerado necesaria la realización de tres funciones, para el registro de los clientes, los operadores, y en el caso de los primeros, los productos, para que puedan acceder a su compra.
![](file:///C:/Users/Gordito!/Desktop/cartas/ALEM%C3%81N%203.jpg)

**FUNCIÓN PRINCIPAL**
El cuerpo de la función principal (int main) va a contener una serie de variables importantes: 
1. El tipo de usuario que se sea
2. La opción ( en cuanto accedemos a la web nos pregunta qué queremos hacer).
3. Una serie de ficheros, en los que hemos almacenado cada producto en uno diferente con sus correspondientes características (fórmula, concentración, volumen, etc).
4. Un vector de estructuras denonimado pedido con una dimensión de 5 que define la cantidad en stock de cada producto.

Nada más compilar el programa, cuando accedemos a la web, se pregunta qué se desea realizar, y desde qué tipo de usuario se realiza esta operación (si es cliente u operador) requiriendo así una clave de acceso. Una vez que esta haya sido introducida correctamente se procede a seguir en los siguientes pasos de la página web.

A partir de aquí, en nuestro programa hacemos un switch case con las tres opciones mencionadas anteriormente, es decir, registro, acceso, o salida.
Dentro de cada caso, invocamos a la función correspondiente (las explicadas en la parte superior de esta wiki).
Si el usuario elige la opción de registro, el main llama a la función regristroCliente o registroOperador (según se haya seleccionado previamente).
En la primera solicita por teclado los datos personales del cliente, los cuales se van almacenando en un fichero, y cada vez que se cierre y se abra el programa, y un nuevo usuario introduzca sus datos, se guardarán consecutivamente en dicho fichero, denominado "datosdelcliente.txt".
De la misma manera, si el registro lo realiza un operador realizará un esquema parecido al anterior.
Hemos considerado importante en nuestra pequeña empresa introducir el registro del operador, pues consideramos que su identificación y por ende su seguridad es importante para nosotros. Cada trabajador, deberá registrarse cada vez que acceda a la web para tener un control de asistencia y de movimientos por la misma.
Dentro del registro del operador, ya que este tiene controlar la cantidad de productos, hemos introducido una opcion en la que te permite consultar los productos de esta tienda on-line.
Estos productos están almacenados cada uno en un fichero, por lo que el operador sabrá qué hay y cuanta cantidad del mismo, para así poder reponer, cambiar, y actualizar los productos de cara al consumidor que visite la web.
La cantidad del stock está señalizada en la función compraProducto, en la cual si se introduce un pedido determinado, nos indicará de ese pedido (cada uno con sus determinados productos), la cantidad que queda en el stock, y por lo tanto, como dicho anteriormente, facilita el saber si hay que reponer o cambiar algún producto.
En esta función se introduce una cadena la cual si coincide con el vector de estructuras pedido, comunica si queda stock o si no hay suficiente.
Cada compuesto tiene un código, si se introduce correctamente nos da información, si no, se repite la cadena has que estas coincidan.
Los códigos asignados a cada producto son los siguientes:
AB- Ácido clorhídrico
BC- Hidróxido de sodio
CD- Ácido sulfúrico
DE- Ácido nítrico 
EF- Ácido fosfórico

