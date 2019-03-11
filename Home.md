# App Domésticas – Esboço Conceitual
Considere um sistema online de app móvel usado para contratar serviços de domésticas. Esta aplicação realizará basicamente uma interface entre clientes (contratantes)  e prestadores de serviços (contratados).
Nessa aplicação, as domésticas (prestadores de serviços) deverão ser capazes de catalogar seus serviços no sistema, informando o tipo de serviço doméstico efetuado, o valor cobrado, a região de atuação, uma pequena agenda de serviço, além de algumas observações que julgarem pertinentes. Já o cliente, deve ser capaz de visualizar os serviços catalogados na região de sua escolha, contratar o serviço doméstico que desejar (e que esteja disponível) e posteriormente avaliar o serviço da doméstica contratada.
Cada cliente, prestador de serviço e transação deverão ser identificados por um código específico.
Cada transação apresentará cartão (crédito e débito) e dinheiro como formas únicas de pagamento.
O prestador de serviços deverá inserir em sua agenda de serviços os horários e os dias do calendário em que está disposto a trabalhar. Esta agenda poderá ser alterada pelo prestador.
Para que um serviço seja contratado, ambas as partes (cliente e prestador) precisam anuir. Portanto, ao solicitar um serviço doméstico qualquer, é necessário que o cliente espere o consentimento do prestador (prazo máximo de 1h?).
Caso o prestador não consinta com a solicitação dentro do prazo máximo, o cliente será liberado da transação para assim buscar um outro prestador no catálogo.
Caso o prestador de serviços não cumpra sua responsabilidade, esse receberá uma punição. O mesmo ocorrerá com o cliente que fizer o mesmo.

##  Diagrama de classes de domínio
![](https://user-images.githubusercontent.com/11764088/54093543-a29edc00-4377-11e9-8334-8496ca926ec9.jpg)

## Diagrama de caso de uso
![](https://user-images.githubusercontent.com/11764088/54093561-cbbf6c80-4377-11e9-9dff-93105f5227b4.jpg)
