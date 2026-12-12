# ARES IA 2.0.0 para Windows x64

Baixe **ARES-Instalador.exe** em Assets. O instalador inclui o aplicativo e o backend. Os modelos locais e o Ollama são baixados sob demanda.

## Novidades

- **Projetos** reúne conversas e instruções editáveis. A memória é armazenada no dispositivo e incluída nos pedidos do chat comum do projeto, inclusive ao usar uma API externa.
- **Arena** envia um pedido independente a dois modelos, mostra as respostas lado a lado e permite continuar a conversa com a opção escolhida. Cada provedor pode cobrar sua chamada. Fechar a janela da Arena deixa as chamadas em andamento.
- **DUO Automático** usa o tamanho do histórico e o texto do pedido para escolher entre Economia, Qualidade e redução de contexto. No Root, usa redução de contexto.
- **Consumo** distingue tokens informados e estimados, indica respostas sem preço e converte o custo informado em reais pela cotação inserida pelo usuário. Os valores cobrem chat e Arena.
- **Chat** aceita até cinco imagens ou arquivos de texto por vez ao arrastar para a caixa de mensagem.
- **Biblioteca** permite comparar até três modelos por parâmetros disponíveis, memória estimada e velocidade estimada.
- **Ferramentas** oferece busca na conversa, impressão, opção de salvar como PDF pela impressora do Windows e consulta manual de versões no GitHub.
- **Ouvir** usa uma voz local em português quando disponível no sistema.
- **Root Mode** mostra uma prévia antes de criar arquivos e pastas em pedidos simples reconhecidos pelo ARES. Outras tarefas continuam seguindo as permissões do agente.

O instalador é distribuído sem assinatura digital. O arquivo SHA256SUMS.txt contém o hash do instalador.
