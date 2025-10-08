O **Painel Desktop** é o aplicativo responsável por **exibir as senhas chamadas** em monitores/TVs.  
Ele **recebe eventos do Guichê** (e/ou do módulo FILA, conforme sua instalação) e apresenta as informações ao público,
com foco em **visibilidade, estabilidade** e **baixa necessidade de configuração**.

> O Projeto Fila é **Open Source** e gratuito para uso. Algumas funcionalidades **online** podem ser **pagas**.

---

## Visão Geral

- **Função principal:** mostrar, em tempo real, as **senhas chamadas**, o **guichê**, e (opcionalmente) mensagens/avisos.  
- **Integrações:**  
  - **Guichê:** envia as chamadas para o Painel Desktop.  
  - **FILA (núcleo/orquestração):** pode centralizar regras/cadastros, conforme seu ambiente.  
- **Operação típica:** o atendente realiza a chamada no Guichê → o Painel Desktop exibe a chamada na tela.

> Para instalações **multitelas**, é possível rodar um Painel por tela/TV, apontando cada Guichê para o Painel desejado.

---

## Requisitos

- **Windows** (32/64 bits).  
- **PC/mini-PC** ligado à **TV/monitor** via HDMI/DisplayPort (ou o monitor do próprio PC).  
- **Rede local estável** (mesma sub-rede do Guichê e do FILA).  
- **Áudio** (opcional) para *beep* de chamada; alto-falantes ou som da TV.  
- **Permissões** para manter o aplicativo em execução (energia/tela sem suspensão).

**Recomendações de tela:**
- Resolução **1920×1080 (Full HD)** ou superior.  
- **Escala de exibição** do Windows em **100%** para evitar cortes de layout.  
- Modo **paisagem** (horizontal).

---

## Instalação

1. **Obtenha** o executável **Painel Desktop**.  
2. **Copie** para uma pasta com **permissões de leitura/escrita** (evite `C:\Program Files` se não tiver privilégios).  
3. (Opcional) **Crie um atalho na Inicialização** do Windows para abrir o Painel automaticamente no login.  
4. **Conecte** o PC à **TV/monitor** e ajuste a resolução/escala conforme as recomendações.

> Dica: para instalações dedicadas, defina um **usuário do Windows** que só executa o Painel em tela cheia ao iniciar.

---

## Configuração

### Rede
- Defina **IP fixo** (ou nome de host estável) para o computador que executa o **Painel Desktop**.  
- No **Guichê**, **configure o IP/host do Painel** (e porta/protocolo, conforme o seu build).  
- Garanta que **firewalls/antivírus** permitam a comunicação entre **Guichê ↔ Painel** (e **FILA**, se aplicável).

### Exibição
- **Tela cheia**: utilize o modo de tela cheia do aplicativo (quando disponível).  
- **Layout**: selecione tema/fonte/tamanho adequados ao ambiente (quando disponível no seu build).  
- **Multi-monitor**: escolha em qual tela abrir (primária ou secundária).  
- **Energia**: defina o plano de energia para **não suspender** o PC e **não desligar** vídeo durante o expediente.

### Áudio (opcional)
- Habilite o toque/alerta de chamada se o ambiente demandar aviso sonoro.  
- Ajuste **volume** no sistema e na TV.

> O Painel Desktop costuma **não exigir configuração complexa**; o mais importante é o **endereço do Painel no Guichê**.

---

## Uso

1. **Inicie o Painel Desktop**.  
2. **Confirme conexão** com o Guichê (ex.: a primeira chamada de teste deve aparecer).  
3. **Mantenha o app visível** (tela cheia) durante o expediente.  
4. **Chamada**: ao chamar no **Guichê**, a **senha** e o **guichê** aparecem no Painel.  
5. (Opcional) **Mensagens/avisos**: exiba comunicados institucionais quando suportado.

**Boas práticas de operação**
- Teste uma chamada **antes de abrir ao público**.  
- Verifique **latência** visual/sonora após cada atualização ou troca de rede.  
- Em ambientes muito iluminados, aumente **contraste** e **tamanho de fonte**.

---

## Troubleshooting

### Painel não mostra chamadas
- Verifique o **IP/host do Painel** configurado no **Guichê**.  
- Confirme que estão na **mesma sub-rede** e que **firewalls** permitem o tráfego.  
- Reinicie o Painel e faça uma **chamada de teste** pelo Guichê.

### Tela cortada ou fontes grandes demais
- Ajuste a **resolução** para **1920×1080** e a **escala do Windows** para **100%**.  
- Desative *overscan* na TV, se houver.

### Sem som no alerta
- Verifique **volume** do Windows/TV e se o **áudio** está habilitado no Painel.  
- Teste alto-falantes/cabos.

### Lentidão/quedas
- Prefira **rede cabeada**; evite Wi-Fi instável.  
- Evite **NAT duplo**/VLANs que bloqueiem broadcast (conforme seu build/protocolo).  
- Avalie antivírus/firewall que possam inspecionar/conter o tráfego.

---

## Licença

- O Projeto é **Open Source** com **uso livre** (sem taxas/mensalidades).  
- **Redistribuição/modificação** dependem de **autorização prévia** do fabricante (**Maurinsoft**).  
- A **Maurinsoft** reserva-se o direito de **venda/comercialização** e **não permite** customizações não autorizadas (inclui fontes).

---

## Suporte / Contato

- **E-mail (técnico/comercial):** `marcelomaurinmartins@gmail.com`  
  - Assunto: “**Suporte**” (técnico) ou “**Comercial**” (customização)  
- **WhatsApp:** `+55 16 98143-4112`

> Dúvidas em **Português** ou **Inglês**. **Bugs** são corrigidos; **melhorias** são avaliadas comercialmente.
"""

path = "/mnt/data/PAINEL_DESKTOP_Documentacao.md"
with open(path, "w", encoding="utf-8") as f:
    f.write(content)

path