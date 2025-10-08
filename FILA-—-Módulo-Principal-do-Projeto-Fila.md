# FILA — Documentação do Módulo

**FILA** é o aplicativo **orquestrador** do Projeto Fila. Centraliza a configuração do sistema de filas e coordena a comunicação entre:
- **Guichê** — emissão/gestão de tickets e chamadas  
- **Painel** — exibição das senhas em TVs/Android

> O Projeto Fila é **Open Source** e gratuito para uso. Algumas funcionalidades **online** podem ser **pagas**.

---

## 1. Visão Geral

O módulo **FILA** foi criado para auxiliar **micro e pequenas empresas**, **clínicas** e **hospitais** no **controle de atendimento** e na **divulgação de informações** em painéis.  
Ele é o **núcleo** do sistema: mantém a organização das filas, integra com o **Guichê** (onde as senhas são emitidas/chamadas) e com o **Painel** (onde as chamadas são exibidas).

---

## 2. Arquitetura

```text
[FILA]  <— coordena —>  [Guichê(s)]  <— publica chamadas —>  [Painel (TV/Android)]
```
- **FILA**: núcleo/orquestração do sistema de filas.  
- **Guichê**: emissão de tickets, chamadas de senhas e envio de eventos para o Painel.  
- **Painel**: exibe as senhas chamadas. **Recomendado** usar **IP fixo**.

> **Importante:** o **IP do Painel** é configurado **no Guichê**.

---

## 3. Requisitos

- **Sistema Operacional:** Windows (32/64 bits)  
- **Rede:** conectividade local estável entre **FILA**, **Guichê** e **Painel**  
- **Painel:** TV/Android com **IP fixo**  
- **Guichê:** instalado nos postos de atendimento  
- **Impressora térmica** (operada pelo Guichê) — **prioridade de suporte:** **Elgin i9**

---

## 4. Instalação

1. **Obtenha** o executável **FILA** (artefato do módulo no seu repositório/distribuição).  
2. **Copie** para uma pasta com **permissões de leitura/escrita**.  
   - Evite `C:\Program Files` caso não possua privilégios elevados.  
3. **Instale/prepare** os demais módulos conforme sua operação:  
   - **Painel** (TV/Android): defina **IP fixo**.  
   - **Guichê**: instale nos postos de atendimento onde serão emitidos e chamados os tickets.  
4. **Primeira execução:** abra o **FILA** e realize o cadastro básico (filas/guichês).

---

## 5. Configuração

### 5.1 Rede
- **Painel:** configure **IP fixo** na TV/Android.  
- **Guichê:** informe o **IP do Painel** para exibição imediata das chamadas.  
- **Topologia:** garanta que os módulos estejam na **mesma sub-rede** ou com **rotas/firewall** liberados (tráfego entre hosts).

### 5.2 Filas e Guichês (no FILA)
- **Filas/Serviços** (ex.: Geral, Preferencial, Exames)  
- **Guichês** (ex.: Guichê 1, Guichê 2, …)  
- (Opcional) **Regras** de prioridade e **prefixos** (ex.: `A001`, `P001`)

### 5.3 Painel (TV/Android)
- Execute o **Painel** na TV/Android com **IP fixo**.  
- A referência ao Painel é feita **no Guichê** pelo IP.  
- Verifique conectividade (ping Guichê → Painel).

### 5.4 Impressora (via Guichê)
- Instale e **teste** a impressora térmica (ex.: **Elgin i9**) no sistema operacional.  
- No **Guichê**, selecione o **modelo/porta** corretos (quando aplicável).  
- Realize um **teste de impressão** antes do expediente.

---

## 6. Uso (Fluxo Operacional)

1. **Inicie o FILA** — núcleo/orquestração.  
2. **Inicie o Painel** — TV/Android com **IP fixo**.  
3. **Inicie o Guichê** — nos postos de atendimento.  
4. **Emissão de ticket** (Guichê) — imprimir e entregar ao usuário.  
5. **Chamada de senha** (Guichê) — envia o evento ao Painel, que **exibe a senha** imediatamente.

---

## 7. Boas Práticas

- Faça um **teste de chamada** antes do expediente.  
- Prefira **rede cabeada** para o Painel quando possível.  
- Monitore conectividade (ex.: `ping`) entre **Guichê ↔ Painel**.  
- Evite **NAT duplo** e VLANs que bloqueiem **broadcast/mensageria** (caso sua topologia utilize).

---

## 8. Troubleshooting

### Painel não exibe chamadas
- Confirme o **IP do Painel** configurado no **Guichê**.  
- Verifique se estão na **mesma rede/sub-rede** e se o **firewall** libera o tráfego.  
- Reinicie o Painel e realize um **teste de chamada**.

### Impressão falhando (no Guichê)
- Verifique driver/porta/modelo (ex.: **Elgin i9**).  
- Teste impressão via utilitário do fabricante.  
- Cheque bobina/papel e alimentação.

### Lentidão ou quedas
- Avalie a estabilidade do Wi-Fi; use **cabo** quando possível.  
- Revise regras de rede que possam limitar **broadcast** ou portas necessárias.

---

## 9. Homologação de Hardwares

O Projeto FILA está aberto a **homologar novos hardwares** (impressoras, controladoras, IoT etc.).  
Se você é fabricante/desenvolvedor e quer integrar seu dispositivo:

1. Entre em contato (ver **[Suporte / Contato](#11-suporte--contato)**).  
2. Envie **especificações, SDK/driver e protocolo** de comunicação.  
3. Combinaremos um **roteiro de testes** e critérios de validação.

> Suporte atual priorizado para **Elgin i9**.

---

## 10. Licença

- O Projeto é **Open Source** com **uso livre** (sem taxas/mensalidades).  
- **Redistribuição/modificação** dependem de **autorização prévia** do fabricante (**Maurinsoft**).  
- A **Maurinsoft** reserva-se o direito de **venda/comercialização** e **não permite** customizações não autorizadas (inclui fontes).

---

## 11. Suporte / Contato

- **E-mail (técnico/comercial):** `marcelomaurinmartins@gmail.com`  
  - Assunto: “**Suporte**” (técnico) ou “**Comercial**” (customização)  
- **WhatsApp:** `+55 16 98143-4112`

> Dúvidas em **Português** ou **Inglês**. **Bugs** são corrigidos; **melhorias** são avaliadas comercialmente.
