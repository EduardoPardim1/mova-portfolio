# AUDIT.md — Auditoria de exposição do repositório MOVA

Data: 2026-12-10. Escopo: repositório público `EduardoPardim1/mova-portfolio` (branch `main`, verificado ao vivo na página do GitHub) e os pacotes locais `~/workspace/mova-github/` e `~/workspace/mova-github-v2/`.

## O que está público

- **O repositório é público** (visibilidade: Public, 0 estrelas, 0 forks, 6 commits). Qualquer pessoa pode ler o código.
- **A árvore completa do código está no repositório** — não só o zip: `src/`, `docs/`, `research/`, `supabase/migrations/`, `tests/`, além de `mova-github.zip` (221 arquivos) na raiz.
- **Identidade do perfil:** o nome de usuário do GitHub (`EduardoPardim1`) aparece como dono do repositório, como em qualquer repositório público. É a única identificação pessoal presente.
- **IDs públicos de vídeos do YouTube** em `real-video-results.csv` (apenas os IDs e as métricas agregadas dos 33 vídeos públicos testados).
- **Uma menção ao nome de usuário** em `docs/TEST_REPORT.md` (referência à origem da réplica local).

## O que NÃO está exposto

Verificado por busca no pacote local e na página pública do repositório:

| Item | Resultado |
|---|---|
| Credenciais / chaves / tokens reais | **Nenhum.** `.env.example` contém apenas placeholders (`your-project.supabase.co`, `your-anon-key`, chaves Stripe comentadas e vazias; `STRIPE_WEBHOOK_SECRET=<redacted>` é literalmente a palavra "redacted"). |
| `.env.local` | **Não existe** no pacote nem no repositório. O `.gitignore` ignora `.env` e `.env.*` (exceto `.env.example`). |
| Chave `service_role` do Supabase | **Ausente.** Aparece apenas como palavra em testes e documentação, nunca como valor. |
| Dados de pacientes | **Nenhum.** Nenhum nome, CPF, e-mail, telefone ou prontuário em `src/`, `docs/` ou `supabase/`. As tabelas de pacientes existem apenas como schema (migrations), sem linhas. |
| E-mails | **Nenhum** endereço de e-mail real em `src/`, `docs/` ou `supabase/`. |
| Vídeos | **Nenhum.** Nenhum arquivo `.mp4`, `.mov`, `.avi` ou `.webm` no zip nem no pacote (o `.gitignore` bloqueia esses formatos). |
| Caminhos do PC do usuário | **Nenhum.** Nenhuma ocorrência de `C:\Users`, `/home/` ou `/Users/` nos READMEs. |
| Dados brutos de datasets | **Nenhum.** Apenas pesos treinados e resultados agregados. |
| Dados do PC / arquivos pessoais | **Nenhum.** Nada fora do código do projeto foi incluído. |

Observação: as strings `sb_secret_fixture` e semelhantes em `tests/` são valores fictícios de teste, não chaves reais.

## Atenção: preços sugeridos ainda estão no repositório

Os valores sugeridos **R$ 79/mês** e **R$ 249/mês** foram removidos dos READMEs (v1 e v2), mas **continuam presentes** em outros arquivos públicos:

- `docs/PLANOS.md` e `docs/SECURITY_SALES_REPORT.md` (tabelas de planos sugeridos)
- `docs/TEST_REPORT_FINAL.md` (descrição da landing)
- `src/app/page.tsx` (seção de planos da landing) e `src/app/(app)/subscription/page.tsx` (preços exibidos na tela de assinatura)

Isso não expõe dados pessoais — são apenas valores sugeridos, marcados como sugestão, com cobrança desativada — mas contradiz a decisão de não mostrar preços no GitHub. Para remover por completo, é preciso editar esses arquivos e a landing, não só o README. O README v3 não menciona preços, planos ou vendas.

## Sobre as imagens (v2)

O README v2, atualmente no ar, exibe 12 imagens (7 prints de telas + diagrama + 4 gráficos). Os prints mostram apenas a interface genérica do app com formulários vazios — **nenhum dado pessoal, nome ou e-mail aparece neles**. Mesmo assim, o usuário pediu menos imagem e mais discrição: o README v3 usa **uma única imagem** (o diagrama de arquitetura) e nenhuma galeria de prints.

## Conclusão

**Nada do PC do usuário, nenhum dado pessoal, nenhuma credencial e nenhum dado de paciente está exposto no perfil público.** O que está público é o código-fonte, a documentação técnica e os resultados agregados dos testes — que é o propósito de um repositório de portfólio. O único ponto a corrigir, se o usuário quiser, é a presença dos preços sugeridos nos docs e no código da landing/assinatura.
