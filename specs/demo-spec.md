# Spec 001: Autenticação de Usuários

## 🎯 Objetivo de Negócio (O Quê e Por Quê)

Permitir que o usuário crie uma conta e acesse o sistema de forma segura, garantindo que ele tenha um espaço personalizado para salvar seus dados.

## 👤 Comportamento do Usuário (Funcionalidades)

- O usuário deve conseguir se cadastrar usando E-mail e Senha.
- Se o e-mail já existir, o sistema deve avisar de forma clara.
- Após o login bem-sucedido, o usuário deve ser redirecionado para o painel principal (Dashboard).
- O usuário deve conseguir sair da conta (Logout) a qualquer momento.

## 🚦 Critérios de Aceite (Como saber que está pronto?)

- [ ] Formulário valida se o e-mail tem formato válido.
- [ ] Senha exige no mínimo 6 caracteres.
- [ ] Mensagem de erro aparece se a senha estiver incorreta.
- [ ] Estado de carregamento (loading) visível no botão durante a requisição.
