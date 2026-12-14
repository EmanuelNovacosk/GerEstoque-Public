# Como conectar o Celular Offline (App Mobile)

O **App Mobile do Ger Estoque** funciona **100% offline**, usando apenas o **Wi-Fi da sua loja**. Os dados saem do seu computador direto para o celular, sem passar por nuvem e sem gastar internet.

```text
[ PC do Caixa ]  <── Wi-Fi da Loja (mesma rede) ──>  [ Celular Android ]
```

---

## Antes de começar

Confira estes 3 pontos rápidos:

1. **Mesmo Wi-Fi:** o computador e o celular precisam estar conectados na mesma rede da loja (pode ser PC no cabo de rede ligado no mesmo roteador do Wi-Fi do celular).
2. **App Android instalado:** baixe e instale o arquivo `.apk` da versão `0.1.1` disponível na aba **Releases**.
3. **Firewall liberado no PC:**
   - No **Windows**, clique em **"Permitir acesso"** (rede Privada) quando o Firewall perguntar. Veja [Guia Windows](SETUP-WINDOWS.md).
   - No **Linux**, se usar UFW ativo, libere com `sudo ufw allow 4848/tcp`. Veja [Guia Linux / Lubuntu](SETUP-LINUX-LUBUNTU.md).

---

## Passo a passo para parear o celular

Por segurança, a conexão mobile vem **desativada por padrão** no Ger Estoque.

### Passo 1 — Ativar com o PIN do Dono no computador
1. Abra o **Ger Estoque** no computador.
2. Acesse a área de **App Mobile** nas configurações do sistema.
3. Digite o **PIN do Dono** para autorizar a ativação do servidor local da loja.
4. Ative a chave do **App Mobile Offline**.

### Passo 2 — Gerar o QR Code de pareamento (válido por 2 minutos)
1. Clique em **Parear novo celular** (ou **Gerar QR Code**).
2. Escolha o perfil de acesso desse aparelho (por exemplo: balcão/leitor ou acesso do dono).
3. Um **QR Code** vai aparecer na tela do computador com contagem regressiva de **2 minutos**.

```text
+------------------------------------------+
|  Ger Estoque — Parear Celular            |
|                                          |
|           [  QR CODE AQUI  ]             |
|                                          |
|   Expira em: 01:58  (uso único)          |
+------------------------------------------+
```

> Se passar dos 2 minutos sem ler, o código expira automaticamente por segurança. Basta clicar para gerar outro.

### Passo 3 — Ler o QR Code no celular
1. Abra o **App Mobile do Ger Estoque** no celular Android.
2. Toque em **Conectar ao PC (Ler QR Code)**.
3. Aponte a câmera do celular para o QR Code na tela do computador.
4. Em poucos segundos, o celular confirma a conexão e já está pronto para usar.

---

## O que dá para fazer no celular

- **Leitor de código de barras sem fio:** use a câmera do celular para bipar produtos no balcão ou no depósito e enviar direto para o PC do caixa.
- **Consulta rápida de preço e estoque:** caminhe pela loja conferindo preço e quantidade disponível de qualquer produto sem precisar ir até o computador.
- **Resumo do Dono:** acompanhe vendas do dia, movimentação e situação do estoque direto da palma da mão dentro da loja.

---

## Como revogar o acesso em 1 clique

Se um celular for perdido, trocado ou se um funcionário não trabalhar mais na loja:

1. No computador, abra a tela de **App Mobile** (com o **PIN do Dono**).
2. Localize o celular na lista de aparelhos conectados.
3. Clique em **Revogar acesso** (1 clique).

Na mesma hora o celular perde a permissão e não consegue mais consultar dados nem enviar leituras para o computador.

---

## Dúvidas rápidas

- **"A internet da loja caiu. O celular para de funcionar?"**
  Não! Se o roteador Wi-Fi continuar ligado na tomada, o PC e o celular continuam conversando normalmente sem internet.
- **"Posso acessar de casa pela internet?"**
  Não. Por decisão de segurança e privacidade, o Ger Estoque é 100% local e não expõe os dados da sua loja na internet.
- **"O celular não consegue conectar ao ler o QR Code."**
  Verifique se o celular não está no 4G/5G (dados móveis), se está no mesmo Wi-Fi do roteador do caixa e se o Firewall do PC foi liberado (veja os guias de [Windows](SETUP-WINDOWS.md) ou [Linux](SETUP-LINUX-LUBUNTU.md)).
