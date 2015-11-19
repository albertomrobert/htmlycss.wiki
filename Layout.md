Distribución básica:
<br>
![layout](http://www.howtoplaza.com/wp-content/uploads/2010/06/conventional-html-layout.png)
```html
<body>
	<!-- contenedor principal:start -->
	<div id="wrapper">
		<!-- cabecera:start -->
		<div id="header">
		cabecera
		</div>
		<!-- cabecera:end -->
		<!-- navigation:start -->
		<div id="navigation">
			navegación
		</div>
		<!-- navigation:end -->
		<!-- menu:start -->
		<div id="menu">
			menú
		</div>
		<!-- menu:end -->
		<!-- content:start -->
		<div id="content">
			contenido
		</div>
		<!-- content:end -->
		<!-- footer:start -->
		<div id="footer">
			pie de página
		</div>
		<!-- footer:end -->
	</div>
	<!-- contenedor principal:end -->
</body>
```

```css
<style>
		body{
			background-color:#f3f2f3;
			color: #000000;
			font-family: "Trebuchet MS", Arial, "Times New Roman";
			font-size: 1em;
		}
		
		#wrapper{
			background-color: white;
			margin: 60px auto;
			width: 900px;
			height: 1024px;
		}
		
		#header{
			background-color: #838283;
			height: 100px;
			width: 900px;
			text-align: center;
		}
		
		#navigation{
			background-color: #a2a2a2;
			width: 900px;
			height: 20px;
			text-align: center;
		}
		
		#menu{
			background-color: #555555;
			width: 200px;
			height: 624px;
			text-align: center;
			float:left;
		}		
		
		#content{
			background-color: #cccccc;
			width: 900px;
			height: 624px;
			text-align: center;
		}		
		
		#footer{
			background-color: #a2a2a2;
			width: 900px;
			height: 100px;
			text-align: center;
		}
	</style>
```