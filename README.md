print('\033[33m ===== SISTEMA DE CONTROLE DE GASTOS =====\033[33m')

print('\033[95m Seja bem vindo, ao sistema de controle de gastos!!	\033[95m')

print('\033[95m Nesse sitema você poderá analisar de forma gratuita e facíl os seus gastos!!\033[95m')

print('')

print('\033[97mPara começarmos você precisara digitar algumas informações abaixo!	\033[97m')

nome = input('  \033[36mDigite o seu nome : \033[36m')

print('')

idade = int(input('  \033[36mDigite a sua idade : \033[36m'))

if idade >= 18:
    print('  \033[92m Seu acesso foi autorizado!!	\033[92m')

    print('\033[95m Agora vamos iniciar o seu controle de gastos!!\033[95m')

    opção = input('\033[97m Você deseja colocar um valor inicial (\033[92mSIM\033[92m/\033[91mNÂO\033[91m) \033[91m: \033[97m')

    if opção == 'NÂO':

        print('\033[97m Então vamos começar!!\033[97m')

        dias = int(input('  \033[36mDigite a quanditade de dias que você irá analisar : \033[36m'))

        media = 0

        soma = 0

        for contador in range(1, dias, + 1):

            gasto = float(input(f'\033[36mDigite o gasto numero {contador} : \033[36m'))

            soma = soma + gasto

        media = soma / dias

        print(f'\033[95m Olá {nome} indentificamos que você gastou um total de {soma}R$, dentro de {dias} dias\033[95m')
        
        opção_N = input(f'\033[97m Gostaria de saber a media dos gastos por dia?(SIM/NÂO) : \033[97m ')

        if opção_N == 'SIM':

            print(f'\033[95m A sua media foi de {media}, por dia!\033[95m')

        elif opção_N == 'NÂO':

            print('\033[95m Obrigado por usar nosso sistema!Agradecemos!\033[95m')
        

    elif opção == 'SIM':

        print('\033[97m Então vamos começar\033[97m')

        valor_I = float(input('\033[36mDigite o valor inicial : \033[36m'))

        dias_2 = int(input('\033[36mDigite a quantidade de dias que você deseja analisa : \033[36m'))

        soma_2 = 0

        media_2 = 0

        for contador_2 in range(1, dias_2, + 1):

            gasto_2 = float(input(f'\033[36mDigite o gasto numero {contador_2} : \033[36m'))

            soma_2 = soma_2 + gasto_2

        media_2 = soma_2 / dias_2

        sub = valor_I - soma_2

        print(f'\033[95m Olá {nome} indentificamos que você gastou um total de {soma_2}R$, dentro de {dias_2} dias\033[95m')
        print(f'\033[95m O valor que sobrou após os gastos foi de {sub}R$! \033[95m')

        opção_S = input(f'\033[97m Gostaria de saber a media dos gastos por dia?(SIM/NÂO) : \033[97m ')

        if opção_S == 'SIM':

            print(f'\033[95m A sua media foi de {media_2}, por dia!\033[95m')

        elif opção_S == 'NÂO':

            print('\033[95m Obrigado por usar nosso sistema!Agradecemos!\033[95m')

else:
    print('\033[101mAcesso negado!\033[101m')

        
