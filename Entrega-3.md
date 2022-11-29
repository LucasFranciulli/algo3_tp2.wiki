## Entrega 3
---
Estado: Aprobada

### Asistencia ✅  ❌
- Andres Subero ✅
- Lucas Franciulli ✅
- Taibo Nazareno ✅
- Nicolas Ariel Garcia ✅
- Lautaro Ezequiel Barrionuevo ✅

### Casos de usos

**Caso de uso 26**\
Verificar que para construir unidades se cuente con la capacidad de suministro correspondiente.

**Caso de uso 27**\
Verificar comportamiento y condiciones de evolución del Devorador

**Caso de uso 28**\
Verificar que unidades enemigas no pueden atacar al zealot estando invisible y sí puedan hacerlo cuando un zealot en su rango lo cubre.

**Caso de uso 29**\
Verificar que alcanzado el limite máximo de 200 de suministros no se siga sumando su capacidad.

**Caso de uso 30**\
Verificar que alcanzado el limite máximo de 200 de suministros no se puedan construir más unidades.

**Caso de uso 31**\
Verificar que al destruir pilones, amos supremos o criaderos  disminuye la capacidad de suministros del jugador.

**Caso de uso 32**\
Verificar el fin del juego.

### Observaciones
Cambiar bools por Exceptions\
Cambiar devolucion de Nulls en Criaderos.engendrarZangano() por una Excepción.\
Cuando el zealot esta invisible y tiene a su enemigo en el rango de ataque. Éste puede atacarlo.\
Mover los arraylist a cada jugador, cada jugador sabe que edificios tiene
