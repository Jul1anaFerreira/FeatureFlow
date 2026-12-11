# Alterações — adesão por código e funções por produto

- O registo de empresa já não pede emails nem distribui funções antecipadamente.
- Depois de criar a empresa, é apresentado o código único de adesão e um botão para o copiar.
- Um novo utilizador pode registar-se com o código da empresa, sem convite individual pendente.
- A adesão associa o membro aos produtos atuais sem atribuir funções.
- O administrador atribui uma ou várias funções na página Equipa do produto selecionado.
- A criação de novos produtos associa os membros existentes ao produto, inicialmente sem funções, e atribui Product Manager ao criador.
- As funções são guardadas por produto; a permissão de Administrador continua a ser ao nível da empresa.


## Teste de User Stories (versão atualizada)

1. Inicia sessão com um utilizador Product Owner, Product Manager ou Project Manager.
2. Abre **User Stories** e seleciona **Criar User Story**.
3. Associa a história a um pedido existente e preenche os campos Como, Quero, Para e os critérios de aceitação.
4. Guarda e confirma que a nova história aparece na lista.
5. Cria uma segunda história associada ao mesmo pedido e confirma que ambas permanecem visíveis.
6. Edita uma história e confirma que as alterações ficam guardadas.
7. Altera o estado de uma história para Em desenvolvimento ou Concluída.
8. Inicia sessão como Colaborador: deve conseguir consultar as histórias e atualizar o estado, mas não criar, editar o texto ou eliminar histórias.
9. Inicia sessão como Cliente: deve conseguir consultar as histórias, sem controlos de criação/edição/eliminação.
10. Confirma que a geração automática a partir do detalhe de um pedido acrescenta uma história sem substituir as existentes.
