Aplicar css
```html
   primer metodo: Inline
       <p style="color:red">Hola</p>

   segundo metodo: Head
       <head>
        <style>
         p { color:red; }
        </style>

   tercer metodo: Archivo CSS
       <head>
        <link rel="stylesheet" href="style.css" />
```

Selectores, propiedades y valores 
```html
    Cambiar colores (dentro de head):

      Body { background-color:grey; }
```

Colores
```html
    Abren y cierran <h1> </h1>
    Simples <br>
    De atributo <img src="xxxxx.jpg" alt="" />
```

Posiciones de elementos
```html
    Static: Valor por defecto.
    Absolute: Valores absolutos, que colocamos en coordenadas que de inicio seria 0, 0
    (arriba-izquierda) X-Y desde donde empieza la pantalla.
    Relative: Donde colocamos el objeto, sería la guia en donde el absolute partiría.
    Si no hay relative, los absolute parten de 0 en body.
```