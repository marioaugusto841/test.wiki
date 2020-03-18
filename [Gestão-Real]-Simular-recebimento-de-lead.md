### **1º Passo:** 
* Baixar o lead da proc.

### **2º Passo:** 

* Buscar o conteúdo que está dentro do campo "info" no lead baixado.

### **3º Passo:**

* Abrir o "Postman"
* (POST) http://localhost:3000/integration/leads
* Preencher os headers:
  1. Content-Type: application/json
  2. Authentication: Bearer TOKEN DA CREDENCIAL DO GESTÃO REAL

* Preenher o body com a informação que está dentro do campo "info"

**exemplo:**

```{
{
    "data": {
        "type": "lead",
        "attributes": {
            "source": "Site da Imobiliária",
            "name": "Oliver",
            "phone": 19998182227,
            "email": "oliverpimentel@live.com",
            "city": "Paulínia/SP",
            "neighbourhood": "Condomínio Reserva Real",
            "prop_ref": "CA001024",
            "type_negotiation": "Comprar",
            "body": "Boa tarde,nGostaria de saber se existe alguma casa alugando nesse condominio. nAguardo 
             retorno. nObrigado.",
            "description": "CA001024",
            "external_id": "",
            "price": 930000
        }
    },
    "controller": "integration/leads",
    "action": "create",
    "lead": {}
}
```
>* E por fim enviar.
