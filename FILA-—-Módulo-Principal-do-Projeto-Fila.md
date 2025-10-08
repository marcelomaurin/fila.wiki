FILA é o aplicativo orquestrador do Projeto Fila. Ele centraliza a configuração do sistema de filas e coordena a comunicação entre:

Guichê (emissão/gestão de tickets e chamadas)

Painel (exibição das senhas em TVs/Android)

O Projeto Fila é Open Source e gratuito para uso. Algumas funcionalidades online podem ser pagas.

Objetivo

Apoiar micro e pequenas empresas, clínicas e hospitais no controle de atendimento por meio de filas e divulgação de informações em painéis.

Requisitos

Windows (32/64 bits)

Rede local estável (FILA, Guichê e Painel devem conseguir se comunicar)

Painel em TV/Android com IP fixo (recomendado)

Guichê instalado nos postos de atendimento

(Opcional) Impressora térmica suportada pelo Guichê — suporte priorizado: Elgin i9

Importante: o IP do Painel é configurado no Guichê. O FILA coordena a orquestração e as filas.

Instalação

Baixe/obtenha o executável FILA.

Copie para uma pasta com permissão de leitura/escrita (evite C:\Program Files se não tiver privilégios).

(Recomendado) Garanta que o Painel (TV/Android) tenha IP fixo.

Instale/prepare o Guichê nos postos que emitem/chamam senhas.

Configuração rápida

Abra o FILA e defina a estrutura:

Filas/Serviços (ex.: Geral, Preferencial, Exames)

Guichês (ex.: Guichê 1, Guichê 2, …)

(Opcional) Regras de prioridade/prefixos de senha

Painel:

Configure IP fixo na TV/Android.

No Guichê, informe o IP do Painel para que as chamadas apareçam na TV.

Rede:

Confirme que FILA/Guichê/Painel estão na mesma sub-rede ou com rotas/firewall liberados.

O Painel geralmente não requer configuração além do IP fixo; o vínculo com o Painel é feito no Guichê.

Uso (fluxo recomendado)

Inicie o FILA (servidor/coordenação).

Inicie o Painel (TV/Android com IP fixo).

Inicie o Guichê nos postos de atendimento.

Emissão de ticket (Guichê):

Imprima o ticket (se aplicável) e entregue ao usuário.

Chamada (Guichê):

Ao chamar uma senha, o Guichê envia o evento ao Painel.

O Painel exibe a chamada imediatamente.

Boas práticas

Verifique conectividade (ping) entre Guichê ↔ Painel.

Prefira rede cabeada para o Painel quando possível.

Antes do expediente, faça um teste de chamada.

Troubleshooting
Painel não exibe chamadas

Confirme o IP do Painel configurado no Guichê.

Verifique se estão na mesma rede e se o firewall permite tráfego entre os hosts.

Reinicie o Painel e refaça um teste de chamada.

Impressão falhando (no Guichê)

Verifique driver/porta/modelo (ex.: Elgin i9).

Teste impressão fora do sistema (utilitário do fabricante).

Cheque papel/bobina e energia.

Lentidão/queda de conexão

Teste estabilidade do Wi-Fi; use cabo se possível.

Evite NAT duplo/VLANs com broadcast bloqueado (se sua topologia usar).

Licença

O Projeto é Open Source com uso livre.

Redistribuição/modificação dependem de autorização prévia do fabricante (Maurinsoft).

A Maurinsoft reserva o direito de comercializar o software e não permite customizações não autorizadas (incluindo fontes).

Suporte / Contato

E-mail (técnico/comercial): marcelomaurinmartins@gmail.com

Assunto: “Suporte” (técnico) ou “Comercial” (customização)

WhatsApp: +55 16 98143-4112

Dúvidas em Português ou Inglês. Bugs são corrigidos; melhorias são avaliadas comercialmente.

Observações

O Projeto Fila aceita homologação de novos hardwares (impressoras, controladoras, IoT).
Interessados: enviar especificações/SDK/protocolo para análise.