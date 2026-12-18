# Divisor de Telas

Clone leve e **offline** do FancyZones (PowerToys) para Windows: organize suas janelas em zonas fixas na tela.

**[⬇ Baixar a versão mais recente](https://github.com/gfmir100/DivisorDeTelas-Updates/releases/latest)**

Este é o repositório **público de atualizações**: aqui ficam as Releases com o executável e o histórico de versões. O código-fonte fica no repositório privado `gfmir100/DivisorDeTelas`.

---

## Download e instalação

1. Abra a página de **Releases** e baixe o `DivisorDeTelas.exe`.
2. Salve em uma pasta de sua preferência e execute. É portátil: não precisa instalar.
3. Requisitos: **Windows 10/11 (64 bits)**.

> Feche o app antes de substituir o EXE por uma versão nova.

---

## Principais funções

- **Encaixe por arrasto:** arraste uma janela e solte sobre uma zona; o overlay translúcido mostra as zonas e os números. A janela é alinhada exatamente à divisão, compensando as bordas invisíveis do Windows.
- **Win+Setas:** move a janela ativa entre zonas (e para o monitor vizinho quando não há mais zona naquela direção).
- **Editor de layouts** com visual moderno lilás/azul: Colunas, Linhas, Grade, Grade com prioridade, Foco, Em branco e Personalizado.
- **Ajustar divisões direto no monitor** (editor translúcido):
  - arraste linhas divisórias para ajustar as zonas vizinhas;
  - **segure/clique em uma linha divisória e pressione Delete** para apagar a divisão e unir as zonas vizinhas;
  - crie **cortes horizontais e verticais** clicando na linha âmbar;
  - veja o **tamanho (px e %)** de cada zona/parte em tempo real;
  - em Personalizado: crie, mova, redimensione pelas alças e remova zonas.
- **Opção Sobreposição (rodapé):** desligada, ao arrastar uma linha/alça a zona vizinha acompanha a divisão (sem sobrepor); ligada, linhas, alças e zonas se movem livremente e podem se sobrepor.
- **Zonas sobrepostas:** com a Sobreposição ativa, o botão **Sobrepor** ou `Ctrl+D` cria uma cópia sobreposta; escolha no rodapé como o encaixe decide entre zonas sobrepostas (Menor zona, Zona do topo, Maior zona, Centro mais próximo).
- **Vários monitores e DPI:** encaixe por monitor, overlay em camadas por pixel.
- **Bandeja:** fechar a janela esconde para a bandeja; menu com Abrir editor, Verificar atualizações, Encaixe ativo e Sair.
- **Atalho do editor:** `Win+Shift+D` (outras opções configuráveis no rodapé).
- **Sem telemetria:** funciona offline; a única conexão opcional é a verificação de atualizações neste repositório público.

---

## Atualizações

- **Manual:** clique no **ícone de download** na barra lateral ou use **Verificar atualizações** no menu da bandeja.
- **Automática:** ao iniciar, no máximo 1 vez a cada 24 h. Se houver versão nova, o ícone de download mostra uma bolha laranja e o status avisa.
- O app consulta a última Release neste repositório público pela API do GitHub, mostra as notas da versão e abre o download da nova versão no navegador.
- Para desligar a verificação automática: `"CheckUpdatesOnStartup": false` em `%LOCALAPPDATA%\DivisorDeTelas\settings.json`.

---

## Dados

- Configurações e layouts: `%LOCALAPPDATA%\DivisorDeTelas\settings.json`.
- Nenhum dado pessoal é enviado a servidor nenhum.
