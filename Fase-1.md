# Entrega Fase 1
1. Documentação do sistema (DDD) utilizando a linguagem ubíqua, dos seguintes fluxos:
    1. Realização do pedido e pagamento
    2. Preparação e entrega do pedido

1. Uma aplicação para todo sistema de backend (monolito) que deverá ser desenvolvido
seguindo os padrões apresentados nas aulas:
    1. Utilizando arquitetura hexagonal
    2. APIs:
        - Cadastro do Cliente
        - Identificação do Cliente via CPF
        - Criar, editar e remover de produto
        - Buscar produtos por categoria
        - Fake checkout, apenas enviar os produtos escolhidos para a fila
        - Listar os pedidos
    3. Aplicação deverá ser escalável para atender grandes volumes nos horários de pico
    4. Banco de dados a sua escolha
        - Inicialmente deveremos trabalhar e organizar a fila dos pedidos apenas em banco de
        dados