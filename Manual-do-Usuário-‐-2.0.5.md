# 📘 Manual do Usuário e Guia Operacional — ECD para Web (Versão 2.0.5b)

**Conversor, Validador e Plataforma de Auditoria Fisco-Contábil para Escrituração Contábil Digital (SPED Contábil — Leiaute 9 / ADE Cofis nº 01/2026)**

> [!IMPORTANT]
> **Arquitetura 100% Local, Sigilo Fiscal e Cadeia de Custódia**
> O aplicativo **ECD para Web** é distribuído em arquivo HTML único, sem dependências externas e executado integralmente na memória do navegador (*client-side*). Nenhum arquivo da ECD é enviado a servidores externos, garantindo estrita aderência ao **sigilo fiscal (art. 198 do Código Tributário Nacional)** e à **LGPD (Lei nº 13.709/2018)**. Cada arquivo carregado recebe automaticamente o **Hash SHA-1 da Escrituração (padrão SPED/Recibo)** e a assinatura criptográfica **SHA-256 do arquivo completo** para fins de cadeia de custódia.

---

## ⚖️ Aviso Institucional (Disclosure)

* **DISCLOSURE:** Este aplicativo foi desenvolvido como instrumento didático para uso exclusivo dos alunos que participam dos treinamentos de Auditoria Contábil oferecidos pela **Alcântara Educacional** e ministrados pelo **Professor Alexandre Alcântara**.
* **COMENTÁRIOS E SUGESTÕES:** Comentários e sugestões para melhoria do aplicativo devem ser encaminhados diretamente ao Professor Alexandre Alcântara, por meio dos canais divulgados em sala de aula.
* **VERSÕES ATUALIZADAS:** Este aplicativo passa por atualizações constantes, distribuídas por meio do Ambiente Virtual de Aprendizagem (AVA) da Alcântara Educacional aos alunos que participaram dos treinamentos.
* **RECOMENDAÇÃO:** Por se tratar de uma ferramenta de caráter didático — concebida para acompanhar a metodologia apresentada em aula —, não é recomendável sua redistribuição a pessoas que não participaram dos treinamentos.

---

## 📑 Sumário

1. [Apresentação, Requisitos e Segurança](#1-apresentação-requisitos-e-segurança)
2. [Barra Superior, Identificação e Navegação Rápida](#2-barra-superior-identificação-e-navegação-rápida)
3. [Importação da ECD e Índice Geral](#3-importação-da-ecd-e-índice-geral)
4. [Resumo & Auditoria (Integridade SPED)](#4-resumo--auditoria-integridade-sped)
5. [Escrituração Contábil e Consultas Analíticas](#5-escrituração-contábil-e-consultas-analíticas)
6. [Demonstrações Contábeis (Bloco J) e Participantes](#6-demonstrações-contábeis-bloco-j-e-participantes)
7. [Auditoria Fisco-Contábil — TAACs](#7-auditoria-fisco-contábil--taacs)
8. [Visão Analítica & Papéis de Trabalho](#8-visão-analítica--papéis-de-trabalho)
9. [Exportações e Checklist Consolidado de Prints](#9-exportações-e-checklist-consolidado-de-prints)
10. [Perguntas Frequentes (FAQ) e Glossário Técnico SPED / TAAC](#10-perguntas-frequentes-faq-e-glossário-técnico-sped--taac)

---

### 📋 Ficha Técnica

| Atributo | Especificação |
| :--- | :--- |
| **Aplicativo** | ECD para Web — Versão `2.0.5b` (arquivo único HTML) |
| **Normativo SPED** | Manual de Orientação do Leiaute 9 da ECD (ADE Cofis nº 01/2026) |
| **Forma de Escrituração Aceita** | Tipo `G` — Livro Diário Geral Completo (Registro `I010`) |
| **Codificação de Leitura** | `windows-1252` (ANSI) com fallback `ISO-8859-1` / `UTF-8` |
| **Integridade e Custódia** | Hash `SHA-1` (SPED/Recibo até `|9999|`) e Hash `SHA-256` (arquivo completo) |
| **Exportações Nativas** | PDF 1.4 (`WinAnsi`), CSV (`UTF-8` com BOM) e Excel completo (`.xlsx`) |
| **Público-Alvo** | Auditores Fiscais, Peritos Contábeis, Auditores Independentes e Contadores |

> [!TIP]
> **Como inserir capturas de tela nesta Wiki:** Ao longo deste documento, blocos de dica indicam exatamente qual tela capturar (`PRINT 01` a `PRINT 26`). Para exibir a imagem no GitHub Wiki, basta enviar os arquivos para a pasta `images/` do repositório da Wiki e descomentar a linha `![PRINT XX](...)` correspondente.

---

## 1. Apresentação, Requisitos e Segurança

### 1.1 Visão Geral e Arquitetura
O **ECD para Web — Versão 2.0.5b** é um aplicativo web autocontido desenvolvido para leitura, validação estrutural, visualização analítica e auditoria fisco-contábil de arquivos da Escrituração Contábil Digital (ECD — SPED Contábil) no Leiaute 9. Por operar em arquivo HTML único, basta abrir o arquivo diretamente em um navegador moderno (**Google Chrome** ou **Microsoft Edge** recomendados) — inclusive em estações de trabalho desconectadas da internet.

### 1.2 Requisitos Técnicos e Restrição de Escopo
* **Formatos de entrada:** arquivos texto nos formatos `.txt` ou `.ecd` gerados segundo o Leiaute 9 do SPED Contábil.
* **Forma de escrituração obrigatória (Registro `I010`):** o sistema aceita exclusivamente o **Tipo G (Livro Diário Geral Completo)**. Escriturações dos tipos `R` (Resumida), `A` (Auxiliar), `B` (Balancetes Diários) ou `Z` (Outros) são rejeitadas automaticamente na abertura com aviso detalhado.
* **Processamento em lotes:** a leitura é executada em blocos de 20.000 linhas com barra de progresso em tempo real, evitando travamentos mesmo em ECDs volumosas com centenas de milhares de partidas.
* **Volatilidade dos dados:** todos os registros ficam residentes apenas na memória RAM da aba do navegador. Ao fechar ou recarregar a página, os dados contábeis e os campos de identificação são descartados automaticamente.

### 1.3 Hashes Criptográficos (`SHA-1` SPED/Recibo e `SHA-256`) e Assinatura Digital
Antes de iniciar a leitura linha a linha, o aplicativo calcula automaticamente dois códigos hash (utilizando Web Crypto API com fallback interno em JavaScript puro para execução offline via `file://`):
1. **Hash da Escrituração (`SHA-1` — 40 caracteres):** localiza o byte exato onde termina a linha do registro `|9999|` (incluindo sua quebra de linha final), despreza eventual bloco de assinatura digital posterior e calcula o `SHA-1` sobre o conteúdo da escrituração — permitindo conferência direta com o **Recibo de Entrega da ECD** (e campos `COD_HASH_SUB` / `C040`).
2. **Cadeia de Custódia (`SHA-256` — 64 caracteres):** calculado sobre 100% dos bytes do arquivo bruto (incluindo eventual assinatura digital), exibido na aba *Resumo & Auditoria*, impresso no cabeçalho da primeira página de todos os PDFs e salvo nas sessões JSON de Papéis de Trabalho.

Caso o arquivo contenha bloco de assinatura digital após o registro `9999`, o leitor detecta automaticamente a presença da assinatura e desconsidera esses bytes excedentes na contagem física do `9999`, evitando falsos alertas de truncamento.

---

## 2. Barra Superior, Identificação e Navegação Rápida

A barra superior fixa permanece visível durante toda a navegação e concentra os controles globais da sessão:

| Controle / Botão | Funcionalidade |
| :--- | :--- |
| **`Proc. \| Aud.`** | Abre o modal *Identificação do Trabalho* para informar o número do Processo/Laudo/OS e o nome/CRC do Responsável Técnico ou Auditor. Os dados são impressos no rodapé de todos os relatórios PDF. |
| **`📁 Escolher pasta`** | Usa a *File System Access API* (Chrome/Edge) para vincular uma pasta local do computador. Quando definida, todos os PDFs, CSVs, RTFs, JSONs e planilhas Excel são gravados diretamente nela. |
| **Selo de Status** | Indica se há uma ECD carregada (`✓ ECD carregada`) ou se o sistema aguarda importação. |
| **`⚡ Ctrl+K`** | Abre a Paleta de Comandos e Busca Global (também acessível pelo atalho `Ctrl+K` no teclado). |
| **`Limpar`** | Descarta a ECD atual da memória após confirmação em modal, mantendo os dados de identificação da sessão. |
| **`🔒 Privacidade`** | Exibe o Termo Completo de Privacidade, Segurança, Sigilo Fiscal (art. 198 do CTN) e LGPD. |
| **`📊 Exportar Excel`** | Aparece após a carga da ECD e gera uma pasta de trabalho `.xlsx` completa com múltiplas abas formatadas. |
| **`📂 Importar`** | Retorna diretamente para a aba de seleção de arquivo. |

> [!TIP]
> **📷 PRINT 01 — Cabeçalho Global e Modal de Identificação do Trabalho**
> * **O que printar:** Barra superior completa com uma ECD carregada e o modal *Identificação do Trabalho* aberto e preenchido.
> * **Destaque sugerido:** Chips `Proc. | Aud.` e `📁 Pasta` no cabeçalho e a prévia do rodapé no modal.
> <!-- ![PRINT 01 - Cabeçalho e Identificação](images/print-01-cabecalho-identificacao.png) -->

### 2.1 Paleta de Comandos e Busca Global (`Ctrl+K`)
Pressionando `Ctrl+K` (ou clicando em **`⚡ Ctrl+K`**), o auditor acessa uma caixa de busca instantânea que permite:
* **Saltar para qualquer aba:** digite parte do nome da aba (ex.: `Benford`, `Bloco J`, `Razão`) e pressione `Enter`.
* **Abrir Ficha de Lançamento (`I200`):** digite o número exato de um lançamento para abrir sua ficha completa instantaneamente.
* **Abrir Razão de conta analítica:** digite o código ou parte da descrição de qualquer conta analítica para ir direto ao Razão Contábil filtrado nela.
* **Atalho `Esc`:** fecha imediatamente a paleta ou qualquer janela modal aberta.

> [!TIP]
> **📷 PRINT 02 — Paleta de Comandos (`Ctrl+K`)**
> * **O que printar:** Pressione `Ctrl+K` com uma ECD carregada e digite um termo que retorne abas e contas (ex.: `caixa`).
> * **Destaque sugerido:** Etiquetas `Aba`, `I200` e `Conta` à direita dos resultados.
> <!-- ![PRINT 02 - Paleta Ctrl+K](images/print-02-paleta-ctrl-k.png) -->

---

## 3. Importação da ECD e Índice Geral

### 3.1 Aba `📥 Importar ECD`
Tela inicial do sistema. Permite definir previamente a pasta de destino das exportações e carregar o arquivo da ECD clicando em **Procurar Arquivo (.txt / .ecd)** ou arrastando e soltando o arquivo sobre a área tracejada.

Abaixo da área de carga, dois painéis de referência exibem a tabela de **Formas de Escrituração do registro `I010`** (destacando o Tipo `G` como aceito) e o **catálogo completo de registros SPED processados** (Blocos `0`, `C`, `I`, `J` e `9`). Ao concluir a leitura, o modal **IMPORTAÇÃO CONCLUÍDA** resume lançamentos `I200`, partidas `I250`, tempo de processamento, resultado da conferência `9900`/`9990`/`9999` e eventuais alertas estruturais.

> [!TIP]
> **📷 PRINT 03 — Tela de Importação da ECD**
> * **O que printar:** Aba `📥 Importar ECD` exibindo faixa de pasta, área de arrastar/soltar e os dois quadros inferiores.
> * **Destaque sugerido:** Opcionalmente, inclua um recorte do modal verde `✓ IMPORTAÇÃO CONCLUÍDA`.
> <!-- ![PRINT 03 - Tela de Importação](images/print-03-importacao.png) -->

### 3.2 Aba `📑 Índice Geral`
Painel central de navegação após a importação. Exibe no topo o banner verde de confirmação com Nome Empresarial, Arquivo, CNPJ e Período da Escrituração (Registro `0000`), seguido de **11 cartões interativos** com contadores resumidos que levam diretamente a cada módulo do aplicativo.

> [!TIP]
> **📷 PRINT 04 — Índice Geral (Painel de Cartões)**
> * **O que printar:** Aba `📑 Índice Geral` completa após a carga da ECD.
> * **Destaque sugerido:** Cartões de *Auditoria Fisco-Contábil* (borda âmbar) e *Visão Analítica & Papéis de Trabalho* (borda verde-petróleo).
> <!-- ![PRINT 04 - Índice Geral](images/print-04-indice-geral.png) -->

---

## 4. Resumo & Auditoria (Integridade SPED)

A aba **`📊 Resumo & Auditoria`** executa a auditoria preliminar de integridade técnica do arquivo SPED antes das análises substantivas, com exportação dedicada em CSV e PDF.

### 4.1 Cartões de KPIs e Validação Estrutural
* **KPIs de topo:** Resultado da Conferência (*Íntegro*, *Tolerado*, *Divergente* ou *Não declarado*), total de lançamentos `I200` (destacando encerramento tipo `E`), total de partidas `I250` lidas versus declaradas no `9900`, total de linhas físicas e tempo de processamento.
* **Validação Estrutural (não bloqueante):** verifica registros obrigatórios (`0000`, `I010`, `9990`, `9999`), validade real de calendário das datas, compatibilidade do número do livro entre `I030` e `J900`, quantidade mínima de campos por registro e fechamento físico do `9999`. Divergências geram avisos sem impedir a consulta.

### 4.2 Conferência contra Totalizadores (`9900` / `9990` / `9999`)
* **`9900` — Por tipo de registro:** confronta cada registro declarado com o total lido, aplicando tolerância de $\pm 1$ unidade (convenção entre sistemas contábeis) e destacando divergências em vermelho.
* **`9990` — Bloco 9:** confronto exato (sem tolerância) das linhas do Bloco 9.
* **`9999` — Total do arquivo:** confronto exato do total de linhas físicas do arquivo (desconsiderando eventual bloco de assinatura digital pós-`9999`).

> [!TIP]
> **📷 PRINT 05 — Resumo & Auditoria (KPIs e Conferência 9900 / 9990 / 9999)**
> * **O que printar:** Parte superior da aba `📊 Resumo & Auditoria` com os 5 KPIs, Validação Estrutural e os três cartões de conferência.
> <!-- ![PRINT 05 - Resumo e Conferência](images/print-05-resumo-conferencia.png) -->

### 4.3 Resumo da Escrituração, Hashes (`SHA-1` e `SHA-256`) e Continuidade (Bloco C / `I157`)
* **Resumo da Escrituração:** consolida metadados do Registro `0000` (finalidade original/substituta, porte, SCP, moeda funcional, mudança de plano de contas, plano referencial), Termo de Abertura `I030`, **Hash da Escrituração (`SHA-1` — SPED/Recibo)** com botão *Copiar*, **Cadeia de Custódia (`SHA-256`)** com botão *Copiar*, selo de Assinatura Digital pós-`9999` e Identificação do Trabalho.
* **Continuidade de Saldos (`C040`/`C150`/`C155` ou `I157` $\times$ `I155`):** confronta automaticamente o saldo final do período anterior recuperado com o saldo inicial do primeiro período `I155` atual, acusando qualquer quebra de continuidade.
* **Controle Mensal das Partidas e Contagem por Bloco:** tabela mensal com partidas `I250`, estimativa de páginas Excel (limite técnico de 1.048.575 linhas por aba), fechamento contra o `9900`, botão *Ver partidas* por mês e selos de contagem de todos os registros SPED lidos.

> [!TIP]
> **📷 PRINT 06 — Resumo da Escrituração, SHA-1 / SHA-256 e Continuidade de Saldos**
> * **O que printar:** Quadro *Resumo da Escrituração* (exibindo `Hash da Escrituração (SHA-1 — SPED/Recibo)` acima de `Cadeia de Custódia (SHA-256)`), painel de Continuidade e Controle Mensal.
> <!-- ![PRINT 06 - Resumo Hashes e Continuidade](images/print-06-resumo-hashes-continuidade.png) -->

---

## 5. Escrituração Contábil e Consultas Analíticas

### 5.1 Contas e Saldos (`⚖️ Contas e Saldos`)
Apresenta o Balancete completo (contas sintéticas em **negrito** e analíticas em fonte regular) com Saldo Inicial, Débitos, Créditos, Saldo Final, natureza (`D`/`C`) e código referencial (`COD_CTA_REF`).
* **Busca global instantânea:** atua sobre 100% da lista de contas (não apenas sobre as linhas paginadas na tela), destacando o trecho encontrado.
* **Filtros combinados de Mês e Período:** chips para mês específico (`JAN` a `DEZ`), trimestres, semestres e alternância entre **Ano Completo (Antes do Encerramento)** e **Ano Completo (Após Encerramento)** (incorporando lançamentos tipo `E` e reflexos `I355`).
* **Conferência automática de fechamento:** barra de equilíbrio patrimonial (Ativo $\times$ Passivo+PL $\times$ Resultado e resíduo).

> [!TIP]
> **📷 PRINT 07 — Contas e Saldos (Balancete)**
> * **O que printar:** Aba `⚖️ Contas e Saldos` com chips de Mês/Período, barra verde de equilíbrio e primeiras linhas da tabela.
> <!-- ![PRINT 07 - Contas e Saldos](images/print-07-contas-saldos.png) -->

### 5.2 Razão Contábil (`📖 Razão Contábil`)
Gera o extrato cronológico analítico de qualquer conta com movimento no período.
* **Filtros e integridade do saldo:** seletores de Conta Analítica, Mês e Período, além de busca textual (lançamento, histórico, centro de custo, `NUM_ARQ` ou valor). Mesmo quando a busca oculta linhas, o saldo acumulado continua sendo calculado sobre 100% da movimentação real da conta.
* **Alerta `I155` $\times$ `I250`:** se o saldo final apurado pelas partidas divergir do registro `I155` em mais de R$ 0,01, uma faixa amarela de alerta aparece automaticamente acima dos KPIs.
* **Integração direta:** clique no número de qualquer lançamento para abrir a *Ficha de Lançamento* (`I200`) ou clique em **`📝 + Achado`** para enviar a referência direto aos Papéis de Trabalho.

> [!TIP]
> **📷 PRINT 08 — Razão Contábil Analítico**
> * **O que printar:** Aba `📖 Razão Contábil` com uma conta relevante selecionada (ex.: Caixa ou Bancos), exibindo os 4 KPIs e o extrato cronológico.
> <!-- ![PRINT 08 - Razão Contábil](images/print-08-razao.png) -->

### 5.3 Plano de Contas (`📁 Plano de Contas — I050 / I051`)
Exibe a estrutura completa do Plano de Contas (inclusive contas sem movimento) correlacionada ao Plano Referencial (`I051`), com legenda de `IND_CTA` (`S` = Sintética, `A` = Analítica) e `COD_NAT` (`01` a `09`), busca textual, filtro por tipo de conta e exportação em CSV e PDF.

> [!TIP]
> **📷 PRINT 09 — Plano de Contas (`I050` / `I051`)**
> * **O que printar:** Aba `📁 Plano de Contas` mostrando legenda, barra de busca, filtro de tipo e coluna `COD_CTA_REF (I051)`.
> <!-- ![PRINT 09 - Plano de Contas](images/print-09-plano-contas.png) -->

### 5.4 Centros de Custos (`I100`) e Históricos Padrão (`I075`)
As abas **`🏢 Centros de Custos`** e **`📝 Históricos Padrão`** listam as tabelas auxiliares cadastradas na ECD (`I100` e `I075`), utilizadas na composição do histórico completo das partidas e segmentações gerenciais, com exportação em CSV e PDF.

### 5.5 Livro Diário (`📒 Livro Diário — I200/I250`) e Ficha de Lançamento
Permite auditar as partidas contábeis do Livro Diário com paginação sob demanda (lotes de 5.000 linhas), chips de filtro mensal, busca textual global e consulta direta por número.
* **Abrir lançamento por número:** aceita o número com ou sem zeros à esquerda; se houver lançamentos repetidos (ex.: numeração reiniciada por mês), abre um modal de seleção.
* **Ficha de Lançamento Contábil (Modal `I200`):** acessível clicando em qualquer número de lançamento (no Diário, no Razão ou nas TAACs). Exibe dois cartões superiores (*Dados da ECD — `0000`* e *Dados do Lançamento — `I200`*) e a tabela completa de partidas com selos circulares `D`/`C`, participante e conta referencial, além dos botões **`📝 + Achado`** e **`Gerar PDF`**.

> [!TIP]
> **📷 PRINT 10 — Livro Diário (`I200`/`I250`)**
> * **O que printar:** Aba `📒 Livro Diário` mostrando o campo *Abrir lançamento por número*, barra de busca, chips de meses e grade de partidas.
> <!-- ![PRINT 10 - Livro Diário](images/print-10-livro-diario.png) -->

> [!TIP]
> **📷 PRINT 11 — Modal: Ficha de Lançamento Contábil**
> * **O que printar:** Janela modal *Ficha de Lançamento Contábil* aberta em um lançamento com múltiplas partidas, incluindo os botões do rodapé.
> <!-- ![PRINT 11 - Ficha de Lançamento](images/print-11-ficha-lancamento.png) -->

---

## 6. Demonstrações Contábeis (Bloco J) e Participantes

### 6.1 Aba `🏛️ Demonstrações (Bloco J)`
Organiza todas as demonstrações e termos do Bloco J, com seletor no topo para alternar entre diferentes períodos/demonstrações declarados no registro `J005` (*Individual* ou *Consolidada*) e exportação em CSV e PDF:
* **`⚖️ Balanço Patrimonial (J100)`:** estrutura indentada por nível de aglutinação, legenda de `TIPO` (`T` = Totalizador, `D` = Detalhe) e `GRUPO` (`A` = Ativo, `P` = Passivo e PL), saldos inicial/final, variação absoluta (R$) e percentual (%), nota explicativa e selo automático de equilíbrio (`✓ Ativo = Passivo+PL`).
* **`📈 DRE (J150)`:** ordenada por `NU_ORDEM`, legenda `T`/`D` e `GRP` (`R` = Receita, `D` = Despesa), comparativo Período Anterior $\times$ Período Atual e variação percentual.
* **`📊 DLPA / DMPL (J210 / J215)`:** contas de lucros/prejuízos acumulados ou mutações do patrimônio líquido com detalhamento dos fatos contábeis (`J215`).
* **`✍️ Signatários & Auditores (J930 / J932 / J935)`:** responsáveis pela assinatura da ECD (nome, CPF/CNPJ, qualificação, CRC/UF, certidão CRC, contato e selo de Responsável Legal), signatários de substituição (`J932`) e auditores independentes/CVM (`J935`).
* **`📎 Anexos RTF & Termos (I030 / J900 / J800 / J801)`:** confronto lado a lado dos Termos de Abertura (`I030`) e Encerramento (`J900`) e listagem de documentos anexados em RTF (Notas Explicativas, DFC, DVA, DRA, Parecer dos Auditores, Termo de Verificação `J801`) com botão **`⬇️ Baixar .RTF`**.

> [!TIP]
> **📷 PRINT 12 — Bloco J: Balanço Patrimonial (`J100`) ou DRE (`J150`)**
> * **O que printar:** Sub-aba Balanço Patrimonial (`J100`) com o seletor `J005`, selo verde `✓ Ativo = Passivo+PL` e linhas hierárquicas com variação.
> <!-- ![PRINT 12 - Bloco J Balanço](images/print-12-bloco-j-bp.png) -->

> [!TIP]
> **📷 PRINT 13 — Bloco J: Signatários (`J930`) ou Anexos RTF (`J800`/`J801`)**
> * **O que printar:** Sub-aba *Signatários & Auditores* ou *Anexos RTF & Termos* (exibindo `I030` $\times$ `J900` e botões `⬇️ Baixar .RTF`).
> <!-- ![PRINT 13 - Bloco J Signatários/Anexos](images/print-13-bloco-j-signatarios.png) -->

### 6.2 Aba `🤝 Participantes (0150 / 0180)`
Lista o cadastro de participantes (`0150`) e seus relacionamentos societários/fiscais (`0180` — controladoras, controladas, coligadas, vinculadas, etc.).
* **Alerta de Paraíso Fiscal:** selo de atenção automático caso exista participante com código de relacionamento `11` (*País com tributação favorecida — Art. 24 da Lei nº 9.430/96*).
* **Cruzamento com o Diário:** contabiliza quantas partidas `I250` referenciam cada participante e oferece o botão **`Ver partidas`**, aplicando o filtro automaticamente no Livro Diário.

> [!TIP]
> **📷 PRINT 14 — Participantes e Partes Relacionadas (`0150`/`0180`)**
> * **O que printar:** Aba `🤝 Participantes` com os selos de relacionamento `0180`, contagem de partidas e botão `Ver partidas`.
> <!-- ![PRINT 14 - Participantes](images/print-14-participantes.png) -->

---

## 7. Auditoria Fisco-Contábil — TAACs

A aba **`🔎 Auditoria Fisco-Contábil (TAACs)`** concentra seis testes substantivos automatizados (*Técnicas de Auditoria Assistidas por Computador*) executados sobre 100% da população contábil, todos com exportação dedicada em CSV e PDF.

### 7.1 Partidas Dobradas (`⚖️ I200 × I250`)
Valida 100% dos lançamentos `I200`, verificando se a soma dos débitos equivale à soma dos créditos e ao valor global declarado (`VL_LCTO`), além de apontar cabeçalhos `I200` sem partidas `I250`.

> [!TIP]
> **📷 PRINT 15 — TAAC: Partidas Dobradas (`I200` $\times$ `I250`)**
> * **O que printar:** Sub-aba `⚖️ Partidas Dobradas` exibindo os 4 KPIs e o resultado na tabela.
> <!-- ![PRINT 15 - TAAC Partidas Dobradas](images/print-15-taac-dobradas.png) -->

### 7.2 Conciliação em Lote (`🔄 I155 × I250`)
Confronta em massa todos os pares Conta $\times$ Período (`I150`), comparando Débitos e Créditos do `I155` contra o somatório real do `I250` e validando a equação $\text{Saldo Inicial} + \text{Débitos} - \text{Créditos} = \text{Saldo Final}$. O botão **`Razão`** em cada linha abre o extrato da conta com um clique.

> [!TIP]
> **📷 PRINT 16 — TAAC: Conciliação em Lote (`I155` $\times$ `I250`)**
> * **O que printar:** Sub-aba `🔄 Conciliação em Lote` com os 3 KPIs e o checkbox *Exibir apenas divergências*.
> <!-- ![PRINT 16 - TAAC Conciliação](images/print-16-taac-conciliacao.png) -->

### 7.3 Estouro de Caixa (`💸 Seleção Manual, Recomposição Mensal e Resumo Consolidado`)
Módulo voltado à auditoria fiscal de omissão de receitas / suprimentos não comprovados (estouro de caixa), operando em duas etapas para eliminar falsos positivos com contas bancárias:
1. **Etapa 1 — Seleção manual obrigatória:** ao carregar a ECD, o teste não roda automaticamente. O sistema identifica o subgrupo *Disponibilidades* dentro do *Ativo Circulante* e lista exclusivamente contas analíticas com nomenclatura de Caixa e similares (*Caixa, Caixa Geral, Fundo Fixo, Caixa Pequeno, Tesouraria, Numerário*), excluindo Bancos, C/C, CDB e Aplicações. Há filtro de busca rápida e opção *Expandir para Ativo Circulante*.
2. **Etapa 2 — Processamento, Recomposição Diária e Resumo Mensal Consolidado:** após marcar as contas e clicar em **`▶ Processar Estouro de Caixa`**, o aplicativo exibe:
   * **Movimentação diária por mês:** dentro do mês, eventual saldo credor (negativo) passa para o dia seguinte; no último dia do mês, se permanecer credor, **não passa para o mês seguinte**, que inicia zerado em `R$ 0,00` (destaque vermelho e selo `Próx. mês = R$ 0,00`).
   * **Resumo Mensal da Movimentação — Conta Caixa (Todos os Meses):** exibido ao final da recomposição diária (na tela, no **PDF** e no **CSV**), trazendo uma linha para cada mês (`MÊS/ANO`, `CONTA`, `DIAS C/ MOV.`, `SALDO INICIAL`, `DÉBITOS DO MÊS`, `CRÉDITOS DO MÊS`, `SALDO FINAL` e **`OBSERVAÇÃO`**), linha de `TOTAL` e destaque **`Saldo Credor`** na coluna *OBSERVAÇÃO* nos meses em que houve estouro — preservando todos os meses mesmo quando o filtro *Exibir apenas meses com estouro* está ativo no detalhamento diário.

> [!TIP]
> **📷 PRINT 17 — TAAC Estouro de Caixa: Etapa 1 (Seleção Manual)**
> * **O que printar:** Sub-aba `💸 Estouro de Caixa` antes de processar, mostrando os checkboxes filtrados sem contas bancárias e o botão `▶ Processar Estouro de Caixa`.
> <!-- ![PRINT 17 - Estouro Caixa Etapa 1](images/print-17-estouro-caixa-selecao.png) -->

> [!TIP]
> **📷 PRINT 18 — TAAC Estouro de Caixa: Etapa 2 (Recomposição e Resumo Mensal)**
> * **O que printar:** Após processar, capture a recomposição mensal e o quadro inferior **Resumo Mensal da Movimentação — Conta Caixa (Todos os Meses)** destacando a coluna `OBSERVAÇÃO` com `Saldo Credor`.
> <!-- ![PRINT 18 - Estouro Caixa Etapa 2](images/print-18-estouro-caixa-recomposicao.png) -->

### 7.4 Matriz de Contrapartidas (`🔀 D × C`)
Selecione qualquer conta analítica para visualizar todas as contas que atuaram em contrapartida nos lançamentos `I200` (filtrável por *Ambos*, quando *Debitada* ou quando *Creditada*). Exibe quantidade de lançamentos, valor total, participação percentual e botão **`Razão`**. Em lançamentos de **4ª fórmula** (múltiplos débitos e múltiplos créditos no mesmo `I200`), realiza alocação proporcional automática e exibe o selo **`4ªF`**.

> [!TIP]
> **📷 PRINT 19 — TAAC: Matriz de Contrapartidas (`D × C`)**
> * **O que printar:** Sub-aba `🔀 Matriz de Contrapartidas` com uma conta relevante selecionada, exibindo ranking de contrapartidas e eventual selo `4ªF`.
> <!-- ![PRINT 19 - Matriz de Contrapartidas](images/print-19-contrapartidas.png) -->

### 7.5 Anomalias & Materialidade (`🚨`)
Rastreia 100% das partidas `I250` em seis categorias, com campo configurável para **Limite de Materialidade** (padrão `R$ 50.000,00`):
1. **Finais de semana:** sábados ou domingos.
2. **Fora do período do Registro `0000`:** datas fora de `DT_INI`–`DT_FIN`.
3. **Extemporâneos (Tipo `X`):** `IND_LCTO = X`.
4. **Possíveis duplicidades:** mesma Data, Conta, `D`/`C` e Valor exato.
5. **Valores redondos relevantes:** múltiplos de `R$ 1.000,00` com valor $\ge \text{R\$ } 10.000,00$.
6. **Acima do limite de materialidade:** valor $\ge$ corte definido pelo auditor.

> [!TIP]
> **📷 PRINT 20 — TAAC: Anomalias & Materialidade**
> * **O que printar:** Sub-aba `🚨 Anomalias & Materialidade` com campo de Materialidade, seletor de categorias, 4 KPIs e lista com links clicáveis.
> <!-- ![PRINT 20 - Anomalias e Materialidade](images/print-20-anomalias.png) -->

### 7.6 Lei de Benford+ (`📊 1º e 2º Dígitos + Raio-X + Integração PT`)
Evolução forense da análise estatística da Lei de Benford segundo critérios de Mark Nigrini:
* **Dois modos de teste:** `1º Dígito` ($1$ a $9$) e `2 Primeiros Dígitos` ($10$ a $99$ — padrão Nigrini para detecção de fracionamento abaixo de alçadas), com cálculo de **MAD**, **Qui-Quadrado ($\chi^2$)** e **Z-Score** com correção de continuidade.
* **Filtros de isolamento de ruído:** Base (*Todas*, *Débitos*, *Créditos*), Natureza (`01` a `04`), Valor Mínimo (atalho *Ignorar valores < R$ 100,00*), exclusão de encerramento (`IND_LCTO = E`, padrão) e filtro *apenas desvios relevantes* ($Z \ge 1,96$).
* **Painel Raio-X por Dígito:** clicar em uma linha ou em **`🔎 Raio-X`** abre *Top Contas Contábeis do Dígito* e *Valores Mais Repetidos (Moda)*.
* **Integração com Diário e PT:** **`📒 Ver partidas no Diário`** filtra exatamente o dígito/conta/valor no Livro Diário com barra de retorno rápido; **`📝 + Achado`** envia o diagnóstico pré-preenchido aos Papéis de Trabalho.

> [!TIP]
> **📷 PRINT 21 — TAAC: Lei de Benford+ (Filtros, KPIs e Tabela Comparativa)**
> * **O que printar:** Parte superior da sub-aba `📊 Lei de Benford+` com controles 1D/2D, filtros de ruído, 4 KPIs e barras comparativas.
> <!-- ![PRINT 21 - Benford Tabela](images/print-21-benford-tabela.png) -->

> [!TIP]
> **📷 PRINT 22 — TAAC: Lei de Benford+ (Painel Raio-X Aberto)**
> * **O que printar:** Painel azul inferior aberto em um dígito em alerta, exibindo *Top Contas* e *Valores Mais Repetidos (Moda)*.
> <!-- ![PRINT 22 - Benford Raio-X](images/print-22-benford-raiox.png) -->

---

## 8. Visão Analítica & Papéis de Trabalho

### 8.1 Painel & Gráficos (`📊`)
Exibe 4 KPIs patrimoniais e de resultado (*Ativo Total*, *Passivo Exigível*, *Patrimônio Líquido* e *Receita/Resultado Líquido*) e dois gráficos vetoriais **SVG 100% locais e clicáveis**:
* **Evolução Mensal (`JAN`–`DEZ`):** alterna entre *Qtd. de Partidas (`I250`)* e *Volume Movimentado (Débitos R$)*. Clicar em uma barra abre o Livro Diário daquele mês.
* **Top 10 Contas Analíticas por Volume:** filtrável por natureza; clicar em uma barra abre o Razão Contábil da conta.

> [!TIP]
> **📷 PRINT 23 — Visão Analítica: Painel & Gráficos SVG**
> * **O que printar:** Sub-aba `📊 Painel & Gráficos` com os 4 KPIs e os dois gráficos SVG lado a lado.
> <!-- ![PRINT 23 - Painel e Gráficos](images/print-23-painel-graficos.png) -->

### 8.2 Indicadores Financeiros (`📐`)
Apura automaticamente **10 índices econômico-financeiros** (prioritariamente do Bloco J, com fallback para o Balancete), exibindo fórmula, base de cálculo exata, índice e interpretação técnica:

| Categoria | Indicadores Calculados |
| :--- | :--- |
| **Liquidez** | Liquidez Corrente (`LC`), Liquidez Seca (`LS`), Liquidez Imediata (`LI`) e Liquidez Geral (`LG`) |
| **Estrutura de Capital** | Endividamento Geral (`EG`), Composição do Endividamento (`CE`) e Imobilização do Patrimônio Líquido |
| **Rentabilidade** | Margem Líquida, Retorno sobre o Ativo (`ROA`) e Retorno sobre o Patrimônio Líquido (`ROE`) |

> [!TIP]
> **📷 PRINT 24 — Visão Analítica: Indicadores Financeiros**
> * **O que printar:** Sub-aba `📐 Indicadores Financeiros` com a tabela completa e a faixa indicando a fonte utilizada.
> <!-- ![PRINT 24 - Indicadores Financeiros](images/print-24-indicadores.png) -->

### 8.3 Evolução Mensal — 12 Meses (`📅`)
Matriz horizontal $\text{Conta} \times \text{JAN..DEZ}$ para análise de sazonalidade e variações abruptas. Permite alternar a métrica (*Saldo Final `I155`*, *Movimento Líquido `D - C`*, *Débitos* ou *Créditos*), filtrar por natureza/texto e destacar automaticamente **picos/outliers** (células sombreadas em âmbar quando o mês superar em mais de 100% a média mensal da conta).

> [!TIP]
> **📷 PRINT 25 — Visão Analítica: Matriz de Evolução Mensal (12 Meses)**
> * **O que printar:** Sub-aba `📅 Evolução Mensal` com o checkbox *Destacar picos (>100% da média)* marcado.
> <!-- ![PRINT 25 - Evolução Mensal](images/print-25-evolucao-mensal.png) -->

### 8.4 Papéis de Trabalho — Achados & Notas (`📝`)
Ambiente integrado para documentar os pontos de atenção da auditoria:
* **Registro e edição direta:** classifique por Risco (*Alto*, *Médio*, *Informativo*, *Regular*), Referência, Título, Descrição & Evidência e Recomendação. Clique no texto azul do título ou em **`✏️`** para editar um registro sem duplicá-lo.
* **Integração bidirecional:** recebe achados pré-preenchidos do Razão, da Ficha de Lançamento (`I200`) e do Benford+, com botão de retorno rápido para as TAACs.
* **Persistência local (`.json`):** **`💾 Salvar Sessão (.json)`** e **`📂 Carregar Sessão (.json)`** salvam/restauram os achados, a identificação do trabalho e o hash `SHA-256` da ECD no disco local.

> [!TIP]
> **📷 PRINT 26 — Papéis de Trabalho: Formulário, Edição e Lista de Achados**
> * **O que printar:** Sub-aba `📝 Papéis de Trabalho` com 2 ou 3 achados registrados (preferencialmente um em edição exibindo `✏️ Editando registro`).
> <!-- ![PRINT 26 - Papéis de Trabalho](images/print-26-papeis-trabalho.png) -->

---

## 9. Exportações e Checklist Consolidado de Prints

### 9.1 Exportações Nativas
* **Relatórios PDF (Motor PDF 1.4 Nativo):** gerados byte a byte no navegador em codificação `WinAnsi`, com orientação Retrato ou Paisagem ajustada, `SHA-256` na primeira página e rodapé padronizado (Processo/OS, Auditor, paginação e `ECD para Web - Versão 2.0.5`).
* **Arquivos CSV:** `UTF-8` com BOM e separador ponto e vírgula (`;`), prontos para abertura direta no Excel em português.
* **Excel Completo (`📊 Exportar Excel`):** gera um único `.xlsx` com abas organizadas para Índice, Resumo, Conferência, Validação, Contas e Saldos, Plano de Contas, Centros de Custos, Históricos, Bloco J, Participantes, TAACs, Indicadores, Papéis de Trabalho e partidas `I250` particionadas por mês.

### 9.2 Checklist Consolidado de Prints

| Código | Tela / Módulo | Arquivo Sugerido na Wiki |
| :---: | :--- | :--- |
| `PRINT 01` | Cabeçalho Global e Modal de Identificação do Trabalho | `images/print-01-cabecalho-identificacao.png` |
| `PRINT 02` | Paleta de Comandos (`Ctrl+K`) | `images/print-02-paleta-ctrl-k.png` |
| `PRINT 03` | Tela de Importação da ECD | `images/print-03-importacao.png` |
| `PRINT 04` | Índice Geral (Painel de Cartões) | `images/print-04-indice-geral.png` |
| `PRINT 05` | Resumo & Auditoria — KPIs e Conferência `9900`/`9990`/`9999` | `images/print-05-resumo-conferencia.png` |
| `PRINT 06` | Resumo da Escrituração, `SHA-1` / `SHA-256` e Continuidade | `images/print-06-resumo-hashes-continuidade.png` |
| `PRINT 07` | Contas e Saldos (Balancete) | `images/print-07-contas-saldos.png` |
| `PRINT 08` | Razão Contábil Analítico | `images/print-08-razao.png` |
| `PRINT 09` | Plano de Contas (`I050` / `I051`) | `images/print-09-plano-contas.png` |
| `PRINT 10` | Livro Diário (`I200`/`I250`) | `images/print-10-livro-diario.png` |
| `PRINT 11` | Modal — Ficha de Lançamento Contábil | `images/print-11-ficha-lancamento.png` |
| `PRINT 12` | Bloco J — Balanço Patrimonial (`J100`) ou DRE (`J150`) | `images/print-12-bloco-j-bp.png` |
| `PRINT 13` | Bloco J — Signatários (`J930`) ou Anexos RTF (`J800`/`J801`) | `images/print-13-bloco-j-signatarios.png` |
| `PRINT 14` | Participantes e Partes Relacionadas (`0150`/`0180`) | `images/print-14-participantes.png` |
| `PRINT 15` | TAAC — Partidas Dobradas (`I200` $\times$ `I250`) | `images/print-15-taac-dobradas.png` |
| `PRINT 16` | TAAC — Conciliação em Lote (`I155` $\times$ `I250`) | `images/print-16-taac-conciliacao.png` |
| `PRINT 17` | TAAC Estouro de Caixa — Etapa 1 (Seleção Manual) | `images/print-17-estouro-caixa-selecao.png` |
| `PRINT 18` | TAAC Estouro de Caixa — Etapa 2 (Recomposição e Resumo Mensal) | `images/print-18-estouro-caixa-recomposicao.png` |
| `PRINT 19` | TAAC — Matriz de Contrapartidas (`D × C`) | `images/print-19-contrapartidas.png` |
| `PRINT 20` | TAAC — Anomalias & Materialidade | `images/print-20-anomalias.png` |
| `PRINT 21` | TAAC — Lei de Benford+ (Filtros, KPIs e Tabela) | `images/print-21-benford-tabela.png` |
| `PRINT 22` | TAAC — Lei de Benford+ (Painel Raio-X Aberto) | `images/print-22-benford-raiox.png` |
| `PRINT 23` | Visão Analítica — Painel & Gráficos SVG | `images/print-23-painel-graficos.png` |
| `PRINT 24` | Visão Analítica — Indicadores Financeiros | `images/print-24-indicadores.png` |
| `PRINT 25` | Visão Analítica — Matriz de Evolução Mensal (12 Meses) | `images/print-25-evolucao-mensal.png` |
| `PRINT 26` | Papéis de Trabalho — Formulário, Edição e Lista de Achados | `images/print-26-papeis-trabalho.png` |

---

## 10. Perguntas Frequentes (FAQ) e Glossário Técnico SPED / TAAC

### 10.1 Perguntas Frequentes (FAQ)

<details>
<summary><strong>P1. Os dados da ECD são enviados para a internet ou armazenados em algum servidor?</strong></summary>

Não. O aplicativo é um arquivo HTML único executado 100% na memória RAM do navegador (*client-side*), sem chamadas de API externas, funcionando inclusive desconectado da internet. Ao fechar ou recarregar a aba, todos os dados são descartados automaticamente, preservando o sigilo fiscal (art. 198 do CTN) e a LGPD.
</details>

<details>
<summary><strong>P2. Qual a diferença entre o Hash SHA-1 (SPED/Recibo) e o Hash SHA-256 exibidos no Resumo da Escrituração?</strong></summary>

O **SHA-1 (40 caracteres)** é calculado exatamente até o final da linha do registro `|9999|` (desprezando eventual bloco de assinatura digital posterior), reproduzindo o código hash oficial constante no **Recibo de Entrega da ECD**. Já o **SHA-256 (64 caracteres)** é calculado sobre 100% dos bytes do arquivo bruto (incluindo a assinatura digital) para fins de **cadeia de custódia** na auditoria.
</details>

<details>
<summary><strong>P3. Por que o aplicativo recusou minha ECD na importação citando o Registro I010?</strong></summary>

O sistema aceita exclusivamente escriturações cuja forma no Registro `I010` seja **Tipo G (Livro Diário Geral Completo)**. Arquivos dos tipos `R`, `A`, `B` ou `Z` não contêm a integralidade analítica das partidas exigida pelos testes de auditoria e são bloqueados preventivamente.
</details>

<details>
<summary><strong>P4. A assinatura digital no final do arquivo causa erro na conferência do registro 9999?</strong></summary>

Não. Ao localizar o registro `9999`, o leitor encerra a contagem física de linhas da escrituração e identifica automaticamente o bloco de assinatura digital posterior, exibindo o selo `✓ Assinatura Digital Presente (pós-9999)` sem distorcer a conferência.
</details>

<details>
<summary><strong>P5. Por que o registro 9900 admite tolerância de ±1 unidade e os registros 9990 e 9999 não?</strong></summary>

Por convenção entre alguns sistemas contábeis na geração do `9900`, pode ocorrer diferença de $1$ unidade na contagem do próprio `9900` ou de blocos específicos. Por isso, o `9900` aplica tolerância de $\pm 1$ unidade (*Tolerado*), enquanto `9990` e `9999` exigem conferência exata.
</details>

<details>
<summary><strong>P6. Qual a diferença entre "Antes do Encerramento" e "Após Encerramento" em Contas e Saldos?</strong></summary>

Em **Antes do Encerramento**, o balancete considera apenas lançamentos normais, mantendo abertos os saldos das contas de resultado. Em **Após Encerramento**, incorpora os lançamentos tipo `E` (ou `I355`), zerando as contas de resultado e transferindo o lucro ou prejuízo para o Patrimônio Líquido.
</details>

<details>
<summary><strong>P7. Por que o Estouro de Caixa exige seleção manual de contas e zera o saldo credor na virada do mês?</strong></summary>

A seleção manual evita falsos positivos com contas bancárias ou aplicações que contenham a palavra "Caixa" no nome (ex.: *Caixa Econômica Federal*). Já o zeramento na virada do mês segue a regra técnica fiscal: dentro do mês, saldo credor passa para o dia seguinte; no último dia do mês, se permanecer credor, não é transportado para o mês subsequente, evitando que o estouro de um mês contamine o mês seguinte. Ao final do relatório, o **Resumo Mensal** consolida todos os meses e destaca `"Saldo Credor"` na coluna *OBSERVAÇÃO*.
</details>

<details>
<summary><strong>P8. A Lei de Benford+ apontou "Não Conformidade". Isso significa fraude automaticamente?</strong></summary>

Não. A Lei de Benford é um teste estatístico de triagem (indício), não prova isolada. Valores tabelados ou repetitivos (tarifas bancárias, mensalidades, depreciações) frequentemente geram picos. Utilize os filtros de isolamento de ruído e clique em **`🔎 Raio-X`** no dígito em alerta para distinguir ruído operacional de indícios reais.
</details>

<details>
<summary><strong>P9. Quando usar o modo "2 Primeiros Dígitos (10 a 99)" no Benford+?</strong></summary>

Sempre que a amostra tiver volume suficiente (recomendado $\ge 300$ partidas) e você quiser detectar pontos exatos de anomalia, como picos em `49`, `98` ou `99` associados a fracionamento abaixo de alçadas.
</details>

<details>
<summary><strong>P10. Como salvar meus Papéis de Trabalho para continuar em outro dia?</strong></summary>

Acesse `📈 Visão Analítica & PT > 📝 Papéis de Trabalho` e clique em **`💾 Salvar Sessão (.json)`**. Ao retomar a auditoria, carregue a ECD e importe o arquivo via **`📂 Carregar Sessão (.json)`**.
</details>

<details>
<summary><strong>P11. O botão "📁 Escolher pasta" não funcionou no meu navegador. O que fazer?</strong></summary>

Esse recurso utiliza a *File System Access API*, suportada no Google Chrome e Microsoft Edge desktop. Em navegadores sem suporte (como Firefox ou Safari), o aplicativo funciona normalmente salvando na pasta padrão de Downloads.
</details>

<details>
<summary><strong>P12. O aplicativo substitui o PVA da Receita Federal?</strong></summary>

Não. O ECD para Web é uma ferramenta didática e de apoio à auditoria fisco-contábil, não substituindo a validação oficial, assinatura digital nem transmissão pelo PVA do SPED Contábil.
</details>

---

### 10.2 Glossário de Registros e Termos SPED Contábil (Leiaute 9)

| Registro / Campo | Descrição e Papel no Aplicativo |
| :--- | :--- |
| **`0000`** | Abertura do Arquivo Digital e Identificação da entidade (CNPJ, Nome, Período `DT_INI`/`DT_FIN`, finalidade original/substituta, porte, SCP, moeda funcional e plano referencial). |
| **`0150` / `0180`** | Cadastro de Participantes (`0150`) e Códigos de Relacionamento (`0180`) — inclui alerta para países com tributação favorecida (código `11`). |
| **Bloco `C` (`C040`/`C150`/`C155`)** | Informações Recuperadas da ECD Anterior, usadas para confrontar a continuidade de saldos contra o `I155` atual. |
| **`I010`** | Identificação da Escrituração Contábil (`IND_ESC = G` para Diário Geral Completo; `COD_VER_LC = 9.00`). |
| **`I030`** | Termo de Abertura do Livro Diário (número de ordem, natureza, NIRE, arquivamento e encerramento do exercício). |
| **`I050` / `I051`** | Plano de Contas da entidade (`I050`) e mapeamento ao Plano Referencial da RFB (`I051` — `COD_CTA_REF`). |
| **`I075` / `I100`** | Tabelas auxiliares de Históricos Padronizados (`I075`) e Centros de Custos (`I100`). |
| **`I150` / `I155` / `I157`** | Saldos Periódicos (`I150`/`I155`) e Transferência de Saldos de Plano de Contas Anterior (`I157`). |
| **`I200` / `I250`** | Lançamento Contábil (`I200`: `N` Normal, `E` Encerramento, `X` Extemporâneo) e Partidas Contábeis (`I250`). |
| **`I350` / `I355`** | Saldo das Contas de Resultado Antes do Encerramento (fonte alternativa na visão *Após Encerramento*). |
| **`J005` / `J100` / `J150`** | Cabeçalho das Demonstrações (`J005`), Balanço Patrimonial (`J100`) e DRE (`J150`). |
| **`J210` / `J215`** | DLPA / DMPL (`J210`) e detalhamento dos fatos contábeis (`J215`). |
| **`J800` / `J801`** | Outras Informações em RTF (`J800` — Notas Explicativas, DFC, DVA, DRA, Parecer) e Termo de Verificação de Substituição (`J801`). |
| **`J900` / `J930` / `J932` / `J935`** | Termo de Encerramento (`J900`), Signatários (`J930`), Signatários de Substituição (`J932`) e Auditores Independentes (`J935`). |
| **`9900` / `9990` / `9999`** | Totalizadores do arquivo: por tipo de registro (`9900`), Bloco 9 (`9990`) e total físico de linhas (`9999`). |
| **`COD_NAT` (`I050`)** | `01` Ativo • `02` Passivo • `03` Patrimônio Líquido • `04` Resultado • `05` Compensação • `09` Outras. |
| **`IND_CTA` (`I050`)** | `S` = Sintética (grupo totalizador) • `A` = Analítica (recebe lançamentos). |
| **`IND_COD_AGL` (`J100`/`J150`)** | `T` = Totalizador (linha sintética) • `D` = Detalhe (linha analítica). |

---

### 10.3 Glossário de Auditoria Fisco-Contábil e Estatística (TAACs)

| Termo / Conceito | Significado e Aplicação Prática |
| :--- | :--- |
| **TAAC** | *Técnicas de Auditoria Assistidas por Computador* — rotinas automatizadas aplicadas sobre 100% da população contábil. |
| **SHA-1 (SPED/Recibo)** | Hash criptográfico de 40 caracteres hexadecimais calculado sobre o conteúdo da ECD até o fim do registro `|9999|`, correspondente ao identificador do Recibo de Entrega. |
| **SHA-256 (Custódia)** | Hash criptográfico de 64 caracteres hexadecimais calculado sobre 100% dos bytes do arquivo bruto para garantir integridade probatória. |
| **Partidas Dobradas** | Princípio segundo o qual, em todo lançamento `I200`, a soma dos débitos deve igualar a soma dos créditos e o valor global `VL_LCTO`. |
| **4ª Fórmula** | Lançamento com múltiplos débitos e múltiplos créditos no mesmo `I200`, tratado por alocação proporcional na Matriz de Contrapartidas (selo `4ªF`). |
| **Estouro de Caixa** | Saldo credor (negativo) em conta de Caixa (Disponibilidades), fisicamente impossível em numerário e indício clássico de omissão de receitas ou suprimentos não comprovados. |
| **Lei de Benford** | Distribuição logarítmica $P(d) = \log_{10}\left(1 + \frac{1}{d}\right)$ observada em conjuntos numéricos naturais e financeiros (ex.: dígito $1 \approx 30,10\%$, dígito $9 \approx 4,58\%$). |
| **MAD (Nigrini)** | *Mean Absolute Deviation* — média das diferenças absolutas entre proporção observada e esperada. Limiares (1D): $\le 0,0060$ Estreita, $\le 0,0120$ Aceitável, $\le 0,0150$ Marginal, $> 0,0150$ Não Conformidade. Limiares (2D): $\le 0,0012$ / $0,0018$ / $0,0022$. |
| **Z-Score (Benford+)** | Estatística padronizada com correção de continuidade por dígito: $Z \ge 1,96$ indica alerta (95% de confiança) e $Z \ge 2,58$ indica desvio crítico (99% de confiança). |
| **Qui-Quadrado ($\chi^2$)** | Teste global de aderência. Valores críticos a 95%: $15,51$ para 1º Dígito ($8$ gl) e $112,02$ para 2 Primeiros Dígitos ($89$ gl). |
| **Outlier / Pico Mensal** | Na Evolução Mensal (12 Meses), mês que supera em mais de 100% a média mensal da conta, destacado em âmbar. |
| **Papel de Trabalho (PT)** | Registro formal dos exames, evidências, risco e recomendações do auditor, exportável em PDF, CSV, Excel e `.json`. |
