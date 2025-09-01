# lista2
1)
presencas = { "segunda": {"Ana", "Bruno", "Carlos", "Diana"},
"terca": {"Ana", "Carlos", "Diana"},
"quarta": {"Ana", "Carlos", "Diana", "Eduardo"},
"quinta": {"Ana", "Bruno", "Carlos", "Diana"},
"sexta": {"Ana", "Carlos", "Diana"}}
presentes_todos_os_dias = set.intersection(*presencas.values())
todos_os_presentes = set.union(*presencas.values())
faltaram_pelo_menos_um_dia = todos_os_presentes - presentes_todos_os_dias
total_presencas = {}

for dia, alunos in presencas.items():
    for aluno in alunos:
        total_presencas[aluno] = total_presencas.get(aluno, 0) + 1
print("1. Alunos presentes todos os dias:")
print(presentes_todos_os_dias)

print("\n2. Alunos que faltaram em pelo menos um dia:")
print(faltaram_pelo_menos_um_dia)

print("\n3. Número total de presenças por aluno:")
for aluno, presencas in total_presencas.items():
    print(f"{aluno}: {presencas}")


2)

import math
distancias = []
for i in range(6):
    km = float(input(f"Digite a distância da viagem {i + 1} em km: "))
    distancias.append(km)
distancia_total = sum(distancias)

maior_distancia = max(distancias)
menor_distancia = min(distancias)

media = math.ceil(distancia_total / len(distancias))

print("\n--- Resultados ---")
print(f"Distância total percorrida: {distancia_total:.2f} km")
print(f"Maior distância: {maior_distancia:.2f} km")
print(f"Menor distância: {menor_distancia:.2f} km")
print(f"Média das distâncias (arredondada para cima): {media} km")

3)
produtos = [["Arroz", 10, 5.99],
["Feijão", 4, 7.50],
["Macarrão", 2, 3.40],
["Óleo", 8, 6.20],
["Açúcar", 3, 4.80]]

valor_total_estoque = sum(quantidade * preco for _, quantidade, preco in produtos)

produto_maior_valor = max(produtos, key=lambda item: item[1] * item[2])
maior_valor_total = produto_maior_valor[1] * produto_maior_valor[2]

estoque_baixo = [nome for nome, quantidade, _ in produtos if quantidade < 5]

def buscar_produto(nome_busca):
    for nome, quantidade, preco in produtos:
        if nome.lower() == nome_busca.lower():
            return {"nome": nome, "quantidade": quantidade, "preço_unitario": preco}
    return None

print(f"1. Valor total em estoque: R$ {valor_total_estoque:.2f}")

print(f"2. Produto de maior valor total em estoque: {produto_maior_valor[0]} (R$ {maior_valor_total:.2f})")

print("3. Produtos com estoque abaixo de 5 unidades:")
print(estoque_baixo)

nome_para_buscar = input("\nDigite o nome de um produto para buscar: ")
resultado = buscar_produto(nome_para_buscar)

print("\n4. Resultado da busca:")
if resultado:
    print(resultado)
else:
    print("Produto não encontrado.")

