Explicación del modelo de ramas (`main`, `develop`, `feature`, etc.) y cómo colaborar mediante Pull Requests.
## ¿Cómo contribuir en el proyecto?

En primer lugar, es tener claro el Workflow para contribuir se está utilizando el Modelo **"Ramas de Correción"**. El cual cuenta con 5 ramas en total, las cuales son: Main, Hotfix, Release, Develop y Feature; en donde solo Main y Develop serán ramas fijas.

![](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=2637)

Explicación de ramas:
> - Main: rama principal, es la que maneja la versión en producción.
> - Hotfix: rama para corregir errores críticos exclusivamente en rama Main
> - Release: rama previa a Main para preparar la versión que saldrá a producción..
> - Develop: En esta rama se realiza el desarrollo (se trabajará como la base para los Features).
> - Feature: ramas temporales para implementar nuevas características/funcionalidades.

Restricciones y Métricas:
> - No se hará uso de rama Hotfix para rama Develop u otra rama que no sea Main.
> - No se hará Push desde rama Develop o Feature a rama Main, esto solo se hará a través de Rama Release.
> - No está permitido realizar Force Pushes
> - Solo los usuarios con permiso especial podrán hacer Bypass a las siguientes restricciones: Crear, hacer update o eliminar ramas, etiquetas, etc.
> - Es estrictamente necesario que los commits estén firmados, deben estar con sus credenciales verificadas y que sean autorizadas.
> - Se requiere hacer un pull request antes de realizar un mergin. Esto además. requerirá la aprobación de al menos una persona más del equipo del 
    proyecto. Y además, se deben resolver todas las discusiones o inconvenientes que genere el código antes de hacer un merge.
> - Al momento de implementar nuevas características, se debe realizar un Pull Request.
> - Main siendo la rama principal, solo se le podrán implementar nuevas características desde una rama Release.
> - En caso de emergencia y tener que reparar un error en producción, se recurrirá a una rama Hotfix, para reparar dicho error y hacer Push a rama Main. 
    Esto solo será en casos urgentes, y la rama Hotfix solo hará push a ramas Main y Develop.
> - Cuando se deba hacer una integración hacia el Main, se debe en primera instancia a crear una rama Release y posteriormente enviar nuevas 
    funcionalidades a rama Main.
> - Cuando se requiera agregar una nueva función o característica al proyecto, se debe crear una rama llamada Feature, en donde se trabaje y una vez 
    finalizada se debe hacer Pull Request (PR) a rama Develop.

La forma de contribuir será la siguiente: 
1. En primer lugar, se debe ir al home principal del repositorio, y copiar el enlace como se ve en la imagen. 
![image](https://github.com/user-attachments/assets/10e6c1ad-64f0-43d8-8894-7706058927fa)

2. Posteriormente, crear carpeta local en nuestro escritorio ejemplo "Evaluación Formativa". En dicha carpeta se debe abrir terminal Git para "clonar" enlace de repositorio como se muestra en imagen; con los comandos git clone https://github.com/Duoc-Airways/PokeAPI.git

![image](https://github.com/user-attachments/assets/ed3b0286-3821-4a51-b8a7-06cc7efcadc9)

Para poder contribuir en el proyecto, de acuerdo al modelo mencionado, se debe seguir este paso a paso, teniendo en cuenta que siempre se debe agregar una nueva funcionalidad en rama temporal feature, basándose en rama Develop:

![image](https://github.com/user-attachments/assets/d895fb66-7493-4fe6-8f1b-e1a9291ddb81)

> - Comenzamos con los comandos **git checkout develop** y posteriormente crear la rama temporal feature: **git checkout -b feature/getPokemon**.
> - Una vez se hayan realizado los cambios, se deben guardar con los siguientes comandos.
> > - git add . (el punto debe ir separado de "add" esto añadirá todos los cambios que realizaste).
> > - git commit -m "feat: se implementó función para obtener Pokémon" (el "-m" es para añadir un mensaje. Siempre debe ser preciso y conciso).
> - Posteriormente, se debe subir al repositorio remoto, con el comando: git push origin feature/getPokemon.
> - Después, se debe realizar un PR (Pull Request) desde la web de Github. Desde la rama feature/getPokemon hacia develop, y una vez aprobado se encontrará en Develop.
> - Ahora necesitarás crear una rama Release para poder pasar a producción los cambios, por ejemplo con el comando: git checkout -b release/v2.0. Posteriormente subir los cambios: git push origin release/v2.0
> - Para finalizar, Desde Github realizar un Pull Request o también se puede realizar con comandos.

**¿Cómo solucionar un problema en Producción con rama Hotfix?**
> - Esto se realizará exclusivamente en emergencias, cuyo error en producción sea crítico. Para comenzar, se utilizarán los siguientes comandos: git checkout main
git checkout -b hotfix/fix-nombre-error
> Una vez se haya arreglado el error, se ejecutan los comandos "git add ." y "git commit -m "fix: se corrige error urgente (descripción) en producción""
> y se finaliza con el comando "git push origin hotfix/fix-nombre-error"
 




