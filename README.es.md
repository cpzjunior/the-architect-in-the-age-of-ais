| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Guía del Arquitecto en la Era de las IA

*Cuando el software también decide*

La Guía del Arquitecto en la Era de las IA trata de las decisiones de arquitectura en sistemas que incluyen agentes, skills y modelos de IA.

Durante décadas, arquitectar sistemas significó organizar comportamientos predecibles. Dada una entrada, se esperaba una salida. La IA cambia esta premisa. Los sistemas pasan a interpretar, sugerir, elegir y actuar, y la arquitectura deja de organizar solo datos y flujos para organizar también decisiones. La IA ya no es un componente entre otros: es una nueva capa de decisión dentro de los sistemas y los procesos.

Este cambio trae preguntas que no caben en los métodos tradicionales. ¿Dónde aporta realmente valor la IA y dónde solo añade complejidad? ¿Cuánta autonomía debe tener un agente? ¿Cómo componer capacidades especializadas en lugar de depender de un agente generalista? ¿Cómo evaluar un comportamiento que no es determinista? ¿Cómo proteger un sistema cuya superficie de ataque incluye el propio lenguaje? ¿Y cómo mantener una arquitectura coherente cuando los modelos cambian en cuestión de meses?

El título usa el plural a propósito. No se trata de una única IA, sino de varias: modelos, agentes y skills que se componen, se especializan y evolucionan a ritmos diferentes. Arquitectar en la era de las IA es decidir cómo se distribuyen, se combinan y se limitan esas capacidades.

Por eso, la guía no se centra en herramientas, modelos o protocolos específicos, que envejecen rápidamente. Se centra en las decisiones que permanecen: dónde colocar la IA, con cuánta autonomía, con qué datos, bajo qué gobernanza y con qué nivel de seguridad. Las tecnologías citadas sirven como ejemplos, no como prescripciones.

La seguridad no aparece como un tema separado, sino como una dimensión presente en todas estas decisiones. En la era de las IA, la misma tecnología amplía la superficie de ataque, cambia el comportamiento de los atacantes y transforma la forma de defender los sistemas.

Este es un proyecto abierto y evolutivo, desarrollado en este repositorio a medida que se incorporan conceptos, ejemplos y aprendizajes.

## Serie Arquitectura de Decisión

Esta guía forma parte de la serie Arquitectura de Decisión y aplica los conceptos de la [Guía de Arquitectura de Decisión](https://github.com/cpzjunior/decision-architecture-handbook) a las decisiones de arquitectura en sistemas con IA. La lectura de la guía original no es obligatoria, pero ayuda a comprender la estructura de decisión utilizada a lo largo de los capítulos.

* [Guía de Arquitectura de Decisión](https://github.com/cpzjunior/decision-architecture-handbook)
* [Guía del Arquitecto en la Era de las IA](https://github.com/cpzjunior/the-architect-in-the-age-of-ais)
* [Guía del Arquitecto-Gestor](https://github.com/cpzjunior/the-architect-manager-handbook)
* [Guía del Arquitecto-Emprendedor](https://github.com/cpzjunior/the-architect-entrepreneur-handbook)

## Estado

En escritura. El índice siguiente es una propuesta inicial y puede cambiar a medida que el libro evolucione. Los capítulos se enlazarán a medida que se publiquen.

## Índice

- Metadata
- Portada
- Introducción
- 1. El Arquitecto ante Sistemas que Deciden
- 2. Identificando Dónde la IA Aporta Valor
- 3. Definiendo Grados de Autonomía
- 4. Componiendo Capacidades: Agentes, Skills y Modelos
- 5. Integrando la IA con Sistemas y Datos Existentes
- 6. Construir, Comprar o Integrar
- 7. Evaluando Comportamientos No Deterministas
- 8. Diseñando la Seguridad de Sistemas con IA
- 9. La IA en Manos de Atacantes y Defensores
- 10. Gobernanza, Responsabilidad y Cumplimiento
- 11. Gestionando la Evolución de Modelos y Arquitecturas
- 12. El Trabajo del Arquitecto en la Era de las IA
- Conclusión

## Idiomas

Los textos se escriben originalmente en portugués brasileño.

* `README.pt-BR.md` — versión original y canónica
* `README.md` — traducción al inglés
* `README.es.md` — traducción al español
* `README.it.md` — traducción al italiano
* `README.ai.md` — representación compactada en inglés para sistemas de IA

El mantenedor incluyó únicamente idiomas en los que posee algún grado de competencia, en lugar de depender exclusivamente de traducciones generadas por IA. Las contribuciones para revisar traducciones a idiomas adicionales son bienvenidas y permitirán que amplíe el soporte a otros idiomas.

## Formatos del libro

Las versiones en PDF y EPUB estarán disponibles en la página de [Releases](https://github.com/cpzjunior/the-architect-in-the-age-of-ais/releases). Mientras el libro esté en escritura, las versiones parciales se publicarán como pre-releases.

## Contenido legible por IA

El repositorio está intencionalmente disponible para su indexación y procesamiento por motores de búsqueda, sistemas de IA y otras herramientas automatizadas.

Los archivos `README.ai.md` contienen representaciones compactadas de los capítulos, preservando sus principales ideas y argumentos mientras reducen la cantidad de texto necesaria para procesarlos.

Están escritos en inglés porque el inglés predomina en los datos de entrenamiento y en el ecosistema de muchos grandes modelos de lenguaje. Utilizar una representación compactada en inglés puede reducir el uso de tokens y, en consecuencia, los costes de procesamiento y de API.

Los archivos `README.ai.md` son representaciones derivadas. El archivo `README.pt-BR.md` permanece como la fuente original y canónica.

## Skill

Está prevista una skill creada a partir del contenido de este libro para ayudar a los arquitectos a estructurar y analizar decisiones sobre el uso de IA en sistemas: dónde aplicarla, con cuánta autonomía, con qué riesgos y bajo qué gobernanza.

## Licencia

Este repositorio está licenciado bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Puedes reproducir, redistribuir, traducir, adaptar, resumir y desarrollar a partir de los escritos, incluso con fines comerciales, siempre que se proporcione la atribución adecuada.
