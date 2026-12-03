# Documentação Bloco04

- Repositório: <https://github.com/Bernardofbs/devsecops-trilha-bernardo>
- Render: <https://devsecops-trilha-bernardo.onrender.com>
- Health Check: <https://devsecops-trilha-bernardo.onrender.com/health>

---

## 1.Visão geral da pipeline

Antes de qualquer outra ação, o ambiente local foi configurado utilizando VSCode, Terminal e Git para editar o código e fazer seu versionamento, conectado a um repositório público no GitHub (devsecops-trilha-bernardo) onde também está o GitHub Actions utilizado nos blocos seguintes.

Para conseguir realizar pushs via terminal no Pop Linux e permitir alterações nos arquivos workflow, foi criado um Personal Access Token para o dispositivo SACI PopOS, restringindo as permissões apenas para repositório e workflow. Ao fazer isso, evitei o uso da senha da conta e permite tirar o acesso apenas daquele computador sem afetar outros ambientes.

A atomatização de deploys foi construída no GitHub Actions e funciona da seguinte forma:

1. Gatilho (push ou pull_request na main): Sempre que uma alteração é enviada para a branch principal, o GitHub faz uma máquina virtual Linux limpa e temporária, seguindo os requisitos contidos no Dockerfile, e segue para as inspeções da pipeline para validar o projeto.

2. Gates de segurança (security-gates): O código passa por três ferramentas de segurança respectivamente: Semgrep (SAST), Gitleaks (para senhas) e Trivy (SCA). Se qualquer uma delas encontrar uma falha crítica, ela retorna código de saída 1 (O codigo de erro "vermelho") e interrompe a pipeline na hora.

3. Deploy: O Deploys apenas acontece após o push passar por todos os 3 verificadores. O GitHub Actions aciona o Hook, implementado para o Render não dar deploy automaticamente como padrão,  e publica a aplicação automaticamente.

---

## 2.Funções de cada Gate

- Semgrep (SAST, Análise estática):
  - Analisa o código sem executar a aplicação, buscando más práticas de configuração.
  - Aponta diretamente para o Dockerfile usando o pacote de regras (--config "p/dockerfile") e a flag (--error). O --error é essencial pois obriga o Semgrep a lançar código de saída 1 e trava a pipeline caso encontre alguma falha grave, ao invés de exibir apenas um aviso.
- Gitleaks (Detecção de vazamento de senhas):
  - Vasculha todos os arquivos atuais e commits anteriores em busca de senhas, chaves de API e tokens expostos.
  - fetch-depth: 0 para baixar todo o histórico de commits do repositório, assim o Gitleaks consegue detectar até mesmo credenciais vazadas no passado e removidas depois. Além disso, o token utilizado para push no ambiente local (Pop!_OS) foi criado com permissões restritas apenas aos espaços necessários repo e workflow.
- Trivy (SCA e scan de container):
  - Realiza a análise de composição de software, comparando as bibliotecas do projeto e os pacotes do sistema operacional do container com bancos de dados de vulnerabilidades conhecidas (CVEs).
  - Primeiro no sistema de arquivos audita as dependências Node.js, e depois sobre a imagem Docker construída. Ambas as etapas usam severity: 'CRITICAL e exit-code: 1, bloqueando o avanço para o deploy caso exista qualquer CVE crítica.

---

## 3.Vulnerabilidades encontradas e correções

1. Container root:
   - O Semgrep identificou a ausência de definição de usuário no Dockerfile, fazendo com que a aplicação rodasse como root (super usuário), o que impactaria muito em uma eventual invasão.
   - Correção: Transferência da posse do /app para um usuário comum "chown" e definição de USER node para limitar as permissões da aplicação dentro do container. Assim, o enventual invasor ficaria preso a essas limitações.
2. Imagem com CVEs e node:14:
   - O Trivy bloqueou a pipeline ao detectar múltiplas CVEs na imagem base original node:14 (desatualizada).
   - Correção: Atualização da imagem base para node:22 (versão atual e imagem Linux, superfície para atacar), atualização dos pacotes do sistema via e instalação apenas das dependências de necessárias.

---

## 4.Deploy automático no render

Para impedir que um código vulnerável fosse publicado antes da confirmação das 3 análises de segurança, o auto deploy padrão do Render foi desativado. Foi configurado um Deploy Hook salvo como url secreta no GitHub.

No pipeline, o deploy possui security-gates e (if: github.ref == 'refs/heads/main' && github.event_name == 'push'). Dessa forma, o gatilho para publicação deixa de ser apenas um push e passa a ser a aprovação completa nos gates de segurança, disparando a atualização depois de seguir esses passos.

**Observação!!!** O render utilizado foi no plano Free, o container hiberna após 15 minutos de inatividade, podendo levar cerca de 50 segundos para responder à primeira requisição após ligar.
