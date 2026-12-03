# Implementação e verificação

## Build

- Leia as regras do repositório e localize os fluxos, componentes e testes existentes. Se a base estiver vazia, monte apenas a estrutura necessária para a primeira entrega.
- Implemente primeiro uma jornada inteira, desde o ponto de entrada até o resultado, e verifique-a pela interface normal. Depois avance pelas funções prioritárias. Cubra navegação, permissões e os estados previstos no design.
- Atualize o inventário com evidência verificável. Diferencie telas demonstrativas de funções com persistência e integrações reais.

## Backend

- Implemente o que o escopo exigir. Use as integrações oficiais dos serviços e as convenções do projeto para configuração, validação e tratamento de erros. Exercite integrações externas em ambiente de teste quando possível.
- Valide permissões no servidor para recursos por usuário ou organização. Quando aplicável, cuide de integridade dos dados, idempotência, concorrência, verificação de webhooks e repetição segura de tarefas.

## Test

- Derive cenários das jornadas e dos critérios de aceitação. Use os testes do projeto e teste pela interface os pontos que exigirem verificação visual ou interação real. Cubra, conforme o risco, sucesso, estados vazios, falhas, permissões, entradas inválidas, repetição e recuperação.
- Teste o aplicativo do usuário em ambiente autorizado, com contas e dados de teste quando necessário. Registre passos, resultado esperado, resultado observado e evidência para cada falha. Corrija falhas dentro do escopo e repita as verificações afetadas.
- Se o trabalho exigir continuidade, registre em `replica/test.md` o que passou, o que falhou e o que ficou sem execução.

## Diff

- Compare resultados funcionais, regras de negócio, estados e acessibilidade. Use as evidências da referência e os resultados reais da implementação. Destaque as funções essenciais que ficaram incompletas e as diferenças que afetam tarefas do usuário.
- Quando pedirem uma pontuação, use pesos 3, 2 e 1 para `must`, `should` e `could`. Conte `done` como 1, `partial` como 0,5 e `pending` como 0. Exclua itens `out-of-scope` e melhorias próprias. Calcule a soma ponderada dividida pela soma dos pesos, explique o recorte e indique quando faltarem dados para calcular.
- Fale de hierarquia, clareza visual e consistência da alternativa quando forem parte do pedido. Se houver várias rodadas de revisão, mantenha a comparação atualizada em `replica/diff.md`.
