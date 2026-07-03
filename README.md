# Sistema de Metodologias Ativas — Módulo de Desafios

Sistema completo com:
- **Backend:** Python + FastAPI
- **Banco de dados:** Supabase (Postgres)
- **Frontend:** Streamlit

## Estrutura do projeto

```
sistema-desafios/
├── backend/
│   ├── main.py            # ponto de entrada da API
│   ├── database.py        # conexão com o Supabase
│   ├── security.py        # hash de senha + JWT
│   ├── models.py          # schemas Pydantic
│   ├── schema.sql         # script para criar as tabelas no Supabase
│   ├── routers/
│   │   ├── auth.py        # rotas de cadastro/login
│   │   └── desafios.py    # rotas do módulo de desafios
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── app.py              # aplicativo Streamlit
    ├── api_client.py       # chamadas HTTP para o backend
    ├── requirements.txt
    └── .env.example
```

## 1. Configurar o Supabase

1. Crie um projeto em https://app.supabase.com (grátis).
2. Vá em **SQL Editor** e cole o conteúdo de `backend/schema.sql`. Execute.
   Isso cria as tabelas: `usuarios`, `desafios`, `inscricoes`, `submissoes`, `avaliacoes`.
3. Vá em **Project Settings > Database > Connection string > URI** e copie a string de conexão.

## 2. Configurar e rodar o backend (FastAPI)

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# edite o .env e cole sua SUPABASE_DB_URL e um JWT_SECRET aleatório

uvicorn main:app --reload --port 8000
```

A API sobe em `http://localhost:8000`. Documentação interativa automática em
`http://localhost:8000/docs`.

## 3. Configurar e rodar o frontend (Streamlit)

Em outro terminal:

```bash
cd frontend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# por padrão já aponta para http://localhost:8000

streamlit run app.py
```

O app abre automaticamente no navegador (geralmente `http://localhost:8501`).

## Como usar

1. Crie uma conta como **professor** e outra como **aluno** (em abas/navegadores diferentes,
   ou faça logout/login).
2. Como professor: crie um desafio em "Criar Desafio".
3. Como aluno: na "Lista de Desafios", clique em "Ver detalhes" → aba **Inscrição** para se
   inscrever, depois aba **Submissão** para enviar sua resposta.
4. Outros alunos inscritos podem avaliar as submissões dos colegas na aba **Avaliação entre pares**.
5. O professor pode atribuir a **nota oficial** na aba Submissão (ela tem prioridade sobre a
   média da avaliação entre pares no cálculo do ranking).
6. A aba **Ranking** mostra a classificação atualizada do desafio.

## Regras de negócio implementadas

- Papéis distintos: **professor** (cria/edita/remove desafios, atribui nota oficial) e
  **aluno** (inscreve-se, submete, avalia colegas).
- Um aluno não pode se avaliar, nem avaliar a mesma submissão duas vezes.
- Desafios podem ser **individuais** ou **em grupo** (com nome de grupo na inscrição).
- Nota final no ranking = nota do professor (se houver) ou média da avaliação entre pares.
- Autenticação via token JWT (expira em 7 dias), senhas nunca armazenadas em texto puro (bcrypt).

## Próximos módulos

Esta é a base do **Módulo de Desafios**. A mesma arquitetura (FastAPI + Supabase + Streamlit)
pode ser estendida para os módulos de **Mini Provas**, **Batalha de Equipes** e **Quiz Ao Vivo**
descritos no documento original — usando as mesmas tabelas `usuarios` e o mesmo padrão de
autenticação já prontos aqui.
