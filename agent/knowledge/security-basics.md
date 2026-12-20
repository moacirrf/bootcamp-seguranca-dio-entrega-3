# Fundamentos de Segurança da Informação

## Princípios de Segurança

A tríade clássica da segurança da informação (CIA Triad) define os três pilares básicos de proteção:

### Confidencialidade

Garantir que apenas pessoas e sistemas autorizados tenham acesso à informação.

- **Exemplos de controle:** autenticação, autorização, criptografia em trânsito (TLS/HTTPS) e em repouso.

### Integridade

Garantir que informações não sejam alteradas, corrompidas ou excluídas indevidamente.

- **Exemplos de controle:** hashes criptográficos, assinaturas digitais, validação de entrada e logs de auditoria.

### Disponibilidade

Garantir que sistemas e dados continuem funcionando e acessíveis quando necessários.

- **Exemplos de controle:** backups testados, redundância, monitoramento e proteção contra negação de serviço (rate-limiting).

### Princípios complementares

- **Autenticidade:** confirmar que uma identidade, mensagem ou origem é realmente quem diz ser.
- **Não repúdio:** garantir que uma ação realizada não possa ser negada posteriormente (ex.: logs íntegros e assinaturas digitais).

## Boas práticas

- **Menos privilégio (Least Privilege):** conceda a usuários, serviços e processos apenas as permissões mínimas necessárias.
- **Defesa em profundidade:** combine múltiplas camadas de controle (rede, aplicação, banco de dados e monitoramento) em vez de depender de uma única barreira.
- **Validação e parametrização de entrada:** nunca confie em dados vindos do usuário; use queries parametrizadas para evitar SQL Injection e escape de saída para evitar XSS.
- **Senhas e segredos protegidos:** nunca armazene senhas em texto puro — use hash seguro com salt (`argon2`, `bcrypt` ou `scrypt`). Nunca versione chaves, tokens ou arquivos `.env` no código.
- **Tratamento seguro de erros:** não exponha stack traces, queries SQL ou detalhes internos para o usuário final; registre os detalhes apenas em logs internos protegidos.
- **Manter dependências atualizadas:** atualize bibliotecas, frameworks e imagens de container para corrigir vulnerabilidades conhecidas (`CVE`).

## Referências para classificação

Ao analisar falhas de segurança, utilize padrões oficiais para nomear e categorizar o problema:

- **CWE (Common Weakness Enumeration):** cataloga o tipo de fraqueza no código ou arquitetura (ex.: `CWE-89` SQL Injection, `CWE-79` XSS).
- **CVE (Common Vulnerabilities and Exposures):** identifica vulnerabilidades públicas específicas em produtos e bibliotecas.
- **OWASP Top 10:** lista as categorias de risco mais críticas em aplicações web.
- **MITRE ATT&CK:** mapeia táticas e técnicas usadas por atacantes (ex.: `T1190` Exploit Public-Facing Application).
