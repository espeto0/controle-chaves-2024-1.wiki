# 1 introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![Diagrama aula1 drawio (1)](https://github.com/espeto0/controle-chaves-2024-1/assets/163913976/b37be0b2-a873-4898-8fd5-2c61500d79eb)

# 2.1 Atores de Casos de Uso
|Ator|Descrição|
|----|---------|
|Usuario|É o perfil comum de acesso ao sistema: alunos e tercerizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilante| Perfil responsavel por gerenciar posse das chaves.|
# 2.2 DiscriçõesCasos de uso
Caso de Uso | Descrição
-- | --
solicitar autorização| o usuario pede autorização para o servidor para obter a posse de chave .
consultar a posso das chaves | visualizar a posse das chaves.
cadastrar a posse das chaves| informar quem com quem estar com a chave.
retirar a posse das chaves | cadastrar a posse das chaves.
transferir a posse das chaves |transferir aposse das chaves para outra pessoa.
autorizar a posse das chaves |autorizar a solicitação da posse das chaves  .
mantar a chave|criar,alterar ou deletar chaves .

#3. Visão logica
## 3.1 Classes
![chaves drawio](https://github.com/user-attachments/assets/4b5be7dc-c875-45e8-b22b-bcf213ec4b86)


## 3.2 Colaboração entre Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

### 3.2.1 Cartão CRC
![Captura de tela de 2024-08-20 16-12-13](https://github.com/user-attachments/assets/556edc79-e581-4ef3-b62e-8c4f04e827d7)

### 3.2.2 Lógica das Responsabilidades
**class**: posse

**Responsabilidade**: cadastrar( ) - Cadastrar  a posse de uma chave para um usuário. 
- Verificar se o usuário(matrícula) existe.
- Criar objeto usuário.
- Verificar se o chave(codígo) existe.
- Criar objeto chave.
- Verificar se a chave  está disponivel.
- Verificar se o usuário autorização.
- Validar usuário com senha. 
- Add data de entregada da chave.
- Mudar a chave para indisponivel.

**Responsabilidade**: devolver( ) - Retirar  a posse de uma chave para um usuário.
- Verificar se a chave(código) existe.
- Add data de devolução da chave.
- Mudar chave para disponível.
 
**Responsabilidade**: pesquisar( ) - Pesquisar a posse de uma chave.
- Se uma chave for informada, Verificar se a chave existe.
- Exibir os dados do usuário que está com a chave.
- Caso contrário, se um usuário for informado, verificar se o usuário existe. 
- Exibir os dados da chave que está na posse do usuário.

**Responsabilidade**: emAberto( ) - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Retornar as posses que estão em aberto. 

**Responsabilidade**: notificacão( ) - Gerar notificações para todos os usuários que não devolveram as chaves.
- Verifique se a data de devolução das chaves já passou. Se sim, esses usuários devem ser  na notificados.
- Manter um registro das notificações enviadas, incluindo a data e hora do envio.
- Monitorar as respostas e atualizar os status das chaves devolvidas. 

**Responsabilidade**: transferir( ) -transferir aposse de uma chave para outro usuário.
- Confirmar a identidade do usuário atual e do novo usuário para garantir que a transferência está sendo feita para a pessoa correta.
- Solicitar o telefone do novo usuário para entrar em contato.



