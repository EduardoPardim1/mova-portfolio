# MOVA · Engenharia de software e visão computacional

**Next.js · React · TypeScript · Tailwind CSS · Supabase · MediaPipe · Python**

O MOVA nasceu para investigar se vídeos comuns de caminhada poderiam apoiar a análise da marcha. O trabalho reuniu uma aplicação web, persistência multi-organização, relatórios PDF e experimentos de detecção temporal. Este repositório é uma edição independente para portfólio: apresenta o código e as conclusões publicáveis, preservando o projeto original em ambiente privado.

> O MOVA é um projeto experimental de software e visão computacional. Os modelos de detecção de passos foram validados apenas nos conjuntos de dados descritos em [Pesquisa e resultados](#pesquisa-e-resultados); não há validação clínica. O sistema não deve ser utilizado para diagnóstico ou decisões clínicas.

[Decisão técnica](docs/TEST_REPORT_FINAL.md) · [Arquitetura e limites](docs/ARCHITECTURE.md) · [Qualidade e segurança](docs/PUBLICATION_REVIEW.md) · [Dependências e direitos](NOTICE.md)

## Engenharia implementada

| Área | O que o código oferece | Limite atual |
|---|---|---|
| Autenticação | Supabase SSR, cookies PKCE, login, recuperação e proteção de rotas | Requer ambiente próprio configurado; os testes desta edição são offline |
| Pacientes e avaliações | Cadastro, edição, arquivamento, histórico e APIs com escopo organizacional | Sem dados incluídos; persistência depende do schema |
| Persistência | RPC transacional para avaliação e métricas, idempotência e integridade referencial | SQL fornecido para revisão; nada é aplicado automaticamente |
| Vídeo | Seleção/captura, MediaPipe no navegador, TCN de detecção de contatos por pé em JavaScript e revisão de resultados | Confiável apenas nas condições validadas (ver [Pesquisa e resultados](#pesquisa-e-resultados)); pose detectada não comprova contatos corretos |
| Sensor IMU | Captura via DeviceMotion e Web Bluetooth, TCN de sensor em JavaScript, abstinência em sinal ruim | Nenhum hardware real testado; o modelo espera IMU no dorso do pé, não celular no bolso |
| Relatórios | Geração PDF, snapshot versionado, armazenamento privado e download autenticado | Fluxo completo depende de Auth, banco e Storage próprios |
| Pesquisa | Módulos temporais experimentais, anotação por revisor e comparação um a um em Python | Sem vídeos, modelos de terceiros ou referências privadas |

Cobranças estão desativadas. A disponibilidade de cada integração não é demonstrada apenas pela existência do código.

## Telas do sistema

Prints reais do app em execução local (2026-12-09), sem Supabase configurado. As rotas públicas renderizam normalmente; as telas internas não têm print real porque, sem Supabase, redirecionam para o login (307) — por isso não há imagens de dashboard, avaliação, IMU ou assinatura aqui. Nenhum print foi inventado ou editado além do corte.

### Página inicial

| Desktop (1280 px, página completa) | Celular (390 px) |
|---|---|
| ![Página inicial, desktop](docs/images/screenshot-home-desktop.png) | ![Página inicial, celular](docs/images/screenshot-home-mobile.png) |

Página inicial pública: cabeçalho, hero e passos de uso. A versão de celular usa barra superior fixa com rolagem horizontal das seções.

### Login e cadastro

| Login, desktop | Login, celular (após correção M1) |
|---|---|
| ![Tela de login, desktop](docs/images/screenshot-login-desktop.png) | ![Tela de login, celular](docs/images/screenshot-login-mobile.png) |

| Cadastro, desktop | Cadastro, celular (após correção M1) |
|---|---|
| ![Tela de cadastro, desktop](docs/images/screenshot-signup-desktop.png) | ![Tela de cadastro, celular](docs/images/screenshot-signup-mobile.png) |

Formulários de autenticação Supabase (PKCE): e-mail e senha, com links para entrar, criar acesso e recuperar senha. Os prints de celular são da versão corrigida, com 18 px de folga entre o campo de senha e o botão e altura mínima de 48 px.

### Termos de Uso e Privacidade

![Termos de Uso e Privacidade, desktop](docs/images/screenshot-termos-desktop.png)

Página pública `/termos` (HTTP 200 sem Supabase): texto do rascunho `mova-lgpd-1`, com aviso de que é provisório e deve ser revisado por advogado antes de qualquer uso com dados reais de pacientes.

## Arquitetura

```mermaid
flowchart LR
  V[Vídeo local] --> P[MediaPipe no navegador]
  P --> T[TCN de vídeo em JS]
  I[IMU no pé] --> S[TCN de sensor em JS]
  T --> E[Análise experimental e revisão]
  S --> E
  E --> A[APIs Next.js]
  A --> S2[Auth e organização]
  A --> D[PostgreSQL: avaliações e métricas]
  D --> R[Snapshot e PDF]
  R --> B[Storage privado]
  B --> U[Download autenticado]
```

![Diagrama de arquitetura: captura, percepção, TCN, revisão, APIs, persistência e relatório](docs/images/architecture.png)

A aplicação distingue baixa qualidade de pose, ausência de medidas suficientes e resultados estimados. Velocidade exige distância medida correspondente ao intervalo. O detector de vídeo é o TCN treinado no GPJATK (`public/video/tcn-weights-gpjatak.json`, fold 0, 71.666 parâmetros), com a heurística v1.2 como fallback quando o TCN se abstém. O detector de sensor é o TCN treinado no IPOL (`public/imu/tcn-weights-fold0.json`), portado para JavaScript com paridade verificada contra o PyTorch.

## Estrutura

```text
src/app/              páginas e APIs
src/components/       interface, análise de vídeo/sensor e relatórios
src/lib/              domínio, Supabase e módulos experimentais
src/lib/experimental/ TCN de vídeo (gait-video-tcn.ts) e heurísticas v1.1/v1.2
src/lib/imu/          coleta IMU e TCN de sensor em JS
public/video/         pesos do TCN de vídeo (GPJATK, fold 0)
public/imu/           pesos do TCN de sensor (IPOL, fold 0) + demonstração
model/                treino do sensor (PyTorch/ONNX, 5 folds) e resultados
supabase/migrations/  esquema incremental 001–009, sem dados
research/             comparação temporal Python e testes sintéticos
tests/                testes offline de software (sem contas reais)
docs/                 documentação pública revisada
```

## Executar localmente

Pré-requisitos usados na verificação: Node.js 20+ e npm; Python 3 para os testes de comparação. Consulte as versões registradas no relatório de qualidade.

```bash
npm ci --ignore-scripts
npm run dev
```

A página inicial pode ser explorada em `http://localhost:3000` sem Supabase. As rotas privadas exigem autenticação; esta edição não simula acesso nem fornece contas prontas.

Para usar integrações em um ambiente descartável próprio:

```bash
cp .env.example .env.local
```

Configure `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (somente chave pública) e `NEXT_PUBLIC_APP_URL`. Não reutilize projetos de terceiros, dados reais ou credenciais privilegiadas. Revise as migrations em ordem num ambiente isolado compatível com Auth e Storage do Supabase. `npm run dev` e `npm run build` não aplicam SQL.

O analisador baixa WASM e modelo MediaPipe de fontes públicas quando utilizado. Os quadros são processados no navegador; persistência e upload são funcionalidades separadas. Esta publicação não inclui vídeos nem autoriza uso de imagens de terceiros.

## Testes

```bash
npm run typecheck
npm run lint
npm test
npm run test:python
npm run build
```

Resultado verificado em 2026-12-09: **362 testes TypeScript, 38 arquivos, 0 falhas**; 14 testes Python, 0 falhas; typecheck, lint e build passando. Os testes Python exercitam funções existentes de associação temporal e adaptação com fixtures matemáticas. Não treinam modelos nem executam experimentos. Os testes TypeScript cobrem autenticação simulada, autorização, persistência, PDF, vídeo, sensor e regras temporais — incluindo paridade JS/PyTorch do TCN de vídeo. Não comprovam funcionamento remoto ou precisão clínica.

## Pesquisa e resultados

Meta técnica do projeto: **F1 ≥ 0,90** na identificação de contatos dos pés, com tolerância de **±100 ms**. F1 combina precisão e recall; 1,00 seria perfeito.

### Vídeo — TCN treinado do zero no GPJATK real

Validação leave-subjects-out, 152 sequências, 1.035 eventos de contato derivados de MoCap (Vicon, 100 Hz) pelo algoritmo de Zeni et al., 32 sujeitos saudáveis em laboratório.

| Método | F1 ±100 ms | Precisão | Recall | Erro de cadência |
|---|---:|---:|---:|---:|
| **TCN vídeo (do zero, GPJATK)** | **0,984** | 0,985 | 0,984 | 2,5% |
| TCN vídeo (fine-tuned) | 0,973 | 0,973 | 0,974 | 2,8% |
| Heurística v1.2 | 0,811 | 0,814 | 0,809 | 5,2% |
| Heurística v1.1 | 0,763 | 0,815 | 0,717 | 4,1% |

Pé direito F1 0,986; vista oblíqua F1 0,962. O modelo integrado ao app é o TCN do zero, fold 0 (F1 0,988 no fold), limiar 0,45. Auditoria independente da validação não encontrou vazamento entre folds; controle negativo (GT +333 ms) colapsou para F1 0,000.

![F1 do TCN de vídeo em laboratório (GPJATK)](docs/images/results-f1-video-lab.png)

### Vídeo — fora do laboratório (validação v4, 2026-12-09)

| Caso | Método | F1 ±100 ms | Erro de cadência |
|---|---:|---:|---:|
| Marcha patológica real (LIVE-GaitNeuroKids, 59 crianças, 38 janelas, 191 eventos) | TCN GPJATK fine-tuned | **0,799** geral; paralisia cerebral 0,916; marcha na ponta dos pés 0,568; desenvolvimento típico 0,821 | 14,5% |
| Vídeo selvagem (33 vídeos do YouTube) | TCN GPJATK (modelo do app) | **0,154** (precisão 0,49 / recall 0,09; a ±300 ms 0,262) | 43,6% (0/8 dentro de ±10%) |

O colapso no vídeo selvagem é recall, não precisão: 81 passos preditos contra ~249 estimados pela referência FFT. O TCN chega a disparar eventos com a pessoa sentada, sem se abster; a heurística v1.1 abstém-se corretamente nesses casos e erra menos em cadência (25,0%). Em marcha patológica o gargalo também é recall/abstenção em marcha atípica (precisão 0,92–0,95), não temporização. Não existe dataset aberto de AVC, Parkinson ou ortopédico adulto com vídeo + contato por pé (23 fontes novas + 31 anteriores verificadas). Fine-tuning sintético patológico foi descartado: regrediu o GPJATK real de 0,988 para 0,769.

![F1 do vídeo fora do laboratório (patológico e YouTube)](docs/images/results-f1-video-real.png)

### Sensor IMU — TCN treinado no IPOL

IPOL Human Locomotion (Truong et al., 2019), CC-BY-NC-SA: 230 sujeitos, 1.020 trials, 8,5 h a 100 Hz, 40.465 passos anotados por especialista; dois IMUs no dorso de cada pé. Validação leave-subjects-out, 5 folds.

| Grupo | F1 ±100 ms |
|---|---:|
| **Geral** | **0,918** |
| Saudável | 0,977 |
| Ortopédico | 0,945 |
| **Neurológico** | **0,894** (meta 0,90; faltam 0,006) |

Contato do pé (TS) isolado: F1 0,932 geral; 0,912 no grupo neurológico. Erro médio de cadência 1,52%; 1.003/1.020 trials dentro de ±10%; abstinência 0/1.020. Baseline heurística por giroscópio: F1 0,639. Ressalva de definição: o IPOL anota o período de atividade do pé do heel-off (HO) ao toe-strike (TS); o TS ocorre ~50–120 ms depois do heel-strike. Contagem e cadência são equivalentes; o instante não é o heel-strike.

![F1 do sensor IMU por grupo (IPOL)](docs/images/results-f1-sensor.png)

![Erro de cadência por método](docs/images/results-cadence-error.png)

### Histórico

Quatro métodos processaram 44 gravações laterais de 44 participantes do GaHu-Video V2:

| Método | Vídeos processados | Contatos candidatos |
|---|---:|---:|
| MOVA | 44/44 | 963 |
| MyoGait Heavy | 44/44 | 1.643 |
| MyoGait Lite | 44/44 | 2.131 |
| VideoGait | 44/44 | 587 |

São **176 processamentos, não 176 participantes e não contatos validados**. Não havia referência independente suficiente de contatos por pé nessa amostra. O MOVA se absteve de fornecer cadência nos 44 vídeos.

Um ensaio IntellEvent em dois vídeos de desenvolvimento, com dez contatos anotados, encontrou quatro correspondências, oito eventos extras e seis contatos perdidos a ±100 ms. Precisão exploratória de 33,3%, recall de 40% e F1 de 36,4%. Isso não constitui teste independente nem validação clínica.

## Estado e segurança

O motor de vídeo está integrado ao app (TCN GPJATK) e o motor de sensor está portado para JavaScript (TCN IPOL); nenhum dos dois foi testado com hardware real — nenhum celular foi fixado no pé de ninguém, nenhum sensor Bluetooth real foi pareado. A edição serve para estudo de engenharia, não para atendimento de pacientes. Dependências com alertas conhecidos permanecem documentadas: **não exponha a aplicação à internet**. Não há deploy associado a esta publicação.

Segurança implementada: autenticação Supabase (PKCE), Row Level Security (migrations 001–009), autorização por organização em todas as APIs, armazenamento privado, exclusão definitiva de paciente (LGPD art. 18), `audit_logs`, headers de segurança, rate limiting nas APIs sensíveis, teto de upload (100 MB) e validação estrita de entrada (Zod).

O histórico privado, runbooks de recuperação, backups, mídia acadêmica e evidências brutas não foram importados. O código de aplicação e as migrations foram preservados sem alteração funcional. A seleção pública de testes tem escopo menor que a suíte interna; veja o relatório de revisão.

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
| [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) | Relatório final completo: números, segurança, testes |
| [docs/TEST_REPORT_VIDEO_V4.md](docs/TEST_REPORT_VIDEO_V4.md) | Validação em marcha patológica e vídeo selvagem |
| [docs/TEST_REPORT_REAL_VIDEOS.md](docs/TEST_REPORT_REAL_VIDEOS.md) | Teste com 33 vídeos reais do YouTube |
| [docs/VIDEO_TCN_INTEGRATION.md](docs/VIDEO_TCN_INTEGRATION.md) | Como o TCN de vídeo foi portado para JavaScript |
| [docs/MODEL_NEURO_REPORT.md](docs/MODEL_NEURO_REPORT.md) | Melhoria do grupo neurológico do sensor (0,884 → 0,894) |
| [docs/DESIGN_REVIEW.md](docs/DESIGN_REVIEW.md) | Auditoria de design/UX (nota 8,0/10) |
| [docs/SECURITY_SALES_REPORT.md](docs/SECURITY_SALES_REPORT.md) | Segurança e checklist de configuração |
| [docs/GAIT_FINAL_DECISION.md](docs/GAIT_FINAL_DECISION.md) | Decisão técnica histórica (motor suspenso na edição anterior) |
| [CHANGELOG.md](CHANGELOG.md) | O que foi feito em 2026-12-09 |

## Como contribuir

1. Leia [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) §8–§9 antes de mexer no motor — os limites e as decisões pendentes estão lá.
2. Rode `npm run typecheck && npm run lint && npm test && npm run build` antes de abrir qualquer alteração.
3. Não commite `.env.local`, vídeos, dados de pacientes ou dados brutos de terceiros. Pesos ONNX em `model/` são publicados de propósito (ver `.gitignore`).
4. Para validar com hardware real, siga o protocolo em [docs/TEST_REPORT_FINAL.md](docs/TEST_REPORT_FINAL.md) §8 e compare com contagem manual de um fisioterapeuta.
