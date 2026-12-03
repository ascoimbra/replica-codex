# Descoberta e planejamento

## Recon

- Identifique público, tarefas principais, papéis e o recorte solicitado. Comece pela documentação, tutoriais, páginas públicas e materiais fornecidos. Registre o link ou o arquivo de origem.
- Mapeie cada jornada com ponto de entrada, decisões, telas, ações, estados de erro e resultado. Registre variações de papel ou dispositivo que alterem o fluxo. Marque como inferidos os objetos e relacionamentos deduzidos a partir da interface.
- Priorize as funções por valor para o usuário e dependências. Registre capacidades que dependem de licenças, catálogo, rede de parceiros ou infraestrutura proprietária e indique o efeito disso no escopo. Deixe explícitas as lacunas que podem mudar a estimativa.
- Para trabalhos que continuem no repositório, use `replica/recon.md` e o inventário definido em `SKILL.md`.

## Architect

- Leia o inventário e inspecione o projeto existente. Aproveite a stack atual quando ela atender aos requisitos. Oriente mudanças de stack pelas dependências reais, pelos custos e pela manutenção.
- Defina entidades e limites de acesso, contratos entre cliente e servidor, estados e invariantes de dados. Para operações críticas, indique como lidar com falhas, concorrência, repetição de solicitações e migrações.
- Planeje a primeira jornada completa e a ordem das próximas entregas. Relacione as decisões de arquitetura a riscos concretos do produto. Registre decisões duráveis em `replica/architecture.md` quando o trabalho exigir continuidade.

## Design

- Traduza as necessidades do fluxo em navegação, hierarquia, estados de interface e componentes reutilizáveis. Crie identidade própria e use os recursos que o usuário pode reutilizar.
- Defina tokens de cor, tipografia, espaçamento e foco conforme o projeto. Especifique layouts responsivos, navegação por teclado, contraste e estados de carregamento, vazio, erro e sucesso quando aplicáveis.
- Reuse os componentes e tokens existentes ou implemente os primitivos que serão usados na primeira jornada. Registre decisões compartilhadas em `replica/design.md` se precisarem orientar outras entregas.
