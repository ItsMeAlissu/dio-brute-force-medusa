# dio-brute-force-medusa
Laboratório prático de cibersegurança com Kali Linux, Medusa e Metasploitable 2.
# 🔐 Simulação de Ataques de Força Bruta com Medusa e Kali Linux

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte do Bootcamp de Cibersegurança da DIO, com o objetivo de compreender vulnerabilidades relacionadas à autenticação, explorar técnicas de auditoria de segurança e identificar medidas de prevenção contra ataques de força bruta.

Todos os testes foram realizados em um ambiente virtual controlado, exclusivamente para fins educacionais.

## 🎯 Objetivos

- Configurar um laboratório virtual de cibersegurança.
- Compreender o funcionamento de ataques de força bruta.
- Realizar testes de autenticação nos serviços FTP, HTTP e SMB.
- Compreender técnicas de enumeração de usuários e password spraying.
- Identificar possíveis falsos positivos.
- Propor medidas de proteção e mitigação.

## 🛠️ Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Oracle VirtualBox | Virtualização do ambiente |
| Kali Linux 2026.3 | Sistema operacional para testes |
| Metasploitable 2 | Ambiente propositalmente vulnerável |
| Medusa | Auditoria de credenciais |
| Enum4linux | Enumeração de informações SMB |
| SMBClient | Validação de acesso ao serviço SMB |
| DVWA | Ambiente vulnerável para testes web |
| GitHub | Documentação do projeto |

## 🖥️ Configuração do ambiente

Foram configuradas duas máquinas virtuais no Oracle VirtualBox, utilizando uma rede Host-only, sem exposição direta à rede externa.

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable 2 | 192.168.56.101 |

A comunicação entre as máquinas foi validada por meio do comando ping, apresentando 0% de perda de pacotes.

## 🔎 Desenvolvimento do projeto

### 1. Teste de força bruta em FTP

Foi realizado um teste de autenticação utilizando o Medusa e listas de usuários e senhas de laboratório.

Posteriormente, o acesso ao serviço FTP foi validado manualmente, apresentando a mensagem `230 Login successful`.

**Resultado:** acesso ao serviço FTP confirmado.

### 2. Teste de autenticação Web — DVWA

Foi utilizada a aplicação Damn Vulnerable Web Application (DVWA) para estudar vulnerabilidades em formulários de autenticação.

Durante os testes automatizados, foram identificados avisos relacionados à configuração do método HTTP, indicando possíveis falsos positivos.

**Resultado:** acesso manual ao DVWA confirmado. Os resultados automatizados necessitam de validação adicional.

### 3. Enumeração de usuários SMB

A ferramenta Enum4linux foi utilizada para identificar informações sobre usuários e grupos disponíveis no ambiente vulnerável.

Essa etapa permitiu compreender os riscos associados à exposição excessiva de informações em serviços de rede.

### 4. Teste de credenciais SMB

Foram realizados testes de autenticação com o Medusa, utilizando listas de credenciais de laboratório.

Após a identificação de uma credencial válida, foi utilizado o SMBClient para confirmar a autenticação e listar os compartilhamentos disponíveis.

**Resultado:** autenticação e listagem de compartilhamentos SMB confirmadas.

## 📊 Resultados obtidos

| Teste | Resultado |
|---|---|
| Conectividade entre máquinas | ✅ Confirmada |
| Autenticação FTP | ✅ Validada |
| Acesso manual ao DVWA | ✅ Validado |
| Teste automatizado HTTP | ⚠️ Possíveis falsos positivos |
| Enumeração SMB | ✅ Realizada |
| Autenticação SMB | ✅ Validada |
| Listagem de compartilhamentos | ✅ Confirmada |

## 🛡️ Medidas de prevenção e mitigação

- Utilizar senhas fortes, únicas e complexas.
- Implementar autenticação multifator (MFA), quando suportada.
- Limitar tentativas consecutivas de autenticação.
- Monitorar logs e identificar comportamentos suspeitos.
- Desativar serviços e protocolos obsoletos, como SMBv1.
- Substituir FTP por alternativas seguras, como SFTP.
- Manter sistemas e aplicações atualizados.
- Aplicar o princípio do menor privilégio.
- Implementar segmentação de rede.
- Utilizar conexões criptografadas.

## 📚 Conhecimentos adquiridos

Durante o desenvolvimento deste projeto, foram exercitados conhecimentos relacionados a:

- Virtualização de sistemas operacionais.
- Configuração de redes virtuais.
- Comandos Linux.
- Protocolos de rede.
- Auditoria de credenciais.
- Enumeração de serviços e usuários.
- Análise crítica de resultados.
- Documentação técnica.
- Segurança ofensiva e defensiva.

## 📝 Conclusão

O laboratório permitiu compreender, na prática, como credenciais fracas e serviços vulneráveis podem comprometer a segurança de um ambiente.

Também foi possível reconhecer a importância da validação manual dos resultados, uma vez que ferramentas automatizadas podem apresentar falsos positivos.

O projeto contribuiu para o desenvolvimento de habilidades práticas em Segurança da Informação e para a compreensão de estratégias de prevenção contra ataques de autenticação.

## ⚠️ Aviso legal

Este projeto possui finalidade exclusivamente educacional. Todos os testes foram realizados em máquinas virtuais próprias e em um ambiente controlado e autorizado.

## 👨‍💻 Autor

**Alisson Matos**

Graduando em Segurança da Informação.

Projeto desenvolvido em dezembro de 2026 — DIO.

## 📸 Evidências do laboratório

### 1. Teste de autenticação FTP
![Teste FTP](01-teste-ftp.png)

### 2. Acesso ao DVWA
![Acesso DVWA](02-acesso-dvw.png)

### 3. Teste de autenticação HTTP
![Teste HTTP](03-teste-http.png)

### 4. Teste de autenticação SMB
![Teste SMB](04-teste-smb.png)

### 5. Validação com SMBClient
![Validação SMB](05-validacao-smb.png)
