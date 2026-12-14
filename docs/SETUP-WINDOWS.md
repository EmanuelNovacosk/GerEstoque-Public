# Instalação no Windows 10 e Windows 11 (64 bits)

Este guia mostra como instalar o **Ger Estoque 0.1.1** no Windows de forma simples e rápida.

---

## 1. Requisitos mínimos

- **Sistema:** Windows 10 ou Windows 11 (64 bits).
- **Memória RAM:** a partir de 2 GB.
- **Internet:** não é necessária para usar o programa (somente para baixar o instalador na primeira vez).

---

## 2. Baixar e instalar o programa

1. Acesse a aba **Releases** deste repositório e baixe o instalador do Windows (`.exe`), por exemplo:
   `Ger Estoque_0.1.1_x64-setup.exe`.
2. *(Opcional, recomendado)* Confira o arquivo usando o `SHA256SUMS.txt` conforme explicado em [Segurança e Privacidade](SEGURANCA-E-PRIVACIDADE.md).
3. Dê um **clique duplo** no arquivo `.exe` baixado.
4. Se o Windows mostrar a tela azul **"O Windows protegeu o computador" (SmartScreen)**:
   - Isso acontece com programas novos que ainda não têm histórico de milhares de downloads na Microsoft.
   - Clique em **"Mais informações"** e depois em **"Executar assim mesmo"**.
5. Siga as telas do assistente clicando em **Avançar** até concluir a instalação.
6. Ao terminar, abra o **Ger Estoque** pelo atalho na Área de Trabalho ou pelo Menu Iniciar.

> **Teste grátis de 30 dias:** na primeira abertura, o programa já inicia pronto para uso em modo de avaliação gratuita por 30 dias direto no seu computador.

---

## 3. Liberar no Firewall do Windows (somente se for usar o App Mobile)

Se você usa o Ger Estoque apenas no computador, **não precisa configurar nada no Firewall**.

Quando você ativar o recurso de **App Mobile** nas configurações do Ger Estoque para conectar o celular pelo Wi-Fi da loja, o Windows exibirá uma janela chamada **Alerta de Segurança do Windows Defender Firewall**.

Faça exatamente assim:

1. Deixe marcada a opção **Redes privadas, como minha rede doméstica ou corporativa**.
2. Deixe **desmarcada** a opção de redes públicas (como aeroportos e cafeterias).
3. Clique no botão **"Permitir acesso"**.

Pronto! O computador agora aceita a conexão do seu celular dentro do Wi-Fi da loja.

### E se eu fechei o alerta sem clicar em "Permitir acesso"?

Você pode liberar depois sem complicação:

1. Abra o Menu Iniciar e pesquise por **Permitir um aplicativo pelo Firewall do Windows**.
2. Clique em **Alterar configurações** (pode pedir confirmação de administrador).
3. Procure **Ger Estoque** na lista.
4. Marque a caixa na coluna **Privada** e clique em **OK**.

---

## Próximos passos

- Quer usar o celular como leitor de código de barras ou consultar preços no balcão? Veja [Conectar Celular Offline](CONECTAR-CELULAR-OFFLINE.md).
- Quer saber como funcionam os backups e o PIN do Dono? Veja [Segurança e Privacidade](SEGURANCA-E-PRIVACIDADE.md).
