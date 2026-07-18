# 📋 PRODUCT REQUIREMENTS DOCUMENT (PRD) v1.1
## BioFitnessPro - Plataforma de Avaliação e Prescrição de Treino Personalizado

**Versão:** 1.1 (Completa com Ajustes)  
**Data:** Janeiro 2025  
**Status:** MVP em Desenvolvimento  
**Autor:** Leonardo  

**Changelog v1.0 → v1.1:**
- ✅ Renomeado: FitnessPro → BioFitnessPro
- ✅ Roles expandido: trainer, admin, **aluno** (novo)
- ✅ Dashboard aluno: visualizar treino personalizado, progresso
- ✅ Anamnese: link compartilhável + resposta do aluno (sem login)
- ✅ Biotriagem: integração API externa (http://biotriagem.com.br/CPF)
- ✅ Timeline: 5 semanas (antes 4)

---

## 📑 ÍNDICE

1. [Visão Geral](#visão-geral)
2. [Problema & Oportunidade](#problema--oportunidade)
3. [Target Audience](#target-audience)
4. [Solução Proposta](#solução-proposta)
5. [Funcionalidades MVP](#funcionalidades-mvp)
6. [User Stories](#user-stories)
7. [Fluxo de Usuário](#fluxo-de-usuário)
8. [Requisitos Técnicos](#requisitos-técnicos)
9. [Requisitos Legais & Compliance](#requisitos-legais--compliance)
10. [Métricas de Sucesso](#métricas-de-sucesso)
11. [Timeline & Roadmap](#timeline--roadmap)
12. [Pricing & Monetização](#pricing--monetização)
13. [Riscos & Mitigação](#riscos--mitigação)

---

## 🎯 VISÃO GERAL

### Declaração da Missão

Criar uma plataforma SaaS que automatize o processo de avaliação física (anamnese, biotriagem) e prescrição personalizada de treino com IA, transformando o fluxo manual e lento em um sistema rápido, exclusivo e dedicado ao aluno. Conectar trainers, alunos e dados em um único ecossistema integrado.

### Elevator Pitch

**BioFitnessPro** é uma plataforma web que conecta personal trainers, técnicos de academia e alunos em um fluxo integrado:

- **Para o Trainer:** Gera planos de treino hiperpersonalizados em minutos (vs horas) com IA (Claude), baseado em avaliação integral (anamnese, biotriagem automática, dados clínicos)
- **Para o Aluno:** Dashboard exclusivo onde responde anamnese, visualiza treino personalizado, acompanha evolução de peso/força/gordura corporal, tudo automático
- **Integração:** Biotriagem (composição corporal) vem de plataforma externa via API automática, sem necessidade de upload manual

Cada aluno tem seu próprio espaço (dashboard) com histórico completo, monitoramento contínuo (30 dias) e adaptações automáticas. Anamnese pode ser respondida pelo aluno diretamente (via link), sem depender do trainer.

### Visão de Longo Prazo (3 anos)

```
Ano 1: MVP web (avaliação + treino IA + dashboard aluno + API biotriagem)
Ano 2: App mobile + integração wearables + marketplace de treinos
Ano 3: Community, analytics avançados, expansion LATAM, integração hospitalar/clínica
```

---

## 🔍 PROBLEMA & OPORTUNIDADE

### Problema 1: Avaliação Demorada e Incompleta

**Hoje:**
- Personal trainer leva 1-2 horas avaliando aluno manualmente
- Coleta dados em papel/excel
- Difícil rastrear histórico
- Sem análise integrada (anamnese + biodata + teste)
- Aluno depende de estar presencialmente na academia

**Impacto:**
- ❌ Aluno fica esperando (perde tempo)
- ❌ Muitos dados perdidos
- ❌ Difícil comparar evolução
- ❌ Alto custo operacional
- ❌ Baixa retenção (aluno desengajado)

### Problema 2: Prescrição Genérica

**Hoje:**
- Maioria dos apps usam treino "template" (ex: hipertrofia genérica)
- Pouca personalização real
- Sem integração com histórico clínico
- Prescrição não evolui com aluno

**Impacto:**
- ❌ Alunos não veem resultados
- ❌ Lesões por prescrição inadequada
- ❌ Baixa retenção
- ❌ Aluno treina genérico, não exclusivo

### Problema 3: Monitoramento Inexistente

**Hoje:**
- Sem acompanhamento estruturado de evolução
- Falta reavaliações periódicas (30 dias)
- Treino não é atualizado (expira ao virar mês)
- Sem alertas de quando reavaliar
- Aluno não vê progresso (falta engagement)

**Impacto:**
- ❌ Aluno fica "perdido"
- ❌ Sem dados de progresso (não motiva)
- ❌ Difícil justificar renovação treino
- ❌ Churn alto (abandono)

### Problema 4: Dados em Silos

**Hoje:**
- Biotriagem em plataforma externa (InBody, DEXA)
- Anamnese em papel ou WhatsApp
- Treino em app genérico
- Nenhuma integração = dados espalhados

**Impacto:**
- ❌ Perda de tempo sincronizando dados
- ❌ Inconsistências
- ❌ Impossível análise integrada
- ❌ Profissional gasta 1h+ em administrativo

### Oportunidade de Mercado

```
Mercado Brasileiro (TAM):
├── 14 milhões de frequentadores de academia (2024)
├── ~500k personal trainers ativos
├── ~5k academias
├── ~20k alunos por academia em média
└── Disposto a pagar por "exclusividade" + dados

Penetração Atual:
├── Apps genéricos (MyFitnessPal, Treine.me): 15% adoção
├── Personalizados com IA: <2%
├── Com histórico clínico integrado: <0.5%
└── Com API biotriagem: <0.1%

Opportunity:
→ 10-50% do mercado = 70k-350k usuários potenciais
→ R$ 50-200/mês por trainer/academy = R$ 3.5M - 70M TAM
→ Alto potencial: AI + integração + engajamento aluno
```

---

## 👥 TARGET AUDIENCE

### Persona Primária: Personal Trainer Estabelecido

**Nome:** Carlos, 35 anos  
**Profissão:** Personal trainer autônomo/freelancer  
**Renda:** R$ 5-15k/mês  
**Desafio:** Gerencia 30-50 alunos, todo controle é manual/WhatsApp, leva 1h por aluno pra avaliar  

**Necessidades:**
- ✅ Organizar dados de alunos em um lugar
- ✅ Gerar treinos rápido (hoje leva 1h+)
- ✅ Rastrear evolução aluno
- ✅ Parecer profissional pra cobrar mais
- ✅ Integração automática com biotriagem (não quer ficar digitando)
- ✅ Aluno engajado (vê treino exclusivo dele)

**Comportamento:**
- Usa WhatsApp pra tudo
- Quer solução rápida (não quer aprender "tech")
- Disposto a pagar se vê ROI (mais alunos, melhor retenção)
- Compartilha alunos com outros trainers (quer parecer profissional)

**Willingness to Pay:** R$ 100-300/mês

---

### Persona Secundária: Técnico de Academia

**Nome:** Beatriz, 28 anos  
**Profissão:** Técnica de musculação em academia  
**Renda:** R$ 3-5k/mês (salário)  
**Desafio:** Academia quer que ofereça treino personalizado mas não tem ferramentas, quer aumentar receita  

**Necessidades:**
- ✅ Aumentar receita (vender treino)
- ✅ Parecer profissional
- ✅ Menos trabalho administrativo
- ✅ Dados estruturados
- ✅ Aluno engajado (direto com ela, não com app genérico)

**Comportamento:**
- Precisa de suporte pra usar ferramenta
- Quer marketing (aparecer como "especialista")
- Quer integração com sistema academia (se tiver)

**Willingness to Pay:** R$ 50-150/mês (se gera receita)

---

### Persona Terciária: Dono de Academia

**Nome:** Roberto, 50 anos  
**Profissão:** Proprietário de academia  
**Renda:** R$ 200k+/ano  
**Desafio:** Diferencial vs competitors, retenção de alunos, qualidade do serviço  

**Necessidades:**
- ✅ Oferecer serviço "premium" pra alunos (diferencial)
- ✅ Integração com sistema de gestão academia
- ✅ Branding: app com logo da academia
- ✅ Dados de aluno pra analytics/retention
- ✅ Relatórios de satisfação (NPS, retorno)

**Comportamento:**
- Investe em tecnologia se vê retorno (retenção, upsell)
- Quer suporte dedicado

**Willingness to Pay:** R$ 500-2000/mês (licença academy)

---

### Persona Quaternária: Aluno/Membro ⭐ NOVO

**Nome:** João, 35 anos  
**Profissão:** Executivo, frequenta academia 4x/semana  
**Renda:** R$ 10k+/mês (pode pagar premium)  
**Desafio:** Quer treino personalizado, mas não tem tempo de ir presencialmente responder avaliação (trabalho, compromissos)  

**Necessidades:**
- ✅ Responder anamnese em casa (não ir academia só pra avaliação)
- ✅ Visualizar treino personalizado fácil (não quer app genérico)
- ✅ Acompanhar evolução (peso, força, BF%)
- ✅ Entender "por quê" esse treino foi escolhido
- ✅ Sem necessidade de interação frequente com trainer (auto-service)
- ✅ Ver progresso rápido (antes/depois em 30 dias)

**Comportamento:**
- ✅ Aceita link de anamnese via WhatsApp
- ✅ Prefere app/web que papel
- ✅ Quer ver resultados rápido (motivação)
- ✅ Compartilha progresso (foto, peso) nas redes
- ✅ Paga mais pra treino "exclusivo" dele

**Willingness to Pay:** Grátis (geralmente integrado no plano academia) ou R$ 50-100/mês (standalone)

---

## 💡 SOLUÇÃO PROPOSTA

### Core Value Proposition

```
"Transforme avaliação de 2 horas em 10 minutos.
Gere treino hiperpersonalizado com IA.
Aluno vê seu treino, acompanha evolução.
Biotriagem vem automática (sem digitação).
Tudo em um único lugar, intuitivo e profissional."
```

### Como Funciona (High Level)

```
┌─────────────────────────────────────────────┐
│ 1. AVALIAÇÃO INTEGRAL (15 min + auto)       │
│   ├─ Anamnese (história clínica)            │
│   │  ├─ Trainer responde OU                 │
│   │  └─ Trainer envia link → Aluno responde │
│   ├─ Biotriagem (composição corporal)       │
│   │  └─ Sistema chama API automática        │
│   └─ Testes de aptidão (estrutura)          │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│ 2. ANÁLISE & IA (1 min)                     │
│   ├─ Sistema processa dados                 │
│   ├─ Claude IA analisa perfil               │
│   ├─ Prescreve treino hiperpersonalizado    │
│   └─ Gera justificativa científica           │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│ 3. PRESCRIÇÃO & ENTREGA (1 min)             │
│   ├─ Treino pronto pra usar                 │
│   ├─ Aluno recebe em seu dashboard          │
│   ├─ Trainer vê também (pode editar)        │
│   └─ Feedback: "Por que esse treino?"       │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│ 4. MONITORAMENTO CONTÍNUO (30 dias)         │
│   ├─ Alertas automático de reavaliação      │
│   ├─ Histórico de evolução (aluno vê)       │
│   ├─ Novos testes → novo treino automático  │
│   └─ Engajamento: "Veja seu progresso"      │
└─────────────────────────────────────────────┘
```

### Diferencial Competitivo

| Aspecto | BioFitnessPro | MyFitnessPal | TrainHeroic | Treine.me |
|---------|---|---|---|---|
| **Integração Anamnese** | ✅ Sim (link aluno) | ❌ Não | ❌ Não | ❌ Não |
| **Biotriagem Automática (API)** | ✅ Sim | ❌ Não | ❌ Não | ❌ Não |
| **IA Personalizada** | ✅ Claude | ❌ Não | ⚠️ Básica | ⚠️ Básica |
| **Prescrição Baseada em Dados Clínicos** | ✅ Sim | ❌ Não | ❌ Não | ❌ Não |
| **Dashboard Aluno (Progresso)** | ✅ Sim | ⚠️ Genérico | ⚠️ Genérico | ⚠️ Genérico |
| **Monitoramento 30 Dias Automático** | ✅ Sim | ❌ Não | ❌ Não | ⚠️ Manual |
| **Link Anamnese (aluno responde)** | ✅ Sim | ❌ Não | ❌ Não | ❌ Não |
| **3 Roles (Trainer/Admin/Aluno)** | ✅ Sim | ❌ Não | ❌ Não | ❌ Não |

---

## 🎯 FUNCIONALIDADES MVP

### Fase 1: MVP Essencial (Semanas 1-5)

#### 1. Autenticação & Gestão de Usuários (3 Roles)

**Roles:**
- **trainer** (personal trainer autônomo ou técnico academia)
- **admin** (dono academia ou coordenador)
- **aluno** (membro/frequentador academia)

**Features:**
- Login/Register via email
- Reset de senha
- JWT token com expiração 7 dias
- Persistência de sessão
- Profiles com roles específicos
- Role-based routing (trainer → dashboard trainer, aluno → dashboard aluno)

**Permissões RLS (Row-Level Security):**
```sql
-- Aluno: lê apenas seus dados
-- Trainer: lê dados de seus alunos
-- Admin: lê todos os dados da academy
```

**Critérios de Aceite:**
- [ ] Usuário registra email + senha
- [ ] Confirma email (link)
- [ ] Faz login (recebe JWT)
- [ ] Sessão persiste ao reload
- [ ] Role correto redirecionado (trainer → /dashboard/trainer, aluno → /dashboard/student)
- [ ] Logout funciona
- [ ] RLS policies funcionam (aluno não vê dados de outro aluno)

---

#### 2. Dashboard Trainer

**Métricas Exibidas:**
- Total de alunos (número + trend)
- Biotriagens pendentes (últimos 30d)
- Treinos vencidos (próxima renovação)
- Avaliações agendadas (próximos 7d)

**Componentes:**
- 4 cards méticos (verde + cinza)
- Activity log (últimas ações)
- Quick actions (novo aluno, nova anamnese, importar biotriagem)

**Critérios de Aceite:**
- [ ] Carrega dados reais do banco
- [ ] Números atualizam a cada 5min
- [ ] Links nos cards levam às telas corretas
- [ ] Design responsive (mobile-friendly)

---

#### 3. Dashboard Aluno ⭐ NOVO

**Cards/Seções:**

**Card 1: Treino Atual**
- Status (ativo/expirado)
- Válido até (data)
- Número de exercícios
- Frequência semana
- Botões: [VER DETALHES] [IMPRIMIR]

**Card 2: Próxima Reavaliação**
- Dias faltando
- Data prevista
- Progresso esperado
- Botão: [REAGENDAR]

**Card 3: Composição Corporal**
- Peso atual
- BF% atual
- Altura
- Evolução (últimos 30d)
- Botão: [VER HISTÓRICO]

**Section: Minha Anamnese**
- Status (respondido/pendente)
- Data respondida
- Opção: [ATUALIZAR RESPOSTA]

**Section: Exercícios de Hoje**
- Se é dia de treino: lista exercícios
- Cada exercício: série, reps, intensidade, descanso
- Opção: [VER VÍDEO]

**Acesso:**
- Somente autenticado como 'aluno'
- Rota: `/dashboard/student`
- Vê apenas seus dados

**Critérios de Aceite:**
- [ ] Carrega dados do aluno corretamente
- [ ] Mostra treino ativo ou aviso se expirado
- [ ] Composição corporal atualiza quando nova biotriagem importada
- [ ] Anamnese status correto (respondido/pendente)
- [ ] Responsive mobile

---

#### 4. Gestão de Alunos (CRUD)

**Create (Novo Aluno)**
- Form com: Nome, Email, CPF, Telefone, Data Nasc, Gênero, Academia
- Validação: CPF único, email válido, campos obrigatórios
- Success: Redireciona pra detalhe do aluno

**Read (Listar Alunos)**
- Tabela com alunos do trainer
- Colunas: Nome, Email, Telefone, Data Cadastro, Status
- Busca por nome/email
- Filtro por status (ativo/inativo)
- Paginação (10 por página)
- Row hover: ação rápida (edit/delete)

**Update (Editar Aluno)**
- Form pré-preenchido com dados atuais
- Campos editáveis: todos
- Validações mesmas do create
- Audit log: quem editou e quando

**Delete (Deletar Aluno)**
- Soft delete (não deleta fisicamente)
- Confirmação: "Tem certeza?"
- Toast de sucesso
- Aluno sai da listagem mas dados permanecem (LGPD)

**Critérios de Aceite:**
- [ ] Criar aluno com todos campos obrigatórios
- [ ] Listar alunos com paginação
- [ ] Editar qualquer campo
- [ ] Deletar e confirmar soft delete
- [ ] Validações funcionam (CPF duplicado, etc)

---

#### 5. Anamnese (História Clínica) - Com Link Compartilhável ⭐ ATUALIZADO

**Opção A: Trainer Responde (mesmo que v1.0)**

Trainer preenche formulário, salva.

**Opção B: Enviar Link pra Aluno Responder ⭐ NOVO**

Trainer envia link único via WhatsApp/Email. Aluno responde sem login.

**Campos Estruturados:**

Section 1: Lesões & Limitações
- Textarea: "Descreva lesões, dores, limitações"

Section 2: Medicações
- Textarea: "Medicações em uso"

Section 3: Comorbidades
- Checkboxes: Diabetes, Hipertensão, Asma, Obesidade, Tireoide, Depressão/Ansiedade
- Custom field: "Outras" (texto livre)

Section 4: Histórico de Treino
- Radio buttons: Sedentário / Pouco Ativo / Moderado / Ativo / Muito Ativo

Section 5: Objetivos
- Checkboxes: Perder peso, Ganhar massa, Aumentar força, Resistência, Flexibilidade, Saúde geral
- Múltiplos selecionáveis

Section 6: Notas Adicionais
- Textarea: "Anotações do avaliador"

**Fluxo: Enviar Link**

```
Trainer → Detalhe Aluno → Tab Anamnese
  → Clica "+ Solicitar Resposta do Aluno"
  → Modal com email do aluno
  → Sistema gera link único (token)
  → Envia email + option WhatsApp
  → Aluno recebe link
  → Clica link (sem login)
  → Preenche anamnese
  → Submete
  → Trainer vê status "Respondido"
```

**Link Público:**
- Rota: `/anamnese/{token}` (sem autenticação)
- Válido por 7 dias
- Mobile-friendly
- Após envio: toast "Obrigado!"

**Versionamento:**
- Cada nova anamnese = nova versão
- Histórico mostra todas as versões com datas
- Pode comparar versões (evolução clínica)

**Critérios de Aceite:**
- [ ] Criar anamnese (trainer responde)
- [ ] Enviar link anamnese pro aluno
- [ ] Aluno acessa link sem login
- [ ] Aluno responde e submete
- [ ] Trainer recebe notificação
- [ ] Versões historizado
- [ ] Deletar anamnese (soft delete)

---

#### 6. Biotriagem (Composição Corporal) - API Integração ⭐ ATUALIZADO

**Dados Coletados:**
- Data da avaliação
- Peso (kg)
- Altura (m)
- Body Fat % (percentual de gordura)
- Massa Muscular (%)
- BMR (taxa metabólica basal)
- Fonte (agora via API automática)

**Fluxo: Importar via API (NOVO)**

```
Trainer → Detalhe Aluno → Tab Biotriagem
  → Clica "🔄 Importar Biotriagem"
  → Sistema pega CPF do aluno
  → Chamada: GET http://biotriagem.com.br/{CPF}
  → API retorna dados JSON
  → Sistema salva no PostgreSQL
  → Toast sucesso: "Biotriagem importada!"
  → Tabela atualiza
```

**API Externa:**
```
Endpoint: GET http://biotriagem.com.br/{CPF}
Retorno:
{
  "cpf": "12345678900",
  "nome": "João Silva",
  "data_avaliacao": "2025-01-15",
  "peso_kg": 78.5,
  "altura_m": 1.78,
  "percentual_gordura": 22.3,
  "massa_muscular": 38.2,
  "tmb": 1850.5,
  "id_externo": "12345",
  "plataforma": "biotriagem.com.br"
}
```

**Edge Function (Supabase):**
```
supabase/functions/import-biodata-from-api
├─ Recebe: CPF
├─ Chama: http://biotriagem.com.br/CPF
├─ Parse resposta
├─ Salva no PostgreSQL
└─ Retorna: sucesso/erro
```

**Fallback (se API cair):**
- Toast: "Plataforma indisponível, tente novamente"
- Opção manual: "[Responder Manualmente]"

**View: Histórico Biotriagem**
- Tabela com todas as biotriagens
- Ordenação por data (recente primeiro)
- Colunas: Data, Peso, Altura, BF%, Massa, Status, Ação
- Status: Verde (recente), Âmbar (próximo 30d), Vermelho (expirado)

**Temporal Logic:**
- Marcação automática: "Vencida em 30 dias"
- Alert no dashboard: "X biotriagens expiradas"
- Trigger automático: Se biotriagem vencida, treino fica "needs update"

**Critérios de Aceite:**
- [ ] Clicar "Importar" chama API
- [ ] Dados chegam corretamente
- [ ] Salva no banco com data correta
- [ ] Histórico mostra cronológico
- [ ] Status temporal correto (ativa/expirada)
- [ ] Fallback se API cair
- [ ] Aluno vê biotriagem em seu dashboard

---

#### 7. Treino Personalizado (IA)

**Fluxo:**

1. **Pré-requisitos:**
   - Aluno deve ter: Anamnese completa + Biotriagem recente (< 30d)
   - Botão "Gerar Treino" aparece só se ambas preenchidas

2. **Geração (via Claude API):**
   - Sistema coleta: anamnese + biodata + histórico
   - Envia pra Claude API (Edge Function Supabase)
   - Claude retorna: exercícios + series + reps + intensidade + reasoning
   - Armazena em `training_plans` table

3. **Prescrição:**
   - Mostra: 4-8 exercícios (com detalhes)
   - Formato: "Supino Reto | 4 séries x 8-10 reps | Intensidade: 85% 1RM | Descanso: 2 min"
   - Anotações: "Manter postura neutra, evitar bouncing"

4. **Reasoning:**
   - Texto gerado por IA explicando prescrição
   - "Baseado em [objetivo], [histórico], [BF%], foi escolhido treino de [tipo]"

5. **Validade:**
   - Default: 30 dias
   - Mostra: "Válido até [data]"
   - Status: Verde (ativo), Âmbar (próximo expirar), Vermelho (expirado)

**Critérios de Aceite:**
- [ ] Gerar treino com anamnese + biodata
- [ ] Treino contém 4+ exercícios com detalhes
- [ ] Reasoning explica prescrição
- [ ] Treino armazena com expiração correta
- [ ] Alerta ao expirar (30 dias)
- [ ] Aluno vê treino em seu dashboard

---

#### 8. Monitoramento 30 Dias

**Check-in:**
- Tela separada para reavaliações
- Lista de alunos com próxima avaliação
- Botão: "Reavaliar agora"
- Novo formulário: mesma anamnese + nova biotriagem (via API)
- Sistema compara: "Evoluiu em força? Perdeu gordura?"
- Geração automática: novo treino baseado em novos dados

**Alertas:**
- Dashboard: "X alunos precisam reavaliação (30d+)"
- In-app: Badge no card aluno
- Email semanal: resumo de alunos vencidos (Fase 2)

**Histórico de Evolução (Aluno Vê):**
- Timeline visual: "15 jan (v1) → 12 fev (v2) → 12 mar (v3)"
- Cada versão mostra: anamnese + biodata + treino
- Comparação: Peso inicial vs agora, BF%, força

**Critérios de Aceite:**
- [ ] Ver lista de alunos com próxima avaliação
- [ ] Criar check-in (nova anamnese + biodata via API)
- [ ] Novo treino gerado automaticamente
- [ ] Histórico mostra evolução
- [ ] Alertas aparecem no dashboard

---

## 📖 USER STORIES

### Epica 1: Autenticação & Onboarding

**US-1.1:** Como personal trainer, quero registrar minha conta para começar a usar o app
```
Dado: Estou na página de registro
Quando: Preencho email, senha, nome, academia
E: Clico "Registrar"
Então: Sistema envia email de confirmação
E: Posso fazer login após confirmar
```

**US-1.2:** Como usuario, quero fazer login para acessar meus dados
```
Dado: Tenho conta confirmada
Quando: Vou pra login e preencho credenciais
E: Clico "Entrar"
Então: Sou redirecionado pro meu dashboard (based on role)
E: Session persiste ao recarregar página
```

**US-1.3:** Como aluno, quero visualizar meu dashboard exclusivo
```
Dado: Faço login como 'aluno'
Quando: Entro no app
Então: Vejo dashboard com meu treino
E: Vejo meu histórico de composição corporal
E: Vejo status da próxima avaliação
```

---

### Epica 2: Gestão de Alunos

**US-2.1:** Como personal, quero criar um novo aluno para começar avaliar
```
Dado: Estou no dashboard
Quando: Clico "+ Novo Aluno"
E: Preencho formulário (nome, email, CPF, etc)
Então: Aluno é criado
E: Sou levado ao detalhe do aluno
```

**US-2.2:** Como personal, quero listar meus alunos para rápido acesso
```
Dado: Estou na tela de Alunos
Quando: Carrega a página
Então: Vejo tabela com todos meus alunos
E: Posso buscar por nome/email
E: Posso clicar em aluno pra ver detalhe
```

**US-2.3:** Como personal, quero deletar um aluno inativo
```
Dado: Estou vendo um aluno
Quando: Clico botão "Deletar"
E: Confirmo exclusão
Então: Aluno sai da listagem (soft delete)
E: Histórico fica armazenado (LGPD)
```

---

### Epica 3: Avaliação (Anamnese)

**US-3.1:** Como personal, quero criar anamnese para aluno
```
Dado: Estou no detalhe de um aluno
Quando: Clico "Nova Anamnese"
E: Preencho questões (lesões, medicações, objetivos)
Então: Anamnese é salva
E: Vejo histórico de versões
```

**US-3.2:** Como personal, quero enviar link de anamnese pro aluno responder
```
Dado: Estou no detalhe do aluno
Quando: Clico "Solicitar Resposta do Aluno"
E: Confirmo email
Então: Link único é gerado
E: Link é enviado via email
E: Aluno pode responder via link (sem login)
```

**US-3.3:** Como aluno, quero responder anamnese via link
```
Dado: Recebi link de anamnese (joao.silva@email.com)
Quando: Clico no link
E: Acesso formulário (sem fazer login)
E: Preencho questões
E: Clico "Enviar"
Então: Respostas são salvas
E: Trainer recebe notificação
E: Vejo mensagem "Obrigado!"
```

**US-3.4:** Como personal, quero editar anamnese existente
```
Dado: Tenho anamnese criada
Quando: Clico "Editar"
E: Mudo os dados
Então: Nova versão é criada (não sobrescreve)
E: Histórico mostra ambas as versões
```

---

### Epica 4: Biotriagem

**US-4.1:** Como sistema, quero importar biotriagem via API automática
```
Dado: Trainer clica "Importar Biotriagem"
Quando: Sistema busca http://biotriagem.com.br/{CPF}
E: API retorna dados
Então: Dados são salvos automaticamente
E: Tabela atualiza com nova biotriagem
E: Toast de sucesso
```

**US-4.2:** Como aluno, quero visualizar meu histórico de composição corporal
```
Dado: Tenho biotriagens importadas
Quando: Acesso meu dashboard
E: Vejo seção "Composição Corporal"
Então: Vejo peso, BF%, massa muscular atual
E: Vejo evolução (últimos 30d)
E: Posso clicar "Ver Histórico" (timeline)
```

**US-4.3:** Como sistema, quero alertar quando biotriagem expira
```
Dado: Biotriagem criada há 30 dias
Quando: Hoje é o 30º dia
Então: Dashboard mostra alerta (âmbar/vermelho)
E: Treino marca como "needs update"
```

---

### Epica 5: Treino IA

**US-5.1:** Como personal, quero gerar treino personalizado com IA
```
Dado: Aluno tem anamnese + biotriagem recente
Quando: Clico "Gerar Treino"
E: Aguardo processamento
Então: Sistema retorna treino com 4-8 exercícios
E: Cada exercício tem: série x reps x intensidade x descanso
E: Vejo "reasoning" explicando prescrição
```

**US-5.2:** Como aluno, quero visualizar meu treino personalizado
```
Dado: Trainer gerou treino pra mim
Quando: Acesso meu dashboard
E: Clico "Meu Treino"
Então: Vejo treino completo (exercícios, séries, intensidade)
E: Vejo "reasoning" (por quê esse treino)
E: Posso printar/salvar
E: Se hoje é dia de treino, vejo exercícios de hoje
```

**US-5.3:** Como aluno, quero entender por que cada exercício foi prescritto
```
Dado: Estou vendo meu treino
Quando: Clico em exercício
Então: Vejo descrição detalhada
E: Vejo "Dica" de execução
E: Opção "[Ver Vídeo]" (Fase 2)
```

---

### Epica 6: Monitoramento

**US-6.1:** Como sistema, quero agendar reavaliação automática em 30 dias
```
Dado: Treino foi criado em 15 jan
Quando: Hoje é 15 fev
Então: Aluno aparece em "Reavaliações Pendentes"
E: Dashboard alerta "Sua reavaliação venceu"
E: Trainer vê alerta (precisa reavaliar)
```

**US-6.2:** Como aluno, quero comparar minha evolução
```
Dado: Aluno tem 3 versões de dados (jan, fev, mar)
Quando: Acesso meu dashboard
E: Clico "Ver Evolução"
Então: Vejo timeline: 15 jan → 12 fev → 12 mar
E: Cada data mostra: peso, BF%, força
E: Posso ver gráficos (Fase 2)
```

---

## 🔄 FLUXO DE USUÁRIO

### Happy Path: Avaliação Completa Trainer

```
INÍCIO: Personal abre app
│
├─ Dashboard Trainer
│  └─ Clica "+ Novo Aluno"
│
├─ Criar Aluno
│  ├─ Preenche: João Silva, 35 anos, CPF, etc
│  └─ Clica "Criar Aluno" → Redirecionado pra detalhe
│
├─ Detalhe do Aluno - Tab: Informações
│  └─ Vê dados básicos (nome, email, telefone)
│
├─ Detalhe do Aluno - Tab: Anamnese
│  ├─ Clica "+ Solicitar Resposta do Aluno"
│  ├─ Modal com email: joao@email.com
│  ├─ Sistema gera link único
│  ├─ Email é enviado
│  └─ Toast: "Link enviado pro João!"
│
├─ Detalhe do Aluno - Tab: Biotriagem
│  ├─ Clica "🔄 Importar Biotriagem"
│  ├─ Sistema chama API: http://biotriagem.com.br/123456789
│  ├─ API retorna dados (peso, BF%, etc)
│  ├─ Dados aparecem na tabela
│  └─ Toast: "✅ Biotriagem importada!"
│
├─ Detalhe do Aluno - Tab: Treino
│  ├─ Vê botão "Gerar Treino" (verde, ativo)
│  ├─ Clica "Gerar Treino"
│  ├─ Loading: "Analisando dados..."
│  ├─ Treino gerado em 30 segundos
│  ├─ Mostra: 4 exercícios + reasoning
│  └─ Toast: "Treino gerado!"
│
└─ FIM: Aluno recebe treino via email

TEMPO TOTAL: 20 minutos (vs 2 horas manual)
```

### Happy Path: Aluno Responde Anamnese

```
INÍCIO: Aluno recebe email do trainer
│
├─ Email contém: "Responda sua anamnese aqui"
│  └─ Link: https://biofitnesspro.app/anamnese/abc123xyz
│
├─ Clica link (sem fazer login)
│  └─ Página carrega: "Anamnese - João Silva"
│
├─ Preenche formulário:
│  ├─ Lesões: "Nenhuma"
│  ├─ Medicações: "Nenhuma"
│  ├─ Comorbidades: Nenhuma ✓
│  ├─ Histórico: "Moderado"
│  ├─ Objetivos: Ganhar massa ✓, Força ✓
│  └─ Notas: "Paciente motivado"
│
├─ Clica "Enviar Respostas"
│  ├─ Validações passam
│  └─ Dados salvos no banco
│
└─ FIM: Toast "Obrigado! Seu trainer vai revisar"

TEMPO TOTAL: 5 minutos
```

### Happy Path: Aluno Visualiza Treino

```
INÍCIO: Aluno faz login
│
├─ Redirecionado pro Dashboard Student
│  └─ Vê 4 cards (treino, reavaliação, composição, anamnese)
│
├─ Card "Meu Treino"
│  ├─ Status: ✅ Ativo
│  ├─ Válido até: 15/02/2025
│  ├─ 4 Exercícios
│  └─ Clica [VER DETALHES]
│
├─ Tela: Meu Treino Completo
│  ├─ 01 Supino Reto | 4x8-10 | 85% 1RM | 2 min
│  ├─ 02 Agachamento | 4x6-8 | 90% 1RM | 3 min
│  ├─ 03 Rosca Direta | 3x10-12 | 70% 1RM | 1.5 min
│  ├─ 04 Leg Press | 3x10-12 | 75% 1RM | 1.5 min
│  └─ Reasoning: "Baseado em seu objetivo..."
│
├─ Card "Sua Composição Corporal"
│  ├─ Peso: 78 kg
│  ├─ BF%: 22%
│  ├─ Evolução: 78 → 78 kg, 22 → 22%
│  └─ Clica [VER HISTÓRICO]
│
└─ FIM: Aluno vê seu treino exclusivo

TEMPO TOTAL: 2 minutos
```

### Fluxo Alternativo: Reavaliação em 30 Dias

```
DIA 15 FEV (30 dias depois):

├─ Dashboard Trainer
│  └─ Alerta: "João Silva precisa reavaliação (30 dias)"
│
├─ Dashboard Aluno (João)
│  ├─ Card "Próxima Reavaliação" mostra "Vencida"
│  ├─ Cor: Vermelho (#F87171)
│  └─ Botão: [REAVALIAR AGORA]
│
├─ Trainer clica no aluno
│  ├─ Tab Anamnese: Pré-preenchida com v1
│  │  ├─ Trainer pode atualizar se necessário
│  │  └─ Nova versão é criada
│  └─ Tab Biotriagem: Clica "🔄 Importar"
│     ├─ API chamada: nova biotriagem
│     ├─ Peso: 78 → 75 kg ⬇️ (perdeu peso!)
│     └─ BF%: 22 → 20% ⬇️ (perder gordura!)
│
├─ Sistema gera novo treino automaticamente
│  └─ "Novo treino gerado baseado na evolução"
│
├─ Aluno vê em seu dashboard:
│  ├─ Novo treino com versão 2
│  ├─ Composição corporal atualizada
│  └─ Evolução: "Você perdeu 3 kg e 2% gordura!" 🎉
│
└─ Ciclo continua (próx. reavaliação: 15 mar)
```

---

## 🛠️ REQUISITOS TÉCNICOS

### Stack Aprovado

```
Frontend:
  ├─ Angular 19 (Standalone Components)
  ├─ RxJS + Signals
  ├─ Angular Material
  ├─ Tailwind CSS
  └─ TypeScript Strict

Backend:
  ├─ Supabase (PostgreSQL)
  ├─ Supabase Auth (JWT, 3 roles)
  ├─ Supabase Edge Functions (Node.js)
  └─ Row-Level Security (RLS)

IA/API:
  ├─ Anthropic Claude API (claude-opus-4-6)
  ├─ Prompts estruturados (JSON schema)
  ├─ Integração http://biotriagem.com.br/CPF
  └─ Fallback: treino genérico se falhar

Deployment:
  ├─ Frontend: Vercel ou Firebase Hosting
  ├─ Backend: Supabase Cloud
  ├─ Domínio: biofitnesspro.app ou custom
  └─ CDN: CloudFlare (cache estático)
```

### Database Schema

```sql
-- Profiles (3 roles)
create table if not exists profiles (
  id uuid references auth.users on delete cascade primary key,
  email text unique,
  full_name text,
  role text default 'aluno', -- 'trainer', 'admin', 'aluno'
  academy_id uuid,
  phone text,
  avatar_url text,
  trainer_id uuid references profiles(id), -- Aluno aponta pro seu trainer
  created_at timestamp with time zone default now(),
  updated_at timestamp with time zone default now()
);

-- Students (alunos cadastrados por trainer)
create table if not exists students (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles on delete cascade,
  trainer_id uuid references profiles on delete cascade,
  name text not null,
  email text,
  cpf text unique,
  phone text,
  date_of_birth date,
  gender text,
  academy_id uuid,
  created_at timestamp with time zone default now(),
  updated_at timestamp with time zone default now()
);

-- Anamnese (com campos de link)
create table if not exists anamnese (
  id uuid primary key default gen_random_uuid(),
  student_id uuid references students on delete cascade,
  trainer_id uuid references profiles on delete cascade,
  answered_by text default 'trainer', -- 'trainer' ou 'aluno'
  lesions text,
  medications text,
  comorbidities text,
  objectives text,
  training_history text,
  notes text,
  share_token text unique,
  share_link text,
  share_expires_at timestamp with time zone,
  created_at timestamp with time zone default now(),
  updated_at timestamp with time zone default now(),
  submitted_at timestamp with time zone
);

-- Biodata (com campos de API)
create table if not exists biodata (
  id uuid primary key default gen_random_uuid(),
  student_id uuid references students on delete cascade not null,
  evaluation_date date not null,
  weight numeric(5,2),
  height numeric(4,2),
  body_fat_percentage numeric(5,2),
  muscle_mass numeric(5,2),
  bmr numeric(6,2),
  source text default 'API', -- 'API', 'Manual'
  external_system text, -- 'biotriagem.com.br'
  external_id text unique,
  sync_status text default 'success', -- 'success', 'failed'
  error_message text,
  imported_at timestamp with time zone default now(),
  created_at timestamp with time zone default now()
);

-- Training Plans
create table if not exists training_plans (
  id uuid primary key default gen_random_uuid(),
  student_id uuid references students on delete cascade not null,
  anamnese_id uuid references anamnese on delete set null,
  exercises jsonb,
  reasoning text,
  validity_days integer default 30,
  generated_at timestamp with time zone default now(),
  expires_at timestamp with time zone,
  created_at timestamp with time zone default now()
);

-- Check-ins
create table if not exists check_ins (
  id uuid primary key default gen_random_uuid(),
  student_id uuid references students on delete cascade not null,
  check_in_date date not null,
  progress_notes text,
  new_biodata_id uuid references biodata on delete set null,
  created_at timestamp with time zone default now()
);
```

### Performance Requirements

| Métrica | Target | Status |
|---------|--------|--------|
| **Page Load** | <2s (FCP) | TBD |
| **API Response** | <500ms (p95) | TBD |
| **Claude API** | <30s (treino generation) | Design |
| **Biotriagem API** | <5s | Design |
| **Database** | <100ms (query p95) | TBD |
| **Mobile** | <3s (LCP) | Design |

### Security Requirements

- [ ] HTTPS obrigatório
- [ ] JWT com expiração 7 dias (+ refresh token)
- [ ] CORS configurado corretamente
- [ ] OWASP Top 10 compliance
- [ ] Rate limiting (100 req/min por user)
- [ ] Input validation + sanitization
- [ ] SQL injection prevention (Prisma/Supabase)
- [ ] XSS prevention (Angular sanitizer)
- [ ] RLS policies enforced

### New Services/Components

```
Services:
├─ biodata-api.service.ts (chamada API biotriagem)
├─ anamnese.service.ts (atualizado com link)
├─ student.service.ts (trainer_id, aluno vê só seu treino)
└─ training.service.ts (existente)

Components:
├─ dashboard-student.component (novo)
├─ anamnese-public.component (novo, link público)
├─ biodata-import.component (atualizado, API)
└─ training-view-student.component (novo, aluno vê)

Edge Functions:
├─ generate-training-plan (existente)
└─ import-biodata-from-api (novo)

Routes:
├─ /dashboard/student (novo)
├─ /anamnese/{token} (novo, público)
├─ /dashboard/trainer (existente)
└─ /students (existente)
```

---

## ⚖️ REQUISITOS LEGAIS & COMPLIANCE

### LGPD (Lei Geral de Proteção de Dados) - BRASIL

**Status:** CRÍTICO - Não rodar sem compliance

**Requisitos:**

1. **Consentimento Explícito**
   - [ ] Checkbox: "Li e aceito política de privacidade"
   - [ ] Política de privacidade acessível
   - [ ] Consentimento documentado (timestamp + IP)

2. **Dados Sensíveis**
   - [ ] CPF: Criptografado em repouso (AES-256)
   - [ ] Dados médicos (comorbidades): Criptografados
   - [ ] Telefone: Pode ser visível (não é tão sensível)

3. **Direito ao Esquecimento**
   - [ ] Usuário pode solicitar exclusão total
   - [ ] Soft delete: não deleta, marca como "excluído"
   - [ ] GDPR: 30 dias pra processar
   - [ ] Response: email confirmando exclusão

4. **Portabilidade de Dados**
   - [ ] Usuário pode exportar seus dados
   - [ ] Formato: JSON/CSV estruturado
   - [ ] Inclui: anamnese, biodata, treino, histórico

5. **Política de Privacidade**
   - [ ] Redige política clara (não legalês)
   - [ ] Mostra: que dados coleta, como usa, quem acessa
   - [ ] Links: LGPD.org.br como referência

6. **Data Retention**
   - [ ] Anamnese: Mínimo 1 ano (após término)
   - [ ] Biodata: Mínimo 2 anos (histórico relevante)
   - [ ] Treino: Mínimo 1 ano
   - [ ] Após: Delete automático (cron job)

7. **Breach Notification**
   - [ ] Se vazar dados: notificar usuário em 72h
   - [ ] Notificar autoridades (ANPD)
   - [ ] Documentar incidente

---

### Regulação Médica/Fitness

**Aviso Legal:**
- [ ] Disclaimer: "Não é prescrição médica, consulte profissional"
- [ ] Nota: "IA auxilia, decisão final é do profissional"
- [ ] Terms: Usuario responsável por treino prescrito

**Profissionais Permitidos:**
- [ ] Personal trainer (IPTA/CONFEF)
- [ ] Fisioterapeuta (CREFITO)
- [ ] Educador físico (CONFEF)

---

## 📊 MÉTRICAS DE SUCESSO

### KPIs Principais (MVP)

**Métricas de Adoção:**

| Métrica | Target (Mês 1) | Target (Mês 3) | Target (Mês 6) |
|---------|---|---|---|
| **Signups** | 10 users | 50 users | 200 users |
| **Active Users (30d)** | 7 (70%) | 35 (70%) | 140 (70%) |
| **Alunos Cadastrados** | 50 | 300 | 1500 |
| **Treinos Gerados** | 50 | 300 | 1500 |
| **Anamneses Respondidas (link)** | 20 | 150 | 800 |
| **Biotriagens Importadas (API)** | 50 | 300 | 1500 |

**Métricas de Engajamento:**

| Métrica | Target |
|---------|--------|
| **DAU/MAU Ratio** | 40%+ |
| **Frequency (avisos/mês)** | 4+ (reavaliações) |
| **Time on App** | 10+ min/sessão |
| **Feature Adoption** | 80%+ (gerar treino) |
| **Link Anamnese Conversion** | 70%+ (aluno responde) |

**Métricas de Retenção:**

| Métrica | Target (MVP) |
|---------|---|
| **Churn (mensal)** | <5% |
| **LTV** | 6+ meses |
| **NPS** | 40+ |

**Métricas de API:**

| Métrica | Target |
|--------|--------|
| **Biotriagem API Success Rate** | 95%+ |
| **API Response Time** | <5s |
| **Fallback Activated** | <1% |

---

## 📅 TIMELINE & ROADMAP

### Fase 1: MVP (5 Semanas) ⭐ ATUALIZADO

```
Semana 1: Foundation + 3 Roles
├─ Setup projeto Angular + Supabase
├─ Auth com 3 roles (trainer, admin, aluno)
├─ Navbar dinâmica por role
├─ Roteamento (trainer → /dashboard/trainer, aluno → /dashboard/student)
├─ Models + Database schema (com link anamnese + API fields)
└─ Status: ✅ DONE (gerando agora)

Semana 2: Dashboard + CRUD Alunos
├─ Dashboard trainer (4 cards méticas)
├─ Dashboard aluno (novo - treino, progresso, anamnese)
├─ CRUD Alunos (criar, listar, editar, deletar)
├─ Tab Anamnese (com opção link)
└─ Status: 📝 TODO

Semana 3: API Biotriagem + Anamnese Link
├─ Edge Function pra API biotriagem.com.br
├─ Importar biodata via API (sem upload)
├─ Link compartilhável anamnese (token)
├─ Página pública /anamnese/{token}
├─ Notificações (trainer vê quando aluno responde)
└─ Status: 📝 TODO

Semana 4: IA Treino + Monitoramento
├─ Claude API integration (Edge Function)
├─ Treino generation
├─ Dashboard aluno mostra treino
├─ Monitoramento 30 dias (alertas, check-in)
└─ Status: 📝 TODO

Semana 5: Polish + Deploy
├─ Testes unitários (auth, services, RLS)
├─ Bug fixes + refinements
├─ LGPD compliance check
├─ Design refinement
├─ Deploy Vercel + Supabase
└─ Status: 📝 TODO

Deploy Date: **7 de fevereiro de 2025** (antes 31 janeiro)
```

### Fase 2: Expansão (Semanas 6-10, Fevereiro-Março)

```
Semana 6: Mobile App (React Native)
├─ React Native + Expo setup
├─ Auth navigation
├─ CRUD screens mobile
├─ Dashboard student mobile
└─ Same Supabase backend

Semana 7: Email + Notifications
├─ Send email pra aluno (nova anamnese, treino)
├─ Email reavaliação (alerta 30d)
├─ Push notifications (Fase 2 opcional)
├─ In-app notifications

Semana 8: Analytics + Reporting
├─ Dashboard analytics (trends trainer)
├─ PDF export (treino)
├─ Gráficos evolução aluno
└─ Relatório peso/BF% over time

Semana 9: Integração + Polish
├─ Integração InBody API (auto-import biodata)
├─ Wearables (Garmin, Apple Watch - optional)
├─ Advanced analytics (ML predictions)
└─ Community features (share treino)

Semana 10: Go-to-Market
├─ Beta launch: 10-20 trainers testando
├─ Feedback loop: weekly calls
├─ Bug fixes + feature tweaks
└─ Prepare paid version
```

---

## 💰 PRICING & MONETIZAÇÃO

### Modelo de Preço (MVP)

**Opção: Freemium Engagement-Based** (RECOMENDO)

```
Free:
├─ Criar 10 alunos
├─ 1 treino IA/mês
├─ Monitoramento básico
├─ Link anamnese (1 por aluno)
├─ Biotriagem API (5 imports/mês)
└─ (objetivo: adquirir user, provar valor)

Pro ($99/mês):
├─ Alunos ilimitados
├─ 50 treinos IA/mês
├─ Monitoramento completo
├─ Link anamnese ilimitado
├─ Biotriagem API ilimitada
├─ Suporte email
└─ (convert os que provaram ROI)

Elite ($299/mês):
├─ Alunos ilimitados
├─ Treinos ilimitados
├─ Relatórios PDF
├─ Integração InBody API
├─ Suporte prioritário
├─ Whitelabel (branding próprio)
└─ (academias grandes, profissionais solo avançados)

Enterprise (Custom):
├─ Integração custom (seu sistema academia)
├─ SLA 99.9%
├─ Onboarding dedicado
└─ (para academias grandes, redes)
```

### Revenue Projections (5 anos)

```
Ano 1 (MVP):
├─ Users: 50 → 200
├─ Conversão Free→Pro: 40%
├─ ARPU: R$ 80 (mix free + paid)
└─ MRR: R$ 200 → R$ 16k (Dez)

Ano 2:
├─ Users: 2k
├─ Conversão: 50%
├─ ARPU: R$ 150
└─ MRR: R$ 300k

Ano 3:
├─ Users: 10k
├─ Conversão: 60%
├─ ARPU: R$ 200
└─ MRR: R$ 2M (Brasil + LATAM)

Cenário Pessimista: 10% dessa projeção (10% adoption)
Cenário Otimista: 2x dessa projeção (2x adoption)
```

---

## ⚠️ RISCOS & MITIGAÇÃO

### Risco 1: Biotriagem API Unreliable

**Risco:** http://biotriagem.com.br cai, aluno não consegue importar biotriagem  
**Probabilidade:** Média (5/10)  
**Impacto:** Alto - feature importante quebrada  

**Mitigação:**
- [ ] Fallback automático: usuário vê "[Responder Manual]"
- [ ] Retry logic (3 tentativas com backoff)
- [ ] Status page: informar outage
- [ ] Suporte: "Tente novamente em 5 min"
- [ ] Monitoramento: alertas se API lenta
- [ ] Contrato SLA com biotriagem.com.br (99% uptime)

---

### Risco 2: Claude API Reliability

**Risco:** API cai, usuário não consegue gerar treino  
**Probabilidade:** Baixa (2/10)  
**Impacto:** Alto - Core feature quebrada  

**Mitigação:**
- [ ] Treino genérico fallback (template padrão)
- [ ] Retry logic (3 tentativas)
- [ ] Status page
- [ ] Suporte: "Tente novamente em 5 min"
- [ ] Monitoramento: alertas se API lenta

---

### Risco 3: Dados Sensíveis Vazam

**Risco:** CPF, comorbidades, medicações expostos  
**Probabilidade:** Baixa (1/10, com boas práticas)  
**Impacto:** CRÍTICO - LGPD violation, perda confiança  

**Mitigação:**
- [ ] Criptografia AES-256 (dados em repouso)
- [ ] TLS 1.3 (dados em trânsito)
- [ ] OWASP Top 10 compliance
- [ ] Penetration testing (antes deploy)
- [ ] Audit log de acessos
- [ ] Seguro cyber liability

---

### Risco 4: Aluno Não Engaja

**Risco:** Aluno nunca acessa seu dashboard (não vê treino)  
**Probabilidade:** Alta (6/10)  
**Impacto:** Alto - Aluno abandona, trainer cancela  

**Mitigação:**
- [ ] Email automático: "Seu treino pronto!" (logo após geração)
- [ ] WhatsApp link direto (trainer compartilha treino)
- [ ] Mobile app (facilita acesso)
- [ ] Gamificação: badges, progresso visual (Fase 2)
- [ ] Relatório: "João, veja seu progresso em 30 dias"

---

### Risco 5: Competição (Market)

**Risco:** Big tech entra no mercado (Google Fit, Apple Health)  
**Probabilidade:** Média (5/10, em 3-5 anos)  
**Impacto:** Alto - Perda market share  

**Mitigação:**
- [ ] Diferenciar: especialização (fitness profissional + clínica)
- [ ] Comunidade trainer (difícil copiar)
- [ ] Integração ecosystems (wearables, academias, biotriagem)
- [ ] Speed: ship fast antes competition
- [ ] Acquisition: estar visível pra compra (exit strategy)

---

## 📞 PRÓXIMOS PASSOS

### Fase de Decisão (Agora)

- [ ] Leonardo: Revisar PRD v1.1 com cliente
- [ ] Cliente: Aprovar escopo MVP atualizado
- [ ] Ambos: Validar 5 semanas de timeline
- [ ] Leonardo: Setup Supabase + Anthropic keys

### Fase de Desenvolvimento (Semana 1)

- [ ] Rodar Claude Code com prompt atualizado (terça-feira)
- [ ] Setup banco Supabase com 3 roles (quarta)
- [ ] Testar auth com role-based routing (quinta)
- [ ] PR primeira versão (sexta)

### Go-to-Market (Semana 5)

- [ ] Beta launch: 5-10 trainers testando
- [ ] Feedback loop: weekly calls
- [ ] Bug fixes + polishments
- [ ] Deploy Vercel + público

---

## 📎 ANEXOS

### A. Glossário de Termos

```
Anamnese: História clínica do paciente (lesões, medicações, objetivos)
Biotriagem: Avaliação de composição corporal (peso, BF%, massa muscular)
BF% (Body Fat): Percentual de gordura corporal
1RM: 1 Repetition Maximum (força máxima em 1 rep)
SaaS: Software as a Service (modelo subscriição cloud)
MVP: Minimum Viable Product (versão mínima com features essenciais)
API: Application Programming Interface (integração externa)
RLS: Row-Level Security (banco dados controla acesso por linha)
JWT: JSON Web Token (autenticação stateless)
Edge Function: Serverless compute perto do usuário (Supabase)
```

### B. Referências Competitivas

```
MyFitnessPal: App genérico de treino, 180M users, sem IA personalizada
TrainHeroic: Powerlifting specifico, IA básica
Treine.me: App BR, templates genéricos, sem história clínica
Fitbod: AI sugere exercício próximo, mas não prescreve treino

Diferencial BioFitnessPro:
├─ Integração clínica (anamnese + biodata)
├─ IA que prescreve treino completo (Claude)
├─ Link anamnese (aluno responde, trainer não perde tempo)
├─ API biotriagem (automático, sem digitação)
├─ Dashboard aluno (vê treino, acompanha evolução)
├─ 3 roles (trainer/admin/aluno)
├─ Monitoramento 30d automático
└─ Brasil-first (LGPD, português, contexto local)
```

### C. Dados de Mercado

```
Mercado de Fitness Brasil:
├─ 14M frequentadores academia (2024)
├─ 500k trainers profissionais
├─ ~5k academias
├─ CAGR: 8% ao ano (crescimento)
└─ Disposto pagar por tech: 30%+ (early adopters)

SaaS Fitness Global:
├─ TAM: $15B (2024)
├─ LATAM: $1.5B (10%)
├─ Brasil: $400M (est, 27% LATAM)
├─ Crescimento: 18% ao ano
└─ BioFitnessPro target: 0.1-1% TAM = R$ 4M - 40M
```

---

**Documento Finalizado: 31 de Janeiro de 2025**

Versão: 1.1 (Completa com Ajustes) | Status: Ready for Development | Próximo Review: Após MVP

---

*Para dúvidas ou feedback, contate: leonardo@email.com*
