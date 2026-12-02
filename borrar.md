git init     #Incializa un repo local de git en vuestra carpeta (crea carpeta.git)
git add :/        #Copia los ficheros de nuestra carpeta al area de staging

git config user.name "Montse" 
git config user.email "montserrat.rhigueras@gmail.com"
git config --local --list 

git commit -m "Alta del agente"       #Generamos commit (backup)
git branch -M main                     #crear una rama nueva llamada main (renombra la rama actual a main)
git remote add origin https://github.com/MontseRH/agenteAWS.git  #vincular el remoto de github a mi repo local
git push -u origin main            #Copiar mi rama main al repositorio remoto en Github