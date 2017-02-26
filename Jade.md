# Plantillas Jade
LibreScan implementa la interfaz web mediante plantillas Jade en vez de HTML; se tomo esta decisión debido a que Jade es menos verboso.    

### Ejemplos:
#### 1)
Jade:    
    
```
.clase1
	.clase2
		p Hola Mundo
	.clase2#hola
		p Hello World
```
HTML:

```
<div class="clase1">
    <div class="clase2">
        <p>Hola Mundo</p>
    </div>
    <div id="hola" class="clase2">
        <p>Hello World</p>
    </div>
</div>
```

#### 2)
Jade:

```
div: p: span Hello
```

HTML:

```
<div>
    <p>
        <span>Hello</span>
    </p>
</div>
```

#### 3)
Jade:

```
input(type="text", name="login")
```

HTML:    

```
<input type="text" name="login"/>
```

Para más información visitar  [learnjade.com](http://learnjade.com/)