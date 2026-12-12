# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio de Cibersegurança da **DIO**, com o objetivo de simular ataques de força bruta e *password spraying* em ambiente controlado utilizando **Kali Linux**, **Metasploitable 2**, **DVWA** e **Medusa**, além de documentar evidências e medidas de mitigação.

> **Aviso:** Todos os testes descritos neste repositório foram realizados exclusivamente em ambiente virtualizado e isolado (*Host-Only*), com fins estritamente educacionais e de estudo em segurança defensiva e ofensiva.

---

## 🎯 Objetivos do Laboratório

* Configurar um ambiente de testes isolado entre máquina atacante (**Kali Linux**) e alvo vulnerável (**Metasploitable 2**).
* Mapear serviços ativos utilizando **Nmap**.
* Executar ataques de força bruta contra serviços **FTP** e formulários web (**DVWA**).
* Realizar enumeração de usuários e *password spraying* no serviço **SMB**, validando o acesso com **smbclient**.
* Propor controles e boas práticas de defesa para mitigar esse tipo de ataque em ambientes corporativos.

---

## 🖥️ Arquitetura do Ambiente

* **Hypervisor:** Oracle VirtualBox
* **Rede:** Modo *Host-Only* (rede interna isolada entre as VMs)
* **Máquina Atacante:** Kali Linux
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.102`)

### Reconhecimento de Serviços (Nmap)

Para identificar portas abertas e versões de serviços sem depender de resolução DNS externa na rede isolada, foi executado o comando:

```bash
nmap -n -sV 192.168.56.102
