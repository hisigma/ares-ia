<p align="center"><img src="assets/ares.png" alt="Ícone do ARES" width="100"></p>
<h1 align="center">ARES IA</h1>
<p align="center"><strong>IA local e na nuvem em um só app para Windows</strong></p>
<p align="center"><a href="https://github.com/hisigma/ares-ia/releases/latest"><img alt="Baixar para Windows" src="https://img.shields.io/badge/Baixar-Windows-2563eb?logo=github"></a></p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=uQPn4x6DNlo">
    <img src="assets/tutorial-ares.jpg" alt="Tutorial do ARES IA no YouTube" width="480">
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=uQPn4x6DNlo"><strong>▶ Assistir ao tutorial do ARES IA no YouTube</strong></a>
</p>


<p align="center">
<a href="#instalação">Instalação</a> ·
<a href="#modelos-locais">Modelos locais</a> ·
<a href="#como-usar-o-duo">DUO</a> ·
<a href="#provedores-de-nuvem">Provedores</a> ·
<a href="#comunidade">Code Nexus</a>
</p>
## DUO · Cerca de 25% menos tokens de entrada em um teste

No modo **Economia** da versão 2.1, o DUO usa um modelo local para enxugar o histórico antes de enviá-lo ao modelo de nuvem escolhido. A compactação do histórico preserva os quatro turnos finais e blocos de código delimitados. A resposta continua a cargo do modelo de API.

| Medição no OpenRouter | Contexto completo | Contexto com DUO |
| --- | ---: | ---: |
| Tokens de entrada | 326 | 243 |
| Dados recuperados da conversa | 3 de 3 | 3 de 3 |

No teste anterior com o modo API sempre, a diferença foi de **25,5% nos tokens de entrada** numa conversa sintética com o NVIDIA Nemotron via OpenRouter, em chamadas sem streaming. O percentual varia com o histórico e o modelo. Essa medição cobre tokens de entrada em uma amostra. Qualidade geral das respostas e economia na cobrança total exigem medições adicionais.

### DUO Intelligence

**Exemplo ilustrativo com dados fictícios** para visualizar a economia ao longo de 30 dias.

```text
DUO Intelligence                     Últimos 30 dias

Tokens de entrada poupados                  284.520
Economia estimada                         US$ 12,84
Solicitações resolvidas localmente              342
Redução média de contexto                     27,8%

█████████████████░░░░░░░░  68% do orçamento disponível
```

Na versão 2.0, abra **Consumo** para acompanhar a sessão, o dia e o mês. O painel mostra tokens informados e estimados, a estimativa de tokens poupados pelo DUO e os custos que os provedores reportaram.

## Novidades da versão 2.0

| Onde encontrar | Como usar |
| --- | --- |
| **Projetos** | Dê um nome ao projeto, escreva preferências e marque a opção de mover a conversa atual, se desejar. Novas conversas iniciadas dentro do projeto herdam essas instruções. |
| **Anexos** | Arraste até cinco arquivos para a caixa de mensagem. O limite por arquivo é de 5 MB para imagens e 512 KB para texto. Revise os anexos antes de enviar. |
| **Arena** | Selecione dois modelos e digite um pedido. Compare as respostas e o tempo de cada chamada. Clique em **Continuar no chat** para abrir uma conversa com a resposta escolhida. |
| **Consumo** | Veja os totais da sessão, do dia e do mês. Informe a cotação do dólar para converter em reais os valores enviados pelas APIs. |
| **Biblioteca → Comparar** | Selecione até três modelos e confira a memória e a velocidade estimadas para o hardware. |
| **Ferramentas** | Pesquise na conversa atual, abra a impressão do Windows ou consulte a versão mais recente publicada no GitHub. |
| **Ouvir** | Use uma voz local em português para ler a resposta. Para interromper, abra **Ferramentas → Parar leitura**. |

**Memória e privacidade.** As instruções ficam salvas neste dispositivo. O chat comum do projeto inclui essas instruções em cada envio, inclusive para a nuvem. Para apagá-las, limpe o campo e salve. Ao excluir um projeto, suas conversas continuam disponíveis em **Todas as conversas**.

**Custos.** A Arena envia o pedido aos dois modelos sem incluir o histórico. As duas chamadas podem gerar cobrança e continuam se a janela for fechada. O painel soma os custos disponíveis do chat e da Arena e sinaliza as respostas sem preço. Consulte a fatura do provedor para obter o total cobrado.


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

## Modelos locais

O ARES usa o Ollama para executar modelos no computador. No Windows 10 ou 11 de 64 bits, o primeiro uso local começa pela **Biblioteca**.

1. Abra **Biblioteca** e escolha um modelo. Confira o tamanho do download e o indicador de compatibilidade com seu PC.
2. Clique em **Baixar**. Se o Ollama ainda estiver ausente, confirme a instalação quando o ARES solicitar. O instalador do ARES baixa o runtime e os modelos sob demanda.
3. Aguarde o modelo aparecer em **Instalados**. Volte ao chat, selecione **Local** e escolha o modelo baixado.
4. Envie um pedido de teste, como “Resuma este parágrafo em três frases”. A primeira resposta pode demorar enquanto o modelo é carregado.

| Modelo na biblioteca | Quando experimentar |
| --- | --- |
| Qwen2.5 0.5B · qwen2.5:0.5b | Testes rápidos, respostas curtas e tarefas com poucas instruções. |
| Qwen3.5 0.8B · qwen3.5:0.8b | Conversas simples em computadores com menos memória disponível. |
| Qwen3.5 2B · qwen3.5:2b | Resumos curtos, rascunhos e perguntas sobre trechos de código. |
| Qwen3.5 4B · qwen3.5:4b | Ponto de partida para tarefas mais variadas, inclusive como modelo local no DUO. |
| Llama 3.2 3B · llama3.2:3b | Alternativa para comparar reescrita, resumo e conversa. |
| Qwen2.5 7B · qwen2.5:7b | Experimente se houver memória livre e você quiser comparar respostas a pedidos com mais instruções. |

O tamanho do download é espaço em disco. A memória em uso também depende da quantização, do tamanho do contexto e do hardware. Se o modelo estiver lento ou falhar ao carregar, experimente uma variante menor ou uma conversa mais curta. Após o download, a inferência local pode rodar sem internet e dispensa chave de API de nuvem.

### Modelos locais de maior porte

A Biblioteca também reúne modelos para tarefas que exigem mais capacidade de raciocínio, programação ou análise de imagens. Procure pela tag exata na Biblioteca. Os tamanhos abaixo são **estimativas do catálogo do ARES** e podem variar com a variante e a quantização. Confira o tamanho apresentado antes de baixar.

| Modelo | Espaço estimado | Quando experimentar |
| --- | ---: | --- |
| deepseek-r1:671b | ~436 GB | Raciocínio em várias etapas, problemas matemáticos e planejamento. [DeepSeek-R1 no Ollama](https://ollama.com/library/deepseek-r1) |
| qwen3-coder:480b | ~312 GB | Programação, revisão de código e tarefas com contexto amplo. [Qwen3-Coder no Ollama](https://ollama.com/library/qwen3-coder) |
| llama3.1:405b | ~263 GB | Instruções de propósito geral, síntese de texto e conversas longas. [Llama 3.1 no Ollama](https://ollama.com/library/llama3.1) |
| qwen3.5:122b | ~81 GB | Raciocínio, código e análise multimodal em clientes com suporte a imagens. [Qwen3.5 no Ollama](https://ollama.com/library/qwen3.5) |
| gpt-oss:120b | ~65 GB | Raciocínio e programação em uma estação com bastante memória. [GPT-OSS no Ollama](https://ollama.com/library/gpt-oss) |
| deepseek-r1:70b | ~46 GB | Uma variante da família DeepSeek-R1 para comparar em tarefas de raciocínio. [DeepSeek-R1 no Ollama](https://ollama.com/library/deepseek-r1) |
| qwen3.5:35b | ~22 GB | Alternativa intermediária para comparar em tarefas de código e raciocínio. [Qwen3.5 no Ollama](https://ollama.com/library/qwen3.5) |
| qwen3-coder:30b | ~20 GB | Alternativa da família Qwen3-Coder para programação com menor espaço em disco. [Qwen3-Coder no Ollama](https://ollama.com/library/qwen3-coder) |

Os modelos de centenas de bilhões de parâmetros são voltados a estações ou servidores com muita memória. Além do espaço em disco, reserve RAM e/ou VRAM para os pesos e para o contexto. Quanto mais longa a conversa, maior pode ser o consumo de memória. A Biblioteca mostra uma estimativa de compatibilidade. Vale começar com um contexto curto e aumentar aos poucos.


## Como usar o DUO

1. Baixe um modelo pela **Biblioteca** e cadastre um provedor em **Provedores**.
2. No chat, selecione **DUO**, escolha o modelo local e o modelo de API.
3. Escolha como os modelos dividem o trabalho.

| Modo DUO | O que acontece |
| --- | --- |
| **Economia** | A API responde. O DUO reduz repetições e consulta o modelo local quando há trechos que precisam de avaliação. Uma conversa curta pode seguir integralmente para a API. |
| **Prompt** | A IA local estrutura o pedido e sugere critérios de qualidade. A API recebe o pedido preparado, que pode ficar maior. Expanda **Ver prompt enviado** para conferir. |

No **Root**, o modo Prompt usa o modelo local para selecionar critérios de resposta predefinidos. As instruções originais continuam definindo o escopo. Ações simples de criação reconhecidas diretamente pelo ARES podem ser resolvidas no próprio PC. Anexos seguem sem preparação do DUO.

Se a preparação local falhar, a chamada à API é interrompida. Confira o modelo selecionado e o Ollama. A indicação de tokens poupados é uma estimativa baseada nos caracteres removidos.

Para comparar consumo, use a mesma conversa e o mesmo modelo de nuvem com e sem DUO. Compare os tokens de entrada reportados pelo provedor nas duas chamadas.

### Modo Prompt na prática

1. Selecione a API e o modelo de nuvem no topo do chat.
2. Ative **DUO**, escolha um modelo local baixado e selecione **Prompt**.
3. Envie o pedido. O modelo local prepara orientações para a resposta, preservando o pedido original. A API usa o texto preparado para responder.
4. Abra **Ver prompt enviado** na resposta para conferir as orientações acrescentadas.

![Modo Prompt com Qwen2.5 Coder local e NVIDIA Nemotron via OpenRouter. A captura mostra as orientações enviadas à API e o resultado.](assets/prompt.png)

A captura mostra o Qwen2.5 Coder 1.5B preparando as orientações com o Root ativo e o NVIDIA Nemotron respondendo via OpenRouter. A execução foi concluída em 102 segundos. O caminho local foi ocultado na imagem.

Na versão **2.1.1**, o indicador acima da caixa de mensagem mostra a etapa atual e o tempo decorrido enquanto o Qwen prepara o prompt, a API processa o pedido ou o Root executa uma ação.


## Provedores de nuvem

1. Em **Provedores**, clique em **Adicionar provedor** e escolha um preset, como **NVIDIA**, ou preencha uma conexão personalizada.
2. Cadastre sua própria chave. Para um provedor personalizado, confira a URL base, o protocolo e o cabeçalho de autenticação exigidos.
3. Busque os modelos. Se o serviço não oferecer catálogo, informe o ID exato do modelo manualmente.
4. Selecione o modelo no chat em **Nuvem** ou como modelo de API do **DUO**.

Conexões personalizadas dependem dos protocolos aceitos pelo ARES, como OpenAI Chat Completions e OpenAI Responses. A API de nuvem recebe o conteúdo usado para gerar a resposta e aplica seus próprios limites, permissões e preços.

## Arquivos e ações locais

Em pedidos simples reconhecidos pelo ARES, confira a prévia do destino e do conteúdo antes de confirmar a criação. Outras ações seguem as permissões do agente.

O **Root Mode** fica no chat e começa desativado. Ao habilitá-lo para trabalhar com arquivos, indique o nome, o formato, o conteúdo e a pasta de destino. Confira o resultado na lista de ações do chat e abra o arquivo criado.

- “Crie um arquivo chamado boas-vindas.pdf na minha Área de Trabalho com o texto Bem-vindo ao ARES.”
- “Crie em Documentos uma planilha tarefas.xlsx com as colunas Tarefa e Status e duas linhas de exemplo.”
- “Crie um ZIP em Downloads com um texto de apresentação.”

O **Monitor** ajuda a conferir a disponibilidade e a latência dos provedores quando um modelo não responde. A integração de presença do Discord pode exibir a atividade do ARES com o cliente Discord aberto.


## Suporte

Abra uma [issue](https://github.com/hisigma/ares-ia/issues/new) com a versão do ARES, a versão do Windows, o provedor e os passos para reproduzir. Remova chaves de API e dados pessoais do relato.

## Comunidade

<p align="center">
  <a href="https://discord.gg/codenexus">
    <img src="assets/code-nexus-discord.svg" alt="Entrar no Discord do Code Nexus" width="380">
  </a>
</p>

Compartilhe suas configurações do ARES, descubra modelos locais e troque experiências com a comunidade.

## Star History

[![Histórico de estrelas do ARES IA](https://api.star-history.com/svg?repos=hisigma/ares-ia&type=Date)](https://www.star-history.com/#hisigma/ares-ia&Date)
