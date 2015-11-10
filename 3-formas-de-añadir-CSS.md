```html
     <!--1.COLOCANDO CSS EN BODY (No utilizar)-->
<!doctype html>
<html>

<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000"><!--Usar = para definir valores de estilo en body-->
Hola Mundo
</body>
</html>

     <!--2.INTEGRANDO CSS EN HEAD-->
<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>body {color: red;}</style><!--Usar : para definir valores de estilo en head-->
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>

     <!--3.USANDO UNA HOJA DE ESTILO EXTERNA (recomendado)-->
<!doctype html>
<html>

<head>
<title>Page Title</title>
<link rel="stylesheet" href="micss.css"><!--usamos href= para linkear a la hoja de estilo-->
</head>
<body>
Hola Mundo
</body>
</html>
```