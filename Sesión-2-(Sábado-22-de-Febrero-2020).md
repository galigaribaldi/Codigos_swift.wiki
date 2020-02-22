# Protocolos
Representación abstracta de manera que todos lo puedan utilizar. 

**NOTA:** Firma de una función, es cómo esta definida la función. 

**Clases o estructuras que puedan hacer uso de ellos**. La implementación dependen de cada una de los actores(interfaces) que actúan en el mismo. 

**Extensión** Funcionalidad adicional, van sobre los tipos de dato. Agrega información adicional sin cambiar El código. Es como un decorador en `python` pero mas grande ✌️   
**NOTA:** Función sin implementación se le llama enumerar o definir la función
````swift
protocol Volador{
    func volar() 
}
````
````swift
class Humano: Volador{
    func volar() {
        print("humano Volador")
    }
}
struct Perro{
  
}

func hazloVolar(_ filtro: Volador){
    filtro.volar()
}
let cotorro = Ave()
let cesar = Humano()
let firulais = Perro()
````
Los protocolos solo son admisibles cuando ese se define en la función donde se usa, si no se especifica en su definición, el protocolo no será admitido. 
Para el caso de `Perro`, este falla, ya que en su estructura no esta definido el protocolo
````swift
let firulais = Perro()
````

## Tablas

* **UITableView:** Son componentes que se pueden pegar en cualquier View. Para que pueda trabajar
  * UITbaleViewDataSource: Metodos para desplegar los datos
  * UITableViewDelegate: Metodos para ordenamiento
* **UITableController:** Si ocupa toda la vista 

**Historias de Developpers**
**Charlas Tedd**
**Iterate**
**Hello World**
**App Development Swift**
**La semana Alboral de 4 hrs**
**The power of moments**
**Sprint**
