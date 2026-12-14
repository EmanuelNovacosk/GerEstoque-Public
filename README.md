# Ger Estoque

**Sistema completo de Frente de Caixa (PDV) e Controle de Estoque para Windows e Linux — 100% offline, rápido e feito para o balcão do dia a dia.**

Projetado para mercadinhos, padarias, adegas, conveniências, distribuidoras e pequenos comércios que precisam de agilidade na hora da venda, mesmo sem internet e em computadores simples.

---

## Baixar Instalador (`v0.1.1`)

Clique abaixo para baixar a versão mais recente do instalador oficial na aba **Releases**:

**[Baixar Ger Estoque v0.1.1 (Windows x64 e Linux 64 bits)](../../releases/latest)**

- **Windows 10/11 (64 bits):** `Ger Estoque_0.1.1_x64-setup.exe` — [Guia Windows](./docs/SETUP-WINDOWS.md)
- **Linux 64 bits (Lubuntu, Ubuntu, Xubuntu, Linux Mint):** `Ger-Estoque_0.1.1_amd64.deb` ou `.AppImage` — [Guia Linux / Lubuntu](./docs/SETUP-LINUX-LUBUNTU.md)
- **App Mobile (`v0.1.0`, Wi-Fi Local Offline):** `Ger-Estoque-Mobile_0.1.0_android6+.apk` (Android 6.0+) ou via Safari no iPhone/iPad — [Repositório Ger Estoque Mobile](https://github.com/EmanuelNovacosk/GerEstoque-Mobile) · [Guia Conectar Celular Offline](./docs/CONECTAR-CELULAR-OFFLINE.md)
- **Verificação de integridade:** confira `SHA256SUMS.txt` nos anexos da Release — [Segurança e Privacidade](./docs/SEGURANCA-E-PRIVACIDADE.md)

> **Transparência comercial e escopo (`v0.1.1`):**
> - **Controle gerencial interno:** esta versão `0.1.1` **não emite NFC-e/cupom fiscal** e não substitui obrigações fiscais.
> - **Teste e licenciamento:** 30 dias grátis para avaliar na própria máquina (sem pedir cartão), por chave vinculada ao computador. Após o período de teste, a licença é contratada diretamente pelo suporte oficial com **7 dias de garantia de devolução**. Os Termos de Uso (EULA) e a Política de Privacidade (LGPD) completos ficam embutidos no aplicativo desde a primeira tela.

---

## Como o App Mobile funciona sendo 100% Offline

`PC da Loja  <── Wi-Fi local (roteador) ──>  Celular`

- **Sem internet e sem nuvem:** funciona usando apenas o roteador Wi-Fi da loja; seus dados nunca saem do computador.
- **Desativado por padrão:** só liga quando o dono autoriza com o **PIN do Proprietário**.
- **Pareamento seguro:** QR Code temporário de uso único (expira em 2 minutos) + perfis (`Leitor`, `Operador`, `Dono`) + botão **Revogar acesso** em 1 clique com registro na Auditoria.

---

## Capturas de Tela — Temas do Sistema

O **Ger Estoque** oferece 3 estilos visuais (todos compatíveis com modo **Claro**, **Escuro** e **Sistema**, ajuste de contraste e modo de movimento reduzido):

### Ger Estoque (Padrão)
Visual clássico limpo, equilibrado para o balcão do dia a dia (com preto AMOLED opcional em 120% de contraste).

![Ger Estoque — Tema Padrão](./assets/tema-padrao.png)

### Tema Vaca (Preto AMOLED / Branco)
Fundo preto AMOLED puro no modo escuro (e branco limpo no claro) com manchas orgânicas minimalistas na barra lateral e sininho suave ao finalizar vendas.

![Ger Estoque — Tema Vaca](./assets/tema-vaca.png)

### Tema Cachorro (Collie)
Paleta aconchegante em tons caramelo dourado, creme e marrom escuro, com acabamento minimalista e guizo alegre ao finalizar vendas.

![Ger Estoque — Tema Cachorro](./assets/tema-cachorro.png)

---

## Principais Recursos

### Frente de Caixa (PDV) Ágil
- **Modo Venda (`F11`):** tela limpa focada no balcão, com atalhos de teclado visíveis no rodapé (`F2` buscar, `F4` cliente/fiado, `F11` tela cheia, `F12` finalizar venda).
- **Leitor de código de barras USB:** funciona direto, sem instalação complicada, e suporta multiplicador rápido (ex.: `6*` + código).
- **Atalhos de Giro Rápido:** venda produtos sem código de barras (pão, gelo, bolacha caseira) em 1 clique.
- **Formas de pagamento:** Dinheiro (com cálculo automático de troco), PIX, Cartão e Fiado.

### Estoque e Compras
- **Cadastro completo:** foto opcional do produto, categoria colorida com troca em 1 clique na tabela, preço de custo, venda, estoque mínimo e controle de validade.
- **Importação de NF-e (XML):** dê entrada em notas de fornecedores automaticamente, com conversão de embalagens, categoria, foto e contas a pagar.
- **Combos e Kits:** crie combos com baixa automática dos itens da receita.
- **Etiquetas:** imprima etiquetas de prateleira e código de barras diretamente em papel branco.

### Clientes, Fiado e Financeiro
- **Caderneta digital (Fiado):** controle o saldo devedor de cada cliente sem papel e envie lembretes organizados.
- **Fluxo de Caixa:** abertura, reforço, sangria, fechamento com conferência e histórico de caixas.
- **Contas a Pagar e Relatórios:** acompanhe entradas, saídas, lucro e vencimentos em um só lugar.
- **Módulo Delivery (opcional):** ative ou oculte nas configurações conforme o seu negócio.

### Privacidade, Termos de Uso e LGPD
- **100% Offline e sem telemetria:** seus dados de vendas, estoque, clientes e financeiro ficam armazenados exclusivamente no seu computador.
- **Transparência desde o primeiro acesso:** Termos de Uso (EULA) e Política de Privacidade (LGPD) embutidos para leitura offline no primeiro acesso e disponíveis a qualquer momento em **Configurações → Licença → Documentos legais**.
- **Backup automático local:** cópias diárias automáticas no computador para proteger os dados da sua loja.

---

## Requisitos Mínimos

- **Sistema Operacional:** Windows 10/11 (64 bits) ou Linux 64 bits (Lubuntu, Ubuntu, Xubuntu e Linux Mint)
- **Memória RAM:** 2 GB ou superior *(recomenda-se validar o desempenho na própria máquina durante os 30 dias grátis)*
- **Espaço em disco:** ~100 MB livres
- **Internet:** não necessária para o funcionamento diário

---

## Como Instalar

1. Acesse a aba **[Releases](../../releases/latest)** e baixe o instalador para o seu sistema (`Ger Estoque_0.1.1_x64-setup.exe` no Windows ou `.deb` / `.AppImage` no Linux).
2. Execute o instalador e siga as instruções na tela (veja [SETUP-WINDOWS.md](./docs/SETUP-WINDOWS.md) ou [SETUP-LINUX-LUBUNTU.md](./docs/SETUP-LINUX-LUBUNTU.md)).
3. Abra o **Ger Estoque**, leia e aceite os Termos de Uso e Política de Privacidade e conclua a configuração inicial da sua loja em menos de 1 minuto.

---

## Licença

Este software é proprietário e distribuído apenas em formato instalável oficial.  
Consulte o arquivo [LICENSE](./LICENSE) para mais informações.
