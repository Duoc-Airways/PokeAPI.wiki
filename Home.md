## ¿Cómo contribuir en el proyecto?

En primer lugar, es tener claro el Workflow para contribuir se está utilizando el Modelo **"Ramas de Correción"**. El cual cuenta con 5 ramas en total, las cuales son: Main, Hotfix, Release, Develop y Feature; en donde solo Main y Develop serán ramas fijas.

![](![](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=2637))

La forma de contribuir será la siguiente: 
> Main siendo la rama principal, solo se le podrá hacer Push desde una rama Release.
> En caso de emergencia y tener que reparar un error en producción, se recurrirá a una rama Hotfix, para reparar dicho error y hacer Push a rama Main. Esto solo será en casos urgentes, y la rama Hotfix solo hará push a ramas Main y Develop.

En Rama Develop existen las siguientes métricas a seguir:
> Cuando se deba hacer un Push hacia el Main, se debe hacer push en primera instancia a rama Release y posteriormente a rama Main.
> Cuando se requiera agregar una nueva función o característica al proyecto, se debe crear una rama llamada Feature, en donde se trabaje y una vez finalizada se debe hacer Push a rama Develop.

Restricciones:
> No se hará uso de rama Hotfix para rama Develop u otra rama que no sea Main.
> No se hará Push desde rama Develop o Feature a rama Main, esto solo se hará a través de Rama Release.