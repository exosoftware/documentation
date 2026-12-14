:show-content:

==============
Quota Sindical
==============
O recibo de vencimento desconta a **quota sindical** dos funcionários sindicalizados. A quota é uma
percentagem da remuneração do mês, definida na ficha de cada funcionário. A DMR declara o valor
descontado.

.. raw:: html

    <div style="text-align: center; margin: 20px 0;">
        ─── ✦ ───
    </div>

Configuração
============

Percentagem do funcionário
--------------------------
Na app **Funcionários**, abra a ficha do funcionário e vá ao separador **Informação privada**. No
grupo **Informação Profissional**, preencha:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Descrição
   * - **Sindicato**
     - Nome do sindicato do funcionário.
   * - **Quota Sindical (%)**
     - Percentagem a descontar no recibo. Escreva ``1`` para 1 %. Com o valor ``0``, o recibo não
       desconta quota.

.. image:: quota_sindical/v17_quota_sindical_funcionario.png
   :align: center

.. note::
    O empregador desconta a quota quando o trabalhador o pede por escrito (artigo 458.º do Código do
    Trabalho). O pedido indica a percentagem e o sindicato que recebe o valor.

Rubricas que contam para a quota
--------------------------------
A percentagem aplica-se às regras salariais com a opção **Afeta Quota Sindical**. Por omissão, a
opção está marcada nestas regras:

- **Vencimento Base**;
- faltas e ausências que retiram remuneração, por exemplo a baixa por doença e as faltas
  injustificadas.

Com esta configuração, a quota é uma percentagem do vencimento base pago no mês. Os subsídios de
férias e de Natal não pagam quota.

.. list-table::
   :header-rows: 1
   :widths: 40 20 20 20

   * - Situação do mês
     - Vencimento base
     - Ausências
     - Quota de 1 %
   * - Mês completo
     - 1.000,00 €
     - 0,00 €
     - 10,00 €
   * - Baixa em parte do mês
     - 1.000,00 €
     - -400,00 €
     - 6,00 €
   * - Baixa no mês inteiro
     - 1.000,00 €
     - -1.000,00 €
     - Sem quota

Para mudar as regras que contam, vá à app **Folha de Salários**, menu
:menuselection:`Configuração --> Salário --> Regras`. Abra a regra e vá ao separador
**PT Informação do Estabelecimento**. Marque ou desmarque a opção **Afeta Quota Sindical**.

.. image:: quota_sindical/v17_quota_sindical_regra.png
   :align: center

.. tip::
    Se o sindicato calcula a quota sobre outras remunerações, por exemplo as diuturnidades, marque
    a opção nas regras dessas remunerações.

Conta contabilística
--------------------
A regra **Quota Sindical** não tem contas por omissão. Abra a regra no menu
:menuselection:`Configuração --> Salário --> Regras` e vá ao separador **Contabilidade**. Preencha a
conta do valor que a empresa deve ao sindicato.

Utilização
==========

No recibo de vencimento
-----------------------
Ao calcular o recibo de um funcionário com percentagem, a linha **Quota Sindical** aparece nos
descontos, no separador **Cálculo de Salário**. A linha mostra a base, a percentagem e o valor
descontado.

.. image:: quota_sindical/v17_quota_sindical_recibo.png
   :align: center

A quota segue estas regras:

- A quota reduz só o valor a receber. O IRS e a Segurança Social ficam iguais.
- A quota não reduz o valor de uma penhora de salário.
- Os recibos independentes de subsídio de férias e de Natal não descontam quota.
- Um recibo que só retira dias já pagos devolve a quota desses dias. É o caso de um fim de contrato
  registado depois do processamento do mês.

Na DMR
------
A DMR declara as quotizações sindicais descontadas no mês. O valor fica na linha de rendimentos do
trabalho dependente de cada funcionário e nos totais da declaração.

Na app **Folha de Salários**, vá ao menu :menuselection:`Relatórios --> Portugal --> DMR` e clique
em **Calcular**. O separador **Fiscal Summary** mostra o campo **Union Dues**, com as quotizações
sindicais.

.. image:: quota_sindical/v17_quota_sindical_dmr.png
   :align: center

Veja como preparar e submeter a declaração em :doc:`dmr_dri`.
