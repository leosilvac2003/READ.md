# Projeto prático de testes de autenticação em ambiente controlado

> Desafio de aprendizagem da DIO realizado em laboratório local com Kali Linux, Metasploitable 2, DVWA, VirtualBox e Medusa.

## Objetivo

Documentar a preparação do laboratório e os testes controlados de autenticação realizados nos serviços FTP, SMB e HTTP. O exercício teve como foco compreender o uso de listas de usuários e senhas, interpretar as respostas dos serviços e relacionar os resultados a medidas de prevenção.

**Escopo e autorização:** todas as atividades descritas foram realizadas em máquinas virtuais e em uma aplicação intencionalmente vulnerável, dentro de um ambiente de laboratório. Não execute testes de autenticação contra sistemas de terceiros sem autorização explícita.

## Ferramentas utilizadas

- **Oracle VirtualBox:** execução das máquinas virtuais.
- **Kali Linux:** sistema utilizado para executar os comandos e a ferramenta Medusa.
- **Metasploitable 2:** máquina vulnerável utilizada como alvo de laboratório.
- **DVWA (Damn Vulnerable Web Application):** aplicação web vulnerável usada no exercício HTTP.
- **Medusa:** ferramenta utilizada nos testes de autenticação.

## Evidências em ordem de acontecimento

A pasta `evidencias/` contém os sete prints selecionados, numerados na sequência solicitada. Os registros antigos com o endereço incorreto `192.168.56.102` foram substituídos pelas capturas corrigidas; eles não fazem parte desta versão.

### 01 — Ambiente, identificação do IP e comando inicial FTP

A captura reúne as duas máquinas virtuais no VirtualBox. No terminal da Metasploitable 2, o comando `ip a` apresenta o endereço IPv4 `192.168.56.101` na interface `eth0`. Na janela do Kali Linux também aparece o comando de teste FTP preparado para esse endereço:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Esse primeiro registro identifica o alvo do laboratório e mostra o comando que seria utilizado no teste FTP. A criação dos arquivos de listas aparece na evidência seguinte.

![Evidência 01 — Ambiente, IP e comando inicial FTP](evidencias/01-ambiente-ip-e-comando-inicial-ftp.webp)

### 02 — Criação das wordlists

No Kali Linux, foram criados dois arquivos de texto: `users.txt`, com nomes de usuários, e `pass.txt`, com possíveis senhas. A captura mostra os comandos `echo -e` e o redirecionamento `>` usados para gravar o conteúdo nos arquivos.

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

O parâmetro `-e` permite que `\n` seja interpretado como quebra de linha. O operador `>` grava a saída no arquivo indicado.

![Evidência 02 — Criação das wordlists](evidencias/02-criacao-das-wordlists.webp)

### 03 — Teste FTP e confirmação de login

A captura mostra o resultado das tentativas realizadas pela Medusa contra o serviço FTP do host `192.168.56.101`. Em seguida, foi iniciada uma conexão manual com `ftp 192.168.56.101`. O servidor se identifica como `vsFTPd 2.3.4` e retorna `230 Login successful`, confirmando o login exibido no terminal.

O comando de teste mostrado anteriormente utiliza estes parâmetros:

- `-h`: endereço do host de laboratório.
- `-U`: arquivo com a lista de usuários.
- `-P`: arquivo com a lista de senhas.
- `-M ftp`: módulo FTP da Medusa.
- `-t 6`: quantidade de tarefas simultâneas configurada.

![Evidência 03 — Resultado do teste FTP e login manual](evidencias/03-resultado-teste-ftp-e-login-manual.webp)

### 04 — Acesso à aplicação DVWA

A captura mostra a página inicial do Damn Vulnerable Web Application (DVWA), acessada pelo navegador no endereço local `http://192.168.56.101/dvwa/index.php`. Também aparece uma anotação com as credenciais de laboratório utilizadas durante a atividade. A imagem documenta o acesso à aplicação antes do teste automatizado HTTP.

![Evidência 04 — Acesso à aplicação DVWA](evidencias/04-acesso-a-aplicacao-dvwa.webp)

### 05 — Comando preparado para o teste HTTP no DVWA

A captura mostra o comando da Medusa configurado para testar o formulário de login do DVWA no host `192.168.56.101`:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

Na configuração exibida, `-M http` seleciona o módulo HTTP; `PAGE` indica o caminho da página de login; `FORM` descreve os campos enviados pelo formulário; e `FAIL` informa o texto usado para reconhecer uma tentativa de login malsucedida. O resultado aparece na evidência 07.

![Evidência 05 — Comando do teste HTTP no DVWA](evidencias/05-comando-teste-http-dvwa.webp)

### 06 — Teste SMB com o endereço corrigido

Esta é a captura corrigida do teste SMB. O comando e a saída apontam para o endereço `192.168.56.101`, consistente com o IP identificado na primeira evidência. Os registros mostram o uso do módulo `smbnt` da Medusa e a identificação de uma combinação aceita pelo serviço:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

A saída apresenta `ACCOUNT FOUND` para o usuário `msfadmin`, com a senha `msfadmin`, e a indicação `SUCCESS (ADMIN$ - Access Allowed)`. Isso registra que, no laboratório, a autenticação foi aceita e houve indicação de acesso permitido ao compartilhamento administrativo `ADMIN$`.

![Evidência 06 — Resultado corrigido do teste SMB](evidencias/06-resultado-teste-smb-corrigido.webp)

### 07 — Resultado do teste HTTP no DVWA

A saída da Medusa apresenta mensagens `ACCOUNT FOUND` para quatro usuários, todos associados à senha `123456`:

| Usuário exibido | Senha exibida |
|---|---|
| `user` | `123456` |
| `msfadmin` | `123456` |
| `admin` | `123456` |
| `root` | `123456` |

A mesma captura também mostra a mensagem `-m: command not found` ao final. Por transparência, esse aviso é mantido na documentação: os resultados `ACCOUNT FOUND` estão visíveis na saída, mas a mensagem final também faz parte do registro e não deve ser omitida.

![Evidência 07 — Resultado do teste HTTP no DVWA](evidencias/07-resultado-teste-http-dvwa.webp)

## Resultados observados

Com base exclusivamente nas capturas incluídas nesta versão:

- **Ambiente:** o endereço IPv4 mostrado para a Metasploitable 2 é `192.168.56.101`.
- **FTP:** o terminal registra `230 Login successful` durante a conexão manual.
- **DVWA:** a página inicial da aplicação foi aberta no navegador.
- **SMB:** a captura corrigida registra a combinação `msfadmin` / `msfadmin` e a mensagem `ADMIN$ - Access Allowed`.
- **HTTP/DVWA:** a saída registra quatro mensagens `ACCOUNT FOUND` associadas à senha `123456`, além do aviso `-m: command not found`.

## Medidas de mitigação

1. Adotar senhas longas, fortes e exclusivas para cada serviço.
2. Remover ou alterar credenciais padrão e desabilitar contas desnecessárias.
3. Limitar tentativas repetidas de autenticação, aplicar atrasos progressivos e monitorar falhas de login.
4. Restringir FTP e SMB por firewall e segmentação de rede; evitar FTP sem criptografia.
5. Revisar permissões de compartilhamentos SMB e conceder somente os privilégios necessários.
6. Manter aplicações web atualizadas e aplicar controles de autenticação, registro e monitoramento.
7. Não expor aplicações vulneráveis de treinamento à internet.

## Conclusão

O desafio permitiu praticar a identificação do endereço IP de uma máquina virtual, a criação de wordlists e a observação de respostas de autenticação em FTP, SMB e HTTP. A organização das evidências em sequência ajuda a demonstrar o procedimento realizado, os resultados efetivamente registrados e a importância de corrigir inconsistências antes de publicar uma documentação técnica.

## Estrutura do repositório

```text
projeto_dio_cyberseguranca/
├── README.md
└── evidencias/
    ├── 01-ambiente-ip-e-comando-inicial-ftp.webp
    ├── 02-criacao-das-wordlists.webp
    ├── 03-resultado-teste-ftp-e-login-manual.webp
    ├── 04-acesso-a-aplicacao-dvwa.webp
    ├── 05-comando-teste-http-dvwa.webp
    ├── 06-resultado-teste-smb-corrigido.webp
    └── 07-resultado-teste-http-dvwa.webp
```

> **Antes de publicar:** revise as capturas para decidir se deseja ocultar credenciais visíveis. Mesmo sendo um laboratório, é uma boa prática não divulgar senhas em um repositório público.
