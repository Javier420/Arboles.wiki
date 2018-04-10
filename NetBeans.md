# Ejercicio Arboles en Java 

### Clase Pruebaarbol.java


package arboles;

public class Pruebaarbol {

     public static void main(String[] args) {
    Nodo raiz = new Nodo(24);
    Nodo nodo2 = new Nodo(32);
    Nodo nodo3 = new Nodo(44);
    Nodo nodo4 =new Nodo(25);
    Nodo nodo5 =new Nodo(40);
    nodo3.setNodoIzquierdo(new Nodo(16));
    nodo3.setNodoDerecho(nodo5);  
    nodo5.setNodoDerecho(new Nodo(41));
    nodo4.setNodoIzquierdo(new Nodo(44));
    nodo4.setNodoDerecho(new Nodo(93));
    nodo2.setNodoIzquierdo(nodo4);
    nodo2.setNodoDerecho(new Nodo(18));
    raiz.setNodoIzquierdo(nodo2);
    raiz.setNodoDerecho(nodo3);
    System.out.println("Recorrido Preorden: ");
    preOrden(raiz);
    System.out.println("\nRecorrido Inorden: ");
    inorden(raiz);
    System.out.println("\nRecorrido PostOrden: ");
    posOrden(raiz);
  } 
 
  private static void preOrden(Nodo raiz) {
    if (raiz != null) {
      System.out.print(" - "+raiz.getDato());
      preOrden(raiz.getNodoIzquierdo());
      preOrden(raiz.getNodoDerecho());
    }
  }
   

  private static void inorden(Nodo raiz) {
    if (raiz != null) {
      inorden(raiz.getNodoIzquierdo());
      System.out.print(" - "+raiz.getDato());
      inorden(raiz.getNodoDerecho());
    }
  }
 

  private static void posOrden(Nodo raiz) {
    if (raiz != null) {
      posOrden(raiz.getNodoIzquierdo());
      posOrden(raiz.getNodoDerecho());
      System.out.print(" - "+ raiz.getDato() );
    }
  }

}


### Clase Nodo.java

package arboles;

public class Nodo {

  private int dato;
  private Nodo izq;
  private Nodo der;

  public Nodo(int dato){
    this.dato = dato;
  }

  public Nodo getNodoIzquierdo(){
    return izq;
  }

  public Nodo getNodoDerecho(){
    return der;
  }

  public void setNodoDerecho(Nodo nodo){
    der = nodo;
  }

  public void setNodoIzquierdo(Nodo nodo){
    izq = nodo;
  }
 
  public int getDato(){
    return dato;
  }
    
}  

![](https://github.com/Javier420/Arboles/blob/master/Captura1java.PNG)
