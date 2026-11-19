# Exercício guiado: Cadastro de Usuários com Java Swing

**Disciplina:** Desenvolvimento de Sistemas  
**Tema:** Construção de interfaces gráficas com Java Swing  
**Ferramenta:** Apache NetBeans com editor visual de formulários (`JFrame Form`)  
**Nível:** Iniciante  
**Objetivo:** Construir uma tela de cadastro de usuários utilizando componentes gráficos, propriedades e eventos.

> **Importante:** Nesta atividade, **não haverá banco de dados, gravação, consulta ou exclusão real**. Os botões **Cadastrar**, **Excluir** e **Sair** devem apenas exibir mensagens usando `JOptionPane`. O botão **Excluir** deve pedir confirmação antes de informar a opção escolhida.

---

## 1. O que vamos construir?

Uma janela chamada **Cadastro de Usuários** contendo dados pessoais, informações de acesso e preferências.

### Campos da tela

| Informação | Componente Swing | Nome da variável sugerido |
| --- | --- | --- |
| Título da tela | `JLabel` | `lblTitulo` |
| Nome completo | `JTextField` | `txtNome` |
| E-mail | `JTextField` | `txtEmail` |
| Telefone com máscara | `JFormattedTextField` | `ftxtTelefone` |
| Data de nascimento com máscara | `JFormattedTextField` | `ftxtNascimento` |
| Senha | `JPasswordField` | `pwdSenha` |
| Idade, de 18 a 120 anos | `JSpinner` | `spnIdade` |
| Perfil do usuário | `JComboBox<String>` | `cboPerfil` |
| Receber novidades | `JCheckBox` | `chkNovidades` |
| Contato preferencial por e-mail | `JRadioButton` | `rdoEmail` |
| Contato preferencial por telefone | `JRadioButton` | `rdoTelefone` |
| Agrupamento das opções de contato | `ButtonGroup` | `grupoContato` |
| Cadastrar | `JButton` | `btnCadastrar` |
| Excluir | `JButton` | `btnExcluir` |
| Sair | `JButton` | `btnSair` |

Use também `JLabel` para identificar cada campo, por exemplo: `Nome:`, `E-mail:`, `Telefone:`, `Data de nascimento:`, `Senha:`, `Idade:`, `Perfil:` e `Contato preferencial:`.

### Sugestão visual

```text
+----------------------------------------------------------+
|                   CADASTRO DE USUÁRIOS                    |
|----------------------------------------------------------|
| Nome completo:  [____________________________________]   |
| E-mail:         [____________________________________]   |
| Telefone:       [(  )      -     ]                        |
| Nascimento:     [  /  /    ]                              |
| Senha:          [****************]                        |
| Idade:          [ 18  ▲▼ ]                                |
| Perfil:         [Selecione...                   ▼]         |
|                                                          |
| Contato preferencial:  (●) E-mail   ( ) Telefone          |
| [ ] Desejo receber novidades                             |
|                                                          |
|     [ CADASTRAR ]     [ EXCLUIR ]     [ SAIR ]            |
+----------------------------------------------------------+
```

**Atenção:** A representação acima é apenas um modelo de organização. Você pode melhorar o alinhamento, espaçamento e tamanhos no editor visual do NetBeans.

---

## 2. Criar o projeto no NetBeans

1. Abra o **Apache NetBeans**.
2. Clique em **File > New Project** (Arquivo > Novo Projeto).
3. Selecione **Java with Ant > Java Application**, ou o modelo de aplicação Java equivalente disponível na sua instalação.
4. Clique em **Next**.
5. Informe o nome `CadastroUsuariosSwing`.
6. Finalize a criação do projeto.
7. Clique com o botão direito no pacote de código-fonte e escolha **New > JFrame Form**.
8. Defina o nome da classe como `TelaCadastroUsuarios`.
9. Clique em **Finish**.
10. Abra a aba **Design** para montar a tela visualmente.

> Se não aparecer a opção `JFrame Form`, verifique se o suporte ao editor visual Swing está disponível na sua instalação do NetBeans.

### Configuração inicial do formulário

Clique no fundo do `JFrame` e, na janela **Properties**, ajuste:

| Propriedade | Valor |
| --- | --- |
| `title` | `Cadastro de Usuários` |
| `resizable` | `false` |
| `defaultCloseOperation` | `EXIT_ON_CLOSE` |

No construtor da classe, **após** `initComponents();`, você pode centralizar a janela:

```java
public TelaCadastroUsuarios() {
    initComponents();
    setLocationRelativeTo(null);
}
```

> Não edite manualmente o código gerado dentro de `initComponents()`. Use a aba **Design**, a janela **Properties** e os eventos criados pelo NetBeans.

---

## 3. Adicionar os JLabel

1. Na **Palette**, localize **Label**.
2. Arraste um `JLabel` para o formulário.
3. Em **Properties > text**, escreva `CADASTRO DE USUÁRIOS`.
4. Em **Properties > Variable Name** (ou **Change Variable Name**), renomeie para `lblTitulo`.
5. Ajuste a fonte para **negrito** e aumente o tamanho.
6. Repita o processo para os rótulos dos campos.

**Para entender:** `JLabel` exibe textos informativos, mas não recebe dados digitados pelo usuário.

---

## 4. Adicionar os JTextField

Crie dois campos de texto:

- `txtNome`, destinado ao nome completo.
- `txtEmail`, destinado ao endereço de e-mail.

**Passo a passo:**

1. Arraste um componente **Text Field** da Palette.
2. Apague o texto padrão, caso exista.
3. Renomeie a variável para `txtNome`.
4. Repita o processo e crie `txtEmail`.
5. Alinhe os campos com seus respectivos `JLabel`.

**Para entender:** `JTextField` permite digitar textos de uma linha.

---

## 5. Adicionar os JFormattedTextField

Vamos aplicar máscaras a dois campos.

### 5.1 Telefone

1. Arraste um **Formatted Text Field** para a tela.
2. Renomeie para `ftxtTelefone`.
3. Na janela **Properties**, encontre `formatterFactory`.
4. Clique no botão de edição dessa propriedade.
5. Selecione a opção de **máscara** (`MaskFormatter` ou equivalente).
6. Configure a máscara:

```text
(##) #####-####
```

Na máscara, cada `#` representa um dígito numérico. O campo terá o formato de um celular brasileiro com DDD.

### 5.2 Data de nascimento

1. Adicione outro **Formatted Text Field**.
2. Renomeie para `ftxtNascimento`.
3. Configure a máscara:

```text
##/##/####
```

**Importante:** A máscara controla a aparência e a posição dos caracteres, mas **não garante** que a data digitada exista. Por exemplo, ela não impede, por si só, uma data com dia 39.

> O caminho exato de configuração do `formatterFactory` pode variar conforme a versão do NetBeans. Nesta atividade, use o editor visual dessa propriedade.

---

## 6. Adicionar o JPasswordField

1. Arraste um **Password Field** para a tela.
2. Renomeie para `pwdSenha`.
3. Apague o conteúdo inicial, caso exista.
4. Posicione o componente ao lado do rótulo **Senha:**.

**Para entender:** `JPasswordField` oculta visualmente o texto digitado. Isso **não equivale** a criptografar ou armazenar uma senha com segurança. Não vamos armazenar senhas neste exercício.

---

## 7. Configurar o JSpinner para idade de 18 a 120 anos

1. Arraste um componente **Spinner** para a tela.
2. Renomeie para `spnIdade`.
3. Abra **Properties > model**.
4. Selecione o modelo numérico, geralmente chamado **SpinnerNumberModel**.
5. Configure os valores:

| Configuração | Valor |
| --- | --- |
| Valor inicial | `18` |
| Valor mínimo | `18` |
| Valor máximo | `120` |
| Incremento | `1` |

O spinner deverá iniciar em **18**, permitir incrementos de **1** e não aceitar idades fora dos limites configurados.

Se o editor de propriedades não permitir definir todos os limites, configure o modelo no construtor, **depois de** `initComponents();`:

```java
spnIdade.setModel(new javax.swing.SpinnerNumberModel(18, 18, 120, 1));
```

> O código acima é uma alternativa à configuração visual. **Não é necessário usar os dois métodos.** O modelo limita os valores numéricos aceitos, inclusive quando o usuário tenta digitar um valor fora do intervalo e confirmar a edição.

---

## 8. Adicionar o JComboBox

Vamos permitir a escolha do perfil do usuário.

1. Arraste um **Combo Box** para a janela.
2. Renomeie para `cboPerfil`.
3. Em **Properties > model**, configure os itens:

```text
Selecione...
Aluno
Professor
Administrador
Visitante
```

4. Deixe **Selecione...** como primeira opção.

**Para entender:** `JComboBox` apresenta uma lista de opções em um espaço reduzido da interface.

---

## 9. Adicionar o JCheckBox

1. Arraste um componente **Check Box**.
2. Renomeie para `chkNovidades`.
3. Configure o texto: `Desejo receber novidades`.
4. Deixe a propriedade `selected` desmarcada.

**Para entender:** `JCheckBox` representa uma opção independente que pode estar marcada ou desmarcada.

---

## 10. Adicionar os JRadioButton e ButtonGroup

Queremos que o usuário escolha **apenas uma** forma preferencial de contato.

### Criar as opções

1. Arraste dois componentes **Radio Button**.
2. Configure o primeiro:
   - Variável: `rdoEmail`.
   - Texto: `E-mail`.
3. Configure o segundo:
   - Variável: `rdoTelefone`.
   - Texto: `Telefone`.

### Agrupar os botões

1. Na Palette, localize **Button Group**.
2. Adicione um `ButtonGroup` ao formulário. Ele é um componente **não visual**, portanto não aparecerá como um campo na tela.
3. Renomeie para `grupoContato`.
4. Selecione `rdoEmail` e ajuste a propriedade `buttonGroup` para `grupoContato`.
5. Faça o mesmo com `rdoTelefone`.
6. Deixe `rdoEmail` selecionado inicialmente e `rdoTelefone` desmarcado.

**Teste:** Execute a tela e clique nas duas opções. Ao selecionar uma, a outra deverá ser desmarcada automaticamente.

**Para entender:** O `ButtonGroup` mantém os botões de opção mutuamente exclusivos, diferentemente do `JCheckBox`.

---

## 11. Adicionar e colorir os botões

Arraste três componentes **Button** para a parte inferior da janela e renomeie:

| Variável | Texto | Cor sugerida | RGB |
| --- | --- | --- | --- |
| `btnCadastrar` | `CADASTRAR` | Verde | `46, 125, 50` |
| `btnExcluir` | `EXCLUIR` | Vermelho | `198, 40, 40` |
| `btnSair` | `SAIR` | Azul | `21, 101, 192` |

### Como alterar as cores

1. Clique no botão no editor visual.
2. Abra **Properties**.
3. Localize `background` e configure a cor desejada.
4. Configure `foreground` como **branco** (`255, 255, 255`).
5. Ajuste a fonte para **negrito**.
6. Repita para os outros dois botões.

Se necessário, é possível aplicar as cores no construtor da janela, logo após `initComponents();`:

```java
btnCadastrar.setBackground(new java.awt.Color(46, 125, 50));
btnExcluir.setBackground(new java.awt.Color(198, 40, 40));
btnSair.setBackground(new java.awt.Color(21, 101, 192));

btnCadastrar.setForeground(java.awt.Color.WHITE);
btnExcluir.setForeground(java.awt.Color.WHITE);
btnSair.setForeground(java.awt.Color.WHITE);
```

> **Observação:** A aparência das cores depende do tema visual (`Look and Feel`) do Swing. Alguns temas podem não respeitar integralmente a cor de fundo dos botões.

---

## 12. Programar o evento do botão Cadastrar

1. Na aba **Design**, dê um duplo clique em **CADASTRAR**.
2. O NetBeans abrirá o evento `btnCadastrarActionPerformed`.
3. Dentro do método, insira:

```java
private void btnCadastrarActionPerformed(java.awt.event.ActionEvent evt) {
    javax.swing.JOptionPane.showMessageDialog(
        this,
        "Botão CADASTRAR clicado!",
        "Cadastro de Usuários",
        javax.swing.JOptionPane.INFORMATION_MESSAGE
    );
}
```

**Resultado:** Será exibida uma mensagem informando que o botão foi clicado. **Nenhum dado será salvo.**

---

## 13. Programar o evento do botão Excluir

O botão **EXCLUIR** deverá perguntar se o usuário realmente deseja excluir. Como não existe armazenamento, não vamos apagar dados.

1. Na aba **Design**, dê um duplo clique em **EXCLUIR**.
2. No método `btnExcluirActionPerformed`, insira:

```java
private void btnExcluirActionPerformed(java.awt.event.ActionEvent evt) {
    int resposta = javax.swing.JOptionPane.showConfirmDialog(
        this,
        "Realmente deseja excluir?",
        "Confirmação de Exclusão",
        javax.swing.JOptionPane.YES_NO_OPTION,
        javax.swing.JOptionPane.QUESTION_MESSAGE
    );

    if (resposta == javax.swing.JOptionPane.YES_OPTION) {
        javax.swing.JOptionPane.showMessageDialog(
            this,
            "Botão EXCLUIR clicado. Você confirmou a opção SIM."
        );
    } else if (resposta == javax.swing.JOptionPane.NO_OPTION) {
        javax.swing.JOptionPane.showMessageDialog(
            this,
            "Exclusão cancelada. Você escolheu NÃO."
        );
    }
}
```

**Resultado esperado:**

- Ao clicar em **EXCLUIR**, aparece a pergunta **Realmente deseja excluir?**.
- Se clicar em **Sim**, aparece uma mensagem informando a confirmação.
- Se clicar em **Não**, aparece uma mensagem de cancelamento.
- Se a caixa de confirmação for fechada sem escolha, nenhuma outra mensagem será exibida.
- **Nenhum usuário será realmente excluído.**

---

## 14. Programar o evento do botão Sair

1. Na aba **Design**, dê um duplo clique em **SAIR**.
2. No método `btnSairActionPerformed`, insira:

```java
private void btnSairActionPerformed(java.awt.event.ActionEvent evt) {
    javax.swing.JOptionPane.showMessageDialog(
        this,
        "Botão SAIR clicado!"
    );
}
```

**Resultado:** O programa exibirá uma mensagem e **a janela continuará aberta**.

> O botão **SAIR** não deve fechar a aplicação nesta atividade. Nosso objetivo é praticar os eventos e o `JOptionPane`, conforme o enunciado.

---

## 15. Testes obrigatórios

Execute a classe `TelaCadastroUsuarios` e confira os comportamentos a seguir.

| Nº | Ação de teste | Resultado esperado |
| --- | --- | --- |
| 1 | Abrir a janela | O título e todos os campos aparecem. |
| 2 | Digitar nome e e-mail | Os campos aceitam texto. |
| 3 | Digitar telefone | A máscara organiza os dígitos. |
| 4 | Digitar nascimento | A máscara exibe `dd/mm/aaaa`. |
| 5 | Digitar senha | Os caracteres aparecem ocultos. |
| 6 | Usar o spinner | Permite valores entre 18 e 120. |
| 7 | Selecionar perfil | A lista apresenta as cinco opções. |
| 8 | Marcar novidades | A caixa permite marcar e desmarcar. |
| 9 | Alternar opções de contato | Apenas um radio button permanece selecionado. |
| 10 | Clicar em Cadastrar | Aparece a mensagem do botão. |
| 11 | Clicar em Excluir e escolher Sim | Aparece a mensagem de confirmação. |
| 12 | Clicar em Excluir e escolher Não | Aparece a mensagem de cancelamento. |
| 13 | Clicar em Sair | Aparece uma mensagem, sem fechar a janela. |
| 14 | Verificar os três botões | Apresentam as cores solicitadas, quando suportadas pelo tema visual. |

---

## 16. Desafio complementar ⭐

**Sem criar novos botões e sem banco de dados**, personalize sua tela:

1. Escolha um título mais descritivo e uma combinação de cores agradável.
2. Organize os campos em duas seções: **Dados pessoais** e **Preferências**.
3. Adicione um `JLabel` com a identificação da turma e o nome do estudante.
4. Altere o texto da mensagem do botão **Cadastrar** para informar que a operação é apenas uma simulação.
5. Explique, com suas palavras, a diferença entre `JCheckBox` e `JRadioButton` com `ButtonGroup`.

---

## 17. Critérios de avaliação

| Critério | Pontuação |
| --- | ---: |
| Uso de todos os componentes solicitados | 3,0 |
| Organização visual, títulos e alinhamento | 1,5 |
| Máscaras de telefone e nascimento | 1,0 |
| Spinner com mínimo 18 e máximo 120 | 1,0 |
| Radio buttons vinculados ao ButtonGroup | 1,0 |
| Botões coloridos | 0,5 |
| Mensagens corretas nos três botões e confirmação do Excluir | 2,0 |
| **Total** | **10,0** |

### Entrega

Apresente o programa **executando no NetBeans** e disponibilize o projeto Java solicitado pelo professor. Verifique se a classe `TelaCadastroUsuarios` abre corretamente e se todos os eventos funcionam.

---

## 18. Revisão final

Antes de entregar, responda oralmente ou no caderno:

1. Qual é a função do `JLabel`?
2. Quando usamos `JTextField` e quando usamos `JFormattedTextField`?
3. O `JPasswordField` grava a senha com segurança? Explique.
4. Como o `JSpinner` impede valores abaixo de 18 e acima de 120?
5. Qual é a diferença entre `JCheckBox` e `JRadioButton`?
6. Por que os dois `JRadioButton` precisam estar no mesmo `ButtonGroup`?
7. Qual método do `JOptionPane` utilizamos para fazer uma pergunta com **Sim** e **Não**?
8. Neste exercício, o botão **Excluir** apaga realmente um cadastro? Por quê?

**Missão da aula:** aprender a construir uma interface visual organizada, configurar propriedades de componentes e responder aos cliques do usuário usando eventos em Java Swing.
