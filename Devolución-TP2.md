Nota final grupal: 5

Se evaluará diferentes aspectos del Trabajo Práctico N°2 de la materia Algoritmos y Programación III.

Rango de notas posibles
> M - R - B - MB

Corrector: Villores Alejo.

## Modelo 

R

[Leve] Números mágicos en varias clases\
[Leve] Calculo de distancia no es correcto -> `x - axisX;`, puede dar negativa.\
[Leve] Cuidado con el español, dañarVida(), puede causar problemas la ñ\
[Medio] No es responsabilidad del modelo como debe ser la salida cuando se elimina una unidad, la vista es la encargada de presentar estos mensajes segun lo que el modelo le notifique.
```java
    public String vidaRestante() {
        if (vida <= 0) {
            return "Unidad eliminada";
        }
        return String.valueOf("Vida: " + this.vida);
    }
```
[Leve] MVC, las fotos deberia manejarla la vista, ya que es la presentadora. No es parte del modelo que el objeto sepa donde esta su imagen.
```java
    public String getSpray(){
        return "/imagenes/amosupremo.png";
    }
```

[Leve] Si el objeto se comporta diferente segun su estado, este estado debería separarse en objetos.
```java
    public Mena(Posicion posicion)
    {
        this.posicion = posicion;
        this.minerales = 2000; --> numero magico
        this.estaOcupado = false; --> estado booleano.
    }
```
[Leve] Implementaciones comentadas, es codigo muerto que ensucia.\
[Leve] Inconsistencias, hay metodos que manejan con true/false (flags) y otros que manejan con excepciones. Al utilizar objeto deberia ser expeciones.
[Medio] Falso polimorfismo. Si bien separaron los estados lo cual es correcto, la clase sigue preguntando por el estado. El edificio deberia entonces dañar a través de su estado, por lo tanto, los estados deberian tener el dañar.
```java
    public boolean atacar(Edificio edificio) {
        if (estado.estaConstruido()) {
            if (estaDentroDelRango(edificio.posicion())) {
                edificio.dañar(unidadesDeDañoAereo);
                return true;
            }
        }
        return false;
    }
```
## Test

MB

## Video

R -

**[Grave]** No se muestran los diferentes casos de usos del juego.
Demostración del juego como si fuera un usuario. **Se debe jugar en varias oportunidades y tienen que poder verse TODAS las funcionalidades del enunciado**, incluyendo el jugador final ganador.

## Informe 

MB

## UI

B --

[Medio] No se cambian las imagenes cuando el edificio esta en construcción
[Leve] No se muestran los costos que tienen los edificios
[Leve] La posición seleccionada siempre cambia solo cuando clickeo los elementos, no los casilleros.
[]

