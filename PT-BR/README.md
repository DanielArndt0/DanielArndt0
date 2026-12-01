# Daniel Arndt

> [!NOTE]
> Looking for the English version? [Read it here](../README.md).

Desenvolvo aplicações web, APIs, integrações e soluções de automação. Atualmente, trabalho na [NDT digital](https://ndtdigital.com.br/), com foco no desenvolvimento de software, produtos digitais e infraestrutura de aplicações.

Também mantenho projetos open source (código aberto) e desenvolvo ferramentas próprias. Nos meus momentos livres, gosto de estudar C++, desenvolver bibliotecas e explorar conceitos de sistemas embarcados e programação de baixo nível.

## Projetos em destaque

- **[CNPJ DB Loader](https://github.com/DanielArndt0/cnpj-db-loader):** ferramenta CLI para baixar, processar e importar dados públicos de CNPJ da Receita Federal do Brasil para o PostgreSQL.
- **[CNPJ API](https://github.com/DanielArndt0/cnpj-api):** API REST para consulta de informações empresariais, com filtros, paginação e integração com aplicações.
- **[Brutils](https://github.com/DanielArndt0/brutils):** conjunto de utilitários CLI para documentos brasileiros CPF e CNPJ, CEP, JSON, strings, hashes e outras operações.
- **[Email Marketing](https://github.com/DanielArndt0/email-marketing):** sistema para gerenciamento de campanhas de e-mail, contatos e processamento assíncrono de mensagens.
- **[PyDF](https://github.com/DanielArndt0/pydf):** biblioteca e CLI em Python para processamento de PDFs e exportação de dados. Desenvolvido em colaboração com [Davi Arndt](https://github.com/daviarndt).
- **[Matterbloom](https://github.com/DanielArndt0/matterbloom):** sandbox científico 2D desenvolvido em C++, com simulação de materiais e interações físicas.

### PJDados

O [PJDados](https://pjdados.com.br/) é um produto da NDT digital voltado ao mercado brasileiro. Ele oferece acesso a informações empresariais brasileiras com base nos dados públicos de cadastro de empresas da Receita Federal do Brasil, permitindo consultas e a geração de listas segmentadas de prospecção B2B.

## Pacotes npm

- [@danielarndt0/cnpj-db-loader](https://www.npmjs.com/package/@danielarndt0/cnpj-db-loader): importação dos dados públicos de CNPJ da Receita Federal do Brasil para o PostgreSQL.
- [@ndt-digital/cnpj-db-runner](https://www.npmjs.com/package/@ndt-digital/cnpj-db-runner): agendamento, execução e monitoramento do CNPJ DB Loader.
- [@ndt-digital/seo-indexer](https://www.npmjs.com/package/@ndt-digital/seo-indexer): geração de sitemaps e arquivos de SEO programático.
- [@danielarndt0/brutils-cli](https://www.npmjs.com/package/@danielarndt0/brutils-cli): conjunto de utilitários de linha de comando para desenvolvedores.

## Ferramentas para Windows

Scripts para personalizar os menus de contexto do Windows 10 e 11, com instalação e remoção por meio do PowerShell.

- **[VS Code Context Menu](https://github.com/DanielArndt0/vscode-context-menu-windows):** adiciona opções para abrir arquivos e pastas diretamente no Visual Studio Code.
- **[CMD Context Menu](https://github.com/DanielArndt0/cmd-context-menu-windows):** permite abrir o Prompt de Comando diretamente na pasta selecionada pelo Explorador de Arquivos.
- **[PowerShell Context Menu](https://github.com/DanielArndt0/powershell-context-menu-windows):** permite abrir o PowerShell diretamente no diretório selecionado.

## Estudos e desenvolvimento

Gosto de explorar conceitos de programação de baixo nível, estruturas de dados, templates e recursos da linguagem C++. Esse interesse se reflete no desenvolvimento de projetos experimentais, arquitetura de software embarcado e bibliotecas reutilizáveis.

### Modular Hardware Abstraction Architecture (MHAA)

Desenvolvo a [MHAA](https://github.com/mhaa-arch), um estudo arquitetural em C++ voltado para software embarcado.

O projeto explora uma abordagem modular e em camadas para abstração de hardware, separando definições de hardware, Peripheral Contracts, adapters específicos de MCU e módulos reutilizáveis do Core. Seu objetivo é permitir a portabilidade em nível de código-fonte entre microcontroladores compatíveis.

Atualmente, o desenvolvimento está concentrado no mapeamento de hardware e na implementação dos MCU Adapters.

**[Conheça a MHAA →](https://github.com/mhaa-arch)**

### Common C/C++ Libraries (CCL)

Desenvolvo bibliotecas C e C++ leves, reutilizáveis e de propósito geral por meio da [CCL](https://github.com/ccl-libs).

Confira alguns projetos:

| Biblioteca | Descrição |
|---|---|
| [Num](https://github.com/ccl-libs/num) | Wrapper numérico com operadores aritméticos, comparações e conversão para string. |
| [Vector](https://github.com/ccl-libs/vector) | Implementação de array dinâmico com gerenciamento de memória e capacidade. |
| [Duet](https://github.com/ccl-libs/duet) | Implementação leve de pares, com suporte a diferentes tipos de dados. |
| [Bitkit](https://github.com/ccl-libs/bitkit) | Utilitários de manipulação de bits em C e C++, incluindo máscaras, deslocamentos e extração de bytes. |

**[Conheça todas as bibliotecas →](https://github.com/ccl-libs)**

### Sistemas embarcados

Desenvolvo e mantenho projetos de sistemas embarcados por meio da [Microcontroller Common Components (MCC)](https://github.com/mcc-embedded), uma organização focada em software para microcontroladores, incluindo bibliotecas, módulos, componentes e projetos de firmware.

Os projetos abrangem plataformas como ESP32, PIC e Arduino, explorando protocolos de comunicação, configuração de periféricos, interface com hardware e integração com serviços externos.

- **[ESP32 AWS IoT](https://github.com/DanielArndt0/esp32-aws-iot):** comunicação MQTT segura com o AWS IoT Core utilizando certificados X.509.
- **[ESP32 Gemini IoT](https://github.com/DanielArndt0/esp32-gemini-iot):** integração com a API do Google Gemini e um display OLED, desenvolvida para o meu canal [Lab Embarcado](https://www.youtube.com/@LabEmbarcado).
- **[ESP32 SSID Spammer](https://github.com/DanielArndt0/esp32-ssid-spammer):** estudo experimental de quadros beacon e comunicação Wi-Fi em um ambiente controlado.
- **[PIC EEPROM](https://github.com/DanielArndt0/pic-eeprom):** operações de leitura e escrita na EEPROM dos microcontroladores PIC12F629 e PIC12F675.

Outros projetos, bibliotecas e componentes para sistemas embarcados estão disponíveis na [MCC](https://github.com/mcc-embedded).

### Outros projetos

Entre meus projetos experimentais está o [SimpleOS](https://github.com/DanielArndt0/SimpleOS), um sistema experimental desenvolvido em C++ para o microcontrolador ATmega328P, que explora gerenciamento de execução, memória e comunicação com periféricos.

Também desenvolvi projetos em outras plataformas, como o [Talkio](https://github.com/DanielArndt0/Talkio), um aplicativo de mensagens em tempo real desenvolvido com Flutter e Firebase.

## Gists

Mantenho [Gists públicos](https://gist.github.com/DanielArndt0) com scripts, exemplos e soluções para tarefas específicas de desenvolvimento.

Outros projetos estão disponíveis nos meus [repositórios](https://github.com/DanielArndt0?tab=repositories).

## Contato

Estou aberto a oportunidades de emprego, colaborações e contratos para desenvolvimento de software.

[Formulário de contato](https://ndtdigital.com.br/contato) | [LinkedIn](https://www.linkedin.com/in/danielarndt2002/) | [Gravatar](https://gravatar.com/danielarndt0) | [NDT digital.](https://ndtdigital.com.br)

[daniel@ndtdigital.com.br](mailto:daniel@ndtdigital.com.br)
