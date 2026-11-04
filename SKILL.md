---
name: integracao-clientconecta
description: Regras e contrato para integrar uma aplicação de venda (Automação Comercial) à biblioteca de pagamento ClientConecta (Cielo Conecta) — clientconecta.dll no Windows, clientconecta.so no Linux — de forma agnóstica de linguagem. Use ao projetar, implementar ou revisar qualquer integração que chame RequestDispatcher — montagem dos pacotes JSON, campos, callback, ciclo de vida, tratamento de erros, especificidades de plataforma e requisitos de segurança/PCI.
---

# Integração com a biblioteca ClientConecta — Regras para Automação Comercial

Guia normativo para qualquer aplicação de venda que consome a biblioteca `clientconecta`, **independente da linguagem** (C, C++, C#, Python via FFI, Java/JNI, etc.) e **independente da plataforma** — `clientconecta.dll` no **Windows**, `clientconecta.so` no **Linux**. Ambiente CDE / PCI DSS.

O **contrato AC↔biblioteca é idêntico nas duas plataformas**: mesma função exportada, mesmos pacotes JSON, mesmos campos, mesmos códigos de retorno. O que muda é o entorno — carga da biblioteca, dependências de runtime, toolkit gráfico, porta do pinpad, sistema de arquivos. Essas diferenças estão consolidadas em **§14** e são de aplicação obrigatória.

Ao ajudar a construir/revisar uma integração, aplique TODAS as regras abaixo. Estas regras são o contrato **Automação Comercial (AC) ↔ DLL** — não confundir com o contrato interno DLL ↔ backend Cielo.

## 0. Regras obrigatórias de geração e UX (LEIA PRIMEIRO)

Estas regras são **mandatórias** ao gerar/implementar qualquer integração e têm **precedência** sobre conveniências de implementação. Palavras **SEMPRE**/**NUNCA** são absolutas.

### 0.1 Perguntas obrigatórias ao integrador
Se **não** tiverem sido informados na solicitação, **SEMPRE pergunte e aguarde a resposta antes de gerar código** — nunca assuma defaults para estes itens:
- **SEMPRE pergunte o sistema operacional alvo** — **Windows ou Linux** — e a **arquitetura** (x64 ou x86). Esta é a **primeira** pergunta: dela dependem o nome do artefato (`.dll`/`.so`), a API de carga, o toolkit gráfico, a configuração da porta do pinpad e as dependências de runtime (§14).
  - **NUNCA assuma Windows** por causa da palavra "DLL" na documentação, no nome do produto ou no vocabulário do integrador. "DLL" aqui é o nome histórico do componente, não a plataforma.
  - Se a solicitação mencionar as duas plataformas, pergunte se a integração é **para uma delas** ou **multiplataforma** — no segundo caso, isole a carga da biblioteca e a porta do pinpad atrás de uma camada de abstração e siga §14 para os dois lados.
  - Só dispense a pergunta quando a plataforma estiver **inequívoca** na solicitação (ex.: o integrador citou `clientconecta.so`, `/dev/ttyACM0`, `dlopen`, Makefile/GTK, ou `LoadLibrary`, `.vcxproj`, `COM3`). Sinal indireto não basta: na dúvida, pergunte.
- **SEMPRE pergunte a linguagem** da aplicação (C, C++, C#, Python/FFI, Java/JNI, etc.).
- **SEMPRE pergunte se será aplicação gráfica (GUI) ou console/terminal.**
  - Se for GUI, **SEMPRE pergunte o toolkit** quando não informado, porque ele depende do SO: no Linux **MFC não existe** (as opções são wxWidgets, GTK ou Qt) e é preciso servidor gráfico (X11/Wayland) — ver §14.
- **SEMPRE pergunte a localização da biblioteca** — `clientconecta.dll` no Windows, `clientconecta.so` no Linux — informando o caminho de onde ela será carregada.

### 0.2 Área de console e log (SEMPRE)
- **SEMPRE crie uma área de console** na aplicação que exiba **todos os comandos enviados e recebidos** (o `inputJson` e o `outputJson` de cada chamada/callback), com o **JSON identado**.
- **SEMPRE grave esses logs** em um arquivo de log **diário** nomeado com a data no formato **`AAMMDD-log.txt`** (ex.: `260901-log.txt`) — em modo **append** (nunca sobrescrever); o nome deve rolar por dia.
- **Atenção PCI (§8):** antes de exibir/gravar, **redija credenciais** (`ClientSecret`, tokens) e **NUNCA** registre PAN/CVV/trilha. Os dados que voltam já vêm mascarados — mantenha assim.

### 0.2.1 Layout de aplicação gráfica (default)
Quando a aplicação for **gráfica (GUI)** e o layout **não** estiver descrito na solicitação, aplique o **layout default**:
- Uma **área de console** (painel de texto rolável) exibindo o histórico de comandos enviados/recebidos — o mesmo conteúdo do log diário `AAMMDD-log.txt`, com JSON identado.
- Uma **área de botões** — um botão por operação, na ordem **001→010** (§0.3), incluindo um controle explícito de **INITIALIZE (001)** e outro de **UNINSTALL (003)**, e um **Sair** que apenas fecha a janela (**nunca** executa 003 — §0.4).
- Operações com formulário/submenu (002, 005, 006, 007, 008, 009, 010) abrem um **formulário** para os campos pertinentes (§13).
- Numa GUI, rode a chamada bloqueante da DLL **fora da thread de UI** e faça o callback (que pode vir de thread interna da DLL) **marshalar** as atualizações para a thread de UI (a maioria dos toolkits gráficos não é thread-safe).
- **Regra geral:** sempre que o layout **não** for descrito, **aplique o layout default**.

### 0.2.2 Redação/mascaramento em UM ponto só (SEMPRE)
Log, console e persistência (`config.json`, arquivo de parâmetros, `Output/*.json`) são **três consumidores do mesmo JSON**. Redigir em cada um deles é como garantir que três lugares nunca divergem — e eles divergem.

- **SEMPRE aplique a redação/mascaramento na PRIMEIRA linha do handler**, sobre a string recebida, e use dali para frente **apenas** o resultado já tratado:
  - no **envio**: redija `ClientSecret` (e qualquer token) antes de logar/exibir o `inputJson`;
  - na **resposta/callback**: mascare os campos sensíveis antes de logar, exibir **e persistir**.
- **NUNCA** deixe o mascaramento para o ponto de uso. Se existirem três chamadas (log, tela, arquivo), a que for esquecida é a que vaza.
- Campos que **obrigatoriamente** passam por esse ponto:
  | Campo | Onde aparece | Tratamento |
  |---|---|---|
  | `ClientSecret` | `inputJson` do INITIALIZE (001) | redigir (`"***"`) antes de log/console |
  | `PPDataOutput` com `PPOper` `"12"` | resposta da 009 — é **CVV** | mascarar (`"***"`); nunca gravar o valor |
  | `PPDataOutput` com `PPOper` `"50"` | resposta da 009 — é **PAN** | mascarar; nunca gravar o valor (§13.6.1) |
  | `TransactionReceipt*` (PNG base64) | resposta da 005/006 | não precisa mascarar, mas **não** jogar o base64 no log/tela |
- **Persistir a resposta inteira "para reaproveitar campos" é o caminho mais curto para gravar PAN/CVV em disco.** Se a AC guarda campos da resposta para preencher telas seguintes (§9), filtre por uma **lista de campos permitidos**, em vez de copiar todo campo string que aparecer.

### 0.3 Menu de operações (SEMPRE)
- **SEMPRE respeite a ordem numérica de 001 até 010** no menu de comandos. Não reordene, não renumere e não agrupe "por conveniência".

### 0.4 Ciclo de vida na interface (NUNCA)
- **NUNCA vincule a operação 003 (UNINSTALL) ao "Sair"** da aplicação. Encerrar a aplicação e desinstalar a sessão são ações **distintas** e devem ser itens/controles **separados**. Fechar o app não deve disparar 003, e 003 não deve fechar o app.
- **TODO caminho de saída converge para um único handler** — item de menu, botão, `X` da janela, `Ctrl+C`, sinal. No **Linux** esse handler encerra com `_exit()` e **não** descarrega a biblioteca; ele também **não** chama 003. As três regras andam juntas e o motivo está em **§14.9**: sem sessão desinstalada e sem `dlclose`, a única saída segura é terminar o processo. Dois caminhos de saída divergentes significam que um deles quebra.
- **NUNCA inicialize automaticamente.** O **INITIALIZE (001)** deve ser uma ação **explícita** do usuário (item de menu/botão), jamais executado sozinho na abertura. Sem INITIALIZE, as demais operações retornam `NOT_INIT (62)` — isso é o comportamento **esperado** e deve ser tratado/exibido, não contornado com auto-init.

### 0.5 Dados de inicialização e config.json (SEMPRE)
- **SEMPRE pergunte os dados de inicialização** (os campos de §12: `Cnpj`, `ClientId`, `ClientSecret`, `TerminalId`, `Environment`, `ConfirmationStatusSetup`, `TableParamsUpdate`, `PortPinpad`, `MsgIdlePinpad`, `MsgEndPinpad`, etc.) e **preveja a gravação desses dados em um arquivo JSON `config.json`** (todos os valores string).
- **SEMPRE crie uma opção/tela que LÊ (recarrega) os dados de inicialização do `config.json`.**
- Ou seja, a aplicação deve oferecer **ambos**: (a) **configurar e gravar** os dados em `config.json` e (b) **ler** os dados do `config.json`.
- **PCI (§8):** o `config.json` é o **cofre local** — mantenha-o **fora do versionamento** (`.gitignore`). Nunca faça hardcode de `ClientSecret` no código; ao editar, **não exiba** o `ClientSecret` atual em claro (use placeholder/campo mascarado e mantenha o valor se deixado em branco).

## 1. Superfície da API

- A biblioteca expõe **uma única função de entrada** — a mesma no Windows e no Linux:
  `int RequestDispatcher(const char* inputJson, pDispatchCallback callback)`
  onde `pDispatchCallback` é `void (*)(const char* outputJson)`.
- O **nome do símbolo é idêntico** nas duas plataformas: `RequestDispatcher`, com ligação **C** (`extern "C"`, sem name mangling). Só o artefato muda: `clientconecta.dll` × `clientconecta.so` (§14).
- **Retorno** = código numérico `CFL_*` (0 = `CFL_OK`). É o resultado imediato.
- **Dados de saída** (recibo, status, PaymentId, listas, etc.) chegam **pelo callback**, não pelo retorno.
- A operação é escolhida pelo campo **`"Oper"`** do JSON de entrada (valores `"001"`..`"010"`). O `Oper` é lido como número e tolera menos dígitos; o `PPOper` das operações 009/010 **não** — ver §2.2.

## 2. Regra de formato do JSON (CRÍTICA)

- **Todos os campos dos pacotes JSON trocados com a DLL (enviados e recebidos) são STRING.** Não existem campos inteiros, booleanos ou numéricos no contrato AC↔DLL.
  - Ex.: valor vai como `"Amount": "1000"`, nunca `1000`. Status volta como `"Status": "20"`, nunca `20`. Flags como `"1"`/`"0"`.
- Codificação **UTF-8**.
- (O corpo HTTP que a DLL envia ao backend Cielo pode usar tipos nativos — isso é interno à DLL e não faz parte deste contrato.)

### 2.1 String vazia **é** campo ausente (regra dura do parser)

O validador de campo do engine trata `""` como **nulo**, não como valor:

| Situação | Resultado |
|---|---|
| campo **obrigatório** ausente | `CFL_ERROR_MANDAT (3)` |
| campo **obrigatório** presente com `""` | `CFL_ERROR_INVPARAM (2)` |
| campo acima do tamanho máximo | `CFL_ERROR_INVPARAM (2)` |
| campo **opcional com default** ausente **ou** `""` | assume o default interno |

- **Regra:** **omita** o campo opcional que não vai ser usado; não envie `""` "para deixar explícito". Nos campos opcionais o efeito é o mesmo, mas nos obrigatórios `""` é **erro** — e o erro que volta (`INVPARAM`) não diz qual campo foi.
- Na prática, o montador de pacote da AC deve **descartar pares com valor vazio** antes de serializar. Isso resolve os dois casos de uma vez.
- **Busca de chave é case-insensitive** (o engine percorre o objeto comparando sem diferenciar caixa). Não tire proveito disso: use a caixa exata do contrato e **nunca** envie duas chaves que difiram só na caixa — qual das duas ganha depende da ordem de iteração do objeto.

### 2.2 `Oper` tolera, `PPOper` não

- **`Oper`** é convertido com `atoi`: `"5"`, `"05"` e `"005"` são equivalentes. Padronize em **3 dígitos** (`"001"`..`"010"`) — é o que os pacotes de resposta trazem, então o log fica simétrico.
- **`PPOper`** é comparado como **string literal** de 2 caracteres (`"00"`..`"09"` na 010; `"00"` na 009). **SEMPRE com 2 dígitos e zero à esquerda.** Enviar `"1"` em vez de `"01"` cai no `else` final do parser e retorna `CFL_ERROR_INVPARAM (2)`.
  - Exceção que não muda a regra: no ramo de **captura** da 009 o valor é convertido por `atoi` (faixa 1..53), então `"7"` funcionaria ali. Não use isso — o mesmo campo exige 2 dígitos no menu da 009 e em toda a 010.

## 3. Ciclo de vida

1. **`Oper "001"` INITIALIZE** — obrigatória e **primeira**. Sem ela, qualquer outra operação retorna `CFL_ERROR_NOT_INIT (62)`.
2. Operações de negócio/pinpad (002–010) conforme a necessidade.
3. **`Oper "003"` UNINSTALL** — encerra a sessão (fecha e apaga o banco local). Após, é preciso novo INITIALIZE. A AC também deve **limpar qualquer cache/lista local** que mantenha por conta própria (ex.: histórico de `PaymentId`/`MerchantOrderId` usado para preencher seleções em 006/007/008) — com o banco local da DLL apagado, essas referências deixam de ser válidas.

## 4. Regras por campo

### 4.1 Regras gerais
- **`Oper`**: obrigatório em toda chamada.
- **`MerchantOrderId`**: **somente números, 15 posições fixas** (ex.: `"000000000012345"`). Deve ser **único** por transação (idempotência/reconciliação). Usado como chave em confirmação, reimpressão e consulta.
- **`Amount`**: **inteiro em centavos, no formato string** (ex.: R$ 10,00 → `"1000"`). Nunca usar ponto flutuante/decimal. Não enviar `0`.

### 4.2 INITIALIZE (001)
- Obrigatórios: `Cnpj` (CNPJ válido), `ClientId`, `ClientSecret`.
- `TerminalId`: obrigatório na 1ª inicialização (e após desassociação).
- `Environment`: `"0"` = Produção (default), `"1"` = Homologação. **Atenção:** ausente/ inválido assume **Produção** — sempre enviar `"1"` explicitamente em testes/HML.
- `ConfirmationStatusSetup`: `"1"` = confirmação **automática** (default), `"0"` = **manual** (ver §6).
- `TableParamsUpdate`: `"0"` desabilita atualização · `"1"` normal (default) · `"2"` força parâmetros · `"3"` força parâmetros + pinpad.
- `PortPinpad` (opcional, default AUTO), `MsgIdlePinpad`/`MsgEndPinpad` (opcionais).
- **`PortPinpad` no Linux — deixe VAZIO (AUTO).** O campo é interpretado como número de 1 a 99 e convertido internamente para a string `"COM<n>"`, **nas duas plataformas**. No Linux esse valor não corresponde a nenhum dispositivo (`/dev/ttyACM0`, `/dev/ttyUSB0`, …), e a descoberta automática só acontece quando o valor final é `AUTO`. Portanto: enviar `PortPinpad` preenchido no Linux **impede a abertura do pinpad**. Detalhes e ressalvas em §14.1.

### 4.3 TRANSACTION (005)
- `TransactionType` (2 dígitos): `"01"` crédito à vista · `"02"` débito · `"03"` parcelado sem juros · `"30"` voucher · `"50"/"51"/"52"` cancelamento de crédito/débito/voucher.
  - **NUNCA ofereça `"04"` (parcelado com juros / `ByIssuer`).** O valor existe no contrato do header e no parser do engine, mas **não é uma opção do produto** — não coloque no menu, no formulário nem em exemplo.
- `Installments`: obrigatório e **> 1** para `"03"`; para débito (`"02"`) só aceita `"1"`; default `"1"` nos demais.
- `Tokenize` **ou** `SaveCard`: `"1"` tokeniza o cartão (a Cielo devolve `CardToken` na resposta do pagamento). Opcional. *(Campo de entrada AC↔DLL: a DLL **aceita os dois nomes** — `Tokenize` tem precedência sobre o legado `SaveCard`. Internamente envia ao Cielo como `SaveCard` (boolean) e persiste no banco como `CardTokenize`.)*
- **Campos opcionais na resposta do pagamento** (tratados **apenas quando presentes**; nunca obrigatórios): `CardToken` (quando o cartão foi tokenizado) e `IssuerTransactionId` (identificador da transação no emissor). A AC deve lê-los somente se vierem — a ausência é normal e não é erro.
- Cancelamento: identificar a transação original por `RefundPaymentId` **ou** pelo conjunto `RefundDatetime` + `RefundMerchantOrderId` + `RefundNSU` + `RefundAuthorizationCode`.
- **Nunca** enviar dados de cartão (PAN/validade/CVV/trilha) no JSON — a DLL lê tudo pelo pinpad.

### 4.3.1 Campos de resposta do pagamento (005) — referência por tipo

Comuns às vendas aprovadas (`"01"`/`"02"`/`"03"`/`"30"`): `PaymentId` (GUID Cielo — guardar para cancelamento/confirmação manual), `Status` (`2` = aprovada), `ReturnCode`/`ReturnMessage`, `AuthorizationCode`, `ProofOfSale` (NSU), `EmvResponseData` (tags EMV de uso interno, não requer tratamento pela AC).

| Campo adicional | Aparece em | Observação |
|---|---|---|
| `Interest` | `"01"`, `"03"` | Eco `"ByMerchant"` — **não aparece** na resposta de voucher (`"30"`) |
| `Installments` | `"03"`, `"30"` | Em `"30"` sempre `1` |
| `CardBrand` | `"30"` (voucher) | Rede/bandeira do voucher (ex.: `"ALELO"`) |
| `CardToken` | qualquer tipo, se `Tokenize`/`SaveCard="1"` foi enviado | Ecoado **nesta mesma resposta** (Oper 005) — não na confirmação |

**Estorno/cancelamento (`"50"`/`"51"`/`"52"`) — campos de resposta:** `ReturnCode` (`"0"` sucesso), `TransactionType` (eco), `MerchantOrderId` (eco do id do estorno), `RefundPaymentId` (id do cancelamento, gerado pela Cielo), `PaymentId` (id da transação original), `Status` (`0` = aprovado), `Amount` (valor estornado), `AuthorizationCode`, `NSU`, `CardHolder`, `CardLabel` (ex.: `"VISA CREDIT"`, `"VR BENEFICIOS"`), e opcionalmente `AID`/`SoftDescriptor`.

**Erros específicos de estorno (além dos gerais de §10):**

| Código/Constante | Causa |
|---|---|
| `TRANS_ERROR_CANCEL_VALUE_GREATER` | O `Amount` do estorno difere (maior **ou** menor) do valor da transação original — **cancelamento parcial não é suportado** |
| `TRANS_ERROR_ALREADY_CANCEL` | Transação original já estornada (`REFUNDED`) |
| `TRANS_ERROR_NOT_CONFIRMATION` | Transação original ainda `APPROVED`, não `CONFIRMED` — confirme via Oper 007 antes de estornar |
| `TRANS_ERROR_TRANSACTION_NOT_FOUND` | Transação original em `ABORTED`/`DENIED`/`NOT_FINISH` — não elegível para estorno |

> **Atenção:** a checagem de que o `TransactionType` do estorno corresponde ao tipo da transação original está **desativada** no motor atual — um `RefundPaymentId` que não corresponda ao `TransactionType` enviado (ex.: `"52"` apontando para um débito) não é bloqueado pela DLL. Garanta na própria AC que `RefundPaymentId`/campos do Modo B sempre correspondam à transação original correta.

### 4.4 Outras operações
- **CONFIRMATION (007):** `MerchantOrderId` + `TransactionConfirmationStatus` (`"1"` confirmar / `"2"` desfazer); `PaymentId` opcional. **Resposta:** `Oper` (eco `"007"`), `TransactionType`, `Amount`, `MerchantOrderId` (eco), `Datetime`, `PaymentId`, `PhysicalTransactionStatus` (estado após a confirmação/desfazimento — ver §13.5 para os valores), `ReturnCode`/`ReturnMessage`. Não existe um campo genérico de sucesso `"Status"` nesta resposta, nem eco do `TransactionConfirmationStatus` enviado; `CardToken` **não** é retornado aqui — se a tokenização ocorreu, ela já veio na resposta do próprio pagamento (005).
- **TRANSREPRINT (006):** `Receipt` (`"0"` ambas as vias · `"1"` estabelecimento · `"2"` cliente); alvo por `PaymentId` ou `MerchantOrderId` (ou última transação). Saída traz recibo em **texto e PNG base64**, em campos nomeados por via: `TransactionReceiptMchImg`/`TransactionReceiptMch` (estabelecimento) e `TransactionReceiptCliImg`/`TransactionReceiptCli` (cliente) — presentes conforme o `Receipt` pedido.
- **TRANSQUERY (008):** por `PaymentId`, ou `MerchantOrderId`+`StartDatetime`, ou filtros (`TransactionType`, `PhysicalTransactionStatus`, `StartDatetime`+`EndDatetime`). Resposta **paginada** (ver §5): envelope `Page`/`TotalPages`/`TotalPayments`/`Payments` (array, até 50 itens/página). Cada item de `Payments` traz `PaymentId`, `MerchantOrderId`, `TransactionType`, `PhysicalTransactionStatus`, `Datetime`, `Installments`, `Amount`, `ReturnCode`/`ReturnMessage`, e opcionalmente `SaveCard`/`CardToken` (presentes só se a transação original usou tokenização) e `PinpadTerminalId` (campo não garantido em todas as versões — ausência não é falha de integração).
  - **Armadilha:** enviar **apenas** `MerchantOrderId` (sem `StartDatetime`) **não** ativa consulta online por pedido — o parser cai no filtro **local** (banco SQLite do PDV) e, nessa combinação específica, o campo é ignorado silenciosamente, retornando todas as transações locais sem filtro algum, sem erro. Para consultar por `MerchantOrderId` via API, envie também `StartDatetime` (data da transação original).
- **UNINSTALL (003):** `TerminalId` deve casar exatamente com o da sessão. **Resposta:** envelope `{"Oper":"003","Code":"XX"}` — o campo é `Code` (2 dígitos), **não** `ReturnCode`; `"0"` indica sessão encerrada com sucesso.
- **STATUS (004):** sem campos de entrada extras — qualquer campo enviado além de `"Oper"` é ignorado; não há comunicação com a Cielo nem com o pinpad, os dados vêm de memória/sessão. **Resposta:** `TerminalId`, `ConfirmationStatusSetup`, `PortPinpad`, `Environment`, `Version`, e `Status` (`"00"` não inicializado · `"01"` inicializado sem sessão operacional completa · `"02"` operacional), mais um subobjeto `Pinpad` com até 17 campos (número de série, modelo/fabricante, versões de firmware/kernel EMV/contactless/PayPass/PayWave, resolução e grid do display, tipos de mídia suportados, etc. — snapshot da última inicialização do pinpad; pode vir vazio se o pinpad ainda não foi aberto).
  - Note também para **MERCHANT (002)**: o envelope de resposta é igualmente `{"Oper":"002","Code":"XX"}` (campo `Code`, não `ReturnCode`); não há `MerchantId`/`TerminalId` no corpo desta resposta.
- **PPRECEIVE (009) / PPSEND (010):** `PPOper` seleciona a sub-operação (menu/captura; PIX/imagem/texto).

## 5. Modelo de callback (obrigatório entender)

- O callback pode ser chamado **0..N vezes** por operação. A distinção é o campo `NotifyMsg`:
  - **Com `NotifyMsg`** → notificação de **progresso** (`CFL_MSG_*`: aguarde cartão, senha, processando…). A AC deve exibir/atualizar a UI.
  - **Sem `NotifyMsg`** → **resultado final** da operação.
- **Correlação de resposta:** a AC monta o resultado combinando o **código de retorno** (do `return`) com a **mensagem final** (do callback).
- **Exceção — TRANSQUERY (008):** a resposta é **paginada** e **todas** as páginas chegam **sem** `NotifyMsg` (uma por página, com `Page`/`TotalPages`/`TotalPayments`/`Payments`). A AC deve **acumular todas** as páginas — não tratar apenas a última mensagem.

### Contrato do callback (requisitos de implementação)
- **Copie imediatamente** a string recebida: o ponteiro é válido apenas durante a chamada do callback; não guarde o ponteiro, guarde uma cópia.
- **Não** chame `RequestDispatcher` de dentro do callback (reentrância).
- Mantenha o callback **rápido e não bloqueante**; trabalho pesado deve ser despachado para fora.
- Trate o callback como potencialmente invocado a partir de uma **thread interna** da DLL — proteja o acesso a estruturas compartilhadas da AC.

## 6. Confirmação automática × manual

- Definida no INITIALIZE (`ConfirmationStatusSetup`).
- **Automática (`"1"`, default):** a DLL confirma a transação aprovada sozinha. A OP 007 (CONFIRMATION) manual fica **bloqueada** (`CFL_ERROR_NOTALLOWED`).
- **Manual (`"0"`):** após uma venda aprovada, a AC **deve** chamar a OP 007 informando `"1"` (confirmar) ou `"2"` (desfazer). Se não confirmar, a transação fica **pendente** e é reprocessada na próxima transação.

## 7. Tratamento de erros e reconciliação

- **Sempre** verificar o código de retorno; `0` = sucesso.
- `CFL_ERROR_NOT_INIT (62)`: faça INITIALIZE antes.
- `CFL_ERROR_PENDING_TRANSACTION (66)`: há confirmação/desfazimento pendente — a DLL tenta resolver na próxima transação; trate/repita conforme o fluxo.
- `CFL_ERROR_CANCEL (5)` / `CFL_ERROR_TIMEOUT (6)`: ação do operador/tempo no pinpad.
- Erros `10–32` (`CFL_ERROR_PPC_*`): problemas de pinpad/cartão.
- **Reconciliação:** em falha de rede/timeout numa venda, use **TRANSQUERY (008)** para descobrir o estado real antes de reapresentar/estornar. Não assuma sucesso sem confirmação.
- **Pendência resolvida automaticamente pode mascarar o erro do pagamento atual:** antes de processar qualquer novo pagamento/estorno (Oper 005), a DLL verifica e tenta resolver sozinha uma transação pendente de uma chamada anterior (ex.: processo encerrado entre aprovação e confirmação) — isso é transparente, sem notificação específica à AC. Se essa resolução automática de pendência falhar (erro de rede), **o novo pagamento também não é processado**, e o erro retornado à AC é o da resolução da pendência — podendo parecer, à primeira vista, não relacionado ao cartão que está sendo lido na hora. Se um erro de pagamento parecer "sem causa aparente" logo após reinício do processo/app, considere essa possibilidade e consulte o estado via TRANSQUERY.
- **Após Confirmation/Undo (Oper 007) crítico, revalide por TRANSQUERY:** o `ReturnCode` da própria chamada de confirmação/desfazimento pode não refletir com exatidão uma falha real de rede ocorrida durante essa operação — não dependa só dele para decisões financeiras. Sempre que uma Confirmation/Undo tiver impacto financeiro relevante, confirme o estado real da transação via **TRANSQUERY (008)** depois da chamada, da mesma forma que se faz após falha de rede num pagamento.
- Chamadas devem ser **serializadas** (não chamar `RequestDispatcher` concorrentemente da AC).

## 8. Segurança / PCI DSS (obrigatório)

- **Nunca** envie PAN/validade/CVV/trilha no `inputJson` — a captura é do pinpad.
- **Nunca** logue, persista ou exiba PAN completo, CVV ou trilha. Os dados que voltam já vêm mascarados (o número do cartão chega só com os primeiros e os últimos dígitos visíveis, e o meio substituído por `*`); mantenha assim — **com uma exceção que não é mascarada pela DLL:** o `PPDataOutput` da 009 com `PPOper` `"12"` (CVV) ou `"50"` (PAN) volta **em claro**, e mascarar é responsabilidade da AC (§13.6.1). É o único ponto do contrato em que dado de portador chega sem máscara.
- Aplique a redação/mascaramento **num ponto único, na entrada do handler** — antes de log, tela e arquivo (§0.2.2).
- **Nunca** faça hardcode de `ClientSecret`/credenciais na aplicação; use armazenamento seguro/segredos.
- Não registre o `inputJson`/`outputJson` bruto em logs se puderem conter dados sensíveis.
- Trate os recibos (texto/PNG) com cuidado — podem conter dados mascarados do portador.

## 9. Requisitos adicionais recomendados (boas práticas de integração)

Itens não citados explicitamente na especificação mínima, mas necessários a uma integração robusta:
- **Serialização de chamadas:** garanta uma operação por vez (a DLL assume uso serial).
- **Idempotência:** gere `MerchantOrderId` único e persista o vínculo pedido↔MerchantOrderId para reconciliação.
- **Cache local × UNINSTALL:** se a AC mantiver cache/lista local de `PaymentId`/`MerchantOrderId` (ex.: para preencher combos/seleção nas telas de 006/007/008), **limpe esse cache quando UNINSTALL (003) retornar sucesso** — o banco local da DLL foi apagado, então referências antigas não devem continuar disponíveis para seleção.
- **UX de timeout/cancelamento:** trate espera do pinpad e permita cancelar; reaja a `TIMEOUT`/`CANCEL`.
- **Gestão de ambiente/credenciais:** separe HML/PRD por configuração; nunca troque ambiente por engano (default é Produção).
- **Renderização de recibo:** suporte às duas vias (estabelecimento/cliente) em texto e imagem.
- **Localização:** mensagens de tela do pinpad configuráveis (`MsgIdlePinpad`/`MsgEndPinpad`).
- **Versionamento do contrato:** trate mudanças em `clientconecta.h` como potencialmente breaking; fixe a versão da DLL testada.
- **Teste de borda:** valores extremos de `Amount`, campos ausentes, `MerchantOrderId` não-numérico/tamanho errado, quedas de rede no meio da venda.

## 10. Referência rápida — códigos

- **Retorno (`CFL_*`):** `0` OK · `1–9` chamada/parâmetro/execução (`INVOPER`, `INVPARAM`, `MANDAT`, `INVCALL`, `CANCEL`, `TIMEOUT`, `NOTALLOWED`, `INVMODE`, `EXECERR`) · `10–32` pinpad (`PPC_*`) · `50–65` negócio/rede/token/banco (`TRMID_NOTCONFIG`, `CNPJ`, `CLIENTID`, `CLIENTSECRET`, `HASH_CLIENT`, `DATABASE`, `TOKEN`, `MCH_NFOUND`, `TRMID`, `NETWORK`, `TABLEPARAMETERS`, `PINPAD`, `NOT_INIT`, `ERR_INIT`) · `66–68` transação (`PENDING_TRANSACTION`, `ALREADY_REFUND`, `TRANS_NOT_FOUND`) · `999` `SECURITY_SHUTDOWN`.
- **Notificações (`CFL_MSG_*`, campo `NotifyMsg`):** `1` WAITCARD · `2` SELECTAPP · `3` GETPIN · `4` LOADTABLE · `5` REMOVECARD · `6` PROCESSING · `7` INITIALIZING · `8` PROCESS_CARD_ERROR · `9` FOREIGN_CARD · `10` SECURITY_CHECK · `11` PINPAD_DCC_SELECT.

## 11. Checklist de integração

- [ ] **Sistema operacional (Windows/Linux) e arquitetura (x64/x86) confirmados com o integrador** (§0.1) — nunca inferidos da palavra "DLL".
- [ ] Linguagem, tipo de interface (GUI/console), toolkit gráfico e caminho da biblioteca (`clientconecta.dll`/`.so`) **confirmados com o integrador** (§0.1).
- [ ] Área de console exibindo input/output com JSON identado; log diário em `AAMMDD-log.txt` (append), com credenciais redigidas (§0.2).
- [ ] **Redação/mascaramento num ponto único**, na primeira linha do handler, cobrindo log + tela + persistência (§0.2.2).
- [ ] `ClientSecret` **redigido** no log/console do pacote de INITIALIZE — conferido no arquivo de log, não só no código (§0.2.2).
- [ ] Menu na ordem **001→010** (§0.3).
- [ ] INITIALIZE (001) por **ação explícita** do usuário — **nunca automático** (§0.4); `Environment` explícito; credenciais em armazenamento seguro.
- [ ] "Sair" **não** dispara UNINSTALL; 003 é item separado (§0.4).
- [ ] **Um único handler de saída**, ligado também ao `X` da janela (§0.4 e §14.9).
- [ ] Todos os campos JSON como **string**.
- [ ] Campos vazios **descartados** do pacote em vez de enviados como `""` (§2.1).
- [ ] `PPOper` sempre com **2 dígitos** (§2.2).
- [ ] **009/010: pacote filtrado** para os campos do `PPOper` escolhido, com o ajuste anotado no log (§13.0).
- [ ] **009: `Timeout` presente** nos dois ramos — menu e captura (§13.6).
- [ ] **009: `PPDataOutput` de `PPOper` `"12"` (CVV) e `"50"` (PAN) mascarado** e fora de qualquer arquivo; `"50"` só ofertado com justificativa documentada (§13.6.1).
- [ ] Campos da resposta persistidos por **lista de permitidos**, não "todo campo string" (§0.2.2).
- [ ] `MerchantOrderId` numérico, 15 posições, único por transação.
- [ ] `Amount` em centavos (string), sem float.
- [ ] Callback: copia a string, não reentra, não bloqueia, thread-safe.
- [ ] TRANSQUERY: acumula todas as páginas.
- [ ] Confirmação: modo (auto/manual) coerente com o uso; OP 007 quando manual.
- [ ] Erros verificados; reconciliação via TRANSQUERY em falha de rede.
- [ ] Sem dados de cartão na entrada; sem log de PAN/CVV/trilha.
- [ ] Chamadas serializadas.
- [ ] UNINSTALL (003) disponível como ação **explícita e separada** de "Sair" (com `TerminalId` correto).
- [ ] UNINSTALL (003) bem-sucedido também **limpa caches/listas locais** mantidos pela AC (ex.: histórico de `PaymentId`/`MerchantOrderId` usado por 006/007/008).
- [ ] **Plataforma (§14):** arquitetura da AC casa com a da biblioteca; diretório de trabalho fixado na pasta da aplicação (§14.4).
- [ ] **No Linux (§14):** `dlopen` com `RTLD_NOW | RTLD_LOCAL` e **nunca** `RTLD_GLOBAL` (§14.2); `PortPinpad` **omitido/vazio** (§14.1); glibc ≥ 2.25 e `ca-certificates` presentes (§14.3); usuário no grupo `dialout`; handler de sinal fatal registrando a pilha no log (§14.6); nomes de imagem do pinpad com a caixa exata (§14.7); callback marshalado pelo mecanismo do toolkit (§14.8).
- [ ] **No Linux (§14.9):** **nenhum `dlclose`** no código, inclusive em destrutor; encerramento por **`_exit()`** (nunca `exit()`/`return` de `main`); log antes e depois do `dlopen`; `stderr` capturado; ciente de que **uma segunda instância morre no `dlopen`**.
- [ ] **No Windows (§14):** runtime do Visual C++ presente; verificação de assinatura Authenticode, se exigida, **não** replicada como requisito no Linux (§14.5).

## 12. Dados de inicialização — perguntas ao integrador

Antes de gerar/rodar uma integração, colete estes dados (todos como **string**). Nunca faça hardcode de
segredos no código/config versionada — use um `config.json` ignorado pelo git ou um cofre de segredos.

> Além destes dados, lembre-se das **perguntas obrigatórias de §0.1** (sistema operacional e arquitetura,
> linguagem, GUI/console e toolkit, caminho da biblioteca): se não vieram na solicitação, pergunte antes de
> gerar código. A plataforma é a primeira — ela muda o artefato, a carga, o toolkit e a porta do pinpad (§14).
>
> **§0.5:** a aplicação deve **perguntar** estes dados, **gravá-los** em `config.json` e oferecer uma opção
> para **relê-los** do arquivo. Sempre. Nunca exponha o `ClientSecret` atual em claro ao editar.

Obrigatórios (INITIALIZE):
- **Cnpj** do estabelecimento (CNPJ válido).
- **ClientId** e **ClientSecret** (credenciais de API — tratar como segredo).
- **TerminalId** (obrigatório na 1ª inicialização / após desassociação).

Definições de sessão:
- **Environment**: `"0"` Produção ou `"1"` Homologação. *Default é Produção* — confirme sempre; em teste use `"1"`.
- **ConfirmationStatusSetup**: `"1"` automática (default) ou `"0"` manual (exige OP 007 após a venda).
- **TableParamsUpdate**: `"0"`/`"1"`/`"2"`/`"3"` (política de carga de tabelas).
- **PortPinpad**: vazio = AUTO, ou `COM<n>`.
- **MsgIdlePinpad** / **MsgEndPinpad** (opcionais): textos exibidos no pinpad.

Ambiente/infra (confirme a plataforma primeiro — §0.1):
- **Pinpad** conectado (USB/serial) para operações que leem cartão (005/009/010).
- **Biblioteca acessível** na pasta do executável: `clientconecta.dll` no Windows, `clientconecta.so` no Linux.
- **Windows:** `VCRUNTIME140.dll`/UCRT presentes.
- **Linux:** glibc ≥ **2.25**, pacote **`ca-certificates`**, usuário no grupo **`dialout`**, servidor gráfico ativo se a aplicação for GUI, e `PortPinpad` **vazio** (§14.1 e §14.3).
- Conectividade de rede ao **Cielo Conecta** (HML ou PRD conforme `Environment`).

Para MERCHANT (002), se for cadastrar/atualizar loja: ZipCode, Number, TradeName, CompanyName, Email,
PhoneNumber, DocumentType(=`"CNPJ"`), DocumentNumber (CNPJ), Mcc e, opcionalmente, Street, Complement,
SoftDescriptor, LogicalNumber (9 díg.), MerchantAcquirerId.

## 13. Operações com submenu/formulário — 002, 005, 006, 007, 008, 009, 010

Estas operações têm **variações selecionáveis** ou **muitos campos**. A integração deve oferecer um
**submenu/formulário** para o usuário escolher a variação e/ou editar os campos, enviando no JSON apenas os
campos pertinentes.

### 13.0 Um formulário por operação, **um pacote por comando** (SEMPRE)

Nas operações com sub-comando — **009** e **010** pelo `PPOper`, e também 005/006/008 pelos seus modos — é
natural montar **um** formulário com todos os campos de todos os sub-comandos, já preenchidos com defaults de
teste. O erro está no passo seguinte: enviar esse formulário inteiro no pacote.

- **SEMPRE filtre o pacote para os campos que o comando escolhido realmente consome**, descartando o resto.
  As listas exatas estão em §13.6 (009) e §13.7 (010); `PPOper` entra sempre.
- **Isto não é opcional por "funcionar de qualquer forma".** O engine **ignora** campo que não pertence ao
  comando, então o excedente não gera erro — e é justamente por isso que passa despercebido. O que se perde:
  - **o log deixa de ser evidência.** Um `PPOper "08"` (exibir texto) registrado com `QrCodeStringBuffer` e
    `PPImageName` sugere um comando que não foi esse. Em ambiente CDE o log é trilha de auditoria, não rascunho.
  - **campos viajam sem motivo.** O payload PIX e nomes de imagem saem em comandos que não os usam.
  - **a próxima mudança do parser vira regressão.** Hoje o campo é ignorado; no dia em que o engine passar a
    validá-lo, o pacote que "sempre funcionou" começa a retornar `INVPARAM (2)`.
- **Campos vazios podem ficar** — o montador já os descarta (§2.1). Filtre os **preenchidos** que não pertencem
  ao comando.
- Registre o ajuste no log (ex.: `"PPOper 08: campos de outros comandos omitidos (QrCodeStringBuffer, PPImageName)"`).
  Sem essa nota, quem lê o log não distingue "a AC filtrou" de "o usuário não preencheu".

### 13.1 MERCHANT (002) — formulário de cadastro/atualização
Formulário com os dados do estabelecimento; consulta o CNPJ e **cadastra ou atualiza** a loja subordinada.
- **Obrigatórios:** `ZipCode`, `Number`, `TradeName`, `CompanyName`, `Email`, `PhoneNumber`, `DocumentType` (=`"CNPJ"`), `DocumentNumber` (CNPJ válido), `Mcc`.
- **Opcionais:** `Street`, `Complement`, `SoftDescriptor`, `LogicalNumber`, `MerchantAcquirerId`.
- `LogicalNumber`/`MerchantAcquirerId` disparam a atualização do **TefConfig**.

JSON: `{ "Oper":"002", "ZipCode","Street","Number","Complement","TradeName","CompanyName","Email","PhoneNumber","SoftDescriptor","DocumentType","DocumentNumber","Mcc", ["LogicalNumber"], ["MerchantAcquirerId"] }`

### 13.2 TRANSACTION (005) — venda vs estorno/cancelamento
A operação 005 tem **dois fluxos**, definidos pelo `TransactionType`:
- **Venda:** `01` crédito à vista · `02` débito · `03` parc. s/juros · `30` voucher (ver §4.3; usa `Amount`, `MerchantOrderId`, `Installments`, `Tokenize`). O tipo `04` **não** é ofertado.
- **Estorno/cancelamento:** `50` crédito · `51` débito · `52` voucher. Campos: `TransactionType`, `Amount`, `MerchantOrderId` (novo id do void) e identificar a transação original por **UM** modo:
  - **Modo A:** `RefundPaymentId`
  - **Modo B:** `RefundDatetime` + `RefundMerchantOrderId` + `RefundNSU` + `RefundAuthorizationCode`

JSON estorno: `{ "Oper":"005", "TransactionType":"50|51|52", "Amount":"…", "MerchantOrderId":"…", ( "RefundPaymentId":"…" | "RefundDatetime"+"RefundMerchantOrderId"+"RefundNSU"+"RefundAuthorizationCode" ) }`

Obs.: o cancelamento pode reler o cartão no pinpad; a tokenização (`Tokenize`) é forçada `FALSE`.

### 13.3 TRANSREPRINT (006) — identificação + via do recibo
Escolher COMO identificar a transação (precedência `PaymentId` > `MerchantOrderId` > última) e a via do recibo:
- **Por PaymentId** → `{ "Oper":"006", "PaymentId":"…", "Receipt":"0|1|2" }`
- **Por MerchantOrderId** → `{ "Oper":"006", "MerchantOrderId":"…", "Receipt":"0|1|2" }`
- **Última transação** (sem id) → `{ "Oper":"006", "Receipt":"0|1|2" }` (a DLL usa o último pagamento aprovado)

Regras:
- **`Receipt`** (via do recibo): `"0"` ambas · `"1"` estabelecimento · `"2"` cliente.
- Só reimprime transações com status **APPROVED (2)** ou **CONFIRMED (20)** e cujo produto permita (`AllowReprintReceipt`).
- Saída: recibo em **texto e imagem PNG (base64)** por via.

### 13.4 CONFIRMATION (007) — confirmar ou desfazer (só no modo manual)
Disponível apenas quando `ConfirmationStatusSetup = "0"` (manual); no modo automático é bloqueada
(`CFL_ERROR_NOTALLOWED`). Campos:
- **`TransactionConfirmationStatus`** (obrigatório): `"1"` confirmar (positiva) · `"2"` desfazer (reversal).
- **`MerchantOrderId`** (obrigatório).
- **`PaymentId`** (opcional; se ausente, resolvido pelo `MerchantOrderId`).

JSON: `{ "Oper":"007", "MerchantOrderId":"…", ["PaymentId":"…"], "TransactionConfirmationStatus":"1|2" }`

### 13.5 TRANSQUERY (008) — 3 modos mutuamente exclusivos
Escolher UM modo (não combinar campos de modos diferentes):
- **Por PaymentId** → `{ "Oper":"008", "PaymentId":"…" }`
- **Por MerchantOrderId + data** → `{ "Oper":"008", "MerchantOrderId":"…", "StartDatetime":"AAAAMMDDHHMMSS" }`
- **Listagem por filtros (banco local)** → `{ "Oper":"008", ["TransactionType"], ["PhysicalTransactionStatus"], ["StartDatetime"+"EndDatetime"] }`

Regras:
- **Exclusividade:** `PaymentId`/`MerchantOrderId` NÃO podem coexistir nem ser combinados com os filtros de listagem (→ `FIELD_INVALID_FORMAT`).
- **Faixa de datas:** na listagem, `StartDatetime` exige `EndDatetime` (par). Filtros vazios devem ser **omitidos** do JSON.
- **Datas:** formato `AAAAMMDDHHMMSS`.
- **`PhysicalTransactionStatus`:** `2` Pago · `3` Negado · `10` Cancelado · `13` Abortado · `20` Confirmada.
- **Resposta paginada:** uma mensagem de callback por página (todas sem `NotifyMsg`) — **acumular todas** (ver §5).

### 13.6 PPRECEIVE (009) — `PPOper` seleciona a captura

`PPOper` tem **2 dígitos** (§2.2). São dois ramos, com campos e obrigatoriedades diferentes:

| `PPOper` | Ramo | Campos no pacote | Retorno |
|---|---|---|---|
| `"00"` | Menu no pinpad | `PPMenuTitle` **obr.** · `PPMenuItemsList` **obr.** · `Timeout` **obr.** | `PPMenuItemSelect` |
| `"01"`–`"53"` | Captura de campo predefinido | `Timeout` **obr.** · `PPDataMinDig` opc. · `PPDataMaxDig` opc. | `PPDataOutput` |
| qualquer outro | — | — | `CFL_ERROR_INVPARAM (2)` |

- **`Timeout` é obrigatório nos DOIS ramos.** Omitir retorna `CFL_ERROR_MANDAT (3)`. É o campo que mais escapa,
  porque parece "opcional com default" — não é.
- **`PPDataMinDig`/`PPDataMaxDig` são os únicos opcionais.** Ausentes (ou vazios — §2.1), o engine usa o default
  **do campo escolhido**, derivado do próprio número do `PPOper`. Ex.: `"07"` (CPF) → mínimo 11; `"13"` (CNPJ) → 14.
  Só envie se precisar **restringir** mais que o default.
- Limites de tamanho (acima → `INVPARAM (2)`): `PPMenuTitle` **24** · `PPMenuItemsList` **até 20 itens**, cada item
  **24** · `PPDataMinDig`/`PPDataMaxDig` **2** · `Timeout` **3**.
- `PPMenuItemsList` é **array de strings** — a única estrutura não-string do contrato de entrada (§2). Array vazio
  → `INVPARAM (2)`.
- **O número do `PPOper` não é arbitrário:** ele indexa a lista de campos predefinidos do engine (1 a 53, na ordem
  da tabela abaixo). Escolher `"31"` por achar que é "um campo genérico" faz o pinpad exibir *"NUMERO DA MESA"* e
  aplicar o mínimo/máximo daquele campo. Use o código do campo que você quer de fato.

#### Tabela completa de `PPOper` da 009

| | | | |
|---|---|---|---|
| `00` menu no pinpad | `14` redigite o CNPJ | `28` ano do nascimento (AAAA) | `42` placa do veículo |
| `01` digite o DDD | `15` data (DDMMAAAA) | `29` digite identificação | `43` digite quilometragem |
| `02` redigite o DDD | `16` data (DDMMAA) | `30` código de fidelidade | `44` quilometragem inicial |
| `03` digite o telefone | `17` data (DDMM) | `31` número da mesa | `45` quilometragem final |
| `04` redigite o telefone | `18` dia (DD) | `32` quantidade de pessoas | `46` digite porcentagem |
| `05` digite DDD+telefone | `19` mês (MM) | `33` digite quantidade | `47` pesquisa de satisfação (0–10) |
| `06` redigite DDD+telefone | `20` ano (AA) | `34` número da bomba | `48` avalie atendimento (0–10) |
| `07` digite o CPF | `21` ano (AAAA) | `35` número da vaga | `49` digite o token |
| `08` redigite o CPF | `22` nascimento (DDMMAAAA) | `36` número do guichê/caixa | **`50` digite número do cartão** ⚠ |
| `09` digite o RG | `23` nascimento (DDMMAA) | `37` código do vendedor | `51` número de parcelas |
| `10` redigite o RG | `24` nascimento (DDMM) | `38` código do garçom | `52` código do plano |
| `11` digite os 4 últimos dígitos | `25` dia do nascimento (DD) | `39` nota do atendimento | `53` código do produto |
| **`12` digite código de segurança** ⚠ | `26` mês do nascimento (MM) | `40` número da nota fiscal | |
| `13` digite o CNPJ | `27` ano do nascimento (AA) | `41` número da comanda | |

#### 13.6.1 PCI — os dois `PPOper` que capturam dado de cartão (REGRA DURA)

Dois códigos desta lista capturam **dado de portador pelo teclado do pinpad**, e o retorno vem em claro no
`PPDataOutput` do callback. O contrato do engine é explícito quanto ao que eles são:

| `PPOper` | O que captura | Dígitos (default do engine) |
|---|---|---|
| **`"12"`** | **código de segurança = CVV** | mínimo **3** |
| **`"50"`** | **número do cartão = PAN** | mínimo **13** (cartões vão de 13 a 19) |

- **NUNCA** logue, exiba, persista ou devolva o `PPDataOutput` desses dois em claro — mascare no ponto único de
  entrada do handler de resposta (§0.2.2), **antes** de log, tela e arquivo. Trocar o valor por `"***"` e
  **manter a chave** é melhor que apagá-la: o operador vê que a captura ocorreu, sem o valor.
- **NUNCA** persista esses valores em arquivo de parâmetros/estado. Se a AC guarda campos da resposta para
  telas seguintes, use **lista de campos permitidos** e deixe `PPDataOutput` fora dela.
- **NÃO ofereça `"50"` no formulário/menu sem justificativa documentada do integrador.** Capturar PAN pelo
  teclado é entrada manual de dado de portador dentro da AC — traz a aplicação para dentro do escopo CDE, com
  tudo que isso implica. O fluxo normal de venda (005) **não** precisa disso: a DLL lê o cartão pelo pinpad.
  Se o integrador exigir, registre o motivo e trate o campo como PAN em todo o caminho.
- `"11"` (4 últimos dígitos) é PAN truncado e é aceitável; ainda assim não o combine com data de validade ou
  outros elementos que permitam reconstruir o cartão.
- `"49"` (token) e `"29"` (identificação) podem carregar dado sensível conforme o uso que o integrador fizer —
  confirme antes de logar em claro.

### 13.7 PPSEND (010) — `PPOper` seleciona o comando

`PPOper` tem **2 dígitos** e é comparado como string literal (§2.2). **Enviar apenas os campos do comando
escolhido** (§13.0) — a coluna "Campos" é a lista completa e exaustiva que o parser lê:

| `PPOper` | Comando | Campos (todos obrigatórios) | Retorno |
|---|---|---|---|
| `"01"` | PIX (QR) | `QrCodeStringBuffer`, `Timeout` | eco |
| `"02"` | PIX NFC | `QrCodeStringBuffer`, `QrCodeAid`, `QrCodeHostName`, `Timeout` | eco |
| `"03"` | Carregar imagem | `PPImageFile`, `PPImageB64Buffer` | eco |
| `"04"` | Exibir imagem | `PPImageName` | eco |
| `"05"` | Apagar imagem | `PPImageName` | eco |
| `"06"` | Imagem idle | — (**não implementado** — ver abaixo) | eco |
| `"07"` | Listar imagens | — (só `PPOper`) | `PPImageListOutput` (array) |
| `"08"` | Exibir texto | `PPTextStringBuffer` | eco |
| `"09"` | Imagem + tecla | `PPImageName`, `Timeout` | `PPImageKeyOutput` |
| qualquer outro | — | — | `CFL_ERROR_INVPARAM (2)` |

- **Não há campo opcional na 010.** Todo campo da lista é obrigatório para o seu comando; ausente →
  `CFL_ERROR_MANDAT (3)`, vazio → `CFL_ERROR_INVPARAM (2)` (§2.1).
- **`Timeout` só existe em `"01"`, `"02"` e `"09"`.** Nos outros o parser não o lê — não mande.
- **`"06"` (imagem idle) está declarado mas o parser não lê campo nenhum:** o ramo existe e retorna sucesso sem
  fazer nada. **Não ofereça como funcionalidade** e não prometa o comportamento ao integrador; se aparecer no
  menu, rotule como não implementado.
- No PIX, o **nome/arquivo do QR é interno à DLL** — a AC informa apenas o conteúdo (`QrCodeStringBuffer`).

#### Limites de tamanho (acima → `CFL_ERROR_INVPARAM (2)`)

| Campo | Limite | Observação |
|---|---|---|
| `QrCodeStringBuffer` | máx. **512** | |
| `QrCodeAid` | máx. **32** | |
| `QrCodeHostName` | máx. **99** | |
| `Timeout` | máx. **3** | string, em segundos |
| `PPTextStringBuffer` | máx. **32** | ver preenchimento abaixo |
| `PPImageFile` | **exatamente 12** | §13.7.1 |
| `PPImageName` | **exatamente 8** | §13.7.1 |
| `PPImageB64Buffer` | máx. **100.000** | vazio → `INVPARAM (2)` |

- **`PPTextStringBuffer` menor que 32: o engine completa com espaços à direita.** A AC **não deve** preencher
  nem alinhar por conta própria — mande o texto como está. Acima de 32 é erro, não truncamento.

#### 13.7.1 Regras de imagem (`"03"` Carregar / `"04"` Exibir / `"05"` Apagar / `"09"` Imagem + tecla)

O parser da 010 impõe **tamanhos EXATOS** para o nome de arquivo/imagem — qualquer divergência retorna `CFL_ERROR_INVPARAM (2)`:

| Campo | Regra de tamanho | Observação |
|---|---|---|
| `PPImageFile` (carregar) | **exatamente 12 chars** | nome (8) + extensão (4). Ex.: `PPIMGTXT.PNG` |
| nome sem extensão | **exatamente 8 chars** | derivado internamente do `PPImageFile` |
| `PPImageName` (exibir/apagar/tecla) | **exatamente 8 chars** | é o nome já sem extensão |
| `PPImageB64Buffer` (carregar) | **1 a 100.000 chars** | base64 do arquivo; **vazio → `INVPARAM (2)`** |

- **Armadilha comum:** enviar `"03"` com `PPImageB64Buffer` **vazio** ou com nome de arquivo fora do formato 8+4 falha com `INVPARAM (2)`, mesmo que todo o resto esteja correto. Não existe "carregar imagem" sem o conteúdo base64.
- **Sequência típica:** `"03"` (carrega o PNG com o base64) → depois `"04"` (exibe usando `PPImageName` = nome sem extensão, ex.: `PPIMGTXT`).
- **Como gerar o base64:** a AC deve ler o arquivo em **binário** e codificar em base64 (RFC 4648) antes de enviar — a DLL **não** aceita o caminho do arquivo, apenas o conteúdo já codificado. Colar base64 manualmente é frágil; prefira a AC codificar o arquivo em tempo de execução (é o que o app de teste faz no botão "Arquivo..." do submenu 010).

## 14. Especificidades de plataforma — Windows × Linux

O contrato AC↔biblioteca (§1 a §13) **não muda** entre as plataformas. Tudo o que muda está aqui.

| Aspecto | Windows | Linux |
|---|---|---|
| Artefato | `clientconecta.dll` | `clientconecta.so` |
| Carga / descarga | `LoadLibrary` · `GetProcAddress` · `FreeLibrary` | `dlopen(RTLD_NOW\|RTLD_LOCAL)` · `dlsym` · **nunca `dlclose`** (§14.9) |
| Instâncias simultâneas | várias | **uma por usuário** — a 2ª morre no `dlopen` (§14.9) |
| Encerramento da AC | fluxo normal | **`_exit()`** — `exit()`/`return` de `main` quebram (§14.9) |
| Símbolo de entrada | `RequestDispatcher` | `RequestDispatcher` (idêntico) |
| Símbolos exportados | somente os exportados explicitamente | **toda a biblioteca** — ver §14.2 |
| Runtime necessário | `VCRUNTIME140.dll` / UCRT | **glibc ≥ 2.25** |
| Confiança TLS | store de certificados do Windows | `ca-certificates` → `/etc/ssl/certs/ca-certificates.crt` — ver §14.3 |
| Toolkit GUI | MFC, WinForms, WPF | **MFC não existe**: wxWidgets, GTK ou Qt; exige servidor X11/Wayland |
| Porta do pinpad | `PortPinpad` = 1..99 → `COM<n>` | **deixar vazio (AUTO)** — ver §14.1 |
| Permissão do dispositivo | — | usuário no grupo **`dialout`** |
| Sistema de arquivos | case-insensitive · `\` · CRLF | **case-sensitive** · `/` · LF |
| Integridade do artefato | assinatura Authenticode verificável | sem equivalente — ver §14.5 |

A **arquitetura da AC deve casar com a da biblioteca** (um processo x64 não carrega uma biblioteca x86 e vice-versa). Confirme a arquitetura na §0.1 e valide antes de gerar código.

### 14.1 `PortPinpad` no Linux (regra dura)

O parser converte o valor numérico (1..99) para a string `"COM<n>"` **em ambas as plataformas** — é código comum. A descoberta automática da porta só é acionada quando o valor final é literalmente `AUTO`, e é ela que varre `/sys/class/tty` procurando dispositivos com prefixo `ttyS`, `ttyUSB` e `ttyACM` que tenham hardware real associado.

- **Regra:** no Linux, **omita `PortPinpad` do pacote** (ou envie vazio). Qualquer valor numérico resulta em `"COM<n>"`, que não existe como dispositivo, e o pinpad não abre.
- **Ressalva do AUTO:** a descoberta pega a **primeira** porta encontrada na varredura do diretório — a ordem **não é ordenada**. Com mais de um dispositivo serial presente (conversor USB-serial, modem, impressora fiscal), pode escolher o dispositivo errado. Em bancada, mantenha só o pinpad conectado; em produção, trate a falha de abertura como cenário esperado e ofereça nova tentativa.
- A AC **não** deve tentar contornar isso passando o caminho do dispositivo em `PortPinpad`: o campo é validado como número, e um caminho é descartado como inválido (cai em AUTO com aviso no log).

### 14.2 Namespace de símbolos no Linux — `RTLD_LOCAL` obrigatório

No Windows, uma DLL exporta apenas o que declara. No Linux, a `clientconecta.so` **não** é restrita: exporta milhares de símbolos globais, incluindo as bibliotecas de terceiros que traz linkadas estaticamente — entre elas centenas de símbolos `SSL_*` e `EVP_*` (OpenSSL), `sqlite3_*` (SQLite) e `json_*` (jansson).

- **SEMPRE** carregue com `dlopen(caminho, RTLD_NOW | RTLD_LOCAL)`.
- **NUNCA** use `RTLD_GLOBAL`. Isso publica os símbolos internos da engine no namespace global do processo, e uma AC que também use OpenSSL, SQLite ou jansson passa a poder ligar-se à versão de dentro da engine — duas cópias distintas da mesma biblioteca no mesmo processo, com corrupção silenciosa e falhas difíceis de diagnosticar.
- `RTLD_NOW` (em vez de `RTLD_LAZY`) faz a falha de símbolo aparecer na carga, não no meio de uma venda.
- **Sobre descarregar: não descarregue.** Anular o ponteiro de função antes do `dlclose` é necessário mas
  irrelevante aqui, porque **o `dlclose` em si é o problema** — ele dispara o destrutor interno da biblioteca e
  quebra o processo. Regra completa e medida em **§14.9**, que é de aplicação obrigatória.

### 14.3 Dependências de runtime no Linux

- **glibc ≥ 2.25.** Ubuntu 18.04 (2.27) atende; Ubuntu 16.04 (2.23) e RHEL/CentOS 7 (2.17) **não** — a biblioteca não carrega.
- **`ca-certificates`.** A biblioteca usa curl com o bundle padrão `/etc/ssl/certs/ca-certificates.crt`. Sem esse pacote, a comunicação com o backend Conecta falha no TLS (`CURLE_SSL_CACERT_BADFILE`) — e o sintoma não menciona certificado, aparece só como falha de rede/execução. É a dependência que mais passa batido: **verifique-a explicitamente**.
- **GUI:** servidor gráfico ativo. Em ambiente sem desktop (container, CI), use display virtual (`Xvfb`); via SSH, exige `xauth` no lado remoto e `ssh -X`.
- **Pinpad:** o usuário do processo precisa estar no grupo **`dialout`** para abrir `/dev/ttyACM*`. Sem isso a abertura falha por permissão, não por ausência de hardware.
- Nada disso é necessário no Windows, onde o par correspondente é o runtime do Visual C++ (`VCRUNTIME140.dll`/UCRT).

### 14.4 Diretório de trabalho (afeta as duas plataformas, morde no Linux)

A biblioteca grava arquivos com **caminho relativo** ao diretório de trabalho do processo: log próprio (`dlllog.txt`), log de comunicação com o pinpad (`ppclog.txt`), o **banco local da sessão**, o `config.ini` interno e os arquivos de recibo gerados.

- No Windows a AC quase sempre roda com o CWD na pasta do executável, e o problema não aparece.
- No Linux, iniciar por lançador do desktop, `.desktop`, `systemd` ou de um diretório qualquer coloca o CWD em `/` ou no `$HOME` — os arquivos se espalham e, pior, **uma sessão inicializada antes deixa de ser encontrada**, porque o banco local está em outro diretório.
- **Regra:** a AC deve **fixar o diretório de trabalho** na pasta da aplicação antes do INITIALIZE (`chdir`/equivalente), ou ser lançada sempre a partir dela. Não confie no CWD herdado.

### 14.5 Integridade do artefato

- **Windows:** a AC pode verificar a assinatura **Authenticode** da DLL antes de carregá-la, e é boa prática fazê-lo.
- **Linux:** **não existe equivalente** — não há verificação de assinatura no artefato nem na camada de plataforma. Não escreva código que dependa de um mecanismo inexistente e não deixe a AC "reprovar" a biblioteca por falta de assinatura. Se a integridade for exigida, resolva no **processo de distribuição**: hash publicado (SHA-256) ou assinatura GPG do pacote, conferida na instalação — nunca em tempo de carga como se fosse Authenticode.

### 14.6 Contenção de falhas no Linux (recomendado)

A biblioteca roda **dentro do processo** da AC: uma falha de memória nela derruba a aplicação inteira, sem deixar rastro no log diário (§0.2) — o app simplesmente desaparece.

- Instale handlers para `SIGSEGV`, `SIGBUS`, `SIGFPE`, `SIGILL` e `SIGABRT` que gravem **sinal e pilha de chamadas** no log diário e em `stderr`, e **devolvam o sinal ao handler default** em seguida (para preservar o código de saída e o core dump).
- Dentro do handler use apenas chamadas async-signal-safe (`open`/`write`/`backtrace_symbols_fd`); resolva o caminho do arquivo de log **antes**, na instalação.
- Linke com `-rdynamic` para que a pilha mostre nomes de função. O valor prático é identificar **em qual módulo** foi a falha: quadros em `clientconecta.so` apontam para a biblioteca, não para a AC — informação decisiva ao abrir um chamado.

### 14.7 Sistema de arquivos case-sensitive (Linux)

Relevante para as **imagens do pinpad** (§13.7.1), onde o nome tem tamanho exato de 12 (`PPImageFile`) e 8 (`PPImageName`) caracteres:

- No Linux, `PPIMGTXT.PNG` e `ppimgtxt.png` são **arquivos diferentes**. O sistema não corrige a caixa: se a AC lê o arquivo do disco para gerar o base64, o nome tem de bater exatamente.
- Ao derivar o `PPImageName` (8 chars) a partir do `PPImageFile` (12 chars), **preserve a caixa** do nome original em vez de normalizar para maiúsculas/minúsculas por conta própria.
- Vale o mesmo para caminhos de `config.json` e do artefato: use `/` como separador e não conte com correção automática de caixa.

### 14.8 GUI e threads no Linux

A regra de §0.2.1 continua valendo — chamada bloqueante fora da thread de UI, callback marshalado para a thread de UI — mas o mecanismo é específico do toolkit:

- **wxWidgets:** `wxQueueEvent` com `wxThreadEvent` (o único caminho seguro entre threads).
- **Qt:** `QMetaObject::invokeMethod` com `Qt::QueuedConnection`, ou sinal/slot entre threads.
- **GTK:** `g_idle_add` / `g_main_context_invoke`.

Nunca toque em widget diretamente da thread do callback: GTK e Qt não são thread-safe para UI, e o sintoma é travamento ou corrupção de tela, não uma exceção clara.

### 14.9 Carga e descarga no Linux — o `dlopen` pode matar o processo, e o `dlclose` mata (REGRA DURA)

No Linux a `clientconecta.so` tem **construtor e destrutor de biblioteca** (`__attribute__((constructor))` /
`((destructor))`), além de um cleanup registrado por `__cxa_atexit`. Ou seja: **código da biblioteca roda antes
da primeira chamada da AC e depois da última**, fora do contrato de §1 a §13. É o equivalente Linux do
`DllMain`/`DLL_PROCESS_DETACH` do Windows, mas com consequências diferentes.

#### O construtor roda dentro do `dlopen` — e pode encerrar a AC

Ao carregar, antes de devolver o handle, a biblioteca:

1. abre e trava (`flock`, `LOCK_EX | LOCK_NB`) o arquivo `/run/user/<uid>/clientconecta.lock`;
2. inicializa o módulo interno (INI, locks) e o pipeline de log.

Se **qualquer** um desses passos falhar, o construtor escreve em **`stderr`** e chama **`_exit(1)`**.

- **Consequência 1 — não existe "erro de carga" tratável.** O `dlopen` não retorna `NULL`: o **processo da AC
  termina** ali, com código 1, sem exceção, sem `dlerror()`, sem log diário. A AC "simplesmente desaparece", que
  é exatamente o sintoma de §14.6.
- **Consequência 2 — uma instância por usuário.** O lock é exclusivo e não-bloqueante. Uma **segunda** aplicação
  (ou uma segunda janela do mesmo app, ou o app de teste junto do app de venda) que carregue a biblioteca com o
  mesmo usuário **morre no `dlopen`**. Não é fila de espera, é morte imediata.
- **Regras:**
  - **SEMPRE carregue a biblioteca num ponto identificável**, com registro no log diário **antes** e **depois**
    do `dlopen`. Só a ausência da linha "depois" distingue "morreu na carga" de "nunca tentou".
  - **SEMPRE capture o `stderr`** do processo (redirecione para arquivo ou para o log diário). A única
    explicação da morte está lá — o log diário não recebe nada.
  - **NUNCA** presuma que duas instâncias podem conviver. Se o produto precisa disso, é requisito para o
    fornecedor da biblioteca, não contornável na AC.
  - O `flock` é liberado pelo kernel quando o processo termina, inclusive em crash. O arquivo de lock existir
    **não** significa que há instância ativa — não o apague "para limpar".

#### O destrutor roda no `dlclose` e no `exit()` — e quebra o processo

`dlclose` (e também um `exit()` normal, via `__cxa_atexit`) dispara o shutdown interno da biblioteca, que fecha
a porta do pinpad e **fecha o banco SQLite** — **sem antes parar as threads internas de rede** que o
INITIALIZE (001) deixa rodando em segundo plano (renovação de token, gerenciador de comunicação). O fechamento
do banco corre contra essas threads vivas.

**Medido, não suposto** — `SIGSEGV` (sinal 11). A cadeia, com os quadros da **sua** aplicação à
esquerda e os da biblioteca resumidos:

```
… → ~SuaJanela() → SeuUnload() → dlclose
      → ld-linux (fini) → [destrutor interno da biblioteca]
        → [fechamento do banco local] → SIGSEGV
```

O que a pilha prova, e é o que importa para a AC: o `dlclose` **da sua** aplicação dispara, por dentro
do `ld-linux`, o destrutor da biblioteca, e é lá que quebra. Não há nada a corrigir no seu código além
de **não chamar `dlclose`**.

- **NUNCA chame `dlclose`** numa aplicação que tenha inicializado a sessão (001). Não há ordem de chamadas do
  contrato que torne isso seguro: o UNINSTALL (003) resolveria o banco, mas **003 não pode ser disparado ao
  sair** (§0.4) — ele apaga a sessão.
- **NUNCA encerre com `exit()` nem retornando de `main`.** Os dois executam o handler de `__cxa_atexit` e caem
  no **mesmo** caminho. Isso vale igualmente para o destrutor implícito de um objeto que guarde o handle: um
  `~Frame()` que chame `dlclose` é o caso reproduzido acima.
- **SEMPRE encerre o processo com `_exit()` / `_Exit()`** (ou o equivalente da linguagem que **não** roda
  handlers de `atexit` nem destrutores estáticos). O SO recupera memória, descritores e sockets; nada da
  biblioteca precisa ser desmontado.
- **SEMPRE concentre o encerramento num único ponto.** Todo caminho de saída — item "Sair" do menu, botão
  "Sair", **`X` da barra de título / `WM_DELETE_WINDOW`**, `Ctrl+C`, sinal — deve convergir para o mesmo
  handler. Dois caminhos de saída divergentes significam que um deles ainda passa pelo `dlclose`; em GUI o `X`
  é o que costuma escapar, porque o toolkit destrói a janela pelo fluxo padrão (em wxWidgets,
  `wxEVT_CLOSE_WINDOW` → `Destroy()` → destrutor do frame).
- **SEMPRE registre a saída no log diário** antes de encerrar (ex.: `"Encerrando por saída direta (sem
  dlclose)"`), com um comentário no código explicando **por quê**. Sem isso, a primeira pessoa que fizer
  "limpeza de recursos" reintroduz o `dlclose` — ele *parece* a coisa certa a fazer.
- **Isto é específico do Linux.** No Windows o `FreeLibrary` tem sequência própria de teardown no `DllMain`; não
  replique o `_exit` lá sem necessidade, nem conclua que a AC Windows tem o mesmo defeito.

> Referência de detalhes por operação: ver os documentos `op_00X_*.html` e `02_operacoes_overview.html` da análise técnica, e a especificação de integração `especificacao_integracao.html`.
