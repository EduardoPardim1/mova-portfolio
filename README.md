# MOVA — Análise da marcha para fisioterapia

**Transformando movimento em informação.**

O MOVA ajuda o fisioterapeuta a acompanhar a marcha do paciente — passos, ritmo e simetria entre os pés — a partir de um vídeo ou de um sensor no pé, sem equipamento de laboratório. O profissional grava, o sistema conta, e o fisioterapeuta revisa e decide.

> ⚠️ **Leia antes de usar:** o MOVA é uma **ferramenta de apoio ao fisioterapeuta**. Não faz diagnóstico, não emite laudo e não substitui o julgamento profissional. **Não é validação clínica.** Os resultados valem para os casos testados, descritos com honestidade na seção [Resultados](#-resultados-honestos) — inclusive os que **não** funcionaram.

---

## Em 30 segundos

| | |
|---|---|
| **Para quem** | Fisioterapeutas e clínicas de reabilitação |
| **O que faz** | Conta passos por pé, calcula cadência e simetria, organiza pacientes e gera relatório em PDF |
| **Como** | Vídeo lateral no celular **ou** sensor IMU no pé, com um modelo de IA (TCN) rodando no navegador |
| **O que não faz** | Diagnóstico, laudo, ou análise confiável de qualquer vídeo, de qualquer jeito (ver [Limitações](#-limitações)) |

![Página inicial do MOVA (desktop)](docs/images/screenshot-home-desktop.png)

---

## Como funciona — 3 passos

### 1 · Cadastre o paciente
Nome, dados básicos e consentimento (LGPD), em menos de 1 minuto. Os dados ficam isolados por organização.

### 2 · Grave ou envie o vídeo — ou fixe o sensor no pé
- **Vídeo:** vista lateral, câmera parada, boa luz, pessoa inteira no quadro.
- **Sensor:** celular fixado no pé/tornozelo, ou sensor IMU por Bluetooth.

### 3 · Revise e gere o relatório
O resultado aparece em linguagem simples — passos, ritmo, regularidade — com um aviso claro sobre a confiança daquela medição. O fisioterapeuta revisa, anota as observações e baixa o PDF.

![Página inicial do MOVA no celular](docs/images/screenshot-home-mobile.png)

![Como a análise funciona](docs/images/architecture.png)

---

## Resultados honestos

Meta técnica do projeto: **F1 ≥ 0,90** na identificação de contatos dos pés, com tolerância de **±100 ms**. F1 combina precisão e recall: 1,00 seria perfeito, 0,90 significa 9 acertos em cada 10 eventos, no tempo certo.

### ✅ O que funciona

| Caso testado | Resultado | Base |
|---|---:|---|
| **Vídeo em laboratório** (adultos saudáveis) | **F1 0,984** · erro de cadência 2,5% · abstinência 0/152 | TCN treinado no GPJATK, 152 sequências, 32 sujeitos |
| **Sensor IMU no pé** (geral) | **F1 0,918** · erro de cadência 1,52% · abstinência 0/1.020 | IPOL, 230 sujeitos, 1.020 trials, 40.465 passos |
| **Sensor — contato do pé** | **F1 0,936** | IPOL, só o evento de contato (TS) |
| **Sensor — saudável / ortopédico** | F1 0,977 / 0,945 | IPOL, por grupo |

![F1 do vídeo em laboratório](docs/images/results-f1-video-lab.png)

![F1 do sensor por grupo](docs/images/results-f1-sensor.png)

![Erro de cadência por método](docs/images/results-cadence-error.png)

### ❌ O que NÃO funciona ainda

| Caso testado | Resultado | O que isso significa |
|---|---:|---|
| **Vídeo em marcha patológica geral** | F1 **0,799** | Abaixo da meta. Só paralisia cerebral pediátrica passou (0,916, amostra pequena) |
| **Vídeo fora do laboratório (YouTube, 33 vídeos)** | F1 **0,154** · erro de cadência 43,6% | Não use vídeo de rua: o modelo detecta só 1 em cada 3 passos |
| **Sensor — grupo neurológico** | F1 **0,894** (meta 0,90, faltam 0,006) | O contato do pé, isolado, passou (0,912); o gargalo é o fim do passo |
| **Hardware real** | **Não testado** | Nenhum celular foi fixado no pé de ninguém; nenhum sensor Bluetooth real foi pareado |
| **Cobrança real** | **Desativada** | Webhook 501, checkout desligado de propósito |

![F1 do vídeo fora do laboratório](docs/images/results-f1-video-real.png)

**Regra do sistema:** quando o sinal é ruim, o MOVA se abstém em vez de inventar um número. Isso é proposital — e é por isso que a abstinência aparece tanto nos testes de vídeo selvagem.

Detalhes completos, com metodologia e tabelas por vídeo: [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) · [docs/TEST_REPORT_VIDEO_V4.md](docs/TEST_REPORT_VIDEO_V4.md) · [docs/TEST_REPORT_REAL_VIDEOS.md](docs/TEST_REPORT_REAL_VIDEOS.md)

---

## Telas

| Página inicial (desktop) | Login (celular) |
|---|---|
| ![Página inicial](docs/images/screenshot-home-desktop.png) | ![Login no celular](docs/images/screenshot-login-mobile.png) |

Design avaliado em 2026-12-09: **nota 8,0/10** — simples o suficiente para usar no celular, sem encher a tela de dados. Ver [docs/DESIGN_REVIEW.md](docs/DESIGN_REVIEW.md).

---

## Como rodar localmente

Pré-requisitos: **Node.js 20+** e npm. Python 3 é necessário só para os testes de comparação temporal.

```bash
npm ci --ignore-scripts
cp .env.example .env.local   # configure o Supabase (abaixo)
npm run dev                  # http://localhost:3000
```

A página inicial funciona sem Supabase. As rotas privadas (pacientes, avaliações) exigem um projeto Supabase configurado:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua-chave-anon
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

> 🔒 **Nunca** coloque a `service_role key` em variável `NEXT_PUBLIC_` nem commite `.env.local`. O `.env.example` traz só placeholders. Sem as chaves de servidor, o app funciona em modo demonstração (sem cobrança).

Aplique as migrations em ordem, num ambiente isolado, antes do primeiro uso:

```bash
# supabase/migrations/001–009, em ordem, no seu projeto Supabase
```

### Testes

```bash
npm run typecheck   # TypeScript
npm run lint        # ESLint
npm test            # Vitest — 362 testes, 38 arquivos ✅
npm run test:python # 14 testes ✅
npm run build       # Build de produção ✅
```

---

## Estrutura do projeto

```text
src/app/              páginas e APIs (App Router)
src/components/       interface, análise de vídeo/sensor e relatórios
src/lib/              domínio, Supabase e módulos experimentais
src/lib/experimental/ TCN de vídeo (gait-video-tcn.ts) e heurísticas v1.1/v1.2
src/lib/imu/          coleta IMU e TCN de sensor em JS
public/video/         pesos do TCN de vídeo (GPJATK, fold 0)
public/imu/           pesos do TCN de sensor (IPOL, fold 0) + demonstração
model/                treino do sensor (PyTorch/ONNX, 5 folds) e resultados
supabase/migrations/  esquema 001–009 (RLS, integridade, consentimento LGPD)
research/             comparação temporal em Python
tests/                testes offline (sem contas reais)
docs/                 relatórios, roteiro de demonstração e imagens
```

### Arquitetura (resumo)

Vídeo ou IMU → percepção no navegador (MediaPipe / DeviceMotion) → modelo TCN em JavaScript → passos por pé, cadência e simetria → revisão do fisioterapeuta → relatório PDF e evolução, com persistência no Supabase (PostgreSQL + RLS).

## Segurança e privacidade

- Autenticação Supabase (PKCE), rotas protegidas por middleware, autorização por organização em todas as APIs.
- Row Level Security (migrations 001–009), armazenamento privado, exclusão definitiva de paciente (LGPD art. 18) e `audit_logs`.
- Headers de segurança, rate limiting nas APIs sensíveis, teto de upload (100 MB) e validação estrita de entrada (Zod).
- Consentimento registrado (`consent_given_at`, versão `mova-lgpd-1`).
- Detalhes e checklist de configuração antes de expor o app: [docs/SECURITY_SALES_REPORT.md](docs/SECURITY_SALES_REPORT.md)

## Planos (sugestão — a confirmar)

> Os valores abaixo são **sugestões**, não preços contratados. A cobrança está **desativada** nesta versão.

| Plano | Preço sugerido | Pacientes | Avaliações/mês |
|---|---:|---:|---:|
| Demonstração | R$ 0 | 10 | 3 |
| Profissional | R$ 79/mês | 100 | 100 |
| Clínicas | R$ 249/mês | 1.000 | 1.000 |

Detalhes e regras comerciais a decidir: [docs/PLANOS.md](docs/PLANOS.md). Termos e Privacidade são **rascunho para advogado**: [docs/TERMOS_PRIVACIDADE.md](docs/TERMOS_PRIVACIDADE.md).

## Limitações — leia antes de vender ou usar

1. **Vídeo só é confiável em laboratório, com adultos saudáveis.** Fora disso (marcha patológica, vídeo de rua, câmera em movimento), a precisão cai muito — ver a tabela acima.
2. **Sensor exige IMU no dorso do pé.** Celular no bolso é outro sinal e não foi validado; a captura por celular ainda não foi testada com hardware real.
3. **Eventos do sensor são HO/TS**, não heel-strike direto: o contato (TS) ocorre ~50–120 ms depois do heel-strike. Contagem e cadência são as mesmas; o instante não é.
4. **Nada aqui é validação clínica.** Não use para diagnóstico, laudo ou decisão de tratamento.
5. **Cobrança real desativada** e Termos pendentes de revisão jurídica — não venda antes de resolver os itens de [docs/SECURITY_SALES_REPORT.md](docs/SECURITY_SALES_REPORT.md) §6.

## Dados e licenças

| Fonte | Uso | Licença |
|---|---|---|
| IPOL Human Locomotion (Truong et al., 2019) — IMU + passos anotados | Treino do TCN de sensor | CC-BY-NC-SA |
| GPJATK (Kwolek et al., 2019) — vídeo + MoCap | Treino/validação do TCN de vídeo | Uso científico |
| LIVE-GaitNeuroKids (Fernández-González et al., 2026) | Validação patológica v4 | CC BY 4.0 |
| SynthGait-19K | **Apenas pesquisa** — o modelo do app **não** foi treinado nele | Não-comercial |

Os dados brutos desses datasets **não** estão neste repositório (só os pesos treinados e os resultados agregados). Nenhum vídeo do YouTube, nenhum dado de paciente e nenhuma credencial foram incluídos.

## Documentação

| Documento | Conteúdo |
|---|---|
| [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) | Relatório final completo: números, segurança, vendas, testes |
| [docs/TEST_REPORT_VIDEO_V4.md](docs/TEST_REPORT_VIDEO_V4.md) | Validação em marcha patológica e vídeo selvagem |
| [docs/TEST_REPORT_REAL_VIDEOS.md](docs/TEST_REPORT_REAL_VIDEOS.md) | Teste com 33 vídeos reais do YouTube |
| [docs/VIDEO_TCN_INTEGRATION.md](docs/VIDEO_TCN_INTEGRATION.md) | Como o TCN de vídeo foi portado para JavaScript |
| [docs/DESIGN_REVIEW.md](docs/DESIGN_REVIEW.md) | Auditoria de design/UX (nota 8,0/10) |
| [docs/DEMO_ROTEIRO.md](docs/DEMO_ROTEIRO.md) | Roteiro de demonstração de 10 minutos |
| [docs/SECURITY_SALES_REPORT.md](docs/SECURITY_SALES_REPORT.md) | Segurança e preparação para vendas |
| [CHANGELOG.md](CHANGELOG.md) | O que foi feito em 2026-12-09 |

## Como contribuir / testar

1. Leia [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) §8–§9 antes de mexer no motor — os limites e as decisões pendentes estão lá.
2. Rode `npm run typecheck && npm run lint && npm test && npm run build` antes de abrir qualquer alteração.
3. Não commite `.env.local`, vídeos, dados de pacientes ou dados brutos de terceiros. Pesos ONNX em `model/` são publicados de propósito (ver `.gitignore`).
4. Para validar com hardware real, siga o protocolo em [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) §8 e compare com contagem manual de um fisioterapeuta.

---

## English summary

**MOVA** is a gait-analysis support tool for physiotherapists: record a patient walking with a phone camera or a foot IMU, and get steps per foot, cadence and symmetry, plus patient management and PDF reports. A video TCN reaches **F1 0.984** on lab data (GPJATK, healthy adults only) and an IMU TCN reaches **F1 0.918** on IPOL — but video drops to **F1 0.799** on pathological gait and **0.154** on wild YouTube video, and nothing has been tested on real hardware. **Support tool, not a diagnosis; no clinical validation; billing disabled (demo mode).**

---

*Feito para ajudar o fisioterapeuta — sem sobrecarregá-lo de dados, e sem prometer o que ainda não foi provado.*
