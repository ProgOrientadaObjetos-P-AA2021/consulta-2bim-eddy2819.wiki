# Eddy Camilo Guarnizo Paccha

***
## Interfaces en Java 

Una interfaz en Java es una colección de métodos abstractos y propiedades constantes,  tienen una semejanza con las clases abstractas, en el sentido que no tiene sentido definir objetos instancia de una interfaz. Interfaces no son clases, sólo especifican requerimientos para la clase que las implementa o, desde su uso, los servicios para la función que manipula un objeto que se dice cumplir con la interfaz.

Podemos considerar una interface como una clase que sólo puede contener:
* Métodos abstractos
* Atributos constantes

a partir de las actualizaciones nuevas que java fue implementando se fueron ampliando nuevas funcionalidades a las interfaces como es el caso de Java 8 que trajo:
* Métodos por defecto
* Métodos estáticos
* Tipos anidados

en la nueva Java 9 se añadió otra funcionalidad que puede contener los:
* Métodos privados

 **similitudes y diferencias con una clase**

Lo común que una interfaz puede tener con una clase es:
* Puede contener métodos.
* Se escribe en un archivo con extensión .java que debe llamarse exactamente igual que la interface.
* Al compilar el programa, el byte-code de la Interface se guarda en un archivo .class

pero lo diferente de las interfaces con respecto a las clases es que:
* No se pueden instanciar. No podemos crear objetos a partir de una Interface.
* No contiene constructores.
* Si contiene atributos todos deben ser public static final
* Una interface puede heredar de varias interfaces. Con las interfaces se permite la herencia múltiple.

**¿Cómo se usan las interfaces?**
    Debemos crear una clase que implementa la interfaz. Implementarla  implementar cada uno de los métodos de la interfaz. Podemos definir métodos que usen como parámetro objetos que implementen la interfaz. Basta unir el nombre de la interfaz como el tipo del parámetro. Luego, las instancias de una clase que implemente la Interfaz, pueden tomar el lugar del argumento donde se espere alguien que implemente la interfaz.

La declaración de una interfaz es similar a una clase, aunque emplea la palabra reservada interface en lugar de class y no incluye ni la declaración de variables de instancia ni la implementación del cuerpo de los métodos (sólo las cabeceras). La sintaxis de declaración de una interfaz es la siguiente:

**public interface IdentificadorInterfaz {**
    **// Cuerpo de la interfaz ...**
**} **

## Ejemplo:
**interfaz 1**

public interface Interface1
{
    int interfaceSuper(int y);

    int interfaceSuper1(int x);
}

**clase Abstract**

public abstract class Clase_Asbtracta implements Interface1
{
    protected int x;

    abstract public int sampleMethodZ(int z); //propia

    @Override
    abstract public int interfaceSuper(int y); //Implementado

    @Override
    abstract public int interfaceSuper1(int x); //Implementado
}

I**nterfaz 2**

public Interface2 Clase extends Interface1
{
    int sampleMethodJ(int J);//propia

    int interfaceSuperY(int y);//implementado

    int interfaceSuperX(int x);//implementado
}

**Interfaz 3**

public interface Interface3//propia
{
    int otherMethod(int y);
}


**Clase concreta**

public class Clase_Concreta

    extends Clase_Asbtracta

    implements Interface2, Interface3
{

    private int x;

    
    public Clase_Concreta()
    {
        x = 0;
    }

    @Override
    public int sampleMethodZ(int z){ //Extendido

        System.out.println("implementación");

        return 0;
    }

    @Override
    public int interfaceSuper(int y){ //Implementado

        System.out.println("implementación");

        return 0;
    }

    @Override
    public int interfaceSuper1(int x){//Implementado

        System.out.println("implementación");

        return 0;
    }

    @Override
    public int sampleMethodJ(int J){ //Interface
        System.out.println("implementación");
        return 0;
    }

    @Override
    public int interfaceSuperY(int y){ //Implementado
        System.out.println("implementación");
        return 0;
    }

    @Override
    public int interfaceSuperX(int x){ //Implementado
        System.out.println("implementación");
        return 0;
    }

    @Override
    public int otherMethod(int y){ //Interface
        System.out.println("implementación");
        return 0;
    }
}
