Simulação de Ransomware e Keylogger com Python


Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático do curso de Cibersegurança (DIO), com o objetivo de estudar, simular e documentar o comportamento de malwares — especificamente Ransomware e Keylogger — utilizando a linguagem Python em um ambiente 100% controlado.
O laboratório permite compreender na prática como ameaças digitais sequestram dados por meio de criptografia simétrica, como ocorre a captura furtiva e exfiltração de teclas digitadas e, principalmente, como detectar, prevenir e mitigar esses vetores de ataque no mundo real. Todos os scripts e experimentos foram executados localmente sobre arquivos de teste fictícios, exclusivamente para fins educacionais.

Objetivos

• Compreender o funcionamento prático e a arquitetura básica de um Ransomware e de um Keylogger.
• Identificar como malwares exploram brechas técnicas e vulnerabilidades humanas (engenharia social).
• Implementar scripts em Python utilizando bibliotecas de criptografia (cryptography), monitoramento de periféricos (pynput) e envio de e-mails (smtplib).
• Simular a geração de chaves, criptografia de arquivos de teste, exibição de nota de resgate e recuperação (descriptografia).
• Simular a captura de teclas em segundo plano (.pyw) e a exfiltração automatizada de logs via protocolo SMTP.
• Analisar e documentar estratégias de defesa, prevenção e mitigação contra malwares.

Ambiente e tecnologias utilizadas


Componente	Descrição
Linguagem
	Python 3
Criptografia
	Biblioteca cryptography (módulo Fernet)
Captura de Teclado
	Biblioteca pynput (pynput.keyboard)
Exfiltração de Dados
	Bibliotecas nativas smtplib e email.mime.text
Manipulação de Arquivos
	Módulos nativos os e threading
Alvo dos Testes
	Diretório local isolado (test_files/) com arquivos fictícios

Ambiente e tecnologias utilizadasExportar para Sheets

Estrutura do repositório

A organização dos diretórios reflete a divisão prática dos experimentos realizados durante o laboratório:
Mostrar código
Transferir SVG do diagrama

1. Simulação de Ransomware

O experimento de Ransomware demonstra o ciclo de vida básico de um sequestro de dados: geração de chave criptográfica, varredura de diretórios específicos, cifragem dos arquivos-alvo e criação de uma mensagem de aviso.

Fluxo de execução (ransonware.py)

1. Geração da chave simétrica: Utiliza Fernet.generate_key() para criar uma chave criptográfica única e a armazena localmente no arquivo chave.key.
2. Descoberta de arquivos: Percorre o diretório isolado test_files/, filtrando os arquivos válidos e ignorando o próprio script e a chave gerada.
3. Criptografia: Lê o conteúdo binário de cada arquivo encontrado, aplica a cifragem com Fernet(chave).encrypt() e sobrescreve o arquivo original.
4. Mensagem de resgate: Gera o arquivo Leia isso.txt simulando o alerta exibido à vítima após o bloqueio dos dados.

Processo de recuperação (descriptografar.py)

Para validar a reversibilidade do experimento em laboratório:
1. O script carrega a chave armazenada em chave.key.
2. Localiza os arquivos cifrados dentro de test_files/.
3. Aplica Fernet(chave).decrypt() para restaurar o conteúdo original dos arquivos dados_confidenciais e senhas.txt.

Execução dos testes

bash
# Instalar a dependência de criptografia
pip install cryptography

# Executar a simulação de criptografia
python ransonware.py

# Executar a restauração dos arquivos de teste
python descriptografar.py
Use o código com cuidado.

2. Simulação de Keylogger

O experimento de Keylogger explora o monitoramento de eventos de teclado (Spyware) e técnicas básicas de persistência discreta e exfiltração remota.

Captura local e execução discreta (keylogger.pyw)

• Monitoramento de teclas: Utiliza keyboard.Listener da biblioteca pynput para interceptar cada tecla pressionada (on_press).
• Tratamento de caracteres: Converte teclas especiais (como Key.space, Key.enter, Key.tab e Key.backspace) em formatos legíveis, gravando o histórico no arquivo teste.txt.
• Comportamento furtivo (.pyw): A extensão .pyw instrui o interpretador Python (em ambientes Windows) a executar o script em segundo plano, sem abrir uma janela de terminal visível ao usuário.

Exfiltração automatizada via SMTP (keylogger_email.pyw)

• Acumulação em memória: Armazena temporariamente as teclas capturadas em uma variável de log.
• Temporização assíncrona: Utiliza threading.Timer para disparar rotinas periódicas sem interromper a captura contínua do teclado.
• Envio remoto: Conecta-se a um servidor SMTP (smtplib.SMTP) usando criptografia TLS (starttls()) e envia os registros capturados por e-mail via MIMEText, limpando o buffer local após cada envio.

Execução dos testes

bash
# Instalar a dependência de monitoramento de periféricos
pip install pynput

# Executar o keylogger local em segundo plano
pythonw keylogger.pyw
Use o código com cuidado.

3. Recomendações de segurança e mitigação

A análise prática do funcionamento desses scripts evidencia como controles técnicos e comportamentais são essenciais para neutralizar ameaças semelhantes em ambientes reais:

Prevenção contra Ransomware

• Estratégia de Backup (Regra 3-2-1): Manter cópias de segurança isoladas (offline ou imutáveis) para garantir a recuperação de dados sem depender de chaves de descriptografia.
• Princípio do Menor Privilégio: Restringir permissões de escrita e execução de usuários e processos apenas aos diretórios estritamente necessários.
• Segmentação de Rede: Isolar estações de trabalho e servidores críticos para impedir a propagação lateral caso um host seja comprometido.

Detecção e bloqueio de Keyloggers e Spywares

• Soluções EDR e Antivírus: Utilizar ferramentas modernas com análise heurística e comportamental capazes de detectar processos ocultos (pythonw.exe) interceptando APIs de teclado ou realizando conexões SMTP anômalas.
• Firewall de Saída (Egress Filtering): Monitorar e bloquear tráfego de saída não autorizado em portas de e-mail (como 587 e 465) originado de estações comuns.
• Autenticação Multifator (MFA): Reduzir o impacto do roubo de credenciais digitadas exigindo um segundo fator de validação ou chaves físicas (FIDO2).

Defesa contra vetores de infecção (Fator Humano)

• Conscientização e Anti-Phishing: Treinar usuários para identificar anexos suspeitos, macros maliciosas e links enganosos, que representam os principais meios de entrada de malwares.
• Hardening e Sandboxing: Desabilitar a execução automática de scripts não assinados e analisar arquivos desconhecidos em ambientes isolados (Sandbox) antes da execução.

Principais aprendizados

Durante o desenvolvimento e documentação deste projeto, foi possível consolidar os seguintes conhecimentos:
• Compreensão prática da aplicação de criptografia simétrica (Fernet) tanto para proteção de dados quanto em cenários de sequestro digital.
• Entendimento de como bibliotecas legítimas de automação e interface (pynput, smtplib) podem ser empregadas para monitoramento não autorizado.
• Importância do isolamento rigoroso de diretórios e chaves durante testes de segurança ofensiva para evitar perda acidental de dados reais.
• Visão integrada entre ataque e defesa, correlacionando cada etapa do código malicioso a um controle correspondente de detecção ou mitigação.

Evidências do laboratório

MALWARE
<img width="1720" height="748" alt="image" src="https://github.com/user-attachments/assets/28cf9a1f-916a-4a61-845f-ebab77658677" />
<img width="1783" height="797" alt="image" src="https://github.com/user-attachments/assets/cdeb646f-2c71-4199-80a1-0201ab97c936" />
<img width="1663" height="805" alt="image" src="https://github.com/user-attachments/assets/c73a316e-b49e-42f8-8e61-056a23b434c7" />

KEYLOGGER
<img width="1776" height="842" alt="image" src="https://github.com/user-attachments/assets/9f4ce536-0ce2-4c27-8696-7c4a52b8ebc6" />
<img width="1197" height="495" alt="image" src="https://github.com/user-attachments/assets/ded1950b-e665-4b0d-8ee9-c465e8f66ad4" />

Aviso legal

Este projeto possui finalidade exclusivamente educacional. Todos os scripts e experimentos foram desenvolvidos e testados em ambiente local controlado, utilizando apenas arquivos fictícios criados para estudo. A utilização de técnicas de captura de dados ou criptografia sem autorização expressa é ilegal e antiética. O autor não se responsabiliza pelo uso indevido das informações ou códigos apresentados neste repositório.

Considerações finais

Este laboratório proporcionou uma visão prática sobre o funcionamento interno de duas das principais categorias de malwares atuais. Compreender como essas ferramentas operam em nível de código permite estruturar defesas mais eficazes, configurar regras de monitoramento assertivas e reforçar a importância da segurança preventiva e da conscientização dos usuários.
Projeto desenvolvido para fins de estudo e portfólio em Cibersegurança.
