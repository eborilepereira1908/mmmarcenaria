# Viagens Externos · Roni Chaves

App web para os vendedores externos registrarem as viagens de trabalho (início, km, check-in e check-out nos clientes, resultado e observações), com acompanhamento do gestor, relatórios do analista e administração pelo TI.

É uma página única (`index.html`) ligada a um banco Firebase (Cloud Firestore, servidor em São Paulo, projeto `viagens-externos`): todos os aparelhos veem os mesmos dados ao vivo. O acesso ao banco é feito com login anônimo do Firebase, e as regras só liberam as coleções `estado`, `viagens` e `auditoria`.

## Versão de demonstração

Todos os dados desta versão são **fictícios**: clientes, CNPJ/CPF, compras e pessoas. Nenhum dado real de clientes ou funcionários está neste repositório.

| Perfil | Usuário | Senha |
|---|---|---|
| Externo | `EXT12` | `demo2026` |
| Gestor | `fernando.lima` | `demo2026` |
| Analista | `juliana.rocha` | `demo2026` |
| TI | `admin` | `demo2026` |

Todos usam a mesma senha padrão (`demo2026`), sem troca obrigatória. No primeiro acesso o app pede o aceite do termo de uso e privacidade.

## LGPD e proteções

- Termo de uso e aviso de privacidade no primeiro acesso, com o aceite (versão, data e hora) gravado na auditoria. **O texto é um rascunho e precisa da revisão do jurídico**: os itens entre colchetes (encarregado de dados, regra de jornada, celular próprio) devem ser preenchidos.
- GPS só durante a viagem.
- Aviso para não gravar o cliente sem a concordância dele.
- CPF de cliente pessoa física mascarado para o externo.
- Prazos de guarda configuráveis pelo TI, com descarte automático.
- TI gera a cópia dos dados de uma pessoa (LGPD, art. 18) e apaga os dados pessoais de usuários bloqueados.
- Auditoria só de leitura.
- Correção de km pelo externo guarda o valor original e o motivo.

## Antes de usar com dados reais

Esta versão é um protótipo. Para uso real ela ainda precisa de login seguro (Firebase Authentication por usuário, sem senha padrão), regras do banco por perfil e hospedagem privada. **Não publique dados reais de clientes ou funcionários em um repositório ou site público.**
