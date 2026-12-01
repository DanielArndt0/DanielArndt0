# Daniel Arndt

> [!NOTE]
> Looking for the English version? [Read it here](../README.md).

Desenvolvo aplicações web, APIs, integrações e automações. Atualmente, atuo na [NDT digital](https://ndtdigital.com.br/), trabalhando com desenvolvimento de sistemas, produtos digitais e infraestrutura de aplicações.

Também mantenho projetos open source (código aberto) e ferramentas próprias. Nos meus momentos livres, gosto de estudar C++, desenvolver bibliotecas e explorar conceitos de sistemas embarcados e programação de baixo nível.

## Projetos em destaque

- **[CNPJ DB Loader](https://github.com/DanielArndt0/cnpj-db-loader):** ferramenta CLI para baixar, processar e importar dados públicos de CNPJ da Receita Federal para o PostgreSQL.
- **[CNPJ API](https://github.com/DanielArndt0/cnpj-api):** API REST para consulta de dados empresariais, com filtros, paginação e integração com aplicações.
- **[Brutils](https://github.com/DanielArndt0/brutils):** ferramenta CLI com utilitários para CPF, CNPJ, CEP, JSON, strings, hashes e outras operações.
- **[Email Marketing](https://github.com/DanielArndt0/email-marketing):** sistema para gerenciamento de campanhas, contatos e processamento assíncrono de e-mails.
- **[PyDF](https://github.com/DanielArndt0/pydf):** biblioteca e CLI em Python para processamento de PDFs e exportação de dados. Desenvolvido em colaboração com [Davi Arndt](https://github.com/daviarndt).
- **[Matterbloom](https://github.com/DanielArndt0/matterbloom):** sandbox científico 2D desenvolvido em C++, com simulação de materiais e interações físicas.

### PJDados

O [PJDados](https://pjdados.com.br/) é um produto da NDT digital voltado ao mercado brasileiro. Permite consultar informações empresariais com base nos dados públicos de cadastro de empresas da Receita Federal, além de gerar listas comerciais B2B segmentadas.

Atualmente, o projeto está em manutenção e redesenvolvimento, com relançamento previsto futuramente.

## Pacotes npm

- [@danielarndt0/cnpj-db-loader](https://www.npmjs.com/package/@danielarndt0/cnpj-db-loader): importação de dados públicos de CNPJ da Receita Federal para o PostgreSQL.
- [@ndt-digital/cnpj-db-runner](https://www.npmjs.com/package/@ndt-digital/cnpj-db-runner): agendamento, execução e monitoramento do CNPJ DB Loader.
- [@ndt-digital/seo-indexer](https://www.npmjs.com/package/@ndt-digital/seo-indexer): geração de sitemaps e arquivos de SEO programático.
- [@danielarndt0/brutils-cli](https://www.npmjs.com/package/@danielarndt0/brutils-cli): conjunto de utilitários para desenvolvedores via terminal.

## Ferramentas para Windows

Scripts para personalizar o menu de contexto do Windows 10 e 11, com instalação e remoção por PowerShell.

- **[VS Code Context Menu](https://github.com/DanielArndt0/vscode-context-menu-windows):** adiciona opções para abrir arquivos e pastas diretamente no Visual Studio Code.
- **[CMD Context Menu](https://github.com/DanielArndt0/cmd-context-menu-windows):** permite abrir o Prompt de Comando diretamente na pasta selecionada pelo Explorador de Arquivos.
- **[PowerShell Context Menu](https://github.com/DanielArndt0/powershell-context-menu-windows):** permite abrir o PowerShell diretamente no diretório selecionado.

## Estudos e desenvolvimento

Gosto de estudar conceitos de programação de baixo nível, estruturas de dados, templates e recursos da linguagem C++. Parte desse interesse está no desenvolvimento de bibliotecas pequenas, reutilizáveis e com poucas dependências.

### Bibliotecas C/C++

Desenvolvo bibliotecas C e C++ leves, reutilizáveis e de propósito geral por meio da [CCL (Common C/C++ Libraries)](https://github.com/ccl-libs).

Confira alguns projetos:

| Biblioteca | Descrição |
|---|---|
| [Num](https://github.com/ccl-libs/num) | Wrapper numérico com operadores aritméticos, comparações e conversão para string. |
| [Vector](https://github.com/ccl-libs/vector) | Implementação de array dinâmico com gerenciamento de memória e capacidade. |
| [Duet](https://github.com/ccl-libs/duet) | Implementação leve de pares de valores com suporte a diferentes tipos. |
| [Bitkit](https://github.com/ccl-libs/bitkit) | Utilitários de manipulação de bits em C e C++, incluindo máscaras, deslocamentos e extração de bytes. |

**[Ver todas as bibliotecas →](https://github.com/ccl-libs)**
### Outros projetos

Entre meus projetos de estudo está o [SimpleOS](https://github.com/DanielArndt0/SimpleOS), um sistema experimental desenvolvido em C++ para o microcontrolador ATmega328P, explorando gerenciamento de execução, memória e comunicação com periféricos.

Também desenvolvi projetos em outras plataformas, como o [Talkio](https://github.com/DanielArndt0/Talkio), aplicativo de mensagens em tempo real desenvolvido com Flutter e Firebase.

## Sistemas embarcados

Tenho interesse em eletrônica, microcontroladores e desenvolvimento de firmware. Mantenho projetos com ESP32, PIC e Arduino, incluindo exemplos de comunicação, temporizadores, leitura de periféricos e integração com serviços externos.

- **[ESP32 AWS IoT](https://github.com/DanielArndt0/esp32-aws-iot):** comunicação MQTT segura com AWS IoT Core utilizando certificados X.509.
- **[ESP32 Gemini IoT](https://github.com/DanielArndt0/esp32-gemini-iot):** integração com a API do Google Gemini e display OLED, desenvolvida para meu canal [Lab Embarcado](https://www.youtube.com/@LabEmbarcado).
- **[PIC UART](https://github.com/DanielArndt0/pic-uart):** comunicação serial USART no PIC16F877A.
- **[PIC Timer](https://github.com/DanielArndt0/pic-timer):** utilização do Timer0 e interrupções no PIC16F628A.
- **[PIC Analog Read](https://github.com/DanielArndt0/pic-analog-read):** leitura de entradas analógicas com conversor ADC no PIC16F877A.
- **[PIC EEPROM](https://github.com/DanielArndt0/pic-eeprom):** leitura e escrita na EEPROM dos microcontroladores PIC12F629 e PIC12F675.
- **[PIC Pulse Generator](https://github.com/DanielArndt0/pic-pulse-generator):** gerador de pulsos com PIC16F648A e displays de sete segmentos.
- **[Intervalômetro](https://github.com/DanielArndt0/intervalometro):** controlador para câmeras DSLR com Arduino Nano, potenciômetro e display OLED.
- **[ESP32 SSID Spammer](https://github.com/DanielArndt0/esp32-ssid-spammer):** estudo experimental sobre quadros beacon e comunicação Wi-Fi em ambiente controlado.

## Gists

Mantenho [Gists públicos](https://gist.github.com/DanielArndt0) com scripts, exemplos e soluções para tarefas específicas de desenvolvimento.

Outros projetos estão disponíveis na seção de [repositórios](https://github.com/DanielArndt0?tab=repositories).

## Contato

Estou aberto a oportunidades de emprego, colaborações e contratos para desenvolvimento de software.

[Formulário de contato](https://ndtdigital.com.br/contato) | [LinkedIn](https://www.linkedin.com/in/danielarndt2002/) | [Gravatar](https://gravatar.com/danielarndt0) | [NDT digital.](https://ndtdigital.com.br)

[daniel@ndtdigital.com.br](mailto:daniel@ndtdigital.com.br)
