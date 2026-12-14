:show-content:

=====================
Recibos e Declarações
=====================
Os recibos de vencimento de um mês são processados em lote. Veja como processar os salários com um
dia de fecho da assiduidade.

.. raw:: html

    <div style="text-align: center; margin: 20px 0;">
        ─── ✦ ───
    </div>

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
    Os lotes antigos que abrangem dois meses, por exemplo de 21 a 20, continuam a mostrar as suas
    datas.

Configurar o dia de fecho
-------------------------
Na app **Folha de Salários**, vá ao menu :menuselection:`Configuração --> Definições`. Na secção
**Localização de Portugal**, escolha o dia na lista **Dia de Fecho da Assiduidade**, por exemplo
**20**, e carregue em **Guardar**.

.. image:: recibos_derclaracoes/v17_recibos_dia_fecho_definicoes.png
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
Vá ao menu :menuselection:`Recibos de Vencimento --> Lotes` e carregue em **Novo**. No lote, o
campo **Período** dá lugar a dois campos:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Campo
     - Descrição
   * - **Mês de Referência**
     - O mês e o ano a processar. O lote é sempre o mês civil completo.
   * - **Período de Contagem de Entradas de Trabalho**
     - O Odoo propõe o período desde o dia seguinte ao fecho do lote anterior até ao dia de fecho do
       mês. Se a assiduidade deste mês fechar noutro dia, altere as datas enquanto o lote está no
       estado **Novo**.

.. image:: recibos_derclaracoes/v17_recibos_dia_fecho_lote.png
   :align: center

Carregue em **Gerar Recibos de Vencimento** e selecione os funcionários. Um lote de recibos
independentes não tem período de contagem: esses recibos não contam assiduidade.

Cada recibo mostra o seu **Período de Contagem de Entradas de Trabalho**, por baixo do **Período**.
O separador **Dias Trabalhados e Entradas** mostra a assiduidade e as ausências desse período.

.. image:: recibos_derclaracoes/v17_recibos_dia_fecho_recibo.png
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
     - Um recibo de um mês civil criado fora de um lote recebe o mesmo período de contagem que teria
       num lote desse mês.

Recibo de um funcionário admitido depois do dia de fecho:

.. image:: recibos_derclaracoes/v17_recibos_dia_fecho_admissao.png
   :align: center
