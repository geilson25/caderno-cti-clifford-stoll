# Caderno Temático: Metodologia de Cyber Threat Intelligence de Clifford Stoll

**Autor:** Geilson Silva | CTI Researcher at CISSA/CESAR/Embrapii  
**Plataforma de estudo:** NotebookLM  
**Desafio:** DIO – Criando um Caderno Temático com curadoria de IA

> *“Um astrônomo transformado em detetive rastreia um intruso alemão em nossas redes militares, que explorou falhas de segurança no sistema operacional e vasculhou bancos de dados sensíveis. Seria espionagem?" — Clifford Stoll, 1988

---

## Contexto e Objetivos

Este caderno temático consolida um estudo aprofundado sobre a **metodologia pioneira de Clifford Stoll** em *Cyber Threat Intelligence* (CTI). A investigação de Stoll, iniciada por uma **discrepância de 75 centavos** em logs de computador no Lawrence Berkeley National Laboratory (1986), é reconhecida como o primeiro caso documentado de *threat hunting* e o precursor dos *honeypots* modernos.

**Objetivos do estudo:**
- Compreender a abordagem científica e investigativa de Stoll aplicada à segurança de redes.
- Mapear técnicas históricas para frameworks modernos (MITRE ATT&CK, IoCs, Deception).
- Extrair lições atemporais para analistas de CTI e resposta a incidentes.
- Documentar o processo de engenharia de prompts e “cicatrizes” de aprendizado no uso do NotebookLM.

---

## Curadoria de Fontes (6 Fontes Analisadas no NotebookLM)

Todas as fontes foram carregadas e analisadas no NotebookLM. Elas formam a base de conhecimento sobre o caso e sua relevância moderna.

| # | Tipo | Título/Fonte | Descrição / Link |
|---|------|--------------|-------------------|
| 1 | Artigo científico | *Stalking the Wily Hacker* (Stoll, C., 1988) | Relato técnico original da investigação, publicado na *Communications of the ACM*. |
| 2 | Livro | *The Cuckoo's Egg* (Stoll, C., 1989) | Relato em primeira pessoa, detalhando aspectos técnicos, burocráticos e humanos. |
| 3 | Análise moderna | *Threat Intel Book Club: The Cuckoo's Egg wrap-up* (Rapid7 Blog) | Destaque sobre métodos de Stoll que permanecem relevantes. |
| 4 | Palestra | SANS CTI Summit Keynote – "(Still) Stalking the Wily Hacker" (2017) | Reflexão de Stoll sobre o caso 30 anos depois, enfatizando curiosidade e análise de logs. |
| 5 | Documentário | *The KGB, The Computer, and Me* (NOVA/PBS, 1990) | Dramatização dos eventos e técnicas de rastreamento. |
| 6 | Podcast | Malicious Life – Episode 14: "Deception" | Explora o conceito de *deception* usando o caso de Stoll como exemplo de honeypot primitivo. |

*(Links para acesso podem ser limitados por direitos autorais, mas as referências completas estão fornecidas. Arquivos complementares estão na pasta `/fontes` deste repositório quando permitido.)*

---

## Engenharia de Prompts e “Cicatrizes” no NotebookLM

Aqui estão registradas as principais interações com o NotebookLM, os problemas encontrados e como a engenharia de prompts refinou os resultados. As respostas abaixo são **transcrições reais** geradas pela IA.

### Prompt 1 – Contextualização e o gatilho da investigação

**Prompt original:**  
`"Resuma o caso de Clifford Stoll e explique por que ele é importante para a CTI moderna."`

**Resposta obtida (real):**  
> O caso de Clifford Stoll é amplamente reconhecido como a gênese da Inteligência de Ameaças Cibernéticas (CTI) e da perícia forense digital moderna. O que começou como uma investigação técnica trivial evoluiu para a descoberta da primeira campanha documentada de espionagem cibernética estatal.  
> **Resumo do Caso (1986-1987):**  
> O incidente teve início em agosto de 1986, no Lawrence Berkeley National Laboratory (LBNL), quando Clifford Stoll foi encarregado de investigar uma discrepância contábil de apenas 75 centavos. Stoll calculou que o erro correspondia a exatamente nove segundos de processamento não faturado de um usuário clandestino sob a alcunha de "Hunter".  
> Em vez de simplesmente deletar a conta, Stoll adotou uma postura científica de monitoramento. Ele descobriu que o invasor explorava uma vulnerabilidade de "dia zero" no módulo movemail do GNU Emacs para obter privilégios de superusuário (root). Utilizando métodos artesanais, como a instalação de 50 impressoras matriciais para registrar cada comando digitado pelo hacker e sistemas de alerta sonoro (beepers), Stoll vigiou o invasor por dez meses.  
> A investigação revelou que o hacker utilizava o LBNL como ponte para infiltrar-se em cerca de 450 computadores militares e bases de dados da MILNET, buscando informações sobre armas nucleares e a Iniciativa de Defesa Estratégica (SDI). O invasor foi identificado como Markus Hess, operando de Hannover, na Alemanha Ocidental, e vendendo os dados roubados à KGB soviética.  
> **Por que o caso é importante para a CTI Moderna?**  
> - Pioneirismo em Engodo (Deception): Stoll criou o primeiro honeypot documentado, a "Operation Showerhead".  
> - Validação e Atribuição: O uso de honeytokens (como endereços postais fictícios) permitiu a confirmação irrefutável da ameaça.  
> - Metodologia Científica e Documentação: Stoll provou que "se não foi documentado, não aconteceu".  
> - Cooperação Internacional e Multijurisdicional: União de universidades, empresas de telecomunicações, FBI, CIA, NSA.  
> - Fim da Confiança Implícita: Antecipou os conceitos de Zero Trust.

**Cicatriz e ajuste:**  
A resposta original (acima) foi excelente, mas **não destacava o cálculo exato dos 75 centavos como um IoC matemático**. Refinei o prompt para forçar essa conexão.

**Prompt refinado:**  
`"Comece explicando como um erro de 75 centavos na contabilidade de uso da CPU levou à descoberta de uma intrusão, estabelecendo o que hoje chamamos de IoC. Depois, explique a importância do caso."`

**Resposta obtida (real – trecho):**  
> A descoberta da intrusão no LBNL em 1986 foi iniciada por uma discrepância contábil de apenas 75 centavos. Stoll calculou que o desvio correspondia exatamente a nove segundos de processamento não faturado:  
> **Custo = (US$300 / 3600 segundos) × 9 segundos = US$0,75**.  
> Este desvio contábil e o nome de usuário anômalo "Hunter" foram o primeiro IoC isolado, servindo como a "ponta do novelo" para rastrear a atividade maliciosa.

**Resultado:** Conexão direta entre a anomalia financeira e o conceito moderno de IoC – excelente para o aprendizado.

---

### Prompt 2 – Mapeamento técnico (MITRE ATT&CK)

**Prompt original:**  
`"Mapeie as ações do invasor Markus Hess para o framework MITRE ATT&CK."`

**Resposta obtida (real – resumo):**  
O NotebookLM gerou um mapeamento completo com 10 táticas, incluindo:  
- **Initial Access (T1078.001):** Contas padrão e credenciais válidas.  
- **Privilege Escalation (T1068):** Exploração do movemail e substituição do atrun.  
- **Defense Evasion (T1070):** Limpeza de logs e mascaramento de arquivos.  
- **Exfiltration (T1048):** Transferência via protocolo Kermit.  

(Resposta completa foi de alta qualidade, sem erros técnicos graves.)

**Cicatriz e ajuste:**  
Nenhum erro significativo – o modelo já estava bem fundamentado pelas fontes. Apenas refinei para focar especificamente na escalada de privilégio.

**Prompt refinado:**  
`"Baseado no artigo 'Stalking the Wily Hacker' (1988), descreva a técnica de escalada de privilégio usada (explorando o programa movemail) e mapeie para a tática TA0004 (Privilege Escalation) do MITRE ATT&CK."`

**Resposta obtida (real – trecho):**  
> **Descrição da técnica:**  
> O utilitário movemail do GNU Emacs estava instalado com permissão setuid root. O invasor usou uma falha de verificação para mover um script malicioso para o diretório do sistema, renomeando-o como "atrun". Quando o sistema executava o falso atrun a cada cinco minutos com privilégios de root, o código do invasor era executado com autoridade total.  
> **Mapeamento MITRE ATT&CK:**  
> - Tática: Privilege Escalation (TA0004)  
> - Técnica: Exploitation for Privilege Escalation (T1068)  
> - Mitigação contemporânea: Aplicação de patches, RBAC, EDR.

**Resultado:** Mapeamento técnico preciso e referenciado.

---

### Prompt 3 – Criação de glossário focado

**Prompt original:**  
`"Crie um glossário de Cyber Threat Intelligence a partir das fontes."`

**Resposta obtida (real):**  
O NotebookLM gerou um glossário extenso com termos modernos (APT, Cyber Kill Chain, DNAT, etc.), mas muitos não apareciam diretamente no caso Stoll (ex: DNAT, Canary Token). A resposta foi boa para CTI geral, mas **não restrita ao material de origem**.

**Cicatriz e ajuste:**  
Adicionei uma restrição forte para manter o foco no caso.

**Prompt refinado:**  
`"Liste apenas os termos-chave que aparecem diretamente na investigação de Stoll ou nos artigos analíticos sobre o caso. Use no máximo 12 termos e fundamente cada definição no contexto do material de origem."`

**Resposta obtida (real):**  
> - **Erro de 75 Centavos:** Discrepância marginal no faturamento de tempo de CPU que serviu como evento inicial de detecção.  
> - **Hunter:** Alcunha do usuário clandestino sem conta válida.  
> - **Ovo do Cuco (Cuckoo's Egg):** Metáfora para a técnica de inserir código malicioso em diretórios protegidos.  
> - **Honeypot:** Sistema isca (Operation Showerhead, SDInet).  
> - **Honeytoken:** Endereços postais fictícios em documentos para validar espionagem.  
> - **IoC:** Anomalia contábil como evidência técnica primária.  
> - **Escalação de Privilégios:** Exploração do movemail para obter root.  
> - **Vulnerabilidade de Dia Zero:** Falha no movemail, desconhecida na época.  
> - **Telemetria Fora de Banda:** Impressoras matriciais para registrar comandos sem alterar logs.  
> - **RTT (Round Trip Time):** Latência usada para calcular distância física do invasor.  
> - **TTPs:** Documentação dos métodos do atacante (busca por palavras-chave militares).  
> - **Confiança Zero (Zero Trust):** Paradigma antecipado ao provar que confiança implícita era vulnerabilidade.

**Resultado:** Glossário conciso, fidedigno ao caso e perfeitamente adequado ao miniguia.

---

## Miniguia de Estudo (Entrega Final)

### Resumos estruturados (com base nas respostas reais)

#### 1. A gênese: a discrepância de 75 centavos como IoC
Em agosto de 1986, Clifford Stoll notou uma diferença de 75 centavos nos logs de contabilidade de uso da CPU. Calculou que correspondia a **nove segundos de processamento não faturado** de um usuário chamado "Hunter". Esse foi o primeiro Indicador de Comprometimento (IoC) documentado.

#### 2. A metodologia pré-CTI (inovadora para a época)
- **Monitoramento manual:** Instalou 50 impressoras matriciais para registrar cada comando do invasor (telemetria fora de banda).
- **Honeypot primitivo:** Criou a "Operation Showerhead" – um departamento fictício (SDInet) com documentos falsos sobre a Iniciativa de Defesa Estratégica (Star Wars).
- **Honeytokens:** Inseriu endereços postais fictícios nos documentos; quando um agente húngaro enviou uma carta solicitando mais informações, a espionagem foi confirmada.
- **Rastreamento por latência:** Usou medições de RTT (Round Trip Time) para provar que o invasor estava na Europa, não na Califórnia.

#### 3. Lições modernas e relevância atual
- **Ameaças persistentes avançadas (APTs):** O caso Hess é o primeiro APT documentado.
- **Valor dos logs e da documentação:** “Se não foi documentado, não aconteceu” – princípio fundamental da resposta a incidentes.
- **Engano como tática legítima:** Honeypots e honeytokens são técnicas maduras de CTI.
- **Zero Trust:** A confiança implícita em redes acadêmicas/militares foi a maior vulnerabilidade.

### Glossário dos principais conceitos (12 termos do caso)

| Termo | Definição (contextualizada no caso de Stoll) |
|-------|------------------------------------------------|
| **Erro de 75 Centavos** | Discrepância contábil que serviu como evento inicial de detecção. |
| **Hunter** | Alcunha do usuário clandestino sem conta válida. |
| **Ovo do Cuco** | Metáfora para a técnica de inserir código malicioso em diretórios protegidos. |
| **Honeypot** | Sistema isca (Operation Showerhead, SDInet) para atrair e reter o invasor. |
| **Honeytoken** | Artefato digital falso (ex: endereço postal) para validar a exfiltração de dados. |
| **IoC (Indicador de Comprometimento)** | Anomalia contábil e nome de usuário suspeito como evidências técnicas. |
| **Escalação de Privilégios** | Exploração do movemail para obter privilégios de superusuário (root). |
| **Vulnerabilidade de Dia Zero** | Falha no módulo movemail do GNU Emacs, desconhecida na época. |
| **Telemetria Fora de Banda** | Impressoras matriciais conectadas a linhas seriais para registrar comandos sem tocar nos logs do sistema. |
| **RTT (Round Trip Time)** | Latência de rede usada por Stoll para calcular a distância física do invasor (Alemanha vs. Califórnia). |
| **TTPs (Táticas, Técnicas e Procedimentos)** | Comportamentos do atacante documentados nos diários de bordo (busca por "nuclear", "SDI", etc.). |
| **Confiança Zero (Zero Trust)** | Paradigma antecipado ao provar que a confiança implícita entre computadores era a maior vulnerabilidade. |

### Conjunto de prompts reutilizáveis para revisão

Use estes prompts no NotebookLM ou em qualquer assistente de IA generativa para aprofundar seus estudos:

1. **Análise comparativa**  
   `"Compare a metodologia de Clifford Stoll (1986) com um processo moderno de threat hunting baseado no MITRE ATT&CK. Destaque pelo menos 2 metodologias que permanecem relevantes e 2 ferramentas/processos que tornaram o trabalho moderno diferente."`

2. **Geração de timeline**  
   `"Crie uma linha do tempo detalhada do caso de Clifford Stoll, desde a discrepância de 75 centavos até a captura de Markus Hess. Inclua as principais técnicas de ataque e defesa."`

3. **Extração de aprendizados**  
   `"Liste 5 lições do caso 'The Cuckoo's Egg' que são diretamente aplicáveis a um Analista de Segurança em um SOC atualmente."`

4. **Simulação de cenário**  
   `"Se Clifford Stoll tivesse acesso às tecnologias de 2025 (EDR, SOAR, plataformas de CTI), como sua investigação teria sido diferente? Elabore uma hipótese."`

5. **Mapeamento de técnicas**  
   `"Com base no mapeamento real do caso, liste todas as técnicas MITRE ATT&CK usadas por Markus Hess, com os IDs e descrições, organizadas por tática."`

---

## Links e referências

- **NotebookLM utilizado:** [https://notebooklm.google.com/notebook/80e5640f-26b4-45e6-a00a-1d2cb01cc959](https://notebooklm.google.com/notebook/80e5640f-26b4-45e6-a00a-1d2cb01cc959)
- **Repositório no GitHub:** [https://github.com/geilson25/caderno-cti-clifford-stoll](https://github.com/geilson25/caderno-cti-clifford-stoll)
- **Fonte primária:** Stoll, C. (1988). Stalking the wily hacker. *Communications of the ACM*, 31(5), 484-497.
- **Livro base:** Stoll, C. (1989). *The Cuckoo's Egg: Tracking a Spy Through the Maze of Computer Espionage*. Doubleday.

---

## Estrutura do repositório
caderno-cti-clifford-stoll/
├── README.md
├── fontes/ # (opcional) PDFs ou links locais
├── imagens/ # screenshots do NotebookLM (se houver)
└── prompts/ # arquivo .txt com prompts reutilizáveis


---

## Sobre o autor

**Geilson Silva**  
CTI Researcher at CISSA/CESAR/Embrapii

[GitHub](https://github.com/geilson25) | [LinkedIn](https://linkedin.com/in/geilsonfidelis)

---

## Licença

Este material é de uso educacional e faz parte de um desafio de projeto da DIO. Sinta-se à vontade para usar, adaptar e compartilhar, mantendo os devidos créditos.