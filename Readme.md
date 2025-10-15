# Tarea: Clonado - Anxo Vázquez

## Método 2 (Clonar)

### Paso 1

Clonar el repositorio:

```
git clone https://github.com/danielcastelao/pruebasReadme
```

### Paso 2

Eliminar el remoto original (para que se desvincule del repositorio):

```
git remote remove origin
```

Con `git remote -v` compruebo que no aparece ninguna entrada:

![Imagen](./images/terminal1.png)

### Paso 3

Crear un repositorio en github:

![Imagen-github](./images/github1.png)

### Paso 4

Conecto el repositorio local (el clonado) con el remoto (el que acabo de crear en github):

```
git remote add origin https://github.com/anxovaz/anxovaz_repometodo2.git
```

### Paso 5

Push, se puede hacer tanto con un IDE (que tenga integración con github) como Pycharm o por terminal con un token.

```
git push -u origin main
```

![Imagen-push](./images/push.png)

### Paso 6

Después se subirá el último commit, es decir el de `titulo "hola multiverso"`, para subir los cambios en el Readme y la carpeta con capturas añadiré todos los archivos y haré un commit:

```
git status
git add .
git commit -m "Update Readme.md cambios"
git push
```

