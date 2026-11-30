# Agência MKT — CI validation

Este repositório público hospeda somente a automação de validação. O código-fonte do site permanece exclusivamente no repositório privado:

- Fonte privada: https://github.com/marketingdigitalmkt24-code/comprar-seguidores-instagram
- Workflow: `.github/workflows/validate-private.yml`

## Configuração obrigatória (uma vez)

1. No GitHub, crie um fine-grained personal access token (PAT) com expiração curta.
2. Restrinja o acesso a **somente** `comprar-seguidores-instagram`.
3. Conceda apenas **Contents: Read-only**. Não conceda escrita, Actions, Administration, Secrets ou acesso a outros repositórios.
4. Neste repositório público, abra **Settings → Secrets and variables → Actions → New repository secret**.
5. Nome: `PRIVATE_REPO_READ_TOKEN`; valor: o PAT criado.
6. Não compartilhe o token em chats, issues, commits ou logs. Rotacione/revogue-o quando não for mais necessário.

## Executar uma validação

1. Abra **Actions → Validate private SEO project → Run workflow**.
2. Informe o SHA completo (40 caracteres) do commit privado que deseja validar.
3. Execute. O job fará checkout desse SHA exato e rodará `npm ci`, `npm run build`, `npm run lint` e `npm test`.
4. O resultado comprova somente aquele SHA. Não faz merge nem deploy.

## Segurança

- O workflow só é iniciado manualmente (`workflow_dispatch`).
- O token é usado exclusivamente pela etapa de checkout e as credenciais não são persistidas no Git config.
- Não são enviados artefatos contendo o código-fonte.
- Não há etapas de deploy, publicação, acesso a banco, Stripe, secrets de produção ou alteração do repositório privado.
- Mantenha o acesso de escrita a este repositório público restrito a pessoas de confiança: quem puder alterar o workflow pode alterar o uso do segredo.
- Revise alterações no workflow antes de executá-lo. Nunca execute workflows de branches ou contribuições não confiáveis com esse segredo.
- O runner padrão hospedado pelo GitHub para repositórios públicos está sujeito às políticas e limites operacionais do GitHub; isso não elimina limites gerais da plataforma.

## Importante

O repositório privado continua sendo a fonte oficial. A validação pública não copia nem promove código de volta: ela testa um commit que já existe no privado. A aprovação de PR, merge e publicação continuam sendo etapas separadas e dependem de autorização explícita.
