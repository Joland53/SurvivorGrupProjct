# Acerca del proyecto:

[[![Product Name Screen Shot][product-screenshot]](https://pedroglzglz.itch.io/dieselday)

<b>Dieselday</b> es un juego corto de género <i>Survivors-like</i> en el que el jugador debe enfrentarse a oleadas de enemigos infinitos y usar sus múltiples armas
para prevalecer en el campo de batalla.

Este juego fue hecho en <b>Unreal Engine 5</b> para la asignatura <i>Proyecto Grupal III</i> del grado universitario de Diseño y Desarrollo de Videojuegos
por la <i>Universidad Internacional de La Rioja</i> por los siguientes alumnos:

* Juan José Berbel Najas (programación de blueprints y lógica del gameplay, misceláneos)
* Adrián Martínez Villa (artista 3D, concept artist y environmental artist)
* Pedro González González (compositor, diseñador de SFX y programación de blueprints)

En los siguientes apartados se detallarán los pasos seguidos para realizar el proyecto, así como metodologías de trabajo y capturas del <i>framework</i> y código /
softwares utilizados.

### Herramientas utilizadas para la creación del proyecto:

* [![Unreal Engine 5][UE]][UE-url]
* [![C++][C++]][C++-url]
* [![Blender][blender]][blender-url]
* [![FMOD][fmod]][fmod-url]
* [![Reaper][reaper]][reaper-url]

## Instalación

La forma más fácil de instalación es descargar el .Zip alojado en <i>Itch.io</i>, del que se adjunta el enlace:

[URL de Itch.io][dieselday-url].

Los archivos se pueden obtener clonando el repositorio en local:

```sh
git clone https://github.com/Joland53/SurvivorGrupProjct
```

## Funcionamiento y codificación

Este proyecto fue desarrollado usando las funciones de <i>blueprints</i> de <i>Unreal Engine 5 </i> según el formato de la programación que la
<b>Universidad Internacional de La Rioja</b> ha utilizado para la asignatura <b>Proyecto Grupal III</b>.

Las características principales de este proyecto en cuanto a nivel de programación se refiere fueron las creaciones de los elementos
distintivos del juego <i>survivors-like</i>, es decir, <b>las habilidades del jugador, la inteligencia artificial y el <i>path-tracing</i>
de los enemigos.

### Habilidades del jugador.

El jugador cuenta con tres habilidades principales: sierras giratorias, un disparo teledirigido y un aura radiactiva que protege de los enemigos, todas 
ellas con varios niveles que van en aumento a medida que se progresa en el <i>gameplay</i>.

#### Blueprints de habilidades

* <b>BP_AuraShell</b>: creación de un área alrededor del jugador que daña a los enemigos con el tiempo.

![bp_aurashell]

*<b>BP_Bullet</b>: se dispara un proyectil dirigido al enemigo más cercano.

![bp_bullet]

*<b>BP_Saws</b>: Se genera una sierra que gira alrededor del jugador.

![bp_saws]

*<b>BP_RotateSaws</b>: Blueprint que explica la rotación de la sierra alrededor del jugador.

![bp_saws_rotation]

### Inteligencia artificial y <i>path-tracing</i> de los enemigos

A continuación se mostrarán capturas del funcionamiento de la inteligencia artificial, explicando cómo reciben daño y cómo siguen al jugador para dañarlo.

* <b>Ataque</b>:

![attack_event_enemy]

*<b>Movimiento</b>:

![enemy_movement]

*<b>Spawn</b>

![enemy_spawn]


[product-screenshot]: https://img.itch.zone/aW1nLzMxODc1ODgzLnBuZw==/315x250%23c/Q64MdQ.png
[UE]: https://img.shields.io/badge/Unreal%20Engine%205-grey?style=for-the-badge&logo=Unreal%20Engine
[UE-url]: https://www.unrealengine.com
[C++]: https://img.shields.io/badge/C%2B%2B-blue?style=for-the-badge&logo=C%2B%2B
[C++-url]: https://learn.microsoft.com/es-es/cpp/cpp/welcome-back-to-cpp-modern-cpp?view=msvc-170
[blender]: https://img.shields.io/badge/Blender-yellow?style=for-the-badge&logo=blender
[blender-url]: https://www.blender.org
[fmod]: https://img.shields.io/badge/FMOD-black?style=for-the-badge&logo=fmod
[fmod-url]: https://www.fmod.com
[reaper]: https://img.shields.io/badge/Reaper-mandarin?style=for-the-badge
[reaper-url]: https://www.reaper.fm
[dieselday-url]: https://pedroglzglz.itch.io/dieselday
[bp_aurashell]: https://i.imgur.com/IMevwAD.png
[bp_bullet]: https://i.imgur.com/yBQ8Phe.png
[bp_saws]: https://i.imgur.com/0l0fwnT.png
[bp_saws_rotation]: https://i.imgur.com/G4DumNb.png
[attack_event_enemy]: https://i.imgur.com/szmzwhL.png
[enemy_movement]: https://i.imgur.com/DLlu0yk.png
[enemy_spawn]: https://i.imgur.com/Kd9JTSU.png
