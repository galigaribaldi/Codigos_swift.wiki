# Sesión 2
## Optionals

**Optionals:** Es una variables que etsa facilitada para recibir valores nulos. 
~~~
int *p = NULL; (void)*
~~~
A esto se le llama desenvolvimiento forzado(*Forcing Wrapping*), solo se usa cuando se esta completamente seguro de lo que tiene adentro. 

**Optional Binding:** Preguntar antes de usar la variable.  
~~~
if let nombreBackup = nombre{
    print("El nombre es: ", nombreBackup)
}else{
    print("No hay nombre")
}
~~~

_Se crea si y solo si se crea una variable donde hay algo en esa nombre_ `nombreBackup` es una variable temporal por lo que solo funciona en el if.  
**Nil Coalescente:**  Si hay una variable dámela, de lo contrario dale una por default, para esto se usa el operador ternario.  
~~~
`let nombreRespaldo = nombre ?? "don nadie"`
~~~
**Guard Binding:** también llamado *Anti If*  Guiardame la variable temo si hay valor en Cadena y avísale al usuario para Noa fectar el modela de la función, si hay valor puedo usarlo despues. Esto es para usarlo después. 
~~~
func saluda(cadena: String?){
    guard let temp = cadena else{
        print("No hay valor")
        return
    }
    print("Si hay un valor ", temp)
}
~~~
## Funciones

Swift permite que entren funciones dentro de funciones para esto existe el concepto de **Firma*, el cual es como se esta mandando a llamar la función.
~~~
func suma(){
    print("Sumando")
}

let res = suma()
~~~
Las funciones todas o no  tengan un `return` regresan tuplas ya que estás no tienen métodos ni propiedades
~~~
func multiplica(x: Int, y: Int){
    print("Multiplicacion: ", x * y)
}
multiplica(x: 3, y: 8)
~~~
La firma es `(Int, Int)` y de esta forma se puede ponerle parámetros a la función. 
~~~
func divide(_ x: Int,entre y: Int){
    print("Division: ", x / y)
}
divide(8, entre: 2)

func resta(_ x: Int, menos y: Int)-> Int{ //Esconder el parametro de la funcion
    return x - y
}
~~~
Esconder el parametro de la función con el `_ x`

**Overloading** Sobre carga de métodos o reescritura. 

Esto es de forma Correcta
~~~
func say(_ palabra: String){
    print(palabra)
}

func say(_ palabra: Int){
    print(palabra)
}
say(3)
say("hola")
~~~
Esto no es de forma Correcta

~~~
func niega()-> String{
    return "No"
}

func niega()-> Int{
    return 0
}
let valorNegado = niega()
~~~
**El compilador lo entiende como una reescritura, el asutno no es lo que regresas, si no lo que metes por lo tanto existe una ambiguedad para el compìlador**. 

La ambiguedad es la forma en la que la invocas, no la forma de escritura. 

**Funciones con muchos parametros**
~~~
func creaTarjeta(nombre: String, saldo: Double = 0.0){
    print("Creando tarjeta para: \(nombre) con saldo de: \(saldo)")
}
creaTarjeta(nombre: "German")

//FUNCIONES CON MUCHOS PARAMETROS
func imprimeCadenas(_ cadenas: String ...){
    for cadena in cadenas{
        print(cadena)
    }
}
imprimeCadenas("hola", "Que", "Tal")
~~~
**Funciones con parámetros por default**
~~~
// Funciones con parametros

func ejecuta(a: Int, b:Int, funcion: (Int, Int)->Int)-> Int{
        let resultado = funcion(a,b)
        return resultado
    }
let resultadoFinal = ejecuta(a: 8, b: 10, funcion: resta)
~~~
## Closures
Un closure viene siendo una función anonima de toda la vida, sin nombre, en la cual implementamos una funcionalidad determinada, quedando al final un bloque de código que podemos pasar a otras funciones o retornalo dentro de estas.

~~~
let miClosure = {(number: Int) -> Int in
    let resultado = number * number
    return resultado
}
~~~
Se define una lista de números y se usara la función map para meterte en cada función e ir multiplicando cada una de ellas
~~~
var listaNumeros = [2,3,4,5,6,7]
let numerosMapeados = listaNumeros.map(miClosure) 
print(numerosMapeados) 
~~~
Otra forma de ponerlo es de esta forma
~~~
numerosMapeados = listaNumeros.map({(number: Int)-> Int in
    let resultado = number * number
    return resultado
})
~~~
*in* identifica que lo siguiente que viene es un Cluser
~~~
numerosMapeados = listaNumeros.map({number in number * number})
numerosMapeados = listaNumeros.map{number in number * number}
numerosMapeados = listaNumeros.map{$0 * $0}
~~~
Las `$0` son parametros que recibe directamente de la función. 
Los Clusers se ejecutan siempre en el **Stack**
## Project
View Controler 
* Catalogo = Table view controler
* Collection View Controller = Boletos
* Galeria = Page View Controller
