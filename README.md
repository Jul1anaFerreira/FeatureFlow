# FeatureFlow — Gestão de Pedidos e Roadmap de Produtos

Aplicação full-stack construída com React, Vite, Express e SQLite. Esta versão evolui a aplicação inicial para suportar empresas com vários produtos, mantendo os dados de cada produto separados.

## Requisitos
- Node.js 22.12 ou superior (recomendado)
- npm

## Instalação e execução no Windows (PowerShell)

1. Extrai o ZIP.
2. Abre a pasta `FeatureFlow` no VS Code.
3. Abre o terminal na raiz do projeto (a pasta que contém este README e `package.json`).
4. Instala as dependências:

```powershell
npm run install:all
```

5. Inicia a aplicação:

```powershell
npm start
```

O comando `npm start` compila o frontend e inicia o servidor Express. Abre **http://localhost:3001**.

Nas próximas execuções, usa novamente `npm start`. Sempre que alterares ficheiros React/CSS, pára o servidor com `Ctrl+C` e volta a executar `npm start` para gerar a nova versão do frontend.

## Primeira utilização

- Para criar uma empresa, escolhe **Criar conta**, preenche os teus dados, indica o nome da empresa e o nome do primeiro produto. O criador fica como **Administrador da empresa** e recebe também a função inicial de Product Manager no primeiro produto.
- Durante o registo, o administrador pode indicar os emails dos membros e atribuir-lhes funções no primeiro produto: Product Owner, Product Manager, Project Manager, Colaborador ou Cliente.
- Os convites ficam associados ao email, produto e função. O membro deve registar-se com exatamente o email convidado e introduzir o código da empresa, disponível na página **Equipa**.
- Ao criar um novo produto, o administrador pode distribuir novamente as responsabilidades. As funções são independentes em cada produto e um membro pode acumular várias funções.
- O seletor na barra lateral muda o produto ativo; Dashboard, Pedidos, Backlog, Roadmap e Relatórios apresentam apenas os dados desse produto.
- O administrador da empresa gere a organização e os convites. As permissões de trabalho são verificadas no backend de acordo com as funções atribuídas ao produto.


## Responsabilidades e permissões

A aplicação separa a administração da organização das funções de cada produto:

- **Administrador da empresa**: permissão de organização atribuída automaticamente a quem cria a empresa. Gere produtos e convites.
- **Product Owner**: avalia pedidos e define prioridades do backlog.
- **Product Manager**: acompanha a visão do produto, requisitos e roadmap; pode criar e gerir User Stories.
- **Project Manager**: acompanha execução, planeamento e estados do projeto; pode criar e gerir User Stories.
- **Colaborador**: consulta User Stories e atualiza o respetivo estado de desenvolvimento.
- **Cliente**: submete pedidos, vota e acompanha funcionalidades.

As cinco funções de produto podem ser atribuídas por email durante a criação da empresa ou de cada produto. O Administrador é uma permissão de gestão da empresa, não uma sexta função de produto. Um utilizador pode acumular funções no mesmo produto ou ter funções diferentes em produtos diferentes. Os convites ficam pendentes até ao registo com o email exato e o código da empresa.

## Conta de demonstração migrada

A base de dados fornecida contém contas e pedidos de demonstração da versão anterior. Esses dados são preservados num espaço de trabalho chamado **FeatureFlow — Espaço de demonstração**, dentro do produto **FeatureFlow**:

- `gestor@featureflow.pt` — `Demo1234!`
- `cliente@featureflow.pt` — `Demo1234!`
- `po@featureflow.pt` — `Demo1234!`
- `dev@featureflow.pt` — `Demo1234!`

As contas novas não recebem estes pedidos de demonstração: cada nova empresa começa com o seu próprio produto vazio. Se já tinhas criado uma conta personalizada na base de dados antiga antes de instalar esta versão, a migração cria um espaço de trabalho próprio para essa conta, em vez de a misturar com os dados de demonstração.

## Funcionalidades incluídas

- Registo, autenticação e sessão com JWT.
- Criação de empresa ou entrada por código de convite.
- Gestão de vários produtos por empresa e seleção do produto ativo.
- Dashboard com métricas e atividade recente do produto selecionado.
- Submissão, pesquisa, filtragem, edição e histórico de versões de pedidos.
- Votação e comentários nos pedidos.
- Priorização por Product Owner/Project Manager e estimativas de impacto e esforço.
- Gestão de estados por Developer/Project Manager.
- Gestão de várias User Stories por pedido, com criação manual, edição, eliminação e critérios de aceitação próprios.
- Geração automática de User Stories como alternativa à criação manual.
- Estados de User Stories (Por fazer, Em desenvolvimento e Concluída), com atualização por colaboradores e responsáveis de gestão.
- Backlog por produto.
- Releases com data prevista e associação de funcionalidades ao roadmap.
- Gestão de membros por produto, convites associados a emails e funções por produto.
- Relatórios e gráficos filtrados pelo produto ativo.
- Migração automática da base de dados antiga para a nova estrutura multiempresa/multiproduto.

## Estrutura

- `frontend/src/App.jsx` — interfaces e navegação React.
- `frontend/src/style.css` — identidade visual e estilos responsivos.
- `frontend/dist/` — gerado automaticamente por `npm start` (não é necessário incluí-lo no ZIP).
- `backend/server.js` — API Express, autenticação, regras de negócio e migrações SQLite.
- `backend/data/featureflow.sqlite` — base de dados local.

## User Stories

- O Product Owner, Product Manager e Project Manager podem criar User Stories manualmente na página **User Stories**, associando cada história a um pedido do produto.
- Um pedido pode ter várias User Stories. A migração remove a antiga restrição de uma história por pedido e preserva as histórias existentes.
- As histórias podem ser editadas ou eliminadas pelas três funções de gestão.
- O Colaborador pode atualizar o estado de uma história; o Cliente pode consultar as histórias.
- A geração automática a partir do detalhe de um pedido continua disponível e cria uma nova história sem substituir as anteriores.

## Verificação da API

Com a aplicação ligada, abre `http://localhost:3001/api/health`. A resposta esperada é `{"ok":true,"name":"FeatureFlow API"}`.

## Notas técnicas e limitações

- A sugestão automática de User Story usa um modelo baseado no título e descrição do pedido; não chama um serviço externo de IA nem requer chave API.
- A base de dados SQLite é local ao computador. Para uma utilização multiutilizador real em produção, recomenda-se migrar para PostgreSQL e configurar backups, HTTPS, um segredo JWT forte e políticas de segurança.
- Cada conta pertence a uma organização. A organização pode conter vários produtos; as funções e permissões de trabalho são atribuídas independentemente em cada produto. O criador da organização é o seu administrador.
- O Jira e os artefactos de engenharia (diagramas, testes académicos, atas SCRUM) continuam a ser geridos pela equipa e não são alterados por esta aplicação.
