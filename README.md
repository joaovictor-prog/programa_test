import textwrap

def menu():
    menu = """
[D]\tDepositar:
[S]\tSacar:
[E]\tExtrato:
[NU]\tNovo Usuario:
[LC]\tListar Contas:
[NC]\tNova Conta:
[Q]\tQUIT:
=>"""

    return input(textwrap.dedent(menu))

def deposito(saldo, valor , extrato, /):
    if valor >0:
        saldo+=valor
        extrato += f"deposito:\tR${valor:.2f}\n"
        print("Deposito realizado com sucesso!")
    else:
        print(" Operação falhou! valor informado invalido.")
    return saldo, extrato

def sacar(*, saldo , valor , extrato , limite , numero_saques, LIMITE_SAQUES):

    limite_atingido = valor > limite 
    saldo_insuficiente = valor > saldo
    saques_diarios = numero_saques >= LIMITE_SAQUES

    if  limite_atingido:
        print("Operação negada! O limiete de saques diarios foi atingindo.")
    elif saldo_insuficiente:
        print("Operação negada! Não possui esse valor na conta!")
    elif saques_diarios:
        print("Operação negada! limite de saques maximos atingidos.")
    elif valor > 0:
        saldo -= valor
        extrato+= f"saque: R$ {valor:.2f}\n"
        numero_saques += 1
        print("Saque realizado com sucesso! Aguarde a saída do dinheiro na boca do caixa!")
    else:
        print("Operação falhou, Valor informado é invalido")
    return saldo , extrato
    
def exibir_extrato(saldo , / , *, extrato,):
        print("=======================EXTRATO======================")
        print("Não houve movimentação bancaria." if not extrato else extrato)
        print(f"\nsaldo:\t\t R${saldo:.2f}\n")
        print("====================================================")

def Criar_usuario (usuarios):
    cpf=input("INFORME SEU CPF: ")
    usuario = filtrar_usuarios(cpf , usuarios)

    if usuario:
        print("Já existe um usuario com esse CPF! ")
        return
    
    nome= input("Informe seu nome completo: ")
    data_nascimento = input("Informe sua data de nascimento: (DD/MM/AAAA)")
    endereço = input("Informe seu endereço(lagradouro - numero - bairro - cidade - sigla estado)")

    usuarios.append({"nome": nome , "data_nascimento": data_nascimento,  "cpf":cpf , "endereço": endereço})

    print ("usuario Criado com sucesso! retornando ao MENU")

def nova_conta (agencia , numero_conta, usuarios):
        cpf=input("INFORME SEU CPF: ")
        usuario = filtrar_usuarios(cpf , usuarios)

        if usuario:
            print("Conta Criada com sucesso!")
            return{"agencia": agencia, "numero_conta": numero_conta ,"usuario": usuario}
        
        print("Usuario não foi encontrato, crie uma conta primeiro!")

def filtrar_usuarios(cpf, usuarios):

    usuarios_filtrados=[usuarios for usuario in usuarios if usuario ["cpf"] == cpf]
    return usuarios_filtrados[0] if usuarios_filtrados else None

def listar_contas(contas):
    for conta in contas:

        linha = f"""\
            #agência\t{conta['agencia']}
            #C/C:\t\t{conta['numero_conta']}
            #titular:\t{conta['usuario']}
        """    
    print("=" * 50)
    print(textwrap.dedent(linha))

def main():
    LIMITE_SAQUES = 3
    AGENCIA = "0001"
    saldo = 0
    limite = 500
    extrato = ""
    numero_saques = 0
    usuarios = []
    contas = []
    

    while True:
        opcao = menu()

        if opcao  == "D":
            valor= float(input("Informe o valor que deseja depositar: "))
            
            saldo, extrato = deposito(saldo , valor, extrato)

        elif opcao == "S":
            valor= float(input("Informe o valor que deseja sacar: "))
            
            saldo , extrato = sacar(
                valor = valor,
                saldo = saldo,
                limite = limite,
                extrato = extrato,
                numero_saques = numero_saques,
                LIMITE_SAQUES = LIMITE_SAQUES,
            )

        elif opcao == "E":
            exibir_extrato(saldo,extrato = extrato)
        
        elif opcao == "NU":
            Criar_usuario(usuarios)

        elif opcao == "NC":
            numero_conta = len(contas) + 1
            conta = nova_conta(AGENCIA , numero_conta , usuarios)

            if conta:
                contas.append(conta)

        elif opcao == "LC":

            listar_contas(contas)
       
        elif opcao == "Q":
            print("Saindo...")
            break

        else:
            print("Opção escolhida não existe, escolha uma opção valida...")

        
main()