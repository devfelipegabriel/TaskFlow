# TaskFlow — Atores do Sistema

## 1. Visitante (Guest)

Representa uma pessoa que ainda não está autenticada
na plataforma.

### Responsabilidades

- Realizar cadastro.
- Realizar autenticação.
- Solicitar recuperação de senha.

## 2. Usuário (User)

Representa uma pessoa cadastrada e autenticada
na plataforma.

### Responsabilidades

- Gerenciar tarefas pessoais.
- Personalizar etapas do painel pessoal.
- Criar equipes.
- Aceitar convites de equipes.
- Visualizar as equipes das quais participa.
- Interagir com tarefas coletivas conforme suas permissões.
- Gerenciar seu perfil.

## 3. Administrador de Equipe (Team Administrator)

Representa um usuário responsável pela administração
de uma determinada equipe.

### Responsabilidades

- Gerenciar membros e convites.
- Criar grupos de acesso.
- Configurar permissões.
- Gerenciar etapas do fluxo de trabalho.
- Gerenciar prioridades e tipos de tarefas.
- Transferir a administração da equipe.

## 4. Considerações

- Um usuário pode participar de múltiplas equipes.
- Um usuário pode pertencer a múltiplos grupos de acesso.
- As permissões são específicas de cada equipe.
- Um usuário pode ser administrador de uma equipe
  e colaborador de outra.
- Toda equipe deve possuir pelo menos um administrador.
