## Bienvenidos FizzBuzz wiki!

![](https://i.blogs.es/2c4a0d/github-novedades/450_1000.jpg)

Pasos de la creación del repositorio FizzBuzz:

1. Ingreso a mi github y creo un repositorio llamado fizzbuzz
* Voy a a mi perfil donde dice repositorio, ingreso y creo uno nuevo.

2. Clono en mi máquina local el repositorio FizzBuz con mercurial (hg)
* hg clone https://github.com/rmicaela/FizzBuzz.git
*Una vez clonado en mi maquina, desde la terminal entro al repositorio; cd FizzBuzz

3. Agrego archivo README.md con enunciado, autor, instrucciones.
 Una vez dentro del repositorio: 
* hg gedit README.md ( abro y creo el archivo)
* hg add README.md (agrego el archivo al repositorio)
* hg commit -m "subo README.md al repositorio"
* hg push (subido)

4. Creo, agrego y realizo el ejercicio de fizzbuzz con código python:
* hg gedit fizzbuzz.py (abro y creo el programa .py)
* hg add fizzbuzz.py (agrego el programa al repositorio)
* hg commit -m "subo programa al repositorio)
* hg push (subido)

5. Genero un merge, es decir, combino el commit actual de la rama principal con el commit nuevo a subir( esto solo pasa cuando son distintas versiones)
* hg heads (aparecen las ultimos commit)
* hg update 2 (Actualiza la copia de trabajo con el último commit por defecto)
* hg merge 3 (Combina el commit actual de la rama principal con el commit nuevo a subir)
* hg commit -m "merge1" (subo al repositorio la modificación)
* hg bookmarks master
* hg push

****Historial de Comandos utilizados: 

1. hg clone: Clona/ Copia un repositorio ej: hg clone y la url del repositorio. 
2. hg add: Agrega archivos al repositorio.
3. hg commit -m: Identifica los cambios hechos en dicho ambiente de trabajo. Si no hacemos un push de tus cambios, estos cambio no se van a ver reflejados en el repositorio remoto.
4. hg push: Es un comando que sube los cambios hechos en GITHUB a una rama de trabajo nuestra. 
5. hg status:nos muestra el estado de los archivos, es decir el resumen de mis archivos creados o modificado.
6. hg heads: Es el encabezado que muestra las modificaciones más recientemente.
7. hg pull:baja el repositorio actual o actualiza.
8. hg bookmark master: Son referencias a confirmar que pueden actualizarse automáticamente cuando se realizan nuevas confirmaciones.
9. hg merge: Combina el commit actual de la rama principal con el commit nuevo a subir( esto solo pasa cuando son distintas versiones)
10. hg update: Actualiza la copia de trabajo con el último commit por defecto, también sirve para volver a un commit anterior con el uso del número del commit local o bash.




