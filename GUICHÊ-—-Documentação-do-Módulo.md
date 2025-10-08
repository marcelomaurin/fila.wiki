

O **Guichê** é o aplicativo utilizado pelos atendentes para **emitir tickets** e **chamar senhas**.  
Ele se comunica com o **Painel** (TV/Android) para exibir as chamadas e integra-se ao módulo **FILA** (orquestrador) para manter a organização das filas.

> O Projeto Fila é **Open Source** e gratuito para uso. Algumas funcionalidades **online** podem ser **pagas**.

---

## 1. Visão Geral

- **Função principal:** emissão de tickets e realização de chamadas de senhas por **guichês** (postos de atendimento).  
- **Integrações:**  
  - **Painel:** recebe os eventos de chamada e os exibe ao público.  
  - **FILA:** núcleo/orquestração do sistema de filas (cadastros de filas/guichês, regras, etc.).  
- **Operação típica:** o atendente emite tickets (com prefixos/tipos configurados) e realiza as chamadas conforme a ordem definida.

---

## 2. Requisitos

- **Windows** (32/64 bits).  
- **Rede local estável** entre **Guichê**, **Painel** e **FILA**.  
- **Painel** (TV/Android) com **IP fixo** (recomendado).  
- **Impressora térmica** para impressão de tickets (quando aplicável).  
  - Suporte priorizado: **Elgin i9**.

> Garanta que **Guichê**, **Painel** e **FILA** estejam na **mesma sub-rede** ou com rotas/firewall liberados.

---

## 3. Instalação

1. **Obtenha** o executável **Guichê** (artefato do módulo no seu repositório/distribuição).  
2. **Instale os drivers** da impressora térmica (ex.: **Elgin i9**).  
3. **Defina IP fixo** no dispositivo/TV que executa o **Painel**.  
4. (Se aplicável) **Aponte o Guichê** para o **FILA** (servidor/orquestração) conforme sua infraestrutura.  
5. **Teste de rede:** confirme conectividade (ping) **Guichê → Painel** e **Guichê → FILA**.

---

## 4. Configuração

### 4.1 Rede
- **Painel (TV/Android):** defina **IP fixo**.  
- **Guichê:** configure o **IP do Painel** para que as chamadas apareçam imediatamente na TV.  
- (Se aplicável) **Endereço do FILA:** informe o host/porta conforme sua instalação.

> **Protocolo de comunicação:** depende do build do seu projeto (HTTP/WebSocket/Socket/UDP). Ajuste conforme documentação interna do seu pacote.

### 4.2 Impressora
- **Modelo:** selecione (ex.: **Elgin i9**).  
- **Porta:** USB/COM/LPT/Rede (conforme o driver).  
- **Largura do papel:** 58mm ou 80mm (conforme impressora).  
- **Codepage/acentuação:** configure para a tabela compatível com seu modelo/driver.  
- **Teste de impressão:** execute um teste antes do expediente.

### 4.3 Filas / Tipos / Prefixos
- **Filas/Serviços:** ex.: Geral, Preferencial, Exames.  
- **Tipos:** numéricos/categorização conforme sua operação (se aplicável).  
- **Prefixos de senha:** ex.: `A001` (Geral), `P001` (Preferencial).  
- **Regras de prioridade:** configure conforme políticas internas (se disponível no seu build).

---

## 5. Uso (Rotinas do Atendente)

1. **Emitir ticket**  
   - Selecione **fila/serviço** e, se aplicável, o **tipo/prefixo**.  
   - Imprima o ticket (verifique dados de fila, número e data/hora).

2. **Chamar senha**  
   - **Próxima senha** na fila atual.  
   - (Opcional) **Chamar novamente** (repetição da última chamada).  
   - (Opcional) **Chamar específica** (informe a senha).

3. (Opcional) **Transferir** ou **cancelar** senhas  
   - Se sua instalação permitir, utilize as ações de transferência entre filas/cancelamento.

4. **Fechamento**  
   - No final do expediente, regularize chamadas pendentes.  
   - Gere relatórios (se aplicável ao seu build).

> **Dica:** mantenha aberta a janela/aba de monitoramento do Painel para aferir tempo de resposta e estabilidade.

---

## 6. Boas Práticas

- **Conectividade:** valide **ping** entre **Guichê ↔ Painel** e **Guichê ↔ FILA**.  
- **Rede cabeada:** preferível para o Painel.  
- **Codepage/acentuação:** ajuste na impressora para evitar caracteres incorretos.  
- **Backup:** caso o Guichê escreva em arquivo local (logs/tickets), defina uma pasta com backup periódico.  
- **Operação multi-guichês:** alinhe regras de atendimento (ordem, preferenciais, interrupções) com a equipe.

---

## 7. Troubleshooting

### Painel não exibe chamadas
- Verifique o **IP do Painel** configurado no **Guichê**.  
- Confirme que **Guichê** e **Painel** estão na **mesma rede** e que o **firewall** não bloqueia a porta do serviço.  
- Reinicie o Painel e refaça um **teste de chamada**.

### Impressão falhando
- Teste a impressora no utilitário do fabricante.  
- Confirme **modelo/porta/largura do papel**.  
- Verifique **codepage**/acentos e a **bobina/papel**.  
- Reinstale/atualize drivers, se necessário.

### Sem comunicação com FILA (quando usado)
- Confirme **host/porta** do **FILA**.  
- Verifique **firewall/antivírus**.  
- Teste **ping** e, se aplicável, **telnet**/`curl` para a porta do serviço.

### Perfis/tipos incorretos no ticket
- Revise cadastros de **filas/tipos/prefixos** no **FILA** e a configuração ativa no **Guichê**.

---

## 8. Licença

- O Projeto é **Open Source** com **uso livre** (sem taxas/mensalidades).  
- **Redistribuição/modificação** dependem de **autorização prévia** do fabricante (**Maurinsoft**).  
- A **Maurinsoft** reserva-se o direito de **venda/comercialização** e **não permite** customizações não autorizadas (inclui fontes).

---

## 9. Suporte / Contato

- **E-mail (técnico/comercial):** `marcelomaurinmartins@gmail.com`  
  - Assunto: “**Suporte**” (técnico) ou “**Comercial**” (customização)  
- **WhatsApp:** `+55 16 98143-4112`

> Dúvidas em **Português** ou **Inglês**. **Bugs** são corrigidos; **melhorias** são avaliadas comercialmente.
"""

path = "/mnt/data/GUICHE_Documentacao.md"
with open(path, "w", encoding="utf-8") as f:
    f.write(content)

path
