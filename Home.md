## Diagrama de casos de uso

![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/caso%20de%20uso.png)


## Descrição de casos de uso

## CSU01 Anexar Imagem
## Ator: Usuário.
### Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal
1.	Usuário seleciona AnexarImagem
2.	Sistema apresenta os tipos de documentos. 
3.	Usuário seleciona o tipo de documento desejado
4.	Usuário clica em Procurar.
5.	Sistema exibe a tela de escolher arquivo a carregar
6.	Usuário seleciona a imagem desejada
7.	Sistema executa o CSU04. 
8.	Usuário clica em salvar. 
9.	Sistema exibe a mensagem "Documento Salvo".
10.	Sistema exibe os documentos já cadastrados.
11.	Caso de uso se encerra;


### Fluxo Alternativo(6) Imagem não suportada.
a)	O sistema exibe a mensagem "Imagem não suportada" 
b)	Retorna ao passo (5).

 
## CSU02 Pesquisar Documento
## Ator: Usuário.
### Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal
1.	Usuário seleciona Pesquisar documentos.
2.	Sistema exibe a tela.
3.	Sistema carrega os tipos de documentos.
4.	Usuário seleciona o documento desejado.
5.	Usuário clica em pesquisar.
6.	Sistema executa o CS03.
7.	Caso de uso se encerra.


### Fluxo Alternativo(5) Documento não encontrado.
a)	O sistema exibe a mensagem “Documento não encontrado" 
b)	Retorna ao passo (4).

 
## CSU03 Listar Documento
## Ator: Usuário.
### Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal
1.	Sistema carrega os tipos de documentos.
2.	Sistema lista os documentos pesquisados.
3.	Caso de uso se encerra.


## CSU04 Exibir Documento
## Ator: Usuário.
### Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal
1.	Sistema carrega os documento.
2.	Sistema exibe documento.
3.	Caso de uso se encerra.


## Descrição de casos de uso (Fase especificação)

## CSU01 Anexar Imagem

1.	Usuário seleciona AnexarImagem
2.	Sistema apresenta os tipos de documento. 
  Acionando o método Tipodocumento.Listar();
3.	Usuário seleciona o tipo de documento desejado
4.	Usuário clica em Procurar.
  Acionando o método Servlet.doPost() & Facade.CarregarImagem();
5.	Sistema exibe a tela de escolher arquivo a carregar
6.	Usuário seleciona a imagem desejada
7.	Sistema exibe a imagem. 
  Acionando o método Servlet.doPost.carregarImagem();
8.	Usuário clica em salvar. 
  Acionando o método Servlet.SalvarImagem();
9.	Sistema exibe a mensagem "Documento Salvo".
10.	Sistema exibe os documentos já cadastrados.
  Acionando o método Servlet.DocCadastrados();
11.	Caso de uso se encerra;


## Diagrama de Classes
![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/classe.png)

## Diagrama de Entidade Relacionamento (DER)

![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/der.png)

## Diagrama de pacotes
![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/pacotes.png)

## Protótipo de Tela 
### Cadastro de documento

![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/Cadastro_documento.png)

### Pesquisa de documento

![](https://github.com/KleytonAssis/MeuEmpregado/blob/master/MeuEmpregado/src/Imagens/Tela_Busca.JPG)