<p align="center">
  Language:
  <a href="README.md">English</a> | 
  <a href="README.pt.md">Português</a>
</p>

# Comunicação TCP
Demonstração prática de comunicação entre processos via protocolo **TCP/IP**, utilizando apenas a API nativa do Java.
O projeto didático segue o modelo **cliente-servidor**: o servidor abre um socket e aguarda conexões em uma porta fixa, enquanto o cliente se conecta e ambos trocam mensagens de texto em tempo real. Cada mensagem enviada é respondida pelo servidor, e a sessão é encerrada com segurança pelo comando **exit** — uma forma simples de entender, na prática, como funcionam sockets, streams de I/O e o ciclo de vida de uma conexão TCP.

## Tecnologias
- Java
- Sockets TCP
- I/O Streams

## Estrutura
```
📂 socket-tcp/
├── Client.java
├── README.md
├── README.pt.md
└── Server.java
```

## Instalação
**1.** Verifique se o **Java** está instalado em sua máquina:
> Para confirmar, execute no terminal:
> ```bash
> java -version
> ```
> Caso não esteja instalado, baixe o [Java](https://www.oracle.com/java/technologies/downloads/).

**2.** Baixe ou clone o repositório:
> ```bash
> git clone https://github.com/wxrley/socket-tcp.git
> ```

## Execução
### Opção 1 — Via Terminal
**1.** Navegue até a raiz do projeto e compile os arquivos:
> ```bash
> javac Server.java Client.java
> ```

**2.** Execute o servidor:
> ```bash
> java Server
> ```

**3.** Em outro terminal, execute o cliente:
> ```bash
> java Client
> ```
> Digite mensagens — o servidor responde em tempo real. \
> Para encerrar, digite **exit**.

### Opção 2 — Via IDE (IntelliJ, Eclipse, VS Code, etc.)
**1.** Abra a pasta do projeto na sua IDE preferida. \
**2.** Abra o arquivo `Server.java` e clique em **Run** para iniciar o servidor. \
**3.** Em seguida, abra o arquivo `Client.java` e clique em **Run** para iniciar o cliente. \
**4.** Use o console da IDE para digitar e visualizar as mensagens trocadas. \
**5.** Digite **exit** no cliente para finalizar a comunicação.
