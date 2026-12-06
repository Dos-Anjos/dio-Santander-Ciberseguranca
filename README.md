# Simulação de Ataques de Força Bruta com Medusa em Ambiente Controlado﻿
# Autor: Rogério Anjos

Projeto prático desenvolvido para o *bootcamp* de Cibersegurança (DIO / Santander), com foco na simulação controlada de ataques de força bruta e *password spraying* utilizando **Kali Linux** e **Medusa** contra alvos vulneráveis (**Metasploitable 2** e **DVWA**), bem como na análise de medidas de prevenção e mitigação.

> **Aviso Ético e de Segurança:** Todos os testes descritos neste laboratório foram executados exclusivamente em ambiente virtualizado e isolado (**rede Host-Only**), sem exposição direta à internet nem testes em sistemas de terceiros.

---

## 1. Arquitetura e Configuração do Ambiente

Para simular cenários de ataques de força bruta e *password spraying* de forma segura, controlada e reproduzível, foi montado um laboratório local composto por duas máquinas virtuais interconectadas por uma rede isolada (**Host-Only**).

* **Hipervisor:** Oracle VirtualBox
* **Topologia de Rede:** Rede interna (isolamento)
A rede *Host-Only* mantém o tráfego contido entre o sistema hospedeiro (*host*) e as máquinas virtuais, **sem exposição direta à internet**. Essa abordagem evita impactos indevidos em redes externas, previne interferência de agentes automatizados da internet no alvo vulnerável e assegura conformidade ética e legal durante os testes.

### Componentes do Laboratório

**Foi punk!**
Apesar dos binários do VirtualBox estarem instalados no caminho devido, por algum motivo não consegui configurar pelo VirtualBox o host-only.
Executando o comando: "which virtualbox VBoxManage lsmod | grep vbox"
e recebendo como resposta:
/usr/bin/virtualbox
/usr/bin/VBoxManage
vboxnetadp 28672 0
vboxnetflt 40960 0
vboxdrv 737280 2 vboxnetadp,vboxnetflt
users audio video plugdev netdev bluetooth pulse-access vboxusers

nada da opção de rede funcionar...

Daí com o auxílio do "Gemini" que sugeriu ser uma **restrição externa ao grupo em si** causada pela política do segurança/kernel que poderiam estar bloqueando a criação de interfaces de rede firtuais no host, parti para:
1) Diagnóstico do kernel:
	sudo dmesg | tail -n 25
onde não recebi nenhum retorno de bloqueio de segurança ou da rede.
2) Nova tentativa de criação de uma "host-only" pelo terminal
e recebí o retorno:
VBoxManage hostonlyif create
0%...NS_ERROR_FAILURE
VBoxManage: error: Failed to create the host-only adapter
VBoxManage: error: VBoxNetAdpCtl: Error while adding new interface: failed to open /dev/vboxnetctl: Permission denied
VBoxManage: error: Details: code NS_ERROR_FAILURE (0x80004005), component HostNetworkInterfaceWrap, interface IHostNetworkInterface
VBoxManage: error: Context: "RTEXITCODE handleCreate(HandlerArg*)" at line 105 of file VBoxManageHostonly.cpp

3) Nova tentativa com o comando "sudo VBoxManage hostonlyif create"
*Sucesso**, pero no mucho!
O host-only foi criado porém, com o *Dynamic Host Configuration Protocol, ou Protocolo de Configuração Dinâmica de Host* (DHCP) desabilitado.

4) Implementação dos ips no eth0 via comando: *sudo ifconfig eth0 192.168.56.NN netmask 255.255.255.0 up*

groups 
| Componente | Papel no Laboratório | Sistema / Aplicação | Endereço / Acesso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **VM Atacante** | Execução de reconhecimento e testes com **Medusa** | Kali Linux | `192.168.56.20` | Ferramentas de rede e auditoria instaladas |
| **VM Alvo** | Simulação de serviços vulneráveis (ex.: FTP, SMB, Web) | Metasploitable 2 | `192.168.56.10` | Ambiente intencionalmente vulnerável para fins didáticos |
| **Aplicação Web** | Simulação de formulário de login / testes web | DVWA | `http://192.168.56.10/dvwa/` | Nível de segurança configurável |

### Verificação de Conectividade e Serviços
Antes dos testes com o Medusa, validei a comunicação entre as máquinas e os serviços ativos no alvo:

ping -c 4 192.168.56.10
* `imagens/003 - Ping VirtualBox_KaliVM.png`
nmap -sV -p 21,80,139,445 192.168.56.10
* `imagens/004 - nmap VirtualBox_KaliVM.png`

## 2. Wordlists Utilizadas

As *wordlists* simples criadas para os testes estão organizadas na pasta `./wordlists/`:

* `wordlists/lista_de_usuarios.txt`: lista curta de nomes de usuários (ex.: `msfadmin`, `admin`, `user`, `guest`).
* `wordlists/lista_de_senhas.txt`: lista curta de senhas comuns/de teste (ex.: `msfadmin`, `password`, `123456`, `admin`).

## 3. Cenários de Teste Executados

### 3.1. Força Bruta em FTP
* **Objetivo:** Avaliar a resistência do serviço FTP a tentativas automatizadas de autenticação com pares de usuário e senha.
* **Comando executado:**
  medusa -h 192.168.56.10 -U lista_de_usuarios.txt -P lista_de_senhas.txt -M ftp -f
  
* **Resultado obtido:** 
O teste demonstrou que com a lista de usuários e senhas fornecidas não haviam combinações possíveis.
* **Validação de acesso:** `imagens/005 - Medusa - Acesso FTP - sem sucesso.png`

### 3.2. Automação de Tentativas em Formulário Web (DVWA)
* **Objetivo:** Simular tentativas automatizadas de login em aplicação web e observar o comportamento da resposta HTTP / nível de segurança do DVWA.
* **Abordagem utilizada:**
Para este teste foi explorado alvo 192.168.56.10 (ambiente contendo o DVWA em /dvwa/login.php), foi conduzido um teste automatizado de autenticação utilizando wordlists de usuários (/wordlists/lista_de_usuarios.txt) e senhas (/wordlists/lista_de_senhas.txt).
* **Comando executado:**
   hydra -L /wordlists/lista_de_usuarios.txt -P /wordlists/lista_de_senhas.txt 192.168.56.10 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"

* **Resultado e observações:** 
Na análise do comportamento da aplicação via requisição HTTP (curl), observou-se que o formulário de login utiliza o método POST com os campos username, password e Login, sem campo oculto user_token nessa versão da aplicação. Ao receber uma tentativa de autenticação, o servidor responde inicialmente com um redirecionamento HTTP/1.1 302 Found apontando para Location: login.php (com corpo vazio Content-Length: 0), e somente na requisição seguinte (200 OK) renderiza o conteúdo HTML contendo a mensagem de falha (<div class="message">Login failed</div>).
Por esse motivo foi utilizado o Hydra por possuir o comando nativo e compatível com o tipo da daplicação e uma melhor adequação ao fluxo de respostas (interpretação) do httpresponse 302.

* **Resultado obtido:** 
Este teste assim como os outros anteriores reflete apenas o conjunto de credenciais avaliado nas wordlists utilizadas e a condição de falha configurada, não substituindo a conferência manual das listas ou do fluxo de sessão.O teste demonstrou a vulnerabilidade de senha simples pois na relação de senhas fornecidas não havia entre elas uma combinação possível.
* **Validação de acesso:** `008 - Hydra - Acesso HTML - sucesso`

### 3.3. Password Spraying em SMB com Enumeração de Usuários
* **Objetivo:** Testar poucas senhas comuns contra múltiplos usuários no serviço SMB, reduzindo o risco de bloqueio imediato de uma única conta.
* **Enumeração prévia (quando aplicável):** `[Ex.: enumeração de usuários/lista de usuários levantada e aplicada lista de possíveis senhas simples]`
* **Comando executado:**
  medusa -h 192.168.56.10 -U /wordlists/lista_de_usuarios.txt -P /wordlists/lista_de_senhas.txt -M smbnt -f
  
* **Resultado obtido:** 
O teste demonstrou a vulnerabilidade de senha simples pois na relação de senhas fornecidas não havia entre elas uma combinação possível.
* **Validação de acesso:** `007 - Enumeração de usuários - sucesso.png.png`

## 4. Medidas de Prevenção e Mitigação

Para reduzir a exposição e o impacto de ataques de força bruta e *password spraying* em ambientes reais:

1. **Política de senhas fortes e exclusão de credenciais padrão:** Exigir senhas complexas, únicas e alterar senhas padrão logo após o provisionamento.
2. **Limitação de tentativas e bloqueio/atraso:** Aplicar *rate limiting* (WAF/reverse proxy/serviço), *account lockout* ou *backoff* progressivo para dificultar tentativas automatizadas em massa.
3. **Autenticação multifator (MFA):** Reduz drasticamente o sucesso do uso indevido de senhas descobertas ou vazadas.
4. **Redução de superfície de ataque e segmentação:** Desativar serviços legados/desnecessários (como FTP inseguro quando não houver necessidade) e restringir acesso a portas administrativas/compartilhamentos (como SMB) por *firewall* e segmentação de rede.
5. **Monitoramento e alertas:** Registrar tentativas repetidas de falha de login (SIEM/logs de autenticação/WAF) para detecção precoce de varreduras e *password spraying*.

## 5. Aprendizados, Desafios e Conclusão

* **Principais aprendizados:** 
Força bruta e experimentação de outras técnicas como o "password spraying": A execução de testes com wordlists de usuários e senhas evidenciou como as abordagens de tentativa de autenticação diferem na prática. Na força bruta, múltiplas senhas são testadas contra um mesmo usuário antes de avançar para o próximo — o que gera alto volume de requisições focadas em uma única conta e aumenta a chance de bloqueios ou detecção rápida por conta única. Já no password spraying, poucas senhas comuns/padrão são testadas em vários usuários antes de passar para a próxima senha, reduzindo a frequência por conta e explorando a reutilização de senhas fracas em diferentes usuários (como contas padrão ou fáceis de adivinhar).

Riscos da autenticação fraca: A análise de formulários de login (como o do DVWA) mostrou que credenciais previsíveis ou fracas, ausência de controles eficazes contra automação/repetição e respostas HTTP que revelam o comportamento do login tornam a aplicação vulnerável a tentativas automatizadas. Quando uma conta válida é descoberta por meio de listas curtas ou padrões conhecidos, o impacto pode ir de acesso não autorizado a dados até a escalada de privilégios no ambiente.

* **Desafios encontrados:** 
Configuração da VM conforme citado no início do documento.

Caminhos de arquivos e sintaxe das ferramentas: Erros iniciais envolveram referenciar wordlists com caminho relativo estando já no diretório /wordlists, além de escolher módulos inadequados (como usar -M http no Medusa para um formulário HTML, gerando avisos de métodos inválidos e falsos positivos) ou opções que não correspondiam ao módulo.

Comportamento HTTP do alvo (redirecionamentos 302 e corpo vazio): Ao inspecionar o fluxo com curl, ficou claro que o POST em /dvwa/login.php retornava HTTP/1.1 302 Found (Location: login.php) com Content-Length: 0, enquanto a mensagem Login failed só aparecia na requisição seguinte (200 OK). Isso exigiu entender por que o módulo web-form sinalizava o código 302 e validar como o servidor realmente respondia.

Interpretação correta das saídas: Foi importante a leitura correta para diferenciar erros de configuração/sintaxe e redirecionamentos de um resultado legítimo de autenticação, bem como compreender que 0 valid password found no Hydra indica apenas que nenhuma combinação das listas testadas atendeu ao critério configurado naquela execução — não garantindo, por si só, a inexistência de credenciais válidas no sistema.

* **Conclusão:** 
Com o desenvolvimento deste projeto pude identificar na prática como falhas de autenticação e configurações de aplicação web impactam a segurança de um sistema, além de reforçar a importância de validar o comportamento real do protocolo HTTP antes de interpretar resultados de ferramentas automatizadas. Contudo, testes ofensivos controlados — como os realizados no laboratório construído — alcançam seu verdadeiro valor quando combinados a controles defensivos robustos: políticas de senhas fortes, eliminação de credenciais padrão, limitação de taxa (rate limiting) / bloqueio ou atraso progressivo em tentativas falhas, proteção contra CSRF/automação quando aplicável, gestão segura de sessões e monitoramento/alertas de logs de autenticação.

## 6. Estrutura do Repositório

* `README.md` — Documentação completa do laboratório, testes e recomendações.
* `wordlists/` — Arquivos de usuários e senhas utilizados nas simulações.
* `imagens/` — Capturas de tela das etapas e evidências.
