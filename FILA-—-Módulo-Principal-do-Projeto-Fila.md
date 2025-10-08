FILA — Módulo Principal (Projeto Fila)

FILA é o aplicativo orquestrador do Projeto Fila. Centraliza a configuração do sistema de filas e coordena a comunicação entre:

Guichê — emissão/gestão de tickets e chamadas

Painel — exibição das senhas em TVs/Android

O Projeto Fila é Open Source e gratuito para uso. Algumas funcionalidades online podem ser pagas.

Sumário

[Objetivo](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#objetivo)

[Arquitetura (visão geral)](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#arquitetura-vis%C3%A3o-geral)

[Requisitos](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#requisitos)

[Instalação](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#instala%C3%A7%C3%A3o)

[Configuração](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#configura%C3%A7%C3%A3o)

[Rede](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#rede)

[Filas e guichês](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#filas-e-guich%C3%AAs)

[Impressão (via Guichê)](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#impress%C3%A3o-via-guich%C3%AA)

[Uso (fluxo recomendado)](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#uso-fluxo-recomendado)

[Boas práticas](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#boas-pr%C3%A1ticas)

[Troubleshooting](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#troubleshooting)

[Homologação de hardwares](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#homologa%C3%A7%C3%A3o-de-hardwares)

[Licença](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#licen%C3%A7a)

[Suporte / Contato](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#suporte--contato)

Objetivo

Apoiar micro e pequenas empresas, clínicas e hospitais no controle de atendimento por meio de filas e na divulgação de informações em painéis (TV/Android).

Arquitetura (visão geral)
[FILA]  <—— coordena ——>  [Guichê(s)]  <—— envia chamadas ——>  [Painel (TV/Android)]


FILA: núcleo/orquestração do sistema de filas.

Guichê: emissão de tickets e chamadas; precisa saber o IP do Painel.

Painel: exibe as senhas chamadas; recomenda-se IP fixo.

Importante: a configuração do IP do Painel é feita no Guichê.

Requisitos

Windows (32/64 bits)

Rede local estável (FILA, Guichê e Painel devem se comunicar)

Painel (TV/Android) com IP fixo

Guichê instalado nos postos de atendimento

(Opcional) Impressora térmica suportada pelo Guichê — suporte priorizado: Elgin i9

Instalação

Obtenha o executável FILA (artefato do módulo no seu repositório/pasta de distribuição).

Copie para uma pasta com permissão de leitura/escrita.

Evite C:\Program Files se não tiver privilégios elevados.

Prepare os demais módulos, se aplicável:

Painel: configurar IP fixo na TV/Android.

Guichê: instalar nos postos de atendimento.

Configuração
Rede

Defina IP fixo na TV/Android onde roda o Painel.

No Guichê, configure o IP do Painel para que as chamadas apareçam imediatamente na TV.

Certifique-se de que FILA, Guichê e Painel estão na mesma sub-rede ou com rotas/firewall liberados para comunicação.

Filas e guichês

No FILA, cadastre/ajuste:

Filas/Serviços (ex.: Geral, Preferencial, Exames)

Guichês (ex.: Guichê 1, Guichê 2, …)

(Opcional) Regras de prioridade e prefixos de senha (ex.: A001, P001)

Impressão (via Guichê)

Instale e teste a impressora térmica (ex.: Elgin i9) no sistema operacional.

No Guichê, selecione modelo/porta corretos (quando aplicável).

Realize um teste de impressão antes do expediente.

Uso (fluxo recomendado)

Inicie o FILA (núcleo/orquestração).

Inicie o Painel (TV/Android com IP fixo).

Inicie o Guichê nos postos de atendimento.

Emissão de ticket (no Guichê): imprimir e entregar ao usuário.

Chamada (no Guichê): ao chamar, o Guichê envia o evento ao Painel, que exibe a senha.

Boas práticas

Antes do expediente, faça um teste de chamada para validar rede e exibição.

Prefira rede cabeada para o Painel quando viável.

Monitore a conectividade (ex.: ping) entre Guichê ↔ Painel.

Evite NAT duplo e VLANs que bloqueiem broadcast/mensageria (se a topologia usar esses recursos).

Troubleshooting
Painel não exibe chamadas

Confirme o IP do Painel configurado no Guichê.

Verifique se estão na mesma rede/sub-rede e se o firewall libera o tráfego.

Reinicie o Painel e refaça um teste de chamada.

Impressão falhando (no Guichê)

Verifique driver/porta/modelo (ex.: Elgin i9).

Teste impressão no utilitário do fabricante.

Cheque bobina/papel e energia.

Lentidão/quedas

Avalie a estabilidade do Wi-Fi; use cabo quando possível.

Revise regras de rede que possam limitar broadcast ou portas necessárias.

Homologação de hardwares

O Projeto Fila está aberto a homologar novos hardwares (impressoras, controladoras, IoT etc.).
Se você é fabricante/desenvolvedor e deseja integrar seu dispositivo:

Entre em contato (ver [Suporte / Contato](https://github.com/marcelomaurin/fila/wiki/FILA-%E2%80%94-M%C3%B3dulo-Principal-do-Projeto-Fila/_edit#suporte--contato)
).

Envie especificações/SDK/driver e protocolo de comunicação.

Um roteiro de testes e critérios de validação serão combinados.

Suporte atual priorizado para Elgin i9.

Licença

O Projeto é Open Source e permite uso livre (sem taxas/mensalidades).

Redistribuição/modificação dependem de autorização prévia do fabricante (Maurinsoft).

A Maurinsoft reserva-se o direito de venda/comercialização e não permite customizações não autorizadas (inclui fontes).

Suporte / Contato

E-mail (técnico/comercial): marcelomaurinmartins@gmail.com

Assunto: “Suporte” (técnico) ou “Comercial” (customização)

WhatsApp: +55 16 98143-4112

Dúvidas em Português ou Inglês. Bugs são corrigidos; melhorias são avaliadas comercialmente.