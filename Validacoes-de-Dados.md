Definição das restrições dos dados no sistema para serem validados.

As validações devem ocorrer, sempre que possível, nas 3 etapas:    

  1 - Interfaces (Web / Mobile)  
  2 - Serviços (Backend)  
  3 - Base de Dados (DB)  

Seguem abaixo as estruturas de dados e suas restrições para os respectivos atributos:

### 1) Usuários

- CPF / CRECI / Celular devem ter limitação fixa do número de caracteres
- Não podem existir os seguintes atributos com valores duplicados entre usuários:
  - CPF
  - CRECI
  - Celular
  - Email
- Todo usuário do tipo CLIENTE deve possuir CPF e não deve possuir CRECI (null)
- Todo usuário do tipo CORRETOR deve possuir CRECI e não deve possuir CPF (null)

### 2) Imoveis


