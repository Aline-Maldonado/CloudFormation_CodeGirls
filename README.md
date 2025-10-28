# CloudFormation_CodeGirls
Este repositório tem como o objetivo, mostrar o meu aprendizado na aula da Dio, sobre Cloud Formation.

🌩️ O que é AWS CloudFormation?
O AWS CloudFormation é um serviço da Amazon Web Services que permite que você modele e configure seus recursos da AWS de forma previsível e repetível, tratando sua infraestrutura como código (IaC).

🔑 Conceitos Chave
Infraestrutura como Código (IaC): Em vez de configurar recursos manualmente no console da AWS, você define a infraestrutura desejada em um arquivo de texto.

Templates (Modelos): São os arquivos de texto (escritos em YAML ou JSON) que descrevem os recursos da AWS que você deseja criar (por exemplo, instâncias EC2, buckets S3, bancos de dados RDS, etc.) e suas respectivas configurações.

Stacks (Pilhas): Uma Stack é o resultado da execução de um Template. Ela é uma coleção de recursos criados pelo CloudFormation e gerenciados como uma única unidade. Isso facilita a implantação, atualização e exclusão de grupos de recursos relacionados.

Reversão Automática: Se qualquer parte da criação ou atualização de uma Stack falhar, o CloudFormation reverte automaticamente todas as mudanças, garantindo que o ambiente não fique em um estado incompleto ou inconsistente.

💡 Como Funciona?
Criação do Template: Você escreve um arquivo YAML ou JSON definindo sua infraestrutura.

Upload/Execução: Você envia o Template para o CloudFormation.

Criação da Stack: O CloudFormation interpreta o Template e provisiona todos os recursos especificados na ordem correta, organizando-os na Stack.

Gerenciamento: A partir de então, a Stack pode ser atualizada ou excluída, gerenciando o ciclo de vida dos recursos contidos nela.

✅ Principais Benefícios
Padronização e Consistência: Garante que a mesma configuração de infraestrutura seja replicada de forma rápida e confiável em diferentes ambientes (Desenvolvimento, Teste, Produção) ou regiões, eliminando erros manuais.

Automação: Automatiza o processo de provisionamento e gerenciamento da infraestrutura.

Controle de Versão: Como os Templates são arquivos de código, você pode versioná-los usando ferramentas como o Git, permitindo rastrear e reverter mudanças na sua infraestrutura.

Facilidade de Exclusão: Ao excluir uma Stack, todos os recursos criados por ela são excluídos de uma vez, garantindo a limpeza completa do ambiente.

Em resumo, o AWS CloudFormation é uma ferramenta essencial para implementar e gerenciar a infraestrutura da AWS de forma organizada, escalável e segura, utilizando o conceito de Infraestrutura como Código.
