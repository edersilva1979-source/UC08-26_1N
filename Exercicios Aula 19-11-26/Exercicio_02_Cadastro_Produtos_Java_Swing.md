# Exercício 02: Cadastro de Produtos com Java Swing

**Disciplina:** Desenvolvimento de Sistemas  
**Ferramenta:** Apache NetBeans com editor visual Swing  
**Nível:** Iniciante  
**Tipo:** Exercício guiado  
**Objetivo:** Construir uma tela de cadastro de produtos utilizando componentes gráficos. Nesta etapa, os botões apenas mostram mensagens com `JOptionPane`. Não haverá banco de dados nem gravação de informações.

---

## 1. Situação proposta

Uma pequena loja precisa de uma interface para registrar os produtos comercializados. A tela deverá apresentar os dados de identificação, as quantidades em estoque, os preços, a informação sobre perecibilidade, a data de validade e o fornecedor.

Nosso trabalho será **construir a interface gráfica**, configurar os componentes e programar três eventos simples: **Cadastrar**, **Excluir** e **Sair**.

> **Importante:** Nesta atividade, cadastrar não salva os dados, excluir não apaga nenhum registro e sair não fecha a janela. Cada botão apenas mostra uma mensagem. O botão Excluir também apresenta uma pergunta de confirmação.

## 2. Competências trabalhadas

Ao concluir o exercício, você deverá conseguir:

1. Criar um projeto Java e uma janela `JFrame Form` no NetBeans.
2. Adicionar e configurar `JLabel`, `JTextField`, `JFormattedTextField`, `JSpinner`, `JRadioButton`, `ButtonGroup`, `JComboBox` e `JButton`.
3. Inserir manualmente opções na propriedade `model` do `JComboBox`.
4. Configurar um `JSpinner` com valores inteiros e limites.
5. Definir cores para os botões pela propriedade `background`.
6. Criar eventos `actionPerformed` utilizando `JOptionPane`.

---

## 3. Campos obrigatórios na interface

| Informação | Componente | Nome sugerido no código | Configuração |
| :--- | :--- | :--- | :--- |
| Título da tela | `JLabel` | `lblTitulo` | Texto: `CADASTRO DE PRODUTOS` |
| Descrição do produto | `JTextField` | `txtDescricao` | Entrada livre de texto |
| Quantidade em estoque | `JSpinner` | `spnEstoque` | Valor inicial 0, mínimo 0, máximo 10000, passo 1 |
| Valor de compra | `JFormattedTextField` | `ftxtValorCompra` | Campo monetário, conforme orientação abaixo |
| Valor de venda | `JFormattedTextField` | `ftxtValorVenda` | Campo monetário, conforme orientação abaixo |
| Produto perecível | `JRadioButton` | `rdbPerecivel` | Texto: `Sim` |
| Produto não perecível | `JRadioButton` | `rdbNaoPerecivel` | Texto: `Não`; selecionado inicialmente |
| Grupo de opções | `ButtonGroup` | `grupoPerecivel` | Agrupar os dois botões de opção |
| Data de validade | `JFormattedTextField` | `ftxtValidade` | Máscara `##/##/####` |
| Fornecedor | `JComboBox<String>` | `cmbFornecedor` | Cinco fornecedores adicionados pelo editor de propriedades |
| Cadastrar | `JButton` | `btnCadastrar` | Fundo verde |
| Excluir | `JButton` | `btnExcluir` | Fundo vermelho |
| Sair | `JButton` | `btnSair` | Fundo azul |

Utilize também um `JLabel` para identificar cada campo da tela.

### Modelo visual sugerido

```text
+------------------------------------------------------------+
|                  CADASTRO DE PRODUTOS                      |
|------------------------------------------------------------|
|                                                            |
| Descrição: [__________________________________________]    |
|                                                            |
| Estoque: [  0  ▲▼ ]                                        |
|                                                            |
| Valor de compra: [____________]                            |
| Valor de venda:  [____________]                            |
|                                                            |
| Produto perecível?  ( ) Sim    (●) Não                     |
|                                                            |
| Data de validade: [__/__/____]                             |
|                                                            |
| Fornecedor: [Fornecedor Alfa                       ▼]      |
|                                                            |
|    [ CADASTRAR ]      [ EXCLUIR ]      [ SAIR ]             |
|       Verde            Vermelho          Azul              |
|                                                            |
+------------------------------------------------------------+
```

**Atenção:** O desenho é apenas uma sugestão. Organize os campos com alinhamento, espaçamento e tamanhos coerentes.

---

## 4. Etapa 1: Criar o projeto no NetBeans

1. Abra o **Apache NetBeans**.
2. Acesse **File > New Project**.
3. Escolha **Java with Ant > Java Application** ou a categoria Java disponível na instalação do laboratório.
4. Informe o nome do projeto: `Exercicio02_CadastroProdutos`.
5. Finalize a criação do projeto.
6. No projeto, clique com o botão direito no pacote de código e escolha **New > JFrame Form**.
7. Nomeie a janela como `FrmCadastroProdutos`.
8. Abra a guia **Design** para montar a interface visualmente.

> Se o projeto foi criado sem pacote específico, crie um pacote, por exemplo `telas`, antes de adicionar o formulário.

## 5. Etapa 2: Configurar a janela

Selecione a área livre do `JFrame` e, no painel **Properties**, configure:

| Propriedade | Valor sugerido |
| :--- | :--- |
| `title` | `Sistema de Cadastro de Produtos` |
| `resizable` | `false` |
| `defaultCloseOperation` | `EXIT_ON_CLOSE` |

Adicione um `JLabel` na parte superior, altere seu texto para **CADASTRO DE PRODUTOS** e destaque o título com uma fonte maior e em negrito.

## 6. Etapa 3: Descrição e estoque

### Descrição do produto

1. Arraste um `JLabel` e altere o texto para `Descrição:`.
2. Arraste um `JTextField` ao lado.
3. Altere a propriedade **Variable Name** para `txtDescricao`.
4. Deixe a propriedade `text` vazia.
5. Ajuste a largura para permitir descrições como `Leite integral 1 litro`.

### Estoque

1. Insira um `JLabel` com o texto `Quantidade em estoque:`.
2. Adicione um `JSpinner` e nomeie como `spnEstoque`.
3. Na propriedade `model`, selecione **SpinnerNumberModel**.
4. Configure:

   | Configuração | Valor |
   | :--- | :--- |
   | Initial Value | `0` |
   | Minimum | `0` |
   | Maximum | `10000` |
   | Step Size | `1` |

5. Confirme a configuração.

**Resultado esperado:** O estoque começa em zero, permite aumentar ou diminuir de uma unidade por vez e não deve assumir números negativos pelo controle do spinner.

## 7. Etapa 4: Valores de compra e venda

1. Adicione dois `JLabel`: `Valor de compra (R$):` e `Valor de venda (R$):`.
2. Adicione dois `JFormattedTextField`.
3. Defina os nomes `ftxtValorCompra` e `ftxtValorVenda`.
4. Ajuste suas larguras e alinhe os campos.

### Como configurar uma apresentação monetária

No editor visual, você pode configurar a propriedade `formatterFactory` dos campos com um formatador numérico, quando essa opção estiver disponível na versão do NetBeans utilizada.

Para este exercício de introdução, **não é necessário calcular, validar ou converter os valores**. Os campos devem estar visíveis e permitir a digitação. Como os botões não processam os dados, uma máscara monetária não é obrigatória nesta etapa.

> **Dica:** Não use uma máscara fixa com `#` para simular moeda, pois esse tipo de máscara não oferece o comportamento completo de valores monetários, como separadores decimais e quantidades variáveis de dígitos. Em aulas futuras, poderemos aplicar `NumberFormatter` ou `DecimalFormat` com o padrão brasileiro.

## 8. Etapa 5: Produto perecível ou não perecível

1. Insira um `JLabel` com o texto `O produto é perecível?`.
2. Adicione dois `JRadioButton`:
   * `rdbPerecivel`, com o texto `Sim`.
   * `rdbNaoPerecivel`, com o texto `Não`.
3. Na paleta, localize **ButtonGroup**. Este componente não aparece visualmente na janela.
4. Adicione um `ButtonGroup` ao formulário e renomeie para `grupoPerecivel`.
5. Selecione `rdbPerecivel` e, na propriedade `buttonGroup`, escolha `grupoPerecivel`.
6. Repita o procedimento com `rdbNaoPerecivel`.
7. Marque `selected = true` apenas no botão `rdbNaoPerecivel`.

**Por que usar ButtonGroup?** Para impedir que o usuário selecione `Sim` e `Não` ao mesmo tempo.

> **Observação:** A data de validade permanecerá visível independentemente da opção selecionada. Criar uma regra para habilitar ou desabilitar o campo será assunto de outra aula.

## 9. Etapa 6: Data de validade

1. Insira um `JLabel` com o texto `Data de validade:`.
2. Adicione um `JFormattedTextField` e nomeie `ftxtValidade`.
3. Na propriedade `formatterFactory`, abra o editor de formatação.
4. Selecione uma configuração de **MaskFormatter**, caso o editor ofereça essa opção.
5. Informe a máscara:

```text
##/##/####
```

6. Confirme e verifique se o campo exibe a estrutura de dia, mês e ano.

**Exemplo de preenchimento:** `25/12/2027`.

**Importante:** A máscara organiza a digitação, mas não garante que uma data exista no calendário. Essa validação será estudada posteriormente.

## 10. Etapa 7: ComboBox com cinco fornecedores

**Nesta etapa, os fornecedores devem ser adicionados manualmente na propriedade do componente. Não escreva código para preencher o ComboBox.**

1. Adicione um `JLabel` com o texto `Fornecedor:`.
2. Arraste um `JComboBox` para a janela.
3. Renomeie o componente para `cmbFornecedor`.
4. No painel **Properties**, localize a propriedade `model`.
5. Clique no botão de edição da propriedade, geralmente representado por `...`.
6. Substitua os itens de exemplo pelos cinco fornecedores abaixo, colocando **um fornecedor em cada linha**.

```text
Fornecedor Alfa
Distribuidora Brasil
Comercial União
Atacado Central
Produtos Sul
```

7. Confirme a alteração e execute a aplicação para verificar a lista.

**Resultado esperado:** O usuário poderá escolher um dos cinco fornecedores. Nenhum fornecedor será cadastrado em banco de dados neste exercício.

---

## 11. Etapa 8: Criar e colorir os botões

Insira três componentes `JButton` na parte inferior do formulário. Defina os textos e os nomes das variáveis:

| Botão | Variable Name | Texto | Cor de fundo sugerida | Cor do texto |
| :--- | :--- | :--- | :--- | :--- |
| Cadastrar | `btnCadastrar` | `CADASTRAR` | Verde `#2E7D32` | Branco |
| Excluir | `btnExcluir` | `EXCLUIR` | Vermelho `#C62828` | Branco |
| Sair | `btnSair` | `SAIR` | Azul `#1565C0` | Branco |

### Configuração pelo editor visual

Para cada botão:

1. Selecione o componente na guia **Design**.
2. Abra **Properties**.
3. Modifique `text`, `background` e `foreground`.
4. Em `font`, escolha uma fonte em negrito, se desejar.
5. Ajuste o tamanho dos três botões para que fiquem alinhados.

> Dependendo da aparência visual, chamada **Look and Feel**, algumas cores podem não ser exibidas exatamente como configuradas. Essa diferença é controlada pelo tema da interface, não pelo código dos eventos.

## 12. Etapa 9: Programar os eventos dos botões

Agora vamos escrever **somente o código dos eventos**. Não é necessário criar código para inserir ou consultar produtos.

Para abrir um evento, clique duas vezes no botão desejado na guia **Design**. O NetBeans criará o método `actionPerformed` correspondente.

### 12.1 Importar JOptionPane

No início do arquivo da janela, após a linha do `package`, acrescente o import se ele ainda não existir:

```java
import javax.swing.JOptionPane;
```

### 12.2 Botão CADASTRAR

Dentro do evento `btnCadastrarActionPerformed`, escreva:

```java
JOptionPane.showMessageDialog(this,
        "Você clicou no botão CADASTRAR!",
        "Cadastro de Produtos",
        JOptionPane.INFORMATION_MESSAGE);
```

**Comportamento:** O sistema mostrará uma mensagem informativa. Nenhum produto será salvo.

### 12.3 Botão EXCLUIR

Dentro do evento `btnExcluirActionPerformed`, escreva:

```java
int resposta = JOptionPane.showConfirmDialog(this,
        "Realmente deseja excluir?",
        "Confirmação de exclusão",
        JOptionPane.YES_NO_OPTION,
        JOptionPane.QUESTION_MESSAGE);

if (resposta == JOptionPane.YES_OPTION) {
    JOptionPane.showMessageDialog(this,
            "Você confirmou o botão EXCLUIR!",
            "Exclusão",
            JOptionPane.INFORMATION_MESSAGE);
} else {
    JOptionPane.showMessageDialog(this,
            "Exclusão cancelada!",
            "Exclusão",
            JOptionPane.INFORMATION_MESSAGE);
}
```

**Comportamento:** O programa faz a pergunta `Realmente deseja excluir?` e mostra uma mensagem correspondente à resposta. Nenhum produto será excluído.

### 12.4 Botão SAIR

Dentro do evento `btnSairActionPerformed`, escreva:

```java
JOptionPane.showMessageDialog(this,
        "Você clicou no botão SAIR!",
        "Cadastro de Produtos",
        JOptionPane.INFORMATION_MESSAGE);
```

**Comportamento:** O sistema mostra uma mensagem, mas **não fecha a janela**, conforme a proposta da atividade.

> **Atenção:** Não acrescente `System.exit(0)` ou `dispose()` ao botão Sair nesta atividade.

---

## 13. Etapa 10: Executar e testar

Execute o formulário no NetBeans e faça os testes abaixo.

| Teste | Ação | Resultado esperado |
| :--- | :--- | :--- |
| 1 | Abrir a janela | Todos os campos aparecem corretamente |
| 2 | Digitar uma descrição | Texto aparece no campo |
| 3 | Aumentar o estoque | A quantidade aumenta uma unidade por clique |
| 4 | Tentar reduzir o estoque abaixo de zero pelas setas | O spinner respeita o mínimo de zero |
| 5 | Informar valor de compra | Campo permite entrada de dados |
| 6 | Informar valor de venda | Campo permite entrada de dados |
| 7 | Selecionar `Sim` para perecível | A opção `Não` é desmarcada |
| 8 | Selecionar `Não` para perecível | A opção `Sim` é desmarcada |
| 9 | Digitar a data de validade | Campo utiliza a máscara prevista |
| 10 | Abrir a lista de fornecedores | Aparecem exatamente cinco fornecedores |
| 11 | Clicar em `CADASTRAR` | Aparece a mensagem do botão |
| 12 | Clicar em `EXCLUIR` e escolher `Sim` | Aparece a mensagem de confirmação |
| 13 | Clicar em `EXCLUIR` e escolher `Não` | Aparece `Exclusão cancelada!` |
| 14 | Clicar em `SAIR` | Aparece a mensagem e a janela permanece aberta |
| 15 | Inspecionar os três botões | As cores são distintas e os textos são legíveis |

## 14. Desafio complementar

Sem modificar o comportamento dos botões, personalize sua interface:

1. Acrescente um subtítulo: `Controle de produtos da loja`.
2. Organize os campos em duas áreas: **Dados do produto** e **Fornecedor**.
3. Escolha uma combinação de cores para o título e para o fundo da janela.
4. Acrescente um `JLabel` no rodapé com seu nome e a identificação da turma.
5. Ajuste a navegação pelo teclado, se o NetBeans permitir, verificando a ordem de foco dos campos.

## 15. Critérios de avaliação

| Critério | Pontuação |
| :--- | ---: |
| Interface organizada, título e identificação dos campos | 1,5 |
| Descrição, estoque e valores de compra e venda | 2,0 |
| Opções de perecibilidade agrupadas corretamente | 1,0 |
| Data de validade com máscara | 1,0 |
| ComboBox com exatamente cinco fornecedores definidos pelo editor | 1,0 |
| Três botões coloridos e bem apresentados | 1,0 |
| Eventos com `JOptionPane`, incluindo confirmação para Excluir | 2,0 |
| **Total** | **10,0** |

## 16. Perguntas para fixação

1. Qual é a função de um `JTextField`?
2. Por que utilizamos um `JSpinner` no campo estoque?
3. Qual é a diferença entre `JTextField` e `JFormattedTextField`?
4. Por que os dois `JRadioButton` precisam participar do mesmo `ButtonGroup`?
5. Em qual propriedade do `JComboBox` cadastramos os fornecedores manualmente?
6. Qual é a diferença entre `showMessageDialog` e `showConfirmDialog`?
7. Nesta atividade, clicar em Cadastrar realmente grava um produto? Explique.
8. Por que a data com máscara ainda pode precisar de validação?

---

## 17. Entrega da atividade

Entregue o projeto `Exercicio02_CadastroProdutos` conforme as orientações do professor. Antes de entregar, confirme que o formulário abre, que os componentes funcionam e que os três botões mostram as mensagens previstas.

**Próximo passo de aprendizagem:** Em uma atividade futura, poderemos validar os dados preenchidos, calcular margem de lucro, limpar campos e salvar os produtos em um banco de dados PostgreSQL.

**Bom trabalho e bons estudos!** 🚀
