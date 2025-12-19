# Sistema Kanban - Referência Técnica Completa

## AVISO IMPORTANTE
Este documento contém TODAS as informações técnicas do sistema Kanban para garantir que nenhum conhecimento seja perdido durante exportações do GitHub. Mantenha este arquivo sempre atualizado.

---

## 1. VISÃO GERAL DO SISTEMA

O sistema Kanban é um pipeline visual de leads que agrega dados de **4 tabelas do Supabase** em uma jornada unificada:

1. **dados_cliente** - Dados de contato inicial
2. **form_submissions** - Dados de formulários preenchidos
3. **cpf_compliance_resultados** - Resultados de consulta CPF (BigDataCorp)
4. **reunioes** - Dados de reuniões

### Objetivo
Mostrar a progressão acumulada de cada lead através do funil de vendas, desde o primeiro contato até a conclusão com o consultor.

---

## 2. ESTÁGIOS DO PIPELINE (COLUNAS DO KANBAN)

### 2.1 Definição dos Estágios

```typescript
const PIPELINE_STAGES = [
  'contato-inicial',           // Lead sem formulário enviado
  'formulario-nao-preenchido', // Formulário enviado mas não preenchido
  'formulario-aprovado',       // Formulário preenchido e APROVADO
  'formulario-reprovado',      // Formulário preenchido e REPROVADO
  'cpf-aprovado',              // CPF consultado e APROVADO
  'cpf-reprovado',             // CPF consultado e REPROVADO
  'reuniao-pendente',          // Reunião solicitada mas não agendada
  'reuniao-agendada',          // Reunião com data/hora definida
  'reuniao-nao-compareceu',    // Cliente faltou à reunião
  'reuniao-completo',          // Reunião realizada
  'consultor'                  // Atribuído a consultor
] as const;
```

### 2.2 Labels Visuais

```typescript
const STAGE_LABELS: Record<string, string> = {
  'contato-inicial': 'Contato Inicial',
  'formulario-nao-preenchido': 'Formulário Não Preenchido',
  'formulario-aprovado': 'Aprovado',
  'formulario-reprovado': 'Reprovado',
  'cpf-aprovado': 'CPF Aprovado',
  'cpf-reprovado': 'CPF Reprovado',
  'reuniao-pendente': 'Reunião Pendente',
  'reuniao-agendada': 'Reunião Agendada',
  'reuniao-nao-compareceu': 'Reunião Não Compareceu',
  'reuniao-completo': 'Reunião Realizada',
  'consultor': 'Consultor',
};
```

### 2.3 Cores das Colunas

```typescript
const STAGE_COLORS: Record<string, string> = {
  'contato-inicial': 'bg-gray-200',
  'formulario-nao-preenchido': 'bg-yellow-200',
  'formulario-aprovado': 'bg-green-300',
  'formulario-reprovado': 'bg-red-200',
  'cpf-aprovado': 'bg-teal-200',
  'cpf-reprovado': 'bg-rose-200',
  'reuniao-pendente': 'bg-orange-200',
  'reuniao-agendada': 'bg-amber-200',
  'reuniao-nao-compareceu': 'bg-red-300',
  'reuniao-completo': 'bg-lime-200',
  'consultor': 'bg-purple-200',
};
```

---

## 3. ARQUITETURA DO SISTEMA

### 3.1 Arquivos Principais

| Arquivo | Localização | Responsabilidade |
|---------|-------------|------------------|
| KanbanPage.tsx | `src/features/kanban/pages/` | Página principal do Kanban |
| LeadCard.tsx | `src/features/kanban/components/` | Card individual do lead (1249 linhas) |
| KanbanColumn.tsx | `src/features/kanban/components/` | Coluna do Kanban |
| leadJourneyAggregator.ts | `server/lib/` | Agregação de dados das 4 tabelas (1810 linhas) |
| leadsPipelineRoutes.ts | `server/routes/` | API routes do pipeline (1119 linhas) |
| leadSync.ts | `server/formularios/services/` | Sincronização de leads |
| cpfCompliancePoller.ts | `server/lib/` | Polling de resultados CPF |

### 3.2 Fluxo de Dados

```
[Supabase Tables]
     │
     ├── dados_cliente
     ├── form_submissions
     ├── cpf_compliance_resultados
     ├── reunioes
     ├── formulario_envios
     └── dashboard_completo_v5_base
            │
            ▼
[leadJourneyAggregator.ts]
     │ (aggregateLeadJourneys)
     ▼
[LeadJourney Object]
     │
     ▼
[leadsPipelineRoutes.ts]
     │ (transformJourneyToLead)
     ▼
[API Response: /api/leads-pipeline/:tenantId]
     │
     ▼
[KanbanPage.tsx]
     │ (useQuery + transformApiLead)
     ▼
[Lead Cards Display]
```

---

## 4. SCHEMA DO BANCO DE DADOS

### 4.1 Tabela `leads` (PostgreSQL Local)

```typescript
// Localização: shared/db-schema.ts (linha 787-872)

export const leads = pgTable("leads", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  tenantId: text("tenant_id").notNull(),
  
  // Identificação
  telefone: text("telefone").notNull(),
  telefoneNormalizado: text("telefone_normalizado").notNull().unique(),
  nome: text("nome"),
  email: text("email"),
  
  // Origem do lead
  origem: text("origem").default("whatsapp"),
  
  // WhatsApp Data
  whatsappId: text("whatsapp_id"),
  whatsappInstance: text("whatsapp_instance"),
  whatsappLabelId: uuid("whatsapp_label_id").references(() => whatsappLabels.id),
  primeiraMensagemEm: timestamp("primeira_mensagem_em", { withTimezone: true }),
  ultimaMensagemEm: timestamp("ultima_mensagem_em", { withTimezone: true }),
  totalMensagens: integer("total_mensagens").default(0),
  
  // STATUS DO FORMULÁRIO (TRACKING REAL)
  formularioUrl: text("formulario_url"),
  formularioEnviado: boolean("formulario_enviado").default(false),
  formularioEnviadoEm: timestamp("formulario_enviado_em", { withTimezone: true }),
  formularioAberto: boolean("formulario_aberto").default(false),
  formularioAbertoEm: timestamp("formulario_aberto_em", { withTimezone: true }),
  formularioVisualizacoes: integer("formulario_visualizacoes").default(0),
  formularioIniciado: boolean("formulario_iniciado").default(false),
  formularioIniciadoEm: timestamp("formulario_iniciado_em", { withTimezone: true }),
  formularioConcluido: boolean("formulario_concluido").default(false),
  formularioConcluidoEm: timestamp("formulario_concluido_em", { withTimezone: true }),
  
  // Status consolidado do formulário
  formStatus: text("form_status").default("not_sent"),
  
  // Qualificação
  pontuacao: integer("pontuacao"),
  statusQualificacao: text("status_qualificacao").default("pending"),
  qualificationStatus: text("qualification_status").default("pending"),
  motivoReprovacao: text("motivo_reprovacao"),
  
  // Referências
  formularioId: uuid("formulario_id").references(() => forms.id),
  submissionId: uuid("submission_id").references(() => formSubmissions.id),
  
  // CPF
  cpf: text("cpf"),
  cpfNormalizado: text("cpf_normalizado"),
  cpfCheckId: uuid("cpf_check_id"),
  cpfStatus: text("cpf_status"), // pending, approved, rejected
  cpfCheckedAt: timestamp("cpf_checked_at", { withTimezone: true }),
  
  // Reunião
  meetingId: uuid("meeting_id"),
  meetingStatus: text("meeting_status"), // pending, scheduled, completed, cancelled
  meetingScheduledAt: timestamp("meeting_scheduled_at", { withTimezone: true }),
  
  // PIPELINE STATUS UNIFICADO (PARA KANBAN)
  pipelineStatus: text("pipeline_status").default("contato-inicial"),
  
  // Metadados
  ipAddress: text("ip_address"),
  userAgent: text("user_agent"),
  tags: jsonb("tags").default(sql`'[]'::jsonb`),
  observacoes: text("observacoes"),
  
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow(),
});
```

### 4.2 Tabela `dados_cliente` (Reuniões)

```typescript
// Localização: shared/db-schema.ts (linha 955-995)

export const dadosCliente = pgTable("dados_cliente", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  tenantId: text("tenant_id").notNull(),
  leadId: uuid("lead_id").references(() => leads.id),
  
  // Dados do cliente
  nome: text("nome").notNull(),
  telefone: text("telefone"),
  telefoneNormalizado: text("telefone_normalizado"),
  email: text("email"),
  cpf: text("cpf"),
  
  // Status da reunião
  reuniaoStatus: text("reuniao_status").default("pendente"), // pendente, agendada, realizada, cancelada
  reuniaoData: timestamp("reuniao_data", { withTimezone: true }),
  reuniaoHora: text("reuniao_hora"),
  reuniaoLocal: text("reuniao_local"),
  reuniaoTipo: text("reuniao_tipo"), // presencial, online
  reuniaoLink: text("reuniao_link"),
  
  // Consultor
  consultorNome: text("consultor_nome"),
  consultorEmail: text("consultor_email"),
  observacoes: text("observacoes"),
  
  // Resultado
  resultadoReuniao: text("resultado_reuniao"), // aprovado, em_analise, recusado
  motivoRecusa: text("motivo_recusa"),
  
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow(),
});
```

### 4.3 Tabela `whatsapp_labels` (Etiquetas)

```typescript
// Localização: shared/db-schema.ts (linha 875-895)

export const whatsappLabels = pgTable("whatsapp_labels", {
  id: uuid("id").primaryKey().default(sql`gen_random_uuid()`),
  nome: text("nome").notNull(),
  cor: text("cor").notNull(),
  formStatus: text("form_status").notNull(),
  qualificationStatus: text("qualification_status"),
  ordem: integer("ordem").notNull().default(0),
  ativo: boolean("ativo").default(true),
  createdAt: timestamp("created_at", { withTimezone: true }).defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).defaultNow(),
});
```

---

## 5. INTERFACES TYPESCRIPT

### 5.1 Lead (Frontend)

```typescript
// Localização: src/features/kanban/components/LeadCard.tsx (linha 31-178)

export interface Lead {
  id: string;
  name: string;
  phone: string;
  email: string;
  pipelineStatus: string;
  createdAt?: string;
  updatedAt?: string;
  
  // Formulário
  formStatus?: string;
  formularioEnviadoEm?: string;
  formularioAbertoEm?: string;
  formularioConcluidoEm?: string;
  formularioUrl?: string;
  hasFormularioEnvio?: boolean;
  formularioEnvio?: FormularioEnvio;
  
  // CPF
  cpfStatus?: string;
  cpfCheckedAt?: string;
  cpfRisco?: number;
  cpfProcessos?: number;
  cpfData?: {
    cpf?: string;
    risco?: number;
    processos?: number;
    decisoes?: any[];
    checkedAt?: string;
    dataConsulta?: string;
    status?: string;
    dados?: any;
    checkId?: string;
    aprovado?: boolean;
    // Full BigDataCorp API response
    queryId?: string;
    tempoResposta?: number;
    matchKeys?: string;
    statusCode?: number;
    statusMessage?: string;
    comoAutor?: number;
    comoReu?: number;
    primeiroProcesso?: string;
    ultimoProcesso?: string;
    ultimos30Dias?: number;
    ultimos90Dias?: number;
    ultimos180Dias?: number;
    ultimos365Dias?: number;
    payload?: any;
  };
  
  // Reunião
  meetingStatus?: string;
  meetingScheduledAt?: string;
  reuniaoData?: string;
  reuniaoHora?: string;
  reuniaoTipo?: string;
  reuniaoLink?: string;
  reuniaoTitulo?: string;
  consultorNome?: string;
  meeting?: MeetingData;
  
  // Qualificação
  qualificationStatus?: string;
  pontuacao?: number;
  
  // Flags de Dados Disponíveis
  hasContact?: boolean;
  hasForm?: boolean;
  hasCpf?: boolean;
  hasMeeting?: boolean;
  
  // Timeline
  timeline?: TimelineEvent[];
  
  // Dashboard Fields
  statusAtendimento?: string;
  setorAtual?: string;
  ativo?: boolean;
  tipoReuniaoAtual?: string;
  primeiroContato?: string;
  ultimoContato?: string;
  ultimaAtividade?: string;
  totalRegistros?: number;
  registrosDadosCliente?: number;
  totalMensagensChat?: number;
  totalTranscricoes?: number;
  fontesDados?: string;
  temDadosCliente?: boolean;
  temHistoricoChat?: boolean;
  temTranscricoes?: boolean;
  mensagensCliente?: number;
  mensagensAgente?: number;
  primeiraMensagem?: string;
  ultimaMensagem?: string;
  ultimoResumoEstruturado?: string;
  todas_mensagens_chat?: string;
  cpf?: string;
  resultadoReuniao?: string;
  form?: FormData;
}
```

### 5.2 LeadJourney (Backend)

```typescript
// Localização: server/lib/leadJourneyAggregator.ts (linha 140-181)

export interface LeadJourney {
  id: string;
  tenantId: string;
  telefone: string;
  telefoneNormalizado: string;
  nome: string;
  email?: string;
  cpf?: string;
  pipelineStatus: string;
  pipelineStageLabel: string;
  contact?: ContactData;
  form?: FormData;
  cpfData?: CpfData;
  meeting?: MeetingData;
  dashboard?: DashboardData;
  formularioEnvio?: FormularioEnvioData;
  timeline: TimelineEvent[];
  createdAt: string;
  updatedAt: string;
  
  // Dashboard fields at top level
  totalMensagensChat?: number;
  mensagensCliente?: string;
  mensagensAgente?: string;
  totalTranscricoes?: number;
  primeiroContato?: string;
  ultimoContato?: string;
  primeiraMensagem?: string;
  ultimaMensagem?: string;
  temDadosCliente?: boolean;
  temHistoricoChat?: boolean;
  temTranscricoes?: boolean;
  statusAtendimento?: string;
  setorAtual?: string;
  ativo?: boolean;
  tipoReuniaoAtual?: string;
  ultimaAtividade?: string;
  totalRegistros?: number;
  registrosDadosCliente?: number;
  fontesDados?: string;
  ultimoResumoEstruturado?: string;
  todasMensagensChat?: string;
}
```

---

## 6. LÓGICA DE DETERMINAÇÃO DO PIPELINE STATUS

### 6.1 Função Principal

```typescript
// Localização: server/lib/leadJourneyAggregator.ts (linha 223-269)

function determinePipelineStatus(journey: Partial<LeadJourney> & { formularioEnvio?: any }): string {
  const { meeting, cpfData, form, formularioEnvio } = journey;
  
  // PRIORIDADE 1: Resultado final (consultor)
  if (meeting?.resultadoReuniao) {
    return 'consultor';
  }
  
  // PRIORIDADE 2: Status da reunião
  if (meeting?.status === 'realizada') {
    return 'reuniao-completo';
  }
  
  if (meeting?.status === 'nao_compareceu' || meeting?.status === 'naocompareceu') {
    return 'reuniao-nao-compareceu';
  }
  
  if (meeting?.status === 'agendada' || meeting?.status === 'agendado') {
    return 'reuniao-agendada';
  }
  
  if (meeting?.status === 'pendente' && meeting?.data) {
    return 'reuniao-pendente';
  }
  
  // PRIORIDADE 3: Status do CPF
  if (cpfData) {
    if (cpfData.status === 'rejected' || cpfData.aprovado === false) {
      return 'cpf-reprovado';
    }
    if (cpfData.status === 'approved' || cpfData.aprovado === true) {
      return 'cpf-aprovado';
    }
  }
  
  // PRIORIDADE 4: Status do formulário
  if (form) {
    if (form.passed === false) {
      return 'formulario-reprovado';
    }
    if (form.passed === true) {
      return 'formulario-aprovado';
    }
  }
  
  // PRIORIDADE 5: Formulário enviado mas não preenchido
  if (formularioEnvio && !form) {
    return 'formulario-nao-preenchido';
  }
  
  // DEFAULT: Contato inicial
  return 'contato-inicial';
}
```

### 6.2 Mapeamento formStatus → pipelineStatus (leadSync.ts)

```typescript
// Localização: server/formularios/services/leadSync.ts (linha 38-62)

function getPipelineStatus(formStatus: string, qualificationStatus: string): string {
  // Qualificação tem prioridade sobre status do formulário
  if (qualificationStatus === 'approved') {
    return 'formulario-aprovado';
  }
  if (qualificationStatus === 'rejected') {
    return 'formulario-reprovado';
  }
  
  // Mapeamento baseado no status do formulário
  switch (formStatus) {
    case 'not_sent':
      return 'contato-inicial';
    case 'sent':
      return 'formulario-enviado';
    case 'opened':
      return 'formulario-aberto';
    case 'started':
      return 'formulario-incompleto';
    case 'completed':
      return 'formulario-completo';
    default:
      return 'contato-inicial';
  }
}
```

---

## 7. API ENDPOINTS

### 7.1 GET /api/leads-pipeline/:tenantId

**Descrição:** Retorna todos os leads do pipeline para um tenant específico.

**Fluxo:**
1. Valida tenantId (formato alfanumérico)
2. Chama `aggregateLeadJourneys(tenantId)` para buscar dados das 4 tabelas
3. Transforma cada journey para formato de lead via `transformJourneyToLead()`
4. Calcula contagem por estágio
5. Retorna response com leads e contagens

**Response:**
```json
{
  "success": true,
  "data": {
    "stages": ["contato-inicial", "formulario-nao-preenchido", ...],
    "leads": [...],
    "counts": {
      "contato-inicial": 5,
      "formulario-aprovado": 3,
      ...
    },
    "source": "supabase-aggregated"
  }
}
```

### 7.2 GET /api/leads-pipeline/:tenantId/stage/:stage

**Descrição:** Retorna leads filtrados por estágio específico.

### 7.3 PATCH /api/leads-pipeline/:leadId

**Descrição:** Atualiza dados de um lead específico.

**Schema de validação:**
```typescript
const updateLeadSchema = z.object({
  pipelineStatus: z.enum(PIPELINE_STAGES).optional(),
  meetingStatus: z.enum(['pending', 'scheduled', 'completed', 'cancelled']).optional(),
  cpfStatus: z.enum(['pending', 'approved', 'rejected']).optional(),
  qualificationStatus: z.enum(['pending', 'approved', 'rejected']).optional(),
  observacoes: z.string().optional(),
  consultorNome: z.string().optional(),
  consultorEmail: z.string().optional(),
  reuniaoData: z.string().optional(),
  reuniaoHora: z.string().optional(),
  reuniaoLocal: z.string().optional(),
  reuniaoTipo: z.enum(['presencial', 'online']).optional(),
  reuniaoLink: z.string().optional(),
  resultadoReuniao: z.enum(['aprovado', 'em_analise', 'recusado']).optional(),
  motivoRecusa: z.string().optional(),
});
```

---

## 8. AGREGADOR DE JORNADAS

### 8.1 Função Principal: aggregateLeadJourneys()

```typescript
// Localização: server/lib/leadJourneyAggregator.ts

export async function aggregateLeadJourneys(tenantId: string): Promise<LeadJourney[]> {
  // 1. Fetch data from all sources in parallel
  const [
    clienteMap,        // dados_cliente (phone → record)
    submissionsMap,    // form_submissions (tel:/cpf:/name: → record)
    cpfMap,            // cpf_compliance_resultados (cpf:/tel: → record)
    reunioesMap,       // reunioes (phone → record)
    dashboardMap,      // dashboard_completo_v5_base (phone → record)
    formEnviosMap      // formulario_envios (phone → record)
  ] = await Promise.all([
    fetchDadosCliente(tenantId),
    fetchFormSubmissions(tenantId),
    fetchCpfComplianceResults(tenantId),
    fetchReunioes(tenantId),
    fetchDashboardData(tenantId),
    fetchFormularioEnvios(tenantId)
  ]);

  // 2. Collect all unique phone numbers
  const allPhones = new Set<string>();
  // ... add phones from all maps

  // 3. For each phone, build the complete journey
  for (const phone of allPhones) {
    const journey = buildJourneyForPhone(phone, tenantId, ...maps);
    journeys.push(journey);
  }

  // 4. Sort by most recent activity
  return journeys.sort((a, b) => 
    new Date(b.updatedAt).getTime() - new Date(a.updatedAt).getTime()
  );
}
```

### 8.2 Indexação Multi-Chave para form_submissions

```typescript
// Localização: server/lib/leadJourneyAggregator.ts (linha 488-573)

// O submissionsMap usa 3 tipos de chaves para matching robusto:
// - tel:+5531999999999 (telefone normalizado)
// - cpf:12345678901 (CPF normalizado)
// - name:davi emerick (nome em lowercase)

// Isso permite encontrar submissions mesmo quando:
// - Telefone foi digitado com formato diferente
// - CPF está presente mas telefone não
// - Apenas o nome está disponível
```

---

## 9. COMPONENTES FRONTEND

### 9.1 KanbanPage.tsx

**Localização:** `src/features/kanban/pages/KanbanPage.tsx`

**Responsabilidades:**
- Busca leads via `useQuery` para `/api/leads-pipeline/:tenantId`
- Transforma dados da API para formato do frontend
- Renderiza colunas do Kanban
- Agrupa leads por `pipelineStatus`

**Função de Transformação:**
```typescript
function transformApiLead(apiLead: any): Lead {
  return {
    id: String(apiLead.id || apiLead.idx || Math.random()),
    name: apiLead.name || apiLead.nome || apiLead.nome_completo || 'Sem nome',
    phone: apiLead.phone || apiLead.telefone || '',
    email: apiLead.email || apiLead.email_principal || '',
    pipelineStatus: apiLead.pipelineStatus || 'contato-inicial',
    // ... todos os outros campos
  };
}
```

### 9.2 LeadCard.tsx

**Localização:** `src/features/kanban/components/LeadCard.tsx`

**Responsabilidades:**
- Renderiza card individual do lead
- Modal de detalhes com todas as informações acumuladas
- Exibição de badges de status
- Formatação de datas
- Parsing de mensagens de chat (WhatsApp)
- Exibição de dados CPF completos (BigDataCorp)
- Informações de reunião

**Seções do Modal de Detalhes:**
1. Informações Pessoais (nome, CPF, email, telefone)
2. Histórico de Contato (primeiro/último contato, última atividade)
3. Informações de Reunião (tipo, status, data, hora, consultor, link)
4. Formulário Não Preenchido (quando aplicável)
5. Respostas do Formulário
6. Estatísticas de Atividade
7. Disponibilidade de Dados
8. Histórico CPF/Compliance (dados completos BigDataCorp)
9. Histórico de Conversas (mensagens WhatsApp)

### 9.3 KanbanColumn.tsx

**Localização:** `src/features/kanban/components/KanbanColumn.tsx`

**Responsabilidades:**
- Renderiza coluna individual com título, cor e contagem
- Lista os LeadCards da coluna
- Scroll para muitos leads

---

## 10. SINCRONIZAÇÃO DE DADOS

### 10.1 LeadSyncService

**Localização:** `server/formularios/services/leadSync.ts`

**Responsabilidades:**
- Sincroniza form_submissions com tabela leads local
- Atribui etiquetas WhatsApp automaticamente
- Dispara consulta CPF automática para leads aprovados
- Atualiza pipelineStatus baseado em formStatus e qualificationStatus

**Sistema de Etiquetas 3-Tier:**
```typescript
// NÍVEL 1: Match EXATO (formStatus + qualificationStatus)
const exactMatch = await db.select()
  .from(whatsappLabels)
  .where(and(
    eq(whatsappLabels.formStatus, formStatus),
    eq(whatsappLabels.qualificationStatus, qualificationStatus),
    eq(whatsappLabels.ativo, true)
  ))
  .limit(1);

// NÍVEL 2: Match PARCIAL (apenas formStatus)
const partialMatch = await db.select()
  .from(whatsappLabels)
  .where(and(
    eq(whatsappLabels.formStatus, formStatus),
    isNull(whatsappLabels.qualificationStatus),
    eq(whatsappLabels.ativo, true)
  ))
  .limit(1);

// NÍVEL 3: Fallback PADRÃO ("not_sent")
const defaultLabel = await db.select()
  .from(whatsappLabels)
  .where(and(
    eq(whatsappLabels.formStatus, 'not_sent'),
    eq(whatsappLabels.ativo, true)
  ))
  .limit(1);
```

### 10.2 CPF Compliance Poller

**Localização:** `server/lib/cpfCompliancePoller.ts`

**Responsabilidades:**
- Monitora consultas CPF no Supabase
- Atualiza leads com status CPF (aprovado/reprovado)
- Atualiza pipelineStatus para 'cpf-aprovado' ou 'cpf-reprovado'
- Atribui etiqueta WhatsApp correspondente

```typescript
// Atualização do lead após resultado CPF
async function updateLeadWithCPFStatus(
  leadId: string,
  cpfStatus: 'approved' | 'rejected',
  checkId: string
): Promise<boolean> {
  const formStatus = cpfStatus === 'approved' ? 'cpf_approved' : 'cpf_rejected';
  const pipelineStatus = cpfStatus === 'approved' ? 'cpf-aprovado' : 'cpf-reprovado';
  
  const updateData = {
    formStatus: formStatus,
    cpfStatus: cpfStatus,
    cpfCheckedAt: new Date(),
    pipelineStatus: pipelineStatus,
    whatsappLabelId: label?.id,
    updatedAt: new Date(),
  };
  
  await db.update(leads)
    .set(updateData)
    .where(eq(leads.id, leadId));
}
```

---

## 11. ETIQUETAS PADRÃO DO SISTEMA

**Criadas automaticamente em:** `server/lib/databaseSeed.ts`

| Nome | Cor | formStatus | qualificationStatus |
|------|-----|------------|---------------------|
| Contato inicial | hsl(0, 0%, 70%) | not_sent | null |
| Formulário incompleto | hsl(45, 100%, 51%) | started | null |
| Aprovado formulário | hsl(142, 76%, 36%) | completed | approved |
| Reprovado formulário | hsl(0, 84%, 60%) | completed | rejected |
| CPF aprovado | hsl(330, 80%, 60%) | cpf_approved | null |
| CPF reprovado | hsl(180, 70%, 45%) | cpf_rejected | null |
| Marcação de reunião pendente | hsl(30, 100%, 50%) | meeting_pending | null |
| Marcação de reunião completo | hsl(217, 91%, 60%) | meeting_completed | null |
| Consultor | hsl(280, 70%, 50%) | consultant | null |

---

## 12. FORMULÁRIO NÃO PREENCHIDO

### 12.1 Lógica de Detecção

Leads aparecem na coluna "Formulário Não Preenchido" quando:
- Existe registro na tabela `formulario_envios` (Supabase)
- NÃO existe registro correspondente em `form_submissions`

### 12.2 Fluxo de Dados

```
[formulario_envios (Supabase)]
     │ (snake_case)
     ▼
[leadJourneyAggregator.ts]
     │ (converte para camelCase)
     ▼
[leadsPipelineRoutes.ts]
     │ (garante camelCase com fallbacks)
     ▼
[LeadCard.tsx]
     │ (exibe com destaque amarelo)
     ▼
[Interface: Aguardando Preenchimento]
```

### 12.3 Interface FormularioEnvio

```typescript
export interface FormularioEnvio {
  id?: string;
  formId?: string;
  telefone?: string;
  telefoneNormalizado?: string;
  nome?: string;
  formUrl?: string;
  enviadoEm?: string;
  status?: string;
  tentativas?: number;
  ultimaTentativa?: string;
  createdAt?: string;
}
```

---

## 13. RESOLUÇÃO DE NOME DO LEAD

### 13.1 Cadeia de Prioridade

**Localização:** `server/lib/leadJourneyAggregator.ts` (linha ~1443)

```typescript
const nome = 
  cliente?.nome ||                    // 1º: dados_cliente
  submission?.contact_name ||          // 2º: form_submissions
  formularioEnvio?.nome ||             // 3º: formulario_envios
  cpfResult?.nome ||                   // 4º: cpf_compliance_resultados
  dashboardRecord?.nome ||             // 5º: dashboard_completo_v5_base
  'Sem nome';                          // Fallback
```

---

## 14. NORMALIZAÇÃO DE TELEFONE

### 14.1 Função Principal

**Localização:** `server/formularios/utils/phoneNormalizer.ts`

```typescript
export function normalizePhone(phone: string): string {
  // Remove caracteres especiais
  let normalized = phone.replace(/\D/g, '');
  
  // Remove sufixos WhatsApp
  normalized = normalized.replace(/@s\.whatsapp\.net$/, '').replace(/@c\.us$/, '');
  
  // Adiciona código de país +55 se não tiver
  if (!normalized.startsWith('55')) {
    normalized = '55' + normalized;
  }
  
  // Adiciona 9º dígito se necessário (celulares BR)
  // ...
  
  return '+' + normalized;
}
```

### 14.2 Importância

Todos os matchings são feitos pelo telefone normalizado:
- `553192267220` e `31992267220` normalizam para `+5531992267220`
- Isso garante matching correto entre diferentes tabelas

---

## 15. MULTI-TENANCY

### 15.1 Regras de Isolamento

1. **Obrigatório:** Todo lead DEVE ter `tenantId`
2. **Filtro Automático:** Todas as queries filtram por `tenantId`
3. **Validação:** API rejeita requests sem `tenantId` válido

### 15.2 Obtenção do TenantId (Frontend)

```typescript
function getTenantId(): string {
  if (typeof window !== 'undefined') {
    const storedTenantId = localStorage.getItem('tenantId');
    if (storedTenantId) return storedTenantId;
  }
  return import.meta.env.VITE_DEFAULT_TENANT_ID || 'default-tenant';
}
```

---

## 16. DECISÕES DE DESIGN IMPORTANTES

### 16.1 Kanban Somente Leitura

O Kanban é **somente visualização**. Leads NÃO podem ser movidos por drag-and-drop.
Movimentação ocorre APENAS via automações do sistema:
- LeadSyncService (após form submission)
- CPFCompliancePoller (após consulta CPF)
- Automações de reunião

### 16.2 Dados Acumulados

O Kanban mostra dados **acumulados** de todas as fontes, não apenas da tabela atual.
Cada lead exibe:
- Histórico de contato
- Respostas do formulário
- Resultado CPF completo
- Informações de reunião
- Mensagens de chat

### 16.3 Supabase + PostgreSQL Local

- **Supabase:** Armazena dados brutos (form_submissions, dados_cliente, cpf_compliance, etc.)
- **PostgreSQL Local:** Armazena leads consolidados com pipelineStatus
- **Agregador:** Combina dados de ambas as fontes

---

## 17. TROUBLESHOOTING

### 17.1 Lead não aparece no Kanban

1. Verificar se existe registro em alguma das 4 tabelas do Supabase
2. Verificar se o telefone está normalizado corretamente
3. Verificar se o tenantId corresponde
4. Verificar logs do aggregateLeadJourneys()

### 17.2 Lead na coluna errada

1. Verificar a ordem de prioridade em determinePipelineStatus()
2. Verificar se os dados de reunião/CPF/formulário estão preenchidos
3. Verificar formStatus e qualificationStatus

### 17.3 Formulário não sincronizado

1. Verificar se FormPoller está rodando
2. Verificar logs de LeadSyncService
3. Verificar se submission tem tenant_id

---

## 18. ARQUIVOS DE ESTADO

O sistema mantém estado em arquivos JSON na pasta `data/`:

| Arquivo | Propósito |
|---------|-----------|
| form_poller_state.json | Estado do FormPoller (último polling) |
| cpf_compliance_poller_state.json | Estado do CPFPoller |
| cpf_processed_ids.json | IDs de CPF já processados |
| automation_state.json | Estado geral das automações |

---

## 19. COMANDOS ÚTEIS

```bash
# Rodar migrações do banco
npm run db:push

# Ver logs do servidor
# (logs aparecem no console do workflow)

# Testar endpoint de leads
curl http://localhost:5000/api/leads-pipeline/system
```

---

## 20. HISTÓRICO DE ALTERAÇÕES CRÍTICAS

### December 17, 2025 (Session 2) - CRITICAL FIX: Form "Reprovado" Column
- **Form passed field robust handling:** Fixed inconsistent handling of `passed` field from external Supabase `form_submissions` table
  - The `passed` field can come as: boolean (true/false), string ("true"/"false"), Portuguese strings ("aprovado"/"reprovado"), or numeric (0/1)
  - Previous code used truthy/falsy checking which failed for string "false" (truthy in JavaScript!)
  - **Solution:** Explicit equality checks for all possible values in 3 locations:
  
  ```typescript
  // CORRECT ROBUST CHECKING (used in determinePipelineStatus, transformSubmissionToLead, etc.)
  const isRejected = passedValue === false || 
                     passedValue === 'false' ||
                     passedValue === 'rejected' ||
                     passedValue === 'reprovado' ||
                     passedValue === 0;
  
  const isApproved = passedValue === true || 
                     passedValue === 'true' ||
                     passedValue === 'approved' ||
                     passedValue === 'aprovado' ||
                     passedValue === 1;
  ```
  
  - **Files modified:** 
    - `server/lib/leadJourneyAggregator.ts` - `determinePipelineStatus()` function (lines ~1570-1605) and orphan handler (lines ~1718-1756)
    - `server/routes/leadsPipelineRoutes.ts` - `transformSubmissionToLead()` (lines ~64-118) and `transformJourneyToLead()` (lines ~186-203)
  
  - **Debug logging added:** `📋 [determinePipelineStatus] Form passed value: X (type: Y)` and `📋 [transformSubmissionToLead] Submission ID: passed=X (type: Y)`

### December 17, 2025 (Session 1)
- **CPF Approved/Rejected Columns Fix:** Fixed issue where leads with CPF checks were not appearing in CPF Aprovado/CPF Reprovado columns
  - Added name-based matching to `fetchCpfComplianceResults()` for better lead-to-CPF association
  - Made `determinePipelineStatus()` more robust with case-insensitive matching and Portuguese status values ('aprovado'/'reprovado')
  - Fixed `transformJourneyToLead()` in leadsPipelineRoutes.ts to check both `aprovado` and `status` fields
  - Added debug logging when CPF data exists but status is unclear
  - **Files modified:** 
    - `server/lib/leadJourneyAggregator.ts` (lines 638-690, 246-267, 1590-1598)
    - `server/routes/leadsPipelineRoutes.ts` (lines 178-192)

### December 16, 2025
- **Fixed Lead Name Resolution Chain:** Adicionado `formularioEnvio?.nome` na cadeia de resolução de nome (linha 1443 do leadJourneyAggregator.ts)
- **Added Orphan formulario_envios Handling:** Registros órfãos agora aparecem na coluna "Formulário Não Preenchido"

---

## 21. TROUBLESHOOTING CPF COLUMNS

### Problema: Leads não aparecem em CPF Aprovado/Reprovado

**Verificar:**
1. A tabela `cpf_compliance_resultados` ou `datacorp_checks` tem registros com `status = 'approved'` ou `status = 'rejected'`
2. O campo `aprovado` (boolean) está preenchido corretamente
3. O telefone ou CPF ou nome do lead corresponde ao registro de CPF compliance

**Logs para debug:**
- `✅ [LeadJourneyAggregator] Carregados X CPF compliance results` - confirma dados carregados
- `⚠️ [determinePipelineStatus] CPF data exists but status unclear` - indica dados CPF sem status válido

**Prioridade de matching CPF:**
1. CPF exato (normalizando para 11 dígitos)
2. Telefone normalizado
3. Nome (lowercase, mínimo 3 caracteres)

---

**Última atualização:** December 17, 2025 (Session 2)
**Versão do documento:** 1.2
