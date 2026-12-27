![Imagen de cabecera de n8n](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · **Español** · [Français](fr.md) · [日本語](ja.md) · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · [Türkçe](tr.md) · [简体中文](zh-CN.md)

</div>

# n8n – Plataforma para crear agentes de IA y automatizar flujos de trabajo

n8n es una plataforma fair-code para crear y desplegar agentes de IA y flujos de trabajo. Combina un lienzo visual con tu propio código, ejecuta n8n en tu infraestructura o en la [nube](https://app.n8n.cloud/login) y aprovecha más de 1500 integraciones. Desde el prototipo hasta la puesta en producción, puedes confiar en la automatización con IA para las tareas del día a día.

![Captura de pantalla de n8n.io](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## Funciones principales

- **Automatización diseñada para la IA** — Crea y pon en marcha flujos de trabajo con IA y agentes que ejecutan tareas en varios pasos con tus propios datos, modelos y herramientas
- **Libertad para elegir el modelo** — Usa modelos de OpenAI, Anthropic o Google, o bien modelos de código abierto, y cambia de proveedor sin modificar tu arquitectura
- **Del prototipo a la producción** — Diseña flujos de trabajo con IA de varios pasos que incorporen reglas lógicas, uso de herramientas y aprobaciones humanas, con visibilidad completa de la ejecución
- **Código cuando lo necesites** — Combina el diseño visual con JavaScript, Python y paquetes de npm para crear flujos de trabajo avanzados con IA
- **IA para empresas** — Aloja n8n en tu propia infraestructura o despliégalo de forma segura con control de acceso basado en roles, registros de auditoría y funciones para gestionar datos sensibles
- **Aprovecha lo que ya tienes** — Conecta la IA con tus sistemas mediante más de 1500 integraciones y más de 9000 [plantillas](https://n8n.io/workflows) de flujos de trabajo

## Inicio rápido

Prueba n8n de inmediato con nuestro script de instalación. Necesitarás [Docker](https://www.docker.com/).

```sh
curl -fsSL https://get.n8n.io | sh
```

También puedes desplegar n8n manualmente con [Docker](https://docs.n8n.io/hosting/installation/docker/).

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Abre el editor en http://localhost:5678

## Recursos

- 📚 [Documentación](https://docs.n8n.io)
- 🔧 [Más de 1500 integraciones](https://n8n.io/integrations)
- 💡 [Ejemplos de flujos de trabajo](https://n8n.io/workflows)
- 🤖 [Guía de IA y LangChain](https://docs.n8n.io/advanced-ai/)
- 👥 [Foro de la comunidad](https://community.n8n.io)
- 📖 [Tutoriales de la comunidad](https://community.n8n.io/c/tutorials/28)

## Soporte

¿Necesitas ayuda? En el foro de la comunidad puedes recibir asistencia y conectar con otros usuarios.
[community.n8n.io](https://community.n8n.io)

## Licencia

n8n sigue el modelo [fair-code](https://faircode.io) y se distribuye bajo las licencias [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) y [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md).

- **Código fuente disponible** — Puedes consultar el código fuente en todo momento
- **Alojamiento propio** — Despliega n8n donde quieras
- **Extensible** — Añade tus propios nodos y funciones

Las [licencias Enterprise](mailto:license@n8n.io) ofrecen funciones y soporte adicionales.

Encontrarás más información sobre el modelo de licencias en la [documentación](https://docs.n8n.io/n8n-community-license/).

## Cómo contribuir

¿Has encontrado un error 🐛 o tienes una idea para una función nueva ✨? Consulta nuestra [guía de contribución](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md) para saber cómo preparar el entorno de desarrollo y conocer las buenas prácticas del proyecto.

### Cómo enviar un pull request a este fork

1. [Crea un fork de este repositorio](https://github.com/mohamadkheiry/n8n/fork) o usa el que ya tienes.
2. Crea una rama a partir de `master` de `mohamadkheiry/n8n`. Haz los cambios, pruébalos y sube la rama a tu fork.
3. [Abre la página de comparación](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1) y selecciona **compare across forks** si es necesario. Elige `mohamadkheiry/n8n` en **base repository**, `master` en **base**, tu fork en **head repository** y tu rama en **compare**.
4. Haz clic en **Create pull request**, describe el cambio y las pruebas que realizaste y envía la solicitud.

[Ver los pull requests de este fork](https://github.com/mohamadkheiry/n8n/pulls)

## Únete al equipo

¿Quieres ayudar a definir el futuro de la automatización? ¡Consulta nuestras [ofertas de empleo](https://n8n.io/careers) y únete al equipo!

## ¿Qué significa n8n?

**Respuesta corta.** Es la abreviatura de «nodemation» y se pronuncia en inglés «n-eight-n».

**Respuesta larga.** «Me lo preguntan bastante a menudo (más de lo que esperaba), así que decidí que probablemente lo mejor sería responder aquí. Mientras buscaba un buen nombre para el proyecto que tuviera un dominio disponible, me di cuenta enseguida de que todos los nombres buenos que se me ocurrían ya estaban registrados. Al final elegí “nodemation”. La parte “node-” viene de que el proyecto usa una vista de nodos y también Node.js. La terminación “-mation” viene de “automation”, que en inglés significa “automatización”, justo lo que el proyecto pretende facilitar. Pero el nombre me parecía demasiado largo y no me imaginaba escribiendo algo tan largo cada vez que usara la línea de comandos. Así fue como llegué a “n8n”». — **Jan Oberhauser, fundador y director ejecutivo de n8n.io** (traducción del inglés)
