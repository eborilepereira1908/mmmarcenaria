# Viagens Externos · Roni Chaves

App web para os vendedores externos registrarem as viagens de trabalho (início, check-in e check-out nos clientes, resultado e observações), com acompanhamento do gestor, relatórios do analista e administração pelo TI.

É uma página única (`index.html`) ligada a um banco Firebase (Cloud Firestore, servidor em São Paulo, projeto `viagens-externos`): todos os aparelhos veem os mesmos dados ao vivo. O login é feito pelo Firebase Authentication (e-mail e senha por usuário; a senha não fica nos dados do app) e o banco só abre para contas com acesso ativo na coleção `perfis`. Só o perfil TI cria, bloqueia e gera senha provisória.

## Versão de demonstração

Todos os dados desta versão são **fictícios**: clientes, CNPJ/CPF, compras, campanhas e lançamentos. Nenhum dado real de clientes ou funcionários está neste repositório.

O app começa só com o administrador (perfil TI). Os outros usuários são criados por ele em Usuários > Novo usuário.

Cada pessoa tem a própria senha. O TI gera uma senha provisória (Usuários > pessoa > Redefinir senha) e a pessoa troca no primeiro acesso; depois o app pede o aceite do termo de uso e privacidade.

## LGPD e proteções

- Termo de uso e aviso de privacidade no primeiro acesso, com o aceite (versão, data e hora) gravado na auditoria. **O texto é um rascunho e precisa da revisão do jurídico**: os itens entre colchetes (encarregado de dados, regra de jornada, celular próprio) devem ser preenchidos.
- GPS só durante a viagem.
- Aviso para não gravar o cliente sem a concordância dele.
- CPF de cliente pessoa física mascarado para o externo.
- Prazos de guarda configuráveis pelo TI, com descarte automático.
- TI gera a cópia dos dados de uma pessoa (LGPD, art. 18) e apaga os dados pessoais de usuários bloqueados.
- Auditoria só de leitura.
- O áudio só vai para a IA do Google quando a pessoa toca em "Resumir áudio", e quem gravou precisa conferir o resumo antes de usar.

## Antes de usar com dados reais

Esta versão é um protótipo. Para uso real ainda faltam regras do banco por perfil (hoje todo usuário ativo lê os dados de todos) e hospedagem privada. **Não publique dados reais de clientes ou funcionários em um repositório ou site público.**
