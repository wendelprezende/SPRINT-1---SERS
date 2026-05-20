FIAP | ChargeGrid Intelligence | EV Challenge 2026

--------------------------------------------------

Sprint 1 - Equipe 03 - Soluções em Energias Renováveis e Sustentáveis

--------------------------------------------------

Anna Karla – RM: 569604
Arthur Araújo – RM: 573308
Beatriz da Silva – RM: 570619
Daniel Alejandro – RM: 573075
Victor Hugo - RM: 573838
Wendel Pedro – RM: 573126

--------------------------------------------------

Introdução -

   A mobilidade elétrica é um dos eixos centrais da transição energética global. À medida que a eletrificação do transporte avança, a infraestrutura de carregamento de veículos elétricos torna-se um componente crítico tanto do ponto de vista operacional quanto da sustentabilidade. O nosso trabalho propõe uma solução integrada de gestão inteligente de eletropostos comerciais, o ChargeGrid Intelligence, desenvolvida no contexto do EV Challenge 2026, em parceria com a GoodWe.
   A proposta parte do princípio de que um eletroposto comercial eficiente não é apenas um ponto de carregamento, e sim um nó ativo dentro de uma rede de energia sustentável, capaz de otimizar o uso de fontes renováveis, reduzir desperdícios, distribuir cargas de forma inteligente e proporcionar experiência de alta qualidade ao usuário. Nesse sentido, os quatro pilares do ChargeGrid Intelligence: controle de demanda, protocolos abertos, tarifação/pagamento e aplicação de IA, alinham-se diretamente com os princípios de energias renováveis e sustentabilidade.


Pilares -

• Controle de demanda: distribuição inteligente de potência entre conectores, prevenindo sobrecargas e reduzindo custos.
• Protocolos abertos: uso de OCPP (Open Charge Point Protocol) e MODBUS para comunicação padronizada entre hardware e software.
• Tarifação e pagamento: cobrança dinâmica integrada via APIs, ajustada por horário, demanda e perfil do usuário.
• Aplicação de IA: previsão de picos, otimização de sessões e gestão preditiva da frota de carregadores.

Problemas centrais -

• Sobrecarga de energia em horários de pico (especialmente entre 17h e 19h, coincidindo com a tarifa de ponta elétrica).
• Dificuldade de cobrança e monetização sem plataforma integrada de pagamento.
• Experiência do usuário comprometida pela ausência de informações claras no eletroposto.
• Ineficiência no uso da energia pela ausência de inteligência no controle de potência.

Proposta justificada -

   A justificativa desta proposta se apoia em três eixos: sustentabilidade energética, eficiência operacional e viabilidade de negócio. Do ponto de vista sustentável, um sistema que evita sobrecargas, distribui cargas de forma inteligente e integra-se à geração solar fotovoltaica representa uma grande redução do desperdício energético e da dependência da rede elétrica convencional. Do ponto de vista operacional, a automação da tarifação, do controle de demanda e do monitoramento em tempo real elimina gargalos manuais e garante a escalabilidade do negócio. Do ponto de vista de mercado, o ChargeGrid Intelligence transforma o eletroposto em um produto competitivo e sustentável, com diferencial claro frente à concorrência.

Fundamentos aplicados à solução -

   Integração com geração fotovoltaica: a GoodWe, como fabricante de inversores solares, permite que os eletropostos sejam alimentados diretamente por painéis solares. O controle de demanda inteligente pode priorizar o uso de energia solar em horários de maior geração (período diurno), reduzindo o consumo da rede convencional e, consequentemente, a emissão de carbono associada.
   Eficiência energética: o balanceamento dinâmico de carga garante que a potência disponível seja utilizada de forma otimizada, sem desperdícios por ociosidade de infraestrutura ou por sobrecargas que forçam o desligamento de emergência. A redução de kWh desperdiçados é considerada uma contribuição sustentável.
   Gestão de pico de demanda: a tarifação dinâmica incentiva usuários a carregar seus veículos em horários fora de pico, redistribuindo a carga ao longo do dia. Isso alivia a rede elétrica nos horários mais críticos e favorece a estabilidade do sistema energético, conceito central na gestão de redes de energia sustentável.
   Redução do uso de carbono do transporte: ao facilitar e otimizar o carregamento de EVs, o sistema contribui diretamente para a eletrificação do transporte urbano, substituindo combustíveis fósseis por energia elétrica, preferencialmente de origem renovável. Cada sessão de recarga eficiente é uma redução mensurável de gás carbônico.

Solução 1 - Balanceamento Dinâmico de Carga
Descrição: Inclusão de controle de demanda que monitora a potência total consumida dos eletropostos via protocolo MODBUS. Quando a soma das potências utilizadas se aproxima de 80% da demanda contratada com a distribuidora de energia, o sistema distribui uma redução de potência proporcional a todos os conectores ativos via protocolo OCPP.
Funcionamento: O sistema realiza leituras contínuas em tempo real dos medidores elétricos de cada eletroposto. Um algoritmo de balanceamento calcula a distribuição ideal da potência disponível e envia comandos de ajuste para cada conector. O limite de 80% da demanda contratada serve como margem de segurança, garantindo que o pico nunca seja atingido.

Solução 2 - Plataforma de Tarifação Integrada
Descrição: Criação de um sistema de tarifação que define o preço da recarga com base em regras configuráveis pelo administrador: horário, pico de uso, perfil do usuário, e aciona a cobrança por API de pagamento (cartão, PIX e outros) no término da sessão. O sistema gera comprovantes com informações completas da sessão e permite sua impressão no eletroposto ou envio direto ao e-mail do cliente.
Funcionamento: A tarifação dinâmica integra os dados de horário e demanda em tempo real para calcular o preço por kWh de cada sessão. Em horários de pico elétrico (17h–19h), a tarifa é elevada para desincentivar o carregamento nesse período. Em horários de geração solar abundante (10h–14h), a tarifa pode ser reduzida, incentivando o uso de energia limpa diretamente disponível.

Solução 3 - Interface Transparente
Descrição: Desenvolvimento de uma interface transparente ao usuário que facilita e agiliza a utilização, exibindo informações da sessão atual (tempo restante, total carregado até o momento) e do veículo (nome, modelo, placa). A interface conta também com canal de suporte atendido por IA integrada ao sistema ChargeGrid.
Funcionamento: A interface exibe, em linguagem simples e visual acessível, os dados relevantes para cada perfil de usuário. O consumidor vê o custo estimado e o progresso da recarga; o operador visualiza a receita do dia e o status de cada conector; e o sistema de gestão monitora parâmetros técnicos (kW por conector, status OCPP, id de sessão). Os detalhes técnicos ficam ocultos em camadas específicas de acesso.

Solução 4 - Agendamento Inteligente e Precificação por Horário
Descrição: Implementação de um algoritmo responsável por realizar o agendamento do usuário de forma remota, podendo ser feito da própria casa, em horário de maior disponibilidade dos eletropostos e menor custo tarifário, gerando um desconto no valor final da recarga, com base no histórico das sessões anteriores.
Funcionamento: O sistema analisa o histórico de uso dos eletropostos e o perfil do veículo do usuário para sugerir horários ideais de carregamento, priorizando os intervalos de menor demanda e maior geração solar. O usuário confirma o agendamento pelo aplicativo e recebe a garantia de uma vaga reservada com desconto automático na tarifa.

Tecnologias utilizadas -

OCPP (Open Charge Point Protocol): Protocolo aberto de comunicação entre eletropostos e sistema de gestão. Garante interoperabilidade entre fabricantes, eliminando a dependência de software proprietário e viabilizando a expansão sustentável da rede de carregamento.

MODBUS: Protocolo industrial para leitura de medidores elétricos em tempo real (potência, energia acumulada, tensão, corrente). Fundamental para o controle de demanda e para a integração com o sistema de geração solar GoodWe.

Python: Linguagem de programação utilizada no desenvolvimento dos algoritmos de controle de demanda, tarifação dinâmica e agendamento inteligente.

APIs de Pagamento (PIX, cartão): Integração com plataformas de pagamento para automação da cobrança por sessão, eliminando processos manuais e viabilizando a monetização escalável do serviço.

Inteligência Artificial: Modelos preditivos para antecipação de picos de uso, ajuste dinâmico de tarifas e sugestão de horários de agendamento. Alimentados por dados históricos de sessões, perfis de usuários e geração solar.

Inversores e Baterias GoodWe: Infraestrutura de geração fotovoltaica e armazenamento de energia que alimenta os eletropostos com energia renovável, integrando o ChargeGrid Intelligence ao ecossistema sustentável GoodWe.

Impactos esperados -

–	Redução do consumo de energia da rede convencional por meio da integração com geração solar.
–	Diminuição de picos de demanda na rede elétrica, contribuindo para a estabilidade do sistema energético.
–	Apoio à eletrificação do transporte urbano, com redução mensurável de emissões de gás carbônico.
–	Maximização do uso de energia renovável por meio de tarifação dinâmica e agendamento inteligente.

Conclusão -

   O ChargeGrid Intelligence proposto pela nossa equipe representa uma solução completa, técnica e sustentável para o desafio da gestão de eletropostos comerciais no contexto da mobilidade elétrica. Ao integrar controle de demanda inteligente, protocolos abertos, tarifação dinâmica e inteligência artificial, a proposta transforma cada eletroposto em um ativo de uma rede de energia sustentável, conectado ao ecossistema GoodWe de geração fotovoltaica e armazenamento.
   Os princípios de energias renováveis e sustentabilidade não são periféricos a esta proposta: eles são seu fundamento. A integração com a geração solar, o incentivo econômico ao uso responsável da energia, a redução de desperdícios por balanceamento inteligente e o apoio à eletrificação do transporte urbano geram um sistema coerente, no qual cada solução técnica tem um impacto ambiental significante.
