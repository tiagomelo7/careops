A01 — Broken Access Control - Exposição de dados por falta de controle de permissões - Vazamento de informações clínicas sensíveis - Paciente acessa registros de outro usuário no CareOps+
A02 — Cryptographic Failures - Dados sem criptografia em trânsito ou repouso - Interceptação de dados médicos - Informações de exames trafegando sem HTTPS no login
A03 — Injection - Entrada mal validada permitindo SQL Injection - Manipulação do banco e perda de integridade - Atacante altera histórico de exames no CareOps+
A04 — Insecure Design - Falta de validação de requisitos de segurança - Funcionalidades críticas vulneráveis desde a origem - Upload de imagens sem validação permitindo malware
A05 — Security Misconfiguration - Configurações padrão/porta aberta/logs expostos - Escalada de privilégios e acesso indevido - Painel administrativo acessível sem autenticação
A06 — Vulnerable and Outdated Components - Uso de dependências com CVEs conhecidos - Exploração remota e indisponibilidade - Versão antiga do FastAPI com falha crítica
A07 — Identification and Authentication Failures - Quebra de mecanismo de login/autorização - Acesso não autorizado a dados de pacientes - Login sem MFA e sem bloqueio após tentativas inválidas
A08 — Software and Data Integrity Failures - Falta de verificação de integridade em updates - Inclusão de código malicioso em produção - Deploy de imagem Docker sem assinatura
A09 — Security Logging and Monitoring Failures - Falta de logs de eventos sensíveis - Ataques sem detecção nem resposta - Tentativas de SQL Injection sem registro no sistema
A10 — SSRF (Server-Side Request Forgery) - Requisições internas controladas pelo atacante - Vazamento de infraestrutura e ataque lateral - Endpoint de imagem baixando URLs externas sem filtro

Técnicas de Teste Relevantes (NIST SP 800-115):

Black-Box Testing
Simula o ataque de um usuário externo, buscando falhas sem conhecer o código. Essencial para avaliar se dados médicos podem ser acessados de fora e se endpoints do CareOps+ estão protegidos contra ataques como SQL Injection ou acessos não autorizados.

 Testes de Análise de Código Estático (SAST)
Analisa o código-fonte antes da execução para identificar falhas logo no início do SDLC. É importante para detectar erros comuns em APIs de saúde, como validação de inputs, má configuração de autenticação e uso incorreto de criptografia.

Testes de Configuração e Hardening da Infraestrutura
Valida se componentes, contêineres e serviços estão configurados com segurança, reduzindo riscos de portas expostas e dependências sem proteção. No CareOps+, garante que o backend e banco não fiquem acessíveis publicamente, protegendo dados clínicos.


