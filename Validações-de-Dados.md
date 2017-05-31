Definição das restrições dos dados no sistema para serem validados.

1) Usuários

- CPF / CRECI / Celular devem ter limitação fixa do número de caracteres
- Não podem existir os seguintes atributos com valores duplicados entre usuários:
  - CPF
  - CRECI
  - Celular
  - Email
- Todo usuário do tipo CLIENTE deve possuir CPF e não deve possuir CRECI (null)
- Todo usuário do tipo CORRETOR deve possuir CRECI e não deve possuir CPF (null)

2) Imoveis


