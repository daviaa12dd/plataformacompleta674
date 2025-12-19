# Documentação Completa: Sistema de Páginas de Captura

Este documento descreve em detalhes o sistema de formulários (renomeado como "Páginas de Captura") para implementação em outra plataforma. O sistema permite criar, gerenciar, publicar e coletar respostas de páginas de captura com sistema de pontuação.

---

## Índice

1. [Visão Geral do Sistema](#1-visão-geral-do-sistema)
2. [Estrutura de Dados (Banco de Dados)](#2-estrutura-de-dados-banco-de-dados)
3. [API Endpoints](#3-api-endpoints)
4. [Frontend - Listagem e Gerenciamento](#4-frontend---listagem-e-gerenciamento)
5. [Sistema de Página Ativa](#5-sistema-de-página-ativa)
6. [Página Pública (Captura)](#6-página-pública-captura)
7. [Sistema de Respostas](#7-sistema-de-respostas)
8. [Tipos TypeScript](#8-tipos-typescript)
9. [Integração com Supabase](#9-integração-com-supabase)
10. [Fluxo Completo de Dados](#10-fluxo-completo-de-dados)

---

## 1. Visão Geral do Sistema

O sistema de Páginas de Captura permite:

- **Criar** páginas de captura com perguntas de múltipla escolha ou texto
- **Editar** páginas existentes com designer visual estilo Canva
- **Listar** todas as páginas criadas
- **Marcar como ativa** uma página específica para uso público
- **Publicar** páginas com URLs amigáveis (slugs)
- **Coletar respostas** com sistema de pontuação automático
- **Aprovar/Reprovar** leads baseado em pontuação mínima
- **Visualizar analytics** das respostas coletadas

### Arquitetura de Alto Nível

```
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│   Frontend React    │────>│   Backend Express   │────>│  PostgreSQL/Supabase│
│   (Listagem/Editor) │     │   (API RESTful)     │     │   (Persistência)    │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
         │                           │
         │                           │
         ▼                           ▼
┌─────────────────────┐     ┌─────────────────────┐
│  Página Pública     │     │  Sistema de Leads   │
│  (Captura de Dados) │     │  (Sincronização)    │
└─────────────────────┘     └─────────────────────┘
```

---

## 2. Estrutura de Dados (Banco de Dados)

### 2.1 Tabela: `forms` (Páginas de Captura)

```sql
CREATE TABLE forms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,                           -- Título da página
  slug TEXT,                                     -- URL amigável (ex: cadastro-clientes)
  description TEXT,                              -- Descrição da página
  welcome_title TEXT,                            -- Título da tela de boas-vindas
  welcome_message TEXT,                          -- Mensagem de boas-vindas
  welcome_config JSONB,                          -- Configuração completa da tela de boas-vindas
  questions JSONB NOT NULL,                      -- Array de perguntas/elementos
  elements JSONB,                                -- Elementos visuais (legado)
  passing_score INTEGER NOT NULL DEFAULT 0,     -- Pontuação mínima para aprovação
  score_tiers JSONB,                             -- Faixas de pontuação
  design_config JSONB DEFAULT '{...}',          -- Configuração visual (cores, fontes, logo)
  completion_page_id UUID REFERENCES completion_pages(id), -- Página de conclusão
  tenant_id TEXT NOT NULL,                       -- ID do tenant (multi-tenant)
  is_public BOOLEAN DEFAULT false,              -- Se está publicado
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_forms_created_at ON forms(created_at DESC);
CREATE INDEX idx_forms_tenant_id ON forms(tenant_id);
CREATE INDEX idx_forms_slug_tenant ON forms(slug, tenant_id);
```

### 2.2 Estrutura do Campo `questions` (JSONB)

O campo `questions` armazena um array de elementos. Cada elemento pode ser:

```typescript
// Elemento de Pergunta
{
  "type": "question",
  "id": "uuid-string",
  "text": "Qual é o faturamento anual da sua empresa?",
  "questionType": "multiple-choice" | "text",
  "required": true,
  "options": [                                    // Apenas para multiple-choice
    { "id": "opt-1", "text": "Menos de R$ 100.000", "points": 0 },
    { "id": "opt-2", "text": "R$ 100.000 - R$ 500.000", "points": 5 },
    { "id": "opt-3", "text": "Acima de R$ 500.000", "points": 10 }
  ],
  "points": 0,                                    // Pontos para perguntas texto
  "style": {
    "alignment": "left" | "center" | "right",
    "fontSize": "base",
    "fontWeight": "normal"
  }
}

// Elemento de Título (Heading)
{
  "type": "heading",
  "id": "uuid-string",
  "text": "Informações da Empresa",
  "level": 1 | 2 | 3,                            // h1, h2 ou h3
  "style": { ... }
}

// Elemento de Texto
{
  "type": "text",
  "id": "uuid-string",
  "content": "Preencha os dados abaixo com atenção.",
  "style": { ... }
}

// Quebra de Página
{
  "type": "pageBreak",
  "id": "uuid-string",
  "label": "Próxima Página",
  "showLine": true
}
```

### 2.3 Estrutura do Campo `design_config` (JSONB)

```typescript
{
  "colors": {
    "primary": "hsl(221, 83%, 53%)",       // Cor principal
    "secondary": "hsl(210, 40%, 96%)",     // Cor secundária
    "background": "hsl(0, 0%, 100%)",      // Fundo
    "text": "hsl(222, 47%, 11%)",          // Texto
    "button": "hsl(221, 83%, 53%)",        // Botões
    "buttonText": "#ffffff",               // Texto dos botões
    "progressBar": "hsl(221, 83%, 53%)"   // Barra de progresso
  },
  "typography": {
    "fontFamily": "Inter",
    "titleSize": "2xl",
    "textSize": "base"
  },
  "logo": "https://url-do-logo.png",
  "logoAlign": "left" | "center" | "right",
  "logoSize": 64,
  "spacing": "compact" | "comfortable" | "spacious"
}
```

### 2.4 Tabela: `form_submissions` (Respostas)

```sql
CREATE TABLE form_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT,                                -- ID do tenant
  form_id UUID NOT NULL REFERENCES forms(id) ON DELETE CASCADE,
  answers JSONB NOT NULL,                        -- Respostas do usuário
  total_score INTEGER NOT NULL,                  -- Pontuação total
  passed BOOLEAN NOT NULL,                       -- Se foi aprovado
  
  -- Dados de contato capturados
  contact_name TEXT,
  contact_email TEXT,
  contact_phone TEXT,
  contact_cpf TEXT,
  instagram_handle TEXT,
  birth_date DATE,
  
  -- Dados de endereço
  address_cep TEXT,
  address_street TEXT,
  address_number TEXT,
  address_complement TEXT,
  address_neighborhood TEXT,
  address_city TEXT,
  address_state TEXT,
  
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices para busca eficiente
CREATE INDEX idx_submissions_form_id ON form_submissions(form_id);
CREATE INDEX idx_submissions_tenant ON form_submissions(tenant_id);
CREATE INDEX idx_submissions_cpf ON form_submissions(contact_cpf);
CREATE INDEX idx_submissions_phone ON form_submissions(contact_phone);
CREATE INDEX idx_submissions_created_at ON form_submissions(created_at DESC);
```

### 2.5 Estrutura do Campo `answers` (JSONB)

```typescript
[
  {
    "questionId": "uuid-da-pergunta",
    "answer": "R$ 100.000 - R$ 500.000",  // Texto da resposta
    "points": 5                            // Pontos obtidos
  },
  {
    "questionId": "uuid-outra-pergunta",
    "answer": "Resposta de texto livre",
    "points": 0
  }
]
```

### 2.6 Tabela: `app_settings` (Configuração da Página Ativa)

```sql
CREATE TABLE app_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_name TEXT,
  company_slug TEXT,                             -- Slug da empresa (ex: "minha-empresa")
  supabase_url TEXT,
  supabase_anon_key TEXT,
  active_form_id UUID,                           -- ID da página ativa
  active_form_url TEXT,                          -- URL da página ativa
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.7 Tabela: `form_tenant_mapping` (Mapeamento Multi-Tenant)

```sql
CREATE TABLE form_tenant_mapping (
  form_id UUID PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  slug TEXT,                                     -- Slug do formulário
  company_slug TEXT,                             -- Slug da empresa
  is_public BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_form_mapping_tenant ON form_tenant_mapping(tenant_id);
CREATE INDEX idx_form_mapping_public ON form_tenant_mapping(is_public);
CREATE INDEX idx_form_mapping_slug ON form_tenant_mapping(slug);
CREATE INDEX idx_form_mapping_company_slug ON form_tenant_mapping(company_slug);
```

---

## 3. API Endpoints

### 3.1 CRUD de Páginas de Captura

#### Listar Todas as Páginas
```http
GET /api/forms
Headers:
  x-supabase-url: (opcional) URL do Supabase
  x-supabase-key: (opcional) Chave do Supabase

Response 200:
[
  {
    "id": "uuid",
    "title": "Formulário de Qualificação",
    "slug": "qualificacao",
    "description": "Descrição...",
    "questions": [...],
    "designConfig": {...},
    "passingScore": 20,
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-01-15T10:00:00Z"
  }
]
```

#### Buscar Página por ID
```http
GET /api/forms/:id

Response 200:
{
  "id": "uuid",
  "title": "Formulário de Qualificação",
  ...
}

Response 404:
{ "error": "Form not found" }
```

#### Criar Nova Página
```http
POST /api/forms
Content-Type: application/json

Body:
{
  "title": "Nova Página de Captura",
  "description": "Descrição da página",
  "questions": [...],
  "passingScore": 20,
  "designConfig": {...},
  "tenantId": "tenant-id"
}

Response 201:
{
  "id": "novo-uuid",
  "title": "Nova Página de Captura",
  ...
}
```

#### Atualizar Página
```http
PATCH /api/forms/:id
Content-Type: application/json

Body:
{
  "title": "Título Atualizado",
  "questions": [...]
}

Response 200:
{
  "id": "uuid",
  "title": "Título Atualizado",
  ...
}
```

#### Excluir Página
```http
DELETE /api/forms/:id

Response 204: (sem corpo)
```

### 3.2 Sistema de Página Ativa

#### Buscar Página Ativa
```http
GET /api/formularios/ativo

Response 200:
{
  "id": "uuid",
  "title": "Página Principal",
  "description": "...",
  "questions": [...],
  "designConfig": {...},
  "url": "https://dominio.com/formulario/empresa/cadastro",
  "companySlug": "empresa",
  "formSlug": "cadastro"
}

Response 404:
{
  "error": "Nenhum formulário ativo configurado",
  "message": "Configure um formulário como ativo primeiro"
}
```

#### Definir Página como Ativa
```http
PUT /api/formularios/config/ativo
Content-Type: application/json

Body:
{
  "formId": "uuid-da-pagina",
  "companySlug": "minha-empresa"  // Opcional
}

Response 200:
{
  "success": true,
  "message": "Formulário ativo atualizado com sucesso",
  "activeFormId": "uuid",
  "url": "https://dominio.com/formulario/minha-empresa/cadastro"
}
```

### 3.3 Respostas (Submissions)

#### Listar Todas as Respostas
```http
GET /api/submissions

Response 200:
[
  {
    "id": "uuid",
    "formId": "uuid-do-form",
    "answers": [...],
    "totalScore": 25,
    "passed": true,
    "contactName": "João Silva",
    "contactEmail": "joao@email.com",
    "contactPhone": "11999999999",
    "createdAt": "2025-01-15T10:00:00Z"
  }
]
```

#### Listar Respostas de Uma Página Específica
```http
GET /api/forms/:id/submissions

Response 200:
[
  { ... },
  { ... }
]
```

#### Enviar Resposta (Página Pública)
```http
POST /api/submissions
Content-Type: application/json

Body:
{
  "formId": "uuid-do-form",
  "answers": [
    { "questionId": "q1", "answer": "Opção 1", "points": 10 },
    { "questionId": "q2", "answer": "Texto livre", "points": 0 }
  ],
  "totalScore": 10,
  "passed": false,
  "contactName": "Maria Santos",
  "contactEmail": "maria@email.com",
  "contactPhone": "11988888888",
  "contactCpf": "12345678900"
}

Response 201:
{
  "id": "novo-uuid",
  "formId": "uuid-do-form",
  ...
}
```

### 3.4 Página Pública (Acesso sem Autenticação)

#### Buscar Página para Exibição Pública
```http
GET /api/forms/public/:id

Response 200:
{
  "id": "uuid",
  "title": "Página de Captura",
  "questions": [...],
  "designConfig": {...},
  "passingScore": 20
}
```

---

## 4. Frontend - Listagem e Gerenciamento

### 4.1 Componente de Listagem (`VerFormularios.tsx`)

```tsx
import { useQuery, useMutation } from "@tanstack/react-query";
import { queryClient } from "../lib/queryClient";

export default function VerPaginasCaptura() {
  // Buscar todas as páginas
  const { data: forms, isLoading } = useQuery({
    queryKey: ["/api/forms"],
  });

  // Buscar página ativa atual
  const { data: activeFormResponse } = useQuery({
    queryKey: ["/api/formularios/ativo"],
    retry: false,
  });
  const activeFormId = activeFormResponse?.id || null;

  // Mutation para definir página ativa
  const setActiveFormMutation = useMutation({
    mutationFn: (formId: string) =>
      fetch("/api/formularios/config/ativo", {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ formId }),
        credentials: "include",
      }).then((res) => res.json()),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["/api/formularios/ativo"] });
      toast.success("Página marcada como ativa!");
    },
  });

  // Mutation para excluir página
  const deleteMutation = useMutation({
    mutationFn: (id: string) =>
      fetch(`/api/forms/${id}`, { method: "DELETE" }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["/api/forms"] });
      toast.success("Página excluída com sucesso!");
    },
  });

  return (
    <div>
      {forms?.map((form) => (
        <Card key={form.id}>
          <CardTitle>
            {form.title}
            {activeFormId === form.id && <Badge>Ativo</Badge>}
          </CardTitle>
          
          <div className="actions">
            {activeFormId !== form.id ? (
              <Button onClick={() => setActiveFormMutation.mutate(form.id)}>
                Marcar como Ativo
              </Button>
            ) : (
              <Badge variant="success">Página Ativa</Badge>
            )}
            
            <Button onClick={() => navigate(`/editar/${form.id}`)}>
              Editar
            </Button>
            
            <Button onClick={() => copyLink(form)}>
              Copiar Link
            </Button>
            
            <Button onClick={() => navigate(`/respostas/${form.id}`)}>
              Ver Respostas
            </Button>
            
            <Button variant="danger" onClick={() => deleteMutation.mutate(form.id)}>
              Excluir
            </Button>
          </div>
        </Card>
      ))}
    </div>
  );
}
```

### 4.2 Estados da Interface

```tsx
interface FormListState {
  forms: Form[];                    // Lista de páginas
  activeFormId: string | null;     // ID da página ativa
  isLoading: boolean;              // Carregando dados
  copiedId: string | null;         // ID do link copiado (feedback visual)
  deleteDialogOpen: boolean;       // Modal de confirmação aberto
  formToDelete: string | null;     // ID da página a ser excluída
}
```

---

## 5. Sistema de Página Ativa

### 5.1 Lógica de Busca da Página Ativa

```typescript
// Prioridade de busca:
// 1. PostgreSQL local (app_settings.active_form_id)
// 2. Supabase (app_settings_public.active_form_id)

async function getActiveForm() {
  // 1. Buscar do PostgreSQL local
  const localSettings = await db.select().from(appSettings).limit(1);
  
  if (localSettings[0]?.activeFormId) {
    // Buscar dados do form
    const form = await db.select().from(forms)
      .where(eq(forms.id, localSettings[0].activeFormId))
      .limit(1);
    
    // Gerar URL dinâmica
    const url = generateDynamicFormUrl(companySlug, formSlug);
    
    return { ...form, url };
  }
  
  // 2. Tentar Supabase se disponível
  if (supabase) {
    const { data } = await supabase
      .from('app_settings_public')
      .select('active_form_id')
      .single();
    // ...
  }
  
  throw new Error('Nenhuma página ativa configurada');
}
```

### 5.2 Salvando Página Ativa

```typescript
async function setActiveForm(formId: string, companySlug?: string) {
  // Validar que o form existe
  const form = await db.select().from(forms)
    .where(eq(forms.id, formId))
    .limit(1);
  
  if (!form.length) throw new Error('Página não encontrada');
  
  // Atualizar ou criar mapeamento
  await db.insert(formTenantMapping)
    .values({
      formId,
      tenantId: currentTenantId,
      slug: form[0].slug || formId,
      companySlug: companySlug || 'empresa',
      isPublic: true
    })
    .onConflictDoUpdate({
      target: formTenantMapping.formId,
      set: {
        slug: form[0].slug || formId,
        companySlug: companySlug || 'empresa',
        isPublic: true,
        updatedAt: new Date()
      }
    });
  
  // Atualizar app_settings
  const url = generateDynamicFormUrl(companySlug, form[0].slug);
  
  await db.update(appSettings)
    .set({
      activeFormId: formId,
      activeFormUrl: url,
      companySlug: companySlug,
      updatedAt: new Date()
    });
  
  return { success: true, url };
}
```

### 5.3 Geração de URLs

```typescript
function generateDynamicFormUrl(companySlug: string, formSlug: string): string {
  // Usar o domínio da requisição atual
  const protocol = process.env.NODE_ENV === 'production' ? 'https' : 'http';
  const host = process.env.REPLIT_DEV_DOMAIN || 'localhost:5000';
  
  return `${protocol}://${host}/formulario/${companySlug}/form/${formSlug}`;
}

// Exemplos de URLs geradas:
// - https://meu-app.replit.dev/formulario/empresa/form/cadastro
// - https://meu-app.replit.dev/formulario/elena/form/qualificacao
```

---

## 6. Página Pública (Captura)

### 6.1 Estrutura do Componente Público

```tsx
const PublicForm = () => {
  const { id } = useParams();                     // ID ou slug da página
  const [answers, setAnswers] = useState({});     // Respostas do usuário
  const [currentPage, setCurrentPage] = useState(0);  // Página atual (multi-step)
  const [result, setResult] = useState(null);     // Resultado após envio
  
  // Dados de contato
  const [contactName, setContactName] = useState("");
  const [contactEmail, setContactEmail] = useState("");
  const [contactPhone, setContactPhone] = useState("");
  const [contactCpf, setContactCpf] = useState("");
  
  // Buscar dados da página
  const { data: form, isLoading } = useQuery({
    queryKey: ["/api/forms/public", id],
    queryFn: () => fetch(`/api/forms/public/${id}`).then(r => r.json()),
    enabled: !!id,
  });
  
  // Agrupar perguntas em páginas (baseado em pageBreak)
  const pages = useMemo(() => groupQuestionsByPages(form), [form]);
  
  // Enviar respostas
  const submitMutation = useMutation({
    mutationFn: (submission) =>
      fetch('/api/submissions', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(submission)
      }).then(r => r.json()),
    onSuccess: (data) => {
      setResult(data);
    }
  });
  
  const handleSubmit = () => {
    const answersArray = Object.values(answers);
    const totalScore = answersArray.reduce((sum, a) => sum + a.points, 0);
    const passed = totalScore >= form.passingScore;
    
    submitMutation.mutate({
      formId: form.id,
      answers: answersArray,
      totalScore,
      passed,
      contactName,
      contactEmail,
      contactPhone,
      contactCpf
    });
  };
  
  return (
    <div style={getDesignStyles(form.designConfig)}>
      {/* Logo */}
      {form.designConfig?.logo && (
        <img src={form.designConfig.logo} alt="Logo" />
      )}
      
      {/* Título e Descrição */}
      <h1>{form.title}</h1>
      <p>{form.description}</p>
      
      {/* Barra de Progresso */}
      <ProgressBar 
        current={currentPage + 1} 
        total={pages.length} 
      />
      
      {/* Perguntas da Página Atual */}
      {pages[currentPage]?.questions.map(question => (
        <QuestionRenderer
          key={question.id}
          question={question}
          answer={answers[question.id]}
          onChange={(answer) => setAnswers({
            ...answers,
            [question.id]: answer
          })}
        />
      ))}
      
      {/* Navegação */}
      <div className="navigation">
        {currentPage > 0 && (
          <Button onClick={() => setCurrentPage(p => p - 1)}>
            Voltar
          </Button>
        )}
        
        {currentPage < pages.length - 1 ? (
          <Button onClick={() => setCurrentPage(p => p + 1)}>
            Próximo
          </Button>
        ) : (
          <Button onClick={handleSubmit}>
            Enviar
          </Button>
        )}
      </div>
      
      {/* Resultado */}
      {result && (
        <ResultPage
          passed={result.passed}
          score={result.totalScore}
          passingScore={form.passingScore}
        />
      )}
    </div>
  );
};
```

### 6.2 Agrupamento de Páginas (Multi-Step)

```typescript
function groupQuestionsByPages(form: Form): QuestionPage[] {
  const elements = form.questions || form.elements || [];
  const pages: QuestionPage[] = [];
  let currentPageQuestions: Question[] = [];
  
  for (const element of elements) {
    if (element.type === 'question') {
      // Adicionar pergunta à página atual
      currentPageQuestions.push({
        id: element.id,
        text: element.text,
        questionType: element.questionType,
        options: element.options,
        points: element.points || 0,
        required: element.required || false
      });
    } else if (element.type === 'pageBreak') {
      // Criar nova página se houver perguntas
      if (currentPageQuestions.length > 0) {
        pages.push({ questions: currentPageQuestions });
        currentPageQuestions = [];
      }
    }
    // Ignorar headings e text para paginação
  }
  
  // Última página
  if (currentPageQuestions.length > 0) {
    pages.push({ questions: currentPageQuestions });
  }
  
  return pages;
}
```

### 6.3 Cálculo de Pontuação

```typescript
function calculateScore(answers: FormAnswer[]): number {
  return answers.reduce((total, answer) => total + (answer.points || 0), 0);
}

function determineResult(totalScore: number, passingScore: number): boolean {
  return totalScore >= passingScore;
}

// Com score tiers (faixas de pontuação)
function getScoreTier(totalScore: number, scoreTiers: ScoreTier[]): ScoreTier | null {
  return scoreTiers.find(
    tier => totalScore >= tier.minScore && totalScore <= tier.maxScore
  ) || null;
}
```

---

## 7. Sistema de Respostas

### 7.1 Componente de Visualização de Respostas

```tsx
const FormularioRespostas = () => {
  const { id: formId } = useParams();
  const [searchQuery, setSearchQuery] = useState("");
  const [sortOrder, setSortOrder] = useState<"newest" | "oldest">("newest");
  
  // Buscar dados da página
  const { data: form } = useQuery({
    queryKey: [`/api/forms/${formId}`],
  });
  
  // Buscar respostas
  const { data: submissionsData } = useQuery({
    queryKey: [`/api/forms/${formId}/submissions`],
  });
  
  const submissions = submissionsData?.submissions || [];
  
  // Filtrar e ordenar
  const filteredSubmissions = useMemo(() => {
    let filtered = [...submissions];
    
    // Filtro de busca
    if (searchQuery.trim()) {
      const query = searchQuery.toLowerCase();
      filtered = filtered.filter(sub =>
        sub.contactName?.toLowerCase().includes(query) ||
        sub.contactEmail?.toLowerCase().includes(query) ||
        sub.contactPhone?.includes(query) ||
        sub.contactCpf?.includes(query)
      );
    }
    
    // Ordenação
    filtered.sort((a, b) => {
      const dateA = new Date(a.createdAt).getTime();
      const dateB = new Date(b.createdAt).getTime();
      return sortOrder === "newest" ? dateB - dateA : dateA - dateB;
    });
    
    return filtered;
  }, [submissions, searchQuery, sortOrder]);
  
  // Estatísticas
  const stats = useMemo(() => ({
    total: submissions.length,
    approved: submissions.filter(s => s.passed).length,
    rejected: submissions.filter(s => !s.passed).length,
    avgScore: submissions.reduce((sum, s) => sum + s.totalScore, 0) / submissions.length || 0
  }), [submissions]);
  
  return (
    <div>
      <h1>Respostas: {form?.title}</h1>
      
      {/* Estatísticas */}
      <StatsCards
        total={stats.total}
        approved={stats.approved}
        rejected={stats.rejected}
        avgScore={stats.avgScore}
      />
      
      {/* Filtros */}
      <div className="filters">
        <Input
          placeholder="Buscar por nome, email, CPF..."
          value={searchQuery}
          onChange={(e) => setSearchQuery(e.target.value)}
        />
        <Select value={sortOrder} onValueChange={setSortOrder}>
          <SelectItem value="newest">Mais recentes</SelectItem>
          <SelectItem value="oldest">Mais antigas</SelectItem>
        </Select>
      </div>
      
      {/* Lista de Respostas */}
      {filteredSubmissions.map(submission => (
        <SubmissionCard
          key={submission.id}
          submission={submission}
          questions={form?.questions}
        />
      ))}
    </div>
  );
};
```

### 7.2 Estrutura de Dados da Resposta Exibida

```typescript
interface SubmissionDisplay {
  id: string;
  createdAt: string;
  
  // Resultado
  totalScore: number;
  passed: boolean;
  
  // Contato
  contactName: string | null;
  contactEmail: string | null;
  contactPhone: string | null;
  contactCpf: string | null;
  
  // Respostas detalhadas
  answers: Array<{
    questionId: string;
    questionText: string;       // Texto da pergunta
    answer: string;             // Resposta selecionada
    points: number;             // Pontos obtidos
    maxPoints: number;          // Pontos máximos possíveis
  }>;
}
```

---

## 8. Tipos TypeScript

### 8.1 Tipos Principais

```typescript
// ============================================================================
// ELEMENTOS DO FORMULÁRIO
// ============================================================================

interface QuestionOption {
  id: string;
  text: string;
  points: number;
}

interface QuestionElement {
  type: 'question';
  id: string;
  text: string;
  questionType: 'multiple-choice' | 'text';
  options?: QuestionOption[];
  points?: number;
  required?: boolean;
  style?: ElementStyleConfig;
}

interface HeadingElement {
  type: 'heading';
  id: string;
  text: string;
  level: 1 | 2 | 3;
  style?: ElementStyleConfig;
}

interface TextElement {
  type: 'text';
  id: string;
  content: string;
  style?: ElementStyleConfig;
}

interface PageBreakElement {
  type: 'pageBreak';
  id: string;
  label?: string;
  showLine?: boolean;
}

type FormElement = QuestionElement | HeadingElement | TextElement | PageBreakElement;

// ============================================================================
// CONFIGURAÇÕES DE DESIGN
// ============================================================================

interface DesignConfig {
  colors: {
    primary: string;
    secondary: string;
    background: string;
    text: string;
    button: string;
    buttonText: string;
    progressBar?: string;
  };
  typography: {
    fontFamily: string;
    titleSize: string;
    textSize: string;
  };
  logo?: string | null;
  logoAlign?: 'left' | 'center' | 'right';
  logoSize?: number;
  spacing: 'compact' | 'comfortable' | 'spacious';
}

interface WelcomePageConfig {
  title: string;
  description: string;
  buttonText?: string;
  logo?: string | null;
  titleSize?: 'xs' | 'sm' | 'base' | 'lg' | 'xl' | '2xl' | '3xl' | '4xl';
  extendedDescription?: string;
}

interface CompletionPageConfig {
  title: string;
  subtitle?: string;
  successMessage: string;
  failureMessage: string;
  showScore: boolean;
  showTierBadge: boolean;
  ctaText?: string;
  ctaUrl?: string;
}

// ============================================================================
// FORMULÁRIO COMPLETO
// ============================================================================

interface Form {
  id: string;
  title: string;
  slug?: string;
  description?: string;
  questions: FormElement[];
  elements?: FormElement[];             // Legado
  passingScore: number;
  scoreTiers?: ScoreTier[];
  designConfig?: DesignConfig;
  welcomeConfig?: WelcomePageConfig;
  completionPageConfig?: CompletionPageConfig;
  tenantId: string;
  isPublic?: boolean;
  createdAt: Date;
  updatedAt: Date;
}

interface ScoreTier {
  id: string;
  label: string;
  minScore: number;
  maxScore: number;
  description: string;
  qualifies: boolean;
}

// ============================================================================
// RESPOSTAS
// ============================================================================

interface FormAnswer {
  questionId: string;
  answer: string;
  points: number;
}

interface FormSubmission {
  id: string;
  tenantId?: string;
  formId: string;
  answers: FormAnswer[];
  totalScore: number;
  passed: boolean;
  
  contactName?: string;
  contactEmail?: string;
  contactPhone?: string;
  contactCpf?: string;
  instagramHandle?: string;
  birthDate?: string;
  
  addressCep?: string;
  addressStreet?: string;
  addressNumber?: string;
  addressComplement?: string;
  addressNeighborhood?: string;
  addressCity?: string;
  addressState?: string;
  
  createdAt: Date;
}
```

---

## 9. Integração com Supabase

### 9.1 Configuração do Cliente Supabase

```typescript
import { createClient, SupabaseClient } from '@supabase/supabase-js';

// Cliente dinâmico baseado em credenciais por tenant
async function getDynamicSupabaseClient(
  supabaseUrl?: string,
  supabaseKey?: string
): Promise<SupabaseClient | null> {
  // Tentar credenciais passadas via headers
  if (supabaseUrl && supabaseKey) {
    return createClient(supabaseUrl, supabaseKey);
  }
  
  // Fallback: buscar credenciais do banco local
  const config = await db.select().from(supabaseConfig).limit(1);
  if (config.length && config[0].url && config[0].anonKey) {
    return createClient(config[0].url, config[0].anonKey);
  }
  
  // Fallback: variáveis de ambiente
  const envUrl = process.env.REACT_APP_SUPABASE_URL;
  const envKey = process.env.REACT_APP_SUPABASE_ANON_KEY;
  if (envUrl && envKey) {
    return createClient(envUrl, envKey);
  }
  
  return null;
}
```

### 9.2 Schema SQL para Supabase

```sql
-- Tabela de Páginas de Captura
CREATE TABLE forms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  slug TEXT,
  description TEXT,
  welcome_title TEXT,
  welcome_message TEXT,
  welcome_config JSONB,
  questions JSONB NOT NULL,
  elements JSONB,
  passing_score INTEGER NOT NULL DEFAULT 0,
  score_tiers JSONB,
  design_config JSONB DEFAULT '{"colors":{"primary":"hsl(221,83%,53%)","secondary":"hsl(210,40%,96%)","background":"hsl(0,0%,100%)","text":"hsl(222,47%,11%)"},"typography":{"fontFamily":"Inter","titleSize":"2xl","textSize":"base"},"spacing":"comfortable"}'::jsonb,
  completion_page_id UUID,
  tenant_id TEXT NOT NULL,
  is_public BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de Respostas
CREATE TABLE form_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id TEXT,
  form_id UUID NOT NULL REFERENCES forms(id) ON DELETE CASCADE,
  answers JSONB NOT NULL,
  total_score INTEGER NOT NULL,
  passed BOOLEAN NOT NULL,
  contact_name TEXT,
  contact_email TEXT,
  contact_phone TEXT,
  contact_cpf TEXT,
  instagram_handle TEXT,
  birth_date DATE,
  address_cep TEXT,
  address_street TEXT,
  address_number TEXT,
  address_complement TEXT,
  address_neighborhood TEXT,
  address_city TEXT,
  address_state TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Configurações da Aplicação
CREATE TABLE app_settings_public (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_name TEXT,
  company_slug TEXT,
  active_form_id UUID,
  active_form_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_forms_tenant ON forms(tenant_id);
CREATE INDEX idx_forms_slug ON forms(slug);
CREATE INDEX idx_forms_created ON forms(created_at DESC);
CREATE INDEX idx_submissions_form ON form_submissions(form_id);
CREATE INDEX idx_submissions_phone ON form_submissions(contact_phone);
CREATE INDEX idx_submissions_cpf ON form_submissions(contact_cpf);
CREATE INDEX idx_submissions_created ON form_submissions(created_at DESC);

-- Row Level Security (RLS) para Multi-Tenant
ALTER TABLE forms ENABLE ROW LEVEL SECURITY;
ALTER TABLE form_submissions ENABLE ROW LEVEL SECURITY;

-- Política: Usuários só veem seus próprios dados
CREATE POLICY "tenant_isolation_forms" ON forms
  FOR ALL USING (tenant_id = current_setting('app.tenant_id', true));

CREATE POLICY "tenant_isolation_submissions" ON form_submissions
  FOR ALL USING (tenant_id = current_setting('app.tenant_id', true));

-- Política: Páginas públicas podem ser lidas por todos
CREATE POLICY "public_forms_read" ON forms
  FOR SELECT USING (is_public = true);
```

### 9.3 Conversão de Nomenclatura (snake_case <-> camelCase)

```typescript
// Supabase usa snake_case, frontend usa camelCase

function convertKeysToCamelCase(obj: any): any {
  if (Array.isArray(obj)) {
    return obj.map(convertKeysToCamelCase);
  }
  if (obj !== null && typeof obj === 'object') {
    return Object.keys(obj).reduce((result, key) => {
      const camelKey = key.replace(/_([a-z])/g, (_, letter) => letter.toUpperCase());
      result[camelKey] = convertKeysToCamelCase(obj[key]);
      return result;
    }, {} as any);
  }
  return obj;
}

function convertKeysToSnakeCase(obj: any): any {
  if (Array.isArray(obj)) {
    return obj.map(convertKeysToSnakeCase);
  }
  if (obj !== null && typeof obj === 'object') {
    return Object.keys(obj).reduce((result, key) => {
      const snakeKey = key.replace(/[A-Z]/g, letter => `_${letter.toLowerCase()}`);
      result[snakeKey] = convertKeysToSnakeCase(obj[key]);
      return result;
    }, {} as any);
  }
  return obj;
}

// Campos JSONB precisam ser parseados/stringificados
function parseJsonbFields(obj: any, fields: string[]): any {
  for (const field of fields) {
    if (obj[field] && typeof obj[field] === 'string') {
      try {
        obj[field] = JSON.parse(obj[field]);
      } catch (e) {}
    }
  }
  return obj;
}

function stringifyJsonbFields(obj: any, fields: string[]): any {
  const result = { ...obj };
  for (const field of fields) {
    if (result[field] && typeof result[field] === 'object') {
      result[field] = JSON.stringify(result[field]);
    }
  }
  return result;
}
```

---

## 10. Fluxo Completo de Dados

### 10.1 Fluxo: Criar Nova Página de Captura

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Frontend   │───>│  POST       │───>│  Validação  │───>│  INSERT     │
│  FormBuilder│    │  /api/forms │    │  Zod Schema │    │  PostgreSQL │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                               │
                                                               ▼
                   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
                   │  Resposta   │<───│  SELECT     │<───│  Supabase   │
                   │  201 Created│    │  Dados      │    │  (opcional) │
                   └─────────────┘    └─────────────┘    └─────────────┘
```

### 10.2 Fluxo: Marcar Página como Ativa

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Frontend   │───>│  PUT        │───>│  Validar    │
│  Click      │    │  /config/   │    │  Form       │
│  "Ativar"   │    │  ativo      │    │  Existe     │
└─────────────┘    └─────────────┘    └─────────────┘
                                            │
                                            ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Invalidar  │<───│  Gerar URL  │<───│  UPDATE     │
│  Query      │    │  Pública    │    │  app_settings│
│  Cache      │    │             │    │  + mapping  │
└─────────────┘    └─────────────┘    └─────────────┘
```

### 10.3 Fluxo: Submissão de Resposta Pública

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Usuário    │───>│  GET        │───>│  Renderizar │
│  Acessa URL │    │  /forms/    │    │  Formulário │
│             │    │  public/:id │    │  Público    │
└─────────────┘    └─────────────┘    └─────────────┘
                                            │
                                            │ Preenche e envia
                                            ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Exibir     │<───│  Calcular   │<───│  POST       │
│  Resultado  │    │  Score      │    │  /api/      │
│  (passou?)  │    │  + passed   │    │  submissions│
└─────────────┘    └─────────────┘    └─────────────┘
                                            │
                                            ▼
                   ┌─────────────┐    ┌─────────────┐
                   │  INSERT     │───>│  Sync Lead  │
                   │  submission │    │  (opcional) │
                   └─────────────┘    └─────────────┘
```

---

## Checklist de Implementação

### Backend
- [ ] Criar tabelas no banco de dados (forms, form_submissions, app_settings)
- [ ] Implementar endpoints CRUD para páginas (/api/forms)
- [ ] Implementar endpoint para página ativa (/api/formularios/ativo)
- [ ] Implementar endpoint para definir página ativa (PUT /api/formularios/config/ativo)
- [ ] Implementar endpoint público para buscar página (/api/forms/public/:id)
- [ ] Implementar endpoint para submissões (/api/submissions)
- [ ] Adicionar validação com Zod ou similar
- [ ] Implementar conversão snake_case/camelCase para Supabase

### Frontend - Gerenciamento
- [ ] Página de listagem de páginas de captura
- [ ] Botão "Marcar como Ativo" com feedback visual
- [ ] Badge indicando qual página está ativa
- [ ] Botão para copiar link público
- [ ] Modal de confirmação para exclusão
- [ ] Integração com React Query para cache

### Frontend - Página Pública
- [ ] Renderização de perguntas (múltipla escolha e texto)
- [ ] Sistema de paginação (multi-step) com pageBreak
- [ ] Barra de progresso
- [ ] Aplicação do design_config (cores, fontes, logo)
- [ ] Cálculo de pontuação no cliente
- [ ] Tela de resultado (aprovado/reprovado)
- [ ] Campos de contato (nome, email, telefone, CPF)

### Frontend - Respostas
- [ ] Listagem de respostas por página
- [ ] Filtros (busca, ordenação)
- [ ] Estatísticas (total, aprovados, reprovados, média)
- [ ] Card de resposta expandível
- [ ] Exportação de dados (opcional)

---

## Notas Finais

Este sistema foi projetado para ser:

1. **Multi-tenant**: Cada tenant tem seus próprios dados isolados
2. **Flexível**: Suporta diferentes tipos de elementos (perguntas, textos, headings, quebras de página)
3. **Personalizável**: Design config permite customização completa da aparência
4. **Extensível**: Estrutura JSONB permite adicionar novos campos sem migração
5. **Dual-database**: Funciona com PostgreSQL local e/ou Supabase

Para implementar em outra plataforma, você pode adaptar:
- Os endpoints para o framework do seu backend (Next.js API routes, NestJS, etc.)
- Os componentes React para o framework do seu frontend
- A estrutura do banco para outros ORMs (Prisma, TypeORM, etc.)
- A autenticação para seu sistema de usuários

---

*Documento gerado em: Dezembro 2025*
*Baseado no sistema ExecutiveAI Pro / Nexus Intelligence*
