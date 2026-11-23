# Aula 03: Capturando, enviando e manipulando dados nos componentes Java Swing

> **Curso:** Desenvolvimento de Sistemas  
> **Tecnologia:** Java, Java Swing e Apache NetBeans  
> **Pré-requisitos:** conhecer o editor visual do NetBeans e ter construído as telas de Cadastro de Usuários e Cadastro de Produtos.  
> **Objetivo:** aprender a **ler** informações de componentes, **enviar** valores para eles, **validar** entradas, **limpar** formulários e **exibir** resultados com `JOptionPane`.

---

## 1. O que vamos aprender?

Nas aulas anteriores, construímos telas usando componentes Java Swing. Agora faremos esses componentes **trocarem dados com o código Java**.

Ao terminar, você será capaz de:

1. Capturar valores digitados ou selecionados pelo usuário.
2. Preencher componentes utilizando comandos Java.
3. Converter textos em números quando necessário.
4. Identificar opções marcadas em caixas de seleção e botões de opção.
5. Validar dados antes de apresentar um resumo.
6. Exibir mensagens e perguntas com `JOptionPane`.
7. Limpar os campos para começar um novo cadastro.

**Importante:** nesta aula, os dados ainda **não serão gravados em um banco de dados**. Trabalharemos apenas com a interface e a memória da aplicação.

---

## 2. Antes de programar: como trabalhar no NetBeans

Abra um dos projetos anteriores e localize seu formulário `JFrame`.

1. Abra o formulário na aba **Design**.
2. Clique no componente desejado.
3. Em **Properties → Code**, ou na propriedade correspondente do editor, configure o **Variable Name**. Você também pode renomear o componente na janela **Inspector** usando **Change Variable Name**.
4. Dê dois cliques em um botão para criar seu evento `actionPerformed`.
5. Insira o código **dentro do método de evento criado pelo NetBeans**.

### Padrão de nomes que usaremos

| Prefixo | Exemplo | Componente |
|---|---|---|
| `lbl` | `lblResultado` | `JLabel` |
| `txt` | `txtDescricao` | `JTextField` |
| `ftxt` | `ftxtTelefone` | `JFormattedTextField` |
| `pwd` | `pwdSenha` | `JPasswordField` |
| `spn` | `spnEstoque` | `JSpinner` |
| `cmb` | `cmbFornecedor` | `JComboBox` |
| `chk` | `chkAtivo` | `JCheckBox` |
| `rdb` | `rdbPerecivelSim` | `JRadioButton` |
| `grp` | `grpPerecivel` | `ButtonGroup` |
| `btn` | `btnCadastrar` | `JButton` |

> **Atenção:** os nomes nos códigos são exemplos. Se você deu outros nomes aos componentes, substitua pelos nomes reais. **Não edite diretamente o método `initComponents()`**, pois o NetBeans o gera automaticamente.

---

## 3. Dois movimentos fundamentais

Em uma interface gráfica, usamos dois tipos de comando:

**Capturar (ler):** pegar o conteúdo de um componente e guardar em uma variável Java.

```java
String descricao = txtDescricao.getText();
```

**Enviar (escrever):** mudar o conteúdo exibido no componente.

```java
txtDescricao.setText("Mouse sem fio");
```

Em geral, métodos `get...()` **obtêm** informações e métodos `set...()` **definem** informações.

---

## 4. JLabel: mostrar informações na tela

O `JLabel` normalmente apresenta títulos, instruções, avisos ou resultados.

```java
// Enviar um texto ao JLabel
lblResultado.setText("Cadastro pronto para preenchimento");

// Capturar o texto exibido no JLabel
String mensagem = lblResultado.getText();

// Alterar a cor do texto
lblResultado.setForeground(java.awt.Color.BLUE);
```

### Exemplo: uma saudação

```java
String nome = txtNome.getText().trim();
lblResultado.setText("Bem-vindo(a), " + nome + "!");
```

**Teste:** digite um nome, clique no botão e observe o `JLabel` sendo atualizado.

---

## 5. JTextField: ler e preencher campos de texto

Usado para descrição, nome, e-mail e outras informações textuais.

```java
// Capturar texto
String nome = txtNome.getText();

// Remover espaços desnecessários no começo e no fim
nome = nome.trim();

// Enviar texto
 txtNome.setText("Ana Silva");

// Limpar texto
 txtNome.setText("");

// Verificar se ficou vazio
if (txtNome.getText().trim().isEmpty()) {
    JOptionPane.showMessageDialog(this, "Informe o nome.");
}
```

### Exemplo: alterar texto para maiúsculas

```java
String nome = txtNome.getText().trim();
txtNome.setText(nome.toUpperCase());
```

---

## 6. JFormattedTextField: capturar textos com máscara

O `JFormattedTextField` auxilia na apresentação de valores como telefones, datas e quantias.

### Exemplo A: telefone

Considere um campo `ftxtTelefone` com máscara configurada no NetBeans.

```java
String telefone = ftxtTelefone.getText();
JOptionPane.showMessageDialog(this, "Telefone informado: " + telefone);

// Preencher o campo usando apenas os dígitos da máscara
ftxtTelefone.setText("51999998888");

// Limpar o conteúdo
ftxtTelefone.setValue(null);
```

**Atenção:** com máscaras, o texto exibido pode conter espaços e símbolos mesmo quando o usuário não preencheu todos os dígitos. **Não basta testar `isEmpty()`**.

Para verificar se um telefone contém 11 dígitos:

```java
String digitos = ftxtTelefone.getText().replaceAll("\\D", "");

if (digitos.length() != 11) {
    JOptionPane.showMessageDialog(this, "Informe um telefone com DDD e 11 dígitos.");
    return;
}
```

### Exemplo B: data de validade (`dd/MM/yyyy`)

```java
String data = ftxtValidade.getText();
JOptionPane.showMessageDialog(this, "Validade digitada: " + data);

ftxtValidade.setText("25122027"); // Se a máscara aceitar oito dígitos
```

Uma máscara controla o **formato**, mas não garante que a data exista. Por exemplo, `31/02/2027` pode passar por uma máscara simples. Para validar a data real, use `LocalDate`:

```java
try {
    java.time.format.DateTimeFormatter formato =
        java.time.format.DateTimeFormatter.ofPattern("dd/MM/uuuu")
            .withResolverStyle(java.time.format.ResolverStyle.STRICT);

    java.time.LocalDate validade = java.time.LocalDate.parse(
        ftxtValidade.getText(), formato);

    JOptionPane.showMessageDialog(this, "Data válida: " + validade);
} catch (java.time.format.DateTimeParseException ex) {
    JOptionPane.showMessageDialog(this, "Data de validade inválida.");
}
```

### Exemplo C: valores monetários

Um campo monetário pode ser criado com `NumberFormatter` ou com outra configuração de formatação. O modo correto de obter o número **depende de como o campo foi configurado**.

**Se `ftxtCompra` estiver configurado com um `NumberFormatter` que retorna `Number`:**

```java
try {
    ftxtCompra.commitEdit(); // Tenta confirmar o texto digitado
    Number numero = (Number) ftxtCompra.getValue();

    if (numero == null) {
        JOptionPane.showMessageDialog(this, "Informe o valor de compra.");
        return;
    }

    double compra = numero.doubleValue();
    JOptionPane.showMessageDialog(this, "Compra: R$ " + compra);
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Valor de compra inválido.");
}
```

Para preencher um campo numérico com `NumberFormatter`:

```java
ftxtCompra.setValue(150.00);
ftxtVenda.setValue(199.90);
```

> **Não copie a conversão monetária sem verificar a configuração do campo.** Se o exercício anterior usou uma máscara de texto em vez de `NumberFormatter`, `getValue()` poderá retornar `String`; nesse caso, precisamos adaptar a conversão. **Não remova vírgulas e pontos indiscriminadamente**, pois isso pode alterar o valor financeiro.

---

## 7. JPasswordField: capturar uma senha

O `JPasswordField` oculta visualmente os caracteres digitados.

```java
char[] senha = pwdSenha.getPassword();

if (senha.length == 0) {
    JOptionPane.showMessageDialog(this, "Informe uma senha.");
    return;
}

// Apagar os caracteres do vetor após seu uso
java.util.Arrays.fill(senha, '\0');

// Limpar o componente
pwdSenha.setText("");
```

Para preencher um campo de senha em uma demonstração local:

```java
pwdSenha.setText("SenhaExemplo123");
```

**Boas práticas:** evite `getText()` nesse componente; prefira `getPassword()`. Não mostre a senha no `JOptionPane`, não registre senhas em logs e não use senhas reais nos exercícios. Em sistemas reais, senhas exigem tratamento e armazenamento seguros.

---

## 8. JSpinner: trabalhar com números

O `JSpinner` é útil para quantidades, idades e valores controlados.

### Exemplo A: idade

Configure o `SpinnerModel` no NetBeans com:

- **Valor inicial:** 18
- **Mínimo:** 18
- **Máximo:** 120
- **Passo:** 1

**Capturar:**

```java
try {
    spnIdade.commitEdit();
    int idade = ((Number) spnIdade.getValue()).intValue();
    JOptionPane.showMessageDialog(this, "Idade: " + idade);
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Idade inválida.");
}
```

**Enviar:**

```java
spnIdade.setValue(25);
```

**Limpar ou redefinir:**

```java
spnIdade.setValue(18);
```

### Exemplo B: estoque

```java
try {
    spnEstoque.commitEdit();
    int estoque = ((Number) spnEstoque.getValue()).intValue();
    spnEstoque.setValue(estoque + 1);
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Estoque inválido.");
}
```

> `commitEdit()` é útil porque o usuário pode ter digitado um valor no editor do `JSpinner` sem ainda ter confirmado a edição.

---

## 9. JComboBox: recuperar e definir uma opção

No Cadastro de Produtos, configure a propriedade **model** diretamente no NetBeans:

```text
Selecione um fornecedor
Fornecedor Alfa
Fornecedor Beta
Fornecedor Gama
Fornecedor Delta
Fornecedor Ômega
```

**Capturar:**

```java
String fornecedor = (String) cmbFornecedor.getSelectedItem();
```

**Enviar por texto:**

```java
cmbFornecedor.setSelectedItem("Fornecedor Gama");
```

**Enviar por posição:**

```java
cmbFornecedor.setSelectedIndex(0);
```

**Validar opção escolhida:**

```java
if (cmbFornecedor.getSelectedIndex() <= 0) {
    JOptionPane.showMessageDialog(this, "Selecione um fornecedor.");
    return;
}
```

> O índice começa em **zero**. Se a primeira opção for a instrução `Selecione um fornecedor`, ela não deve ser considerada uma escolha válida.

---

## 10. JCheckBox: opções independentes

O `JCheckBox` pode indicar, por exemplo, se um produto está ativo ou se o usuário aceita receber avisos.

```java
// Capturar
boolean receberAvisos = chkAvisos.isSelected();

// Marcar
chkAvisos.setSelected(true);

// Desmarcar
chkAvisos.setSelected(false);

// Transformar o estado em texto
String situacao = chkAvisos.isSelected() ? "Sim" : "Não";
```

Exemplo de mensagem:

```java
JOptionPane.showMessageDialog(this,
    "Deseja receber avisos? " + (chkAvisos.isSelected() ? "Sim" : "Não"));
```

---

## 11. JRadioButton com ButtonGroup: escolha única

No Cadastro de Produtos, vamos usar:

- `rdbPerecivelSim`
- `rdbPerecivelNao`
- `grpPerecivel` (`ButtonGroup`)

Pelo editor visual, inclua **ambos os JRadioButton no mesmo ButtonGroup**. Assim, somente uma opção poderá ser marcada por vez.

**Capturar:**

```java
String perecivel;

if (rdbPerecivelSim.isSelected()) {
    perecivel = "Sim";
} else if (rdbPerecivelNao.isSelected()) {
    perecivel = "Não";
} else {
    perecivel = "Não informado";
}
```

**Enviar:**

```java
rdbPerecivelSim.setSelected(true);
// ou
rdbPerecivelNao.setSelected(true);
```

**Desmarcar todas as opções:**

```java
grpPerecivel.clearSelection();
```

> Se você não colocou os botões no mesmo `ButtonGroup`, os dois poderão ficar selecionados ao mesmo tempo. Confira a configuração no Inspector do NetBeans.

---

## 12. JButton: executar ações com um clique

Os botões executam os comandos definidos em eventos como `actionPerformed`.

No NetBeans:

1. Acesse **Design**.
2. Dê dois cliques no botão `btnCadastrar`.
3. No método criado, adicione:

```java
JOptionPane.showMessageDialog(this, "Você clicou em Cadastrar!");
```

Você também pode alterar as propriedades do botão por código:

```java
btnCadastrar.setText("Salvar cadastro");
btnCadastrar.setBackground(new java.awt.Color(46, 125, 50));
btnCadastrar.setForeground(java.awt.Color.WHITE);
btnCadastrar.setEnabled(true);
```

> Em determinados temas visuais (Look and Feel), a cor de fundo pode não aparecer da maneira esperada. O resultado depende do tema ativo.

---

## 13. JOptionPane: mostrar mensagens e fazer perguntas

### Mensagem simples

```java
JOptionPane.showMessageDialog(this, "Operação realizada!");
```

### Mensagem informativa

```java
JOptionPane.showMessageDialog(this,
    "Produto pronto para cadastro.",
    "Informação",
    JOptionPane.INFORMATION_MESSAGE);
```

### Mensagem de erro

```java
JOptionPane.showMessageDialog(this,
    "Preencha os campos obrigatórios.",
    "Atenção",
    JOptionPane.ERROR_MESSAGE);
```

### Pergunta com Sim e Não

```java
int resposta = JOptionPane.showConfirmDialog(
    this,
    "Realmente deseja excluir?",
    "Confirmar exclusão",
    JOptionPane.YES_NO_OPTION,
    JOptionPane.QUESTION_MESSAGE);

if (resposta == JOptionPane.YES_OPTION) {
    JOptionPane.showMessageDialog(this, "Exclusão confirmada.");
} else {
    JOptionPane.showMessageDialog(this, "Exclusão cancelada.");
}
```

### Pedir um texto ao usuário

```java
String observacao = JOptionPane.showInputDialog(this, "Digite uma observação:");

if (observacao != null) { // null significa que o usuário cancelou
    JOptionPane.showMessageDialog(this, "Observação: " + observacao);
}
```

---

# Parte prática 1: Cadastro de Usuários

## 14. Exemplo guiado: ler a tela e mostrar um resumo

**Componentes esperados** (adapte os nomes aos do seu projeto):

| Componente | Nome sugerido |
|---|---|
| Nome | `txtNome` |
| Telefone com máscara | `ftxtTelefone` |
| Senha | `pwdSenha` |
| Idade, de 18 a 120 | `spnIdade` |
| Perfil com item inicial `Selecione` | `cmbPerfil` |
| Receber avisos | `chkAvisos` |
| Contato por e-mail | `rdbContatoEmail` |
| Contato por telefone | `rdbContatoTelefone` |
| Grupo dos botões de contato | `grpContato` |
| Mensagem no formulário | `lblResultado` |
| Botão para resumir | `btnCadastrar` |

### Código do botão Cadastrar

Cole **dentro** do evento `actionPerformed` de `btnCadastrar`:

```java
String nome = txtNome.getText().trim();
String telefone = ftxtTelefone.getText();
String digitosTelefone = telefone.replaceAll("\\D", "");

if (nome.isEmpty()) {
    JOptionPane.showMessageDialog(this, "Informe o nome.");
    txtNome.requestFocusInWindow();
    return;
}

if (digitosTelefone.length() != 11) {
    JOptionPane.showMessageDialog(this, "Informe telefone com DDD e 11 dígitos.");
    return;
}

char[] senha = pwdSenha.getPassword();
boolean senhaPreenchida = senha.length > 0;
java.util.Arrays.fill(senha, '\0');

if (!senhaPreenchida) {
    JOptionPane.showMessageDialog(this, "Informe uma senha.");
    return;
}

int idade;
try {
    spnIdade.commitEdit();
    idade = ((Number) spnIdade.getValue()).intValue();
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Idade inválida.");
    return;
}

if (idade < 18 || idade > 120) {
    JOptionPane.showMessageDialog(this, "Idade fora do intervalo permitido.");
    return;
}

if (cmbPerfil.getSelectedIndex() <= 0) {
    JOptionPane.showMessageDialog(this, "Selecione um perfil.");
    return;
}

String perfil = (String) cmbPerfil.getSelectedItem();
String avisos = chkAvisos.isSelected() ? "Sim" : "Não";

String contato;
if (rdbContatoEmail.isSelected()) {
    contato = "E-mail";
} else if (rdbContatoTelefone.isSelected()) {
    contato = "Telefone";
} else {
    JOptionPane.showMessageDialog(this, "Selecione a forma de contato.");
    return;
}

String resumo = "Nome: " + nome
    + "\nTelefone: " + telefone
    + "\nIdade: " + idade
    + "\nPerfil: " + perfil
    + "\nReceber avisos: " + avisos
    + "\nContato: " + contato;

JOptionPane.showMessageDialog(this, resumo,
    "Resumo do usuário", JOptionPane.INFORMATION_MESSAGE);

lblResultado.setText("Dados de " + nome + " conferidos com sucesso!");
```

**Observe:** a senha é verificada, mas **não é exibida** no resumo.

### Exercício guiado: preencher automaticamente

Crie um botão `btnExemplo` e adicione:

```java
txtNome.setText("Marina Oliveira");
ftxtTelefone.setText("51987654321");
pwdSenha.setText("SenhaDeTeste123");
spnIdade.setValue(24);
cmbPerfil.setSelectedIndex(1);
chkAvisos.setSelected(true);
rdbContatoEmail.setSelected(true);
lblResultado.setText("Dados de exemplo preenchidos.");
```

> A senha acima é fictícia, usada somente na demonstração. Não use credenciais reais.

### Exercício guiado: limpar o formulário

Crie um botão `btnLimpar` e adicione:

```java
txtNome.setText("");
ftxtTelefone.setValue(null);
pwdSenha.setText("");
spnIdade.setValue(18);
cmbPerfil.setSelectedIndex(0);
chkAvisos.setSelected(false);
grpContato.clearSelection();
lblResultado.setText("Formulário limpo.");
txtNome.requestFocusInWindow();
```

---

# Parte prática 2: Cadastro de Produtos

## 15. Exemplo guiado: capturar os dados de um produto

**Componentes esperados:**

| Campo | Nome sugerido | Configuração |
|---|---|---|
| Descrição | `txtDescricao` | `JTextField` |
| Estoque | `spnEstoque` | Mínimo 0, máximo 10000, passo 1 |
| Valor de compra | `ftxtCompra` | `JFormattedTextField` com `NumberFormatter` numérico |
| Valor de venda | `ftxtVenda` | `JFormattedTextField` com `NumberFormatter` numérico |
| Perecível: Sim | `rdbPerecivelSim` | Incluído em `grpPerecivel` |
| Perecível: Não | `rdbPerecivelNao` | Incluído em `grpPerecivel` |
| Validade | `ftxtValidade` | Máscara `dd/MM/yyyy` |
| Fornecedor | `cmbFornecedor` | Primeiro item: `Selecione um fornecedor` |
| Informação | `lblResultado` | `JLabel` |

### Passo 1: configurar os campos monetários no NetBeans

Neste exemplo, **valor de compra e valor de venda precisam retornar objetos `Number`**. Use o `JFormattedTextField` com um **NumberFormatter** para valores numéricos. Se os seus campos estiverem configurados apenas com `MaskFormatter` textual, essa etapa precisa ser alterada antes de usar o código abaixo.

Uma alternativa é definir o formatador no construtor do `JFrame`, **logo depois de `initComponents();`**, preservando o código gerado pelo editor:

```java
java.text.NumberFormat formato =
    java.text.NumberFormat.getNumberInstance(new java.util.Locale("pt", "BR"));
formato.setMinimumFractionDigits(2);
formato.setMaximumFractionDigits(2);

javax.swing.text.NumberFormatter formatterCompra =
    new javax.swing.text.NumberFormatter((java.text.NumberFormat) formato.clone());
formatterCompra.setValueClass(Double.class);
formatterCompra.setAllowsInvalid(true);

javax.swing.text.NumberFormatter formatterVenda =
    new javax.swing.text.NumberFormatter((java.text.NumberFormat) formato.clone());
formatterVenda.setValueClass(Double.class);
formatterVenda.setAllowsInvalid(true);

ftxtCompra.setFormatterFactory(new javax.swing.text.DefaultFormatterFactory(formatterCompra));
ftxtVenda.setFormatterFactory(new javax.swing.text.DefaultFormatterFactory(formatterVenda));
ftxtCompra.setValue(0.0);
ftxtVenda.setValue(0.0);
```

**Atenção:** este exemplo trabalha com `double` por simplicidade didática. Para sistemas financeiros reais, prefira `BigDecimal` e regras explícitas de arredondamento.

### Passo 2: capturar, validar e mostrar o produto

Cole no `actionPerformed` do botão `btnCadastrar`:

```java
String descricao = txtDescricao.getText().trim();

if (descricao.isEmpty()) {
    JOptionPane.showMessageDialog(this, "Informe a descrição.");
    txtDescricao.requestFocusInWindow();
    return;
}

int estoque;
double compra;
double venda;

try {
    spnEstoque.commitEdit();
    ftxtCompra.commitEdit();
    ftxtVenda.commitEdit();

    estoque = ((Number) spnEstoque.getValue()).intValue();
    Number numeroCompra = (Number) ftxtCompra.getValue();
    Number numeroVenda = (Number) ftxtVenda.getValue();

    if (numeroCompra == null || numeroVenda == null) {
        JOptionPane.showMessageDialog(this, "Informe os dois valores.");
        return;
    }

    compra = numeroCompra.doubleValue();
    venda = numeroVenda.doubleValue();
} catch (java.text.ParseException | ClassCastException ex) {
    JOptionPane.showMessageDialog(this, "Revise estoque e valores monetários.");
    return;
}

if (estoque < 0 || estoque > 10000 || compra < 0 || venda < 0
        || !Double.isFinite(compra) || !Double.isFinite(venda)) {
    JOptionPane.showMessageDialog(this, "Estoque ou valores fora do permitido.");
    return;
}

if (!rdbPerecivelSim.isSelected() && !rdbPerecivelNao.isSelected()) {
    JOptionPane.showMessageDialog(this, "Informe se o produto é perecível.");
    return;
}

String perecivel = rdbPerecivelSim.isSelected() ? "Sim" : "Não";
String validade = "Não se aplica";

if (rdbPerecivelSim.isSelected()) {
    try {
        java.time.format.DateTimeFormatter formatoData =
            java.time.format.DateTimeFormatter.ofPattern("dd/MM/uuuu")
                .withResolverStyle(java.time.format.ResolverStyle.STRICT);

        java.time.LocalDate data = java.time.LocalDate.parse(
            ftxtValidade.getText(), formatoData);
        validade = data.format(formatoData);
    } catch (java.time.format.DateTimeParseException ex) {
        JOptionPane.showMessageDialog(this, "Informe uma validade válida.");
        return;
    }
}

if (cmbFornecedor.getSelectedIndex() <= 0) {
    JOptionPane.showMessageDialog(this, "Selecione um fornecedor.");
    return;
}

String fornecedor = (String) cmbFornecedor.getSelectedItem();
double lucroUnitario = venda - compra;

String resumo = String.format(new java.util.Locale("pt", "BR"),
    "Descrição: %s\nEstoque: %d\nCompra: R$ %.2f"
    + "\nVenda: R$ %.2f\nLucro unitário estimado: R$ %.2f"
    + "\nPerecível: %s\nValidade: %s\nFornecedor: %s",
    descricao, estoque, compra, venda, lucroUnitario,
    perecivel, validade, fornecedor);

JOptionPane.showMessageDialog(this, resumo,
    "Resumo do produto", JOptionPane.INFORMATION_MESSAGE);
lblResultado.setText("Produto conferido: " + descricao);
```

**Entenda o cálculo:** `venda - compra` indica apenas a diferença unitária entre os dois valores informados. **Não representa lucro líquido**, pois ignora impostos, despesas e outros custos.

### Passo 3: enviar valores aos componentes

Crie `btnExemplo` e adicione:

```java
txtDescricao.setText("Café torrado 500 g");
spnEstoque.setValue(30);
ftxtCompra.setValue(12.50);
ftxtVenda.setValue(18.90);
rdbPerecivelSim.setSelected(true);
ftxtValidade.setText("20122027");
cmbFornecedor.setSelectedItem("Fornecedor Beta");
lblResultado.setText("Exemplo preenchido.");
```

### Passo 4: limpar todos os campos

Crie `btnLimpar` e adicione:

```java
txtDescricao.setText("");
spnEstoque.setValue(0);
ftxtCompra.setValue(0.0);
ftxtVenda.setValue(0.0);
grpPerecivel.clearSelection();
ftxtValidade.setValue(null);
cmbFornecedor.setSelectedIndex(0);
lblResultado.setText("Informe um novo produto.");
txtDescricao.requestFocusInWindow();
```

### Passo 5: implementar Excluir com confirmação

Neste estágio, **Excluir significa solicitar confirmação e limpar a tela**. Não existe registro persistido a ser apagado.

```java
int resposta = JOptionPane.showConfirmDialog(
    this,
    "Realmente deseja excluir?",
    "Confirmação",
    JOptionPane.YES_NO_OPTION,
    JOptionPane.QUESTION_MESSAGE);

if (resposta == JOptionPane.YES_OPTION) {
    txtDescricao.setText("");
    spnEstoque.setValue(0);
    ftxtCompra.setValue(0.0);
    ftxtVenda.setValue(0.0);
    grpPerecivel.clearSelection();
    ftxtValidade.setValue(null);
    cmbFornecedor.setSelectedIndex(0);
    lblResultado.setText("Campos limpos após confirmação.");
    JOptionPane.showMessageDialog(this, "Dados da tela excluídos.");
} else {
    JOptionPane.showMessageDialog(this, "Operação cancelada.");
}
```

### Passo 6: botão Sair

Para manter o padrão dos dois exercícios anteriores, exiba **somente uma mensagem**:

```java
JOptionPane.showMessageDialog(this, "Você clicou em Sair!");
```

**O formulário permanece aberto.**

---

## 16. Tabela de consulta rápida

| Componente | Capturar | Enviar / modificar |
|---|---|---|
| `JLabel` | `getText()` | `setText("...")` |
| `JTextField` | `getText()` | `setText("...")` |
| `JFormattedTextField` | `getText()` ou `getValue()` | `setText("...")` ou `setValue(...)` |
| `JPasswordField` | `getPassword()` | `setText("...")` |
| `JSpinner` | `getValue()` | `setValue(...)` |
| `JComboBox` | `getSelectedItem()` | `setSelectedItem(...)` |
| `JCheckBox` | `isSelected()` | `setSelected(true/false)` |
| `JRadioButton` | `isSelected()` | `setSelected(true/false)` |
| `ButtonGroup` | `getSelection()` | `clearSelection()` |
| `JButton` | Clique no `actionPerformed` | `setText()`, `setEnabled()` |
| `JOptionPane` | `showInputDialog()`, `showConfirmDialog()` | `showMessageDialog()` |

---

# Exercícios de fixação

## 17. Nível 1: comandos básicos

**Exercício 1. Saudação personalizada**  
Crie um formulário com `JTextField`, `JLabel` e botão **Saudar**. Ao clicar, capture o nome e mostre no `JLabel`: `Olá, NOME!`. Se estiver vazio, avise com `JOptionPane`.

**Exercício 2. Preencher e limpar**  
Crie dois botões: **Preencher exemplo** e **Limpar**. O primeiro deve colocar um nome fictício no `JTextField`, e o segundo deve apagar o texto e mudar o `JLabel` para `Aguardando dados`.

**Exercício 3. Idade controlada**  
Use `JSpinner` com mínimo 18 e máximo 120. Crie um botão **Verificar idade** que exiba a idade selecionada e um botão **Redefinir** que volte para 18.

**Exercício 4. Seleção de fornecedor**  
Crie um `JComboBox` com cinco fornecedores digitados na propriedade `model`. Faça um botão mostrar o fornecedor selecionado. Impeça que a primeira opção, `Selecione um fornecedor`, seja aceita.

## 18. Nível 2: decisões e validações

**Exercício 5. Produto perecível**  
Crie dois `JRadioButton` para Sim e Não, conectados ao mesmo `ButtonGroup`. Ao clicar em **Consultar**, exiba se o produto é perecível. Se não houver escolha, peça que o aluno selecione uma opção.

**Exercício 6. Preferências de usuário**  
Crie dois `JCheckBox`: **Receber e-mail** e **Receber SMS**. Permita marcar nenhum, um ou ambos. Mostre um resumo com as escolhas feitas.

**Exercício 7. Telefone formatado**  
Utilize um `JFormattedTextField` para telefone com DDD. Valide se foram informados 11 dígitos antes de mostrar o telefone no `JOptionPane`.

**Exercício 8. Conferência de senha**  
Use `JPasswordField` e um botão **Validar**. Se a senha tiver menos de 8 caracteres, avise. Caso contrário, exiba `Senha com tamanho permitido`. **Não exiba a senha digitada.**

## 19. Nível 3: integração de componentes

**Exercício 9. Calculadora de margem simples**  
Na tela de Produtos, capture os valores de compra e venda. Mostre a diferença unitária entre eles. Se a venda for menor que a compra, exiba uma mensagem de atenção. Trabalhe com campos numéricos configurados conforme o exemplo da aula.

**Exercício 10. Resumo completo do produto**  
Capture descrição, estoque, compra, venda, perecível, validade e fornecedor. Valide os dados obrigatórios. Mostre um único `JOptionPane` com um resumo organizado.

**Exercício 11. Formulário inteligente**  
Quando o usuário marcar **Não perecível**, desabilite o campo de validade com `ftxtValidade.setEnabled(false)`. Quando marcar **Perecível**, habilite com `setEnabled(true)`. Faça isso nos eventos dos dois `JRadioButton`.

**Exercício 12. Excluir sem apagar acidentalmente**  
No botão Excluir, pergunte `Realmente deseja excluir?`. Se a resposta for **Sim**, limpe os campos e exiba a confirmação. Se for **Não** ou a janela for fechada, preserve os valores digitados.

## 20. Desafio final: Cadastro de Produtos 2.0

Evolua o projeto de Cadastro de Produtos criado na aula anterior. A tela deverá permitir:

1. Digitar uma descrição obrigatória.
2. Informar estoque entre 0 e 10.000.
3. Inserir valores numéricos de compra e venda.
4. Selecionar se o produto é perecível.
5. Informar uma data válida quando for perecível.
6. Selecionar um dos cinco fornecedores.
7. Usar **Cadastrar** para validar e exibir um resumo.
8. Usar **Preencher exemplo** para inserir dados automaticamente.
9. Usar **Limpar** para restaurar os valores iniciais.
10. Usar **Excluir** com confirmação antes de limpar.
11. Usar **Sair** para exibir a mensagem do botão, mantendo a janela aberta.
12. Exibir no `JLabel` uma informação sobre a última ação realizada.

### Critérios de avaliação sugeridos

| Critério | Pontuação |
|---|---:|
| Interface organizada e nomes dos componentes | 1,0 |
| Captura correta de textos, números e seleções | 2,0 |
| Preenchimento automático dos componentes | 1,5 |
| Validações e tratamento de erros | 2,0 |
| Resumo do cadastro no `JOptionPane` | 1,5 |
| Limpeza, confirmação de exclusão e mensagem de saída | 2,0 |
| **Total** | **10,0** |

---

## 21. Perguntas de revisão

1. Qual é a diferença entre `getText()` e `setText()`?
2. Por que o `JPasswordField` usa `getPassword()`?
3. Por que precisamos converter o valor de um `JSpinner` para `Number` ou `int`?
4. Qual a diferença entre `getSelectedItem()` e `getSelectedIndex()`?
5. Qual método informa se um `JCheckBox` está marcado?
6. Para que serve o `ButtonGroup`?
7. O que significa o índice `0` de um `JComboBox`?
8. Qual a diferença entre `showMessageDialog()` e `showConfirmDialog()`?
9. Por que uma máscara `dd/MM/yyyy` não garante que a data exista?
10. Por que é importante validar campos antes de exibir o resumo?
11. Quando devemos utilizar `commitEdit()` em campos formatados e spinners?
12. Por que o botão Excluir desta aula não apaga um registro no banco de dados?

---

## 22. Problemas comuns e soluções

| Problema | Possível causa | O que fazer |
|---|---|---|
| `cannot find symbol` | Nome de variável diferente no projeto | Confira o nome no Inspector |
| `ClassCastException` no campo monetário | O campo devolve texto em vez de `Number` | Configure `NumberFormatter` ou adapte a conversão |
| `ParseException` | Texto incompatível com o formatador | Trate o erro e peça nova entrada |
| Os dois `JRadioButton` ficam marcados | Não estão no mesmo `ButtonGroup` | Associe ambos ao grupo |
| `JComboBox` aceita `Selecione...` | Falta validar o índice | Verifique `getSelectedIndex() <= 0` |
| Data inválida aceita | A máscara valida formato, não calendário | Use `LocalDate` com validação estrita |
| Spinner mostra um número e lê outro | Edição ainda não confirmada | Use `commitEdit()` antes de `getValue()` |
| Alterações desaparecem no formulário | Código colocado em região gerada | Programe nos eventos ou após `initComponents()` |

---

## 23. Encerramento

Nesta aula, avançamos da construção visual para a **interação real com os componentes**. Aprendemos que uma interface gráfica não serve apenas para exibir campos: ela pode receber dados, modificá-los, realizar validações e apresentar resultados.

**Próxima etapa sugerida:** organizar o código em métodos reutilizáveis, criar objetos `Usuario` e `Produto` e, posteriormente, integrar os formulários a um banco de dados PostgreSQL.

**Bom trabalho e bons estudos!** ☕💻
