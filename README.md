# Guia-WebCriptografia-notebookLLM

LINK: https://notebooklm.google.com/notebook/e7b960ae-30a5-4a0d-a827-a4aa735490ef?authuser=1


Repositório criado para a entrega do desafio de projeto da DIO, com o objetivo de construir um Caderno Temático no NotebookLM sobre segurança de dados e criptografia no desenvolvimento web.

---

## Contexto e Objetivos

**Assunto de Interesse:** Criptografia Web e Segurança da Informação.

No cenário atual de desenvolvimento de software, garantir a segurança das informações trafegadas e armazenadas é um requisito inegociável. Como estudante de Análise e Desenvolvimento de Sistemas e desenvolvedor focado em tecnologias web (como JavaScript e Node.js), escolhi este tema para aprofundar o entendimento prático sobre como proteger dados sensíveis. O foco deste caderno é explorar os fundamentos e as ferramentas de criptografia disponíveis nativamente nos navegadores e servidores.

**Objetivos de Estudo:**
* Compreender a diferença teórica e prática entre criptografia simétrica, assimétrica e funções de hash.
* Estudar a implementação de segurança em fluxos de autenticação, como a assinatura e validação de tokens (ex: JWT).
* Mapear o uso da `Web Crypto API` no lado do cliente e do módulo `crypto` no lado do servidor.

---

## Curadoria de Fontes

Para garantir que o NotebookLM gerasse respostas com embasamento técnico sólido e atualizado, as seguintes fontes foram selecionadas e inseridas na ferramenta:

1. **MDN Web Docs - Web Crypto API:** Documentação técnica oficial sobre a interface JavaScript para operações criptográficas no navegador.
2. **Node.js Official Documentation - Crypto Module:** Guia de referência sobre as funcionalidades de criptografia integradas ao ambiente de execução backend.
3. **OWASP Cryptographic Storage Cheat Sheet:** Boas práticas e recomendações de segurança da fundação OWASP para o armazenamento de dados sensíveis.
4. **RFC 8446 - The Transport Layer Security (TLS) Protocol Version 1.3:** Documentação oficial do protocolo que define o padrão atual de segurança de transporte na internet.

---

## Engenharia de Prompts e "Cicatrizes"

A interação com a inteligência artificial exigiu ajustes para que as respostas tivessem um viés prático de engenharia de software, fugindo de explicações puramente matemáticas.

** 1 (Prompt Inicial):**
> "Explique a diferença entre criptografia simétrica e assimétrica."

* **Cicatrizes (Troubleshooting):** O retorno da IA foi extremamente acadêmico e abstrato. A explicação focou excessivamente na teoria de chaves públicas e privadas, mas não forneceu exemplos de quando um desenvolvedor web deveria usar cada uma. Faltou contexto arquitetural.

** 2 (Prompt Refinado):**
> "Atuando como um engenheiro de software de uma aplicação web full-stack, explique a diferença entre criptografia simétrica (ex: AES) e assimétrica (ex: RSA). Detalhe em quais cenários práticos de comunicação entre cliente e servidor cada uma deve ser utilizada para otimizar segurança e performance."

* **Resultado Obtido:** A resposta foi muito superior. A IA explicou de forma clara que a criptografia assimétrica é pesada e ideal para o *handshake* inicial e troca segura de chaves, enquanto a criptografia simétrica é mais rápida e, portanto, utilizada para encriptar o volume de dados contínuo após a conexão segura ser estabelecida.

---

## Miniguia de Estudos sobre este NotebookLLM

### Resumo 

* **Hashing vs. Criptografia:** Hashing é uma operação unidirecional que transforma um dado em uma string de tamanho fixo, sendo impossível reverter o processo. É o padrão da indústria para armazenar senhas no banco de dados. Criptografia é bidirecional; o dado é ocultado e pode ser recuperado em sua forma original caso o sistema possua a chave correta.
* **Criptografia Nativa:** A utilização da `Web Crypto API` (front-end) e do módulo `crypto` nativo (back-end em Node.js) é recomendada em detrimento de bibliotecas externas não auditadas, pois oferecem melhor performance e menor risco de vulnerabilidades de terceiros.
* **Segurança em Trânsito:** O protocolo HTTPS, sustentado pelo TLS, cria um túnel criptografado. Ele é responsável por mitigar ataques de interceptação (Man-in-the-Middle), garantindo a integridade e a confidencialidade dos dados entre o navegador do usuário e o servidor da aplicação.

