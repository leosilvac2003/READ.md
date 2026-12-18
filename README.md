# Projeto prático de força bruta em ambiente controlado

> Projeto desenvolvido como desafio de aprendizagem da DIO, utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA em um laboratório local.

## 1. Objetivo

Documentar a preparação do ambiente e a execução de testes controlados de autenticação nos serviços FTP, SMB e HTTP. A atividade teve como objetivo compreender como listas de usuários e senhas podem ser utilizadas em tentativas automatizadas de autenticação, interpretar os resultados e reconhecer medidas de prevenção.

**Escopo:** os testes foram realizados em máquinas virtuais e em uma aplicação intencionalmente vulnerável, dentro de uma rede de laboratório. Os procedimentos não devem ser executados contra sistemas sem autorização explícita.

## 2. Ferramentas e ambiente

- **Kali Linux:** sistema utilizado para executar os comandos e a ferramenta Medusa.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como alvo de laboratório.
- **DVWA (Damn Vulnerable Web Application):** aplicação web intencionalmente vulnerável utilizada no exercício HTTP.
- **Oracle VirtualBox:** software de virtualização utilizado para executar as máquinas virtuais.
- **Medusa:** ferramenta utilizada para testar combinações de credenciais nos serviços selecionados.

Na primeira evidência, a saída do comando `ip a` na máquina Metasploitable 2 mostra o endereço IPv4 `192.168.56.101` associado à interface `eth0`. Esse foi o endereço utilizado nos testes documentados.



## 3. Criação das wordlists

No Kali Linux, foram criados dois arquivos de texto para reunir os nomes de usuários e as senhas usados nas simulações:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

O parâmetro `-e` faz com que o `echo` interprete as sequências `\n` como quebras de linha. O operador `>` direciona o conteúdo para o arquivo indicado. Assim, `users.txt` contém a lista de usuários e `pass.txt` contém a lista de senhas.



## 4. Teste de autenticação FTP

Com o endereço do laboratório identificado e as listas preparadas, foi realizado o teste do serviço FTP com a Medusa. O registro inicial do ambiente também mostra o comando preparado no terminal do Kali Linux:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Significado dos principais parâmetros:

- `-h`: define o host de destino do laboratório.
- `-U`: informa o arquivo com a lista de usuários.
- `-P`: informa o arquivo com a lista de senhas.
- `-M ftp`: seleciona o módulo FTP.
- `-t 6`: define o número de tarefas simultâneas configuradas para o teste.

Na evidência do resultado, a saída da Medusa apresenta as verificações de credenciais. Em seguida, foi feita uma conexão manual com `ftp 192.168.56.101`. O servidor se identificou como `vsFTPd 2.3.4` e respondeu `230 Login successful`, confirmando o login exibido no terminal.



## 5. Acesso à aplicação DVWA

A aplicação DVWA foi aberta no navegador pelo endereço local `http://192.168.56.101/dvwa/index.php`. A captura mostra a página inicial da aplicação e uma anotação com as credenciais de laboratório apresentadas durante a atividade: usuário `admin` e senha `123456`.

Essa imagem documenta o acesso à aplicação e as informações anotadas durante a aula. O resultado do teste automatizado HTTP aparece mais adiante, na seção 8.



## 6. Teste de autenticação SMB

Foi utilizado o módulo `smbnt` da Medusa para testar combinações de credenciais no serviço SMB. A primeira captura do comando mostra o endereço `192.168.56.102`. Ao conferir os registros, esse endereço foi identificado como incorreto para este laboratório e corrigido para `192.168.56.101`, que é o IP exibido na identificação da máquina e nos resultados.

A captura seguinte registra o comando com o endereço corrigido e o resultado da execução:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

A saída apresenta a seguinte identificação:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101
User: msfadmin
Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

Isso indica que, no ambiente de laboratório, a ferramenta encontrou uma combinação aceita pelo serviço SMB e informou acesso permitido ao compartilhamento administrativo `ADMIN$`.

**Sequência das evidências SMB:** primeiro aparece o comando com o IP inicialmente digitado (`.102`); depois, a execução corrigida para `.101` e seu resultado.


Após o teste, também foi utilizado o `smbclient` para consultar os compartilhamentos disponibilizados pelo servidor:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

A listagem exibida inclui `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`. A saída também mostra o grupo de trabalho `WORKGROUP` e o servidor `METASPLOITABLE`.



## 7. Preparação do teste HTTP no DVWA

Para testar a autenticação da aplicação web, foi preparado um comando da Medusa utilizando o módulo `http`, com referência à página de login do DVWA e aos campos do formulário:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

Na configuração apresentada, `PAGE` indica o caminho da página de login, `FORM` descreve os campos enviados no formulário e `FAIL` define o texto usado para identificar uma falha de autenticação.


## 8. Resultado do teste HTTP no DVWA

Na saída registrada, a Medusa apresenta mensagens `ACCOUNT FOUND` para quatro usuários, todos associados à senha `123456`:

| Usuário identificado | Senha exibida no resultado |
|---|---|
| `user` | `123456` |
| `msfadmin` | `123456` |
| `admin` | `123456` |
| `root` | `123456` |

O mesmo registro de terminal também mostra, ao final, a mensagem `-m: command not found`. Por isso, a documentação mantém os resultados `ACCOUNT FOUND` que aparecem na captura e registra também essa mensagem, sem omitir parte da evidência.


## 9. Resultados observados

Com base nas capturas reunidas durante a atividade:

- **FTP:** o terminal mostra uma conexão com o serviço FTP e a mensagem `230 Login successful`.
- **SMB:** a Medusa identificou a combinação `msfadmin` / `msfadmin`, com indicação de acesso permitido ao compartilhamento `ADMIN$`.
- **Enumeração SMB:** o `smbclient` apresentou a lista de compartilhamentos disponibilizados pelo servidor.
- **HTTP/DVWA:** a saída da Medusa registrou quatro usuários com autenticação aceita usando a senha `123456`, além da mensagem final `-m: command not found`.

Os resultados demonstram, no contexto isolado do laboratório, como credenciais fracas ou reutilizadas podem permitir autenticações indevidas.

## 10. Medidas de mitigação

Como medidas defensivas relacionadas aos cenários observados, recomenda-se:

1. Utilizar senhas longas, exclusivas e difíceis de adivinhar.
2. Limitar tentativas repetidas de autenticação, aplicar atrasos progressivos e monitorar falhas de login.
3. Desabilitar contas padrão ou desnecessárias e alterar credenciais fornecidas por padrão.
4. Restringir o acesso aos serviços FTP e SMB por firewall e segmentação de rede.
5. Preferir protocolos seguros para transferência de arquivos e evitar FTP sem criptografia.
6. Revisar permissões de compartilhamentos SMB e conceder somente os privilégios necessários.
7. Manter aplicações web atualizadas e aplicar controles de autenticação, registro e monitoramento.
8. Não expor aplicações vulneráveis de treinamento à internet.

## 11. Conclusão

A atividade permitiu praticar a identificação de endereços IP em máquinas virtuais, a criação de listas de usuários e senhas, o uso da ferramenta Medusa e a observação de resultados de autenticação em serviços FTP, SMB e HTTP.

Além da execução dos comandos, o exercício reforça a importância de documentar evidências, interpretar as respostas dos serviços e compreender como políticas de senhas, controle de acesso e monitoramento ajudam a reduzir riscos.




