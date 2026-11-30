# Agência MKT — CI validation

Este repositório público hospeda somente a automação de validação. O código-fonte do site permanece exclusivamente no repositório privado:

- Fonte privada: https://github.com/marketingdigitalmkt24-code/comprar-seguidores-instagram
- Workflow: `.github/workflows/validate-private.yml`

## Automação contínua

- Branch privada monitorada: `fix/synchronize-package-lock-pr130`, baseada na consolidação SEO #130 (state hubs + guia de crescimento no Instagram + links internos do cluster).
- O workflow também executa automaticamente quando há commit no repositório executor (push em main) e consulta a cada 15 minutos o HEAD da branch privada `fix/synchronize-package-lock-pr130`.
- Quando encontra um SHA novo, executa `npm ci`, `npm run build`, verificação de prerender, lint geral, lint focado nos arquivos SEO tocados e `npm test` no commit exato. Os checks são independentes para que falhas no lint não impeçam os testes. Bun é instalado em versão fixada para os testes que usam Bun.
- O lint geral legado é informativo e não bloqueia o resultado do job enquanto a dívida antiga é tratada; seu resultado continua explícito no resumo. Build, prerender, lint SEO focado e testes continuam bloqueantes.
- Depois de build + verificação de prerender + lint SEO focado + testes passarem, registra o SHA no cache, mesmo que o lint geral legado continue falhando. Assim, evita repetir a mesma execução a cada 15 minutos. SHA novo reabre todos os checks, incluindo lint geral.
- O acionamento manual continua disponível apenas como opção de diagnóstico, aceitando um SHA específico. Não é necessário para o fluxo normal.

- O verificador de prerender agora exige sete guias educacionais estáticos, incluindo o guia de crescimento no Instagram integrado à PR #130.

- A verificação do guia também confere que a dataModified do Article JSON-LD estática corresponde à data de atualização visível.

- Última validação completa concluída: run #46414381760, SHA privado `6fe8dd60c848fdbc4c63ab5a471c6369d3fabc34` (npm ci, build, prerender, SEO scoped lint, Node/Bun tests e cache passaram). O lint geral legado e o monitor live são informativos; o relatório live dessa execução encontrou 33 canonicals da produção ainda não atualizados (27 hubs estaduais e 6 municipais), aguardando merge/deploy autorizado.

## Configuração obrigatória (uma vez)

1. Crie um fine-grained personal access token com expiração adequada.
2. Restrinja o acesso a **somente** `comprar-seguidores-instagram`.
3. Conceda apenas **Contents: Read-only**.
4. Neste repositório público, abra **Settings → Secrets and variables → Actions → New repository secret**.
5. Nome: `PRIVATE_REPO_READ_TOKEN`; valor: o PAT criado.
6. Não compartilhe o token em chats, issues, commits ou logs. Rotacione/revogue-o quando não for mais necessário.

O secret já configurado deve continuar válido; a automação não exige permissão de escrita no repositório privado nem um novo token.

## Segurança

- O workflow só lê o repositório privado e faz checkout do SHA exato que resolveu.
- O token é usado somente para leitura e não é persistido no Git config.
- Não são enviados artefatos contendo o código-fonte.
- Não há etapas de deploy, publicação, acesso a banco, Stripe, secrets de produção ou alteração do repositório privado.
- Mantenha o acesso de escrita a este repositório público restrito a pessoas de confiança: quem puder alterar o workflow pode alterar o uso do segredo.
- O runner padrão hospedado pelo GitHub para repositórios públicos está sujeito às políticas e limites operacionais do GitHub.

## Importante

O repositório privado continua sendo a fonte oficial. A validação pública não copia nem promove código de volta: ela testa um commit que já existe no privado. A aprovação de PR, merge e publicação continuam sendo etapas separadas e dependem de autorização explícita.
