# Método RIV — Formulário de Diagnóstico

Formulário público de diagnóstico para o programa Método RIV (Repetição, Integração, Variações).

## Como usar

### 1. Criar projeto no Supabase (gratuito)

1. Vai a [https://supabase.com](https://supabase.com) e cria uma conta.
2. Cria um novo projeto.
3. No SQL Editor, corre este código para criar a tabela:

```sql
create table respostas (
  id uuid default gen_random_uuid() primary key,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null,
  nome text,
  contacto text,
  lingua text,
  lingua_outra text,
  portugues text,
  reconhecer text,
  estudou text,
  estudou_porque text,
  palavras text,
  palavras_quais text,
  ouvir text,
  escrever text,
  tempo text,
  medo text,
  medo_outro text,
  tentativa text,
  primeira text,
  audio_url text
);

-- Políticas de segurança (permite inserir e ler com a chave anon)
alter table respostas enable row level security;

create policy "Permitir inserção pública" on respostas
  for insert with check (true);

create policy "Permitir leitura pública" on respostas
  for select using (true);
```

4. Vai a **Storage** → cria um bucket chamado `audios`.
5. No bucket `audios`, define as políticas para permitir upload e leitura pública:

```sql
-- No SQL Editor
create policy "Permitir upload público" on storage.objects
  for insert with check (bucket_id = 'audios');

create policy "Permitir leitura pública" on storage.objects
  for select using (bucket_id = 'audios');
```

6. Vai a **Settings → API** e copia:
   - Project URL
   - anon public key

### 2. Configurar os ficheiros

Abre `index.html` e `admin.html` e substitui:

```js
const SUPABASE_URL = 'https://YOUR_PROJECT.supabase.co';
const SUPABASE_ANON_KEY = 'YOUR_ANON_KEY';
```

Pelos teus valores reais.

Em `admin.html`, muda também a palavra-passe:

```js
const ADMIN_PASSWORD = 'riv2026'; // muda para uma palavra-passe tua
```

### 3. Publicar (acesso público)

#### Opção A — GitHub Pages (mais simples)

1. No repositório, vai a **Settings → Pages**.
2. Em Source, escolhe **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`.
4. Guarda. Em 1-2 minutos o site fica disponível em:
   `https://digitalizemz.github.io/metodo-riv-diagnostico/`

#### Opção B — Vercel (recomendado)

1. Liga o repositório ao Vercel (https://vercel.com).
2. Deploy automático. O link será público.

## Acesso

- **Formulário público**: `index.html` (ou a raiz do site)
- **Painel admin**: `admin.html` (protegido por palavra-passe)

Qualquer pessoa com o link do formulário pode preencher sem criar conta.

## Notas

- Os áudios são guardados no Storage do Supabase e o link é guardado na base de dados.
- O painel mostra as respostas da mais recente para a mais antiga.
- Podes personalizar as cores e o logótipo (substitui o placeholder no topo).
