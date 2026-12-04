# 🚀 Java Swing | Mission Control

**Professor:** Éder Silva  
**Ambiente:** NetBeans e Java Swing  
**Nível:** iniciante

## 1. Nossa missão

Vamos criar uma tela de cadastro de tripulantes para uma agência espacial fictícia. O objetivo é praticarmos os componentes que estudamos nas primeiras aulas de Java Swing.

Ao clicar em Cadastrar, vamos apenas capturar os dados preenchidos e apresentar uma mensagem utilizando `JOptionPane`. Não vamos salvar informações, utilizar banco de dados, criar arrays, trabalhar com laços de repetição ou criar classes adicionais.

## 2. Criando o projeto

1. No NetBeans, escolha File > New Project.
2. Escolha Java with Ant > Java Application.
3. Nomeie o projeto `MissionControl`.
4. Em Source Packages, crie um pacote chamado `missioncontrol`.
5. Dentro dele, crie um JFrame Form chamado `FrmMissao`.
6. Na propriedade `title`, informe `Mission Control | Cadastro de Tripulantes`.

## 3. Montando nossa tela

No modo Design, arraste os componentes da Palette para o formulário. Utilize JLabel para identificar os campos. Para mudar o nome de uma variável, clique com o botão direito sobre o componente e escolha Change Variable Name.

| Componente | Nome da variável | Finalidade |
| --- | --- | --- |
| JTextField | txtNome | Nome do candidato |
| JPasswordField | txtSenha | Senha de acesso fictícia |
| JFormattedTextField | txtCpf | CPF com máscara |
| JComboBox | cmbMissao | Missão escolhida |
| JList | lstEspecialidade | Uma especialidade |
| JTextArea | txtExperiencia | Experiência profissional |
| JEditorPane | editorMissao | Informações em HTML |
| JButton | btnCadastrar | Exibir os dados |
| JButton | btnLimpar | Limpar os campos |
| JButton | btnSair | Fechar a tela |

### Modelo da tela

```text
┌──────────────────────────────────────────────────────────────┐
│                   🚀 MISSION CONTROL                        │
├───────────────────────────────┬──────────────────────────────┤
│ Nome: [                    ]  │       MISSION CONTROL        │
│ Senha: [                   ]  │                              │
│ CPF: [___.___.___-__       ]  │      [Imagem espacial]       │
│ Missão: [                ▼ ]  │                              │
│ Especialidade:               │     Informações da missão    │
│ ┌───────────────────────────┐ │                              │
│ │ Engenharia de Software    │ │     Objetivo da missão       │
│ │ Robótica                  │ │                              │
│ │ Medicina Espacial         │ │     Recrutamento aberto      │
│ └───────────────────────────┘ │                              │
│ Experiência:                 │                              │
│ ┌───────────────────────────┐ │                              │
│ │                           │ │                              │
│ └───────────────────────────┘ │                              │
│ [ Cadastrar ] [ Limpar ] [ Sair ]                            │
└──────────────────────────────────────────────────────────────┘
```

## 4. Configurando os componentes

### JTextField e JPasswordField

Deixe a propriedade `text` vazia nos dois componentes. O JPasswordField esconde visualmente os caracteres digitados.

### JFormattedTextField (campo com máscara)

1. Selecione o campo `txtCpf`.
2. Na janela Properties, localize `formatterFactory` e clique no botão com três pontos.
3. Escolha o tipo Mask, informe a máscara `###.###.###-##` e confirme.

Cada `#` representa um número. A máscara define o formato do CPF, mas não verifica se ele é válido. Utilizaremos apenas dados fictícios.

### JComboBox

Na propriedade `model`, clique nos três pontos e substitua os itens existentes pelos seguintes, um por linha:

```text
Selecione uma missão
Aurora: Estação Espacial
Orion: Lua
Atlas: Marte
Horizon: Terra
```

### JList

Na propriedade `model`, informe os seguintes itens, um por linha:

```text
Engenharia de Software
Robótica e Automação
Medicina Espacial
Segurança Cibernética
Análise de Dados
```

Na propriedade `selectionMode`, selecione `SINGLE_SELECTION`. Assim, vamos escolher apenas uma especialidade, sem precisar trabalhar com arrays ou listas em nosso código.

### JTextArea

Deixe a propriedade `text` vazia e configure `lineWrap` e `wrapStyleWord` como `true` para quebrar as linhas automaticamente.

### JEditorPane

Na propriedade `contentType`, escolha `text/html`. Desmarque a propriedade `editable`. O componente ficará disponível apenas para leitura. Mantenha a área de texto, a lista e o painel HTML dentro dos JScrollPane criados pelo editor visual.

## 5. Criando o painel HTML com imagem

Baixe os arquivos `missao.html` e `orbita.png` que acompanham esta atividade. No projeto Java com Ant, crie a pasta `recursos` dentro da pasta `src` e copie os dois arquivos para ela. Podemos usar a aba Files do NetBeans ou o explorador de arquivos.

```text
MissionControl/
    src/
        missioncontrol/
            FrmMissao.java
        recursos/
            missao.html
            orbita.png
```

### Código do arquivo missao.html

```html
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
</head>
<body bgcolor="#EAF0F6" text="#14243C">
<font face="SansSerif">
<center>
<h1>MISSION CONTROL</h1>
<p><b>Programa de Exploração Espacial</b></p>
<img src="orbita.png" width="300" height="180" alt="Estação espacial em órbita da Terra">
<h2>O futuro começa aqui</h2>
</center>
<hr>
<h3>Objetivo da missão</h3>
<p>Selecionar profissionais para operações científicas e tecnológicas além da Terra.</p>
<h3>Perfil da tripulação</h3>
<ul>
<li>Capacidade de trabalhar em equipe.</li>
<li>Conhecimento técnico e científico.</li>
<li>Responsabilidade e resolução de problemas.</li>
</ul>
<table width="100%" cellpadding="8" bgcolor="#14243C">
<tr><td><font color="#FFFFFF"><b>STATUS: RECRUTAMENTO ABERTO</b></font></td></tr>
</table>
</font>
</body>
</html>
```

### Exibindo o HTML

No modo Source, encontre o construtor da tela. Acrescente o código depois de `initComponents();`.

```java
public FrmMissao() {
    initComponents();
    setLocationRelativeTo(null);
  
    try {
        editorMissao.setPage(getClass().getResource("/recursos/missao.html"));
    } catch (Exception e) {
        editorMissao.setText("Não foi possível carregar a missão.");
    }
  
}
```

O método `setPage()` abre o arquivo HTML e permite carregar a imagem que está na mesma pasta. 

## 6. Programando o botão Cadastrar

No início do código da classe, depois da declaração `package`, acrescente:

```java
import javax.swing.JOptionPane;
```

Volte ao modo Design e dê dois cliques no botão Cadastrar. Dentro do evento criado pelo NetBeans, escreva:

```java
String nome = txtNome.getText();
String cpf = txtCpf.getText();
String missao = cmbMissao.getSelectedItem().toString();
String especialidade = lstEspecialidade.getSelectedValue();
String experiencia = txtExperiencia.getText();

if (especialidade == null) {
    especialidade = "Não selecionada";
}

JOptionPane.showMessageDialog(this,
    "CADASTRO DE TRIPULANTE\n\n" +
    "Nome: " + nome + "\n" +
    "CPF: " + cpf + "\n" +
    "Missão: " + missao + "\n" +
    "Especialidade: " + especialidade + "\n" +
    "Experiência: " + experiencia + "\n" +
    "Senha: protegida (não exibida)\n\n" +
    "Dados apresentados com sucesso!");
```

A senha não será capturada nem exibida nesta atividade. Vamos praticar o componente visual sem precisar manipular o array retornado por `getPassword()`. Não devemos apresentar senhas reais em mensagens.

| Comando | O que faz |
| --- | --- |
| `getText()` | Captura o texto digitado |
| `getSelectedItem()` | Obtém o item escolhido no ComboBox |
| `getSelectedValue()` | Obtém o item escolhido no JList |
| `showMessageDialog()` | Apresenta uma mensagem na tela |
| `\n` | Insere uma quebra de linha na mensagem |

### Exemplo da mensagem esperada

```text
CADASTRO DE TRIPULANTE

Nome: Alex Nova
CPF: 123.456.789-00
Missão: Orion: Lua
Especialidade: Robótica e Automação
Experiência: Desenvolvimento de robôs.
Senha: protegida (não exibida)

Dados apresentados com sucesso!
```

## 7. Programando o botão Limpar

Dê dois cliques no botão Limpar e escreva dentro do evento:

```java
txtNome.setText("");
txtSenha.setText("");
txtCpf.setValue(null);
cmbMissao.setSelectedIndex(0);
lstEspecialidade.clearSelection();
txtExperiencia.setText("");
txtNome.requestFocus();
```

Vamos apenas limpar os campos e retornar o cursor ao nome. O painel HTML permanece visível.

## 8. Programando o botão Sair

Dê dois cliques no botão Sair e escreva:

```java
dispose();
```

Esse comando fecha a janela atual.

## 9. Personalizando a tela

Utilize as propriedades `background`, `foreground` e `font` para personalizar os botões diretamente no Design.

* Cadastrar: verde, texto branco.
* Limpar: amarelo, texto escuro.
* Sair: vermelho, texto branco.

Organize os campos, mantenha os rótulos alinhados e dê destaque ao painel da missão.

## 10. Testando nossa aplicação

Execute o formulário com Run File. Preencha os campos com dados fictícios e teste:

1. Escolha uma missão e uma especialidade.
2. Digite uma experiência profissional.
3. Clique em Cadastrar e confira a mensagem.
4. Clique em Limpar e confira os campos.
5. Confira se o HTML e a imagem aparecem na tela.
6. Clique em Sair e verifique se a janela fecha.

## 11. Desafio final

Personalize o título, as cores e o texto HTML da sua agência espacial. Inclua uma nova missão no ComboBox e uma nova especialidade no JList, diretamente nas propriedades.

Ao concluir, teremos praticado a montagem de interfaces e a captura de informações com Java Swing. Não precisamos salvar nenhum dado: nosso objetivo é aprender a trabalhar com os componentes.

**Boa missão, desenvolvedores! 🚀**
