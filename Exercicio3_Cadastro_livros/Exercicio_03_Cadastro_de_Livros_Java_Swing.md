# Exercício 03 | Cadastro de Livros com Java Swing

**Disciplina:** Desenvolvimento de Sistemas  
**Ambiente:** Java, Apache NetBeans e editor visual Swing  
**Professor:** Éder Silva  
**Pré requisitos:** aulas de componentes Swing e captura de dados  
**Proposta:** desenvolver uma tela funcional, sem banco de dados.

## 1. Nosso desafio

Nesta atividade, vamos construir um **Cadastro de Livros** para uma biblioteca digital. Utilizaremos os componentes que já estudamos, aprenderemos a coletar as informações digitadas e exibiremos os dados com `JOptionPane`.

**Importante:** nesta etapa, cadastrar significa **validar e apresentar os dados na tela**. Nada será gravado em banco de dados ou arquivo. A senha será usada apenas para verificar se o usuário preencheu o campo. **Nunca vamos exibi-la na mensagem de resumo.**

### Requisitos

1. Informar **nome do livro** e **autor**.
2. Informar uma **senha de acesso à leitura online**.
3. Selecionar o **ano de edição** com `JSpinner`.
4. Informar o **valor do livro** com `JFormattedTextField`.
5. Escolher a **editora** em um `JComboBox` com dez opções inseridas pelas propriedades do componente.
6. Escolher o **formato da publicação** com `JRadioButton` e `ButtonGroup`: Físico, Digital ou Ambos.
7. Marcar duas opções independentes com `JCheckBox`: Disponível para leitura online e Livro em promoção.
8. Criar três botões coloridos: **Cadastrar**, **Excluir** e **Sair**.
9. Exibir mensagens usando `JOptionPane`, com confirmação no botão Excluir.

## 2. Modelo visual da tela

A tela abaixo é uma **referência de organização**. Não é uma captura real do NetBeans, e cada aluno pode personalizar o tamanho e as cores.

![Exemplo de interface do Cadastro de Livros](cadastro_livros_imagens/tela_cadastro_livros.png)

**Sugestão de layout:** na parte superior, os campos de texto e numéricos; abaixo, os botões de opção e caixas de seleção; no rodapé, os três botões de ação.

## 3. Criando o projeto no NetBeans

1. Abra o **Apache NetBeans**.
2. Acesse **File > New Project**.
3. Selecione **Java with Ant > Java Application** ou a opção equivalente disponível na sua versão. Também é possível utilizar um projeto Java com Maven, desde que o suporte a Swing esteja disponível.
4. Defina o nome do projeto como `CadastroLivrosSwing`.
5. Conclua a criação do projeto.
6. Clique com o botão direito no pacote de código e escolha **New > JFrame Form**.
7. Dê à classe o nome `FrmCadastroLivros`.
8. Na aba **Design**, abra a paleta **Palette** e arraste os componentes para o formulário.

> **Orientação:** se o projeto criar uma classe `Main` automaticamente, podemos deixá-la no projeto e configurar `FrmCadastroLivros` para iniciar a aplicação. Em projetos Ant, isso pode ser ajustado em **Project Properties > Run > Main Class**, ou por meio de uma classe de inicialização que abra o formulário.

## 4. Componentes e nomes das variáveis

No editor visual, use a aba **Properties** para ajustar `text`, `model`, `background` e outras propriedades. Use **Change Variable Name** para definir os identificadores abaixo.

| Informação | Componente | Nome da variável | Configuração |
| --- | --- | --- | --- |
| Título da tela | `JLabel` | `lblTitulo` | Cadastro de Livros |
| Nome do livro | `JTextField` | `txtNomeLivro` | Vazio |
| Autor | `JTextField` | `txtAutor` | Vazio |
| Ano de edição | `JSpinner` | `spnAnoEdicao` | Número inteiro |
| Valor do livro | `JFormattedTextField` | `ftxtValor` | Entrada monetária |
| Editora | `JComboBox<String>` | `cmbEditora` | Dez opções |
| Senha | `JPasswordField` | `pwdLeitura` | Vazio |
| Físico | `JRadioButton` | `rdbFisico` | Selecionado inicialmente |
| Digital | `JRadioButton` | `rdbDigital` | Não selecionado |
| Ambos | `JRadioButton` | `rdbAmbos` | Não selecionado |
| Agrupar formato | `ButtonGroup` | `grupoFormato` | Associar os três radios |
| Leitura online | `JCheckBox` | `chkLeituraOnline` | Não marcado |
| Em promoção | `JCheckBox` | `chkPromocao` | Não marcado |
| Cadastrar | `JButton` | `btnCadastrar` | Fundo verde |
| Excluir | `JButton` | `btnExcluir` | Fundo vermelho |
| Sair | `JButton` | `btnSair` | Fundo azul |

Acrescente os `JLabel` necessários para identificar cada campo. Podemos usar um `JPanel` para agrupar o formulário.

## 5. Configurações de cada componente

### 5.1 Nome e autor com JTextField

Arraste dois campos de texto. Altere os nomes das variáveis para `txtNomeLivro` e `txtAutor`. Deixe o texto inicial vazio.

```java
String nomeLivro = txtNomeLivro.getText().trim();
String autor = txtAutor.getText().trim();
```

O método `getText()` captura o texto e `trim()` remove espaços extras nas extremidades.

### 5.2 Senha com JPasswordField

Insira o campo `pwdLeitura`. O texto digitado aparecerá oculto.

```java
char[] senha = pwdLeitura.getPassword();
boolean senhaPreenchida = senha.length > 0;
java.util.Arrays.fill(senha, '\0');
```

**Atenção:** não vamos mostrar, imprimir ou salvar a senha neste exercício. Em um sistema real, credenciais precisam de proteção adequada e não devem ser armazenadas em texto puro.

### 5.3 Ano de edição com JSpinner

Na propriedade `model` do `spnAnoEdicao`, escolha **SpinnerNumberModel** e configure:

| Propriedade | Valor sugerido |
| --- | --- |
| Initial Value | 2026 |
| Minimum | 1450 |
| Maximum | 2026 |
| Step Size | 1 |

Esses limites são didáticos. Se preferirmos um limite superior que acompanhe o ano atual, podemos definir o modelo por código **depois** de `initComponents()` no construtor:

```java
int anoAtual = java.time.Year.now().getValue();
spnAnoEdicao.setModel(
    new javax.swing.SpinnerNumberModel(anoAtual, 1450, anoAtual, 1)
);
```

Para recuperar o ano:

```java
int ano = (Integer) spnAnoEdicao.getValue();
```

### 5.4 Valor com JFormattedTextField

Acrescente `ftxtValor`. Como dinheiro pode ter centavos, evite usar uma máscara com quantidade fixa de dígitos. Uma opção didática é aceitar números decimais no padrão brasileiro e configurar um `NumberFormatter`.

No **construtor**, após `initComponents()`, inclua:

```java
java.text.NumberFormat formato =
        java.text.NumberFormat.getNumberInstance(new java.util.Locale("pt", "BR"));
formato.setMinimumFractionDigits(2);
formato.setMaximumFractionDigits(2);
formato.setGroupingUsed(false);

javax.swing.text.NumberFormatter formatador =
        new javax.swing.text.NumberFormatter(formato);
formatador.setValueClass(Double.class);
formatador.setAllowsInvalid(true);
formatador.setCommitsOnValidEdit(true);

ftxtValor.setFormatterFactory(
        new javax.swing.text.DefaultFormatterFactory(formatador)
);
ftxtValor.setValue(0.0);
```

Para coletar o valor, primeiro confirmaremos a edição usando `commitEdit()` e depois obteremos o número:

```java
try {
    ftxtValor.commitEdit();
    Number numero = (Number) ftxtValor.getValue();
    double valor = numero.doubleValue();
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Digite um valor válido.");
}
```

Podemos digitar, por exemplo, `59,90`. Em uma aplicação comercial, o ideal é trabalhar com `BigDecimal` para valores monetários. Aqui usamos `double` para facilitar o primeiro contato com o componente.

### 5.5 Editora com JComboBox

Selecione `cmbEditora` e, em **Properties > model**, clique nos três pontos. Insira **manualmente**, uma opção por linha:

```text
Selecione uma editora
Companhia das Letras
Grupo Editorial Record
Sextante
Arqueiro
Intrínseca
Rocco
HarperCollins Brasil
Editora Planeta
DarkSide Books
Editora Globo
```

São **dez editoras ou grupos editoriais de destaque no Brasil**, sem pretensão de representar uma classificação exata das dez maiores por faturamento. A opção inicial é apenas um convite à seleção.

```java
String editora = cmbEditora.getSelectedItem().toString();
```

Para validar a escolha, podemos verificar se `cmbEditora.getSelectedIndex() == 0`.

**Referência para o contexto editorial:** [Lista Nielsen PublishNews de livros mais vendidos em 2025](https://www.publishnews.com.br/ranking-nielsen/anual/0/2025/456/0).

### 5.6 Formato com JRadioButton e ButtonGroup

Coloque três `JRadioButton` com os textos **Físico**, **Digital** e **Ambos**. Arraste um `ButtonGroup` da paleta, nomeie como `grupoFormato` e associe os três botões pela propriedade `buttonGroup`. Isso impede duas escolhas simultâneas.

```java
String formato = "";
if (rdbFisico.isSelected()) {
    formato = "Físico";
} else if (rdbDigital.isSelected()) {
    formato = "Digital";
} else if (rdbAmbos.isSelected()) {
    formato = "Ambos";
}
```

Deixe `rdbFisico` selecionado inicialmente na propriedade `selected`.

### 5.7 Opções com JCheckBox

Crie duas caixas de seleção com os textos **Disponível para leitura online** e **Livro em promoção**.

```java
boolean leituraOnline = chkLeituraOnline.isSelected();
boolean promocao = chkPromocao.isSelected();
```

Ao contrário do `JRadioButton` agrupado, os dois `JCheckBox` podem estar marcados ao mesmo tempo.

### 5.8 Botões coloridos

Na aba **Properties**, configure o `background` e, se necessário, o `foreground` dos botões:

| Botão | Cor de fundo | Código hexadecimal | Texto |
| --- | --- | --- | --- |
| Cadastrar | Verde | `#15803D` | Branco |
| Excluir | Vermelho | `#B91C1C` | Branco |
| Sair | Azul | `#1D4ED8` | Branco |

Dependendo do tema visual usado pelo NetBeans e do sistema operacional, algumas cores configuradas podem ter aparência ligeiramente diferente.

## 6. Programando o botão Cadastrar

No editor visual, dê **dois cliques** no botão **Cadastrar**. O NetBeans criará o método `btnCadastrarActionPerformed`. **Cole apenas o conteúdo abaixo dentro do método criado**, sem duplicar sua assinatura.

```java
String nome = txtNomeLivro.getText().trim();
String autor = txtAutor.getText().trim();

char[] senha = pwdLeitura.getPassword();
boolean senhaInformada = senha.length > 0;
java.util.Arrays.fill(senha, '\0');

if (nome.isEmpty() || autor.isEmpty()) {
    JOptionPane.showMessageDialog(this,
            "Informe o nome do livro e o autor.",
            "Campos obrigatórios", JOptionPane.WARNING_MESSAGE);
    return;
}

if (!senhaInformada) {
    JOptionPane.showMessageDialog(this,
            "Informe a senha para leitura online.",
            "Campo obrigatório", JOptionPane.WARNING_MESSAGE);
    return;
}

if (cmbEditora.getSelectedIndex() == 0) {
    JOptionPane.showMessageDialog(this,
            "Selecione uma editora.",
            "Campo obrigatório", JOptionPane.WARNING_MESSAGE);
    return;
}

double valor;
try {
    ftxtValor.commitEdit();
    Number numero = (Number) ftxtValor.getValue();
    if (numero == null) {
        throw new java.text.ParseException("Valor vazio", 0);
    }
    valor = numero.doubleValue();
} catch (java.text.ParseException ex) {
    JOptionPane.showMessageDialog(this, "Informe um valor válido.");
    return;
}

if (!Double.isFinite(valor) || valor < 0) {
    JOptionPane.showMessageDialog(this, "O valor não pode ser negativo.");
    return;
}

int ano = (Integer) spnAnoEdicao.getValue();
String editora = cmbEditora.getSelectedItem().toString();

String formato = "";
if (rdbFisico.isSelected()) {
    formato = "Físico";
} else if (rdbDigital.isSelected()) {
    formato = "Digital";
} else if (rdbAmbos.isSelected()) {
    formato = "Ambos";
}

if (formato.isEmpty()) {
    JOptionPane.showMessageDialog(this, "Selecione o formato do livro.");
    return;
}

String leitura = chkLeituraOnline.isSelected() ? "Sim" : "Não";
String promocao = chkPromocao.isSelected() ? "Sim" : "Não";

String resumo = "LIVRO CADASTRADO (SIMULAÇÃO)\n\n"
        + "Nome: " + nome + "\n"
        + "Autor: " + autor + "\n"
        + "Ano: " + ano + "\n"
        + "Valor: " + String.format(new java.util.Locale("pt", "BR"), "R$ %.2f", valor) + "\n"
        + "Editora: " + editora + "\n"
        + "Formato: " + formato + "\n"
        + "Leitura online: " + leitura + "\n"
        + "Promoção: " + promocao + "\n"
        + "Senha: [não exibida]";

JOptionPane.showMessageDialog(this, resumo,
        "Resumo do cadastro", JOptionPane.INFORMATION_MESSAGE);
```

**O que aconteceu?** Capturamos os textos e as seleções, verificamos os campos necessários e mostramos um resumo. A aplicação **não gravou** um livro em nenhum lugar.

## 7. Programando o botão Excluir

Como ainda não temos armazenamento, o botão **Excluir** perguntará se desejamos limpar os dados do formulário.

![Exemplo de confirmação de exclusão](cadastro_livros_imagens/tela_confirmacao_exclusao.png)

Dê dois cliques no botão Excluir e coloque este código **dentro do evento**:

```java
int resposta = JOptionPane.showConfirmDialog(
        this,
        "Realmente deseja excluir?",
        "Confirmação",
        JOptionPane.YES_NO_OPTION,
        JOptionPane.QUESTION_MESSAGE
);

if (resposta == JOptionPane.YES_OPTION) {
    txtNomeLivro.setText("");
    txtAutor.setText("");
    pwdLeitura.setText("");
    spnAnoEdicao.setValue(java.time.Year.now().getValue());
    ftxtValor.setValue(0.0);
    cmbEditora.setSelectedIndex(0);
    rdbFisico.setSelected(true);
    chkLeituraOnline.setSelected(false);
    chkPromocao.setSelected(false);

    JOptionPane.showMessageDialog(this,
            "Campos limpos com sucesso! Nenhum livro foi excluído de banco de dados.");
} else {
    JOptionPane.showMessageDialog(this, "Operação cancelada.");
}
```

**Observação:** se usarmos um limite superior fixo no spinner, mantenha o ano de limpeza dentro desse limite. O exemplo considera a configuração dinâmica apresentada na seção 5.3.

## 8. Programando o botão Sair

Dê dois cliques no botão **Sair** e adicione o código ao evento:

```java
int escolha = JOptionPane.showConfirmDialog(
        this,
        "Deseja realmente sair do cadastro de livros?",
        "Sair",
        JOptionPane.YES_NO_OPTION
);

if (escolha == JOptionPane.YES_OPTION) {
    JOptionPane.showMessageDialog(this, "Até a próxima!");
    dispose();
}
```

O método `dispose()` fecha o formulário. Se ele for a única janela da aplicação, seu encerramento pode depender de como o projeto foi inicializado.

## 9. Testes antes da entrega

Marque os itens concluídos:

* [ ] O formulário abre corretamente.
* [ ] Nome e autor são campos de texto editáveis.
* [ ] A senha aparece ocultada e não é apresentada no resumo.
* [ ] O ano é controlado pelo spinner e respeita os limites.
* [ ] O campo monetário aceita valores decimais.
* [ ] O JComboBox apresenta dez editoras e uma opção inicial.
* [ ] Só um formato pode ser escolhido por vez.
* [ ] As caixas de seleção funcionam de modo independente.
* [ ] Cadastrar valida os campos e mostra todos os dados permitidos.
* [ ] Excluir pede confirmação antes de limpar.
* [ ] Ao escolher Não na exclusão, os dados permanecem.
* [ ] Sair pede confirmação e fecha a janela quando autorizado.
* [ ] Os três botões têm as cores solicitadas.

## 10. Exercícios de fixação

**Exercício 1. Alterar o título.** Modifique `lblTitulo` para mostrar `Minha Biblioteca Digital`. Altere sua fonte e cor.

**Exercício 2. Validar ano.** Explique o que acontece quando tentamos selecionar um ano menor que o mínimo configurado.

**Exercício 3. Valor mínimo.** Adapte a validação para aceitar somente livros com valor maior que zero.

**Exercício 4. Leitura online.** Quando o usuário marcar `chkLeituraOnline`, verifique se o formato escolhido é Digital ou Ambos. Caso seja Físico, exiba uma mensagem explicativa.

**Exercício 5. Promoção.** Quando `chkPromocao` estiver marcado, calcule um desconto de 10% apenas para exibição no `JOptionPane`, sem alterar o valor digitado.

**Exercício 6. Editora.** Adicione outra opção ao `JComboBox` por meio da propriedade `model`.

**Exercício 7. Limpar com segurança.** Modifique o botão Excluir para colocar o cursor novamente no campo `txtNomeLivro`, usando `requestFocusInWindow()`.

**Exercício 8. Desafio de integração.** Crie um botão **Visualizar** que mostre o resumo do livro sem exigir confirmação e sem alterar os campos.

## 11. Questões para revisar

1. Qual a diferença entre `getText()` e `setText()`?
2. Qual o objetivo de usar um `JPasswordField`?
3. Por que usamos `getPassword()` em vez de mostrar a senha na tela?
4. O que `getValue()` retorna em um `JSpinner` numérico?
5. Qual método identifica o item selecionado no `JComboBox`?
6. Qual é a função do `ButtonGroup`?
7. Qual é a diferença entre `JRadioButton` e `JCheckBox`?
8. Por que o botão Excluir deve pedir confirmação?
9. O que faz `dispose()`?
10. Qual a diferença entre mostrar uma mensagem de cadastro e salvar de fato em um banco?

## 12. Critérios de avaliação

| Critério | Pontuação |
| --- | ---: |
| Interface organizada e campos identificados | 2,0 |
| Uso correto dos componentes Swing | 2,0 |
| JComboBox com editoras e configuração do spinner | 1,0 |
| Captura e apresentação dos dados | 2,0 |
| Confirmação e limpeza dos campos | 1,0 |
| Funcionamento do botão Sair | 1,0 |
| Testes e acabamento visual | 1,0 |
| **Total** | **10,0** |

## 13. Entrega no GitHub

Publique seu projeto Java em um repositório chamado `cadastro-livros-swing` e inclua no `README.md`:

1. Nome do exercício e objetivo.
2. Componentes Swing utilizados.
3. Captura de tela do formulário em funcionamento.
4. Descrição dos comportamentos de Cadastrar, Excluir e Sair.
5. Nome do aluno e turma.

**Conclusão:** agora sabemos criar uma interface mais completa e conectar os componentes Swing às ações do usuário. O próximo passo será trabalhar com classes, persistência e banco de dados.
