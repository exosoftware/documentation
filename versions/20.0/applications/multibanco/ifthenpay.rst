:show-content:

=====================
ifthenpay
=====================
Fique a saber como configurar e utilizar a o nosso conector `ifthenpay <https://ifthenpay.com/?lang=pt>`_

.. raw:: html

    <div style="text-align: center; margin: 20px 0;">
        ─── ✦ ───
    </div>

.. important::
    O conector **ifthenpay** não está disponível na loja Odoo, para ter acesso ao mesmo terá de pedir aos nossos
    serviços que façam a sua instalação e ativação na sua base de dados

    Depois pode começar a seguir os passos que se seguem para proceder à configuração e utilização

Configuração
============
1. Comece por `criar uma conta <https://www.ifthenpay.com/aderir/?lang=pt>`_ na plataforma **ifthenpay**

2. Se não foi criado um utilizador de backoffice na adesão, pode criar um `aqui <https://backoffice.ifthenpay.com/Account/Register?l=pt-PT>`_

3. Faça `login <https://backoffice.ifthenpay.com/Account/Login?l=pt-PT>`_ no backoffice do **ifthenpay**

4. Recolha as suas credenciais para registo no Odoo

.. note::
    Na comunicação que recebeu da **ifthenpay** aquando da criação da conta, deve ter recebido um ficheiro .pdf que
    continha informação dos campos **Entidade**, **Subentidade** e **Chave de Backoffice**

    Caso já não tenha acesso a esse documento, no menu de navegação do lado esquerdo da página aceda a :menuselection:`Administração --> Contrato`

    .. image:: ifthenpay/ifthenpay_credentials1.png
        :align: center

    No topo da página, selecione a conta de **Multibanco**, no campo **Conta** os dígitos associados costumam seguir o
    padrão **Entidade | Subentidade**

    .. image:: ifthenpay/ifthenpay_credentials2.png
        :align: center

    .. image:: ifthenpay/ifthenpay_credentials3.png
        :align: center

    .. raw:: html

        <div>
            Para reaver a sua <b>Chave de Backoffice</b> terá de enviar um email para o <a href="mailto:suporte@ifthenpay.com">email de suporte do ifthenpay</a> com o NIF da empresa à qual pertence a conta.
        </div>

5. Aceda ao Provedor de Pagamento em Odoo

.. note::
    Depois de instalado e ativo o conector ifthenpay, aceda à app **Faturação / Contabilidade** (dependendo
    respetivamente se tem versão Community ou Enterprise do Odoo) e abra o menu
    :menuselection:`Configuração --> Pagamentos Online`

    .. image:: ../invoicing/fiscal_documents/v17_appInvoicingAccounting.png
        :align: center

    .. image:: eupago/v20_payment_providers_menu.png
        :align: center

    .. important::
        Só um utilizador com a função **Administrador** pode ver e configurar os provedores de pagamento

    .. important::
        Não pode criar novos provedores de pagamentos, no entanto caso precise (por exemplo estando a operar em
        ambiente multi-empresa ou ter multiplas contas para a mesma empresa) pode duplicar um dos existentes e mudar o
        nome e/ou empresa associada

    Vai poder ver 2 novos provedores de pagamento associados ao ifthenpay, pode usar apenas um deles, ou ambos

    .. image:: ifthenpay/v20_ifthenpay_providers.png
        :align: center

    Independentemente do método, três opções definem se o provedor está disponível:

    - **Produção**: ligue esta opção para utilizar o provedor. Com a opção desligada, o provedor mostra a faixa **Modo de
      Teste**
    - **Publicado / Não publicado**: o botão no topo do formulário define se os clientes veem o provedor. Quando liga ou
      desliga a opção **Produção**, o Odoo muda também esta opção
    - :menuselection:`Ação --> Arquivar`: arquive um provedor que não quer utilizar

    .. image:: ifthenpay/v20_ifthenpay_provider_state.png
        :align: center

    .. danger::
        A ifthenpay não tem um ambiente de testes. Mesmo em **Modo de Teste**, o Odoo envia pedidos reais, e os valores
        pagos com as referências criadas são recebidos

        Para impedir a utilização do provedor, arquive-o

    Na aba **Configuração** pode definir a **Empresa** e o **Diário de Pagamento** onde os movimentos ficam registados

    Na aba **Restrições** pode limitar a utilização do provedor:

    - **Valor Mínimo** e **Valor Máximo** da transação
    - **Moedas** para que está disponível
    - **Países** onde vai estar disponível o método de pagamento

.. important::
    O cliente vê cada método de pagamento uma só vez. Se tiver mais do que um provedor para o mesmo método, por exemplo a
    eupago e a ifthenpay, o Odoo usa o primeiro da lista

    Para mudar a ordem, abra a vista de lista dos provedores de pagamento e arraste as linhas

5.1. Configuração MB Way

.. note::
    Além dos dados anteriores ainda vai preciar de mais dados do backoffice do ifthenpay, volte à página com a
    informação do contrato e selecione a conta MB Way

    .. image:: ifthenpay/ifthenpay_credentials2.png
        :align: center

    No campo **Conta** os dígitos associados costumam seguir o padrão **MBWAY | Chave MBWAY**, só precisa da Chave MBWAY

    .. image:: ifthenpay/ifthenpay_credentials4.png
        :align: center

    Na aba **Configuração**, na secção **Credenciais**, introduza a **Chave MBWAY** que consta do backoffice do
    ifthenpay. Os campos **Entidade MB**, **Subentidade MB** e **Chave de Backoffice** são só para o Multibanco

    Deve ainda preencher o campo **Descrição MBWAY**, com o nome curto da sua empresa para que os seus clientes o
    consigam identificar na plataforma quando for pedido o pagamento.

    Em seguida, preencha a **Chave Anti-phishing**. Clique em **Gerar Chave Anti-Phishing** para o Odoo criar uma chave
    aleatória, ou escreva uma chave à sua escolha

    .. image:: ifthenpay/v20_ifthenpay_mbway_credentials.png
        :align: center

    Insira o valor no respetivo campo dentro do backoffice do ifthenpay

    .. image:: ifthenpay/antiPhishing1.png
        :align: center

    O **URL de callback** é usado para o ifthenpay comunicar ao Odoo o estado do pagamento, precisa de copiar este valor do seu
    Odoo para o backoffice do ifthenpay e carregar em **ATIVAR**.

    .. image:: ifthenpay/callbackURL1.png
        :align: center

    .. image:: ifthenpay/callbackURL2.png
        :align: center

    Quando solicitado, volte a inserir a **Chave de Backoffice** e depois **Confirmar**

    .. image:: ifthenpay/callbackURL3.png
        :align: center

    Na aba **Mensagens** pode configurar diversos tipos de informação como:

    - **Mensagem de Ajuda**, que informa o utilizador na utilização da forma de pagamento
    - **Mensagem Pendente**, é a mensagem que o cliente vê enquanto o pagamento não é confirmado. Pode alterar o texto e usar dois valores dinâmicos: **{phone_number}**, o número para onde foi o pedido, e **{time_limit}**, a hora limite. Escreva-os exatamente assim
    - **Mensagem de Conclusão**, esta mensagem aparece quando o utilizador concluí o pagamento
    - **Mensagem de Cancelamento**, esta mensagem é exibida se o pagamento for cancelado

    .. image:: eupago/v20_eupago_mbway_messages.png
        :align: center

    .. tip::
        Se o provedor já existia antes da atualização para o Odoo 20, a **Mensagem Pendente** mantém o texto anterior.
        Pode alterá-la para mostrar também o número de telemóvel

    .. important::
        O método de MB Way apenas pode ser usado no portal do cliente ou no website, para que o cliente possa inserir o
        nº de telemóvel associado ao pagamento

5.2. Configuração Multibanco

.. note::
    Na aba **Configuração**, na secção **Credenciais**, introduza a informação que consta do backoffice do ifthenpay

    - Entidade MB
    - Subentidade MB
    - Chave de Backoffice

    Em seguida, preencha a **Chave Anti-phishing**. Clique em **Gerar Chave Anti-Phishing** para o Odoo criar uma chave
    aleatória, ou escreva uma chave à sua escolha

    .. image:: ifthenpay/v20_ifthenpay_mb_credentials.png
        :align: center

    Insira o valor no respetivo campo dentro do backoffice do ifthenpay

    .. image:: ifthenpay/antiPhishing2.png
        :align: center

    O **URL de callback** é usado para o ifthenpay comunicar ao Odoo o estado do pagamento, precisa de copiar este valor do seu
    Odoo para o backoffice do ifthenpay e carregar em **ATIVAR**.

    .. image:: ifthenpay/callbackURL4.png
        :align: center

    .. image:: ifthenpay/callbackURL5.png
        :align: center

    Quando solicitado, volte a inserir a **Chave de Backoffice** e depois **Confirmar**

    .. image:: ifthenpay/callbackURL6.png
        :align: center

    Na aba **Mensagens** pode configurar diversos tipos de informação como:

    - **Mensagem de Ajuda**, que informa o utilizador na utilização da forma de pagamento
    - **Mensagem Pendente**, é a mensagem que o utilizador vai ver quando é gerado o pagamento, note que esta mensagem tem três valores dinâmicos que têm de ficar **{entity}**, **{reference}**, **{amount}**, no entanto pode alterar o resto da mensagem
    - **Mensagem de Conclusão**, esta mensagem aparece quando o utilizador conclui o pagamento
    - **Mensagem de Cancelamento**, esta mensagem é exibida se o pagamento for cancelado

    .. image:: eupago/v20_eupago_mb_messages.png
        :align: center

.. important::
    Na app **Configurações** do Odoo, no separador **Faturação / Contabilidade** (dependendo respetivamente se tem
    versão Community ou Enterprise do Odoo), tem uma nova opção com valor multi-empresa na secção **Pagamentos de Cliente**,
    onde pode definir qual é a **Instituição de Pagamento MB** predefinida.

    .. image:: ../../administration/install/initial_configuration/v17_appSettings.png
        :align: center

    .. image:: ifthenpay/v20_ifthenpay_default_provider.png
        :align: center

    Além de poder escolher o provedor padrão, também pode escolher qual o seu comportamento padrão:

    - **Todos os clientes**, ao criar uma fatura, o campo respetivo vai ser pré-preenchido e ao confirmar a fatura, vai ser gerada de imediato uma referência para pagamento

        - No caso de o cliente ser uma exceção, não vai pré-preencher o campo na fatura nem gerar a referência ao confirmar a mesma
    - **Nenhum cliente**, ao criar uma fatura, o campo respetivo não é pre-preenchido e ao confirmar a fatura, não vai acontecer nada a não ser que o cliente seja uma exceção

        - No caso de o cliente ser uma exceção, vai usar o provedor padrão para pré-preencher o campo na fatura e gerar uma referência ao confirmar a mesma

Utilização
==========
.. tip::
    Decida qual é o comportamento mais benéfico para si em termos de casos gerais e exceções

.. tip::
    Para tratar as exceções mencionadas no final das configurações, abra o **Contacto** e ative a opção **Exceção
    Multibanco nas faturas**, na aba **Vendas e Compras**

    .. image:: eupago/v20_contact_multibanco_exception.png
        :align: center

Sempre que faça uma fatura a regra que se aplica vai preencher ou não o campo respetivo, no entanto pode documento a
documento mudar o valor lá inserido

.. image:: ifthenpay/v20_ifthenpay_invoice_provider.png
    :align: center

Se a fatura já está confirmada e ainda não tem uma referência, escolha o provedor na fatura e clique no botão **Gerar
Ref. MB**. A fatura tem de estar em euros e por pagar

.. image:: eupago/v20_invoice_generate_reference.png
    :align: center

.. note::
    O botão segue a regra definida nas configurações. Com a opção **Nenhum cliente**, só gera a referência se o cliente
    for uma exceção

Para o cliente escolher a modalidade que prefere, selecione :menuselection:`Ação --> Gerar Link para Pagamento` e
envie-lhe o link

Depois de emitida uma referência para pagamento, pode consultar o estado de cada transação na aba **Transações**

.. image:: ifthenpay/v20_ifthenpay_invoice_transactions.png
    :align: center

Se carregar numa das transações, vai poder ver um resumo da mesma nomeadamente a referência

.. image:: ifthenpay/v20_ifthenpay_transaction.png
    :align: center

O que o cliente vê
------------------

No portal ou no website, o cliente escolhe o método e clica em **Pagar**

Com **Multibanco**, o cliente vê logo a entidade, a referência e o montante

.. image:: eupago/v20_multibanco_portal.png
    :align: center

Com **MB Way**, o cliente indica o nº de telemóvel e recebe o pedido na aplicação MB WAY. A página de espera mostra:

- um círculo com o tempo que falta para aceitar o pedido, até 4 minutos
- a **Mensagem Pendente** que definiu no provedor

.. image:: eupago/v20_mbway_waiting_page.png
    :align: center

Quando o pagamento é confirmado, a página avança sozinha

.. note::
    Se o cliente não aceitar o pedido a tempo, o Odoo cancela-o, e o cliente pode pagar de novo pouco depois

.. warning::
    Se o cliente aceitar o primeiro pedido no último momento e pagar também o segundo, ficam registados os dois
    pagamentos. Nesse caso, devolva um deles

Confirmação do pagamento
------------------------

Depois de o cliente efetuar o pagamento e este for validado pelo **ifthenpay** e comunicado por Callback de novo ao Odoo,
vai acontecer uma das seguintes situações:

- Se apenas tiver a app de **Faturação** instalada, a fatura passa logo ao estado de **Pago** como se o recibo tivesse sido emitido
- Se tiver instalada a app de **Contabilidade**, a fatura passa ao estado de **Em pagamento** como se o recibo tivesse sido emitido, no entanto, com a app de **Contabilidade** ainda falta fazer a `reconciliação bancária <https://www.odoo.com/documentation/18.0/pt_BR/applications/finance/accounting/bank/reconciliation.html>`_

Esta alteração acontece pela forma como ambas as apps lidam com a reconciliação de documentos

.. seealso::
    :ref:`Entenda o significado do estados dos documentos em Odoo <odoo_process_documents_states>`

    :ref:`Como reconciliar os movimentos de provedores de pagamentos com o seu banco <odoo_process_payment_provider_journals>`

.. tip::
    **Sincronização manual**

    Se por algum motivo estiver a ter problemas com o seu Callback, ou pretender fazer sincronização de movimentos
    anteriores, pode fazer sincronização manual no Provedor de Pagamento

    Para o fazer aceda à app **Faturação / Contabilidade** (dependendo respetivamente se tem versão Community ou
    Enterprise do Odoo), abra o menu :menuselection:`Configuração --> Pagamentos Online` e escolha o provedor

    No separador **Sincronização** vai ter um botão para o efeito, no final da sincronização a data vai ser guardada

    .. image:: eupago/v20_eupago_sync.png
        :align: center

    .. important::
        A opção de sincronização manual apenas funciona para o provedor de Multibanco
