git-github
Público
Ir al archivo
t
T
aminespinoza10
aminespinoza10
Combinar la solicitud de extracción n.° 38 de mauricios11/mau/2
b9c4f28
 · 
el año pasado
Nombre		
.github
Actualización: cambios menores en pull_request_template
el año pasado
API_Python
Combinar la solicitud de extracción n .° 3 de mauricios11/main
el año pasado
Paquete
nuevo paquete
hace 2 años
plantilla_web
documentación actualizada
hace 2 años
CONTRIBUYENDO.md
documentación: agregar archivo CONTRIBUTING
el año pasado
Contribuciones.md
Nuevo documento de contribuciones
el año pasado
LICENCIA
Compromiso inicial
hace 2 años
LÉAME.md
Actualización: README.mb, rama: mau_dev, por mau
el año pasado
Navegación de archivos del repositorio
LÉAME
Contribuyendo
Licencia MIT
Contenido de este repositorio
Este repositorio cuenta con tres proyectos que usarás para tu curso de Git y Github.

Los proyectos son los siguientes:

Contribuciones
¿Estás aquí para crear un Issue o un Pull Request? ¡Puedes agregar tu participación en nuestra lista de contribuyentes! Ve a este documento y agrega tus datos por medio de un PR.

este es un cambio desde la rama: mau_dev blabla agregado más cosas desde local

lista de ALIAS para usar en un .zshrc
# Git
alias gs='git status'
alias ga='git add'
alias gadd='git add .'
alias gc='git commit -m'
alias gpush='git push'
alias gpull='git pull'
alias glog='git log --oneline --graph --decorate --all'
alias superlog='git superlog'
alias gco='git checkout'
alias gbranch='git branch'
Lista de contribuciones

Plantilla web para presentación
Una plantilla HTML básica muy colorida para lograr una muy buena presentación y llevar a tu audiencia a todos tus canales sociales.

Puedes verla aquí .

API de Python básico
Una API básica con solo tres métodos de prueba. ¡Lo que importa es aprender de Github ahora!

Si quieres probarla en modo local solo necesitas escribir los comandos:

pip install -r requirements.txt
Y luego podrás ejecutar la aplicación usando uvicorn .

uvicorn app:app --reload
Puedes verla aquí .

Paquete de PIP
Un paquete muy simple de PIP que servirá para crear un artefacto. ¿Te imaginas publicando tu primer paquete PIP?

Todos los archivos preconstruidos están ya cargados en este repositorio, sin embargo los únicos dos que necesitas son setup.py y el contenido de la carpeta mi_paquete , todo lo demás lo puedes borrar.

Modifica setup.py con tu propia información.

from setuptools import setup, find_packages

setup(
    name="paquetePlatzi",                           # Nombre del paquete
    version="0.1.0",                                # Versión inicial
    packages=find_packages(),                       # Paquetes a incluir
    description="Un paquete pip simple de saludo",  # Breve descripción
    author="Amin Espinoza",                         # Tu nombre
    author_email="amin@platzi.com",                 # Tu correo electrónico
    url="https://github.com/platzi/git-github",     # URL del proyecto
)
Después de eso, si es necesario, instale las herramientas adecuadas para empaquetar el proyecto.

pip install setuptools wheel
Empaqueta tu proyecto.

python setup.py sdist bdist_wheel
Aquí es donde están todos los archivos de esta carpeta y donde la clase comenzará.

Puedes verla aquí