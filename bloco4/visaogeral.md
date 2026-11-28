#  Documentação Pipeline DevSecOps

Repositório: https://github.com/Bernardofbs/devsecops-trilha-bernardo
Render: https://devsecops-trilha-bernardo.onrender.com

## (Pré Bloco 1 e Bloco 1)

### Git, GitHub e VSCode
Antes de qualquer outra ação, o ambiente local foi configurado utilizando VSCode, Terminal e Git para editar o código e fazer seu versionamento, conectado a um repositório público no GitHub (`devsecops-trilha-bernardo`) onde também está o GitHub Actions utilizado nos blocos seguintes.

Para conseguir realizar pushs via terminal no Pop Linux e permitir alterações nos arquivos workflow, foi criado um Personal Access Token para o dispositivo `SACI PopOS`, restringindo as permissões apenas para repo e workflow. Ao fazer isso, evitei o uso da senha da conta e permite tirar o acesso apenas daquele computador sem afetar outros ambientes.

## Tipos de análise de segurança (SAST, DAST e SCA)
SAST (Static Application Security Testing): Análise estática do código. O código não será rodado enquanto a análise ocorre. Sua execução ocorre de maneira rápida e obtendo um feedback se o código está vulnerável ou não. 
DAST (Dynamic Application Security Testing): Análise é dinâmica. Não acontece o acesso ao código fonte, recebe apenas uma URL, execução é mais lenta.
SCA (Software Composition Analysis): Analisa as dependências de um projeto e sua composição. Procura em um banco de dados as vulnerabilidades já reportadas e traz feedbacks que já ocorreram com uma biblioteca ou outra composição do código. Pode sugerir correções de segurança, como atualizações para versões mais protegidas.