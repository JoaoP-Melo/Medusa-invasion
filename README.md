# 🔐 Laboratório de Segurança Ofensiva — Brute Force com Medusa

## 📌 Sobre

Este repositório documenta um laboratório prático de segurança ofensiva, desenvolvido com o objetivo de estudar e demonstrar ataques de força bruta (*Brute Force*) em ambientes controlados.

O experimento utiliza o **Kali Linux** como máquina atacante e o **Metasploitable 2** como ambiente vulnerável, com o auxílio da ferramenta **Medusa** para testar combinações de usuários e senhas até identificar credenciais válidas.

A exploração foi realizada em uma aplicação DVWA (Damn Vulnerable Web Application), disponibilizada para fins educacionais e de treinamento em segurança da informação.

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Identificar credenciais válidas por meio de listas de usuários e senhas.
- Explorar falhas de autenticação em aplicações web.
- Praticar conceitos de segurança ofensiva em um ambiente isolado.

## 🛠️ Tecnologias e ferramentas

| Ferramenta | Finalidade |
|---|---|
| Oracle VM VirtualBox | Virtualização das máquinas |
| Kali Linux | Máquina utilizada para os testes |
| Metasploitable 2 | Ambiente vulnerável |
| DVWA | Aplicação web vulnerável |
| Medusa | Ferramenta para testes de autenticação |
| Wordlists (.txt) | Listas de usuários e senhas |

## 🖥️ 1. Configuração do laboratório

O ambiente foi construído utilizando o Oracle VM VirtualBox, com duas máquinas virtuais configuradas na mesma rede virtual, permitindo a comunicação entre elas.

- **Máquina atacante:** Kali Linux.
- **Máquina vulnerável:** Metasploitable 2.

Essa configuração permite executar os testes de segurança sem expor sistemas externos ou terceiros.

### Evidência do ambiente

![Máquinas virtuais Kali Linux e Metasploitable 2](./images/virtual-machines.png)

## 🌐 2. Identificação da aplicação vulnerável

Após configurar a comunicação entre as máquinas, foi acessada a aplicação DVWA hospedada no ambiente Metasploitable 2.

O teste foi direcionado ao formulário de autenticação da aplicação, que permite o envio de credenciais para validar o acesso.

### Evidência do formulário de autenticação

![Formulário de login DVWA](./images/dvwa-login.png)

## 📄 3. Preparação das wordlists

Para realizar o experimento, foram criados dois arquivos de texto:

- `users.txt`: contendo possíveis nomes de usuários.
- `passwords.txt`: contendo possíveis senhas.

As listas foram preparadas previamente e incluíam, entre as combinações, as credenciais válidas utilizadas no ambiente de laboratório.

## ⚙️ 4. Execução do ataque com Medusa

Com as wordlists preparadas, foi utilizada a ferramenta Medusa no Kali Linux para testar as combinações de usuários e senhas disponíveis.

A ferramenta realizou as tentativas de autenticação até identificar uma combinação válida para o formulário de login da aplicação DVWA.

### Evidência da execução

![Execução do Medusa identificando credenciais válidas](./images/medusa-execution.png)

## 🔓 5. Validação do acesso

Após a identificação das credenciais válidas pelo Medusa, a combinação encontrada foi utilizada para realizar a autenticação manualmente na aplicação.

O acesso à página administrativa foi concluído com sucesso, demonstrando como a utilização de senhas previsíveis ou a ausência de mecanismos adequados de proteção pode comprometer a segurança de um sistema.

### Evidência do acesso administrativo

![Página administrativa após autenticação](./images/admin-access.png)

## 📚 6. Aprendizados

Durante a execução deste laboratório, foram explorados os seguintes conceitos:

- Funcionamento de ataques de força bruta.
- Utilização da ferramenta Medusa.
- Preparação e utilização de wordlists.
- Identificação de credenciais válidas.
- Exploração de vulnerabilidades em mecanismos de autenticação.
- Configuração de ambientes virtuais para testes de segurança.

## 🛡️ 7. Medidas de prevenção

O experimento também demonstra a importância de implementar mecanismos de proteção contra tentativas automatizadas de autenticação, como:

- Limitação de tentativas de login (*Rate Limiting*).
- Bloqueio temporário após múltiplas tentativas inválidas.
- Utilização de senhas fortes.
- Implementação de autenticação multifator (MFA).
- Monitoramento e registro de tentativas suspeitas.
- Utilização de mecanismos de detecção de ataques automatizados.
---

**Área de estudo:** Segurança da Informação | Pentest | Segurança Ofensiva  
**Ferramenta principal:** Medusa