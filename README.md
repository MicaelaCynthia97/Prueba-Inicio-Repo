# Prueba-Inicio-Repo
Así armamos un repositorio
# Aquí comienza el README
Hemos comenzado con el repositorio, comandos utilizados: <br>
* Vimos cómo he creado el repositorio en la nube de github
* Es importante saber que antes de todo esto se debe tener todos los pasos de ingreso y seguridad
* Cuando hablo de seguridad y conectividad se trata de la ssh, es la llave pública y privada
* Copiamos el enlace ssh
* Abrimos la terminal de gitbash como administrador
* Ingresamos al area de trabajo donde queremos agregar el repo
* Ingresé a la carpeta Documents

```sh
    cd Documents
    mkdir Proyectos
    cd Proyectos
    git clone git@github.com:MicaelaCynthia97/Prueba-Inicio-Repo.git
    cd Prueba-Inicio-Repo
    git pull origin main
    git fetch
    git banch # Verán que está la rama main por defecto
    touch README.md # Creamos el readme
    git status
    git add .
    git commit -m"Creamos el readme.md"
    git status
    git push origin main
```

## Agregamos este trabajo en el readme online
> ¿Cómo hacemos esto?
Ingresamos al repositorio y solo ponemos un punto<br>
```sh
    .
```
Ingresamos toda esta información y terminamos

