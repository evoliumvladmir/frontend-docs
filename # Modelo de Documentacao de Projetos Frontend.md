# Modelo de Documentacao de Projetos Frontend
**ISTO NAO FOI GERADO POR IA: Reserve tempo para ler e entender este documento, aplique no seu dia a dia laboral.**

## Objetivo

Um projeto bem documentado evita corrigir A e estragar B  
Um projeto bem documentado promove facil manutencao e adicao de funcionalidades  
Um projeto bem documentado evita retrabalho e promove o metodo smart  

## Caraterista da Documentacao

A documentacao deve incluir caracteristicas que o Desenvolvedor julgar necessario, porem existem algumas que sempre serao necessarias, tais como:

- Nome do Projeto
- Breve descricao do Projeto
- Regras de Negocios
- Fluxos de Acoes
- Variaveis de Ambiente e seus valores (se conveniente)
- Link da Documentacao da API (se haver)
- Link da API (se haver)
- Link do repositorio remoto (github, ou outro)
- Link da versao em Staging (se haver)
- Link da versao em Producao (se haver)
- Como executar o pojeto (se nao for o padrao)

### O que NÃO colocar no README principal

Evitar transformar o README.md em uma documentação gigante.

Por exemplo, não colocar nele:

- todas as regras de negócio
- documentação completa da API
- todos os endpoints
- explicação de cada componente
- todos os modelos
- código-fonte
- changelog completo
- decisões arquiteturais detalhadas

Ao inves disso, usa uma pasta na raiz do projeto como explicado mais abaixo.

### Formato do Ficheiro

_Por padrao, muitas tecnologias usam o formato `.md` (markdown) e isso cria um excelente padrao na comunidade de desenvolvedores._

### Localizacao do Ficheiro

Em geral criamos o(s) documento(s) na raiz do projeto (recomendado) como `README.md`, como ilustrado abaixo:

```txt
src/
|
├── outras_pastas/
|    └── .../
|       ├── ficheito.ts
|       └── ficheiro.html
|
└── readme.md/									<- readme.md na raiz do projeto

```

Uma boa alternativa eh criar uma pasta na raiz do projeto, onde estarao agrupados todos os ficheiros e/ou subpastas referentes a documentacao, tal como o exemplo abaixo:

```txt
src/
|
├── outras_pastas/
|    └── .../
|       ├── ficheito.ts
|       └── ficheiro.html
├── docs/										<- pasta da documentacao
|    ├── arquitetura_de_pastas.md
|    ├── regras_de_negocios.md
|    └── ...
|
└── readme.md 									<- opcional

```

**Conclusao**

Temos a nossa disposicao varias formas de anexar a documentacao do nosso projeto, porem, alinhado ao objetivo, precisamos padronizar a forma como documentaremos os nossos projetos, portanto seria plausivel usarmos as duas aqui citadas.


## Quer aprender a escrever em Markdown?

Um Desenvolvedor precisa saber se comunicar com outros Desenvolvedores, e na comunidade a melhor maneira eh por ficheiros `.md`. Acesse aqui as Documentacoes do [Markdown](https://www.markdownguide.org/)
- [Documentacao Oficial](https://www.markdownguide.org/)
- [Documentacao Alternativa no Medium](https://medium.com/@habbema/markdown-b430ebbe6e2c)

**Aprenda a formatar tiutlos e subtitulos, negrito e italico, tabelas e imagens, codigo e citacoes e links e listas!**

## Quer aprender a listar a Arquitetura de Pastas no seu Projeto?

### Projeto Angular

Num projeto angular eh simples listar a arvore de diretorios via `cmd` ou `powershell`
1. Navegue ate a pasta `src` do projeto
	- isso evita listar uma quantidade enorme de itens desnecessarios como o `node_modules`, `.angular`, `.vscode`, etc.
1. Executa o comando `tree`
	- para incluir os ficheiros (`.ts`, `.html`, etc) use o paramentro `/f`: `tree /f`
1. Copie e leve dentro da sua documentacao
	- para documentacao em `.md` preferencialmente dentro do bloco de codigo ``` conteudo ``` quebrando linha.

## Quer testar o seu `.md` em tempo real?

Experimente o [Markdown Live Preview](https://markdownlivepreview.com/)  
Podes escrever/colar o seu `.md` e veras o resultado
![Imagem do funcionamento do Markdown Live Preview](https://raw.githubusercontent.com/evoliumvladmir/frontend-docs/refs/heads/main/Captura%20de%20Tela%20(70).png)