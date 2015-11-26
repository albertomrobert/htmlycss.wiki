Position: static/absolute/relative
Float:right/left/middle/none

* Static: valor por defecto
* Absolute: por defecto empieza en 0,0 (arriba, izquierda)
* Relative: se pone en el contenedor donde queremos que se sitúe el origen (0,0).
* Float: se desplaza hasta la zona más a la izquierda o más a la derecha de la posición en la que originalmente se encontraba. Con clear:right/left/both se elimina el efecto del Float en la etiqueta donde lo pongamos.
float
* Fixed: mantiene la posición fija aunque naveguemos por la web (útil para dejar un menú fijo aunque scrollees). Hay que determinar la posición con top/right/bottom/left: 'X' px