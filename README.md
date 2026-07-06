# 📈 APIA / EuProfessor — Diário de Evolução

Histórico de decisões técnicas e incidentes da **APIA** (euprofessor.site),
plataforma SaaS que gera materiais pedagógicos com IA (planos de aula,
PEIs, provas, atividades adaptativas). Este diário foca na engenharia —
deploy, integrações, dados e confiabilidade — para leitura por perfis
técnicos.

> Arquitetura: frontend + backend containerizados (Docker), Postgres
> (`ap_saas`), Nginx reverse proxy com SSL, integrações com LLM,
> pagamentos (Mercado Pago) e automações. CI/CD via GitHub Actions.

---

## 2026-06 · Estabilização de CI/CD e conectividade

- **Pipeline de CI/CD reparado.** Job de notificação referenciava um
  estágio inexistente e um segredo de host corrompido quebrava o
  deploy; corrigido alinhando os nomes de jobs e a configuração de
  conexão do runner com o VPS.
- **Corrida entre deploy e workflows eliminada.** Remoção de gatilho de
  `push` que disparava rebuilds concorrentes durante o deploy do
  container, causando estados inconsistentes.

## 2026-05 · Pagamentos e planos

- **Integração Mercado Pago** com quatro planos de produção (Starter,
  PRO, MAX-PRO, Enterprise), endpoint de webhook e migração de schema
  (Prisma) para ativação de assinatura.

## 2026-04 · Correção de modelo de IA e dados

- **Incidente de modelo de LLM depreciado.** Um identificador de modelo
  descontinuado, persistido em tabela de configuração no Postgres,
  gerava erro 404 nas gerações; resolvido com atualização direta no
  banco após diagnóstico da origem (config, não código).
- Iterações de correção do backend empacotadas e versionadas.

## 2026-03 · Base do SaaS multi-tenant

- Estruturação do backend containerizado, banco `ap_saas` e deploy
  automatizado. Início do versionamento do código e da separação
  explícita entre segredos (fora do Git) e configuração.

---

### Notas de engenharia

- **Deploy consciente de container:** o código roda a partir da imagem
  Docker (`/app/dist`), então correções exigem atualizar a imagem — não
  basta editar o host. Aprendizado incorporado ao fluxo de deploy.
- **Segredos fora do versionamento:** `.env`, chaves de pagamento e de
  API nunca entram no Git (`.gitignore` + verificação de histórico).
- **Diagnóstico na fonte certa:** vários incidentes (404 de modelo, CI
  quebrado) tinham causa em configuração/dados, não no código —
  documentado para acelerar triagem futura.
