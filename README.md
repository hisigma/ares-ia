<p align="center"><img src="assets/ares.png" alt="Ícone do ARES" width="100"></p>
<h1 align="center">ARES IA</h1>
<p align="center"><strong>IA local e na nuvem em um só app para Windows</strong></p>
<p align="center"><a href="https://github.com/hisigma/ares-ia/releases/latest"><img alt="Baixar para Windows" src="https://img.shields.io/badge/Baixar-Windows-2563eb?logo=github"></a></p>

## DUO · Cerca de 25% menos tokens de entrada em um teste

No modo **API sempre**, o DUO usa um modelo local para enxugar o histórico antes de enviá-lo ao modelo de nuvem escolhido. Ele preserva as mensagens do usuário, os quatro turnos finais e blocos de código delimitados. A resposta continua a cargo do modelo de API.

| Medição no OpenRouter | Contexto completo | Contexto com DUO |
| --- | ---: | ---: |
| Tokens de entrada | 326 | 243 |
| Dados recuperados da conversa | 3 de 3 | 3 de 3 |

A diferença foi de **25,5% nos tokens de entrada** numa conversa sintética com o NVIDIA Nemotron via OpenRouter, em chamadas sem streaming. O percentual varia com o histórico e o modelo. Essa medição cobre tokens de entrada em uma amostra. Qualidade geral das respostas e economia na cobrança total exigem medições adicionais.

## O que o ARES faz

| Recurso | Como usar |
| --- | --- |
| **Local** | Escolha um modelo Ollama na biblioteca e baixe sob demanda. Depois de configurado, use-o para conversar sem recorrer à API de nuvem. |
| **Nuvem** | Cadastre sua chave e selecione um modelo de um provedor como OpenRouter, OpenAI ou NVIDIA. |
| **Provedores personalizados** | Informe a URL base, o protocolo compatível e a autenticação. Se o catálogo estiver indisponível, informe o ID do modelo manualmente. |
| **Arquivos** | Crie documentos e arquivos como PDF, Word, Excel, PowerPoint, ZIP, HTML, JSON e texto. O ARES usa as pastas do Windows para resolver destinos como Área de Trabalho. |
| **Root Mode** | O botão no chat habilita ações no computador. Ele começa desativado. |
| **Discord** | O aplicativo inclui integração de presença para exibir a atividade do ARES no Discord. |

## Instalação

1. Abra [Releases](https://github.com/hisigma/ares-ia/releases/latest) e baixe **ARES-Instalador.exe**.
2. Execute o instalador no Windows x64 e abra o ARES.
3. Para usar IA local, escolha o modelo na **Biblioteca**. Para usar IA na nuvem, cadastre sua própria chave em **Provedores**.
4. No chat, selecione **DUO**, um modelo local e o modelo de nuvem de sua preferência.

O instalador ocupa cerca de 219 MB e vem sem modelos locais pré-baixados. O download inicial de cada modelo precisa de internet. O instalador desta versão é distribuído sem assinatura digital.

## Suporte

Abra uma [issue](https://github.com/hisigma/ares-ia/issues/new) com a versão do ARES, a versão do Windows, o provedor e os passos para reproduzir. Remova chaves de API e dados pessoais do relato.
