# Escopo
Fazer uma biblioteca de integração com o sistema [e-SUS-AB](http://dab.saude.gov.br/portaldab/esus.php) que esconda de seus usuários as nuncias do serviço.
Ainda é pedido que tal biblioteca faça validação pré-envio de acordo com o dicionário de dados.

# Solução Preliminar Para o Projeto
De acordo com os guias de integração e exemplo de integração usando Thrift/XML, foi decidido que usaremos o Thrift, pois o mesmo é o único (das formas de integração) que atende a todas as APIs de e adicionando validações de acordo com o requisitado para a tarefa.
Ainda por causa de problemas nas dependências, iremos criar uma camada anti-corrupção, que separa a API provida pelo e-SUS-AB do código (tendo em vista que a mesma é precária).
A camada anti corrupção é composta por um corpo de interfaces/implementações e um [repositório](https://github.com/gilmarfilho/esus) que organiza e esconde o [repositório original](https://github.com/esusab/integracao) (tendo em vista que o mesmo é precário).