# Modelo de Documentação de Projetos Frontend
**ISTO NÃO FOI GERADO POR IA: Reserve tempo para ler e entender este documento, aplique no seu dia a dia laboral.**

## Objetivo
Um projeto bem documentado evita corrigir A e estragar B  
Um projeto bem documentado promove fácil manutenção e adição de funcionalidades  
Um projeto bem documentado evita retrabalho e promove o [método smart](https://vitorhpribeiro.medium.com/s-m-a-r-t-m-a-r-t-e-como-definir-metas-14772ee6155b)

## Características da Documentação
A documentação deve incluir características que o Desenvolvedor julgar necessárias, porém existem algumas que serão necessárias maioritariamente, tais como:
- Nome do Projeto
- Breve descrição do Projeto
- Regras de Negócio
- Fluxos de Ações
- Variáveis de Ambiente e seus valores (se conveniente)
- Link da Documentação da API (se houver)
- Link da API (se houver)
- Link do repositório remoto (github, ou outro)
- Link da versão em Staging (se houver)
- Link da versão em Produção (se houver)
- Como executar o projeto (se não for o padrão)

### Formato do Ficheiro
_Por padrão, muitas tecnologias usam o formato `.md` (markdown) e isso cria um excelente padrão na comunidade de desenvolvedores._

### Localização do Ficheiro
Em geral, criamos o(s) documento(s) na raiz do projeto (recomendado) como `README.md`, como ilustrado abaixo:
```text
src/
|
├── outras_pastas/
|    └── .../
|       ├── ficheiro.ts
|       └── ficheiro.html
|
└── readme.md									<- readme.md na raiz do projeto
```
Uma boa alternativa é criar uma pasta na raiz do projeto, onde estarão agrupados todos os ficheiros e/ou subpastas referentes à documentação, tal como o exemplo abaixo:
```text
src/
|
├── outras_pastas/
|    └── .../
|       ├── ficheiro.ts
|       └── ficheiro.html
├── docs/										<- pasta da documentação
|    ├── arquitetura_de_pastas.md
|    ├── regras_de_negocios.md
|    └── ...
|
└── readme.md 									<- opcional
```
Usamos essa abordagem quando precisamos documentar muitos elementos, como (todas as regras de negócio, funcionamento de componentes e interligações, etc.), evitando assim escrever um único `README.md` robusto.

**Conclusão**
Temos à nossa disposição várias formas de anexar a documentação do nosso projeto, porém, alinhado ao objetivo, precisamos padronizar a forma como documentaremos os nossos projetos, portanto seria plausível usarmos as duas aqui citadas.

## Quer aprender a escrever em Markdown?
Um Desenvolvedor precisa saber se comunicar com outros Desenvolvedores, e na comunidade a melhor maneira é por ficheiros `.md`. Acesse aqui as Documentações do [Markdown](https://www.markdownguide.org/)
- [Documentação Oficial](https://www.markdownguide.org/)
- [Documentação Alternativa no Medium](https://medium.com/@habbema/markdown-b430ebbe6e2c)

**Aprenda a formatar títulos e subtítulos, negrito e itálico, tabelas e imagens, código e citações e links e listas!**

## Quer aprender a listar a Arquitetura de Pastas no seu Projeto?
### Projeto Angular
Num projeto Angular é simples listar a árvore de diretórios via `cmd` ou `powershell`
1. Navegue até a pasta `src` do projeto
	- isso evita listar uma quantidade enorme de itens desnecessários como o `node_modules`, `.angular`, `.vscode`, etc.
1. Execute o comando `tree`
	- para incluir os ficheiros (`.ts`, `.html`, etc) use o parâmetro `/f`: `tree /f`
1. Copie e cole dentro da sua documentação
	- para documentação em `.md` preferencialmente dentro do bloco de código ``` conteúdo ``` quebrando linha.

## Quer testar o seu `.md` em tempo real?
Experimente o [Markdown Live Preview](https://markdownlivepreview.com/)  
Podes escrever/colar o seu `.md` e verás o resultado
![Imagem do funcionamento do Markdown Live Preview](https://raw.githubusercontent.com/evoliumvladmir/frontend-docs/refs/heads/main/Captura%20de%20Tela%20(70).png)
