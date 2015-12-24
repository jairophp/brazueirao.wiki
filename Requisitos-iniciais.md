Lista de requisitos.
 ### [RF001] - Cadastro de ADM de sistema de jogos.
________________________________________
Permite o cadastro de pessoas que terão acessos a sistema de jogos. (EX: Quantidade de jogos, limites de pontuações etc)
Atributos necessários:
* CÓDIGO - obrigatório.
* NOME - obrigatório.
* CPF - obrigatório.
* EMAIL – obrigatório.
* ENDEREÇO - não obrigatório.
* TELEFONE: obrigatório.
* [RF002] - Cadastro de jogos.

### [RF001] - Cadastro de GERENTE de jogos.
________________________________________
Permite o cadastro de pessoas que gerenciarão os jogos.
Atributos necessários:
* CÓDIGO - obrigatório.
* NOME - obrigatório.
* CPF - obrigatório.
* EMAIL – obrigatório.
* ENDEREÇO - obrigatório.
* TELEFONE – obrigatório.




### [RF002] - Cadastro de jogos.
________________________________________Permite ao gerente cadastro de jogos que acontecerão durante a semana. Ex: Barça x Santos.
Atributos necessários
* CÓDIGO - Obrigatório
* CONFRONTO - Obrigatório
* CAMPEONATO – Obrigatório
* PONTUAÇÃO – obrigatório.
* INICIO DE bolão – Obrigatório.
* TÉRMINO – obrigatório.
* NÚMERO DA RODADA – obrigatório.

 ### [RF004] - Cadastro de TORNEIOS, COMPETIÇÕES.
________________________________________
Permite ao adm. Criar torneios ou campeonatos, definindo tempo e distribuição de pontos.

* Atributos necessários
* CÓDIGO - Obrigatório
* NOME TORNEIO – Obrigatório
* TIPO DE TORNEIO (ex.: teto de pontuação ou rodadas limitadas) – obrigatório.
* DATA DE TÉRMINO – para torneios com data estipulada, obrigatório.
* QUANTIDADE DE RODADAS (DIAS) – para torneios com rodadas limitadas, fazendo-se obrigatório.
* META DE PONTOS – para torneios com meta de pontuação, obrigatório.




### [RF005] - Cadastro de Usuários.
________________________________________
Permite o cadastro de jogadores.

* Atributos necessários
* CÓDIGO - Obrigatório
* NOME – Obrigatório.
* USERNAME - obrigatório
* SENHA – obrigatório.
* CPF – Obrigatório
* TELEFONE – obrigatório
* ENDEREÇO – opcional
* E-MAIL – obrigatório.

### [RF005] – Painel de convidado.
________________________________________
Permite ao convidado efetuar seu cadastro
* CÓDIGO - Obrigatório
* NOME – Obrigatório.
* RESPONSAVEL DO CONVITE (nome de usuário) - Obrigatorio
* USERNAME - obrigatório
* SENHA – obrigatório.
* CPF – Obrigatório
* TELEFONE – obrigatório
* ENDEREÇO – opcional
* E-MAIL – obrigatório.

  ### [RF006] – Painel de primeiro acesso.
________________________________________
Permite o usuário visualizar regras e procedimentos, campeonatos e todo o sistema de jogo. Além de sistema de compartilhamento para a validação de usuário.
Atributos necessários
* CÓDIGO - Obrigatório
* COMPARTILHAMENTO - Obrigatório
* ENQUETE - Obrigatório
* DATA INICIAL - Obrigatório
* DATA FINAL - Obrigatório
* DATA INICIAL INSCRIÇÃO - Obrigatório
* DATA FINAL INSCRIÇÃO - Obrigatório
* CARGA HORARIA – Obrigatório

### [RF007] – cadastro de times________________________________________
Permite ao usuário cadastrar um time para jogar, enviando convites para amigos para entrar em seu time.
* NOME DO TIME – obrigatório
* NOME DE USUARIOS JÁ CADASTRADOS PARA CONVIDAR – obrigatório

### [RF007] – Painel inicial________________________________________
Permite ao usuário já cadastrado a sua disponibilidade de jogo
* SELEÇÃO DE CAMPEONATO A PARTICIPAR
* CADASTRO DE TIME / MEU TIME
* SELEÇÃO DE JOGO INDIVIDUAL OU TIME
 ### [RF007] - sessão de palpites
________________________________________
Permite ao usuário acesso aos jogos e bolões para palpites.
Atributos necessários
* CÓDIGO - Obrigatório
* PALPITE 
* JOGO - Obrigatório
* CRONOMETRAGEM DE DISPONIBILIDADE – Obrigatório
* VISUALIZAÇÃO DE PALPITES DO USUÁRIO
* VISUALIZAÇÃO DE HISTÓRICO DE CONFRONTOS
* VISUALIZAÇÃO DE CAMPEONATOS 

### [RF008] – Sessão desempenho
________________________________________
Permite ao usuário a visualização do seu desempenho nos campeonatos.
CLASSIFICAÇÃO DO CAMPEONATO – com quantidade de acertos, pontuação
ESTATÍSTICA DE ERROS E ACERTOS – **A verificar**
 ### [RF009] – Loja de vantagens
________________________________________
Permite a assinatura nos principais torneios, podendo ser compras anuais ou mensais.
* CÓDIGO – Obrigatório
* PAINEL ASSINATURA ANUAL
* PAINEL ASSINATURA MENSAL
* ACESSO pague seguro - Obrigatório
* NOME - Obrigatório
* EMAIL - Obrigatorio
* SENHA - obrigatório
* TELEFONE
* CPF – Obrigatório

### [RF010] - Cadastro de anunciantes independente
________________________________________
Permite o cadastro de empresas parceiras em anuncios.
Atributos necessários
* CNPJ - Obrigatório
* NOME FANTASIA - Obrigatório
* EMAIL – obrigatório
* SENHA – obrigatório

### [RF011] – Local de anúncios
________________________________________
Permite aos administradores a colocação de anúncios de empresas diretamente contratadas. 
Atributos necessários
PAINEL PARA ANÚNCIO - Obrigatório


### [RF011] – sistema para visualização de resultados

* QUANTIDADE DE USUARIOS
* QUANTIDADE DE USUARIOS ATIVOS
* QUANTIDADES DE TIMES
* QUANTIDADE DE ASSINANTES ANUAIS
* QUANTIDADE DE ASSINANTES MENSAIS
* QUANTIDADE DE NÃO ASSINANTES



