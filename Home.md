
# 1. Verifica si ya tienes una clave SSH

Abre la terminal y ejecuta:

 ```
ls -al ~/.ssh
 ```
Busca un archivo llamado id_ed25519 y id_ed25519.pub. Si ya existen, puedes ir directamente al paso 4. Si no existen, sigue con el paso 2.

# ✅ 2. Generar una nueva clave SSH
Ejecuta este comando para generar una nueva clave:
 ```
ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com"
 ```

Presiona Enter para aceptar la ubicación predeterminada (~/.ssh/id_ed25519). Luego puedes dejar la frase de contraseña vacía o escribir una si deseas más seguridad.

# ✅ 3. Agregar tu clave SSH al agente
Primero, inicia el agente SSH:
 ```
eval "$(ssh-agent -s)"
 ```
Luego, añade tu clave privada al agente:

 ```
ssh-add ~/.ssh/id_ed25519
 ```
# ✅ 4. Copiar la clave pública
Copia tu clave pública al portapapeles:

 ```
cat ~/.ssh/id_ed25519.pub
 ```
Copia todo el contenido que aparece (empieza con ssh-ed25519...).

# ✅ 5. Agregar la clave pública a GitHub
Ve a https://github.com/settings/keys

Haz clic en New SSH key

Ponle un título (por ejemplo, “Mi Laptop”)

Pega la clave pública que copiaste

Haz clic en Add SSH key

 # ✅ 6. Verificar la conexión con GitHub
Corre este comando:

 ```
ssh -T git@github.com
 ```
Deberías ver algo como:
 ```

Hi username! You've successfully authenticated...
 ```
# ✅ 7. Configurar tu repositorio Git

Si todavía no has configurado Git en tu máquina:

 ```
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@ejemplo.com"
 ```

# ✅ 8. Subir tu proyecto a GitHub
Inicializa Git (si aún no lo hiciste):

 ```
git init

 ```
Añade tu repositorio remoto (usa tu propio usuario/repositorio):

 ```
git remote add origin git@github.com:stevendevs/joinjob-app.git
 ```
Añade tus archivos y haz el primer commit:

 ```
git add .
git commit -m "Primer commit"
 ```
Cambia el nombre de la rama a main:

 ```
git branch -M main
 ```
Sube el proyecto a GitHub:

 ```
git push -u origin main
 ```





















































## Si ya tienes la clave
 ```
 eval "$(ssh-agent -s)"
 ```
 ## Agente 
``` 
ssh-add ~/.ssh/id_ed25519 
```
 ## Cat 
```
 cat ~/.ssh/id_ed25519.pub 
``` 
## Login
 ``` 
    ssh -T git@github.com
 ``` 
## Github
 ```
 git remote add origin git@github.com:stevendevs/joinjob-app.git

git push -u origin main
  git status
 git add .
 git commit -m "" 
git branch -M main 
git push -u origin main 
```1. 