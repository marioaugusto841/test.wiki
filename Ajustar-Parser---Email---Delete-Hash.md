### 1º Passo: Baixar o lead da proc de email

### 2º Passo: Abrir o console do Rails

### 3º Passo: Modificar o parser da Maneira correta

### 4º Passo: Colocar o "buybug" para não executar sempre tudo e depois executar o arquivo
* ProcessEmail.new("caminho do arquivo que foi baixado").process
* ProcessEmail.process("caminho do arquivo que foi baixado")
* (Exemplo) ProcessEmail.new("public/maillog/teste1233.eml").process

**Obs: Para limpar o email da proc local usar: LeadMailHash.delete_all**