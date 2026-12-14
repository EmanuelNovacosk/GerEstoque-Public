# Instalação no Linux (Lubuntu, Ubuntu, Xubuntu e Linux Mint)

O **Ger Estoque 0.1.1** foi preparado para rodar de forma muito leve em computadores com Linux 64 bits — inclusive máquinas antigas com **2 GB de RAM** usando **Lubuntu**, **Xubuntu**, **Ubuntu** ou **Linux Mint**.

---

## 1. Requisitos mínimos

- **Sistema:** Linux 64 bits (`amd64` / `x86_64`), como Lubuntu, Ubuntu, Xubuntu ou Linux Mint.
- **Memória RAM:** a partir de 2 GB.
- **Internet:** necessária apenas para baixar o instalador (e eventuais bibliotecas padrão do sistema, se faltarem). Depois de instalado, o uso é **100% offline**.

---

## 2. Opção recomendada: instalar via pacote `.deb`

Baixe o arquivo `.deb` da versão `0.1.1` na aba **Releases** deste repositório (por exemplo, `Ger-Estoque_0.1.1_amd64.deb`).

### Jeito 1 — Pelo clique duplo (mais simples)
1. Abra a pasta **Downloads**.
2. Dê um **clique duplo** no arquivo `Ger-Estoque_0.1.1_amd64.deb`.
3. O instalador de programas do sistema (Discover, GDebi ou Loja de Aplicativos) será aberto.
4. Clique em **Instalar** e digite a senha do seu computador quando pedir.

### Jeito 2 — Pelo Terminal (funciona em qualquer Lubuntu/Ubuntu/Mint)
1. Abra o **Terminal** e vá até a pasta onde você baixou o arquivo (geralmente `Downloads`):
   ```bash
   cd ~/Downloads
   ```
2. Instale o pacote executando:
   ```bash
   sudo apt install ./Ger-Estoque_*.deb
   ```
3. Digite a senha do seu usuário (os caracteres não aparecem enquanto você digita, isso é normal) e pressione **Enter**.

Depois de instalar, o **Ger Estoque** aparecerá no menu de aplicativos do sistema.

---

## 3. Alternativa portátil: usar o `.AppImage` (sem instalar)

Se preferir não instalar via `.deb` ou estiver em outra distribuição Linux 64 bits, baixe o arquivo `.AppImage` da aba **Releases**:

1. Clique com o botão direito no arquivo `.AppImage` e abra **Propriedades** → aba **Permissões** → marque **Permitir executar o arquivo como um programa** (ou rode no terminal: `chmod +x Ger-Estoque_*.AppImage`).
2. Dê um **clique duplo** no arquivo `.AppImage` para abrir o Ger Estoque.

> **Dica:** Em versões mais recentes do Ubuntu/Lubuntu (22.04+), se o `.AppImage` não abrir no clique duplo, instale o suporte FUSE com `sudo apt install libfuse2` ou use a opção recomendada `.deb`.

---

## 4. Liberar a porta do App Mobile no Firewall (somente se o UFW estiver ativo)

Se você usa o Ger Estoque apenas no computador, pule esta etapa.

Para conectar o **App Mobile** pelo Wi-Fi da loja, o computador precisa aceitar conexões locais na porta **4848**. No Lubuntu/Ubuntu/Mint, o firewall padrão (UFW) costuma vir desligado; se você o ativou, libere a porta com um único comando no Terminal:

```bash
sudo ufw allow 4848/tcp
```

Para conferir se o firewall está ativo ou se a regra entrou:

```bash
sudo ufw status
```

Se aparecer `Status: inactive`, não é preciso fazer nada — a rede local já está livre para o pareamento.

---

## Próximos passos

- Para conectar seu celular Android no Wi-Fi da loja, leia [Conectar Celular Offline](CONECTAR-CELULAR-OFFLINE.md).
- Para saber mais sobre backups e verificação de integridade, leia [Segurança e Privacidade](SEGURANCA-E-PRIVACIDADE.md).
