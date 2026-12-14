:show-content:

========================
Processamento de Recibos
========================
Os recibos de vencimento de todos os funcionários de um mês são processados de uma só vez numa
**execução de pagamento** (lote). Veja como criar, calcular, validar e enviar os recibos em lote,
como processar um recibo individual, como emitir recibos independentes, e como processar os salários
com um dia de fecho da assiduidade.

.. raw:: html

    <div style="text-align: center; margin: 20px 0;">
        ─── ✦ ───
    </div>

Processar recibos em lote
=========================

Criar a execução de pagamento
-----------------------------
Na app **Folha de Salários**, vá ao menu
:menuselection:`Recibos de Vencimento --> Execuções de Pagamento`.

.. image:: processamento_recibos/v19_recibos_menu_execucoes.png
   :align: center

A lista mostra as execuções agrupadas por estado (**Pronto**, **Concluído**, **Pago**), com o custo
para a entidade patronal, o bruto e o líquido de cada uma. Carregue em **Novo**.

.. image:: processamento_recibos/v19_recibos_execucoes.png
   :align: center

Preencha a **Nova Execução de Pagamento**:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Descrição
   * - **Recibo Independente**
     - Deixe vazio para processar os salários do mês. Escolha **Subsídio de Férias** ou
       **Subsídio de Natal** para emitir, em lote, os recibos independentes desse subsídio (ver
       `Recibos independentes`_).
   * - **Estrutura do Salário**
     - Vazio processa todas as estruturas. Para os salários portugueses é usada a estrutura
       **PT: Pagamento Mensal**.
   * - **Periodicidade de Pagamento**
     - Normalmente **mês**.
   * - **Período**
     - Primeiro e último dia do mês a processar.

.. image:: processamento_recibos/v19_recibos_nova_execucao.png
   :align: center

.. note::
    Numa empresa com dia de fecho da assiduidade, a execução de pagamento escolhe-se pelo
    **Mês de Referência** e mostra o **Período de Contagem de Entradas de Trabalho**, em vez do
    **Período** (ver `Dia de fecho da assiduidade`_).

Carregue em **Continuar**.

Gerar os recibos
----------------
Na janela **Selecionar Funcionários** aparecem os funcionários com contrato ativo no período.
Selecione os funcionários a processar e carregue em **Selecionar**.

.. image:: processamento_recibos/v19_recibos_selecionar_funcionarios.png
   :align: center

Para acrescentar mais funcionários a uma execução já criada, use o menu **⋮** do cartão da execução
e escolha **Gerar Recibos de Vencimento**.

.. image:: processamento_recibos/v19_recibos_gerar.png
   :align: center

Ao gerar os recibos, o Odoo:

- gera as entradas de trabalho do período (assiduidade, ausências, faltas);
- ajusta o período de cada recibo às datas de início e de fim do contrato, quando o funcionário
  entra ou sai a meio do mês;
- junta os complementos salariais ativos de cada funcionário (ver :doc:`complementos_salariais`);
- calcula os recibos (vencimento, subsídios, IRS, Segurança Social e líquido).

.. note::
    Se houver conflitos nas entradas de trabalho, por exemplo uma ausência sobreposta a outra, os
    recibos não são gerados. Resolva os conflitos em **Registos de Trabalho** e gere de novo.

Rever e validar
---------------
Abra a execução para ver os recibos gerados, com o salário base, o bruto, o líquido e o estado de
cada um.

.. image:: processamento_recibos/v19_recibos_execucao.png
   :align: center

Abra um recibo para conferir o detalhe no separador **Cálculo de Salário**. Se alterar alguma
informação do funcionário, das ausências ou das entradas salariais, carregue em **Calcular Recibo**
para o recalcular.

.. image:: processamento_recibos/v19_recibos_recibo_calculo.png
   :align: center

Quando todos os recibos estiverem corretos, carregue em **Validar** na execução. Os recibos passam a
**Validado**, é gerado o PDF de cada recibo e é criado o lançamento contabilístico no diário de
salários. A execução passa a **Concluído**. Depois de efetuar os pagamentos, carregue em
**Marcar como pago**.

.. important::
    Os recibos de vencimento portugueses não podem ser estornados. Para corrigir um recibo validado,
    cancele-o e processe-o de novo.

Enviar os recibos por email
---------------------------
Na lista de recibos, selecione os recibos a enviar e escolha
:menuselection:`Ações --> Enviar Recibo(s) por Email PT`.

.. image:: processamento_recibos/v19_recibos_enviar_email.png
   :align: center

Os recibos ficam marcados para envio e são enviados em segundo plano, de 30 em 30, para o email de
cada funcionário. Só são enviados recibos validados ou pagos.

Processar um recibo individual
==============================
Para processar o recibo de um só funcionário, fora de uma execução de pagamento (por exemplo, uma
admissão ou uma correção depois de o lote estar fechado), vá ao menu
:menuselection:`Recibos de Vencimento --> Recibos de Vencimento` e carregue em
**Novo Off-Cycle**.

.. image:: processamento_recibos/v19_recibos_individual_lista.png
   :align: center

1. Escolha o **funcionário**. A **Estrutura** (**PT: Pagamento Mensal**) e o **Período** (mês
   atual) são preenchidos a partir do contrato; ajuste o período se o recibo for de outro mês.

2. Confira o separador **Dias Trabalhados**, com a assiduidade e as ausências do período, vindas
   das entradas de trabalho.

3. Confira o separador **Entradas Salariais**. Os complementos salariais ativos do funcionário já
   aparecem (ver :doc:`complementos_salariais`). Carregue em **Adicionar uma linha** para lançar outras
   remunerações ou descontos do mês, por exemplo um prémio ou horas extra.

   .. image:: processamento_recibos/v19_recibos_individual_novo.png
      :align: center

4. Carregue em **Calcular Recibo** e confira o separador **Cálculo de Salário**.

5. Carregue em **Validar**. O recibo passa a **Validado**, é gerado o PDF e é criado o lançamento
   contabilístico. Use **Imprimir** para obter o PDF ou
   :menuselection:`Ações --> Enviar Recibo(s) por Email PT` para o enviar ao funcionário.

.. note::
    Se o funcionário já tiver outro recibo no mesmo mês, os recibos ficam ligados (campos
    **Recibo Anterior** / **Recibo Posterior** e botão **Periodo de Referência**). O IRS é calculado
    sobre o total do mês e cada recibo desconta o IRS já retido nos anteriores.

Recibos independentes
=====================
Um recibo independente é um recibo separado do recibo de salário do mês, com os respetivos
descontos. Há três tipos, escolhidos no campo **Recibo Independente**:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tipo
     - Para que serve
   * - **Subsídio de Férias**
     - Pagar o subsídio de férias num recibo próprio.
   * - **Subsídio de Natal**
     - Pagar o subsídio de Natal num recibo próprio.
   * - **Normal**
     - Pagar uma remuneração à parte do salário, por exemplo um prémio, uma gratificação ou horas
       extra (ver `Recibo independente normal`_).

Configurar no contrato
----------------------
A forma de pagamento dos subsídios define-se no contrato de cada funcionário, no separador
**Folha de Salários** da ficha do funcionário, nas secções **Subsídio de Férias** e
**Subsídio de Natal**:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Descrição
   * - **Método de Pagamento**
     - **Sem duodécimos** (pago de uma vez no mês de pagamento), **Com duodécimos a 50%** ou
       **Com duodécimos a 100%** (pago em parcelas mensais, no recibo de cada mês).
   * - **Mês de Pagamento**
     - Mês em que o subsídio é pago, quando é pago sem duodécimos.
   * - **Recibo Independente**
     - Marque para que o subsídio saia num recibo próprio, e não no recibo de salário desse mês.

.. image:: processamento_recibos/v19_recibos_subsidios_contrato.png
   :align: center

.. tip::
    Os valores por omissão destes campos, para os novos contratos, definem-se nas definições da
    **Folha de Salários**.

Com **Recibo Independente** marcado, o recibo de salário do mês de pagamento deixa de incluir o
subsídio, e é preciso emitir o recibo independente.

Emitir em lote
--------------
Crie uma execução de pagamento, como em `Criar a execução de pagamento`_, e escolha no campo
**Recibo Independente** o subsídio a pagar. Todos os recibos gerados nessa execução são recibos
independentes desse subsídio.

Emitir recibo a recibo
----------------------
Crie o recibo como em `Processar um recibo individual`_ e, antes de calcular, preencha no separador
**Outra Informação** o campo **Recibo Independente** com o subsídio a pagar. Carregue em
**Calcular Recibo**.

.. image:: processamento_recibos/v19_recibos_independente_info.png
   :align: center

O recibo independente não tem dias trabalhados nem complementos salariais. Tem apenas o subsídio,
o IRS e a Segurança Social correspondentes, e o líquido.

.. image:: processamento_recibos/v19_recibos_independente_calculo.png
   :align: center

.. note::
    O IRS do subsídio é retido por taxa autónoma, separada da do salário do mês. Quando há mais de
    um recibo no mesmo mês, o recibo seguinte desconta o IRS já retido nos anteriores, para não
    haver retenção em duplicado.

Recibo independente normal
--------------------------
O recibo independente **Normal** serve para pagar uma remuneração à parte, num recibo separado do
recibo de salário do mês: um prémio, uma gratificação, horas extra ou outro abono pontual.

1. Em :menuselection:`Recibos de Vencimento --> Recibos de Vencimento`, carregue em
   **Novo Off-Cycle** e escolha o funcionário e o período.

2. No separador **Outra Informação**, escolha **Normal** no campo **Recibo Independente**.

   .. image:: processamento_recibos/v19_recibos_normal_info.png
      :align: center

3. No separador **Entradas Salariais**, carregue em **Adicionar uma linha** e lance a remuneração
   a pagar, com o tipo e o valor.

   .. image:: processamento_recibos/v19_recibos_normal_entradas.png
      :align: center

4. Carregue em **Calcular Recibo**.

O recibo tem apenas as remunerações lançadas nas **Entradas Salariais**, o IRS, a Segurança Social e
o líquido. O vencimento base não é pago de novo: só é usado como referência para calcular o
salário-hora, por exemplo no valor das horas extra. Os complementos salariais também não entram.

.. image:: processamento_recibos/v19_recibos_normal_calculo.png
   :align: center

O IRS é calculado sobre o total das remunerações do mês: o recibo normal soma-se ao recibo de salário
desse mês para encontrar a taxa, e desconta o IRS já retido no recibo anterior.

.. note::
    Na execução de pagamento em lote só é possível escolher **Subsídio de Férias** ou
    **Subsídio de Natal**. O recibo independente normal é emitido recibo a recibo.

Dia de fecho da assiduidade
===========================
Muitas empresas fecham a assiduidade do mês antes do último dia, por exemplo no dia 20, para
processar os salários a tempo. Com um **dia de fecho da assiduidade**, cada recibo paga o mês civil
completo e conta as faltas, o trabalho suplementar e os dias de subsídio de refeição até ao dia de
fecho. Os dias depois do fecho são acertados no recibo do mês seguinte.

Como funciona
-------------
Cada recibo tem dois períodos:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Campo
     - O que define
   * - **Período**
     - O mês civil que o recibo paga, por exemplo de 1 a 31 de dezembro.
   * - **Período de Contagem de Entradas de Trabalho**
     - Os dias cuja assiduidade o recibo conta, por exemplo de 21 de novembro a 20 de dezembro.

- O recibo paga o vencimento do mês completo.
- Os dias depois do dia de fecho são pagos como trabalhados. Se o funcionário faltar num desses
  dias, o recibo do mês seguinte desconta a falta.
- O período de contagem começa no dia seguinte ao último dia que o recibo anterior do funcionário
  contou. Assim, nenhum dia é contado duas vezes e nenhum dia fica por contar.
- As faltas de dias do mês anterior são declaradas à Segurança Social com referência a esse mês (ver
  :doc:`dmr_dri`).

.. note::
    Por defeito, o dia de fecho é **Final do mês**: o recibo conta a assiduidade do mês completo.
    Os processamentos antigos que abrangem dois meses, por exemplo de 21 a 20, continuam a mostrar
    as suas datas.

Configurar o dia de fecho
-------------------------
Vá ao menu :menuselection:`Configuração --> Definições`. Na secção **Localização de Portugal**,
escolha o dia na lista **Dia de Fecho da Assiduidade**, por exemplo **20**, e carregue em
**Guardar**.

.. image:: processamento_recibos/v19_recibos_dia_fecho_definicoes.png
   :align: center

A lista tem os dias de 1 a 30 e **Final do mês**. Num mês com menos dias do que o dia de fecho, a
assiduidade fecha no último dia desse mês. Para voltar a contar a assiduidade do mês completo,
escolha **Final do mês**.

.. important::
    No primeiro mês com dia de fecho, o período de contagem começa no dia seguinte ao fim do recibo
    anterior. Por exemplo, se o recibo de outubro contou o mês completo, o recibo de novembro conta
    de 1 a 20 de novembro. A partir do mês seguinte, o período é de 21 a 20.

Processar o mês
---------------
Na **Nova Execução de Pagamento** (ver `Criar a execução de pagamento`_), o campo **Período** dá
lugar a dois campos:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Campo
     - Descrição
   * - **Mês de Referência**
     - O mês e o ano a processar. A execução de pagamento é sempre o mês civil completo.
   * - **Período de Contagem de Entradas de Trabalho**
     - O Odoo propõe o período desde o dia seguinte ao fecho da execução anterior até ao dia de
       fecho do mês. Se a assiduidade deste mês fechar noutro dia, altere as datas antes de gerar
       os recibos.

.. image:: processamento_recibos/v19_recibos_dia_fecho_lote.png
   :align: center

Uma execução de recibos independentes não tem período de contagem: esses recibos não contam
assiduidade.

Cada recibo mostra o seu **Período de Contagem de Entradas de Trabalho**. O separador
**Dias Trabalhados** mostra a assiduidade e as ausências desse período.

.. image:: processamento_recibos/v19_recibos_dia_fecho_recibo.png
   :align: center

No exemplo, o recibo de dezembro conta os dias de 21 de novembro a 20 de dezembro. A funcionária
faltou no dia 25 de novembro, depois do dia de fecho. O recibo de novembro pagou esse dia como
trabalhado, e o recibo de dezembro desconta a falta.

Casos particulares
------------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Caso
     - O que acontece
   * - Admissão depois do dia de fecho
     - O funcionário tem recibo nesse mês, que paga os dias desde a admissão até ao fim do mês. O
       período de contagem fica vazio (ver a imagem abaixo). O recibo do mês seguinte conta a
       assiduidade desde o dia da admissão.
   * - Fim de contrato no mês
     - O período de contagem vai até ao último dia do contrato, e o recibo desse mês faz o acerto
       final. Se registar a saída depois de validar o recibo, faça o acerto num recibo individual.
   * - Ausência longa que passa o dia de fecho
     - Uma ausência com perda de remuneração, por exemplo uma baixa médica, pode começar até ao dia
       de fecho e continuar depois dele. Nesse caso, o período de contagem vai até ao último dia da
       ausência, no máximo até ao fim do mês.
   * - Ausência registada depois de validar o recibo, num dia até ao dia de fecho
     - A ausência é tardia: o recibo validado já contou esse dia. O responsável recebe uma atividade
       para lançar a entrada **Assiduidade (mês anterior)** no recibo seguinte do funcionário.
   * - Ausência registada depois de validar o recibo, num dia depois do dia de fecho
     - A ausência não é tardia: o recibo do mês seguinte conta esse dia. Se esse recibo já existir e
       ainda não estiver validado, o Odoo atualiza-o. A ausência só é tardia quando o recibo
       seguinte também já está validado.
   * - Recibo individual
     - Um recibo de um mês civil criado fora de uma execução de pagamento (ver
       `Processar um recibo individual`_) recebe o mesmo período de contagem que teria numa
       execução desse mês.

Recibo de um funcionário admitido depois do dia de fecho:

.. image:: processamento_recibos/v19_recibos_dia_fecho_admissao.png
   :align: center
