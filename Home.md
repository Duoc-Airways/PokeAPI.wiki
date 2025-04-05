## ¿Cómo contribuir en el proyecto?

En primer lugar, es tener claro el Workflow para contribuir se está utilizando el Modelo **"Ramas de Correción"**. El cual cuenta con 5 ramas en total, las cuales son: Main, Hotfix, Release, Develop y Feature; en donde solo Main y Develop serán ramas fijas.

![](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=2637)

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


![image](https://github.com/user-attachments/assets/d895fb66-7493-4fe6-8f1b-e1a9291ddb81)






