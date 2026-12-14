| 🇺🇸 [en](README.md) | 🇪🇸 [es](README.es.md) | 🇮🇹 [it](README.it.md) | 🇧🇷 [pt-BR](README.pt-BR.md) | 🤖 [ai](README.ai.md) |
|---|---|---|---|---|

# Guia do Arquiteto na Era das IAs

*Quando o software também decide*

O Guia do Arquiteto na Era das IAs trata das decisões de arquitetura em sistemas que incluem agentes, skills e modelos de IA.

Durante décadas, arquitetar sistemas significou organizar comportamentos previsíveis. Dada uma entrada, esperava-se uma saída. A IA muda essa premissa. Sistemas passam a interpretar, sugerir, escolher e agir, e a arquitetura deixa de organizar apenas dados e fluxos para organizar também decisões. A IA não é mais um componente entre outros: é uma nova camada de decisão dentro dos sistemas e dos processos.

Essa mudança traz perguntas que não cabem nos métodos tradicionais. Onde a IA realmente agrega valor e onde apenas adiciona complexidade? Quanta autonomia um agente deve ter? Como compor capacidades especializadas em vez de depender de um agente generalista? Como avaliar um comportamento que não é determinístico? Como proteger um sistema cuja superfície de ataque inclui a própria linguagem? E como manter uma arquitetura coerente quando os modelos mudam em questão de meses?

O título usa o plural de propósito. Não se trata de uma IA única, mas de várias: modelos, agentes e skills que se compõem, se especializam e evoluem em ritmos diferentes. Arquitetar na era das IAs é decidir como essas capacidades se distribuem, se combinam e se limitam.

Por isso, o guia não se concentra em ferramentas, modelos ou protocolos específicos, que envelhecem rapidamente. Ele se concentra nas decisões que permanecem: onde colocar a IA, com quanta autonomia, com quais dados, sob qual governança e com qual nível de segurança. As tecnologias citadas servem como exemplos, não como prescrições.

A segurança não aparece como um tema separado, mas como uma dimensão presente em todas essas decisões. Na era das IAs, a mesma tecnologia amplia a superfície de ataque, muda o comportamento dos atacantes e transforma a forma de defender sistemas.

Este é um projeto aberto e evolutivo, desenvolvido neste repositório à medida que conceitos, exemplos e aprendizados são incorporados.

## Série Arquitetura de Decisão

Este guia faz parte da série Arquitetura de Decisão e aplica os conceitos do [Guia de Arquitetura de Decisão](https://github.com/cpzjunior/decision-architecture-handbook) às decisões de arquitetura em sistemas com IA. A leitura do guia original não é obrigatória, mas ajuda a compreender a estrutura de decisão usada ao longo dos capítulos.

* [Guia de Arquitetura de Decisão](https://github.com/cpzjunior/decision-architecture-handbook)
* [Guia do Arquiteto na Era das IAs](https://github.com/cpzjunior/the-architect-in-the-age-of-ais)
* [Guia do Arquiteto-Gestor](https://github.com/cpzjunior/the-architect-manager-handbook)
* [Guia do Arquiteto-Empreendedor](https://github.com/cpzjunior/the-architect-entrepreneur-handbook)

## Status

Em escrita. O índice abaixo é uma proposta inicial e pode mudar conforme o livro evolui. Os capítulos serão vinculados à medida que forem publicados.

## Índice

- Metadata
- Capa
- Introdução
- 1. O Arquiteto Diante de Sistemas que Decidem
- 2. Identificando Onde a IA Agrega Valor
- 3. Definindo Graus de Autonomia
- 4. Compondo Capacidades: Agentes, Skills e Modelos
- 5. Integrando a IA a Sistemas e Dados Existentes
- 6. Construir, Comprar ou Integrar
- 7. Avaliando Comportamentos Não Determinísticos
- 8. Projetando a Segurança de Sistemas com IA
- 9. A IA nas Mãos de Atacantes e Defensores
- 10. Governança, Responsabilidade e Conformidade
- 11. Lidando com a Evolução de Modelos e Arquiteturas
- 12. O Trabalho do Arquiteto na Era das IAs
- Conclusão

## Idiomas

Os textos são originalmente escritos em português brasileiro.

* `README.pt-BR.md` — versão original e canônica
* `README.md` — tradução para o inglês
* `README.es.md` — tradução para o espanhol
* `README.it.md` — tradução para o italiano
* `README.ai.md` — representação compactada em inglês para sistemas de IA

O mantenedor incluiu apenas idiomas nos quais possui algum grau de proficiência, em vez de depender exclusivamente de traduções geradas por IA. Contribuições para revisar traduções para idiomas adicionais são bem-vindas e permitirão que ele amplie o suporte a outros idiomas.

## Formatos do guia

As versões em PDF e EPUB serão disponibilizadas na página de [Releases](https://github.com/cpzjunior/the-architect-in-the-age-of-ais/releases). Enquanto o livro estiver em escrita, as versões parciais serão publicadas como pre-releases.

## Conteúdo legível por IA

O repositório está intencionalmente disponível para indexação e processamento por mecanismos de busca, sistemas de IA e outras ferramentas automatizadas.

Os arquivos `README.ai.md` contêm representações compactadas dos capítulos, preservando suas principais ideias e argumentos enquanto reduzem a quantidade de texto necessária para processá-los.

Eles são escritos em inglês porque o inglês é predominante nos dados de treinamento e no ecossistema de muitos grandes modelos de linguagem. Usar uma representação compactada em inglês pode reduzir o uso de tokens e, consequentemente, os custos de processamento e de API.

Os arquivos `README.ai.md` são representações derivadas. O arquivo `README.pt-BR.md` permanece como a fonte original e canônica.

## Skill

Está prevista uma skill criada a partir do conteúdo deste livro, para auxiliar arquitetos a estruturar e analisar decisões sobre o uso de IA em sistemas: onde aplicá-la, com quanta autonomia, com quais riscos e sob qual governança.

## Licença

Este repositório é licenciado sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Você pode reproduzir, redistribuir, traduzir, adaptar, resumir e desenvolver a partir dos escritos, inclusive para fins comerciais, desde que a atribuição apropriada seja fornecida.
