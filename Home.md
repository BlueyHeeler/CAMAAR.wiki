# Wiki - CAMAAR

## Informações do Grupo
- **Integrantes**:
  - João Pedro Felicio Pereira - 202065897
  - Erick Hideki Taira - 222011525
  - Davi de Araujo Garcez Bueno - 211060586
  - Guilherme de Melo Carozo - 211020885

- **Projeto**: CAMAAR
- **Escopo**: Sistema de gerenciamento acadêmico para auxiliar professores e alunos no acompanhamento de atividades e avaliações.

---

## Organização do Time
- **Scrum Master**: Davi de Araujo Garcez Bueno
- **Product Owner**: Erick Hideki Taira

---

## Funcionalidades Desenvolvidas
### Funcionalidade 1: [Login]
- **Descrição**: Permite que o usuário faça login no sistema para acessar suas funcionalidades específicas, como PARTICIPANTE ou ADMINISTRADOR.
- **Regras de Negócio**:
  - O sistema deve validar o email e a senha do usuário.
  - O login deve redirecionar para a página inicial.
  - Usuários com perfil PARTICIPANTE não devem ver o botão "Gerenciamento".
  - Usuários com perfil ADMINISTRADOR devem ter acesso ao botão "Gerenciamento".
  - Caso o login falhe, o sistema deve exibir a mensagem de erro "Invalid email or password".
- **Responsável**: Erick Hideki Taira
- **Status**: Feito

### Funcionalidade 2: [Homepage_admin]
- **Descrição**: Permite que o usuário com perfil de ADMINISTRADOR visualize a página inicial e gerencie dados.
- **Regras de Negócio**:
  - O botão "Gerenciamento" deve redirecionar para a página gerenciamento_page.
  - Deve ser possível interagir com os botões: "Importar Dados", "Editar Template", "Enviar Forms" e "Resultados".
  - Caso o botão "Gerenciamento" não seja exibido, o sistema está em estado inválido.
- **Responsável**: Erick Hideki Taira
- **Status**: Feito

### Funcionalidade 3: [Create_template]
- **Descrição**: Permite que o administrador crie templates para melhor gerenciar os modelos do sistema.
- **Regras de Negócio**:
  - O botão "+" deve redirecionar para a página de criação de template.
  - O campo "Nome" e o campo "Texto" são obrigatórios.
  - Caso os campos obrigatórios não sejam preenchidos, o sistema deve exibir a mensagem de erro "Fill in the fields".
  - Após a criação bem-sucedida, o novo template deve ser exibido na página de templates.
- **Responsável**: Guilherme de Melo Carozo
- **Status**: Feito

### Funcionalidade 4: [Homepage_estudante]
- **Descrição**: Permite que o usuário com perfil de PARTICIPANTE visualize a página inicial e gerencie sua conta e avaliações de cursos.
- **Regras de Negócio**:
  - O usuário deve conseguir acessar a página de perfil clicando em seu avatar.
  - Deve ser possível alterar a foto de perfil.
  - O usuário deve conseguir selecionar um curso específico e responder ao formulário de avaliação.
  - O formulário de avaliação deve ser enviado corretamente após o preenchimento.
- **Responsável**: Davi de Araujo Garcez Bueno
- **Status**: Feito

### Funcionalidade 5: [Register]
- **Descrição**: Permite que visitantes do sistema criem uma conta para acessar suas funcionalidades como um usuário do sistema.
- **Regras de Negócio**:
  - O formulário de registro deve aceitar dados válidos e exibir a mensagem "Registration successful!" após o registro bem-sucedido.
  - Deve verificar se o email já está cadastrado no sistema e, em caso afirmativo, exibir a mensagem de erro "Email is already taken".
  - Caso o registro falhe devido ao e-mail já estar em uso, o formulário deve permanecer preenchido, permitindo que o usuário corrija os dados sem perder o que foi inserido.
  - O usuário deve ser redirecionado para a página inicial após o registro bem-sucedido.
- **Responsável**: João Pedro Felicio Pereira
- **Status**: Feito

### Funcionalidade 6: [Release_forms_admin]
- **Descrição**: Permite que administradores liberem formulários criados para turmas específicas.
- **Regras de Negócio**:
  - O botão "Enviar Formulários" deve redirecionar para a página forms_page.
  - A página deve exibir templates criados sem turmas associadas.
  - O administrador deve conseguir selecionar uma turma específica para associar ao formulário.
  - Caso o formulário não seja associado corretamente, o sistema deve notificar o erro.
  - A página deve carregar corretamente; falhas no carregamento ou na funcionalidade são estados inválidos.
- **Responsável**: Erick Hideki Taira
- **Status**: Feito


---

## Política de Branching
O grupo utilizou a seguinte política de branching para organizar o repositório:
1. Cada sprint possui sua própria branch com o nome: `sprint-<número>-<pequena descrição da sprint>`.
2. As alterações são realizadas em branches específicas para cada sprint.
3. Após a conclusão da sprint, a branch correspondente não é alterada.

---

## Pontuação das Histórias de Usuário
As histórias de usuário foram pontuadas utilizando a métrica de esforço estimado:
- Feature 1 Login: 3 pontos
- Feature 2 Homepage_admin: 4 pontos
- Feature 3 Create template: 5 pontos
- Feature 4 Homepage_part: 4 pontos
- Feature 5 Register: 3 pontos
- Feature 6 Release forms admins: 6 pontos

### Velocity
Com base na pontuação das histórias, a velocidade do grupo na Sprint 1 foi 25 de pontos**.

---

## Sprint-3 (Final)
### Entregas e Responsabilidades
1. **Desenvolvimento de Features que estavam faltando**
    - Responsável: Erick Hideki Taira
    - Implementação de funcionalidades adicionais
    - Melhorias na interface do usuário

2. **Testes e Cobertura**
    - Responsável: Davi de Araujo Garcez Bueno
    - Implementação de testes Rspec
    - Garantia de cobertura de código

3. **Infraestrutura e Ferramentas**
    - Responsável: João Pedro Felicio Pereira
    - Criação e manutenção do Makefile
    - Configuração do ambiente de desenvolvimento

4. **Refatoração**
    - Responsável: Erick Hideki Taira
    - Refatoração das controllers
    - Melhorias na qualidade de código

5. **Documentação**
    - Responsável: Erick Hideki Taira
    - Comentários nos métodos da controladora para documentação automática e criação do relatorio_final.pdf
    - Melhorias na documentação

6. **Teste Cucumber**
    - Responsável: Erick Hideki Taira
    - Melhoria dos teste Cucumber
    - Melhorias nos testes

### Documentação
Para informações mais detalhadas consulte o documento `relatorio_final.pdf`.

## Links Importantes
- [Repositório no Github](https://github.com/BlueyHeeler/CAMAAR)


---

## Referências
- [Guia de Markdown](https://guides.github.com/features/mastering-markdown/)
- [Repositório principal no github](https://github.com/EngSwCIC/CAMAAR)