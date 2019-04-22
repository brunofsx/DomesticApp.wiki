# App Domésticas – Esboço Conceitual
Considere um sistema online de app móvel usado para contratar serviços de domésticas. Esta aplicação realizará basicamente uma interface entre clientes (contratantes)  e prestadores de serviços (contratados).
Para cadastrar-se na plataforma, o usuário deverá fornecer seu nome completo, um E-mail, um CPF válido, data de nascimento, seu logradouro, número de telefone e/ou celular, um login e uma senha. 
Para utilizar a plataforma, os usuários deverão pagar uma taxa mensal. Para tal, eles deverão informar um número válido de cartão de crédito (do qual será descontado a taxa) ou emitir um boleto e pagá-lo. A fim de manter seu cadastro ativo, o usuário deverá mensalmente pagar essa taxa.
Nessa aplicação, as domésticas (prestadores de serviços) deverão ser capazes de catalogar seus serviços no sistema, informando o tipo de serviço doméstico efetuado, o valor cobrado, a região de atuação e algumas observações que julgarem pertinentes. Além disso, a doméstica deve ser capaz de organizar um pequeno book, contendo neste informações acerca dos dias e os horários da semana em que seus serviços estarão disponíveis. Esse book poderá ser alterado a qualquer pela doméstica e deverá ser atualizado semanalmente por ela.
Já o cliente, deve ser capaz de visualizar os serviços catalogados na região de sua escolha, contratar o serviço doméstico que desejar (e que esteja disponível) e posteriormente avaliar o serviço da doméstica contratada.
Cada cliente, prestador de serviços e transação deverão ser identificados por um código específico.
Para que um serviço seja contratado, ambas as partes (cliente e prestador) precisam anuir. Portanto, ao solicitar um serviço doméstico qualquer, é necessário que o cliente entre em contato com a doméstica através do sistema de mensagens do app e marque um horário em sua agenda.
Ao final de cada “deal”, tanto o cliente quanto o poderão se avaliar.

##  Diagrama de classes de domínio
![](https://user-images.githubusercontent.com/11764088/54093543-a29edc00-4377-11e9-8334-8496ca926ec9.jpg)

## Diagrama de caso de uso
![useCase](https://user-images.githubusercontent.com/48225559/56479156-0d205d00-648a-11e9-8162-6a3c5c025816.png)
