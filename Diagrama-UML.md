# Diagrama UML de clases (actualizado para HU-01)

## Cambios respecto al diagrama original
- Nuevo enum `EstadoTarjeta` (ACTIVA, BLOQUEADA, CANCELADA).
- El atributo `estado` de `Tarjeta` pasó de `boolean` a `EstadoTarjeta`.
- `DAOTarjeta` valida y persiste el estado (columna `estado` VARCHAR + CHECK).

## Diagrama
  ![UML HU-01](https://raw.githubusercontent.com/djose2077/parcial-corte2/main/Digrama_UML.png)