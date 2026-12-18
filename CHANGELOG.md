# Histórico de versões — Divisor de Telas

## 1.7.0 — 18/12/2026

### Novidades

- **Atualização automática dentro do app:** o botão principal do diálogo agora é **Atualizar agora** (ou **Reiniciar e atualizar** quando a atualização já foi baixada). O app baixa o executável da Release pública do GitHub com barra de progresso, verifica formato PE, hash SHA-256 e versão do arquivo, substitui o próprio EXE automaticamente e reabre já atualizado — sem navegador e sem cópia manual.
- **Download em segundo plano:** na verificação automática de início (1x a cada 24 h), se houver versão nova o app baixa e valida silenciosamente e avisa no status e no ícone de download.
- **Processo auxiliar embutido (`--apply-update`):** o próprio EXE baixado espera o app antigo fechar, troca o arquivo em uso e reabre a nova versão. Se a pasta não permitir substituir o executável, o app atual é mantido e uma mensagem informa onde a nova versão foi baixada; **Página da release** continua disponível como alternativa.
- Limpeza automática dos arquivos temporários em `%LOCALAPPDATA%\DivisorDeTelas\update`; privacidade mantida (só API/asset públicos do GitHub, sem token e sem telemetria).

### Como atualizar

1. Baixe o `DivisorDeTelas.exe` (ou `DivisorDeTelas-v1.7.0.zip`).
2. Feche o app antigo e substitua o executável.
3. Abra o app e use o **ícone de download** na barra lateral ou **Verificar atualizações** na bandeja; nas próximas versões, a atualização será baixada e instalada automaticamente pelo próprio programa.

---

## 1.6.0 — 18/12/2026

### Novidades

- **Apagar divisão segurando na linha:** clique/segure em uma linha divisória no editor translúcido e pressione **Delete** (ou Backspace) para remover a divisão e unir as duas zonas vizinhas; a linha selecionada fica destacada em âmbar.
- **Opção Sobreposição no rodapé (cartão Comportamento):**
  - **Inativa:** ao arrastar uma linha divisória ou uma alça, a zona vizinha acompanha a divisão sem sobrepor nem deixar buracos; mover e criar zonas respeita os espaços livres.
  - **Ativa:** linhas, alças e zonas se movem/redimensionam livremente e podem se sobrepor; **Sobrepor**/`Ctrl+D` ficam disponíveis.
- **Encaixe perfeito nas divisões:** o encaixe por arrasto e por Win+Setas compensa as bordas invisíveis do DWM do Windows 10/11, deixando a janela visível exatamente dentro da zona.
- No layout Personalizado, o botão **Adicionar** divide a zona selecionada ao meio quando não há espaço livre e a sobreposição está inativa.

### Como atualizar

1. Baixe o `DivisorDeTelas.exe` (ou `DivisorDeTelas-v1.6.0.zip`).
2. Feche o app antigo e substitua o executável.
3. Abra o app e use o **ícone de download** na barra lateral ou **Verificar atualizações** na bandeja.

---

## 1.5.0 — 18/12/2026

### Novidades

- **Atualizações pelo GitHub:** verificação de versão no repositório público `DivisorDeTelas-Updates` pela API pública, sem token.
- Ícone de download na barra lateral e item **Verificar atualizações** no menu da bandeja, com notas da versão e botões **Baixar atualização** / **Página da release**.
- Verificação automática silenciosa ao iniciar (máximo 1 vez a cada 24 h), com bolha laranja no ícone quando há versão nova.
- Código-fonte no repositório privado `gfmir100/DivisorDeTelas`; atualizações públicas neste repositório.

### Design e recursos

- Visual lilás/azul com fonte Montserrat, barra lateral roxa em gradiente, cartões arredondados, botões em pílula e prévia em gradiente azul.
- Zonas sobrepostas no layout Personalizado (**Sobrepor** / `Ctrl+D`) e seletor de algoritmo de sobreposição.
- Editor translúcido no monitor com cortes horizontais/verticais, ajuste de linhas e tamanhos (px e %) em tempo real.

### Como atualizar

1. Baixe o `DivisorDeTelas.exe`.
2. Feche o app antigo e substitua o executável.
3. Abra o app e use o **ícone de download** na barra lateral ou **Verificar atualizações** na bandeja.

---

## 1.4.0 — 18/12/2026

- Novo design baseado em referência lilás/azul (Montserrat, barra lateral, cartões arredondados, pílulas).
- Zonas sobrepostas com botão **Sobrepor** / `Ctrl+D` e 4 algoritmos de escolha de zona sobreposta.

## 1.3.0 — 18/12/2026

- Tamanho de cada zona (px e %) em tempo real no editor translúcido no monitor.

## 1.2.0 — 18/12/2026

- Cortes horizontais e verticais no editor translúcido.

## 1.1.0 — 18/12/2026

- Editor translúcido direto no monitor para ajustar divisórias e editar zonas.

## 1.0.0 — 18/12/2026

- Primeira versão: encaixe por arrasto, Win+Setas, editor de layouts, bandeja e layouts em `settings.json`.
