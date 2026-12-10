# MOVA — Análise da marcha para fisioterapia

Ferramenta de apoio ao fisioterapeuta para acompanhar a marcha do paciente — passos por pé, cadência e simetria — a partir de vídeo ou de sensor IMU no pé, sem equipamento de laboratório.

> Projeto experimental de software e visão computacional. Sem validação clínica. Não faz diagnóstico, não emite laudo e não substitui o julgamento profissional.

## Stack

Next.js · React · TypeScript · Tailwind CSS · Supabase · MediaPipe · Python

## O que é

Uma aplicação web com persistência multi-organização, relatórios em PDF e experimentos de detecção temporal de passos. O fisioterapeuta cadastra o paciente, grava ou envia o vídeo (ou fixa o sensor no pé), revisa o resultado e gera o relatório.

## Arquitetura

![Diagrama de arquitetura: captura, percepção, TCN, revisão, APIs, persistência e relatório](docs/images/architecture.png)

Vídeo ou IMU → percepção no navegador (MediaPipe / DeviceMotion) → modelo TCN em JavaScript → passos por pé, cadência e simetria → revisão do fisioterapeuta → relatório PDF e evolução, com persistência no Supabase (PostgreSQL + RLS).

| Módulo | Implementação |
|---|---|
| Vídeo | MediaPipe no navegador + TCN de detecção de contatos por pé em JavaScript |
| Sensor IMU | Captura via DeviceMotion e Web Bluetooth + TCN de sensor em JavaScript |
| Persistência | Supabase (PostgreSQL, RLS, Storage privado), migrations 001–009 |
| Relatórios | PDF com snapshot versionado e download autenticado |

## Resultados

Meta técnica: F1 ≥ 0,90 na identificação de contatos dos pés, tolerância ±100 ms.

| Caso testado | Resultado |
|---|---|
| Vídeo em laboratório, adultos saudáveis (GPJATK, 152 sequências, 32 sujeitos) | **F1 0,984** · erro de cadência 2,5% |
| Sensor IMU no pé, geral (IPOL, 230 sujeitos, 1.020 trials) | **F1 0,918** · erro de cadência 1,52% |
| Sensor IMU, grupo neurológico | F1 0,894 (meta 0,90) |
| Vídeo em marcha patológica geral (LIVE-GaitNeuroKids, 59 crianças) | F1 0,799 |
| Vídeo fora do laboratório (33 vídeos do YouTube) | F1 0,154 |

O vídeo é confiável apenas nas condições validadas em laboratório. Fora disso, a precisão cai muito. Nenhum hardware real foi testado — nenhum celular foi fixado no pé de ninguém e nenhum sensor Bluetooth real foi pareado.

Detalhes e metodologia: `docs/TEST_REPORT_FINAL.md` e `docs/TEST_REPORT_VIDEO_V4.md`.

## Executar localmente

```bash
npm ci --ignore-scripts
cp .env.example .env.local
npm run dev   # http://localhost:3000
```

A página inicial funciona sem Supabase. As rotas privadas exigem um projeto Supabase próprio, com `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY` (somente a chave pública). Aplique as migrations `supabase/migrations/001–009` em ordem, num ambiente isolado, antes do primeiro uso.

## Testes

```bash
npm run typecheck
npm run lint
npm test            # 362 testes, 38 arquivos
npm run test:python # 14 testes
npm run build
```

Verificado em 2026-12-09: typecheck, lint, testes e build passando, 0 falhas.

## Segurança e privacidade

Autenticação Supabase (PKCE), rotas protegidas, autorização por organização, Row Level Security, exclusão definitiva de paciente (LGPD art. 18), `audit_logs`, headers de segurança, rate limiting e validação estrita de entrada (Zod). Cobrança desativada.

## Dados e licenças

| Fonte | Uso | Licença |
|---|---|---|
| IPOL Human Locomotion (Truong et al., 2019) | Treino do TCN de sensor | CC-BY-NC-SA |
| GPJATK (Kwolek et al., 2019) | Treino/validação do TCN de vídeo | Uso científico |
| LIVE-GaitNeuroKids (Fernández-González et al., 2026) | Validação patológica | CC BY 4.0 |
| SynthGait-19K | Apenas pesquisa; o modelo do app não foi treinado nele | Não-comercial |

Os dados brutos desses datasets não estão neste repositório — apenas os pesos treinados e os resultados agregados.

## Privacidade do repositório

Este repositório não contém dados pessoais, credenciais, chaves, dados de pacientes ou vídeos. As variáveis de ambiente são apenas placeholders em `.env.example`; `.env.local` nunca é versionado. Ver auditoria em `AUDIT.md`.

## Documentação

| Documento | Conteúdo |
|---|---|
| `docs/TEST_REPORT_FINAL.md` | Relatório final completo |
| `docs/TEST_REPORT_VIDEO_V4.md` | Validação patológica e em vídeo selvagem |
| `docs/TEST_REPORT_REAL_VIDEOS.md` | Teste com 33 vídeos reais |
| `docs/VIDEO_TCN_INTEGRATION.md` | TCN de vídeo portado para JavaScript |
| `docs/DESIGN_REVIEW.md` | Auditoria de design/UX |
| `docs/SECURITY_SALES_REPORT.md` | Segurança e checklist de configuração |
| `CHANGELOG.md` | O que foi feito em 2026-12-09 |
