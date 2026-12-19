# Divisor de Telas

Clone leve e **offline** do FancyZones para Windows: organize suas janelas em zonas fixas na tela.

**[⬇ Baixar a versão mais recente](https://github.com/gfmir100/DivisorDeTelas-Updates/releases/latest)**

Este é o repositório **público de atualizações**: aqui ficam as Releases com o executável e o histórico de versões. O código-fonte fica no repositório privado `gfmir100/DivisorDeTelas`.

---

## Download e instalação

1. Abra a página de **Releases** e baixe o `DivisorDeTelas.exe`.
2. Salve em uma pasta de sua preferência e execute. É portátil: não precisa instalar.
3. Requisitos: **Windows 10/11 (64 bits)**.

> Nas próximas versões, o próprio app baixa, valida e instala a atualização automaticamente, sem precisar substituir o arquivo manualmente.

---

## Principais funções

- **Encaixe por arrasto com Shift:** segure **Shift** ao arrastar uma janela para aparecer o overlay translúcido com as zonas e números; solte sobre uma zona para encaixar exatamente nela. Sem Shift a janela não é encaixada e fica onde foi solta; a opção **Encaixar arrastando somente com Shift** (padrão: ligada) controla esse comportamento. A janela é alinhada exatamente à divisão, compensando as bordas invisíveis do Windows.
- **Win+Setas:** encaixa a janela ativa nas zonas (e atravessa para o monitor vizinho quando não há mais zona naquela direção), independentemente de Shift.
- **Editor de layouts** com visual moderno lilás/azul: Colunas, Linhas, Grade, Grade com prioridade, Foco, Em branco e Personalizado.
- **Ajustar divisões direto no monitor** (editor translúcido adaptado à resolução e ao DPI do monitor, com divisões e cliques 1:1 com a tela):
  - arraste linhas divisórias para ajustar as zonas vizinhas;
  - **segure/clique em uma linha divisória e pressione Delete** para apagar a divisão e unir as zonas vizinhas;
  - crie **cortes horizontais e verticais** clicando na linha âmbar;
  - veja o **tamanho (px e %)** de cada zona/parte em tempo real;
  - em Personalizado: crie, mova, redimensione pelas alças e remova zonas.
- **Barra lateral com ações rotuladas:** **Novo** (cria layout), **Ajustar** (abre o editor no monitor), **Testar** (prévia das zonas em tela cheia por alguns segundos), **Sobre** e **Atualizar** (com bolha quando há versão nova).
- **Opção Sobreposição (rodapé):** desligada, ao arrastar uma linha/alça a zona vizinha acompanha a divisão (sem sobrepor); ligada, linhas, alças e zonas se movem livremente e podem se sobrepor.
- **Zonas sobrepostas:** com a Sobreposição ativa, o botão **Sobrepor** ou `Ctrl+D` cria uma cópia sobreposta; escolha no rodapé como o encaixe decide entre zonas sobrepostas (Menor zona, Zona do topo, Maior zona, Centro mais próximo).
- **Vários monitores e DPI:** encaixe por monitor, overlay em camadas por pixel.
- **Bandeja:** fechar a janela esconde para a bandeja; menu com Abrir editor, Verificar atualizações, Encaixe ativo e Sair.
- **Atalho do editor:** `Win+Shift+D` (outras opções configuráveis no rodapé).
- **Sem telemetria:** funciona offline; a única conexão opcional é a verificação e o download de atualizações deste repositório público.

---

## Atualizações

- **Automática e direta pelo app (padrão):** ao iniciar, no máximo 1 vez a cada 24 h (ou ao clicar no **ícone de download**/em **Verificar atualizações** na bandeja), o app consulta a última Release, baixa o executável internamente, valida formato PE, hash SHA-256 e versão, substitui o próprio EXE e **reinicia sozinho já atualizado** — sem abrir navegador, sem visitar site e sem baixar nada manualmente.
- **Confirmação opcional:** a opção **Instalar atualizações automaticamente** no rodapé (padrão: ligada; `"AutoInstallUpdates": false` desliga) permite escolher entre instalar/reiniciar sozinho ou confirmar pelo diálogo interno com **Atualizar agora** / **Reiniciar e atualizar**.
- **Manual:** o diálogo interno mostra as notas da versão e instala tudo dentro do próprio app.
- O app consulta a última Release pela API pública do GitHub e baixa apenas o asset deste repositório público, sem token e sem enviar dados pessoais.
- Para desligar a verificação automática: `"CheckUpdatesOnStartup": false` em `%LOCALAPPDATA%\DivisorDeTelas\settings.json`.

---

## Dados

- Configurações e layouts: `%LOCALAPPDATA%\DivisorDeTelas\settings.json`.
- Nenhum dado pessoal é enviado a servidor nenhum.
