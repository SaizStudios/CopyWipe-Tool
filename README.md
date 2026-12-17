# CopyWipe

Aplicativo para Windows que monta, de forma guiada, os comandos de copiar e de excluir pastas. Você escolhe as pastas, o CopyWipe gera o comando pronto e copia para a área de transferência. Basta colar no CMD e apertar Enter.

Criado por SaizStudios.

<img width="615" height="506" alt="image" src="https://github.com/user-attachments/assets/7bb143b1-3b4c-4809-bcbe-edd936b115f2" />

## Para que serve

Copiar ou apagar pastas grandes pelo Explorador de Arquivos costuma ser lento e travar quando há milhares de arquivos. O CopyWipe usa duas ferramentas que já vêm no Windows, o Robocopy para copiar e o `rmdir` para excluir, mas poupa você de lembrar a sintaxe e de digitar caminhos longos.

O CopyWipe não executa nada por conta própria. Ele só monta o comando e copia o texto. Quem executa é você, no terminal, depois de conferir o caminho.

## Funcionalidades

- Aba **Copiar**: gera um comando `robocopy` com origem e destino escolhidos pelo seletor de pastas ou digitados.
- Aba **Excluir**: gera um comando `rmdir /s /q` para apagar uma pasta e todo o conteúdo dela.
- Aba **Terminal**: abre o Terminal do Windows, o PowerShell ou o CMD com um clique.
- Botão para copiar o comando para a área de transferência, com um aviso explicando o que esperar ao executar.
- Proteção contra caminhos perigosos na aba Excluir (veja a seção de segurança).
- Instalador com atalhos opcionais e desinstalação pelo Painel de Controle.

## Capturas de tela

<img width="615" height="506" alt="image" src="https://github.com/user-attachments/assets/62a9083b-a361-477a-aa06-4e35ce27ce6c" />

<img width="610" height="498" alt="image" src="https://github.com/user-attachments/assets/d2aa42c0-e2e8-4b41-ba28-8cc15c025cc5" />

<img width="617" height="502" alt="image" src="https://github.com/user-attachments/assets/3c75d172-b5b6-42da-9335-b15c7aaa1226" />

<img width="638" height="520" alt="image" src="https://github.com/user-attachments/assets/c3b9179d-b874-460e-b136-550eb0ed7a3d" />

## Requisitos

- Windows 10 versão 1809 ou mais recente, ou Windows 11
- Windows de 64 bits

Não é preciso instalar o .NET nem outros componentes. O programa já leva tudo o que precisa dentro da pasta de instalação.

## Instalação

1. Baixe o arquivo `CopyWipe-Setup-x.x.x.x.exe` na página de [Releases](../../releases).
2. Execute o instalador. Ele pede permissão de administrador, porque instala em Arquivos de Programas.
3. Na tela de componentes, marque o que quiser:
   - Atalho no Menu Iniciar
   - Atalho na Área de Trabalho
4. Escolha a pasta de instalação, se não quiser a padrão (`C:\Program Files\CopyWipe`).
5. Conclua a instalação. Na última tela dá para abrir o programa na hora.

<img width="510" height="400" alt="image" src="https://github.com/user-attachments/assets/2f17a279-a039-4cb4-86d6-3c306ebac10d" />

<img width="510" height="402" alt="image" src="https://github.com/user-attachments/assets/791795ec-6971-4ff5-9147-817ba7a836ae" />

Depois de instalado, o CopyWipe aparece em **Configurações > Aplicativos > Aplicativos instalados** (ou em **Programas e Recursos**, no Painel de Controle).

<img width="804" height="82" alt="image" src="https://github.com/user-attachments/assets/7307f5fe-eadc-4d3e-91f3-c0084e779879" />

### Aviso do Windows SmartScreen

O instalador não tem assinatura digital. Por isso, ao executar um arquivo baixado da internet, o Windows pode mostrar a mensagem "O Windows protegeu seu computador". Para continuar, clique em **Mais informações** e depois em **Executar assim mesmo**.

<img width="544" height="510" alt="image" src="https://github.com/user-attachments/assets/ba121fc1-48ec-405c-83ec-109d1f5b13f6" />

<img width="541" height="509" alt="image" src="https://github.com/user-attachments/assets/7c6355d6-62bf-4807-b70d-8d0e9b08f49c" />

## Como usar

### Copiar uma pasta

1. Abra a aba **Copiar**.
2. Em **Copiar de (origem)**, clique em **Escolher** e selecione a pasta que será copiada.
3. Em **Colar em (destino)**, escolha a pasta de destino.
4. Clique em **Copiar comando**.
5. Abra o CMD (pela aba **Terminal**, se quiser), clique com o botão direito para colar e aperte Enter.

O comando gerado tem este formato:

```
robocopy "D:\Origem" "E:\Destino" /E /MT:32 /R:2 /W:2 /NFL /NDL /NP
```

O que cada opção faz:

| Opção | Efeito |
|-------|--------|
| `/E` | Copia subpastas, inclusive as vazias |
| `/MT:32` | Copia usando 32 processos em paralelo |
| `/R:2` e `/W:2` | Em caso de erro, tenta mais 2 vezes, esperando 2 segundos entre as tentativas |
| `/NFL` e `/NDL` | Não lista cada arquivo e cada pasta na tela |
| `/NP` | Não mostra o percentual de progresso |

Como a saída é reduzida, não aparece barra de carregamento e a janela pode parecer parada. Aguarde: no final o Robocopy mostra o resumo da cópia. Não feche a janela antes disso.

<img width="863" height="518" alt="image" src="https://github.com/user-attachments/assets/770092d1-f7b5-40f9-9d0c-80cdd601c9d8" />

### Excluir uma pasta

1. Abra a aba **Excluir**.
2. Clique em **Escolher** e selecione a pasta que será apagada.
3. Confira o caminho exibido no campo de comando.
4. Clique em **Copiar comando**, abra o CMD, cole e aperte Enter.

O comando gerado tem este formato:

```
rmdir /s /q "D:\TESTE"
```

Atenção: a pasta e tudo o que há dentro dela são apagados definitivamente. Os arquivos não passam pela Lixeira e não há como desfazer. Esse comando funciona somente no CMD, não no PowerShell.

### Abrir um terminal

Na aba **Terminal**, os botões abrem o Terminal do Windows, o PowerShell ou o CMD, já na pasta do seu usuário.

## Segurança

O CopyWipe bloqueia a geração do comando de exclusão quando o caminho é considerado protegido. Não são aceitos:

- raízes de disco (por exemplo `C:\`)
- a pasta do Windows e tudo dentro dela
- a pasta do seu usuário e a pasta que contém os usuários
- Arquivos de Programas (inclusive x86) e ProgramData
- caminhos que não sejam completos, com letra de unidade

Mesmo com essas proteções, confira sempre o caminho antes de executar o comando. O comando gerado fica visível no campo de texto justamente para isso. O uso é por sua conta e risco.

## Desinstalação

Abra **Configurações > Aplicativos > Aplicativos instalados**, procure por CopyWipe e escolha **Desinstalar**. Os atalhos, a pasta de instalação e as entradas do registro são removidos.

## Versão

Versão atual: 0.3.1.2

## Créditos

Desenvolvido por SaizStudios.

<img width="320" alt="SaizStudios" src="https://github.com/user-attachments/assets/54c734f1-51c4-41bd-af77-df2995f51ef4" />
