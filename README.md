# Sistema de Metodologias Ativas — Módulo de Desafios

Sistema completo com:
- **Backend:** Python + FastAPI
- **Banco de dados:** Supabase (Postgres)
- **Frontend:** Streamlit

## Estrutura do projeto

```
sistema-desafios/
├── backend/
│   ├── main.py                     # ponto de entrada da API
│   ├── database.py                 # conexão com o Supabase
│   ├── security.py                 # hash de senha + JWT
│   ├── models.py                   # schemas Pydantic
│   ├── schema.sql                  # tabelas do módulo de Desafios
│   ├── schema_mini_provas.sql      # tabelas do módulo de Mini Provas
│   ├── schema_batalha_equipes.sql  # tabelas do módulo de Batalha de Equipes
│   ├── routers/
│   │   ├── auth.py              # cadastro/login
│   │   ├── desafios.py          # módulo de desafios
│   │   ├── mini_provas.py       # módulo de mini provas
│   │   └── batalha_equipes.py   # módulo de batalha de equipes
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── app.py              # aplicativo Streamlit (todas as telas)
    ├── api_client.py       # chamadas HTTP para o backend
    ├── requirements.txt
    └── .env.example
```

## 1. Configurar o Supabase

1. Crie um projeto em https://app.supabase.com (grátis).
2. Vá em **SQL Editor** e cole o conteúdo de `backend/schema.sql`. Execute.
   Isso cria as tabelas: `usuarios`, `desafios`, `inscricoes`, `submissoes`, `avaliacoes`.
3. Cole também o conteúdo de `backend/schema_mini_provas.sql` e execute (roda depois do schema.sql,
   pois reaproveita a tabela `usuarios`). Cria: `questoes`, `mini_provas`, `mini_prova_tentativas`,
   `mini_prova_tentativa_questoes`.
4. Cole o conteúdo de `backend/schema_batalha_equipes.sql` e execute. Cria: `temporadas`,
   `temporada_inscricoes`, `equipes`, `equipe_membros`, `pontos_equipe`, `missoes_bonus`,
   `missao_conclusoes`, `recompensas`, `recompensa_resgates`.
5. Vá em **Project Settings > Database > Connection string > URI** e copie a string de conexão.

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

## Módulo de Mini Provas — como usar

1. Como **professor**, vá em "Banco de Questões" e cadastre questões de múltipla escolha
   (disciplina, assunto, dificuldade, 4 alternativas e a correta).
2. Ainda em "Banco de Questões", role até "Criar mini prova": defina disciplina/assunto/dificuldade
   (usados como filtro do sorteio), quantidade de questões e tempo por questão.
3. Como **aluno**, vá em "Mini Provas", clique em "Iniciar mini prova". O sistema sorteia
   aleatoriamente as questões conforme os filtros definidos (cada aluno recebe uma combinação
   diferente) e as apresenta uma de cada vez, com correção automática imediata a cada resposta.
4. Ao final, a pontuação (0 a 10) é calculada automaticamente e fica salva no histórico.
5. Em "Meu Histórico (Mini Provas)" o aluno acompanha evolução, acertos e tempo de resposta.
6. O professor pode ver o "ranking" de qualquer mini prova na tela de listagem.

## Módulo de Batalha de Equipes — como usar

1. Como **professor**, em "Batalha de Equipes" crie uma **temporada** (nome + período).
2. Como **aluno**, inscreva-se na temporada ativa (expansor "Inscrever-se em uma temporada").
3. O professor pode **criar equipes manualmente** (nome) ou **gerar automaticamente**
   (informando a quantidade de equipes — o sistema distribui aleatoriamente os alunos
   inscritos que ainda não têm equipe).
4. Alunos sem equipe podem entrar em uma equipe existente na aba "Equipes".
5. O professor lança pontos manualmente por **participação, colaboração**, etc., e pode
   integrar pontos de **desafios** e **mini provas** usando a mesma origem no lançamento.
6. Na aba "Missões Bônus", o professor cria missões extras e aprova sua conclusão por
   equipe, creditando pontos automaticamente.
7. Na aba "Recompensas", o professor cadastra vantagens com um custo em pontos e uma
   quantidade limitada; ele registra o resgate para a equipe que acumulou saldo suficiente.
8. A aba "Ranking" mostra a classificação das equipes em tempo real (soma de todos os
   pontos lançados na temporada).

## Regras de negócio implementadas

- Papéis distintos: **professor** (cria/edita/remove desafios, atribui nota oficial) e
  **aluno** (inscreve-se, submete, avalia colegas).
- Um aluno não pode se avaliar, nem avaliar a mesma submissão duas vezes.
- Desafios podem ser **individuais** ou **em grupo** (com nome de grupo na inscrição).
- Nota final no ranking = nota do professor (se houver) ou média da avaliação entre pares.
- Autenticação via token JWT (expira em 7 dias), senhas nunca armazenadas em texto puro (bcrypt).
- Um aluno só pode pertencer a **uma equipe por temporada**.
- Pontuação da equipe é um livro-razão (`pontos_equipe`): cada lançamento fica registrado com
  origem e autor, permitindo auditoria e ranking em tempo real.
- Saldo disponível de uma equipe = total de pontos ganhos − total gasto em recompensas resgatadas.
- Uma equipe só pode ter uma missão bônus aprovada uma única vez (evita pontuação duplicada).

## Próximos módulos

Os módulos de **Desafios**, **Mini Provas** e **Batalha de Equipes** já estão implementados.
A mesma arquitetura (FastAPI + Supabase + Streamlit) pode ser estendida para o módulo de
**Quiz Ao Vivo** descrito no documento original — usando as mesmas tabelas `usuarios` e o
mesmo padrão de autenticação já prontos aqui.
