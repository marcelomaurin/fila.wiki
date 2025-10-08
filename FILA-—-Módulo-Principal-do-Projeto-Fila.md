FILA — Módulo Principal (Projeto Fila)

FILA é o aplicativo orquestrador do Projeto Fila. Ele centraliza a configuração do sistema de filas e coordena a comunicação entre:

Guichê — emissão/gestão de tickets e chamadas

Painel — exibição das senhas em TVs/Android

O Projeto Fila é Open Source e gratuito para uso. Algumas funcionalidades online podem ser pagas.

Navegação

[[Instalação]]

[[Configuração]]

[[Uso]]

[[Troubleshooting]]

[[Homologação de Hardwares]]

[[Licença]]

[[Suporte]]

Visão Geral

Destinado a micro e pequenas empresas, clínicas e hospitais.

Auxilia no controle de atendimento por filas e na divulgação de informações via Painel.

Requisito crítico: definir IP fixo para a TV/Android (Painel) e configurar esse IP no Guichê.

Repositório

Repositórios e instaladores são separados por aplicação (FILA / Guichê / Painel). Consulte a organização do seu Git para os links de cada módulo.

Instalação.md
Instalação — FILA
Requisitos

Windows (32/64 bits)

Rede local estável (FILA, Guichê e Painel precisam se comunicar)

(Opcional) Impressora térmica suportada pelo Guichê (prioridade: Elgin i9)

Passos

Obtenha o executável FILA (pasta/artefato do módulo no Git).

Copie para uma pasta com permissão de leitura/escrita.

Evite C:\Program Files se não tiver privilégios elevados.

Instale/prepare os outros módulos conforme necessário:

Painel em TV/Android (defina IP fixo).

Guichê nos postos de atendimento.

Primeira execução: abra o FILA para criar/validar suas configurações básicas.

Configuração.md
Configuração — FILA
Rede

Painel (TV/Android): defina IP fixo.

Guichê: configure o IP do Painel (para que as chamadas apareçam na TV).

Topologia: garanta que FILA/Guichê/Painel estejam na mesma sub-rede ou com rotas/firewall liberados.

Filas e Guichês

No FILA, cadastre:

Filas/Serviços (ex.: Geral, Preferencial, Exames)

Guichês (ex.: Guichê 1, Guichê 2, …)

(Opcional) Regras de prioridade e prefixos de senha (ex.: A001, P001)

Impressão (operada via Guichê)

Instale a impressora térmica (ex.: Elgin i9).

Teste a impressão no utilitário do fabricante.

No Guichê, selecione modelo/porta corretos.

Dica: O Painel geralmente não requer configuração além do IP fixo. O vínculo com o Painel é feito no Guichê.

Uso.md
Uso — FILA
Fluxo recomendado

Inicie FILA (servidor/orquestração).

Inicie o Painel (TV/Android com IP fixo).

Inicie o Guichê nos postos de atendimento.

Emissão de ticket (no Guichê): imprime e entrega ao usuário.

Chamada (no Guichê): ao chamar, o evento é enviado ao Painel, que exibe a senha.

Boas práticas

Antes do expediente, faça um teste de chamada.

Prefira rede cabeada para o Painel quando possível.

Monitore a conectividade (ping) Guichê ↔ Painel.

Troubleshooting.md
Troubleshooting — FILA
Painel não exibe chamadas

Verifique IP do Painel configurado no Guichê.

Confirme que estão na mesma rede/sub-rede.

Libere o tráfego no firewall.

Reinicie o Painel e refaça um teste de chamada pelo Guichê.

Impressão falhando (no Guichê)

Confirme driver/porta/modelo (ex.: Elgin i9).

Teste impressão no utilitário do fabricante.

Verifique papel/bobina e alimentação.

Lentidão/quedas

Avalie estabilidade do Wi-Fi; use cabo se possível.

Evite NAT duplo ou VLANs que bloqueiem broadcast/mensageria (se sua topologia usar).

Outras dúvidas

Veja também: [[Suporte]] e [[FAQ do projeto no seu repositório principal]] (se houver).

Homologação de Hardwares.md
Homologação de Hardwares — FILA

O Projeto Fila está aberto a homologar novos hardwares (impressoras, controladoras, IoT etc.).
Se você é fabricante/desenvolvedor e deseja integrar seu dispositivo:

Entre em contato (ver [[Suporte]])

Envie especificações/SDK/driver e protocolo de comunicação

Será combinado um roteiro de testes e critérios de validação

Suporte atual priorizado para Elgin i9.

Licença.md
Licença — FILA

O Projeto é Open Source e permite uso livre (sem taxas/mensalidades).

Redistribuição/modificação dependem de autorização prévia do fabricante (Maurinsoft).

A Maurinsoft reserva-se o direito de venda/comercialização e não permite customizações não autorizadas (inclusive fontes).

Para customizações comerciais, entre em contato (ver [[Suporte]]).

Suporte.md
Suporte — FILA

Em caso de dúvidas/dificuldades, entre em contato. Normalmente a resposta é feita por post público direcionado a você.

Idiomas: Português e Inglês

Bugs: serão corrigidos

Melhorias: avaliadas comercialmente

Contato técnico e comercial

Email: marcelomaurinmartins@gmail.com

Assunto: “Suporte” (técnico) ou “Comercial” (customização)

WhatsApp: +55 16 98143-4112