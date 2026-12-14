# Segurança, Privacidade e Backups

O **Ger Estoque 0.1.1** foi desenhado com uma regra simples: **os dados do seu comércio pertencem somente a você e ficam apenas no seu computador**.

---

## 1. Arquitetura 100% Local (Offline)

- **Sem nuvem e sem rastreamento:** o cadastro de produtos, preços, estoque, vendas e relatórios ficam salvos localmente na sua máquina.
- **Zero dependência externa:** sua loja não fica parada se a internet cair ou se algum serviço externo sair do ar.
- **App Mobile restrito à rede local:** mesmo quando você ativa o aplicativo de celular, a comunicação acontece apenas dentro do Wi-Fi da loja, com pareamento temporário (QR Code de 2 minutos) e desligamento/revogação imediata no PC.

---

## 2. PIN do Dono

O **PIN do Dono** protege ações sensíveis no computador do caixa, como:

- Configurações do sistema e ativação/gerenciamento do App Mobile.
- Ajustes administrativos e operações restritas de gestão.
- Revogação de dispositivos pareados.

**Boas práticas:**
- Escolha um PIN que não seja óbvio (evite `1234` ou datas de nascimento).
- Não compartilhe o PIN do Dono com terceiros; use o pareamento separado caso precise liberar o celular de um atendente.

---

## 3. Backups automáticos e cópia externa

O Ger Estoque realiza **backups automáticos locais** do seu banco de dados para proteger contra quedas de energia ou falhas inesperadas.

> **Recomendação importante para todo comércio:** além do backup automático no próprio PC, copie periodicamente seu backup para um **pen drive** ou HD externo guardado em outro local. Se o disco rígido do computador queimar ou o PC for roubado, o pen drive garante a recuperação completa do seu estoque.

---

## 4. Auditoria de operações

O sistema mantém um **histórico de auditoria local** das movimentações e ações importantes, ajudando o dono a acompanhar quem alterou estoque, preços ou registros sensíveis no dia a dia.

---

## 5. Como verificar a integridade dos instaladores (`SHA256SUMS.txt`)

Todo lançamento oficial na aba **Releases** acompanha um arquivo chamado `SHA256SUMS.txt`. Ele contém a "impressão digital" (hash SHA-256) de cada instalador publicado (`.exe`, `.deb`, `.AppImage` e `.apk`).

Conferir esse código garante que o arquivo que você baixou não foi corrompido durante o download nem alterado por terceiros.

### No Windows (PowerShell)
1. Baixe o instalador e o arquivo `SHA256SUMS.txt` na mesma pasta (por exemplo, `Downloads`).
2. Abra o **PowerShell** nessa pasta e execute:
   ```powershell
   Get-FileHash ".\Ger Estoque_0.1.1_x64-setup.exe" -Algorithm SHA256
   ```
3. Compare o código exibido em `Hash` com a linha correspondente dentro do `SHA256SUMS.txt` (não faz diferença entre letras maiúsculas e minúsculas).

### No Linux (Terminal)
1. Baixe o instalador (`.deb` ou `.AppImage`) e o `SHA256SUMS.txt` na mesma pasta.
2. Abra o **Terminal** nessa pasta e execute:
   ```bash
   sha256sum -c SHA256SUMS.txt --ignore-missing
   ```
3. O terminal deve responder com o nome do arquivo seguido de **`OK`** (ou `SUCESSO`).

Se o código **não bater**, **não instale** o arquivo — apague e baixe novamente diretamente da aba oficial de **Releases**.
