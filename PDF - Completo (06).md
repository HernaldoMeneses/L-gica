# PDF - Completo (06)


<!-- Página 1 -->

# Aula Extra


### INSS (Técnico do Seguro Social)


### Raciocínio Lógico-Matemático


### Autor:


### Equipe Exatas Estratégia


### Concursos


### 14 de Junho de 2025



<!-- Página 2 -->

**Equipe Exatas Estratégia Concursos**


**Aula Extra**


# Índice


..............................................................................................................................................................................................


1) Equivalências Lógicas


3


..............................................................................................................................................................................................


2) Álgebra de Proposições


59


..............................................................................................................................................................................................


3) Questões Comentadas - Equivalências Lógicas - Cebraspe


82


..............................................................................................................................................................................................


4) Questões Comentadas - Álgebra de Proposições - Cebraspe


167


..............................................................................................................................................................................................


5) Lista de Questões - Equivalências Lógicas - Cebraspe


191


..............................................................................................................................................................................................


6) Lista de Questões - Álgebra de Proposições - Cebraspe


211


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


2


216



<!-- Página 3 -->

# APRESENTAÇÃO DA AULA


Fala, pessoal!


**O principal assunto da aula de hoje é equivalências lógicas.**


**O entendimento da aula é muito importante, porém igualmente importante é que você DECORE as**


principais equivalências lógicas. Equivalências lógicas existem para serem usadas, e o uso delas requer que


**você tenha as principais fórmulas "no sangue".**


**Em seguida, será abordado álgebra de proposições. Nesse assunto, você deve focar especialmente nas**


**propriedades comutativa, associativa e distributiva. Além disso, nesse tópico, trataremos do uso de**


**equivalências lógicas para a resolução de problemas de tautologia, contradição e contingência.**


**Como de costume, vamos exibir um resumo logo no início de cada tópico para que você tenha uma visão**


geral do conteúdo antes mesmo de iniciar o assunto.


Conte comigo nessa caminhada =)


**Prof. Eduardo Mocellin.**


**@edu.mocellin**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


3


216



<!-- Página 4 -->

# EQUIVALÊNCIAS LÓGICAS


**Duas proposições A e B são equivalentes quando todos os valores lógicos (V ou F) assumidos por elas são**


**iguais para todas as combinações de valores lógicos atribuídos às proposições simples que as compõem.**


Equivalência contrapositiva


**p→q ≡ ~q→~p**


Transformação da condicional (se...então) em disjunção inclusiva (ou)


**p→q ≡ ~p∨q**


Transformação disjunção inclusiva (ou) em condicional (se...então)


**p∨q ≡ ~p→q**


Dupla negação da proposição simples


**~(~p) ≡ p**


Negação da conjunção e da disjunção inclusiva (Leis de De Morgan)


**Para negar "e": negar ambas as proposições e trocar o "e" pelo "ou".**


**~(p∧q) ≡ ~p∨~q**


**Para negar "ou": negar ambas as proposições e trocar o "ou" pelo "e".**


**~(p∨q) ≡ ~p∧~q**


Negação da condicional (se...então)


**~(p→q) ≡ p∧~q**


Negação da conjunção (e) para a forma condicional (se...então)


**~(p∧q) ≡ p→~q**


**~(p∧q) ≡ q →~p**


Conjunção de condicionais


**Quando o termo comum é o consequente, a equivalência apresenta uma disjunção inclusiva no**


**antecedente.**


**(p→r)∧(q→r) ≡ (p∨q)→r**


**Quanto o termo comum é o antecedente, a equivalência apresenta uma conjunção no consequente.**


**(p→q)∧(p→r) ≡ p→(q∧r)**


**Equivalências lógicas**


**Equivalências fundamentais**


**Negações lógicas**


**Outras equivalências e negações**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


4


216



<!-- Página 5 -->

**Equivalências da disjunção exclusiva (ou...ou)**


**p∨q ≡ (~p)∨(~q)**


**p∨q ≡ (~p)q**


**p∨q ≡ p(~q)**


**Negações da disjunção exclusiva (ou...ou)**


**~(p∨q) ≡ pq**


**~(p∨q) ≡ (~p)∨q**


**~(p∨q) ≡ p∨(~q)**


**Equivalências da bicondicional (se e somente se)**


**pq ≡ (p→q)∧(q→p)**


**pq ≡ (~p)(~q)**


**pq ≡ (~p)∨q**


**pq ≡ p∨(~q)**


Negações da bicondicional (se e somente se)


**~(pq) ≡ p∨q**


**~(pq) ≡ (~p)q**


**~(pq) ≡ p(~ q)**


**~(pq) ≡ (p∧~q)∨(q∧~p)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


5


216



<!-- Página 6 -->

### O que é uma equivalência lógica


**Quando duas proposições apresentam a mesma tabela-verdade, dizemos que as proposições são**


**equivalentes.**


**A representação da equivalência lógica é dada pelo o símbolo ⇔ ou ≡. Se A é equivalente a B, podemos**


**escrever de duas maneiras:**


**A ⇔ B**


**A ≡ B**


**Observação: o símbolo de equivalência ⇔ é diferente do conectivo bicondicional **


Informalmente, podemos dizer que duas proposições são equivalentes quando elas têm o mesmo


significado. Exemplo:


**a: "Eu moro em Taubaté."**


**b: "Não é verdade que eu não moro em Taubaté."**


**O conceito de equivalência lógica pode ser melhor detalhado assim:**


**Duas proposições A e B são equivalentes quando todos os valores lógicos (V ou F)**


**assumidos por elas são iguais para todas as combinações de valores lógicos atribuídos às**


**proposições simples que as compõem.**


Vejamos um exemplo:


**Mostre que as proposições (p→q)∧(q→p) e pq são equivalentes.**


Para resolver esse problema, basta construirmos a tabela-verdade de ambas proposições. Como a


bicondicional já é conhecida por nós, precisamos simplesmente confeccionar a tabela-verdade de


**(p→q)∧(q→p) e comparar com a bicondicional pq.**


**Passo 1: determinar o número de linhas da tabela-verdade.**


**Temos duas proposições simples distintas, p e q. Logo, o número de linhas é 2𝑛= 22 = 4.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


6


216



<!-- Página 7 -->

**Passo 2: desenhar o esquema da tabela-verdade.**


**Para determinar (p→q)∧(q→p), precisamos obter (p→q) e (q→p).**


**Para determinar (p→q), precisamos obter p e q.**


**Para determinar (q→p), precisamos obter p e q.**


**Podemos também incluir, de imediato, na nossa tabela a condicional pq, pois vamos compará-la com a**


expressão que estamos querendo obter.


**Passo 3: atribuir V ou F às proposições simples de maneira alternada.**


**Passo 4: obter o valor das demais proposições.**


**A condicional p→q é falsa somente quando o antecedente p for verdadeiro e o consequente q for falso.**


**A condicional q→p é falsa somente quando o antecedente q for verdadeiro e o consequente p for falso.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


7


216



<!-- Página 8 -->

**A conjunção (p→q)∧(q→p) só será verdadeira quando p→q e q→p forem ambos verdadeiros.**


**Para a bicondicional, já sabemos que ela será verdadeira quando p e q tiverem o mesmo valor lógico.**


**Podemos perceber da análise da tabela-verdade acima que (p→q)∧(q→p) e pq assumem os exatos**


**mesmos valores lógicos para todas as possibilidades de valores lógicos de p e q. Logo, as proposições são**


equivalentes. Veja:


Podemos escrever:


**pq ⇔ (p→q)∧(q→p)**


ou


**pq ≡ (p→q)∧(q→p)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


8


216



<!-- Página 9 -->

### Equivalências fundamentais


**Existem três equivalências fundamentais que despencam em provas de concurso público:**


**• Equivalência contrapositiva;**


**• Transformação da condicional (se...então) em disjunção inclusiva (ou); e**


**• Transformação da disjunção inclusiva (ou) em condicional (se...então).**


### Equivalência contrapositiva


**A primeira equivalência fundamental é conhecida como contrapositiva da condicional:**


**p→q ≡ ~q→~p**


A equivalência é realizada do seguinte modo:


**1. Invertem-se as posições do antecedente e do consequente; e**


**2. Negam-se ambos os termos da condicional.**


Como exemplo, sejam as proposições:


**p: “Hoje choveu.”**


**q: “João fez a barba.”**


**Considere a seguinte condicional p→q:**


**p→q: "Se [hoje choveu], então [João fez a barba]."**


A condicional a seguir é equivalente à condicional original:


**~q→~p: "Se [João não fez a barba], então [hoje não choveu]."**


**Um erro muito explorado pelas bancas é dizer que p→q seria equivalente a ~p→~q. Isso**


porque é muito comum no dia a dia as pessoas cometerem esse erro.


**Observe o exemplo acima: "Se hoje choveu, então João fez a barba". Vamos supor que não**


choveu. O que podemos afirmar sobre a barba de João? Absolutamente nada, ele pode


**tanto ter feito quanto não ter feito a barba. Logo, não podemos dizer que "Se hoje não**


**choveu, então João não fez a barba" é equivalente à condicional original. Em outras**


**palavras, não podemos dizer que ~p→~q é equivalente a p→q.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


9


216



<!-- Página 10 -->

**Por outro lado, podemos afirmar sem dúvida que ~q→~p. Em outras palavras,**


**considerando a proposição original, podemos dizer que "Se João não fez a barba, então**


**hoje não choveu".**


**Em resumo:**


**p→q é equivalente a ~q→~p**


**p→q não é equivalente a ~p→~q**


**Mostre que são equivalentes p→q e ~q→~p.**


**Para mostrar a equivalência, montaremos a tabela-verdade de ~q→~p e compararemos com p→q.**


**Passos 1, 2 e 3: determinar o número de linhas da tabela-verdade, desenhar o esquema da tabela-verdade**


**e atribuir V ou F às proposições simples de maneira alternada.**


**Vamos também incluir p→q para fins de comparação.**


**Passo 4: obter o valor das demais proposições.**


**Para obter ~p e ~q, basta inverter o valor lógico de p e de q.**


**A condicional ~q→~p é falsa somente quando o antecedente ~q for verdadeiro e o consequente ~p for**


falso.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


10


216



<!-- Página 11 -->

**Por fim, a condicional p→q é falsa somente quando o antecedente p for verdadeiro e o consequente q for**


falso.


**Observe que os valores lógicos de p→q e ~q→~p são exatamente iguais para todas as linhas e, portanto,**


essas proposições são equivalentes.


Logo, podemos escrever:


**p→q ≡ ~q→~p**


Vamos resolver exercícios envolvendo essa equivalência que acabamos de aprender.


**(EPC/2023) Considere a seguinte afirmação:**


Se subir a montanha é difícil, então a paisagem compensa.


Assinale a alternativa que contém uma equivalente lógica à afirmação apresentada.


a) Subir a montanha é difícil e a paisagem compensa.


b) Subir a montanha não é difícil e a paisagem não compensa.


c) Se a paisagem não compensa, então subir a montanha não é difícil.


d) Se subir a montanha é difícil, então a paisagem não compensa.


e) Subir a montanha não é difícil ou a paisagem não compensa.


**Comentários:**


Sejam as proposições simples:


**m: "Subir a montanha é difícil."**


**p: "A paisagem compensa."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


11


216



<!-- Página 12 -->

**A sentença original pode ser descrita por m→p:**


**m→p: “Se [subir a montanha é difícil], então [a paisagem compensa].”**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**m→p ≡ ~p→~m**


A proposição equivalente pode ser descrita por:


**~p→~m: “Se [a paisagem não compensa], então [subir a montanha não é difícil]”.**


**Gabarito: Letra C.**


**(Pref. Bagé/2020) Uma proposição equivalente de “Se a prova está difícil, então Antônio não será aprovado**


**no concurso” é:**


a) A prova está difícil e Antônio não será aprovado no concurso.


b) Se Antônio for aprovado no concurso, então a prova não está difícil.


c) A prova está fácil e Antônio foi aprovado no concurso.


d) A prova está fácil e Antônio não foi aprovado no concurso.


e) A prova não está fácil e Antônio foi aprovado no concurso.


**Comentários:**


Sejam as proposições simples:


**p: "A prova está difícil."**


**a: "Antônio será aprovado no concurso."**


**A proposição original pode ser descrita por p→~a:**


**p→~a: “Se [a prova está difícil], então [Antônio não será aprovado no concurso].”**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


12


216



<!-- Página 13 -->

Para o caso em questão, temos:


**p→~a ≡ ~(~a)→~p**


**Como a dupla negação de a corresponde à própria proposição a, a condicional equivalente pode também ser**


**descrita por a→~p.**


**p→~a ≡ a→~p**


Logo, temos a seguinte proposição equivalente:


**a→~p: "Se [Antônio for aprovado no concurso], então [a prova não está difícil]."**


**Gabarito: Letra B.**


**Na questão anterior definimos originalmente a seguinte sentença declarativa afirmativa:**


**a: "Antônio será aprovado no concurso."**


A sua negação corresponde a:


**~a: "Antônio não será aprovado no concurso."**


**A proposição original, nesse caso, foi descrita por p→~a.**


**Poderíamos ter resolvido a questão definindo originalmente uma sentença declarativa**


**negativa. Isso em nada altera o gabarito. Poderíamos, portanto, ter definido a proposição**


**a como:**


**a: "Antônio não será aprovado no concurso."**


Nesse caso, a sua negação seria:


**~a: "Antônio será aprovado no concurso."**


**A proposição original, a partir dessas novas definições, seria descrita por p→a.**


**A seguir, vamos resolver a mesma questão de outro modo. Compare com a resolução anterior.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


13


216



<!-- Página 14 -->

**(Pref. Bagé/2020) Uma proposição equivalente de “Se a prova está difícil, então Antônio não será aprovado**


**no concurso” é:**


a) A prova está difícil e Antônio não será aprovado no concurso.


b) Se Antônio for aprovado no concurso, então a prova não está difícil.


c) A prova está fácil e Antônio foi aprovado no concurso.


d) A prova está fácil e Antônio não foi aprovado no concurso.


e) A prova não está fácil e Antônio foi aprovado no concurso.


**Comentários:**


Considere as proposições simples:


**p: "A prova está difícil."**


**a: "Antônio não será aprovado no concurso."**


**Note que, nesse caso, a negação da proposição a será:**


**~a: "Antônio será aprovado no concurso."**


**A proposição original é descrita por p→a:**


**p→a: “Se [a prova está difícil], então [Antônio não será aprovado no concurso].”**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**p→a ≡ ~a→~p**


Logo, temos a seguinte proposição equivalente:


**~a→~p: "Se [Antônio for aprovado no concurso], então [a prova não está difícil]."**


**Gabarito: Letra B.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


14


216



<!-- Página 15 -->

### Transformação da condicional (se...então) em disjunção inclusiva (ou)


**A segunda equivalência fundamental é a transformação da condicional (se...então; →) em disjunção**


**inclusiva (ou; ∨):**


**p→q ≡ ~p∨q**


A equivalência é realizada do seguinte modo:


**1. Nega-se o primeiro termo;**


**2. Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**3. Mantém-se o segundo termo.**


Como exemplo, considere novamente a seguinte condicional:


**p→q: "Se [hoje choveu], então [João fez a barba]."**


Observe que a frase seguinte é equivalente:


**~p∨q: "[Hoje não choveu] ou [João fez a barba]."**


**Mostre que são equivalentes p→q e ~p∨q**


**Para mostrar a equivalência, montaremos a tabela-verdade de ~p∨q e compararemos com p→q.**


**Passos 1, 2 e 3: determinar o número de linhas, desenhar o esquema e atribuir V ou F às proposições**


**simples de maneira alternada.**


**Vamos também incluir p→q para fins de comparação.**


**Passo 4: obter o valor das demais proposições.**


**Para obter ~p basta inverter o valor lógico de p.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


15


216



<!-- Página 16 -->

**A disjunção inclusiva ~p∨q só será falsa quando ~p e q forem ambos falsos.**


**Por fim, a condicional p→q é falsa somente quando o antecedente p for verdadeiro e o consequente q for**


falso.


**Observe que os valores lógicos de p→q e ~p∨q são exatamente iguais para todas as linhas e, portanto, essas**


proposições são equivalentes.


Logo, podemos escrever:


**p→q ≡ ~p∨q**


Antes de realizar alguns exercícios sobre essa equivalência, é importante que você saiba que a condicional


**p→q apresenta somente duas possíveis equivalências: ~q→~p e ~p∨q:**


**A condicional p→q apresenta somente duas possíveis equivalências:**


**p→q ≡ ~q→~p**


**p→q ≡ ~p∨q**


**Portanto, uma condicional só pode ser equivalente a outra condicional ou a uma disjunção**


**inclusiva.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


16


216



<!-- Página 17 -->

Vamos resolver exercícios envolvendo essa equivalência que acabamos de aprender.


**(PROCON-DF/2023) A respeito de raciocínio lógico, julgue o item.**


As proposições “Se Alice é uma estudante de medicina, então ela é inteligente” e “Alice não é uma estudante


de medicina ou é inteligente” são equivalentes.


**Comentários:**


Sejam as proposições simples:


**e: "Alice é uma estudante de medicina."**


**i: "Alice é inteligente."**


**A proposição original pode ser descrita por e→i:**


**e→i: "Se [Alice é uma estudante de medicina], então [ela (Alice) é inteligente]."**


**Note que a questão sugere que a proposição original é equivalente a uma disjunção inclusiva (ou; ∨).**


**Devemos, portanto, usar a equivalência da transformação da condicional (se...então; →) em disjunção**


**inclusiva (ou; ∨).**


**p→q ≡ ~p∨q**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**e→i ≡ ~e∨i**


A proposição equivalente pode ser descrita por:


**~e∨i: "[Alice não é uma estudante de medicina] ou [(Alice) é inteligente]."**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


17


216



<!-- Página 18 -->

**(PM RN/2023) De acordo com o Raciocínio Lógico proposicional uma frase que equivale a “Se o oficial faltou**


ao serviço, então a instrução foi cancelada” é a frase:


a) O oficial não faltou ao serviço ou a instrução foi cancelada


b) O oficial não faltou ao serviço ou a instrução não foi cancelada


c) O oficial faltou ao serviço ou a instrução foi cancelada


d) O oficial faltou ao serviço ou a instrução não foi cancelada


e) O oficial não faltou ao serviço e a instrução foi cancelada


**Comentários:**


Sejam as proposições simples:


**f: "O oficial faltou ao serviço."**


**c: "A instrução foi cancelada."**


**A proposição original pode ser descrita por f→c:**


**f→c: “Se [o oficial faltou ao serviço], então [a instrução foi cancelada].”**


Note que a proposição original é uma condicional e, nas alternativas, as possíveis opções de equivalência são


**disjunções inclusivas (ou, ∨) e uma conjunção (e; ∧). Nesse caso, não devemos utilizar a equivalência**


**contrapositiva, pois ela resulta em uma nova condicional. Devemos, portanto, usar a equivalência da**


**transformação da condicional (se...então; →) em disjunção inclusiva (ou; ∨):**


**p→q ≡ ~p∨q**


A equivalência é realizada do seguinte modo:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**f→c ≡ ~f∨c**


A proposição equivalente pode ser descrita por:


**~f∨c: "[O oficial não faltou ao serviço] ou [a instrução foi cancelada]."**


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


18


216



<!-- Página 19 -->

**(Pref. S Parnaíba/2023) Considerando como verdadeira a sentença “Se Marcos cozinha, então ele não lava**


a louça”, assinale a alternativa que apresenta uma sentença equivalente a esta.


a) Marcos não cozinha ou não lava a louça.


b) Marcos não cozinha ou lava a louça.


c) Se Marcos não lava a louça, então ele cozinha.


d) Se Marcos lava a louça, então ele cozinha.


**Comentários:**


Sejam as proposições simples:


**c: "Marcos cozinha."**


**l: "Marcos lava a louça."**


**A proposição original pode ser descrita por c→~l:**


**c→~l: “Se [Marcos cozinha], então [ele não lava a louça].”**


**As alternativas apresentam tanto condicionais (se...então; →) quanto disjunções inclusivas (ou; ∨) como**


**equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a condicional:**


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p∨q (transformação da condicional em disjunção inclusiva)**


Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**c→~l ≡ ~(~l)→~c**


**A dupla negação de l corresponde à proposição original l. Ficamos com:**


**c→~l ≡ l→~c**


A proposição equivalente pode ser descrita por:


**l→~c: "Se [Marcos lava a louça], então [ele (Marcos) não cozinha]."**


Veja que essa equivalência não está nas alternativas apresentadas.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


19


216



<!-- Página 20 -->

Vamos agora utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o seguinte


procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**c→~l ≡ ~c∨~l**


A proposição equivalente pode ser descrita por:


**~c∨~l: " [Marcos não cozinha] ou [não lava a louça]."**


**Gabarito: Letra A.**


**(CM POA/2012) Se p e q são proposições, e o símbolo ~ denota negação, o símbolo ∨ denota o conetivo**


**"ou", o símbolo ∧ denota o conetivo "e", e o símbolo → denota o conetivo condicional, então a proposição**


**(p→~q) é equivalente à seguinte fórmula**


**a) (~p∧~q)**


**b) ~(p∨q)**


**c) (~p∧q)**


**d) (~p∨q)**


**e) (~p∨~q)**


**Comentários:**


Note que a proposição original é uma condicional e, nas alternativas, as possíveis opções de equivalência são


**a conjunção (e; ∧) e a disjunção inclusiva (ou; ∨). Nesse caso, não devemos utilizar a equivalência**


**contrapositiva, pois ela resulta em uma nova condicional. Devemos, portanto, aplicar a seguinte**


equivalência fundamental:


**p→q ≡ ~p∨q**


A equivalência é realizada do seguinte modo:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


20


216



<!-- Página 21 -->

**Aplicando essa equivalência para (p→~q), temos:**


**p→(~q) ≡ ~p∨(~q)**


**A equivalência obtida corresponde à alternativa E: (~p∨~q).**


**Gabarito: Letra E.**


### Transformação disjunção inclusiva (ou) em condicional (se...então)


**A terceira equivalência fundamental para sua prova é a transformação da disjunção inclusiva (ou; ∨) em**


**condicional (se...então; →):**


**p∨q ≡ ~p→q**


A equivalência é realizada do seguinte modo:


**1. Nega-se o primeiro termo;**


**2. Troca-se a disjunção inclusiva (ou; ∨) pela condicional (se...então; →); e**


**3. Mantém-se o segundo termo.**


Como exemplo, considere a seguinte disjunção inclusiva:


**p∨q: "[Pedro estuda] ou [Maria trabalha]."**


Observe que a frase seguinte é equivalente:


**~p→q: "Se [Pedro não estuda], então [Maria trabalha]."**


**Mostre que são equivalentes p∨q e ~p→q.**


**Para demonstrar a equivalência, poderíamos estruturar a tabela-verdade de ~p→q e comparar com p∨q,**


como feito nos exemplos anteriores. Contudo, existe uma outra forma.


Já vimos que uma possível equivalência da condicional corresponde a negar o primeiro termo e realizar uma


disjunção inclusiva com o segundo termo. A equivalência que conhecemos é:


**p→q ≡ ~p∨q**


**Como as proposições p e q são arbitrárias (poderíamos ter chamado de r e s, por exemplo), podemos chamar**


**a primeira proposição de (~p). Assim, continuamos com a mesma regra: negamos o primeiro termo e**


realizamos uma disjunção inclusiva com o segundo termo.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


21


216



<!-- Página 22 -->

**(~p)→q ≡ ~(~p)∨q**


**A dupla negação de uma proposição simples é equivalente à própria proposição simples, isto é, ~(~p) ≡ p.**


Substituindo esse fato na equivalência acima, temos:


**(~p)→q ≡ p∨q**


Agora basta alterar a ordem da equivalência acima para chegarmos ao resultado que queremos:


**p∨q ≡~p→q**


Vamos resolver exercícios envolvendo essa equivalência que acabamos de aprender.


**(EPC/2023) Posso contar com os amigos ou ficarei sozinho. Uma afirmação que é logicamente equivalente a**


afirmação anterior é:


a) Se não posso contar com os amigos, então ficarei sozinho.


b) Se posso contar com os amigos, então ficarei sozinho.


c) Se não posso contar com os amigos, então não ficarei sozinho.


d) Se ficarei sozinho, então não posso contar com os amigos.


e) Posso contar com os amigos e ficarei sozinho.


**Comentários:**


Sejam as proposições simples:


**a: "Posso contar com os amigos."**


**s: "Ficarei sozinho."**


**A proposição original pode ser descrita por a∨s:**


**a∨s: "[Posso contar com os amigos] ou [ficarei sozinho]."**


**Sabemos que a disjunção inclusiva (ou; ∨) apresenta uma equivalência fundamental dada por p∨q ≡ ~p→q.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (ou; ∨) pela condicional (se...então; →); e**


**• Mantém-se o segundo termo.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


22


216



<!-- Página 23 -->

Aplicando essa equivalência para proposição em questão, ficamos com:


**a∨s ≡ ~a→s**


A equivalência obtida é descrita por:


**~a→s: "Se [não posso contar com os amigos], então [ficarei sozinho]."**


**Gabarito: Letra A.**


**(Pref. Campinas/2019) Uma afirmação equivalente a: “Os cantadores da madrugada saíram hoje ou eu não**


ouço bem”, é


a) Os cantadores da madrugada não saíram hoje ou eu ouço bem.


b) Os cantadores da madrugada saíram hoje e eu ouço bem.


c) Se os cantadores da madrugada saíram hoje, então eu não ouço bem.


d) Os cantadores da madrugada não saíram hoje e eu ouço bem.


e) Se os cantadores da madrugada não saíram hoje, então eu não ouço bem.


**Comentários:**


Sejam as proposições simples:


**c: "Os cantadores da madrugada saíram hoje."**


**o: "Eu ouço bem."**


**A proposição original pode ser descrita por c∨~o.**


**c∨~o: "[Os cantadores da madrugada saíram hoje] ou [eu não ouço bem]."**


**Sabemos que a disjunção inclusiva (ou; ∨) apresenta uma equivalência fundamental dada por p∨q ≡ ~p→q.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (ou; ∨) pela condicional (se...então; →); e**


**• Mantém-se o segundo termo.**


Aplicando essa equivalência para proposição em questão, ficamos com:


**c∨~o ≡ ~c→~o**


A equivalência obtida é descrita por:


**~c→~o: "Se [os cantadores da madrugada não saíram hoje], então [eu não ouço bem]."**


**Gabarito: Letra E.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


23


216



<!-- Página 24 -->

### Negações Lógicas


**Nesse tópico iremos estudar as principais negações lógicas. Antes de apresentarmos as negações, é**


**importante que você entenda que uma negação lógica acaba sendo uma equivalência proveniente da**


**negação de uma proposição.**


**Veremos mais adiante, por exemplo, que a negação de p∧q, que pode ser representada por ~(p∧q),**


**corresponde a ~p∨~q. Nesse caso:**


**• Podemos dizer que a negação de p∧q é ~p∨~q;**


**• Podemos dizer que ~(p∧q) é equivalente a ~p∨~q.**


**Ao se construir negação de uma proposição, constrói-se uma nova proposição com valores lógicos sempre**


**opostos aos da proposição original. Para o exemplo apresentado, ~p∨~q sempre terá o valor contrário da**


**proposição p∧q para todas as linhas da tabela-verdade, conforme pode ser observado a seguir:**


**Em outras palavras, ~p∨~q terá o valor lógico da negação de p∧q, dada por ~(p∧q), para todas as linhas da**


tabela-verdade:


Veremos a seguir as principais negações que você precisa saber.


### Dupla negação da proposição simples


**Um resultado importante que pode ser obtido da tabela verdade é que a negação da negação de p sempre**


**tem valor lógico igual a proposição p, ou seja, é equivalente a p.**


**~(~p) ≡ p**


A prova dessa equivalência corresponde à tabela-verdade abaixo.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


24


216



<!-- Página 25 -->

**Como exemplo, temos que a dupla negação "Não é verdade que [Joãozinho não comeu o chocolate]" é**


**equivalente a "Joãozinho comeu o chocolate".**


**A negação da negação de p é equivalente a p.**


**~ (~p) ≡ p**


### Negação da conjunção e da disjunção inclusiva (Leis de De Morgan)


**Nesse tópico, veremos como se nega a conjunção (e; ∧) e a disjunção inclusiva (ou; ∨). Essas negações são**


**conhecidas como Leis de De Morgan.**


**Negação da conjunção (e; ∧)**


**Para realizar a negação conjunção p∧q, deve-se seguir o seguinte procedimento:**


**1. Negam-se ambas as parcelas da conjunção (e; ∧); e**


**2. Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Como resultado, podemos dizer que a negação de p∧q, também conhecida por ~(p∧q), é equivalente a**


**~p∨~q:**


**~(p∧q) ≡ ~p∨~q**


Como exemplo, considere as seguintes proposições simples:


**p: "Comi lasanha."**


**q: "Bebi refrigerante."**


A conjunção entre dessas duas proposições pode ser descrita por:


**p∧q: "[Comi lasanha] e [bebi refrigerante]."**


A negação dessa proposição composta é:


**~(p∧q) ≡ ~p∨~q: "[Não comi lasanha] ou [não bebi refrigerante]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


25


216



<!-- Página 26 -->

**Mostre que são equivalentes ~(p∧q) e ~p ∨~q.**


**Passos 1, 2 e 3: determinar o número de linhas, estruturar a tabela-verdade e atribuir V ou F às proposições**


**simples de maneira alternada.**


Para fins de comparação, vamos incluir ambas as proposições em uma mesma tabela.


**Passo 4: obter o valor das demais proposições.**


**Para obter ~p e ~q, basta inverter o valor lógico de p e de q.**


**A conjunção p∧q só é verdadeira quando p e q são verdadeiras. Nos demais casos, a conjunção será falsa.**


**A proposição ~(p∧q) é obtida pela negação de p∧q.**


**Finalmente, temos que ~p∨~q é falsa apenas quando ~p e ~q forem ambas falsas.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


26


216



<!-- Página 27 -->

**Observe que os valores lógicos assumidos por ~(p∧q) e ~p∨~q são iguais para todas as linhas da tabela-**


verdade.


**Portanto, podemos escrever que a negação de p∧q, dada por ~(p∧q), é equivalente a ~p∨~q.**


**~(p∧q) ≡ ~p∨~q**


**Negação da disjunção inclusiva (ou; ∨)**


**De modo semelhante à negação da conjunção, para negarmos a disjunção inclusiva p∨q, devemos seguir o**


seguinte procedimento:


**1. Negam-se ambas as parcelas da disjunção inclusiva (ou; ∨); e**


**2. Troca-se a disjunção inclusiva (ou; ∨) pela conjunção (e; ∧).**


**Como resultado disso, podemos escrever que a negação de p∨q, também conhecida por ~(p∨q), é**


**equivalente a ~p∧~q:**


**~ (p∨q) ≡ ~p∧~q**


Vejamos um exemplo:


**p∨q: "[Comi lasanha] ou [bebi refrigerante]."**


A negação dessa proposição composta é:


**~(p∨q) ≡ ~p∧~q: "[Não comi lasanha] e [não bebi refrigerante]."**


Essa equivalência pode ser constatada na tabela-verdade a seguir:


**A seguir temos um mnemônico que resume as duas Leis de De Morgan:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


27


216



<!-- Página 28 -->

**Leis de De Morgan**


**Para negar o "e": negar ambas as proposições e trocar o "e" pelo "ou".**


**~(p∧q) ≡ ~p∨~q**


**Para negar o "ou": negar ambas as proposições e trocar o "ou" pelo "e".**


**~(p∨q) ≡ ~p∧~q**


**Vamos agora resolver exercícios envolvendo as Leis de De Morgan.**


**(BBTS/2023) Considere a afirmação a seguir.**


“Eu fiz dieta e não emagreci.”


A negação lógica dessa afirmação é:


a) Eu não fiz dieta e não emagreci.


b) Eu não fiz dieta ou emagreci.


c) Eu não fiz dieta e emagreci.


d) Eu não fiz dieta ou não emagreci.


e) Eu fiz dieta e emagreci.


**Comentários:**


Sejam as proposições simples:


**d: "Eu fiz dieta."**


**e: "Eu emagreci."**


**A proposição original pode ser escrita pela conjunção d∧~e:**


**d∧~e: "[Eu fiz dieta] e [(eu) não emagreci]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


28


216



<!-- Página 29 -->

**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção (e; ∧); e**


**• Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(d∧~e) ≡ ~d∨~(~e)**


**A dupla negação da proposição simples e corresponde à proposição original. Ficamos com:**


**~(d∧~e) ≡ ~d∨e**


Logo, a negação requerida pode ser descrita por:


**~d∨e: “[Eu não fiz dieta] ou [(eu) emagreci].”**


**Gabarito: Letra B.**


**(AGENERSA/2023) Considere a afirmação:**


“Caminho ou não saio do lugar.”


Assinale a opção que apresenta sua negação lógica.


a) Não caminho ou não saio do lugar.


b) Caminho ou saio do lugar.


c) Não caminho ou saio do lugar.


d) Caminho e não saio do lugar.


e) Não caminho e saio do lugar.


**Comentários:**


Sejam as proposições simples:


**c: "Caminho."**


**s: "Saio do lugar."**


**A proposição original pode ser escrita pela disjunção inclusiva c∨~s:**


**c∨~s: "[Caminho] ou [não saio do lugar]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


29


216



<!-- Página 30 -->

**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva (ou; ∨); e**


**• Troca-se a disjunção inclusiva (ou; ∨) pela conjunção (e; ∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~(c∨~s) ≡ ~c∨~(~s)**


**A dupla negação da proposição simples s corresponde à proposição original. Ficamos com:**


**~(c∨~s) ≡ ~c∨s**


Logo, a negação requerida pode ser descrita por:


**~c∨s: “[Não caminho] e [saio do lugar].”**


**Gabarito: Letra E.**


**(PM CE/2023) Sabendo-se que não é verdade que o policial militar de serviço pode dormir e pode usar a**


**viatura para fins pessoais, é correto afirmar que:**


a) O policial militar de serviço pode dormir ou pode usar a viatura para fins pessoais.


b) O policial militar de serviço não pode dormir ou não pode usar a viatura para fins pessoais.


c) O policial militar de serviço pode dormir ou não pode usar a viatura para fins pessoais.


d) O policial militar de serviço não pode dormir ou pode usar a viatura para fins pessoais.


e) O policial militar de serviço não pode dormir e não pode usar a viatura para fins pessoais.


**Comentários:**


Sejam as proposições simples:


**d: "O policial militar de serviço pode dormir."**


**v: "O policial militar de serviço pode usar a viatura para fins pessoais."**


**Note que a proposição original pode ser descrita por ~(d∧v):**


**~(d∧v): "Não é verdade que [(o policial militar de serviço pode dormir) e ((o policial militar de serviço)**


**pode usar a viatura para fins pessoais)]."**


**Observe que a proposição original, ~(d∧v), é a negação da conjunção (d∧v). Como a questão pergunta por**


**algo que é correto de se afirmar, devemos encontrar algo que é equivalente a ~(d∧v), ou seja, devemos**


**negar (d∧v).**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


30


216



<!-- Página 31 -->

**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção (e; ∧); e**


**• Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~(d∧v) ≡ ~d∨~v**


Logo, a negação requerida pode ser descrita por:


**~d∨~v: "[O policial militar de serviço não pode dormir] ou [(o policial militar de serviço) não pode usar a**


**viatura para fins pessoais]."**


**Gabarito: Letra B.**


### Negação da condicional (se...então)


**A negação de p→q é realizada por meio da seguinte equivalência:**


**~(p→q) ≡ p∧~q**


A negação da condicional é realizada do seguinte modo:


**1. Mantém-se o primeiro termo;**


**2. Troca-se a condicional (se...então; →) pela conjunção (e; ∧); e**


**3. Nega-se o segundo termo.**


Como exemplo, considere a seguinte condicional:


**p→q: "Se [eu comi lasanha], então [eu bebi refrigerante]."**


A negação dessa expressão pode ser escrita como:


**~ (p→q) ≡ p∧~q: "[Eu comi lasanha] e [eu não bebi refrigerante]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


31


216



<!-- Página 32 -->

**Mostre que ~(p→q) é equivalente a p∧~q.**


**Para demonstrar a equivalência, poderíamos estruturar a tabela-verdade de ~(p→q) e comparar com p∧~q,**


como feito nos exemplos anteriores. Contudo, existe uma outra forma.


Conhecemos a seguinte equivalência fundamental:


**p→q ≡ ~p∨q**


Se negarmos ambos os lados da equivalência anterior, obteremos:


**~(p→q) ≡ ~((~p)∨q)**


O lado direito dessa equivalência é a negação de uma disjunção inclusiva. Utilizando a equivalência de De


Morgan, obtemos:


**~(p→q) ≡ ~(~p)∧~q**


**A negação da negação da proposição simples p é a própria proposição original. Portanto:**


**~(p→q) ≡ p∧~q**


**Essa negação é muito importante e deve ser memorizada.**


**~(p→q) ≡ p∧~q**


É muito importante também que você não confunda a equivalência da condicional com a negação da


condicional.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


32


216



<!-- Página 33 -->

**Não confunda as seguintes equivalências**


**p→q ≡ ~p∨q**


**~(p→q) ≡ p∧~q**


Vamos resolver exercícios envolvendo essa negação que acabamos de aprender.


**(DPE SP/2023) Uma afirmação que corresponde a uma negação da lógica da afirmação:**


'Se cada escultura é uma obra de arte, então a chuva é uma grande artista”, é


a) Se a chuva não é uma grande artista, então cada escultura não é uma obra de arte.


b) Cada escultura é uma obra de arte ou a chuva é uma grande artista.


c) Cada escultura não é uma obra de arte ou a chuva não é uma grande artista.


d) Cada escultura é uma obra de arte, e a chuva não é uma grande artista.


e) Se cada escultura não é uma obra de arte, então a chuva não é uma grande artista.


**Comentários:**


Sejam as proposições simples:


**o: "Cada escultura é uma obra de arte."**


**a: "A chuva é uma grande artista."**


**A sentença original pode ser descrita por o→a:**


**o→a: “Se [cada escultura é uma obra de arte], então [a chuva é uma grande artista]”.**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela conjunção (e; ∧); e**


**• Nega-se o segundo termo.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


33


216



<!-- Página 34 -->

Para o caso em questão, temos:


**~(o→a) ≡ o∧~a**


Logo, a negação pode ser descrita por:


**o∧~a: "[Cada escultura é uma obra de arte] e [a chuva não é uma grande artista]."**


**Gabarito: Letra D.**


**(MPE SP/2023) Considere a proposição:**


“Se Maria não sabe Matemática, então ela erra problemas de porcentagem”.


Assinale a opção que apresenta a negação dessa proposição.


a) Se Maria sabe Matemática, então ela não erra problemas de porcentagem.


b) Se Maria não sabe Matemática, então ela não erra problemas de porcentagem.


c) Se Maria não erra problemas de porcentagem, então ela sabe Matemática.


d) Maria não sabe Matemática e não erra problemas de porcentagem.


e) Maria sabe Matemática e erra problemas de porcentagem.


**Comentários:**


Sejam as proposições simples:


**m: "Maria sabe Matemática."**


**p: "Maria erra problemas de porcentagem."**


**A sentença original pode ser descrita por ~m→p:**


**~m→p: “Se [Maria não sabe Matemática], então [ela (Maria) erra problemas de porcentagem]”.**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela conjunção (e; ∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(~m→p) ≡ ~m∧~p**


Logo, a negação pode ser descrita por:


**~m∧~p: "[Maria não sabe Matemática] e [(Maria) não erra problemas de porcentagem]."**


**Gabarito: Letra D.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


34


216



<!-- Página 35 -->

### Questões com mais de uma equivalência


**Para fins de resolução de questões de concurso público, é importante que você se familiarize com a utilização**


**de mais de uma equivalência em um mesmo problema.**


Vamos praticar com algumas questões.


**(SEPLAN RR/2023) Considerando os conectivos lógicos usuais, que as letras maiúsculas representam**


**proposições lógicas e que o símbolo ~ representa a negação de uma proposição, julgue o item subsecutivo.**


**A expressão (A∨B)→C é equivalente à expressão (~A∧~B)∨C.**


**Comentários:**


**Note que originalmente temos uma condicional cujo antecedente é (A∨B) e cujo consequente é C. Sabemos**


que a condicional apresenta somente duas equivalências:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p∨q (transformação da condicional em disjunção inclusiva)**


Como a proposição composta sugerida como equivalente não é uma condicional, vamos utilizar a segunda


equivalência.


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(A∨B)→C ≡ ~(A∨B)∨C**


**Note que ~(A∨B) é a negação de (A∨B), podendo ser desenvolvida por De Morgan. Para negar a disjunção**


**inclusiva "ou" negam-se as duas proposições e troca-se o "ou" pelo "e". Ficamos com:**


**(A∨B)→C ≡ (~A∧~B)∨C**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


35


216



<!-- Página 36 -->

**(TJ SP/2023) Em uma reunião, com seus colaboradores, o chefe do atendimento diz: “Se o atendimento é**


bom, então o cliente fica satisfeito e volta”. A alternativa que contém uma afirmação equivalente à afirmação


do chefe é:


a) Se o cliente fica satisfeito e volta, então o atendimento é bom.


b) Se o cliente não fica satisfeito ou não volta, então o atendimento não é bom.


c) O cliente fica satisfeito ou volta e o atendimento é bom.


d) Se o cliente não fica satisfeito ou volta, então o atendimento não é bom.


e) O atendimento é bom e o cliente fica satisfeito e volta.


**Comentários:**


Sejam as proposições simples:


**b: "O atendimento é bom."**


**s: "O cliente fica satisfeito."**


**v: "O cliente volta."**


**A sentença original pode ser descrita por b→(s∧v):**


**b→(s∧v): “Se [o atendimento é bom], então [(o cliente fica satisfeito) e ((o cliente) volta)].”**


**Note que originalmente temos uma condicional cujo antecedente é b e cujo consequente é (s∧v). Sabemos**


que a condicional apresenta somente duas equivalências:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p∨q (transformação da condicional em disjunção inclusiva)**


**Vamos começar utilizando a equivalência contrapositiva: p→q ≡ ~q→~p. Para aplicar essa equivalência,**


devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**b→(s∧v) ≡ ~(s∧v)→~b:**


**Note que ~(s∧v) é a negação de (s∧v), podendo ser desenvolvida por De Morgan. Para negar a conjunção**


**"e" negam-se as duas proposições e troca-se o "e" pelo "ou". Ficamos com:**


**b→(s∧v) ≡ (~s∨~v)→~b:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


36


216



<!-- Página 37 -->

**Note que a proposição obtida como equivalente corresponde à alternativa B, que é o gabarito da questão:**


**(~s∨~v)→~b: "Se [(o cliente não fica satisfeito) ou ((o cliente) não volta)], então [o atendimento não é**


**bom]."**


**Para fins didáticos, vamos aplicar a segunda equivalência da condicional, dada por p∨q ≡ ~p→q. Para aplicar**


essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (ou; ∨) pela condicional (se...então; →); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**b→(s∧v) ≡ ~b∨(s∧v)**


Ficamos com a seguinte equivalência:


**~b∨(s∧v): "[O atendimento não é bom] ou [(o cliente fica satisfeito) e ((o cliente) volta)]."**


Veja que não temos essa opção nas alternativas.


**Gabarito: Letra B.**


**(CBM SC/2023) Dentre as alternativas a seguir, aquela que contém a negação lógica da proposição composta**


“Estou doente e, se o médico permite, então viajo” é:


a) Estou doente e o médico permite e não viajo.


b) Não estou doente e o médico permite e viajo.


c) Estou doente ou o médico permite e não viajo.


d) Não estou doente e o médico permite e não viajo.


e) Não estou doente ou o médico permite e não viajo.


**Comentários:**


Sejam as proposições simples:


**d: "Estou doente."**


**m: "O médico permite."**


**v: "Eu viajo."**


**A sentença original pode ser descrita por d∧(m→v):**


**d∧(m→v): “[Estou doente] e, [se (o médico permite), então ((eu) viajo)]”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


37


216



<!-- Página 38 -->

**Devemos negar a sentença original. Note que temos uma conjunção (e; ∧) entre a proposição simples d e a**


**condicional (m→v).**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção (e; ∧);**


**• Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~[d∧(m→v)] ≡ ~d∨~(m→v)**


**Note que uma das parcelas obtidas, ~(m→v), é a negação da condicional (m→v).**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela conjunção (e; ∧); e**


**• Nega-se o segundo termo.**


Logo, ficamos com:


**~[d∧(m→v)] ≡ ~d∨(m∧~v)**


Logo, a negação requerida corresponde a:


**~d∨(m∧~v): "[Não estou doente] ou [(o médico permite) e (não viajo)]."**


**Gabarito: Letra E.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


38


216



<!-- Página 39 -->

### Outras equivalências e negações


**Neste tópico, serão apresentadas outras equivalências e negações que, apesar de apresentarem baixa**


**incidência, podem aparecer na sua prova.**


### Negações da conjunção (e) para a forma condicional (se...então)


Existem duas maneiras de se negar a conjunção de modo que ela adquira a forma condicional:


**~(p∧q) ≡ p→~q**


**~(p∧q) ≡ q→~p**


Considere, por exemplo, a seguinte conjunção:


**p∧q: "[Comi lasanha] e [bebi refrigerante]."**


**Além de negar por De Morgan, temos as seguintes possíveis negações de p∧q:**


**~(p∧q) ≡ p→~q: "Se [comi lasanha], então [não bebi refrigerante]."**


**~(p∧q) ≡ q→~p: "Se [bebi refrigerante], então [não comi lasanha]."**


**Mostre que ~(p∧q) e p→~q são equivalentes.**


Utilizando a negação da conjunção por De Morgan, temos:


**~(p∧q) ≡ ~p∨~q**


Chegamos a uma disjunção inclusiva (ou; ∨), mas queremos encontrar uma condicional (se...então, →). Como


proceder? Basta lembrar que existe uma equivalência fundamental que correlaciona a disjunção inclusiva


**com a condicional, que é dada por p∨q ≡ ~p→q.**


Essa equivalência nos diz basicamente que, para levar uma disjunção inclusiva para a condicional, devemos


**negar o primeiro termo, trocar a disjunção inclusiva pela condicional e manter o segundo termo. Aplicando**


**esse procedimento para ~p∨~q, temos:**


**~(p∧q) ≡ ~(~p)→~q**


**A dupla negação da proposição simples p é a própria proposição original. Assim, chegamos ao resultado**


**pretendido:**


**~(p∧q) ≡ p→~q**


**Agora que sabemos que ~(p∧q) é equivalente a p→~q, a prova da outra equivalência fica mais simples. Veja:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


39


216



<!-- Página 40 -->

**Mostre que ~(p∧q) e q→~p são equivalentes.**


Temos a seguinte equivalência:


**~(p∧q) ≡ p→~q**


**Aplicando a equivalência contrapositiva em p→~q, ficamos com:**


**~(p∧q) ≡ ~(~q)→~p**


**A dupla negação da proposição simples q é a própria proposição original. Assim, chegamos ao resultado**


**pretendido:**


**~(p∧q) ≡ q→~p**


**~(p∧q) ≡ p→~q**


**~(p∧q) ≡ q →~p**


**(MRE/2016) Considere a sentença "Corro e não fico cansado". Uma sentença logicamente equivalente à**


**negação da sentença dada é:**


a) Se corro então fico cansado.


b) Se não corro então não fico cansado.


c) Não corro e fico cansado.


d) Corro e fico cansado.


**e) Não corro ou não fico cansado.**


**Comentários:**


Sejam as proposições simples:


**c: "Corro."**


**f: "Fico cansado."**


**A proposição original pode ser escrita pela conjunção c∧~f:**


**c∧~f: "[Corro] e [não fico cansado]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


40


216



<!-- Página 41 -->

**A questão pede pela negação da conjunção (e; ∧) considerada. Em regra, devemos utilizar De Morgan para**


**negar uma conjunção. Logo, vamos testar essa possibilidade primeiro.**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção (e; ∧); e**


**• Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(c∧~f) ≡ ~c∨~(~f)**


**A dupla negação da proposição simples f corresponde à proposição original. Ficamos com:**


**~(c∧~f) ≡ ~c∨f**


Logo, a negação requerida pode ser descrita por:


**~c∨f: “[Não corro] ou [fico cansado].”**


**Note que essa possível negação não está presente nas alternativas. Observe, porém, que as alternativas A**


e B apresentam condicionais como a negação da conjunção original. Logo, vamos utilizar as seguintes


negações da conjunção:


**~(p∧q) ≡ p→~q**


**ou**


**~(p∧q) ≡ q→~p**


Aplicando essas equivalências para o caso em questão, ficamos com:


**~(c∧~f) ≡ c→~(~f)**


**ou**


**~(c∧~f) ≡ ~f→~c**


**A dupla negação de f corresponde à proposição original. Ficamos com:**


**~(c∧~f) ≡ c→f**


**ou**


**~(c∧~f) ≡ ~f→~c**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


41


216



<!-- Página 42 -->

**Logo, podemos escrever a negação da conjunção c∧~f das seguintes formas:**


**~(c∧~f) ≡ c→f: "Se [corro], então [fico cansado]."**


**ou**


**~(c∧~f) ≡ ~f→~c: "Se [não fico cansado], então [não corro]."**


**Veja que a primeira possibilidade de se negar a conjunção está presente na alternativa A, que é o gabarito**


**da questão.**


**Gabarito: Letra A.**


### Conjunção de condicionais


**Existem duas equivalências envolvendo conjunção de condicionais que de vez em quando aparecem nas**


provas:


**(p→r)∧(q→r) ≡ (p∨q)→r**


**(p→q)∧(p→r) ≡ p→(q∧r)**


**Quando o termo comum é o consequente, a equivalência apresenta uma disjunção**


**inclusiva no antecedente.**


**(p→r)∧(q→r) ≡ (p∨q)→r**


**Quanto o termo comum é o antecedente, a equivalência apresenta uma conjunção no**


**consequente.**


**(p→q)∧(p→r) ≡ p→(q∧r)**


Podemos verificar as duas equivalências por tabela-verdade:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


42


216



<!-- Página 43 -->

**(SEFAZ-AL/2020) Considere as proposições:**


**• P1: “Se há carência de recursos tecnológicos no setor Alfa, então o trabalho dos servidores públicos que**


atuam nesse setor pode ficar prejudicado.”.


**• P2: “Se há carência de recursos tecnológicos no setor Alfa, então os beneficiários dos serviços prestados**


por esse setor podem ser mal atendidos.”.


**A proposição P1∧P2 é equivalente à proposição “Se há carência de recursos tecnológicos no setor Alfa, então**


o trabalho dos servidores públicos que atuam nesse setor pode ficar prejudicado e os beneficiários dos


serviços prestados por esse setor podem ser mal atendidos.”.


**Comentários:**


Considere as proposições simples:


**c: "Há carência de recursos tecnológicos no setor Alfa."**


**t: "O trabalho dos servidores públicos que atuam nesse setor pode ficar prejudicado."**


**b: "Os beneficiários dos serviços prestados por esse setor podem ser mal atendidos."**


**A proposição P1 pode ser descrita por c→t e a proposição P2 pode ser descrita por c→b. Logo, a proposição**


**P1∧P2 pode ser descrita por:**


**(c→t)∧(c→b)**


**Devemos, portanto, avaliar se (c→t)∧(c→b) é equivalente a:**


**“Se [há carência de recursos tecnológicos no setor Alfa], então [(o trabalho dos servidores públicos que**


**atuam nesse setor pode ficar prejudicado) e (os beneficiários dos serviços prestados por esse setor podem**


**ser mal atendidos)].”**


**Isto é, devemos avaliar se (c→t)∧(c→b) é equivalente a c→(t∧b).**


Sabemos que essas duas proposições compostas são equivalentes, pois correspondem à seguinte


equivalência estudada:


**(p→q)∧(p→r) ≡ p→(q∧r)**


**O gabarito, portanto, é CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


43


216



<!-- Página 44 -->

**Caso você não se lembre dessa equivalência na hora da prova, não se esqueça que SEMPRE podemos**


**recorrer à tabela-verdade para verificar se duas proposições são equivalentes. Isso porque, pela definição**


**de equivalências, temos que duas proposições A e B são equivalentes quando todos os valores lógicos (V ou**


**F) assumidos por elas são iguais para todas as combinações de valores lógicos atribuídos às proposições**


**simples que as compõem.**


Para o caso em questão, podemos montar a seguinte tabela-verdade:


Veja que ambas as proposições apresentam a mesma tabela-verdade e, portanto, são equivalentes.


**Gabarito: CERTO.**


**(PF/2004) As proposições (P∨Q)→S e (P→S)∨(Q→S) possuem tabelas de valorações iguais.**


**Comentários:**


**A assertiva está ERRADA. A equivalência correta seria (P→S)∧(Q→S) ≡ (P∨Q)→S.**


**Lembre-se que as equivalências mostradas nesse tópico são conjunções (e; ∧) de condicionais. Veja:**


**(p→r)∧(q→r) ≡ (p∨q)→r**


**(p→q)∧(p→r) ≡ p→(q∧r)**


**Para mostrar formalmente que (P∨Q)→S e (P→S)∨(Q→S) não possuem tabelas de valorações iguais, isto é,**


**para mostrar que essas proposições não são equivalentes, podemos montar a seguinte tabela-verdade:**


**Gabarito: ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


44


216



<!-- Página 45 -->

### Equivalências da disjunção exclusiva (ou...ou)


**Uma forma equivalente de se escrever a disjunção exclusiva (ou...ou; ∨) consiste em negar ambos os**


**termos:**


**p∨q ≡ (~p)∨(~q)**


Como exemplo, considere a disjunção exclusiva:


**p∨q: "Ou [jogo bola], ou [jogo sinuca]."**


Essa disjunção exclusiva é equivalente a:


**(~p)∨(~q): "Ou [não jogo bola], ou [não jogo sinuca]."**


**Uma possível equivalência da disjunção exclusiva p∨q consiste em negar tanto p quanto q:**


**p∨q ≡ (~p)∨(~q)**


Além disso, outras duas possibilidades de se obter equivalências da disjunção exclusiva consiste em


**transformá-la em uma bicondicional (se e somente se; ) negando-se apenas um dos termos:**


**p∨q ≡ (~p)q**


**p∨q ≡ p(~q)**


**Para fins de exemplo, considere novamente a seguinte disjunção exclusiva:**


**p∨q: "Ou [jogo bola], ou [jogo sinuca]."**


Essa disjunção exclusiva também é equivalente às seguintes proposições:


**(~p)q: "[Não jogo bola] se e somente se [jogo sinuca]."**


**p(~q): "[Jogo bola] se e somente se [não jogo sinuca]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


45


216



<!-- Página 46 -->

**p∨q ≡ (~p)∨(~q)**


**p∨q ≡ (~p)q**


**p∨q ≡ p(~q)**


**(TCE SP/2017) Se a afirmação “Ou Renato é o gerente da loja ou Rodrigo é o dono da loja” é verdadeira,**


então uma afirmação necessariamente verdadeira é:


a) Renato é o gerente da loja e Rodrigo é o dono da loja.


b) Renato é o gerente da loja se, e somente se, Rodrigo não é o dono da loja.


c) Se Renato não é o gerente da loja, então Rodrigo não é o dono da loja.


d) Se Renato é o gerente da loja, então Rodrigo é o dono da loja.


e) Renato é o gerente da loja.


**Comentários:**


Sejam as proposições simples:


**g: "Renato é o gerente da loja."**


**d: "Rodrigo é o dono da loja."**


**A proposição original pode ser descrita por g∨d:**


**g∨d: "Ou [Renato é o gerente da loja] ou [Rodrigo é o dono da loja]."**


**Temos que procurar nas alternativas uma resposta equivalente a uma disjunção exclusiva. Sabemos que**


existem as seguintes equivalências:


**p∨q ≡ (~p)∨(~q)**


**p∨q ≡ (~p)q**


**p∨q ≡ p(~q)**


Como não há uma disjunção exclusiva nas respostas, devemos testar as últimas duas equivalências. Para o


caso em questão, temos as seguintes equivalências:


**g∨d ≡ (~g)d**


**g∨d ≡ g(~d)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


46


216



<!-- Página 47 -->

Essas equivalências podem ser descritas por:


**(~g)d: "[Renato não é o gerente da loja] se, e somente se, [Rodrigo é o dono da loja]."**


**g(~d): "[Renato é o gerente da loja] se, e somente se, [Rodrigo não é o dono da loja]."**


**Veja que g(~d) corresponde à proposição composta que está na letra B, que é o gabarito da questão.**


**Gabarito: Letra B.**


### Negação da disjunção exclusiva (ou...ou)


**A principal negação da disjunção exclusiva é a bicondicional:**


**~(p∨q) ≡ pq**


Como exemplo, considere a seguinte disjunção exclusiva:


**p∨q: "Ou [jogo bola], ou [jogo sinuca]."**


A negação dessa disjunção exclusiva pode ser escrita da seguinte forma:


**~(p∨q) ≡ pq: "[Jogo bola] se e somente se [jogo sinuca]."**


**Mostre que são equivalentes ~(p∨q) e pq.**


**Vamos colocar lado a lado as tabelas-verdade de pq e p∨q.**


**Quando as proposições simples p e q têm o mesmo valor lógico, a disjunção exclusiva p∨q é falsa. Nos demais**


casos, é verdadeira.


**Para a bicondicional pq ocorre exatamente o oposto: os casos em que ela é verdadeira são somente**


**aqueles em que p e q são iguais.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


47


216



<!-- Página 48 -->

Isso significa que, ao negarmos a disjunção exclusiva, chegaremos à bicondicional. Veja:


Assim, temos:


**~(p∨q) ≡ pq**


**Uma possível negação para a disjunção exclusiva é a bicondicional:**


**~(p∨q) ≡ pq**


**Podemos ainda negar a disjunção exclusiva negando apenas uma das suas parcelas. Veja:**


**~(p∨q) ≡ (~p)∨q**


**~(p∨q) ≡ p∨(~q)**


Como exemplo, considere novamente a seguinte disjunção exclusiva:


**p∨q: "Ou [jogo bola], ou [jogo sinuca]."**


A negação dessa disjunção exclusiva também pode ser escrita das seguintes formas:


**~(p∨q) ≡ (~p)∨q: "Ou [não jogo bola], ou [jogo sinuca]."**


**~(p∨q) ≡ p∨(~q): "Ou [jogo bola], ou [não jogo sinuca]."**


**~(p∨q) ≡ pq**


**~(p∨q) ≡ (~p)∨q**


**~(p∨q) ≡ p∨(~q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


48


216



<!-- Página 49 -->

Vamos resolver alguns exercícios relativos à negação da disjunção exclusiva.


**(DPE SP/2023) Considere a seguinte afirmação:**


Ou Flávio é funcionário público ou Flávio é funcionário de empresa privada.


Assinale a alternativa que contém uma negação lógica para a afirmação apresentada.


a) Ou Flávio não é funcionário público ou Flávio não é funcionário de empresa privada.


b) Flávio é funcionário de empresa privada se, e somente se, ele é funcionário público.


c) Se Flávio é funcionário público, então ele é funcionário de empresa privada.


d) Flávio é funcionário de empresa privada e é funcionário público.


e) Flávio é funcionário público ou é funcionário de empresa privada.


**Comentários:**


Sejam as proposições simples:


**p: "Flávio é funcionário público."**


**e: "Flávio é funcionário de empresa privada."**


**A afirmação original é uma disjunção exclusiva (ou...ou) representada por p∨e:**


**p∨e: " Ou [Flávio é funcionário público] ou [Flávio é funcionário de empresa privada]."**


Conhecemos as seguintes negações da disjunção exclusiva:


**~(p∨q) ≡ pq**


**~(p∨q) ≡ (~p)∨q**


**~(p∨q) ≡ p∨(~q)**


**Veja que as alternativas C, D e E podem ser eliminadas, pois a negação da disjunção exclusiva não pode ser**


**uma condicional, uma conjunção ou uma disjunção inclusiva. Restam apenas as alternativas A e B.**


Aplicando negações aprendidas para o caso em questão, temos:


**~(p∨e) ≡ pe**


**~(p∨e) ≡ (~p)∨e**


**~(p∨e) ≡ p∨(~e)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


49


216



<!-- Página 50 -->

**Veja que a alternativa A está errada, pois ela nega ambas as parcelas da disjunção exclusiva, apresentando**


**a proposição (~p)∨(~e). Essa proposição é uma equivalência de p∨e, não uma negação de p∨e.**


**Logo, a alternativa correta é a letra B, que apresenta uma possibilidade para a negação ~(p∨e), dada por**


**pe:**


**~(p∨e) ≡ pe: "[Flávio é funcionário de empresa privada] se, e somente se, [ele é funcionário público]."**


**Gabarito: Letra B.**


**(CMSJC/2022) Considere a afirmação: "Ou arranjo emprego ou não me caso". A negação dessa afirmação é:**


a) Se eu arranjo emprego, então eu me caso.


b) Se eu não arranjo emprego, então eu me caso.


c) Ou não arranjo emprego ou me caso.


d) Ou não arranjo emprego ou não me caso.


e) Arranjo emprego e não me caso.


**Comentários:**


Considere as proposições simples:


**a: "Arranjo emprego."**


**c: "Me caso."**


**A afirmação original é uma disjunção exclusiva (ou...ou) representada por a∨~c:**


**a∨~c: " Ou [arranjo emprego] ou [não me caso]."**


Conhecemos as seguintes negações da disjunção exclusiva:


**~(p∨q) ≡ pq**


**~(p∨q) ≡ (~p)∨q**


**~(p∨q) ≡ p∨(~q)**


**Note que nas alternativas não temos nenhuma bicondicional. Portanto, não devemos utilizar essa forma**


**de se negar a disjunção exclusiva.**


**Utilizando a negação ~(p∨q) ≡ (~p)∨q para o caso em questão, ficamos com:**


**~(a∨~c) ≡ ~a∨~c: "Ou [não arranjo emprego] ou [não me caso]."**


**Veja que a primeira negação está presente na alternativa D, que é o gabarito da questão.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


50


216



<!-- Página 51 -->

**Note que o uso da equivalência ~(p∨q) ≡ p∨(~q) também seria possível. Ocorre que, nesse caso, não**


encontramos resposta. Vejamos:


**~(a∨~c) ≡ a∨~(~c)**


**A dupla negação de c corresponde à proposição original. Ficamos com:**


**~(a∨~c) ≡ a∨c**


Logo, a negação poderia ser descrita por:


**~(a∨~c) ≡ a∨c: "Ou [arranjo emprego] ou [me caso]."**


Note que essa possibilidade não aparece nas possíveis alternativas.


**Gabarito: Letra D.**


### Equivalências da bicondicional (se e somente se)


Inicialmente, é importante que você saiba que a bicondicional apresenta a seguinte equivalência:


**pq ≡ (p→q)∧(q→p)**


**Considere, por exemplo, a seguinte bicondicional pq:**


**pq: "[Durmo] se e somente se [estou cansado]"**


**Essa bicondicional é equivalente a (p→q)∧(q→p):**


**(p→q)∧(q→p): "[Se (estou cansado), então (durmo)] e [se (durmo), então (estou cansado)]".**


Os alunos costumam decorar essa equivalência do seguinte modo: uma forma equivalente à bicondicional é


**ir (p→q) e (∧) voltar (q→p) com a condicional.**


**pq ≡ (p→q)∧(q→p)**


**Mnemônico: uma forma equivalente à bicondicional é ir e voltar com a condicional**


**Outra forma equivalente de se escrever a bicondicional consiste em negar ambos os termos:**


**pq ≡ (~p)(~q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


51


216



<!-- Página 52 -->

**Considere novamente a seguinte bicondicional pq:**


**pq: "[Durmo] se e somente se [estou cansado]"**


**Essa bicondicional é equivalente a (~p)(~q):**


**(~p)(~q): "[Não durmo] se e somente se [não estou cansado]."**


**Uma possível equivalência da bicondicional pq consiste em negar tanto p quanto q:**


**pq ≡ (~p)(~q)**


Além disso, outras duas possibilidades de se obter uma equivalência da bicondicional consiste em


**transformá-la em uma disjunção exclusiva (ou...ou; ∨) negando-se apenas um dos termos:**


**pq ≡ (~p)∨q**


**pq ≡ p∨(~q)**


**Para fins de exemplo, considere novamente a seguinte bicondicional:**


**pq: "[Durmo] se e somente se [estou cansado]"**


Essa bicondicional também é equivalente às seguintes proposições:


**(~p)∨q: "Ou [não durmo], ou [estou cansado]."**


**p∨(~q): " Ou [durmo], ou [não estou cansado]."**


**pq ≡ (p→q)∧(q→p)**


**pq ≡ (~p)(~q)**


**pq ≡ (~p)∨q**


**pq ≡ p∨(~q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


52


216



<!-- Página 53 -->

Vejamos algumas questões sobre equivalências da bicondicional.


**(APPGG Pref. SP/2023) Uma proposição lógica equivalente à proposição “Adriano é pai se, e somente se,**


**Giuliano é filho” está contida na alternativa:**


a) Se Giuliano não é filho, então Adriano não é pai.


b) Adriano é pai, e Giuliano não é filho.


c) Ou Adriano é pai, ou Giuliano é filho.


d) Se Adriano é pai, então Giuliano é filho.


e) Ou Giuliano é filho, ou Adriano não é pai.


**Comentários:**


Sejam as seguintes proposições simples:


**a: "Adriano é pai."**


**g: "Giuliano é filho."**


**A proposição original pode ser escrita pela bicondicional ag:**


**“[Adriano é pai] se, e somente se, [Giuliano é filho].”**


Conhecemos as seguintes equivalências para a bicondicional:


**pq ≡ (p→q)∧(q→p)**


**pq ≡ (~p)(~q)**


**pq ≡ (~p)∨q**


**pq ≡ p∨(~q)**


**Note que as alternativas A e D podem ser eliminadas, pois são condicionais em que há apenas duas**


proposições simples sem uma conjunção.


**A alternativa B também pode ser eliminada, pois a bicondicional não pode ser equivalente a uma conjunção.**


**Logo, restam as alternativas C e E, que são disjunções exclusivas (ou...ou; ∨). Devemos, portanto, aplicar as**


duas últimas equivalências:


**ag ≡ (~a)∨g: "Ou [Adriano não é pai], ou [Giuliano é filho]."**


**ag ≡ a∨(~g): " Ou [Adriano é pai], ou [Giuliano não é filho]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


53


216


==3d76e4==



<!-- Página 54 -->

**Note que a alternativa C deve ser eliminada, pois ela não negou nenhuma parcela. Essa alternativa**


**corresponde a a∨g:**


**a∨g: "Ou [Adriano é pai], ou [Giuliano é filho]."**


**A alternativa correta é a letra E, que apresenta a proposição g∨(~a).**


**Ainda nessa aula, em álgebra de proposições, veremos que na disjunção exclusiva podemos trocar**


**livremente de posição ambas as parcelas, de modo que a equivalência dada por (~a)∨g corresponde a**


**g∨(~a):**


**g∨(~a): Ou [Giuliano é filho], ou [Adriano não é pai].**


**Gabarito: Letra E.**


**(ISS RJ/2010) A proposição "um número inteiro é par se e somente se o seu quadrado for par" equivale**


**logicamente à proposição:**


a) se um número inteiro for par, então o seu quadrado é par, e se um número inteiro não for par, então o


seu quadrado não é par.


b) se um número inteiro for ímpar, então o seu quadrado é ímpar.


c) se o quadrado de um número inteiro for ímpar, então o número é ímpar.


d) se um número inteiro for par, então o seu quadrado é par, e se o quadrado de um número inteiro não for


par, então o número não é par.


e) se um número inteiro for par, então o seu quadrado é par.


**Comentários:**


Sejam as proposições:


**p: "Um número inteiro é par."**


**q: "O quadrado de um número inteiro é par."**


A proposição composta pode ser assim representada:


**pq: "[Um número inteiro é par] se e somente se [o seu quadrado for par]."**


Sabemos que uma possível equivalência para a bicondicional é:


**pq ≡ (p→q)∧(q→p)**


Não temos alternativa que corresponda a essa última equivalência. Note, porém, que se realizarmos a


**contrapositiva de (q→p), encontramos:**


**pq ≡ (p→q)∧(~p→~q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


54


216



<!-- Página 55 -->

Esse resultado pode ser lido como:


**(p→q)∧(~p→~q): "[Se (um número inteiro for par), então (o seu quadrado é par)], e [se (um número**


**inteiro não for par), então (o seu quadrado não é par)]."**


**Gabarito: Letra A.**


### Negações da bicondicional (se e somente se)


**São quatro as maneiras mais comuns de se negar a bicondicional. A primeira que vamos apresentar é que a**


**negação da bicondicional é equivalente à disjunção exclusiva.**


**~(pq) ≡ p∨q**


**Considere novamente a seguinte bicondicional pq:**


**pq: "[Durmo] se e somente se [estou cansado]"**


A negação dessa bicondicional pode ser escrita da seguinte forma:


**~(pq) ≡ p∨q: "Ou [Durmo], ou [estou cansado]"**


**Mostre que ~ (pq) e p∨q são equivalentes.**


**Podemos demonstrar a equivalência ~(pq) ≡ (p∨q) utilizando outra equivalência já conhecida, a negação**


da disjunção exclusiva:


**~(p∨q) ≡ pq**


Podemos negar os dois lados desse resultado da seguinte forma:


**~(~(p∨q)) ≡ ~(pq)**


**A proposição composta p∨q é uma proposição assim como qualquer proposição simples, com a diferença**


que ela é resultado de uma composição de proposições simples por meio de um conectivo. Assim, continua


válido o entendimento de que ao negar duas vezes uma proposição retornamos à proposição original. Logo:


**p∨q ≡ ~(pq)**


Esse resultado pode ser escrito da seguinte forma, trocando os lados direito e esquerdo da equivalência


anterior:


**~(pq) ≡ (p∨q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


55


216



<!-- Página 56 -->

**Uma possível negação para a bicondicional é a disjunção exclusiva:**


**~(pq) ≡ p∨q**


**Podemos ainda negar a proposição bicondicional negando apenas uma das suas parcelas. Veja:**


**~(pq) ≡ (~p)q**


**~(pq) ≡ p(~q)**


Como exemplo, considere novamente a seguinte bicondicional:


**pq: "[Durmo] se e somente se [estou cansado]"**


A negação dessa bicondicional também pode ser escrita das seguintes formas:


**~(pq) ≡ (~p)q: "[Não durmo] se e somente se [estou cansado]"**


**~(pq) ≡ p(~q): "[Durmo] se e somente se [não estou cansado]"**


**Cabe salientar que existe uma outra forma de negação da bicondicional utilizando apenas operadores de**


**conjunção e de disjunção inclusiva:**


**~ (pq) ≡ (p∧~q)∨(q∧~p)**


**Mostre que ~(pq) e (p∧~q)∨(q∧~p) são equivalentes.**


A utilização da tabela-verdade é a forma tradicional de se provar a equivalência. Vejamos, porém, uma forma


mais interessante de provar esta equivalência por meio de outras equivalências que já aprendemos.


Vamos utilizar a seguinte equivalência para a bicondicional já conhecida:


**pq ≡(p→q)∧(q→p)**


Se negarmos ambos os lados da equivalência teremos o seguinte:


**~(pq) ≡ ~((p→q)∧(q→p))**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


56


216



<!-- Página 57 -->

Veja-se que o lado direito da equivalência é a negação de uma conjunção, que pode ser reescrita utilizando


De Morgan:


**~ (pq) ≡ ~(p→q)∨~(q→p)**


**Agora devemos negar os dois condicionais, (p→q) e (q→p).**


**~ (pq) ≡ (p∧~q)∨(q∧~p)**


**~ (pq) ≡ p∨q**


**~ (pq) ≡ (~p)q**


**~ (pq) ≡ p(~q)**


**~ (pq) ≡ (p∧~q)∨(q∧~p)**


Vamos resolver alguns exercícios relativos à negação da bicondicional.


**(CAU TO/2023) Com relação a estruturas lógicas, julgue o item.**


A negação de “A Fênix é imortal se, e somente se, renasce das cinzas” é “Ou a Fênix é imortal ou renasce das


cinzas”.


**Comentários:**


Sejam as proposições simples:


**i: "A Fênix é imortal."**


**r: "A Fênix renasce das cinzas."**


**A afirmação original é a bicondicional ir:**


**ir: "[A Fênix é imortal] se, e somente se, [renasce das cinzas]."**


A questão sugere que a negação da bicondicional é uma disjunção exclusiva. Devemos, portanto, utilizar a


**negação ~(pq) ≡ p∨q. Para o caso em questão, temos:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


57


216



<!-- Página 58 -->

**~(ir) ≡ i∨r**


Ficamos com a seguinte negação:


**~(ir) ≡ i∨r: “Ou [a Fênix é imortal] ou [renasce das cinzas].”**


**Gabarito: CERTO.**


**(Pref. Vila Lângaro/2019) A negação da proposição “João passa no concurso público se e somente se João**


**estuda” é:**


a) João não passa no concurso público se e somente se João não estudou.


b) João não passa no concurso público e João não estudou.


c) João passa no concurso público e João estuda.


d) Ou João passa no concurso público ou João estuda.


e) Se João passa no concurso público, então João estuda.


**Comentários:**


Sejam as proposições simples:


**p: " João passa no concurso público."**


**e: " João estuda."**


**A afirmação original é a bicondicional pe:**


**pe: "[João passa no concurso público] se, e somente se, [João estuda]."**


As principais formas de se negar a bicondicional são:


**~ (pq) ≡ p∨q**


**~ (pq) ≡ (~p)q**


**~ (pq) ≡ p(~q)**


**~ (pq) ≡ (p∧~q)∨(q∧~p)**


Note que a primeira forma de se negar a bicondicional apresentada, quando aplicada para a bicondicional


**pe, corresponde à alternativa D, que é o gabarito da questão:**


**~(pe) ≡ p∨e: " Ou [João passa no concurso público] ou [João estuda]."**


As demais formas apresentadas nas alternativas não correspondem à negação da bicondicional. Especial


**atenção deve ser dada à alternativa A, que apresenta uma equivalência da bicondicional, não uma negação:**


**pe ≡ (~p)(~e)**


**Gabarito: Letra D.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


58


216



<!-- Página 59 -->

# ÁLGEBRA DE PROPOSIÇÕES


**Todos os conectivos, exceto o condicional (se...então; →), gozam da propriedade comutativa.**


**p∧q ≡ q∧p**


**p∨q ≡ q∨p**


**p∨q ≡ q∨p**


**pq ≡ qp**


**(p∧q)∧r ≡ p∧(q∧r)**


**(p∨q)∨r ≡ p∨(q∨r)**


**p∧(q∨r) ≡ (p∧q) ∨ (p∧r)**


**p∨(q∧r) ≡ (p∨q) ∧ (p∨r)**


**p∧t ≡ p**


**p∧c ≡ c**


**p∨t ≡ t**


**p∨c ≡ p**


**p∨(p∧q) ≡ p**


**p∧(p∨q) ≡ p**


**p∧p ≡ p**


**p∨p ≡ p**


**Desenvolver a proposição composta original até se chegar:**


**• Em uma tautologia t; ou**


**• Em uma contradição c; ou**


**• Em uma contingência, que pode ser uma proposição simples p, uma conjunção p∧q, etc.**


Bicondicional em problemas de tautologia, contradição e contingência


**XY**


**• Se X e Y forem proposições equivalentes, a bicondicional será uma tautologia.**


**• Se X e Y forem proposições em que uma é a negação da outra, a bicondicional será uma contradição.**


**Álgebra de proposições**


**Propriedade associativa**


**Propriedade distributiva**


**Propriedade da identidade**


**Propriedade da absorção**


**Propriedade da idempotência**


**Propriedade comutativa**


**Álgebra de proposições × tautologia, contradição e contingência**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


59


216



<!-- Página 60 -->

### Introdução


**A álgebra de proposições trata do uso sequencial de equivalências lógicas e de outras propriedades para**


simplificar expressões.


O uso dessa ferramenta é interessante para resolver questões de um modo mais rápido. Além disso, pode


**ser muito útil em questões mais diretas de equivalências lógicas, quando a banca tenta "esconder" a**


**equivalência nas alternativas.**


**O mais importante é você conhecer as propriedades comutativa, associativa e distributiva e suas aplicações**


mais imediatas nas questões. Isso porque, via de regra, o conhecimento das demais propriedades não


**costuma ser cobrado e, além disso, é comum que as questões mais complexas de álgebra de proposições**


**possam ser resolvidas por tabela-verdade.**


**As três primeiras propriedades que serão apresentadas são as mais importantes para sua**


**prova: comutativa, associativa e distributiva.**


**Questões mais complexas via de regra podem ser resolvidas por tabela-verdade. Nesses**


**casos, a desenvoltura com álgebra de proposições seria apenas um "bônus" para que você**


resolva alguns problemas mais rapidamente.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


60


216



<!-- Página 61 -->

### Propriedade comutativa


**Todos os conectivos, exceto o condicional (se...então; →), gozam da propriedade comutativa. Isso quer dizer**


que é possível trocar a ordem dos componentes em uma proposição composta sem afetar o resultado da


tabela-verdade:


**p∧q ≡ q∧p**


**p∨q ≡ q∨p**


**p∨q ≡ q∨p**


**pq ≡ qp**


A seguir temos um exemplo da utilidade da propriedade comutativa em questões de concursos públicos.


Suponha que uma questão peça para você a negação da seguinte condicional:


**p→q: "Se [eu correr], então [chego a tempo]."**


**Sabemos que essa condicional não goza da propriedade comutativa. A negação dessa condicional, pedida**


pela questão, pode ser encontrada pela seguinte equivalência:


**~ (p→q) ≡ p∧~q: "Corro e não chego a tempo."**


Suponha agora que, dentre as alternativas da questão, você não encontre a proposição composta "Corro e


não chego a tempo", porém encontre "Não chego a tempo e corro". Pode marcar essa alternativa sem medo!


**Isso porque, usando a propriedade comutativa, a conjunção obtida p∧~q pode ser escrita como ~q∧p:**


**~ (p→q) ≡ p∧~q ≡ ~q∧p: "Não chego a tempo e corro."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


61


216



<!-- Página 62 -->

**Todos os conectivos, exceto o condicional, comutam:**


**p∧q ≡ q∧p**


**p∨q ≡ q∨p**


**p∨q ≡ q∨p**


**pq ≡ qp**


**A condicional p→q não goza da propriedade comutativa.**


**p→q e q→p não são equivalentes.**


**A equivalência correta para a condicional é a contrapositiva:**


**p→q ≡ ~q→~p**


Vejamos uma questão de negações lógicas em que é necessário utilizar a propriedade comutativa:


**(EPC/2023) Considere a afirmação:**


Animais são bípedes ou são quadrúpedes e árvores tem folhas verdes.


Uma afirmação que corresponda à negação lógica dessa afirmação é:


a) Árvores não tem folhas verdes e animais são bípedes e são quadrúpedes.


b) Animais não são bípedes ou não são quadrúpedes e árvores não têm folhas verdes.


c) Animais não são bípedes ou não são quadrúpedes, ou árvores não têm folhas verdes.


d) Árvores têm folhas verdes e animais não são bípedes ou são quadrúpedes.


e) Árvores não têm folhas verdes ou animais não são bípedes e não são quadrúpedes.


**Comentários:**


Sejam as proposições simples:


**b: "Animais são bípedes."**


**q: "Animais são quadrúpedes."**


**a: "Árvores tem folhas verdes."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


62


216



<!-- Página 63 -->

A afirmação do enunciado corresponde a:


**(b∨q)∧a: "[(Animais são bípedes) ou ((animais) são quadrúpedes)] e [árvores tem folhas verdes]."**


**A negação dessa frase é a negação de uma conjunção (e; ∧) formada dois termos: o termo (b∨q) e o termo**


**a. Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção (e; ∧);**


**• Troca-se a conjunção (e; ∧) pela disjunção inclusiva (ou; ∨).**


**Aplicando a equivalência em questão para negar (b∨q)∧a, ficamos com:**


**~[(b∨q)∧a] ≡ ~(b∨q)∨~a**


**Note que ficamos com uma disjunção inclusiva entre ~(b∨q) e ~a. Veja que a parcela ~(b∨q) é a negação**


**da disjunção inclusiva (b∨q), que também pode ser desenvolvida por De Morgan. Como ~(b∨q) corresponde**


**a ~b∧~q, ficamos com:**


**~[(b∨q)∧a] ≡ (~b∧~q)∨~a**


**Logo, (~b∧~q)∨~a é uma forma de se representar a negação que estamos procurando:**


**(~b∧~q)∨~a: "[(Animais não são bípedes) e ((animais) não são quadrúpedes)] ou [árvores não tem folhas**


**verdes]."**


**Veja que não encontramos exatamente uma resposta. Observe, porém, que fazendo uso da propriedade**


**comutativa podemos trocar de posição as parcelas (~b∧~q) e ~a que compõem a disjunção inclusiva:**


**(~b∧~q)∨~a ≡ ~a∨(~b∧~q)**


Logo, a negação procurada pode ser descrita por:


**~a∨(~b∧~q): "[Árvores não tem folhas verdes] ou [(Animais não são bípedes) e ((animais) não são**


**quadrúpedes)]."**


**Veja que, com o uso da propriedade comutativa, chegamos na alternativa E, que é o gabarito da questão.**


**Gabarito: Letra E.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


63


216



<!-- Página 64 -->

### Propriedade associativa


**Na álgebra elementar, quando realizamos uma multiplicação, é comum ouvirmos a frase "a ordem dos**


fatores não altera o produto". Essa frase resume a propriedade associativa para a multiplicação.


**Vamos supor que queremos realizar a multiplicação 3×5×7. Ela pode ser feita de duas formas:**


**• Multiplicamos 3×5 e depois multiplicamos esse resultado por 7, obtendo (3×5)×7; ou**


**• Multiplicamos 3 pelo resultado da multiplicação de 5×7, obtendo 3×(5×7).**


Ou seja, na álgebra elementar, a propriedade associativa nos diz que em uma multiplicação de diversos


termos, podemos realizar as operações de multiplicação na ordem que bem entendermos que o resultado


será o mesmo:


**(𝟑× 𝟓) × 𝟕= 𝟑× (𝟓× 𝟕)**


O mesmo vale para a adição de termos:


**(𝟑+ 𝟓) + 𝟕= 𝟑+ (𝟓+ 𝟕)**


**Na álgebra de proposições temos algo muito semelhante. Dizemos que a conjunção (e; ∧) e a disjunção**


**inclusiva (ou; ∨) gozam da propriedade associativa, sendo válidas as equivalências:**


**(p∧q)∧r ≡ p∧(q∧r)**


**(p∨q)∨r ≡ p∨(q∨r)**


**Observe que a propriedade associativa não mistura em uma mesma expressão o conectivo**


**"e" e o conectivo "ou"**


Vamos a um exemplo que mostra uma utilidade para a propriedade associativa.


**(Inédita) Julgue o item a seguir.**


**A proposição p∨(q∨~p) é uma tautologia.**


**Comentários:**


**Nesse tipo de problema, é interessante tentarmos chegar em uma proposição do tipo (p∨~p). Isso porque,**


**de acordo com a aula anterior, sabemos que essa proposição é uma tautologia. Originalmente, temos:**


**p∨(q∨~p)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


64


216



<!-- Página 65 -->

**Utilizando a propriedade comutativa em (q∨~p), temos:**


**p∨(~p∨q)**


**Utilizando a propriedade associativa na expressão anterior, temos:**


**(p∨~p)∨q**


**De acordo com a aula anterior, sabemos que (p∨~p) é uma tautologia clássica. Representando a tautologia**


**pela letra t, ficamos com:**


**t∨q**


**Observe que a t∨q é a disjunção inclusiva entre um termo que é sempre verdade com a proposição q.**


**Sabemos que, para a disjunção inclusiva ser falsa, ambos os termos precisam ser falsos. Logo, como um dos**


**termos é sempre verdadeiro, essa disjunção inclusiva é sempre verdadeira. Consequentemente, a**


**expressão original é uma tautologia. Podemos escrever:**


**p∨(q∨~p) ≡ t**


**Gabarito: CERTO.**


**Outra forma de se entender a propriedade associativa é perceber que, quando temos uma sequência só de**


**conjunções (e; ∧) ou só de disjunções inclusivas (ou; ∨), podemos remover os parênteses/colchetes.**


**(TRT 1/2008) Proposições compostas são denominadas equivalentes quando possuem os mesmos valores**


lógicos V ou F, para todas as possíveis valorações V ou F atribuídas às proposições simples que as compõem.


**Assinale a opção correspondente à proposição equivalente a “~[[A∧(¬B)]→C]”.**


**a) A∧(~B)∧(~C)**


**b) (~A)∨(~B)∨C**


**c) C→[A∧(~B)]**


**d) (~A)∨B∨C**


**e) [(~A)∧B]→(~C)**


**Comentários:**


**A proposição original, dada por ~[[A∧(~B)]→C], corresponde à negação de um condicional cujo o**


**antecedente é [A∧(~B)] e cujo o consequente é C.**


**Para negar uma condicional, utilizamos a equivalência ~(p→q) ≡ p∧~q. Aplicando ao caso em questão,**


**devemos manter [A∧(~B)], trocar a condicional pela conjunção e negar C:**


**~[[A∧(~B)]→C] ≡ [A∧(~B)]∧(~C)**


**Observe que, pela propriedade associativa, a ordem em que é executada a conjunção não importa. Nesse**


**caso, podemos remover os colchetes da proposição obtida. Consequentemente, podemos escrever:**


**~[[A∧(~B)]→C] ≡ A∧(~B)∧(~C)**


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


65


216



<!-- Página 66 -->

### Propriedade distributiva


**Na álgebra elementar, a propriedade distributiva da multiplicação com relação à adição consiste em realizar**


a seguinte operação:


3×(5 + 7) = 3 × 5 + 3 × 7


Da mesma forma, podemos partir do lado direito da equação acima chegar ao lado esquerdo "colocando o


número 3 em evidência":


3 × 5 + 3 × 7 = 3 × (5 + 7)


**Na álgebra de proposições temos as seguintes propriedades distributivas:**


**• Da conjunção (e; ∧) com relação à disjunção inclusiva (ou; ∨); e**


**• Da disjunção inclusiva (ou; ∨) com relação à conjunção (e; ∧);**


### Propriedade distributiva da conjunção com relação à disjunção inclusiva


A propriedade distributiva do conectivo "e" em relação ao "ou" é dada pela equivalência abaixo. Perceba


**que nela "p∧" é distribuído.**


**p∧(q∨r) ≡ (p∧q) ∨ (p∧r)**


É importante também reconhecer a propriedade "de trás para frente". Isso significa que podemos colocar o


**termo "p∧" em evidência.**


**(p∧q)∨(p∧r) ≡ p∧(q∨r)**


### Propriedade distributiva da disjunção inclusiva com relação à conjunção


A propriedade distributiva do conectivo "ou" em relação ao "e" é dada pela equivalência abaixo. Perceba


**que nela "p∨" é distribuído.**


**p∨(q∧r) ≡ (p∨q)∧(p∨r)**


É importante também reconhecer a propriedade "de trás para frente". Isso significa que podemos colocar o


**termo " p∨" em evidência.**


**(p∨q)∧(p∨r) ≡ p∨(q∧r)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


66


216



<!-- Página 67 -->

**(ISS Fortaleza/2023) P: "Se a pessoa trabalha com o que gosta e está de férias, então é feliz ou está de férias."**


**Considerando a proposição P precedente, julgue o item seguinte.**


**A proposição P pode ser obtida pela aplicação da propriedade distributiva da conjunção sobre a condicional,**


utilizando-se as proposições "A pessoa está de férias." e "Se a pessoa trabalha com o que gosta, é feliz.".


**Comentários:**


Em lógica de proposições, temos as seguintes propriedades distributivas:


**Propriedade distributiva da conjunção com relação à disjunção inclusiva**


**p∧(q∨r) ≡ (p∧q) ∨ (p∧r)**


**Propriedade distributiva da disjunção inclusiva com relação à conjunção**


**p∨(q∧r) ≡ (p∨q)∧(p∨r)**


**Não há que se falar em "propriedade distributiva da conjunção sobre a condicional".**


**Gabarito: ERRADO.**


**(SEFAZ SC/2010) Na questão, considere a notação ¬X para a negação da proposição X.**


**Considere as proposições a e b e assinale a expressão que é logicamente equivalente a (a∧b)∨(a∧¬b)**


**a) ¬a∧¬b**


**b) ¬a∨¬b**


**c) ¬a∨b**


**d) a∨¬b**


**e) a**


**Comentários:**


**Por meio da propriedade distributiva, podemos colocar "a∧" em evidência:**


**(a∧b)∨(a∧~b) ≡ a∧(b∨~b)**


**A expressão (b∨~b) é uma tautologia. Logo, a∧(b∨~b) corresponde a:**


**a∧t**


**Temos uma conjunção formada pelo termo a e um termo que é sempre verdadeiro. Perceba que o valor da**


**conjunção é determinado exclusivamente pela proposição a: se a for verdadeiro, a∧t será verdadeiro. Por**


**outro lado, se a for falso, a∧t será falso.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


67


216



<!-- Página 68 -->

**Logo, a expressão em questão corresponde à proposição simples a. Podemos escrever:**


**(a∧b)∨(a∧~b) ≡ a**


**Gabarito: Letra E.**


**(Pref. Alumínio/2016) Considere a afirmação: Sueli é professora e, pratica ginástica ou pratica corrida. Uma**


afirmação equivalente é


A) Sueli é professora e pratica ginástica e pratica corrida.


B) Se Sueli é professora, então ela não pratica ginástica e não pratica corrida.


C) Sueli é professora e pratica ginástica, ou é professora e pratica corrida.


D) Se Sueli não pratica ginástica ou não pratica corrida, então ela é professora.


E) Sueli pratica ginástica e pratica corrida, ou é professora.


**Comentários:**


Sejam as proposições simples:


**s: "Sueli é professora."**


**g: "Sueli pratica ginástica."**


**k: "Sueli pratica corrida."**


**Na afirmação do enunciado, a vírgula após o "e" indica parênteses na proposição composta:**


# "[Sueli é professora] e, [(pratica ginástica) ou (pratica corrida)]."


Logo, temos a seguinte representação:


**s∧(g∨k)**


**Por meio da propriedade distributiva, podemos distribuir "s∧”:**


**s∧(g∨k) ≡ (s∧g)∨(s∧k)**


Temos, portanto, a seguinte equivalência:


**(s∧g)∨(s∧k): "([Sueli é professora] e [pratica ginástica]), ou ([Sueli é professora] e [pratica corrida])"**


**Essa equivalência corresponde à alternativa C.**


**Gabarito: Letra C.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


68


216



<!-- Página 69 -->

**Cumpre destacar que quando temos um condicional e queremos utilizar a álgebra de proposições para**


**resolver alguma questão, é necessário transformar a condicional em disjunção inclusiva por meio da**


seguinte equivalência já conhecida:


**p→q ≡ ~p∨q**


**Lembre-se, também, que temos como transformar a negação da condicional em uma conjunção:**


**~(p→q) ≡ p∧~q**


A seguir, apresentaremos duas questões que podem ser resolvidas mais rapidamente utilizando as


propriedades que vimos até agora.


**(MPE RO/2023) Assinale a opção em que é apresentada a proposição lógica equivalente à proposição lógica**


**(P→Q)∧(R∨Q).**


**a) Q∨(~P∧R)**


**b) (P∧R)∨(~Q∨~P)**


**c) P→(R∧Q)**


**d) ~P→(~Q∧R)**


**e) (P→R)∨(~Q→~P)**


**Comentários:**


Para resolver essa questão, faz-se necessário utilizar as propriedades que aprendemos até agora de modo a


**desenvolver a proposição composta (P→Q)∧(R∨Q) até se chegar em outra mais simples.**


**Veja que, caso não resolvêssemos essa questão por álgebra de proposições, seria necessário construir a**


**tabela-verdade de (P→Q)∧(R∨Q) e comparar essa tabela-verdade com as tabelas das outras cinco**


alternativas.


Feitas essas observações, vamos ao problema.


**Note que temos uma condicional na proposição composta original: (P→Q). Para desenvolver a expressão**


**por álgebra de proposições, devemos transformá-la em disjunção inclusiva: ~P∨Q. Logo, a proposição**


original pode ser descrita por:


**(~P∨Q)∧(R∨Q)**


**Observando o que acabamos de obter, note que, após algumas operações, poderemos colocar "Q∨" em**


**evidência, por meio da propriedade distributiva. Antes disso, note que:**


**• Aplicando a propriedade comutativa em (~P∨Q), ficamos com (Q∨~P); e**


**• Aplicando a propriedade comutativa em (R∨Q), ficamos com (Q∨R).**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


69


216



<!-- Página 70 -->

**Logo, a proposição (~P∨Q)∧(R∨Q) pode ser descrita por:**


**(Q∨~P)∧(Q∨R)**


**Por meio da propriedade distributiva, podemos colocar "Q∨" em evidência:**


**Q∨(~P∧R)**


**Note, portanto, que a proposição original corresponde à proposição apresentada na alternativa A.**


**Gabarito: Letra A.**


**(TCE-RO/2013) Com referência às proposições lógicas simples P, Q e R, julgue o próximo item.**


**Se ¬R representa a negação de R, então as proposições P∨[¬(Q→R)] e (P∨Q)∧[P∨(¬R)] são equivalentes.**


**Comentários:**


**Note que poderíamos resolver essa questão comparando as tabelas-verdade das duas proposições. Nesse**


**momento, vamos resolver o problema com álgebra de proposições.**


**A nossa estratégia será desenvolver P∨[~(Q→R)] para tentar chegar em (P∨Q)∧[P∨(~R)].**


**Veja que, para a negação da condicional (Q→R), podemos utilizar a equivalência ~(p→q) ≡ p∧~q. Logo,**


**P∨[~(Q→R)] corresponde a:**


**P∨[Q∧~R]**


**Aplicando a propriedade distributiva em "P∨", ficamos com:**


**[P∨Q]∧[P∨~R]**


**Note, portanto, que a partir de P∨[~(Q→R)] chegamos em [P∨Q]∧[P∨~R]. Logo, as proposições são**


equivalentes.


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


70


216



<!-- Página 71 -->

### Propriedade da identidade, da absorção e da idempotência


**Trate as propriedades da identidade, da absorção e da idempotência como um "bônus"**


que pode te ajudar em algumas questões mais difíceis. Não se apegue muito a essas


propriedades, pois elas não costumam aparecer em prova.


### Propriedade da identidade


**Propriedade da identidade para a conjunção**


**Sendo t uma tautologia e c uma contradição, temos as seguintes equivalências:**


**p∧t ≡ p**


**p∧c ≡ c**


**Note que p∧t é equivalente a p porque se trata de uma conjunção em que um termo é sempre verdadeiro.**


**Isso significa que o valor de p∧t depende somente do valor de p:**


**• Se p for verdadeiro, teremos V∧V, que é uma conjunção verdadeira; e**


**• Se p for falso, teremos F∧V, que é uma conjunção falsa.**


**Além disso, p∧c é equivalente a c porque se trata de uma conjunção em que temos um termo sempre falso.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


71


216



<!-- Página 72 -->

**Propriedade da identidade para a disjunção inclusiva**


**Sendo t uma tautologia e c uma contradição, temos as seguintes equivalências:**


**p∨t ≡ t**


**p∨c ≡ p**


**Note que p∨t é uma tautologia t porque se trata de uma disjunção inclusiva em que temos um termo sempre**


verdadeiro:


**Além disso, p∨c é equivalente a p porque se trata de uma disjunção inclusiva em que um termo é sempre**


**falso. Isso significa que o valor de p∨c depende somente do valor de p:**


**• Se p for verdadeiro, teremos V∨F, que é uma disjunção inclusiva verdadeira; e**


**• Se p for falso, teremos F∨F, que é uma disjunção inclusiva falsa.**


**(ANPAD/2014) A proposição composta p∧(q∨(~p)) é logicamente equivalente à proposição**


**a) q**


**b) p∧q**


**c) p∨q**


**d) p∧(~q)**


**e) p∨(~q)**


**Comentários:**


**Aplicado a propriedade distributiva em "p∧", temos:**


**p∧(q∨~p) ≡ (p∧q)∨(p∧~p)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


72


216



<!-- Página 73 -->

**Conforme visto na aula anterior, (p∧~p) é uma contradição. Logo, ficamos com:**


**(p∧q)∨c**


**Veja que temos uma disjunção inclusiva entre (p∧q) e uma contradição c. Essa disjunção inclusiva é**


**equivalente a (p∧q), pois se trata de uma disjunção inclusiva em que um termo é sempre falso (propriedade**


**da identidade para a disjunção inclusiva). Logo, ficamos com:**


**(p∧q)**


**Gabarito: Letra B.**


### Propriedade da absorção


A propriedade da absorção é representada por duas equivalências:


**p∨(p∧q) ≡ p**


**p∧(p∨q) ≡ p**


Essas equivalências são demonstráveis por tabela-verdade:


**(SEFAZ-MS/2006) Representando por ~r a negação de uma proposição r, a negação de p∧(p∨q) é**


**equivalente a:**


**a) ~p.**


**b) ~q.**


**c) ~(p∨q).**


**d) ~(p∧q).**


e) uma contradição.


**Comentários:**


**Pela propriedade da absorção, sabemos que p∧(p∨q) ≡ p. Logo, a negação pedida é ~p.**


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


73


216



<!-- Página 74 -->

### Propriedade da idempotência


A propriedade da idempotência é representada por duas equivalências:


**p∧p ≡ p**


**p∨p ≡ p**


**Note que o valor lógico da conjunção p∧p depende exclusivamente da proposição p, pois:**


**• Se p for verdadeiro, p∧p será verdadeiro, pois será uma conjunção entre dois termos verdadeiros; e**


**• Se p for falso, p∧p será falso, pois será uma conjunção entre dois termos falsos**


**Além disso, o valor lógico da disjunção inclusiva p∨p também depende exclusivamente da proposição p, pois:**


**• Se p for verdadeiro, p∨p será verdadeiro, pois será uma disjunção inclusiva entre dois termos**


verdadeiros; e


**• Se p for falso, p∨p será falso, pois será uma disjunção inclusiva entre dois termos falsos.**


Para que não reste dúvidas, as equivalências são demonstráveis por tabela-verdade:


**(DPEN/2013) Considerando que, P, Q e R são proposições conhecidas, julgue o próximo item.**


**A proposição ¬[(P → Q)∨Q] é equivalente à proposição P∧(¬Q), em que ¬P é a negação de P.**


**Comentários:**


**Primeiramente, vale perceber que essa questão pode ser resolvida por tabela-verdade. Isso porque, para**


duas proposições serem equivalentes, basta que elas apresentem a mesma tabela-verdade.


**Dito isso, vamos resolver a questão por álgebra de proposições. A nossa estratégia será partir de**


**~[(P→Q)∨Q] para chegar em P∧(~Q).**


**Veja que ~[(P→Q)∨Q] é a negação da disjunção inclusiva entre (P→Q) e Q. Vamos desenvolver essa negação**


por De Morgan, negando ambas as parcelas e trocando "ou" por "e". Ficamos com:


**~(P→Q)∧~Q**


**Para negar uma condicional, utilizamos a seguinte equivalência: ~(p→ q) ≡ p∧~ q. Ficamos com:**


**[P∧~Q]∧~Q**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


74


216



<!-- Página 75 -->

**Pela propriedade associativa, podemos escrever:**


**P∧[~Q∧~Q]**


**Observe que, pela propriedade idempotente, [~Q∧~Q] apresenta sempre o valor lógico de ~Q. Isso porque**


**quando ~Q é V, [~Q∧~Q] é V, e quando ~Q é F, [~Q∧~Q] é F. Logo, nossa conjunção fica assim:**


**P∧(~Q)**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


75


216



<!-- Página 76 -->

### Álgebra de proposições × tautologia, contradição e contingência


**Você se lembra que um dos métodos para descobrirmos se uma proposição composta é uma tautologia,**


**uma contradição ou uma contingência é utilizar equivalências lógicas ou álgebra de proposições?**


Esse método costuma ser o mais rápido, porém requer o domínio das equivalências lógicas e das


propriedades da álgebra de proposições.


A ideia consiste basicamente em desenvolver a proposição composta original até se chegar:


**• Em uma tautologia t; ou**


**• Em uma contradição c; ou**


**• Em uma contingência, que pode ser uma proposição simples p, uma conjunção p∧q, etc.**


**(STJ/2018) A proposição ¬P→(P→Q), em que ¬P denota a negação da proposição P, é uma tautologia, isto é,**


**todos os elementos de sua tabela-verdade são V (verdadeiro).**


**Comentários:**


**Note que originalmente temos a condicional ~P→ (P→Q), cujo antecedente é ~P e cujo consequente é outra**


**condicional, dada por (P→Q).**


**Utilizando a equivalência p→q ≡ ~p∨q, ficamos com:**


**~(~P)∨(P→Q)**


**A dupla negação de P corresponde à proposição simples P. Ficamos com:**


**P∨(P→Q)**


**Utilizando novamente a equivalência p→q ≡ ~p∨q para a condicional (P→Q), ficamos com:**


**P∨(~P∨Q)**


**Utilizando a propriedade associativa, temos:**


**(P∨~P)∨Q**


**P∨~P é uma tautologia. Ficamos com:**


**t∨Q**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


76


216



<!-- Página 77 -->

**Veja que temos uma disjunção inclusiva entre uma tautologia t e uma proposição simples Q. Essa disjunção**


**inclusiva é sempre verdadeira, pois um dos termos dela (tautologia t) sempre será verdadeiro (propriedade**


**da identidade para a disjunção inclusiva). Logo, a proposição original corresponde a uma tautologia:**


**t**


**Gabarito: CERTO.**


**(CBM AL/2017) A respeito de proposições lógicas, julgue o item a seguir.**


**Se P e Q forem proposições simples, então a proposição composta Q∨(Q→P) é uma tautologia.**


**Comentários:**


Temos a seguinte proposição composta:


**Q∨(Q → P)**


**Utilizando a equivalência p→q ≡ ~p∨q para a condicional (Q→P), ficamos com:**


**Q∨(~Q∨P)**


**Utilizando a propriedade associativa, temos:**


**(Q∨~Q)∨P**


**Q∨~Q é uma tautologia. Ficamos com:**


**t∨P**


**Veja que temos uma disjunção inclusiva entre uma tautologia t e uma proposição simples P. Essa disjunção**


**inclusiva é sempre verdadeira, pois um dos termos dela (tautologia t) sempre será verdadeiro (propriedade**


**da identidade para a disjunção inclusiva). Logo, a proposição original corresponde a uma tautologia:**


**t**


**Gabarito: CERTO.**


### Bicondicional em problemas de tautologia, contradição e contingência


Um problema muito explorado pelas bancas de concurso público consiste em perguntar se uma determinada


**bicondicional é uma tautologia ou uma contradição.**


Quanto ao conectivo bicondicional, sabemos que:


**• A bicondicional é verdadeira quando ambas as parcelas tiverem o mesmo valor lógico; e**


**• A bicondicional é falsa quando ambas as parcelas tiverem valores lógicos contrários.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


77


216



<!-- Página 78 -->

**Considere a seguinte bicondicional cujas parcelas são duas proposições compostas X e Y:**


**XY**


Note que:


**• Se X e Y forem proposições equivalentes, ambas as parcelas terão sempre o mesmo valor lógico.**


**Nesse caso, a bicondicional será sempre verdadeira, ou seja, a bicondicional será uma tautologia.**


**• Se X e Y forem proposições em que uma é a negação da outra, ambas as parcelas terão sempre**


**valores lógicos contrários. Nesse caso, a bicondicional será sempre falsa, ou seja, a bicondicional será**


**uma contradição.**


**(POLC AL/2023) Considere os conectivos lógicos usuais e assuma que as letras maiúsculas representam**


proposições lógicas simples. Com base nessas informações, julgue o item seguinte relativo à lógica


**proposicional.**


**A proposição lógica (P→Q)((~P)∨Q) é uma tautologia.**


**Comentários:**


Originalmente, temos a seguinte bicondicional:


**(P→Q)((~P)∨Q)**


**Utilizando a equivalência p→q ≡ ~p∨q para a condicional (P→Q), obtemos ((~P)∨Q). Logo, a bicondicional**


original pode ser descrita por:


**((~P)∨Q)((~P)∨Q)**


Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são iguais. Logo,


**ambas as parcelas da bicondicional sempre vão apresentar o mesmo valor lógico. Consequentemente, a**


**bicondicional sempre será verdadeira. Trata-se, portanto, de uma tautologia.**


**Gabarito: CERTO**


**(Pref Acrelândia/2022) A proposição (P∧Q)(∼P∨∼Q) representa uma afirmativa que podemos chamar de:**


a) contingência.


b) tautologia.


c) implicação lógica.


d) contradição.


e) paradoxo.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


78


216



<!-- Página 79 -->

**Comentários:**


Originalmente, temos a seguinte bicondicional:


**(P∧Q)(∼P∨∼Q)**


**Note que o segundo termo da bicondicional, (~P∨~Q), é a negação do primeiro termo (P∧Q). Isso porque,**


por De Morgan, temos:


**(P∧Q) ≡ (~P∨~Q)**


Logo, a bicondicional em questão pode ser escrita do seguinte modo:


**(P∧Q)~(P∧Q)**


Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são uma a


**negação da outra. Logo, ambas as parcelas da bicondicional sempre vão apresentar valores lógicos distintos.**


**Consequentemente, a bicondicional sempre será falsa. Trata-se, portanto, de uma contradição.**


**Gabarito: Letra D.**


**(Pref Mal. Deodoro/2023) Assinale a alternativa que apresenta corretamente a classificação da respectiva**


fórmula proposicional.


**a) (A→B)(B→A) é uma contradição.**


**b) (A∨~A)→(B∧~B) é uma tautologia.**


**c) (A∧B)→(A∨B) é uma contingência.**


**d) (A∧B)(~A∨~B) é uma contradição.**


**e) ~(A∨B)→(~A∧~B) é uma contingência.**


**Comentários:**


Vamos avaliar cada uma das alternativas e assinalar a correta.


**a) (A→B)(B→A) é uma contradição. ERRADO.**


**Temos uma bicondicional com dois termos que não são equivalentes e que também não são um a negação**


**do outro. Logo, podemos suspeitar que se trata de uma contingência.**


**Note que, se A e B forem verdadeiros, teremos uma bicondicional verdadeira:**


**(V→V)(V→V)**


**VV**


**V**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


79


216


==3d76e4==



<!-- Página 80 -->

**Por outro lado, se A for verdadeiro B for falso, teremos uma bicondicional falsa:**


**(V→F)(F→V)**


**FV**


**F**


**Como a bicondicional em questão pode ser tanto verdadeira quanto falsa, temos uma contingência.**


**b) (A∨~A)→(B∧~B) é uma tautologia. ERRADO.**


**Note que (A∨~A) é uma tautologia t e (B∧~B) é uma contradição c. Logo, a condicional apresentada**


corresponde a:


**t→c**


**Trata-se de uma condicional sempre falsa, pois o antecedente é sempre verdadeiro e o consequente é**


**sempre falso. Logo, temos uma contradição.**


**c) (A∧B)→(A∨B) é uma contingência. ERRADO.**


**Temos a condicional (A∧B)→(A∨B) cujo antecedente é (A∧B) e cujo consequente é (A∨B). Utilizando a**


**equivalência p→q ≡ ~p∨q, ficamos com:**


**~(A∧B)∨(A∨B)**


**~(A∧B) é a negação da conjunção A∧B. Por De Morgan, temos que essa negação corresponde a (~A∨~B).**


Ficamos com:


**(~A∨~B)∨(A∨B)**


**Como temos apenas disjunções inclusivas, pela propriedade associativa, podemos nos livrar dos parênteses:**


**~A∨~B∨A∨B**


**Pela propriedade comutativa, temos:**


**~A∨A∨~B∨B**


**Novamente, pela propriedade associativa, temos:**


**(~A∨A)∨(~B∨B)**


**Note que (~A∨A) é uma tautologia t, assim como (~B∨B) também é uma tautologia t. Ficamos com:**


**t∨t**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


80


216



<!-- Página 81 -->

Note que chegamos em uma disjunção inclusiva em que ambos os termos são sempre verdadeiros. Logo, a


**proposição em questão é uma tautologia:**


**t**


**d) (A∧B)(~A∨~B) é uma contradição. CERTO. Esse é o gabarito.**


**Note que o segundo termo da bicondicional, (~A∨~B), é a negação do primeiro termo (A∧B). Isso porque,**


por De Morgan, temos:


**~(A∧B) ≡ ~A∨~B**


Logo, a bicondicional em questão pode ser escrita do seguinte modo:


**(A∧B)~(A∧B)**


Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são uma a


**negação da outra. Logo, ambas as parcelas da bicondicional sempre vão apresentar valores lógicos distintos.**


**Consequentemente, a bicondicional sempre será falsa. Trata-se, portanto, de uma contradição.**


**e) ~(A∨B)→(~A∧~B) é uma contingência. ERRADO.**


Note que o segundo termo da condicional é equivalente ao primeiro termo, pois, por De Morgan, temos que


**~(A∨B) ≡ (~A∧~B). Logo, temos uma condicional no seguinte formato:**


**~(A∨B)→~(A∨B)**


Trata-se de uma condicional em que os dois termos são iguais. Note que:


**• Se ~(A∨B) for verdadeiro, teremos uma condicional da forma V→V, que é verdadeira; e**


**• Se ~(A∨B) for falso, teremos uma condicional da forma F→F, que é verdadeira.**


Logo, temos uma condicional que sempre será verdadeira. Consequentemente, estamos diante de uma


**tautologia.**


**Gabarito: Letra D.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


81


216



<!-- Página 82 -->

# QUESTÕES COMENTADAS – CEBRASPE


### Equivalências lógicas


As questões estão divididas em cinco tópicos:


**• Equivalências fundamentais**


**• Negações lógicas**


**• Questões com mais de um item**


**• Questões com mais de uma equivalência**


**• Outras equivalências e negações**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


82


216



<!-- Página 83 -->

### Equivalências fundamentais


**(CEBRASPE/SEFAZ AC/2024) Assinale a opção em que é corretamente apresentada uma proposição que**


**é logicamente equivalente à proposição “Se não há débito fiscal, então não há cobrança”.**


a) Há débito fiscal e há cobrança.


b) Não há débito fiscal ou não há cobrança.


c) Há débito fiscal ou não há cobrança.


d) Não há débito fiscal ou há cobrança.


e) Não há débito fiscal e não há cobrança.


**Comentários:**


**Sejam as proposições simples:**


**d: "Há débito fiscal."**


**c: "Há cobrança."**


**A proposição original pode ser descrita pela condicional ~d→~c:**


**~d→~c: “Se [não há débito fiscal], então [não há cobrança]”**


**Veja que as alternativas não apresentam uma condicional como possível equivalência. Logo, não se deve**


**utilizar a equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


**Outra equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte: p→q ≡**


**~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**~d→~c ≡ ~(~d)∨~c**


**A dupla negação de d corresponde à proposição original. Logo, ficamos com:**


**~d→~c ≡ d∨~c**


Essa proposição equivalente pode ser descrita por:


**d∨~c: "[Há débito fiscal] ou [não há cobrança]."**


**Gabarito: Letra C.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


83


216



<!-- Página 84 -->

**(CEBRASPE/SEFAZ AC/2024) Uma criança deseja ficar brincando no parquinho. A mãe diz ao filho:**


**— “Filho, não quero que se molhe. Quando começar a chover ou chegar uma criança grande, vamos**


**embora. Não pise na água ou vamos embora.”**


**Após alguns minutos, a mãe tomou a criança pela mão e eles foram embora.**


**Ainda considerando o texto, assinale a opção em que está apresentada uma exortação que, sob o ponto**


**de vista lógico, tenha o mesmo significado daquela feita pela mãe em “Não pise na água ou vamos**


**embora”.**


a) Se não pisar na água, não vamos embora.


b) Não pise na água e não vamos embora.


c) Pise na água e vamos embora.


d) Não pise na água e vamos embora.


e) Se pisar na água, vamos embora.


**Comentários:**


Sejam as proposições simples:


**p: "Pise na água."**


**v: "Vamos embora."**


**Note que a proposição “não pise na água ou vamos embora” pode ser descrita por ~p∨v:**


**~p∨v: "[Não pise na água] ou [vamos embora]."**


**A questão pergunta por uma opção que tenha o mesmo significado de ~p∨v. Queremos, portanto, uma**


**equivalência de ~p∨v.**


Sabemos que existe uma equivalência fundamental que transforma a disjunção inclusiva em uma


**condicional. Para transformar a disjunção inclusiva em uma condicional, podemos usar a equivalência p∨q**


**≡~p→q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (∨) pela condicional (→); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**~p∨v ≡ ~(~p)→v**


Observe que a equivalência obtida pode ser descrita por:


**p→v: “Se [pisar na água], então [vamos embora].”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


84


216



<!-- Página 85 -->

**A alternativa E apresenta essa condicional na forma em que se omite o "então". O gabarito, portanto, é**


**letra E.**


**Gabarito: letra E.**


**(CEBRASPE/ANA/2024) P5: Se o habitador artificial se romper antes de chegar o socorro, eu implodo.**


**P5 é equivalente a “Se eu não implodi, o habitador artificial não se rompeu antes de chegar o socorro”.**


**Comentários:**


Sejam as proposições simples:


**r: "O habitador artificial se rompeu antes de chegar o socorro."**


**i: "Eu implodi."**


**A proposição P5 pode ser descrita pela condicional r→i:**


**r→i: "Se [o habitador artificial se romper antes de chegar o socorro], [eu implodo]."**


Existem duas possíveis equivalências para a condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


**Note que a questão apresenta uma condicional como possível equivalência para P5. Logo, devemos utilizar**


**a equivalência contrapositiva.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**r→i ≡ ~i→~r**


Logo, a proposição equivalente pode ser escrita por:


**~i→~r: "Se [eu não implodi], [o habitador artificial não se rompeu antes de chegar o socorro]."**


**Gabarito: CERTO.**


**(CEBRASPE/PC PE/2024) P: “Se não preciso tentar roubá-lo, não cometi esse crime.”**


**Assinale a opção em que está apresentada uma proposição equivalente a P.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


85


216



<!-- Página 86 -->

a) “Preciso tentar roubá-lo, mas não cometi esse crime.”


b) “Precisava tentar roubá-lo e cometi esse crime.”


c) “Se não cometi esse crime, não preciso tentar roubá-lo.”


d) “Preciso tentar roubá-lo ou não cometi esse crime.”


e) “Se preciso tentar roubá-lo, cometi esse crime.”


**Comentários**


Sejam as proposições simples:


**r: "Preciso tentar roubá-lo."**


**c: "Cometi esse crime."**


**A proposição P original corresponde a ~r→~c:**


**~r→~c: “Se [não preciso tentar roubá-lo], [não cometi esse crime].”**


**As alternativas apresentam tanto condicionais (se...então; →) quanto uma disjunção inclusiva (ou; ∨)**


**como equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a**


condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**~r→~c ≡ ~(~c)→~(~r)**


**A dupla negação de c corresponde à proposição original c, e a dupla negação de r corresponde à**


**proposição original r. Ficamos com:**


**~r→~c ≡ c→r**


A proposição equivalente pode ser descrita por:


**c→r: “Se [cometi esse crime], [preciso tentar roubá-lo].”**


Veja que essa equivalência não está nas alternativas apresentadas.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


86


216



<!-- Página 87 -->

Vamos agora utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o seguinte


procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**~r→~c ≡ ~(~r)∨~c**


**A dupla negação de r corresponde à proposição original r. Ficamos com:**


**~r→~c ≡ r∨~c**


A proposição equivalente pode ser descrita por:


**r∨~c: “[Preciso tentar roubá-lo] ou [não cometi esse crime].”**


Note que essa proposição equivalente está presente na alternativa D.


**Gabarito: Letra D.**


**(CEBRASPE/SERPRO/2023) P4: Se não há prova sem nome nos arquivos do professor, então o aluno**


**não se esqueceu de colocar seu nome na prova.**


**A proposição P4 é equivalente a “Se o aluno não se esqueceu de colocar seu nome na prova, então não**


**há prova sem nome nos arquivos do professor”.**


**Comentários:**


Sejam as proposições simples:


**p: "Há prova sem nome nos arquivos do professor."**


**a: "O aluno se esqueceu de colocar seu nome na prova."**


**A proposição P4 original pode ser descrita por ~p→~a:**


**~p→~a: "Se [não há prova sem nome nos arquivos do professor], então [o aluno não se esqueceu de**


**colocar seu nome na prova]."**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


87


216



<!-- Página 88 -->

**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**~p→~a ≡ ~(~a)→~(~p)**


**A dupla negação de uma proposição simples corresponde à proposição original. Logo, temos:**


**~p→~a ≡ a→p**


A proposição equivalente pode ser descrita por:


**a→p: "Se [o aluno se esqueceu de colocar seu nome na prova], então [há prova sem nome nos arquivos do**


**professor]."**


**Note que a questão nos trouxe o condicional ~a→~p, isto é, inverteu a ordem do antecedente e do**


**consequente de ~p→~a sem negar ambos os termos. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/PC DF/2021) Com relação a estruturas lógicas, lógica de argumentação e lógica**


**proposicional, julgue o item subsequente.**


**A proposição “Se Paulo está mentindo, então Maria não está mentindo” é equivalente à proposição “Se**


**Maria está mentindo, então Paulo não está mentindo”.**


**Comentários:**


Sejam as proposições simples:


**p: "Paulo está mentindo."**


**m: "Maria está mentindo."**


**A proposição original pode ser descrita por p→~m:**


**p→~m: "Se [Paulo está mentindo], então [Maria não está mentindo].**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


88


216



<!-- Página 89 -->

**p→~m ≡ ~(~m)→~p**


**A dupla negação de m corresponde à proposição original. Logo, temos:**


**p→~m ≡ m→~p**


A proposição equivalente pode ser descrita por:


**m→~p: "Se [Maria está mentindo], então [Paulo não está mentindo]."**


**Gabarito: CERTO.**


**(CEBRASPE/PM TO/2021) A proposição “Se André é culpado então Bruno não é suspeito” é equivalente**


**à**


a) “Se Bruno é suspeito então André é inocente”.


b) “Se Bruno não é suspeito então André é culpado”.


c) “Se Bruno é suspeito então André não é inocente”.


d) “Se André é inocente então Bruno é culpado”.


e) “Se André não é culpado então Bruno é suspeito”.


**Comentários:**


Sejam as proposições simples:


**a: "André é culpado."**


**b: "Bruno é suspeito.”**


**A proposição original pode ser descrita por a→~b:**


**a→~b: "Se [André é culpado], então [Bruno não é suspeito].**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**a→~b ≡ ~(~b)→~a**


**A dupla negação de b corresponde à proposição original. Logo, temos:**


**a→~b ≡ b→~a**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


89


216



<!-- Página 90 -->

A proposição equivalente pode ser descrita por:


**b→~a: "Se [Bruno é suspeito], então [André não é culpado]."**


**Nessa questão, a banca utilizou “é inocente” como forma de se negar “é culpado”. Sabemos que a**


utilização de antônimos deve ser evitada, pois muitas vezes esse tipo de negação não abarca todas as


possibilidades. Ocorre que o CEBRASPE não costuma entrar nesse nível de detalhe, especialmente em


**questões envolvendo equivalências lógicas ou lógica de argumentação. Portanto, nesse tipo de questão,**


via de regra você pode negar usando antônimos, especialmente quando não há uma alternativa melhor.


Logo, a nossa proposição equivalente pode ser escrita por:


**b→~a: "Se [Bruno é suspeito], então [André é inocente]."**


**Gabarito: Letra A.**


**(CEBRASPE/SEFAZ AL/2020) P: "Se o trabalho dos servidores públicos que atuam no setor Alfa fica**


**prejudicado, então os servidores públicos que atuam nesse setor padecem.".**


**A proposição P é equivalente à proposição “Se os servidores públicos que atuam nesse setor não**


**padecem, então o trabalho dos servidores públicos que atuam no setor Alfa não fica prejudicado.”**


**Comentários:**


Sejam as proposições simples:


**a: "O trabalho dos servidores públicos que atuam no setor Alfa fica prejudicado."**


**p: "Os servidores públicos que atuam nesse setor padecem."**


**A proposição P pode ser descrita por a→p:**


**a→p: "Se [o trabalho dos servidores públicos que atuam no setor Alfa fica prejudicado], então [os**


**servidores públicos que atuam nesse setor padecem].**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**a→p ≡ ~p→~a**


A proposição equivalente pode ser descrita por:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


90


216



<!-- Página 91 -->

**~ p→~a: "Se [os servidores públicos que atuam nesse setor não padecem], então [o trabalho dos**


**servidores públicos que atuam no setor Alfa não fica prejudicado]."**


**Gabarito: CERTO.**


**(CEBRASPE/EMAP/2018) Julgue o item seguinte, relativo à lógica proposicional e de argumentação.**


**A proposição “Se Sônia é baixa, então Sônia pratica ginástica olímpica.” é logicamente equivalente à**


**sentença “Se Sônia é alta, então Sônia não pratica ginástica olímpica.”**


**Comentários:**


Considere as proposições simples:


**b: "Sônia é baixa."**


**g: "Sônia pratica ginástica olímpica."**


**A proposição original pode ser descrita por b→g.**


**b→g: “Se [Sônia é baixa], então [Sônia pratica ginástica olímpica].”**


**Para essa questão, vamos considerar correta a negação b utilizando o antônimo "alta". Nesse caso, temos:**


**~b: "Sônia é alta."**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**b→g ≡ ~g →~b**


A proposição equivalente pode ser descrita por:


**~g →~b: "Se [Sônia não pratica ginástica olímpica], então [Sônia é alta]."**


**Note que a questão nos trouxe o condicional ~b→~g, isto é, realizou as negações das proposições simples**


**sem inverter a ordem do antecedente e do consequente. O gabarito, portanto, é ERRADO.**


**Observação: A negação utilizando antônimos não é recomendada, pois muitas vezes esse tipo de negação**


não abarca todas as possibilidades. No exemplo da questão, Sônia poderia ter estatura mediana e, desse


modo, não seria baixa. Ocorre que o CEBRASPE não costuma entrar nesse nível de detalhe, especialmente


**em questões envolvendo equivalências lógicas ou lógica de argumentação. Portanto, nesse tipo de**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


91


216



<!-- Página 92 -->

**questão, geralmente você pode negar usando antônimos, pois a banca CEBRASPE não costuma invalidar**


**uma questão por causa disso.**


**Gabarito: ERRADO.**


**(CEBRASPE/PF/2018) P: “A nomeação do novo servidor público ocorre para reposição de vacância em**


**área essencial, ou o candidato aprovado não será nomeado”.**


**A proposição P é logicamente equivalente à proposição: “Se não for para reposição de vacância em área**


**essencial, então o candidato aprovado não será nomeado”.**


**Comentários:**


Sejam as proposições simples:


**n: "A nomeação do novo servidor público ocorre para reposição de vacância em área essencial."**


**a: "O candidato aprovado será nomeado."**


**A proposição original P pode ser escrita por n∨~a:**


**n∨~a: “[A nomeação do novo servidor público ocorre para reposição de vacância em área essencial], ou [o**


**candidato aprovado não será nomeado].”**


**Para transformar a disjunção inclusiva em uma condicional, podemos usar a equivalência p∨q ≡~p→q. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (∨) pela condicional (→); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**n∨~a ≡ ~n→~a**


A condicional equivalente obtida pode ser escrita como:


**~n→~a: "Se [não for para reposição de vacância em área essencial], então [o candidato aprovado não**


**será nomeado].”**


**Gabarito: CERTO.**


**(CEBRASPE/ANVISA/2016) Considerando os símbolos normalmente usados para representar os**


**conectivos lógicos, julgue os itens seguintes, relativos a lógica proposicional e à lógica de argumentação.**


**Nesse sentido, considere, ainda, que as proposições lógicas simples sejam representadas por letras**


**maiúsculas.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


92


216



<!-- Página 93 -->

**A sentença "Alberto é advogado, pois Bruno não é arquiteto" é logicamente equivalente à sentença**


**"Bruno é arquiteto, pois Alberto não é advogado".**


**Comentários:**


Sejam as proposições simples:


**a: "Alberto é advogado."**


**b: "Bruno é arquiteto."**


**A questão apresenta um condicional da forma "q, pois p", em que se inverte o antecedente e o**


**consequente. A condicional original pode ser descrita por ~b→a:**


**~b→a: "[Alberto é advogado], pois [Bruno não é arquiteto]."**


**Essa condicional ~b→a pode ser descrita por meio do conectivo tradicional "Se p, então q":**


**~b→a: "Se [Bruno não é arquiteto], então [Alberto é advogado]."**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**~b→a ≡ ~a→~(~b)**


**A dupla negação de b corresponde à proposição original. Logo, temos:**


**~b→a ≡ ~a→b**


A proposição equivalente pode ser descrita por:


**~a→b: "Se [Alberto não é advogado], então [Bruno é arquiteto]."**


**Podemos passar ~a→b da forma "Se p, então q" para a forma "q, pois p":**


**~a→b: "[Bruno é arquiteto], pois [Alberto não é advogado]."**


Note, portanto, que a equivalência apresentada pela questão está correta.


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


93


216



<!-- Página 94 -->

**(CEBRASPE/TRE-GO/2015) P: Se L for um triângulo retângulo em que a medida da hipotenusa seja**


**igual a c e os catetos meçam a e b, então c2 = a2 + b2.**


**Julgue o item que se segue, acerca de lógica proposicional.**


**A proposição P será equivalente à proposição (¬R) ∨ S, desde que R e S sejam proposições**


**convenientemente escolhidas.**


**Comentários:**


**Pessoal, a proposição P é uma condicional, e toda a condicional pode ser transformada em uma disjunção**


**inclusiva por meio da equivalência p→q ≡ ~p∨q. Esse conhecimento já basta para marcarmos o gabarito**


**como CERTO, pois bastaria escolher as proposições R e S de modo conveniente.**


Para melhor explicar o raciocínio, vamos definir as proposições:


**R: "L é um triângulo retângulo em que a medida da hipotenusa seja igual a c e os catetos meçam a e b."**


**S: "c2 = a2 + b2"**


**A proposição P é dada por R→S:**


**R→S: "Se [L for um triângulo retângulo em que a medida da hipotenusa seja igual a c e os catetos meçam a**


**e b], então [c2 = a2 + b2]."**


**Veja que a assertiva não apresenta uma condicional como equivalente. Logo, não se deve utilizar a**


**equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


Uma outra equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte:


**p→q ≡ ~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**P ≡ R→S ≡ ~ R∨ S**


**Gabarito: CERTO.**


**(CEBRASPE/TJ-SE/2014) Considerando que P seja a proposição “Se os seres humanos soubessem se**


**comportar, haveria menos conflitos entre os povos”, julgue o item seguinte.**


**A proposição P é logicamente equivalente à proposição “Se houvesse menos conflitos entre os povos, os**


**seres humanos saberiam se comportar”.**


**Comentários:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


94


216



<!-- Página 95 -->

Sejam as proposições simples:


**h: "Os seres humanos sabem se comportar."**


**k: "Há menos conflitos entre os povos."**


**A proposição original pode ser descrita por uma condicional h→k na forma "Se p, q", em que se omite o**


"então".


**h→k: "Se [os seres humanos soubessem se comportar], [haveria menos conflitos entre os povos]."**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**h→k ≡ ~k→~h**


A proposição equivalente pode ser descrita por:


**~k→~h: “Se [não houvesse menos conflitos entre os povos], [os seres humanos não saberiam se**


**comportar].”**


**Note que a questão nos trouxe o condicional k→h, isto é, inverteu a ordem do antecedente e do**


**consequente sem negá-los. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/MDIC/2014) A proposição “Se o interessado der três passos, alugará a pouca distância**


**uma loja por um valor baixo” é equivalente à proposição “Se o interessado não der três passos, não**


**alugará a pouca distância uma loja por um valor baixo”.**


**Comentários:**


Sejam as proposições simples:


**i: "O interessado dá três passos."**


**a: "O interessado aluga a pouca distância uma loja por um valor baixo."**


**A proposição P é uma condicional da forma "Se p, q", em que se omite o "então". Trata-se da condicional**


**i→a:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


95


216



<!-- Página 96 -->

**i→a: "Se [o interessado der três passos], [alugará a pouca distância uma loja por um valor baixo]."**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**i→a ≡ ~a→~i**


A condicional equivalente pode ser escrita dessa forma:


**~a→~i: "Se [o interessado não alugar a pouca distância uma loja por um valor baixo], [o interessado não**


**deu três passos]."**


**O enunciado apresentou como equivalente a proposição ~i→~a, ou seja, negou as parcelas da condicional**


**sem trocar de lugar o antecedente e o consequente. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/CEF/2014) Considerando a proposição “Se Paulo não foi ao banco, ele está sem dinheiro”,**


**julgue o item seguinte.**


**A proposição em apreço equivale à proposição “Paulo foi ao banco e está sem dinheiro”.**


**Comentários:**


Sejam as proposições simples:


**b: "Paulo foi ao banco."**


**d: "Paulo está sem dinheiro."**


**A proposição original pode ser descrita por uma condicional ~b→d na forma "Se p, q", em que se omite o**


"então".


**~b → d: “Se [Paulo não foi ao banco], [ele está sem dinheiro]”**


**Veja que a assertiva não apresenta uma condicional como equivalente. Logo, não se deve utilizar a**


**equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


**Outra equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte: p→q ≡**


**~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


96


216



<!-- Página 97 -->

**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**~b → d ≡ ~(~b)∨d**


**A dupla negação de b corresponde à proposição original. Logo, ficamos com:**


**~b → d ≡ b∨d**


Essa proposição equivalente pode ser descrita por:


**b∨d: "[Paulo foi ao banco] ou [ele está sem dinheiro]."**


**A assertiva erra ao inserir o conectivo "e" no lugar do conectivo "ou". O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/Câmara dos Deputados/2014) C: O candidato X me dará um agrado antes da eleição ou**


**serei atingido por uma benfeitoria que ele fizer depois de eleito.**


**A proposição C é equivalente à seguinte proposição: “Se o candidato X não me der um agrado antes da**


**eleição, serei atingido por uma benfeitoria que ele fizer após ser eleito”.**


**Comentários:**


Sejam as proposições simples:


**a: "O candidato X me dará um agrado antes da eleição."**


**b: "Serei atingido por uma benfeitoria que o candidato X fizer depois de eleito."**


**A proposição original C é descrita por a∨b:**


**a∨b: "[O candidato X me dará um agrado antes da eleição] ou [serei atingido por uma benfeitoria que ele**


**fizer depois de eleito]."**


**Para transformar a disjunção inclusiva em uma condicional, podemos usar a equivalência p∨q ≡~p→q. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (∨) pela condicional (→); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**a∨b ≡ ~a→b**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


97


216



<!-- Página 98 -->

Observe que a equivalência obtida pode ser descrita por:


**~a→b: “Se [o candidato X não me der um agrado antes da eleição], então [serei atingido por uma**


**benfeitoria que ele fizer após ser eleito].”**


**A questão apresentou essa condicional na forma em que se omite o "então". O gabarito, portanto, é**


**CERTO.**


**Gabarito: CERTO.**


**(CEBRASPE/TRT17/2013) Considerando a proposição P: “Se estiver sob pressão dos corruptores ou**


**diante de uma oportunidade com baixo risco de ser punido, aquele funcionário público será leniente**


**com a fraude ou dela participará”, julgue o item seguinte relativo à lógica sentencial.**


**A proposição P é equivalente a “Se aquele funcionário público foi leniente com a fraude ou dela**


**participou, então esteve sob pressão dos corruptores ou diante de uma oportunidade com baixo risco de**


**ser punido”.**


**Comentários:**


Sejam as proposições simples:


**a: "O funcionário público esteve sob pressão dos corruptores."**


**b: " O funcionário público esteve diante de uma oportunidade com baixo risco de ser punido."**


**c: "O funcionário público será leniente com a fraude."**


**d: "O funcionário público participará da fraude."**


**A proposição P original pode ser descrita por (a∨b)→(c∨d):**


**(a∨b)→(c∨d): "Se [(estiver sob pressão dos corruptores) ou (diante de uma oportunidade com baixo risco**


**de ser punido)], [(aquele funcionário público será leniente com a fraude) ou (dela participará)].”**


**Observe que a proposição a ser avaliada pode ser descrita por (c∨d)→(a∨b):**


**(c∨d)→(a∨b): "Se [(aquele funcionário público foi leniente com a fraude) ou (dela participou)], então**


**[(esteve sob pressão dos corruptores) ou (diante de uma oportunidade com baixo risco de ser punido)]”.**


Nota-se que a assertiva simplesmente inverteu a ordem da condicional sem negar as proposições, como


**deveria ser feito no caso da equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


Como a troca de posição ocorreu sem se negar as parcelas, as proposições não são equivalentes.


**Gabarito: ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


98


216



<!-- Página 99 -->

### Negações lógicas


**(CEBRASPE/ANA/2024) P4: Se o reciclador de água estragar antes de chegar o socorro, eu morro de**


**sede.**


**A negação de P4 pode ser corretamente expressa por “O reciclador de água estragou antes de chegar o**


**socorro, mas eu não morri de sede”.**


**Comentários:**


Sejam as proposições simples:


**e: “O reciclador de água estraga antes de chegar o socorro.”**


**m: “Eu morro de sede.”**


**Note que a proposição P4 pode ser descrita pela condicional e→m:**


**e→m: “Se [o reciclador de água estragar antes de chegar o socorro], [eu morro de sede]”**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(e→m) ≡ e∧~m**


Logo, a negação pode ser descrita por:


**e∧~m: "[O reciclador de água estragou antes de chegar o socorro] e [eu não morri de sede]."**


**Sabemos que o conectivo “e” pode ser representado por “mas”. Logo, outra forma de se representar a**


negação procurada é:


**e∧~m: "[O reciclador de água estragou antes de chegar o socorro], mas [eu não morri de sede]."**


**Gabarito: CERTO.**


**(CEBRASPE/FINEP/2024) Assinale a opção que apresenta a negação da proposição: Paguei o café da**


**manhã com o cartão de débito e o almoço com o cartão de crédito.**


a) Paguei o café da manhã com o cartão de crédito e não paguei o almoço com o cartão de débito.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


99


216



<!-- Página 100 -->

b) Paguei o almoço com o cartão de débito e o café da manhã com o cartão de crédito.


c) Não paguei o café da manhã com o cartão de débito nem o almoço com o cartão de crédito.


d) Não paguei o café da manhã com o cartão de débito e o almoço com o cartão de crédito.


e) Não paguei o café da manhã com o cartão de débito ou o almoço com o cartão de crédito.


**Comentários:**


Sejam as proposições simples:


**c: "Paguei o café da manhã com o cartão de débito."**


**a: "Paguei o almoço com o cartão de crédito."**


**A proposição original do enunciado corresponde a c∧a:**


**c∧a: "[Paguei o café da manhã com o cartão de débito] e [(paguei) o almoço com o cartão de crédito]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(c∧a) ≡ ~c∨~a**


Logo, ficamos com a seguinte negação:


**~c∨~a: "[Não paguei o café da manhã com o cartão de débito] ou [não paguei o almoço com o cartão de**


**crédito]."**


**Veja que as alternativas de A até D apresentam o conectivo "e" como parte na negação da proposição**


**original. Por esse motivo, essas alternativas podem ser eliminadas. Especial atenção pode ser dada à**


**alternativa C, que apresenta o termo "nem", que corresponde ao conectivo "e" seguido da negação "não".**


**Portanto, resta a alternativa E como gabarito, que é a única que apresenta o conectivo "ou" como**


**possível negação da proposição original. Nessa alternativa, note que a banca examinadora omitiu o**


**segundo termo "não paguei":**


**~c∨~a: "[Não paguei o café da manhã com o cartão de débito] ou [não paguei o almoço com o cartão de**


**crédito]."**


Esse tipo de omissão de termos repetidos ocorre na Língua Portuguesa, e a banca utilizou desse artifício


para "desestabilizar" o concurseiro, que poderia pensar que a alternativa E representa a disjunção inclusiva


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


100


216



<!-- Página 101 -->

**~c∨a. Felizmente, a banca acabou sendo "gente fina" ao inserir o conectivo "e" nas alternativas de A até D,**


restando apenas a alternativa E como possível resposta.


**Gabarito: Letra E.**


**(CEBRASPE/POLC AL/2023) Considerando os conectivos lógicos usuais e assumindo que as letras**


**maiúsculas representam proposições lógicas, julgue o item seguinte, relativo à lógica proposicional.**


**A negação da sentença "Se eu me alimento de forma saudável, então terei uma boa qualidade de vida no**


**período da terceira idade" corresponde à sentença "Se eu não me alimento de forma saudável, então**


**não terei uma boa qualidade de vida no período da terceira idade".**


**Comentários:**


**Observe que originalmente temos uma condicional (se...então; →) e a questão informa que a sua negação**


**é outra condicional. Conforme visto na teoria, a negação da condicional é uma conjunção (e; ∧). Nesse**


**caso, já poderíamos marcar o item como ERRADO.**


Para fins didáticos, vamos obter a negação da condicional em questão.


Sejam as proposições simples:


**a: "Eu me alimento de forma saudável."**


**q: "Terei uma boa qualidade de vida no período da terceira idade."**


**A proposição composta original pode ser definida pela condicional a→q:**


**a→q: "Se [eu me alimento de forma saudável], então [terei uma boa qualidade de vida no período da**


**terceira idade]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(a→q) ≡ a∧~q**


Logo, a negação pode ser descrita por:


**a∧~q: "[Eu me alimento de forma saudável] e [não terei uma boa qualidade de vida no período da terceira**


**idade]."**


**Gabarito: ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


101


216



<!-- Página 102 -->

**(CEBRASPE/SERPRO/2023) P6: Se a assinatura do aluno não consta da lista de presença do dia da**


**prova, então o aluno não fez a prova.**


**A negação da proposição P6 pode ser corretamente expressa por “a assinatura do aluno não consta da**


**lista de presença do dia da prova, mas o aluno não deixou de fazer a prova”.**


**Comentários:**


Sejam as proposições simples:


**a: "A assinatura do aluno consta da lista de presença do dia da prova."**


**f: "O aluno fez a prova."**


**A proposição P6 original pode ser escrita pela conjunção ~a→~f:**


**~a→~f: "Se [a assinatura do aluno não consta da lista de presença do dia da prova], então [o aluno não**


**fez a prova]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~a→~f ≡ ~a∧~(~f)**


**A dupla negação de f corresponde à proposição original. Logo, ficamos com:**


**~a→~f ≡ ~a∧f**


Logo, a negação requerida pode ser descrita por:


**~a∧f: "[A assinatura do aluno não consta da lista de presença do dia da prova] e [o aluno fez a prova]."**


**Sabemos que o conectivo conjunção, tradicionalmente representado por "e", pode também ser**


**representado por "mas". Além disso, podemos entender que "o aluno não deixou de fazer a prova" tem o**


**mesmo sentido de "o aluno fez a prova". Logo, a negação da condicional, ~a∧f, também pode ser descrita**


por:


**~a∧f: "[A assinatura do aluno não consta da lista de presença do dia da prova], mas [o aluno não deixou de**


**fazer a prova]."**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


102


216



<!-- Página 103 -->

**(CEBRASPE/TRT 8/2023) Considere-se a seguinte proposição P.**


**P: “O juiz atendeu ao pedido do promotor e determinou a suspensão do porte de arma do suspeito."**


**Assinale a opção que indica corretamente a negação da proposição P:**


a) O juiz não atendeu ao pedido do promotor ou não determinou a suspensão do porte de arma do


suspeito.


b) O juiz atendeu ao pedido do promotor, mas não determinou a suspensão do porte de arma do suspeito.


c) Ou o juiz não atendeu ao pedido do promotor ou não determinou a suspensão do porte de arma do


suspeito.


d) O juiz não atendeu ao pedido do promotor, mas determinou a suspensão do porte de arma do suspeito.


e) O juiz não atendeu ao pedido do promotor e não determinou a suspensão do porte de arma do suspeito.


**Comentários:**


Sejam as proposições simples:


**a: "O juiz atendeu ao pedido do promotor."**


**d: "O juiz determinou a suspensão do porte de arma do suspeito."**


**A proposição P original pode ser escrita pela conjunção a∧d:**


**a∧d:"[O juiz atendeu ao pedido do promotor] e [(o juiz) determinou a suspensão do porte de arma do**


**suspeito]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~ (a∧d) ≡ ~a∨~d**


Logo, a negação requerida pode ser descrita por:


**~a∨~d: “[O juiz não atendeu ao pedido do promotor] ou [(o juiz) não determinou a suspensão do porte de**


**arma do suspeito].”**


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


103


216



<!-- Página 104 -->

**(CEBRASPE/EMPREL/2023) O diálogo a seguir apresenta uma discussão sobre futebol.**


**Alvin: Seu time é muito ruim...**


**Bruno: Você está errado, pois meu time é multicampeão de inúmeros torneios.**


**Alvin: [seu time] nunca foi campeão da Champions League.**


**Bruno: [meu time] foi campeão da Champions League todas as vezes que disputou esse campeonato.**


**Assinale a opção que apresenta corretamente uma negação da proposição “Se nunca foi campeão da**


**Champions League, seu time é muito ruim”.**


a) Se sempre foi campeão da Champions League, seu time é muito bom.


b) Se nunca foi campeão da Champions League, seu time não é muito ruim.


c) Se seu time não é muito ruim, ele sempre foi campeão da Champions League.


d) Nunca foi campeão da Champions League, mas seu time não é muito ruim.


e) Mesmo seu time sendo muito bom, ele nunca será campeão da Champions League.


**Comentários:**


Sejam as proposições simples:


**n: "(O seu time) nunca foi campeão da Champions League."**


**r: "Seu time é muito ruim."**


**A proposição composta original é uma condicional que está escrita na forma em que se omite o “então”,**


**podendo ser representada por n→r:**


**n→r: "Se [(o seu time) nunca foi campeão da Champions League], então [seu time é muito ruim]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(n→r) ≡ n∧~r**


Logo, a negação pode ser descrita por:


**n∧~r: "[(O seu time) nunca foi campeão da Champions League] e [seu time não é muito ruim]."**


**Observando as alternativas, note que a letra D corresponde à conjunção n∧~r representada com o**


**conectivo “mas”, que equivale ao conectivo “e”:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


104


216



<!-- Página 105 -->

**n∧~r: "[(O seu time) nunca foi campeão da Champions League] mas [seu time não é muito ruim]."**


**Gabarito: Letra D.**


**(CEBRASPE/SERPRO/2023) A negação da proposição “o aluno deixou de fazer a prova, esqueceu-se de**


**colocar seu nome na prova ou o professor perdeu a prova dele” pode ser corretamente expressa por “o**


**aluno não deixou de fazer a prova, não se esqueceu de colocar seu nome na prova e o professor não**


**perdeu a prova dele”.**


**Comentários:**


Sejam as proposições simples:


**d: "O aluno deixou de fazer a prova."**


**e: "(O aluno) esqueceu-se de colocar seu nome na prova."**


**p: "O professor perdeu a prova dele."**


**A proposição original pode ser representada por d∨e∨p:**


**d∨e∨p: “[O aluno deixou de fazer a prova], (ou) [esqueceu-se de colocar seu nome na prova] ou [o**


**professor perdeu a prova dele].”**


**Observação 01: entre a proposição "o aluno deixou de fazer a prova" e a proposição "esqueceu-se de**


**colocar seu nome na prova", devemos entender que temos um conectivo "ou" implícito. Esse recurso de se**


**omitir o conectivo foi utilizado para evitar a repetição excessiva do conectivo "ou".**


**Note que, por meio da propriedade associativa, vista no tópico de álgebra de proposições, podemos**


**escrever essa disjunção inclusiva como (d∨e)∨p ou como d∨(e∨p).**


**Nesse momento, vamos utilizar a forma d∨(e∨p). Assim, temos uma disjunção inclusiva entre a parcela d e**


**a parcela (e∨p).**


**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar**


essa equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva;**


**• Troca-se a disjunção inclusiva (∨) pela conjunção (∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~[d∨(e∨p)] ≡ ~d∧~(e∨p)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


105


216



<!-- Página 106 -->

**Veja que ~(e∨p) também corresponde à negação de uma disjunção inclusiva. Aplicando o mesmo**


**procedimento para essa parcela, obtemos (~e∧~p). Logo, a negação requerida fica assim:**


**~[d∨(e∨p)] ≡ ~d∧(~e∧~p)**


**Novamente, por meio da propriedade associativa, podemos remover os parênteses da série de**


conjunções. Ficamos com:


**~[d∨(e∨p)] ≡ ~d∧~e∧~p**


Logo, a negação procurada pode ser descrita por:


**~d∧~e∧~p: "[O aluno não deixou de fazer a prova] e [não se esqueceu de colocar seu nome na prova] e**


**[o professor não perdeu a prova dele]."**


**Entre a proposição "o aluno não deixou de fazer a prova" e a proposição "não se esqueceu de colocar seu**


**nome na prova", a questão omite o conectivo "e", tornando-o implícito. Esse recurso de se omitir o**


**conectivo foi utilizado para evitar a repetição excessiva do conectivo "e".**


Logo, a negação procurada também pode ser descrita por:


**~d∧~e∧~p: "[O aluno não deixou de fazer a prova], [não se esqueceu de colocar seu nome na prova] e [o**


**professor não perdeu a prova dele]."**


**O gabarito, portanto, é CERTO.**


**Observação 02: a negação de várias disjunções inclusivas em sequência pode ser feita diretamente:**


**~(p∨q∨r∨s) ≡ ~p∧~q∧~r∧~s**


Isso vale para a negação de várias conjunções em sequência:


**~(p∧q∧r∧s) ≡ ~p∨~q∨~r∨~s**


**Gabarito: CERTO.**


**(CEBRASPE/TJ CE/2023) Supondo que P represente a afirmação "Há 250 artigos na constituição**


**brasileira" e que Q seja a afirmação "No Brasil existem mais de 34 mil leis", assinale a opção em que é**


**apresentada a simbolização correta para a afirmação "Não há 250 artigos na constituição brasileira e no**


**Brasil não existem mais de 34 mil leis".**


a) ~(P∨Q)


b) ~(P→Q)


c) ~(P∧Q)


d) ~P∧Q


e) ~P∨~Q


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


106


216



<!-- Página 107 -->

**Comentários:**


Sejam as proposições simples:


**P: “Há 250 artigos na constituição brasileira.”**


**Q: “No Brasil existem mais de 34 mil leis.”**


**Note que a afirmação do enunciado pode ser descrita por ~P∧~Q:**


**~P∧~Q: “[Não há 250 artigos na constituição brasileira] e [no Brasil não existem mais de 34 mil leis].”**


**Conhecemos a seguinte equivalência de De Morgan: ~(p∨q) ≡ ~p∧~q. Se lida de trás para frente, essa**


equivalência pode ser representada assim:


**~p∧~q ≡ ~(p∨q)**


**Utilizando as proposições P e Q definidas no enunciado, note que:**


**~P∧~Q ≡ ~(P∨Q)**


**Logo, a proposição original, que pode ser representada por ~P∧~Q, também pode ser representada por**


**sua forma equivalente ~(P∨Q).**


**Gabarito: Letra A.**


**(CEBRASPE/FNDE/2023) As leis de Morgan garantem que a expressão ~(P∧(~R))∨(~Q) seja**


**equivalente a ~((R∨(~P))∧Q).**


**Comentários:**


**Para resolver o problema, vamos desenvolver ambas as proposições por De Morgan e verificar se os**


resultados obtidos são equivalentes.


**Proposição I: ~(P∧~R)∨~Q**


**Nessa proposição composta, temos a negação de (P∧~R). Para realizar essa negação por De Morgan,**


**negam-se ambas as parcelas e troca-se o "e" pelo "ou", obtendo-se (~P∨R). Ficamos com:**


**~(P∧~R)∨~Q ≡ (~P∨R)∨~Q**


**Proposição II: ~((R∨~P)∧Q)**


**Nessa proposição composta, temos a negação de ((R∨~P)∧Q), ou seja, temos a negação de uma conjunção**


**entre (R∨~P) e Q. Para realizar essa negação por De Morgan, negam-se ambas as parcelas e troca-se o "e"**


**pelo "ou":**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


107


216



<!-- Página 108 -->

**~((R∨~P)∧Q) ≡ ~(R∨~P)∨~Q**


**Observe que a proposição composta obtida apresenta a negação de (R∨~P), que também pode ser**


**desenvolvida por De Morgan. Nesse caso, negam-se ambas as parcelas e troca-se o "ou" pelo "e",**


**obtendo-se (~R∧P). Ficamos com:**


**~((R∨~P)∧Q) ≡ (~R∧P)∨~Q**


**Para melhor organizar a proposição obtida, podemos trocar ~R e P de posição pela propriedade**


**comutativa. Ficamos com:**


**~((R∨~P)∧Q) ≡ (P∧~R)∨~Q**


**Resolução da questão**


**Note que as proposições em questão não são equivalentes, pois a primeira corresponde a (~P∨R)∨~Q, e a**


**segunda corresponde a (P∧~R)∨~Q. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/PC RO/2022) Assinale a opção que apresenta a negação da proposição "o candidato**


**subestimou a inteligência dos adversários e não gostou do que viu".**


a) O candidato não subestimou a inteligência dos adversários e gostou do que viu.


b) O candidato superestimou a inteligência dos adversários ou gostou do que viu.


c) O candidato não subestimou a inteligência dos adversários e não gostou do que viu.


d) O candidato não subestimou a inteligência dos adversários ou gostou do que viu.


e) O candidato não subestimou a inteligência dos adversários ou não gostou do que viu.


**Comentários:**


Sejam as proposições simples:


**s: "O candidato subestimou a inteligência dos adversários."**


**g: "O candidato gostou do que viu."**


**A proposição original pode ser escrita pela conjunção s∧~g:**


**s∧~g: "[O candidato subestimou a inteligência dos adversários] e [não gostou do que viu]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


108


216



<!-- Página 109 -->

**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(s∧~g) ≡ ~s∨~(~g)**


**A dupla negação da proposição simples g corresponde à proposição original. Ficamos com:**


**~(s∧~g) ≡ ~s∨g**


Logo, a negação requerida pode ser descrita por:


**~s∨g: [O candidato não subestimou a inteligência dos adversários] ou [gostou do que viu].**


**Gabarito: Letra D.**


**(CEBRASPE/PC RO/2022) P: Se não houver uma virada nos números, nem uma situação de empate**


**técnico, não há concessão possível.**


**Assinale a opção que apresenta uma forma correta de negar a proposição P.**


a) Se houver uma virada nos números ou uma situação de empate técnico, há concessão possível.


b) Não há uma virada nos números, nem uma situação de empate técnico, mas há concessão possível.


c) Se houver uma virada nos números e uma situação de empate técnico, há concessão possível.


d) Se não houver concessão possível, não há uma virada nos números, nem uma situação de empate


técnico.


e) Há uma virada nos números ou uma situação de empate técnico, mas não há concessão possível.


**Comentários:**


Sejam as proposições simples:


**v: "Há uma virada nos números."**


**e: "Há uma situação de empate técnico."**


**c: "Há concessão possível."**


**Sabemos que a expressão "nem" corresponde ao conetivo "e" seguido na negação "não". Logo, a**


**proposição original P pode ser descrita pela condicional (~v∧~e)→~c:**


**(~v∧~e)→~c: "Se [(não houver uma virada nos números), e (não há uma situação de empate técnico)],**


**(então) [não há concessão possível]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


109


216



<!-- Página 110 -->

**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~[(~v∧~e)→~c] ≡ (~v∧~e)∧~(~c)**


**A dupla negação da proposição simples c corresponde à proposição original. Ficamos com:**


**~[(~v∧~e)→~c] ≡ (~v∧~e)∧c**


Logo, a negação procurada pode ser descrita por:


**(~v∧~e)∧c: "(Não há uma virada nos números) e (não há uma situação de empate técnico) e (há**


**concessão possível)."**


**Para chegarmos no gabarito da questão, devemos substituir "e não" por "nem", bem como devemos**


**substituir o segundo conectivo "e" por "mas". Ficamos com:**


**(~v∧~e)∧c: "(Não há uma virada nos números), (nem (há) uma situação de empate técnico), mas (há**


**concessão possível)."**


**Gabarito: Letra B.**


**(CEBRASPE/MP TCE-SC/2022) P2: Nunca serei bom, e isso não é mau.**


**A proposição P2 é equivalente à negação de “se nunca serei bom, isso é mau”.**


**Comentários:**


Sejam as proposições simples:


**b: "Nunca serei bom."**


**m: "Nunca ser bom (isso) é mau."**


**A proposição “se nunca serei bom, isso é mau” pode ser descrita pela condicional b→m:**


**b→m: "Se [nunca serei bom], (então) [isso é mau]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


110


216



<!-- Página 111 -->

**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(b→m) ≡ b∧~m**


Logo, a negação de “se nunca serei bom, isso é mau” pode ser descrita por:


**b∧~m: "[Nunca serei bom], e [isso não é mau]."**


**Portanto, a proposição P2 (que corresponde a b∧~m) é equivalente à negação de “se nunca serei bom,**


**isso é mau”.**


**Gabarito: CERTO.**


**(CEBRASPE/INSS/2022) A negação da proposição “meu filho lembrou-se de mim e quer ser lembrado**


**por mim” pode ser expressa por “meu filho não se lembrou de mim nem quer ser lembrado por mim”.**


**Comentários:**


Sejam as proposições simples:


**l: “Meu filho lembrou-se de mim.”**


**q: “(Meu filho) quer ser lembrado por mim.”**


**A proposição original pode ser escrita pela conjunção l∧q:**


**l∧q: "[Meu filho lembrou-se de mim] e [(meu filho) quer ser lembrado por mim]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(l∧q) ≡ ~l∨~q**


Logo, a negação requerida pode ser descrita por:


**~l∨~q: “[Meu filho não se lembrou de mim] ou [(meu filho) não quer ser lembrado por mim].”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


111


216



<!-- Página 112 -->

**Veja que a assertiva sugere que a negação procurada é ~l∧~q. Isso porque a expressão “nem”**


**corresponde ao conectivo “e” seguido da negação “não”. Logo, a negação sugerida:**


**~l∧~q “[Meu filho não se lembrou de mim] nem [quer ser lembrado por mim].”**


Corresponde a:


**~l∧~q “[Meu filho não se lembrou de mim] e [não quer ser lembrado por mim].”**


**Perceba que a negação correta apresenta o conectivo "ou", não o conectivo "e", como presente na**


**assertiva. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**(CEBRASPE/PETROBRAS/2022) Acerca de lógica matemática, julgue o item a seguir.**


**A negativa da sentença composta “Se o preço está elevado, então a compra não será realizada.” é “O**


**preço está elevado e a compra será realizada.”.**


**Comentários:**


Sejam as proposições simples:


**p: "O preço está elevado."**


**r: "A compra será realizada."**


**A proposição composta original pode ser definida pela condicional p→~r:**


**p→~r: "Se [o preço está elevado], então [a compra não será realizada]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(p→~r) ≡ p∧~(~r)**


**A dupla negação de r corresponde à proposição original. Logo, temos:**


**~(p→~r) ≡ p∧r**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


112


216



<!-- Página 113 -->

Logo, a negação pode ser descrita por:


**p∧r: "[O preço está elevado] e [a compra será realizada]."**


**Gabarito: CERTO.**


**(CEBRASPE/PC PB/2022) Assinale a opção que apresenta uma proposição que seja logicamente**


**equivalente à negação da seguinte proposição: “Se João participar do concurso e discursar, ele será**


**premiado”.**


a) “Se João não participar do concurso e não discursar, ele não será premiado”.


b) “Se João não participar do concurso e não discursar, ele será premiado”.


c) “João participará do concurso e discursará, mas ele não será premiado”.


d) “João não será premiado, não participará do concurso ou não discursará”.


e) “João participará do concurso, discursará e será premiado”.


**Comentários:**


Sejam as proposições simples:


**c: "João participa do concurso."**


**d: "João discursa."**


**p: "João será premiado."**


**A proposição composta original pode ser definida pela condicional (c∧d)→p:**


**(c∧d)→p: “Se [(João participar do concurso) e ((João) discursar)], (então) [ele será premiado].”**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~[(c∧d)→p] ≡ (c∧d)∧~p**


Logo, a negação requerida pode ser descrita por:


**(c∧d)∧~p: "[(João participará do concurso) e ((João) discursará)], e [ele (João) não será premiado]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


113


216



<!-- Página 114 -->

**Para chegarmos ao gabarito da questão, devemos substituir a segunda conjunção "e" por "mas". Ficamos**


com:


**(c∧d)∧~p: "[(João participará do concurso) e ((João) discursará)], mas [ele (João) não será premiado]."**


**Gabarito: Letra C.**


**(CEBRASPE/TC-DF/2021) Considerando que P e Q sejam, respectivamente, as proposições “Ausência**


**de evidência de um crime não é evidência da ausência do crime.” e “Se não há evidência, não há crime.”,**


**julgue a seguir.**


**A negação da proposição Q pode ser corretamente expressa por “Não há evidência, mas há crime.”.**


**Comentários:**


Sejam as proposições simples:


**e: "Há evidência."**


**c: "Há crime."**


**A proposição composta Q pode ser definida pela condicional ~e→~c:**


**~e→~c: "Se [não há evidência], então [não há crime]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(~e→~c) ≡ ~e ∧~(~c)**


**A dupla negação de c corresponde à proposição original. Logo, temos:**


**~(~e→~c) ≡ ~e ∧c**


Logo, a negação pode ser descrita por:


**~e ∧c: "[Não há evidência] e [há crime]."**


**Sabemos que a conjunção “e” pode ser representada pela palavra “mas”. Logo, a negação da condicional**


em questão também pode ser descrita por:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


114


216



<!-- Página 115 -->

**~e ∧c: "[Não há evidência] mas [há crime]."**


**Gabarito: CERTO.**


**(CEBRASPE/SEFAZ-AL/2020) A negação da proposição “Os servidores públicos que atuam nesse setor**


**padecem e os beneficiários dos serviços prestados por esse setor padecem.” é corretamente expressa**


**por “Os servidores públicos que atuam nesse setor não padecem e os beneficiários dos serviços**


**prestados por esse setor não padecem.”**


**Comentários:**


Sejam as proposições simples:


**s: "Os servidores públicos que atuam nesse setor padecem."**


**b: "Os beneficiários dos serviços prestados por esse setor padecem."**


**A proposição original pode ser escrita pela conjunção s∧b:**


**s∧b:"[Os servidores públicos que atuam nesse setor padecem] e [os beneficiários dos serviços prestados**


**por esse setor padecem]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~ (s∧b) ≡ ~s∨~b**


Logo, a negação requerida pode ser descrita por:


**~s∨~b: “[Os servidores públicos que atuam nesse setor não padecem] ou [os beneficiários dos serviços**


**prestados por esse setor não padecem].”**


Perceba que a negação correta apresenta o conectivo "ou", não o conectivo "e", como presente na


**assertiva. O gabarito, portanto, é ERRADO.**


**Gabarito: ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


115


216



<!-- Página 116 -->

**(CEBRASPE/COGE-CE/2019) P1: Se os recursos foram aplicados em finalidade diversa da prevista ou se**


**a obra foi superfaturada, então a prestação de contas da prefeitura não foi aprovada.**


**Assinale a opção correspondente à proposição equivalente à negação da proposição P1.**


a) “Os recursos foram aplicados em finalidade diversa da prevista ou a obra foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


b) “Os recursos foram aplicados em finalidade diversa da prevista e a obra foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


c) “Os recursos não foram aplicados em finalidade diversa da prevista e a obra não foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


d) “Se os recursos não foram aplicados em finalidade diversa da prevista e a obra não foi superfaturada,


então a prestação de contas da prefeitura foi aprovada”.


e) “Se a prestação de contas da prefeitura foi aprovada, então os recursos não foram aplicados em


finalidade diversa da prevista e a obra não foi superfaturada”.


**Comentários:**


Sejam as proposições simples:


**a: "Os recursos foram aplicados em finalidade diversa da prevista."**


**s: "A obra foi superfaturada."**


**p: "A prestação de contas da prefeitura não foi aprovada."**


**A proposição P1 pode ser descrita por (a∨s)→p:**


**(a∨s)→p: "Se [(os recursos foram aplicados em finalidade diversa da prevista) ou (se a obra foi**


**superfaturada)], então [a prestação de contas da prefeitura não foi aprovada]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~[(a∨s)→p] ≡ (a∨s)∧~p**


**Utilizando o conectivo "mas" para representar a conjunção, temos:**


**(a∨s)∧~p: “[(Os recursos foram aplicados em finalidade diversa da prevista) ou (a obra foi superfaturada)],**


**mas [a prestação de contas da prefeitura foi aprovada]”.**


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


116


216



<!-- Página 117 -->

**(CEBRASPE/SEFAZ-RS/2018) A negação da proposição “O IPTU, eu pago parcelado; o IPVA, eu pago**


**em parcela única” pode ser escrita como**


a) “Eu pago o IPTU em parcela única ou pago o IPVA parcelado”.


b) “Eu não pago o IPTU parcelado e não pago o IPVA em parcela única”.


c) “Eu não pago o IPTU parcelado e pago o IPVA parcelado”.


d) “Eu não pago o IPTU parcelado ou não pago o IPVA em parcela única”.


e) “Eu pago o IPTU em parcela única e pago o IPVA parcelado”.


**Comentários:**


Sejam as proposições simples:


**u: "O IPTU, eu pago parcelado."**


**a: "O IPVA, eu pago em parcela única.”**


**A proposição original da questão se trata da conjunção u∧a, pois significa o seguinte:**


**u∧a: "[O IPTU, eu pago parcelado] e [o IPVA, eu pago em parcela única]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(u∧a) ≡ ~u∨~a**


Logo, a negação requerida pode ser descrita por:


**"[O IPTU eu não pago parcelado] ou [o IPVA eu não pago em parcela única]."**


**Esse resultado corresponde a alternativa D, que apresenta uma reescrita das proposições simples sem**


alteração de sentido.


**Gabarito: Letra D.**


**(CEBRASPE/PC MA/2018) A qualidade da educação dos jovens sobe ou a sensação de segurança da**


**sociedade diminui.**


**Assinale a opção que apresenta uma proposição que constitui uma negação da proposição.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


117


216



<!-- Página 118 -->

a) A qualidade da educação dos jovens não sobe e a sensação de segurança da sociedade não diminui.


b) A qualidade da educação dos jovens desce ou a sensação de segurança da sociedade aumenta.


c) A qualidade da educação dos jovens não sobe ou a sensação de segurança da sociedade não diminui.


d) A qualidade da educação dos jovens sobe e a sensação de segurança da sociedade diminui.


e) A qualidade da educação dos jovens diminui ou a sensação de segurança da sociedade sobe.


**Comentário:**


Sejam as proposições simples:


**q: "A qualidade da educação dos jovens sobe."**


**s: "A sensação de segurança da sociedade diminui."**


A proposição composta do enunciado é dada por:


**q∨s: "[A qualidade da educação dos jovens sobe] ou [a sensação de segurança da sociedade diminui]."**


**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar**


essa equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva;**


**• Troca-se a disjunção inclusiva (∨) pela conjunção (∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~q∧~s: "[A qualidade da educação dos jovens não sobe] e [a sensação de segurança da sociedade não**


**diminui]."**


**O gabarito, portanto, é a alternativa A.**


**Observação: a palavra "desce" não é a negação de "sobe", bem como a palavra "aumenta" não é a negação**


de "diminui".


**Gabarito: Letra A.**


**(CEBRASPE/EBSERH/2018) A respeito de lógica proposicional, julgue o item que se segue.**


**A negação da proposição “Se o fogo for desencadeado por curto-circuito no sistema elétrico, será**


**recomendável iniciar o combate às chamas com extintor à base de espuma.” é equivalente à proposição**


**“O fogo foi desencadeado por curto-circuito no sistema elétrico e não será recomendável iniciar o**


**combate às chamas com extintor à base de espuma.”**


**Comentários:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


118


216



<!-- Página 119 -->

Sejam as proposições simples:


**f: "O fogo é desencadeado por curto-circuito no sistema elétrico."**


**r: "Será recomendável iniciar o combate às chamas com extintor à base de espuma."**


**A proposição original cuja negação se quer obter pode ser descrita por f→r:**


**f→r: “Se [o fogo for desencadeado por curto-circuito no sistema elétrico], [será recomendável iniciar o**


**combate às chamas com extintor à base de espuma].”**


**A questão quer uma equivalência da negação da proposição original, ou seja, quer uma expressão**


**equivalente a ~(f→r).**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~ (f→r) ≡ f∧~r**


Logo, a negação pode ser descrita por:


**f∧~r: "[O fogo é desencadeado por curto-circuito no sistema elétrico] e [não será recomendável iniciar o**


**combate às chamas com extintor à base de espuma].**


**Gabarito: CERTO.**


**(CEBRASPE/ANVISA/2016) Julgue o seguinte item, relativo a raciocínio lógico, a princípios de**


**contagem e probabilidade e a operações com conjuntos.**


**A sentença "Se João tem problemas cardíacos, então ele toma remédios que controlam a pressão." pode**


**ser corretamente negada pela sentença "João tem problemas cardíacos e ele não toma remédios que**


**controlam a pressão".**


**Comentários:**


Sejam as proposições simples:


**p: "João tem problemas cardíacos."**


**r: "João toma remédios que controlam a pressão."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


119


216



<!-- Página 120 -->

**A proposição composta original pode ser definida pela condicional p→r:**


**p→r: "Se [João tem problemas cardíacos], então [ele toma remédios que controlam a pressão]."**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(p→r) ≡ p∧~r**


Logo, a negação pode ser descrita por:


**p∧~r: "[João tem problemas cardíacos] e [não toma remédios que controlam a pressão]."**


**Gabarito: CERTO.**


**(CEBRASPE/MPOG/2015) Considerando a proposição P: “Se João se esforçar o bastante, então João**


**conseguirá o que desejar”, julgue o item a seguir.**


**A negação da proposição P pode ser corretamente expressa por “João não se esforçou o bastante, mas,**


**mesmo assim, conseguiu o que desejava”.**


**Comentários:**


Sejam as proposições simples:


**e: "João se esforçou bastante."**


**d: "João conseguiu o que desejava."**


**A proposição composta original pode ser definida pela condicional e→d:**


**e→d: “Se [João se esforçar o bastante], então [João conseguirá o que desejar].”**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


120


216



<!-- Página 121 -->

**~(e→d) ≡ e∧~d**


Logo, a negação pode ser descrita por:


**e∧~d: “[João se esforçou o bastante] e [não conseguiu o que desejava]”.**


**A negação apresentada está errada, pois corresponde a ~e∧d. Observe que a expressão "mas, mesmo**


assim" corresponde à conjunção "e".


**~e∧d: "[João não se esforçou o bastante], mas, mesmo assim, [conseguiu o que desejava]."**


**Gabarito: ERRADO.**


**(CEBRASPE/MEC/2014) A negação da proposição “O candidato é pós-graduado ou sabe falar inglês”**


**pode ser corretamente expressa por “O candidato não é pós-graduado nem sabe falar inglês”.**


**Comentários:**


Sejam as proposições simples:


**p: " O candidato é pós-graduado."**


**i: "O candidato sabe falar inglês."**


**A proposição composta original pode ser descrita por p∨i:**


**p∨i: "[O candidato é pós-graduado] ou [sabe falar inglês]."**


**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar**


essa equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva;**


**• Troca-se a disjunção inclusiva (∨) pela conjunção (∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~(p∨i) ≡ ~p∧~i**


Logo, a negação pode ser descrita por:


**~p ∧ ~i: "[O candidato não é pós-graduado] e [o candidato não sabe falar inglês]."**


**A equivalência sugerida pelo enunciado expressa a mesma frase anterior substituindo o conectivo "e" e a**


**negação "não" pela palavra "nem".**


**~p∧~i: "[O candidato não é pós-graduado] [nem sabe falar inglês]."**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


121


216



<!-- Página 122 -->

**(CEBRASPE/MDIC/2014) A negação da proposição “A Brasil Central é uma das ruas mais**


**movimentadas do centro da cidade e lá o preço dos aluguéis é alto” está corretamente expressa por “A**


**Brasil Central não é uma das ruas mais movimentadas do centro da cidade ou lá o preço dos aluguéis não**


**é alto”.**


**Comentários:**


Sejam as proposições simples:


**m: "A Brasil Central é uma das ruas mais movimentadas do centro da cidade."**


**p: "Lá (na Brasil Central) o preço dos aluguéis é alto."**


**A proposição original pode ser descrita por m∧p:**


**m∧p:“[A Brasil Central é uma das ruas mais movimentadas do centro da cidade] e [lá o preço dos aluguéis**


**é alto].”**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(m∧p) ≡ ~m∨~p**


Logo, a negação requerida pode ser descrita por:


**~m∨~p: “[A Brasil Central não é uma das ruas mais movimentadas do centro da cidade] ou [lá o preço dos**


**aluguéis não é alto]”.**


**Gabarito: CERTO.**


**(CEBRASPE/TRE MS/2013) A negação da proposição “Crescer além de certo porte é um ótimo negócio**


**para empresários, mas um mau negócio para o mundo” é equivalente a**


a) Crescer além de certo porte não é um ótimo negócio para empresários ou não é um mau negócio para o


mundo.


b) Não crescer além de certo porte é um ótimo negócio para empresários, mas um mau negócio para o


mundo.


c) Não crescer além de certo porte não é um ótimo negócio para empresários, mas um mau negócio para o


mundo.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


122


216



<!-- Página 123 -->

d) Não crescer além de certo porte não é um ótimo negócio para empresários, nem um mau negócio para o


mundo.


e) Crescer além de certo porte não é um ótimo negócio para empresários, nem um mau negócio para o


mundo.


**Comentário:**


Sejam as proposições simples:


**e: "Crescer além de certo porte é um ótimo negócio para empresários."**


**m: "Crescer além de certo porte é um mau negócio para o mundo."**


**Observe que na proposição original o conectivo "mas" corresponde a uma conjunção "e". Isso significa que**


**a proposição original pode ser descrita por e∧m:**


**e∧m: "[Crescer além de certo porte é um ótimo negócio para empresários], mas [um mau negócio para o**


**mundo]."**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~(e∧m) ≡ ~e∨~m**


Logo, a negação requerida pode ser descrita por:


**~e∨~m: "[Crescer além de certo porte não é um ótimo negócio para empresário] ou [não é um mau**


**negócio para o mundo]."**


**Gabarito: Letra A.**


**(CEBRASPE/SERPRO/2013) A negação da proposição “O síndico troca de carro ou reforma seu**


**apartamento” pode ser corretamente expressa por “O síndico não troca de carro nem reforma seu**


**apartamento”.**


**Comentários:**


Sejam as proposições simples:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


123


216



<!-- Página 124 -->

**c: "O síndico troca de carro"**


**a: "O síndico reforma seu apartamento"**


**A proposição original pode ser descrita por c∨a:**


**c∨a: “[O síndico troca de carro] ou [reforma seu apartamento].”**


**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar**


essa equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva;**


**• Troca-se a disjunção inclusiva (∨) pela conjunção (∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~(c∨a) ≡ ~c∧~a**


Logo, a negação requerida pode ser descrita por:


**~c∧~a: "[O síndico não troca de carro] e [não reforma seu apartamento]."**


**A equivalência sugerida pelo enunciado expressa a mesma frase anterior substituindo o conectivo "e" e a**


**negação "não" pela palavra "nem".**


**~c∧~a: "[O síndico não troca de carro] [nem reforma seu apartamento]."**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


124


216



<!-- Página 125 -->

### Questões com mais de um item


**Texto para as próximas questões**


Suponha que seja válida a seguinte proposição P.


P: “Se em 2024 a Lei 1 for revogada ou a Lei 2 for aprovada, então Felipe se aposentará em 2025.”


Considerando que a aprovação da Lei 2 não revogue a Lei 1 e que a revogação da Lei 1 não resulte na


aprovação da Lei 2, julgue os próximos itens, relativos à proposição P.


**(CEBRASPE/CNJ/2024) Se em 2024 a Lei 1 for revogada, mas a Lei 2 não for aprovada, então Felipe**


**não se aposentará em 2025.**


**(CEBRASPE/CNJ/2024) Se em 2025 Felipe se aposentar, então é correto afirmar que em 2024 a Lei 1**


**foi revogada ou a Lei 2, aprovada.**


**Comentários:**


Sejam as proposições simples:


**r: "Em 2024 a Lei 1 foi revogada."**


**a: " Em 2024 a Lei 2 foi aprovada."**


**f: "Felipe se aposentará em 2025."**


**Observação: Ao pedir para considerarmos que "a aprovação da Lei 2 não revogue a Lei 1 e que a revogação**


**da Lei 1 não resulte na aprovação da Lei 2", a questão basicamente nos diz que as proposições r e a não**


**interferem uma na outra. Se a for verdadeiro (Lei 2 aprovada), por exemplo, isso não significa que**


**necessariamente que r é verdadeiro (Lei 1 revogada).**


**Note que a proposição original P corresponde a r∨a→f:**


**r∨a→f: "Se [(em 2024 a Lei 1 for revogada) ou (a Lei 2 for aprovada)], então [Felipe se aposentará em**


**2025]."**


**Sabemos que a proposição r∨a→f é verdadeira. Observe que, partindo-se exclusivamente dessa**


**proposição composta, só podemos concluir uma equivalência dessa proposição. Em outras palavras,**


partindo-se somente do fato de que uma proposição composta é verdadeira, só podemos concluir que é


verdadeiro algo que é equivalente à proposição composta original.


Note que, nos itens da questão, temos apenas condicionais como possíveis equivalências. Devemos,


**portanto, utilizar a equivalência contrapositiva, pois ela é a única equivalência que transforma uma**


condicional em outra condicional.


**Genericamente, a equivalência contrapositiva é descrita por p→q ≡ ~q→~p. Para aplicá-la, devemos**


realizar o seguinte procedimento:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


125


216



<!-- Página 126 -->

**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**r∨a→f ≡ ~f→~(r∨a)**


**Observe que ~(r∨a) é a negação da disjunção inclusiva r∨a. Desenvolvendo por De Morgan, obtemos**


**~r∧~a. Ficamos com:**


**r∨a→f ≡ ~f→(~r∧~a)**


**Logo, partindo-se da proposição original, podemos concluir ~f→(~r∧~a):**


**~f→(~r∧~a): "Se [em 2025 Felipe não se aposentar], então [(em 2024 a Lei 1 não foi revogada) e ((em**


**2024) a Lei 2 não foi aprovada)]."**


Com base nisso, vamos verificar os itens da questão.


**Questão 45**


**Esse item sugere como possível equivalência a condicional (r∧~a)→~f:**


**(r∧~a)→~f: "Se [(em 2024 a Lei 1 for revogada), mas (a Lei 2 não for aprovada)], então [Felipe não se**


**aposentará em 2025]."**


**Observe que essa condicional não é equivalente a r∨a→f. O gabarito, portanto, é ERRADO.**


**Questão 46**


**Esse item sugere como possível equivalência a condicional f→(r∨a):**


**f→(r∨a): "Se [em 2025 Felipe se aposentar], então [(é correto afirmar que) (em 2024 a Lei 1 foi revogada)**


**ou ((em 2024) a Lei 2 (foi) aprovada)]."**


**Observe que essa condicional não é equivalente a r∨a→f. O gabarito, portanto, é ERRADO.**


**Gabarito: 45 – ERRADO. 46 - ERRADO.**


**Texto para as próximas questões**


Considere as proposições P1, P2 e P3 a seguir e a conclusão C subsequente.


P1: “Se o fiador toma uma decisão que prejudica as finanças do devedor, este fica sem condições de pagar


a dívida.”


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


126


216



<!-- Página 127 -->

P2: “Se o devedor fica sem condições de pagar a dívida, o fiador é chamado a quitar o débito.”


P3: “Se o fiador é chamado a quitar o débito, suas finanças ficam prejudicadas.”


C: “Se o fiador toma uma decisão que prejudica as finanças do devedor, as finanças do fiador ficam


prejudicadas.”


Tendo como referência essas proposições e a referida conclusão, julgue o item a seguir, à luz da lógica


sentencial.


**(CEBRASPE/MP TCE-SC/2022) A proposição P3 é logicamente equivalente a “Se as finanças do fiador**


**não ficam prejudicadas, ele não é chamado a quitar o débito.”.**


**(CEBRASPE/MP TCE-SC/2022) “O fiador é chamado a quitar o débito, mas suas finanças não ficam**


**prejudicadas.” é uma maneira adequada de se negar a proposição P3.**


**Comentários:**


Sejam as proposições simples:


**q: "O fiador é chamado a quitar o débito."**


**f: "As finanças do fiador ficam prejudicadas."**


**A proposição original P3 pode ser descrita por q→f:**


**q→f: “Se [o fiador é chamado a quitar o débito], (então) [suas finanças ficam prejudicadas].”**


Vamos agora julgar os itens.


**Questão 47**


**Queremos obter uma proposição equivalente à condicional q→f. Note que a equivalência sugerida é uma**


**condicional e, portanto, devemos utilizar a equivalência contrapositiva: p→q ≡ ~q→~p. Para aplicar essa**


equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**q→f ≡ ~f→~q**


Logo, ficamos com a seguinte equivalência:


**~f→~q: “Se [as finanças do fiador não ficam prejudicadas], (então) [ele não é chamado a quitar o débito]."**


**O gabarito, portanto, é CERTO.**


**Questão 48**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


127


216



<!-- Página 128 -->

**Queremos obter a negação da condicional q→f.**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(q→f) ≡ q∧~f**


Logo, a negação pode ser descrita por:


**q∧~f: " [O fiador é chamado a quitar o débito] e [suas finanças não ficam prejudicadas]."**


Na lógica proposicional, sabemos que a conjunção, que costumeiramente é representada pelo conectivo


**"e", pode ser representada por "mas". Nesse caso, ficamos com a seguinte negação:**


**q∧~f: " [O fiador é chamado a quitar o débito], mas [suas finanças não ficam prejudicadas]."**


**O gabarito, portanto, é CERTO.**


**Gabarito: 47 - CERTO. 48 - CERTO.**


**Texto para as próximas questões**


P: “Eu aceito o risco ou perco a chance”.


Acerca da proposição P, julgue o item a seguir.


**(CEBRASPE/BNB/2022) A proposição “Se aceito o risco, perco a chance” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se perco a chance, aceito o risco” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se não aceito o risco, perco a chance” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se não perco a chance, aceito o risco” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Eu não aceito o risco e não perco a chance” é equivalente a P.**


**Comentários:**


Sejam as proposições simples:


**a: "Eu aceito o risco."**


**p: "(Eu) perco a chance."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


128


216



<!-- Página 129 -->

**A proposição original P pode ser descrita por a∨p:**


**a∨p: "[Eu aceito o risco] ou [perco a chance]."**


Note que a maioria dos itens questionam se a proposição original, que é uma disjunção inclusiva, é


equivalente a uma condicional.


**Para transformar a disjunção inclusiva em uma condicional, podemos usar a equivalência p∨q ≡~p→q. Para**


aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a disjunção inclusiva (∨) pela condicional (→); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**a∨p ≡ ~a→p**


Observe que a equivalência obtida pode ser descrita por:


**~a→p: "Se [não aceito o risco], então [perco a chance]."**


**Além disso, podemos fazer a contrapositiva da condicional que acabamos obter, utilizando a equivalência**


**p→q ≡ ~q→~p. Logo, também temos a seguinte equivalência para a proposição original:**


**a∨p ≡ ~p→~(~a)**


**A dupla negação de a corresponde à proposição original. Ficamos com:**


**a∨p ≡ ~p→a**


**Logo, outra equivalência possível para a∨p na forma condicional pode ser descrita por:**


**~p→a: "Se [não perco a chance], então [aceito o risco]."**


**Com base nessas equivalências obtidas para a∨p, dadas por ~a→p e ~p→a, vamos avaliar os itens.**


**Questão 49**


**A proposição sugerida nesse item corresponde à condicional a→p escrita na forma em que se omite o**


**"então":**


**a→p: “Se [aceito o risco], [perco a chance].”**


**Essa condicional não corresponde às condicionais ~a→p e ~p→a obtidas como equivalentes à proposição**


**original P. O gabarito, portanto, é ERRADO.**


**Questão 50**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


129


216



<!-- Página 130 -->

**A proposição sugerida nesse item corresponde à condicional p→a escrita na forma em que se omite o**


**"então":**


**p→a: “Se [perco a chance], [aceito o risco].”**


**Essa condicional não corresponde às condicionais ~a→p e ~p→a obtidas como equivalentes à proposição**


**original P. O gabarito, portanto, é ERRADO.**


**Questão 51**


**A proposição sugerida nesse item corresponde à condicional ~a→p escrita na forma em que se omite o**


**"então":**


**~a→p: "Se [não aceito o risco], [perco a chance]."**


**Conforme já vimos, ~a→p é equivalente à proposição original P. O gabarito, portanto, é CERTO.**


**Questão 52**


**A proposição sugerida nesse item corresponde à condicional ~p→a escrita na forma em que se omite o**


**"então":**


**~p→a: "Se [não perco a chance], [aceito o risco]."**


**Conforme já vimos, ~p→a é equivalente à proposição original P. O gabarito, portanto, é CERTO.**


**Questão 53**


**A proposição sugerida nesse item corresponde à conjunção ~a∧~p:**


**~a∧~p: "[Eu não aceito o risco] e [não perco a chance]."**


**Note que a proposição original é a disjunção inclusiva a∨p, e a equivalência sugerida é uma conjunção.**


**Como não existe equivalência entre disjunção inclusiva e conjunção, o gabarito desse item é ERRADO.**


**Cumpre destacar que ~a∧~p é a negação de a∨p, obtida por De Morgan: ~(a∨p) ≡ ~a∧~p.**


**Gabarito: 49 - ERRADO. 50 - ERRADO. 51 - CERTO. 52 - CERTO. 53 - ERRADO.**


**Texto para as próximas questões**


Considere as proposições lógicas P e Q, a seguir, a respeito de um condômino chamado Marcos.


P: “Se Marcos figura no quadro de associados e está com os pagamentos em dia, então ele tem direito a


receber os benefícios providos pela associação de moradores de seu condomínio.”∙


Q: “Marcos não figura no quadro de associados, mas ele está com os pagamentos em dia.”


Tendo como referência essas proposições, julgue os itens a seguir.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


130


216



<!-- Página 131 -->

**(CEBRASPE/SEFAZ AL/2021) Considerando-se verdadeira a proposição P, é correto concluir que, se**


**Marcos não tem direito a receber os benefícios providos pela associação de moradores de seu**


**condomínio, então, necessariamente, ele não figura no quadro de associados nem está com os**


**pagamentos em dia.**


**(CEBRASPE/SEFAZ AL/2021) A proposição P é equivalente à proposição “Se Marcos não figura no**


**quadro de associados ou não está com os pagamentos em dia, então ele não tem direito a receber os**


**benefícios providos pela associação de moradores de seu condomínio.”.**


**(CEBRASPE/SEFAZ AL/2021) A proposição P é equivalente à proposição “Se Marcos tem direito a**


**receber os benefícios providos pela associação de moradores de seu condomínio, então ele figura no**


**quadro de associados e está com os pagamentos em dia.”.**


**(CEBRASPE/SEFAZ AL/2021) A proposição Q é uma negação da proposição “Se Marcos está com os**


**pagamentos em dia, então ele figura no quadro de associados.”.**


**Comentários:**


Considere as seguintes proposições simples:


**a: “Marcos figura no quadro de associados.”**


**d: “Marcos está com os pagamentos em dia.”**


**b: “Marcos tem direito a receber os benefícios providos pela associação de moradores de seu condomínio.”**


**Note que a proposição composta P pode ser descrita por a∧d→b.**


**a∧d→b: “Se [(Marcos figura no quadro de associados) e (está com os pagamentos em dia)], então [ele tem**


**direito a receber os benefícios providos pela associação de moradores de seu condomínio].”**


**Além disso, a proposição composta Q é uma conjunção representada pela palavra “mas”, podendo ser**


**descrita por ~a∧d.**


**~a∧d: “[Marcos não figura no quadro de associados], mas [ele está com os pagamentos em dia].”**


Feitas essas observações, vamos avaliar os itens da questão.


**Questão 54**


**Sabemos que a proposição composta P pode ser descrita por a∧d→b.**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


131


216



<!-- Página 132 -->

Para o caso em questão, temos:


**a∧d→b ≡ ~b→~(a∧d)**


**~(a∧d) pode ser desenvolvida por De Morgan, correspondendo a (~a∨~d). Ficamos com:**


**a∧d→b ≡ ~b→(~a∨~d)**


**Logo, considerando verdadeira a proposição P, é correto afirmar que:**


**~b→(~a∨~d): “Se [Marcos não tem direito a receber os benefícios providos pela associação de moradores**


**de seu condomínio], então [(ele não figura no quadro de associados) ou (não está com os pagamentos em**


**dia)].”**


**Veja que o item da questão traz como equivalente à proposição P a seguinte proposição composta:**


**[Marcos não tem direito a receber os benefícios providos pela associação de moradores de seu**


**condomínio], então, necessariamente, [(ele não figura no quadro de associados) (nem está com os**


**pagamentos em dia)]**


**No item, temos uma condicional em que o consequente apresenta uma conjunção, pois “nem”**


**corresponde a “e não”. Veja que essa condicional apresentada no item corresponde a ~b→(~a∧~d), que**


**é diferente da proposição equivalente ~b→(~a∨~d).**


**~b→(~a∧~d): “Se [Marcos não tem direito a receber os benefícios providos pela associação de moradores**


**de seu condomínio], então [(ele não figura no quadro de associados) e (não está com os pagamentos em**


**dia)].”**


**O gabarito, portanto, é ERRADO.**


**Questão 55**


**Sabemos que a proposição composta P pode ser descrita por a∧d→b.**


**Note que o item apresenta como supostamente equivalente a P a proposição composta ~a∨~d→~b:**


**~a∨~d→~b: “Se [(Marcos não figura no quadro de associados) ou (não está com os pagamentos em dia)],**


**então [ele não tem direito a receber os benefícios providos pela associação de moradores de seu**


**condomínio].”**


**Veja que ~a∨~d→~b não é equivalente a a∧d→b, pois nesse caso negou-se o antecedente e o**


consequente sem invertê-los de posição. A equivalência seria corretamente executada se fosse utilizada a


**contrapositiva, em que:**


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**O gabarito, portanto, é ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


132


216



<!-- Página 133 -->

**Questão 56**


**Sabemos que a proposição composta P pode ser descrita por a∧d→b.**


**Note que o item apresenta como equivalente a P a seguinte proposição composta b→a∧d:**


**b→a∧d: “Se [Marcos tem direito a receber os benefícios providos pela associação de moradores de seu**


**condomínio], então [(ele figura no quadro de associados) e (está com os pagamentos em dia).”**


**Veja que b→a∧d não é equivalente a a∧d→b, pois nesse caso inverteu-se o antecedente e o consequente**


de posição sem negar ambas as parcelas. A equivalência seria corretamente executada se fosse utilizada a


**contrapositiva, em que:**


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**O gabarito, portanto, é ERRADO.**


**Questão 57**


**Sabemos que a proposição composta Q pode ser descrita por ~a∧d. O item apresenta uma condicional**


**como correspondente à negação de Q. Para transformar a negação de uma conjunção para a condicional,**


podemos utilizar a seguinte equivalência:


**~(p∧q) ≡ p→~q**


Para realizar essa equivalência, note que:


**• O primeiro termo da condicional é o primeiro termo da conjunção a ser negada;**


**• O segundo termo da condicional é a negação do segundo termo da conjunção.**


**Para o caso em questão, temos que a negação de ~a∧d, dada por ~(~a∧d), é:**


**~(~a∧d) ≡ ~a→~d**


**Logo, a negação da proposição composta Q pode ser descrita por:**


**~a→~d: “Se [Marcos não figura no quadro de associados], então [Marcos não está com os pagamentos**


**em dia].**


**Aplicando a equivalência contrapositiva em ~a→~d, obtemos d→a, que é a equivalência apresentada no**


item:


**d→a: “Se [Marcos está com os pagamentos em dia], então [ele figura no quadro de associados]”.**


**O gabarito, portanto, é CERTO.**


**Gabarito: 54 - ERRADO. 55 - ERRADO. 56 - ERRADO. 57 - CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


133


216



<!-- Página 134 -->

**Texto para as próximas questões**


P1: Se a fiscalização foi deficiente, as falhas construtivas não foram corrigidas.


P2: Se as falhas construtivas foram corrigidas, os mutuários não tiveram prejuízos.


P3: A fiscalização foi deficiente.


C: Os mutuários tiveram prejuízos.


Considerando um argumento formado pelas proposições precedentes, em que C é a conclusão, e P1 a P3


são as premissas, julgue os itens a seguir.


**(CEBRASPE/PF/2021) A proposição P1 é equivalente a “Não é verdade que a fiscalização foi deficiente**


**e que as falhas construtivas foram corrigidas”.**


**(CEBRASPE/PF/2021) Uma negação correta da proposição P1 pode ser expressa por: “Se a fiscalização**


**não foi deficiente, as falhas construtivas foram corrigidas”.**


**(CEBRASPE/PF/2021) A proposição P2 é equivalente a “Se as falhas construtivas não foram corrigidas,**


**os mutuários tiveram prejuízos”.**


**Comentários:**


Considere as seguintes proposições simples:


**d: “A fiscalização foi deficiente.”**


**c: “As falhas construtivas foram corrigidas.”**


**p: “Os mutuários tiveram prejuízos.”**


**Note que a proposição P1 corresponde à condicional d→~c escrita na forma em que se omite o “então”:**


**d→~c: “Se [a fiscalização foi deficiente], [as falhas construtivas não foram corrigidas].”**


**Além disso, a proposição P2 corresponde à condicional c→~p escrita na forma em que se omite o “então”:**


**c→~p: “Se [as falhas construtivas foram corrigidas], [os mutuários não tiveram prejuízos].”**


Feitas essas observações, vamos avaliar os itens da questão.


**Questão 58**


**Note que o item apresenta a proposição ~(d∧c) como equivalente à proposição P1.**


**~(d∧c): Não é verdade que [(a fiscalização foi deficiente) e (que as falhas construtivas foram corrigidas)]**


Para transformar a negação de uma conjunção para a condicional, podemos utilizar a seguinte


equivalência:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


134


216



<!-- Página 135 -->

**~(p∧q) ≡ p→~q**


Para realizar essa equivalência, note que:


**• O primeiro termo da condicional é o primeiro termo da conjunção a ser negada;**


**• O segundo termo da condicional é a negação do segundo termo da conjunção.**


**Para o caso em questão, temos que a negação de d∧c, dada por ~(d∧c), é:**


**~(d∧c) ≡ d→~c**


**Logo, a proposição composta apresentada no item, dada por ~(d∧c), é equivalente a P1, que é dada por**


**d→~c.**


**O gabarito, portanto, é CERTO.**


**Questão 59**


**Note que o item apresenta a proposição ~d→c como se fosse a negação da proposição P1.**


**~d→c: “Se [a fiscalização não foi deficiente], [as falhas construtivas foram corrigidas].”**


**Já vimos que P1 é dada por d→~c. Observe, então, que a assertiva simplesmente negou ambas as**


**parcelas da condicional original.**


**Sabemos que, na verdade, a negação de uma condicional é uma conjunção, expressa pela seguinte**


**equivalência: p→q ≡ p∧~q. Para o caso em questão, a negação de P1 é dada por:**


**~(d→~c) ≡ d∧~(~c)**


**A dupla negação em c corresponde à proposição original, de modo que a negação de P1 é dada por:**


**~(d→~c) ≡ d∧c**


Logo, a negação correta é:


**d∧c: “(A fiscalização foi deficiente) e (as falhas construtivas foram corrigidas)”**


**O gabarito, portanto, é ERRADO.**


**Questão 60**


**Vimos que P2 é dada por c→~p.**


**Note que o item apresenta a proposição ~c→p como se fosse equivalente à proposição P2.**


**~c→p: ”Se [as falhas construtivas não foram corrigidas], [os mutuários tiveram prejuízos].”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


135


216



<!-- Página 136 -->

**Veja que ~c→p não é equivalente a c→~p, pois nesse caso negou-se o antecedente e o consequente sem**


**invertê-los de posição. A equivalência seria corretamente executada se fosse utilizada a contrapositiva, em**


que:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**O gabarito, portanto, é ERRADO.**


**Gabarito: 58 - CERTO. 59 - ERRADO. 60 - ERRADO.**


**Texto para as próximas questões**


Julgue os seguintes itens, considerando a proposição P: “Se o responsável pela indicação fizer sua parte e


seus aliados trabalharem duro, vencerão.”.


**(CEBRASPE/MJSP/2021) A proposição P é equivalente a “Se não vencermos, o responsável pela**


**indicação não terá feito sua parte ou seus aliados não terão trabalhado duro.”.**


**(CEBRASPE/MJSP/2021) A negação da proposição P pode ser expressa por “Se o responsável pela**


**indicação não fizer sua parte ou seus aliados não trabalharem duro, não vencerão.”.**


**Comentários:**


Considere as seguintes proposições simples:


**f: “O responsável pela indicação faz sua parte.”**


**d: “Os aliados (do responsável pela indicação) trabalharam duro.”**


**v: “(Eles) vencerão.”**


**Note que a proposição P pode ser descrita pela condicional f∧a→v na forma em que se omite o “então”.**


**f∧a→v: “Se [(o responsável pela indicação fizer sua parte) e (seus aliados trabalharem duro)], [vencerão].”**


Feitas essas observações, vamos avaliar os itens da questão.


**Questão 61**


**Note que o item apresenta a proposição ~v→(~f ∨~a) como equivalente à proposição P.**


**~v→(~f ∨~a): “Se [não vencermos], [(o responsável pela indicação não terá feito sua parte) ou (seus**


**aliados não terão trabalhado duro)].”**


**Sabemos que equivalência fundamental envolvendo o conectivo condicional é a contrapositiva:**


**p→q ≡ ~q→~p. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


136


216



<!-- Página 137 -->

**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**Para o caso em questão, temos que a proposição f∧a→v é equivalente a:**


**f∧a→v ≡ ~v→~(f∧a)**


**~(f∧a) pode ser desenvolvida por De Morgan, correspondendo a (~f ∨~a). Ficamos com:**


**f∧a→v ≡ ~v→(~f ∨~a)**


**Logo, a proposição P, dada por f∧a→v, de fato é equivalente à proposição sugerida na assertiva, dada por**


**~v→(~f ∨~a). O gabarito, portanto, é CERTO.**


**Questão 62**


**Note que o item apresenta a proposição (~f ∨~a)→~v como sendo a negação de P.**


**(~f ∨~a)→~v: Se [(o responsável pela indicação não fizer sua parte) ou (seus aliados não trabalharem**


**duro)], [não vencerão].”**


**Já vimos que P é dada por f∧a→v. Observe que a assertiva simplesmente negou ambas as parcelas da**


**condicional original, sendo a negação do antecedente ~(f∧a) realizada por De Morgan, correspondendo a**


**(~f ∨~a).**


**Sabemos que, na verdade, a negação de uma condicional é uma conjunção, expressa pela seguinte**


**equivalência: p→q ≡ p∧~q. Para o caso em questão, a negação de P é dada por:**


**~(f∧a→v) ≡ (f∧a)∧~v**


Logo, a negação correta é:


**(f∧a)∧~v: “(O responsável pela indicação faz sua parte) e (seus aliados trabalharam duro) e (não**


**vencerão)”**


**O gabarito, portanto, é ERRADO.**


**Gabarito: 61 - CERTO. 62 - ERRADO.**


**Texto para as próximas questões**


Considerando a proposição P: “Se o servidor gosta do que faz, então o cidadão-cliente fica satisfeito”,


julgue os itens a seguir.


**(CEBRASPE/SEFAZ DF/2020) A proposição P é logicamente equivalente à seguinte proposição: “Se o**


**cidadão-cliente não fica satisfeito, então o servidor não gosta do que faz”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


137


216



<!-- Página 138 -->

**(CEBRASPE/SEFAZ DF/2020) A proposição “O servidor não gosta do que faz, ou o cidadão-cliente não**


**fica satisfeito” é uma maneira correta de negar a proposição P.**


**Comentários:**


Sejam as proposições simples:


**g: "O servidor gosta do que faz."**


**s: " O cidadão-cliente fica satisfeito."**


**A proposição composta P pode ser definida pela condicional g→s:**


**g→s:"Se [o servidor gosta do que faz], então [o cidadão-cliente fica satisfeito].”**


Vamos agora verificar as assertivas.


**Questão 63**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**g→s ≡ ~s→~g**


A proposição equivalente pode ser escrita por:


**~s→~g: " Se [o cidadão-cliente não fica satisfeito], então [o servidor não gosta do que faz]."**


**O gabarito, portanto, é CERTO.**


**Questão 64**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(g→s) ≡ g∧~s**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


138


216



<!-- Página 139 -->

Logo, a negação pode ser descrita por:


**g∧~s: "[O servidor gosta do que faz] e [o cidadão-cliente não fica satisfeito]."**


**O gabarito, portanto, é ERRADO.**


**Gabarito: 63 - CERTO. 64 - ERRADO.**


**Texto para as próximas questões**


Julgue os itens, considerando a proposição P a seguir.


P: “O bom jornalista não faz reportagem em benefício próprio nem deixa de fazer aquela que prejudique


seus interesses”.


**(CEBRASPE/PF/2018) A proposição P é logicamente equivalente à proposição: “Não é verdade que o**


**bom jornalista faça reportagem em benefício próprio ou que deixe de fazer aquela que prejudique seus**


**interesses”.**


**(CEBRASPE/PF/2018) A negação da proposição P está corretamente expressa por: “O bom jornalista**


**faz reportagem em benefício próprio e deixa de fazer aquela que não prejudique seus interesses”.**


**(CEBRASPE/PF/2018) A negação da proposição P está corretamente expressa por: “Se o bom**


**jornalista não faz reportagem em benefício próprio, então ele deixa de fazer aquela reportagem que**


**prejudica seus interesses”.**


**Comentários:**


Sejam as proposições simples:


**r: "O bom jornalista faz reportagem em benefício próprio."**


**p: "O bom jornalista deixa de fazer aquela que prejudique seus interesses."**


**Observe que "nem" corresponde a "e não". Logo, a proposição original P pode ser descrita por ~r∧~p:**


**~r∧~p: “[O bom jornalista não faz reportagem em benefício próprio] e [não deixa de fazer aquela que**


**prejudique seus interesses]”.**


Vamos agora verificar as assertivas.


**Questão 65**


**Veja que nova proposição apresentada pode ser descrita por ~(r∨p), uma vez que o termo "não é verdade**


**que" nega a proposição composta como um todo:**


**~(r∨ p): “Não é verdade que [(o bom jornalista faça reportagem em benefício próprio) ou (que deixe de**


**fazer aquela que prejudique seus interesses)]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


139


216



<!-- Página 140 -->

**Por De Morgan, conhecemos a equivalência ~(p∨q) ≡ ~p∧~q. Aplicando essa equivalência ao caso,**


observe que as duas proposições compostas são equivalentes:


**~(r∨ p) ≡~r∧~p**


**O gabarito, portanto, é CERTO.**


**Questão 66**


**A assertiva pede a negação de ~r∧~p.**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~r∧~p ≡ ~(~r)∨~(~p)**


A dupla negação corresponde à proposição original. Ficamos com:


**~r∧~p ≡ r∨p**


Logo, a negação requerida pode ser descrita por:


**r∨p: “[O bom jornalista faz reportagem em benefício próprio] ou [deixa de fazer aquela que prejudique**


**seus interesses].”**


**Perceba que a questão apresenta a negação de ~r∧~p como r∧~p ao invés de r∨p.**


**r∧~p: “[O bom jornalista faz reportagem em benefício próprio] e [deixa de fazer aquela que não**


**prejudique seus interesses].”**


**O gabarito, portanto, é ERRADO.**


**Questão 67**


**A questão pede a negação de ~r∧~p e pergunta se essa negação é uma determinada condicional. Para**


**tanto, podemos utilizar a seguinte equivalência: ~(p∧q) ≡ p→~q. Para o caso em questão, temos:**


**~((~r)∧(~p)) ≡ (~r)→~(~q)**


A dupla negação de uma proposição simples corresponde à proposição original. Logo, a negação de


**(~r) ∧ (~p) é:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


140


216



<!-- Página 141 -->

**~((~r)∧(~p)) ≡ (~r)→q**


**Em português, (~r)→q corresponde à negação apresentada pelo item:**


**(~r) → q: “Se [o bom jornalista não faz reportagem em benefício próprio], então [ele deixa de fazer aquela**


**reportagem que prejudica seus interesses].”**


**O gabarito, portanto, é CERTO.**


**Gabarito: 65 - CERTO. 66 - ERRADO. 67 - CERTO.**


**Texto para as próximas questões**


Considerando a proposição P: “Se João se esforçar o bastante, então João conseguirá o que desejar”, julgue


os itens a seguir.


**(CEBRASPE/MPOG/2015) A proposição “João não se esforça o bastante ou João conseguirá o que**


**desejar” é logicamente equivalente à proposição P.**


**(CEBRASPE/MPOG/2015) A proposição “Se João não conseguiu o que desejava, então João não se**


**esforçou o bastante” é logicamente equivalente à proposição P.**


**Comentários:**


Sejam as proposições simples:


**e: "João se esforça o bastante."**


**d: "João consegue o que deseja."**


**A proposição composta P pode ser definida pela condicional e→d:**


**e→d:"Se [João se esforçar o bastante], então [João conseguirá o que desejar].”**


Vamos agora verificar as assertivas.


**Questão 68**


**Veja que a assertiva não apresenta uma condicional como equivalente. Logo, não se deve utilizar a**


**equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


Uma outra equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte:


**p→q ≡ ~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


141


216



<!-- Página 142 -->

Para o caso em questão, temos:


**e→d ≡ ~ e∨d**


Essa proposição equivalente pode ser descrita por:


**~ e∨d: “[João não se esforça o bastante] ou [João conseguirá o que desejar].”**


**O gabarito, portanto, é CERTO.**


**Questão 69**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**e→d ≡ ~d →~e**


A proposição equivalente pode ser escrita por:


**~d→~e: " Se [João não conseguiu o que desejava], então [João não se esforçou o bastante]."**


**Gabarito: 68 - CERTO. 69 - CERTO.**


**Texto para as próximas questões**


Considere a proposição P a seguir.


P: Se não condenarmos a corrupção por ser imoral ou não a condenarmos por corroer a legitimidade da


democracia, a condenaremos por motivos econômicos.


Tendo como referência a proposição apresentada, julgue os itens seguintes.


**(CEBRASPE/TC-DF/2014) A proposição P é logicamente equivalente à proposição “Se não**


**condenarmos a corrupção por motivos econômicos, a condenaremos por ser imoral e por corroer a**


**legitimidade da democracia”.**


**(CEBRASPE/TC-DF/2014) A proposição P é logicamente equivalente à proposição “Condenaremos a**


**corrupção por ser imoral ou por corroer a legitimidade da democracia ou por motivos econômicos”.**


**Comentários:**


Sejam as proposições simples:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


142


216



<!-- Página 143 -->

**i: "Condenamos a corrupção por ser imoral"**


**d: "Condenamos a corrupção por corroer a legitimidade da democracia."**


**e: "Condenaremos a corrupção por motivos econômicos."**


**A proposição composta P é uma condicional escrita na forma na forma "Se p, q", em que se omite o**


**"então". Em linguagem proposicional, podemos descrever P por (~i ∨~d) →e.**


**(~i∨~d) →e: "Se [(não condenarmos a corrupção por ser imoral) ou (não a condenarmos por corroer a**


**legitimidade da democracia)], [a condenaremos por motivos econômicos].”**


Vamos agora verificar as assertivas.


**Questão 70**


**Observe que a questão pede uma proposição equivalente à condicional (~i ∨~d) →e e nos apresenta uma**


**nova condicional para avaliarmos. Devemos, então, utilizar a equivalência contrapositiva p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(~i ∨~d) →e ≡ ~e → ~(~i∨~d)**


Podemos aplicar De Morgan no consequente da nova condicional obtida. Ficamos com:


**~e → ~(~i) ∧~(~d)**


A dupla negação de uma proposição corresponde a proposição original. Logo:


**~e → i ∧ d**


Essa proposição equivalente obtida pode ser escrita como:


**~e → i ∧ d: “Se [não condenarmos a corrupção por motivos econômicos], [(a condenaremos por ser**


**imoral) e (por corroer a legitimidade da democracia)].”**


**O gabarito, portanto, é CERTO.**


**Questão 71**


**Observe que a questão pede uma proposição equivalente a condicional (~i ∨~d) →e e nos apresenta uma**


**disjunção inclusiva para avaliarmos. Nesse caso, vamos utilizar a equivalência p→q ≡ ~p∨q. Para aplicar**


essa equivalência, devemos realizar o seguinte procedimento:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


143


216



<!-- Página 144 -->

**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(~i ∨~d) →e ≡~(~i ∨~d)∨ e**


**Podemos ainda desenvolver ~(~i ∨~d) por De Morgan:**


**(~i ∨~d) →e ≡[~ (~i) ∧~ (~d)] ∨ e**


A dupla negação de uma proposição corresponde à proposição original. Logo:


**(~i ∨~d) →e ≡ [i ∧ d] ∨ e**


**Observe que a equivalência sugerida pelo enunciado é i ∨ d ∨ e, apresentando o conectivo "ou" no lugar do**


**conectivo "e". O gabarito, portanto, é ERRADO.**


**Gabarito: 70 - CERTO. 71 - ERRADO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


144


216



<!-- Página 145 -->

### Questões com mais de uma equivalência


**(CEBRASPE/SEFAZ AC/2024) P6: “Se houver incerteza sobre os impactos nos planos de longo prazo da**


**empresa, o investidor ficará receoso e a ação da empresa ficará volátil.”**


**Assinale a opção que corresponde a uma proposição equivalente, sob o ponto de vista lógico, à**


**proposição P6.**


a) Se o investidor ficou receoso e a ação da empresa ficou volátil, houve incerteza sobre os impactos nos


planos de longo prazo da empresa.


b) Se o investidor não ficou receoso ou a ação da empresa não ficou volátil, não houve incerteza sobre os


impactos nos planos de longo prazo.


c) Se o investidor ficou receoso ou a ação da empresa ficou volátil, houve incerteza sobre os impactos nos


planos de longo prazo da empresa.


d) Se não houver incerteza sobre os impactos nos planos de longo prazo da empresa, o investidor não


ficará receoso e a ação da empresa não ficará volátil.


e) Houve incerteza sobre os impactos nos planos de longo prazo da empresa, o investidor ficou receoso e a


ação da empresa ficou volátil.


**Comentários:**


**Sejam as proposições simples:**


**i: “Há incerteza sobre os impactos nos planos de longo prazo da empresa.”**


**r: “O investidor ficou receoso.”**


**v: “A ação da empresa é volátil.”**


**A proposição original pode ser descrita por i→(r∧v):**


**i→(r∧v): “Se [houver incerteza sobre os impactos nos planos de longo prazo da empresa], [(o investidor**


**ficará receoso) e (a ação da empresa ficará volátil)].”**


Existem duas possíveis equivalências para a condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


**Veja que nas quatro primeiras alternativas temos condicionais, e na última alternativa não temos uma**


**disjunção inclusiva “ou”. Logo, devemos utilizar a equivalência contrapositiva, que é a única equivalência**


que transforma uma condicional em outra.


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


145


216



<!-- Página 146 -->

Para o caso em questão, temos:


**i→(r∧v) ≡ ~(r∧v)→~i**


**O termo ~(r∧v) é a negação da conjunção r∧v. Desenvolvendo por De Morgan, obtemos ~r∨~v. Ficamos**


com:


**i→(r∧v) ≡ (~r∨~v)→~i**


Logo, a proposição equivalente pode ser escrita por:


**(~r∨~v)→~i: "Se [(o investidor não ficou receoso) ou (a ação da empresa não ficou volátil)], [não houve**


**incerteza sobre os impactos nos planos de longo prazo].”**


**Gabarito: Letra B.**


**(CEBRASPE/SEFAZ AC/2024) P2: “Se a demanda pelo produto vendido pela companhia sofre retração,**


**no novo equilíbrio de mercado, diminuem seu preço e sua quantidade demandada.”**


**Assinale a opção em que é apresentada uma proposição que, sob o ponto de vista lógico, expressa o**


**exato significado da proposição P2.**


a) “Se, no novo equilíbrio de mercado, diminuem o preço e a quantidade demandada do produto vendido


pela companhia, sua demanda sofre retração.”


b) “Se, no novo equilíbrio de mercado, diminui o preço ou a quantidade demandada do produto vendido


pela companhia, sua demanda sofre retração.”


c) “Se a demanda pelo produto vendido pela companhia não sofre retração, no novo equilíbrio de


mercado, não diminuem seu preço nem sua quantidade demandada.”


d) “A demanda pelo produto vendido pela companhia sofre retração e, no novo equilíbrio de mercado,


diminuem seu preço e sua quantidade demandada.”


e) “A demanda pelo produto vendido pela companhia não sofre retração ou, no novo equilíbrio de


mercado, diminuem seu preço e sua quantidade demandada.”


**Comentários:**


Sejam as proposições simples:


**r: "A demanda pelo produto vendido pela companhia sofre retração."**


**d: "No novo equilíbrio de mercado, diminuem o preço do produto."**


**q: "No novo equilíbrio de mercado, diminuem a quantidade demandada do produto."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


146


216



<!-- Página 147 -->

**Observação: note que “no novo equilíbrio de mercado” é uma circunstância que se refere tanto à**


**proposição d quanto à posição q. Essa circunstância poderia ser eliminada da questão sem prejuízo à**


resolução do problema.


**Note que a proposição P2 pode ser descrita por r→(d∨q):**


**r→(d∨q): “Se [a demanda pelo produto vendido pela companhia sofre retração], [no novo equilíbrio de**


**mercado, (diminuem seu preço) e ((diminuem) sua quantidade demandada)].”**


**As alternativas apresentam tanto condicionais (se...então; →) quanto uma disjunção inclusiva (ou; ∨)**


**como equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a**


condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**r→(d∨q) ≡ ~(d∨q)→~r**


**O termo ~(d∨q) é a negação da disjunção inclusiva d∨q. Desenvolvendo por De Morgan, obtemos ~d∧~q.**


Ficamos com:


**r→(d∨q) ≡ (~d∧~q)→~r**


A proposição equivalente pode ser descrita por:


**(~d∧~q)→~r: “Se [, no novo equilíbrio de mercado, (não diminuem o preço) e (não diminuem a**


**quantidade demandada do produto (vendido pela companhia))], então [sua demanda não sofre retração].”**


Veja que essa equivalência não está nas alternativas apresentadas.


Vamos agora utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o seguinte


procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**r→(d∨q) ≡ ~r∨(d∨q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


147


216



<!-- Página 148 -->

A proposição equivalente pode ser descrita por:


**~r∨(d∨q): “[A demanda pelo produto vendido pela companhia não sofre retração] ou, [no novo equilíbrio**


**de mercado, (diminuem seu preço) e ((diminuem) sua quantidade demandada)].”**


**Note que essa proposição equivalente está presente na alternativa E.**


**Gabarito: Letra E.**


**(CEBRASPE/FINEP/2024) Assinale a opção que é equivalente a "Se a inflação não reflete o aumento do**


**custo de vida do cidadão e os juros básicos da economia caem, a rentabilidade da renda fixa fica**


**prejudicada."**


a) Se a rentabilidade da renda fixa fica prejudicada, a inflação não reflete o aumento do custo de vida do


cidadão e os juros básicos da economia caem.


b) Quando a rentabilidade da renda fixa fica prejudicada, a inflação não reflete o aumento do custo de vida


do cidadão e os juros básicos da economia caem.


c) Se a inflação reflete o aumento do custo de vida do cidadão ou os juros básicos da economia não caem, a


rentabilidade da renda fixa não fica prejudicada.


d) A inflação reflete o aumento do custo de vida do cidadão, os juros básicos da economia não caem ou a


rentabilidade da renda fixa fica prejudicada.


e) A inflação não reflete o aumento do custo de vida do cidadão e os juros básicos da economia caem, mas


a rentabilidade da renda fixa não fica prejudicada.


**Comentários:**


Sejam as proposições simples:


**i: "A inflação reflete o aumento do custo de vida do cidadão."**


**j: "Os juros básicos da economia caem"**


**r: "A rentabilidade da renda fixa fica prejudicada"**


**A proposição do enunciado corresponde a (~i∧j)→r:**


**(~i∧j)→r: "Se [(a inflação não reflete o aumento do custo de vida do cidadão) e (os juros básicos da**


**economia caem)], (então) [a rentabilidade da renda fixa fica prejudicada]."**


**As alternativas apresentam tanto condicionais (se...então; →) quanto uma disjunção inclusiva (ou; ∨)**


**como equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a**


condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


148


216



<!-- Página 149 -->

Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(~i∧j)→r ≡ ~r→~(~i∧j)**


**A negação da conjunção (~i∧j), dada por ~(~i∧j), pode ser desenvolvida por De Morgan, obtendo-se i∨~j.**


Ficamos com:


**(~i∧j)→r ≡ ~r→(i∨~j)**


Logo, uma possível equivalência é:


**~r→(i∨~j): "Se [a rentabilidade da renda fixa não fica prejudicada], então [(a inflação reflete o aumento**


**do custo de vida do cidadão) ou (os juros básicos da economia não caem)]."**


Veja que essa equivalência não está nas alternativas apresentadas.


Vamos agora utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o seguinte


procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(~i∧j)→r ≡ ~(~i∧j)∨r**


**A negação da conjunção (~i∧j), dada por ~(~i∧j), pode ser desenvolvida por De Morgan, obtendo-se i∨~j.**


Ficamos com:


**(~i∧j)→r ≡ (i∨~j)∨r**


Logo, a proposição equivalente pode ser descrita por:


**(i∨~j)∨r: "(A inflação reflete o aumento do custo de vida do cidadão) ou (os juros básicos da economia não**


**caem) ou (a rentabilidade da renda fixa fica prejudicada)."**


**A alternativa D apresenta essa proposição omitindo o primeiro "ou". Na redação da alternativa, devemos**


**entender que temos um conectivo "ou" implícito. Esse recurso de se omitir o conectivo foi utilizado para**


**evitar a repetição excessiva do conectivo "ou".**


**(i∨~j)∨r: "(A inflação reflete o aumento do custo de vida do cidadão), (ou) (os juros básicos da economia**


**não caem) ou (a rentabilidade da renda fixa fica prejudicada)."**


**Gabarito: Letra D.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


149


216



<!-- Página 150 -->

**(CEBRASPE/Itaipu Binacional/2024) “O chefe não me falou sobre isso, mas, se eu for convidado,**


**aceitarei a tarefa.”**


**Assinale a opção que apresenta uma negação da proposição anterior.**


a) O chefe me falou sobre isso, ou serei convidado, mas não aceitarei a tarefa.


b) O chefe me falou sobre isso, mas, se eu não for convidado, não aceitarei a tarefa.


c) O chefe me falou sobre isso, mas não fui convidado ou não aceitei a tarefa.


d) O chefe me falou sobre isso, serei convidado, mas não aceitarei a tarefa.


e) O chefe me falou sobre isso ou eu não serei convidado ou não aceitarei a tarefa.


**Comentários:**


Sejam as proposições simples:


**f: "O chefe me falou sobre isso."**


**c: "Eu fui convidado."**


**a: "Aceitarei a tarefa".**


**Sabemos que o conectivo "mas" corresponde à conjunção "e". Logo, a proposição original pode ser**


**descrita por ~f∧(c→a):**


**~f∧(c→a): “[O chefe não me falou sobre isso], mas, [se (eu for convidado), (então) (aceitarei a tarefa)].”**


**Para realizar a negação de uma conjunção, usa-se a equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


**Em outras palavras, negam-se as duas proposições e troca-se o "e" pelo "ou". Para o caso em questão,**


temos:


**~[~f∧(c→a)] ≡ ~(~f)∨~(c→a)**


Note que:


**• A dupla negação de f, dada por ~(~f), corresponde à proposição f; e**


**• A negação da condicional (c→a), dada por ~(c→a), corresponde a c∧~a.**


Logo, ficamos com:


**~[~f∧(c→a)] ≡ f∨(c∧~a)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


150


216



<!-- Página 151 -->

Portanto, a negação da proposição original pode ser descrita por:


**f∨(c∧~a): "[O chefe me falou sobre isso], ou [(serei convidado), mas (não aceitarei a tarefa)]."**


**Gabarito: Letra A.**


**(CEBRASPE/CGE RJ/2024) A negação do trecho ‘se você acredita, não precisa de explicação; se você**


**não acredita, não adianta explicação’ pode ser expressa corretamente por ‘você acredita, mas precisa de**


**explicação, ou você não acredita, mas adianta explicação’.**


**Comentários:**


Sejam as proposições simples:


**𝒂𝒄: "Você acredita."**


**𝒑𝒆: "Precisa de explicação."**


**𝒂𝒆: "Adianta explicação."**


**Note que a proposição composta do enunciado pode ser descrita por (𝒂𝒄→~𝒑𝒆) ∧(~𝒂𝒄→~𝒂𝒆):**


**(𝒂𝒄→~𝒑𝒆) ∧(~𝒂𝒄→~𝒂𝒆): "[Se (você acredita), (não precisa de explicação)]; (e) [se (você não acredita),**


**(não adianta explicação)]."**


**Para negar a conjunção entre os termos (𝒂𝒄→~𝒑𝒆) e (~𝒂𝒄→~𝒂𝒆), podemos utilizar De Morgan:**


**negam-se ambas as parcelas e troca-se o "e" pelo "ou". Ficamos com:**


**~[(𝒂𝒄→~𝒑𝒆) ∧(~𝒂𝒄→~𝒂𝒆)] ≡ ~(𝒂𝒄→~𝒑𝒆)∨~(~𝒂𝒄→~𝒂𝒆)**


**Note que obtivemos a negação da condicional (𝒂𝒄→~𝒑𝒆) e a negação da condicional (~𝒂𝒄→~𝒂𝒆).**


**Para negar a condicional, utiliza-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa equivalência, devemos**


realizar o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Logo:


•


**~(𝒂𝒄→~𝒑𝒆) ≡ 𝒂𝒄∧~(~𝒑𝒆)**


•


**~(~𝒂𝒄→~𝒂𝒆) ≡ ~𝒂𝒄∧~(~𝒂𝒆)**


**A dupla negação de 𝒑𝒆 corresponde à proposição 𝒑𝒆, e a dupla negação de 𝒂𝒄 corresponde à proposição**


𝒂𝒄. Ficamos com:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


151


216



<!-- Página 152 -->

•


**~(𝒂𝒄→~𝒑𝒆) ≡ 𝒂𝒄∧𝒑𝒆**


•


**~(~𝒂𝒄→~𝒂𝒆) ≡ ~𝒂𝒄∧𝒂𝒆**


Logo, temos a seguinte negação:


**~[(𝒂𝒄→~𝒑𝒆) ∧(~𝒂𝒄→~𝒂𝒆)] ≡ (𝒂𝒄∧𝒑𝒆)∨(~𝒂𝒄∧𝒂𝒆)**


Logo, a negação procurada é:


**(𝒂𝒄∧𝒑𝒆)∨(~𝒂𝒄∧𝒂𝒆): "[(Você acredita) e (precisa de explicação)], ou [(você não acredita) e (adianta**


**explicação)]".**


**Note que o item apresenta essa negação trocando o "e" pela palavra "mas". Trata-se de outra forma**


correta de se representar a conjunção:


**(𝒂𝒄∧𝒑𝒆)∨(~𝒂𝒄∧𝒂𝒆): "[(Você acredita), mas (precisa de explicação)], ou [(você não acredita), mas**


**(adianta explicação)]".**


**Gabarito: CERTO.**


**(CEBRASPE/TCDF/2023) São logicamente equivalentes as sentenças I e II, a seguir.**


**I. “Se o governador do DF indicou o presidente do TCDF e a Câmara Legislativa indicou o corregedor,**


**então o ouvidor é apreciador de música clássica.”**


**II. “Ou o presidente do TCDF não foi indicado pelo governador ou o corregedor não foi indicado pela**


**Câmara Legislativa ou o ouvidor é apreciador de música clássica.”**


**Comentários:**


Sejam as proposições simples:


**g: "O governador do DF indicou o presidente do TCDF."**


**c: "A Câmara Legislativa indicou o corregedor."**


**o: "O ouvidor é apreciador de música clássica."**


**Note que a sentença I pode ser descrita por (g∧c)→o:**


**(g∧c)→o: "Se [(o governador do DF indicou o presidente do TCDF) e (a Câmara Legislativa indicou o**


**corregedor)], então [o ouvidor é apreciador de música clássica]."**


**Queremos identificar se essa condicional é equivalente à sentença II.**


**Veja que a sentença II não apresenta uma condicional como possível equivalente. Logo, não se deve**


**utilizar a equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


152


216



<!-- Página 153 -->

Outra equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte:


**p→q ≡ ~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(g∧c)→o ≡ ~(g∧c)∨o**


**Note que ~(g∧c) é uma negação pode ser desenvolvida por De Morgan, correspondendo a ~g∨~c.**


Ficamos com:


**(g∧c)→o ≡ ~g∨~c∨o**


Logo, a condicional original é equivalente a:


**~g∨~c∨o: "[O governador do DF não indicou o presidente do TCDF] ou [a Câmara Legislativa não indicou o**


**corregedor] ou [o ouvidor é apreciador de música clássica]."**


Observe, ainda, que:


**• "O presidente do TCDF foi indicado pelo governador" é uma proposição simples que apresenta o**


**mesmo sentido de "O governador do DF indicou o presidente do TCDF." Logo, essa proposição**


**pode ser representada pela letra g.**


**• "O corregedor foi indicado pela Câmara Legislativa" é uma proposição simples que apresenta o**


**mesmo sentido de "A Câmara Legislativa indicou o corregedor." Logo, essa proposição pode ser**


**representada pela letra c.**


Consequentemente, a equivalência da condicional original pode ser escrita assim:


**~g∨~c∨o: "[O presidente do TCDF não foi indicado pelo governador] ou [o corregedor não foi indicado**


**pela Câmara Legislativa] ou [o ouvidor é apreciador de música clássica]."**


**Note que a sentença II se assemelha muito à equivalência obtida, exceto pelo fato de haver um "ou" extra**


**no início dela:**


**"Ou [o presidente do TCDF não foi indicado pelo governador] ou [o corregedor não foi indicado pela**


**Câmara Legislativa] ou [o ouvidor é apreciador de música clássica]."**


**Apesar do "ou" extra no início da sentença, a banca CEBRASPE deu o gabarito como CERTO, indicando que**


as sentenças I e II são equivalentes.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


153


216



<!-- Página 154 -->

Entendo que o primeiro "ou" prejudica o julgamento da questão, pois poderia ser interpretado uma


**disjunção exclusiva (ou...ou) entre ~g e ~c ou entre ~c e o. Consequentemente, poderíamos entender**


**que a sentença II se trata da proposição ~g∨~c∨o ou da proposição ~g∨~c∨o, que não são equivalentes à**


**sentença I.**


**Gabarito: CERTO.**


**(CEBRASPE/PC PB/2022) Assinale a opção que apresenta uma proposição que seja logicamente**


**equivalente à seguinte proposição: “Se uma pessoa gosta de nadar e está de férias, ela vai ao clube”.**


a) “Se uma pessoa não vai ao clube, ela não gosta de nadar ou não está de férias”.


b) “Se uma pessoa não gosta de nadar e não está de férias, ela não vai ao clube”.


c) “Se uma pessoa não gosta de nadar ou não está de férias, ela não vai ao clube”.


d) “Se uma pessoa gosta de nadar, ela está de férias e vai ao clube”.


e) “Se uma pessoa vai ao clube, ela gosta de nadar e está de férias”.


**Comentários:**


Sejam as proposições simples:


**g: "A pessoa gosta de nadar."**


**f: "A pessoa está de férias."**


**c: "A pessoa vai ao clube."**


**A proposição original é uma condicional que pode ser descrita por (g∧f)→c:**


**(g∧f)→c: “Se [uma pessoa gosta de nadar e está de férias], (então) [ela vai ao clube].”**


Queremos uma proposição equivalente à condicional em questão. Como nas alternativas temos somente


**condicionais como possíveis equivalências, devemos utilizar a equivalência contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(g∧f)→c ≡ ~c→~(g∧f)**


**Note que a parcela ~(g∧f) também pode ser desenvolvida por De Morgan, e corresponde a ~g∨~f.**


Portanto, temos a seguinte equivalência:


**(g∧f)→c ≡ ~c→(~g∨~f)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


154


216



<!-- Página 155 -->

Logo, a proposição equivalente pode ser descrita por:


**~c→(~g∨~f): “Se [uma pessoa não vai ao clube], (então) [(ela não gosta de nadar) ou (não está de**


**férias)].”**


**Gabarito: Letra A.**


**(CEBRASPE/PC RO/2022) P: Se não houver uma virada nos números, nem uma situação de empate**


**técnico, não há concessão possível.**


**Assinale a opção que apresenta uma proposição logicamente equivalente à proposição P.**


a) Se há concessão possível, houve uma virada nos números ou uma situação de empate técnico.


b) Se houver uma virada nos números ou uma situação de empate técnico, há concessão possível.


c) Dado que não há concessão possível, não houve uma virada nos números, nem uma situação de empate


técnico.


d) Não há uma virada nos números, nem uma situação de empate técnico, ou não há concessão possível.


e) Não há uma virada nos números, nem uma situação de empate técnico, mas há concessão possível.


**Comentários:**


Sejam as proposições simples:


**v: "Há uma virada nos números."**


**e: "Há uma situação de empate técnico."**


**c: "Há concessão possível."**


**Sabemos que a expressão "nem" corresponde ao conetivo "e" seguido na negação "não". Logo, a**


**proposição original P pode ser descrita pela condicional (~v∧~e)→~c:**


**(~v∧~e)→~c: "Se [(não houver uma virada nos números), e (não há uma situação de empate técnico)],**


**(então) [não há concessão possível]."**


**As alternativas apresentam tanto condicionais (se...então; →) quanto uma disjunção inclusiva (ou; ∨)**


**como equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a**


condicional:


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


155


216



<!-- Página 156 -->

**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(~v∧~e)→~c ≡ ~(~c)→~(~v∧~e)**


**A dupla negação da proposição simples c corresponde à proposição original c. Além disso, podemos**


**desenvolver a negação ~(~v∧~e) por De Morgan, obtendo-se (v∨e). Logo, temos a seguinte equivalência:**


**(~v∧~e)→~c ≡ c→(v∨e)**


Portanto, temos a seguinte proposição equivalente:


**c→(v∨e): " Se [há concessão possível], (então) [(houve uma virada nos números) ou (uma situação de**


**empate técnico)]."**


**O gabarito, portanto, é letra A.**


Para fins didáticos, utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o


seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(~v∧~e)→~c ≡ ~(~v∧~e)∨~c**


**Podemos desenvolver a negação ~(~v∧~e) por De Morgan, obtendo-se (v∨e). Logo, temos a seguinte**


equivalência:


**(~v∧~e)→~c ≡ (v∨e)∨~c**


Logo, temos a seguinte possível equivalência:


**(v∨e)∨~c: "[(Há uma virada nos números) e ((há) uma situação de empate técnico)], ou [não há concessão**


**possível]."**


Veja que não temos essa equivalência nas alternativas.


**Gabarito: Letra A.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


156


216



<!-- Página 157 -->

**(CEBRASPE/DEPEN/2021) Com relação a lógica proposicional, julgue o item a seguir.**


**Considere as seguintes proposições**


**p: “Paola é feliz”;**


**q: “Paola pinta um quadro”.**


**Assim, a proposição “Paola é feliz apenas se ela pinta um quadro” pode ser representada por ∼(p∧∼q).**


**Comentários:**


**Sabemos que o conectivo “somente se” é do tipo condicional. Esse conectivo difere do “se e somente se”,**


que é do tipo bicondicional.


Note que a proposição sugerida pelo enunciado é:


**“[Paola é feliz] apenas se [ela pinta um quadro]”**


**O conectivo “apenas se” apresentado na questão corresponde ao condicional “somente se”. Logo, a**


**proposição pode ser descrita por p→q.**


**Veja que o enunciado sugere que a proposição composta pode ser representada por ~(p∧~q). Podemos**


desenvolver essa negação por De Morgan. Para negar a conjunção “e”, negam-se ambas as parcelas e


troca-se o “e” pelo “ou”. Ficamos com:


**~(p∧~q) ≡ ~p∨~(~q)**


A dupla negação de uma proposição simples corresponde à proposição original. Logo:


**~(p∧~q) ≡ ~p∨q**


Nesse momento, você deve se lembrar da equivalência conhecida por “transformação do condicional em


**disjunção inclusiva”, dada por p→q ≡ ~p∨q.**


**Conhecendo essa equivalência, observe que ~(p∧~q) é equivalente a ~p∨q que, por sua vez, é**


**equivalente a p→q. Portanto:**


**~(p∧~q) ≡ p→q**


**Isso significa que a proposição p→q, “Paola é feliz apenas se ela pinta um quadro”, de fato pode ser**


**representada por sua forma equivalente ~(p∧~q). O gabarito, portanto, é CERTO.**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


157


216



<!-- Página 158 -->

**(CEBRASPE/PC DF/2021) A proposição “Se Marcos é culpado, então Paulo ou Carlos são inocentes.”**


**equivale à proposição “Se Paulo ou Carlos são culpados, então Marcos é inocente.”.**


**Comentários:**


**Nessa questão, a banca utilizou “é inocente” como forma de se negar “é culpado”. Sabemos que a**


utilização de antônimos deve ser evitada, pois muitas vezes esse tipo de negação não abarca todas as


possibilidades. Ocorre que o CEBRASPE não costuma entrar nesse nível de detalhe, especialmente em


**questões envolvendo equivalências lógicas ou lógica de argumentação. Portanto, nesse tipo de questão,**


via de regra você pode negar usando antônimos.


Considere as seguintes proposições simples:


**m: “Marcos é inocente.”**


**p: “Paulo é inocente.”**


**c: “Carlos é inocente.”**


Vamos considerar que a negação dessas proposições simples são, respectivamente:


**~m: “Marcos é culpado.”**


**~p: “Paulo é culpado.”**


**~c: “Carlos é culpado.”**


**Note que a proposição original pode ser descrita por ~m→p∨c, pois pode ser escrita da seguinte maneira:**


**~m→p∨c: “Se [Marcos é culpado], então [(Paulo é inocente) ou (Carlos é inocente)].”**


**Uma equivalência fundamental envolvendo o conectivo condicional é a contrapositiva: p→q ≡ ~q→~p.**


Para aplicar essa equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**~m→p∨c ≡ ~(p∨c)→~(~m)**


**A dupla negação de m corresponde à proposição original. Ficamos com:**


**~m→p∨c ≡ ~(p∨c)→m**


**~(p∨c) pode ser desenvolvida por De Morgan, correspondendo a (~p∧~c). Ficamos com:**


**~m→p∨c ≡ (~p∧~c)→m**


Logo, temos a seguinte equivalência:


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


158


216



<!-- Página 159 -->

**(~p∧~c)→m: “Se [(Paulo é culpado) e (Carlos é culpado)], então [Marcos é inocente].”**


Essa proposição equivalente pode ser entendida da seguinte forma:


**“Se [Paulo e Carlos são culpados], então [Marcos é inocente].”**


Note que a assertiva está errada, pois ela apresenta a disjunção inclusiva “ou” no antecedente da


condicional, quando deveria apresentar a conjunção “e”.


**“Se [Paulo ou Carlos são culpados], então [Marcos é inocente]”**


**Gabarito: ERRADO.**


**(CEBRASPE/PGE-PE/2019) Acerca da lógica sentencial, julgue o item que se segue.**


**Se P, Q, R e S forem proposições simples, então as proposições P∨R→Q∧S e (~Q)∨(~S)→(~P)∧(~R) serão**


**equivalentes**


**Comentários:**


**A questão pede a equivalência entre duas condicionais. Podemos então utilizar a equivalência**


**contrapositiva em P∨R→Q∧S. Para tanto, devemos negar ambas as parcelas e trocar de posição o**


antecedente com o consequente.


**P∨R→Q∧S ≡ ~ (Q∧S)→~(P∨R)**


Aplicando De Morgan para ambos os lados da nova condicional obtida, obtemos:


**P∨R→Q∧S ≡ (~Q)∨(~S)→(~P)∧(~R)**


**Veja que, a partir de P∨R→Q∧S, obtemos (~Q)∨(~S)→(~P)∧(~R). Logo, essas proposições são**


equivalentes.


**Gabarito: CERTO.**


**(CEBRASPE/SERPRO/2013) Considerando que o símbolo lógico ∧ corresponda à conjunção “e”; ∨, à**


**disjunção “ou”; →, à condicional “se..., então”; ↔, à bicondicional “se, e somente se”; ∼ corresponda**


**à negação “não”; P, Q e R sejam proposições simples; e S seja a seguinte proposição composta:**


**[P∧∼(Q∨R)]→ [R∧(P↔Q)], julgue o próximo item.**


**A negação de S – ~S – pode ser corretamente expressa por [~P∨(Q∨R)]∧[(~R)∨~(PQ)].**


**Comentários:**


**A proposição S é dada por [P∧∼(Q∨R)]→[R∧(P↔Q)]. A pergunta pede a negação de S.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


159


216



<!-- Página 160 -->

**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**[P∧∼(Q∨R)] ∧ ∼[R∧(P↔Q)]**


O segundo termo é a negação de uma conjunção. Para realizar a negação de uma conjunção, usa-se a


**equivalência ~(p∧q) ≡ ~p∨~q. Para aplicar essa equivalência, devemos seguir o seguinte procedimento:**


**• Negam-se ambas as parcelas da conjunção;**


**• Troca-se a conjunção (∧) pela disjunção inclusiva (∨).**


Ficamos com:


**[P∧∼(Q∨R)] ∧ [(∼R) ∨ ∼(P↔Q)]**


**Acabamos de obter a negação de S. Observe a negação sugerida pela assertiva:**


**[~P∨(Q∨R)] ∧ [(~R)∨~(PQ)]**


**Podemos observar que a negação sugerida está errada, pois o primeiro termo, dado por [~P∨(Q∨R)], é a**


**negação de [P∧∼(Q∨R)].**


**Gabarito: ERRADO.**


**(CEBRASPE/CBM AL/2017) A respeito de proposições lógicas, julgue o item a seguir.**


**Considere que P e Q sejam as seguintes proposições:**


**P: Se a humanidade não diminuir a produção de material plástico ou não encontrar uma solução para o**


**problema do lixo desse material, então o acúmulo de plástico no meio ambiente irá degradar a vida no**


**planeta.**


**Q: A humanidade diminui a produção de material plástico e encontra uma solução para o problema do**


**lixo desse material ou o acúmulo de plástico no meio ambiente degradará a vida no planeta.**


**Nesse caso, é correto afirmar que as proposições P e Q são equivalentes.**


**Comentários:**


Sejam as proposições simples:


**d: "A humanidade diminui a produção de material plástico."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


160


216



<!-- Página 161 -->

**s: "A humanidade encontra solução para o problema do lixo desse material."**


**a: "O acúmulo de plástico no meio ambiente degrada a vida no planeta."**


**A proposição P pode ser descrita por (~d ∨~s)→a:**


**(~d ∨~s)→a: "Se [(a humanidade não diminuir a produção de material plástico) ou (não encontrar uma**


**solução para o problema do lixo desse material)], então [o acúmulo de plástico no meio ambiente irá**


**degradar a vida no planeta].**


**A segunda proposição pode ser descrita por (d ∧ s) ∨ a:**


**(d ∧ s) ∨ a: "[A humanidade diminui a produção de material plástico] e [encontra uma solução para o**


**problema do lixo desse material] ou [o acúmulo de plástico no meio ambiente degradará a vida no**


**planeta]."**


**Devemos verificar se (~d ∨~s)→a é equivalente a (d ∧ s) ∨ a.**


**Perceba que a primeira proposição é uma condicional e a segunda é uma disjunção inclusiva de (d ∧ s) com**


**a. Logo, não devemos usar a equivalência contrapositiva para a primeira proposição.**


Uma equivalência fundamental que se pode utilizar com o conectivo condicional é a seguinte:


**p→q ≡ ~p∨q. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(~d ∨~s)→ a ≡ ~(~d ∨~s) ∨ a**


**Aplicando De Morgan para o termo ~(~d ∨~s ), temos:**


**(~d ∨~s )→ a ≡ (~(~d )∧~(~s )) ∨ a**


A dupla negação de uma proposição simples corresponde à proposição não negada. Logo:


**(~d ∨~s)→ a ≡ (d ∧ s ) ∨ a**


Veja, portanto, que as proposições P e Q são equivalentes.


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


161


216



<!-- Página 162 -->

**(CEBRASPE/TCE-ES/2012) Proposições são sentenças que podem ser julgadas como verdadeiras — V**


**— ou falsas — F —, de forma que um julgamento exclui o outro, e são simbolizadas por letras**


**maiúsculas, como P, Q, R e S. A partir de proposições conhecidas, novas proposições podem ser**


**construídas usando-se símbolos especiais. Alguns desses símbolos são apresentados na tabela abaixo.**


**Considerando as definições acima e a proposição {(P∨Q)→[R∧(~S)]}∨[(P∧S)↔(Q∧R)], julgue o item a**


**seguir.**


**Essa proposição é logicamente equivalente à proposição {[(~R)∨S]→[( ~P)∧(~Q)]}∨[(P∧S)↔(Q∧R)].**


**Comentários:**


Em um primeiro momento a questão parece ser mais difícil do que realmente é por conta do excesso do


uso de parênteses, colchetes e chaves. Uma vez que conhecemos a ordem de precedência dos conectivos,


podemos reescrever a primeira e a segunda proposição da seguinte maneira:


**Primeira: (P∨Q → R∧~S)∨(P∧S ↔ Q∧R)**


**Segunda: (~R∨S →~P∧~Q)∨(P∧S↔Q∧R)**


**Observe que o termo da direita da disjunção inclusiva "ou", dado por (P∧S↔Q∧R), é o mesmo para ambas**


as proposições.


**Desse modo, para demonstrar a equivalência, vamos desenvolver o termo da esquerda (P∨Q → R∧~S) da**


**primeira proposição e chegar no termo (~R∨S →~P∧~Q).**


**A equivalência clássica que envolve duas condicionais é a contrapositiva: p→q ≡ ~q→~p. Aplicando em**


**(P∨Q → R∧~S), temos:**


**~ (R∧~S) → ~ (P∨Q)**


Utilizando as equivalências de De Morgan para os dois termos da condicional acima, temos:


**~ R ∨~(~S) → ~ P∧~Q**


**A dupla negação~(~S) é equivalente a S. Ficamos com:**


**~ R ∨ S → ~ P∧~Q**


Finalmente, podemos constatar que os termos da esquerda de ambas as proposições são equivalentes e os


termos da direita são iguais. Logo, as proposições são equivalentes.


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


162


216


==3d76e4==



<!-- Página 163 -->

**(CEBRASPE/SEFAZ-ES/2010) Considerando os símbolos lógicos ¬ (negação), ∧ (conjunção), ∨**


**(disjunção), → (condicional) e as proposições**


**S:(p∧¬q)∨(¬p∧r)→q∨r**


**e**


**T:((p∧¬q)∨(¬p∧r))∧(¬q∧¬r)**


**julgue o item que se segue.**


**As proposições compostas ¬S e T são equivalentes, ou seja, têm a mesma tabela-verdade,**


**independentemente dos valores lógicos das proposições simples p, q, e r que as constituem.**


**Comentários:**


Em um primeiro momento a questão parece ser complicada. Porém, se observarmos mais atentamente,


**podemos ver que parte das proposições S e T são iguais:**


**S:(p∧~q)∨(~p∧r)→q∨r**


**T:((p∧~q)∨(~p∧r))∧(~q∧~r)**


**Note que S é uma condicional em que o antecedente é (p∧~q)∨(~p∧r). Vamos negar S, como pede o**


**enunciado, por meio da equivalência ~(p→ q) ≡ p∧~ q:**


**((p∧~q)∨(~p∧r))∧(~(q∨r))**


**Podemos desenvolver ~(q∨r) por De Morgan. A expressão de ~ S fica:**


**((p∧~q)∨(~p∧r))∧( ~q∧~r)**


**Observe que, ao desenvolver ~ S, chegamos à proposição T. Logo, essas proposições são equivalentes.**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


163


216



<!-- Página 164 -->

### Outras equivalências e negações


**(CEBRASPE/PETROBRAS/2022) Acerca de lógica matemática, julgue o item a seguir.**


**Dadas três proposições p, q e r, tem-se que p∨q→r é equivalente a (p→r)∨(q→r).**


**Comentários:**


**Na teoria da aula, aprendemos duas equivalências relacionadas à conjunção de condicionais. Para resolver**


essa questão, teríamos que conhecer a seguinte equivalência:


**(p→r)∧(q→r) ≡ (p∨q)→r**


**Note que a questão sugere que (p∨q)→r é equivalente a (p→r)∨(q→r). O gabarito, portanto, é ERRADO.**


Outra forma de resolver o problema sem conhecer a equivalência supracitada é desenhar as tabelas-


**verdade de p∨q→r e de (p→r)∨(q→r). Como as tabelas-verdade não são iguais, as proposições compostas**


não são equivalentes.


**Gabarito: ERRADO.**


**(CEBRASPE/TCE-RS/2013) Com base na proposição P: “Quando o cliente vai ao banco solicitar um**


**empréstimo, ou ele aceita as regras ditadas pelo banco, ou ele não obtém o dinheiro”, julgue o item que**


**se segue.**


**A negação da proposição “Ou o cliente aceita as regras ditadas pelo banco, ou o cliente não obtém o**


**dinheiro” é logicamente equivalente a “O cliente aceita as regras ditadas pelo banco se, e somente se, o**


**cliente não obtém o dinheiro”**


**Comentários:**


Sejam as proposições simples:


**p: "O cliente aceita as regras ditadas pelo banco."**


**q: "O cliente não obtém o dinheiro."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


164


216



<!-- Página 165 -->

**A proposição a ser negada é p∨q. Sabemos que a negação da disjunção exclusiva é a bicondicional:**


**~ (p∨q) ≡ pq**


A bicondicional pode ser descrita por:


**"[O cliente aceita as regras ditadas pelo banco] se, e somente se, [o cliente não obtém o dinheiro].”**


**Gabarito: CERTO.**


**(CEBRASPE/PC-CE/2012) Considere as proposições:**


**P1: Se se deixa dominar pela emoção ao tomar decisões, então o policial toma decisões ruins.**


**P2: Se não tem informações precisas ao tomar decisões, então o policial toma decisões ruins.**


**A proposição formada pela conjunção de P1 e P2 é logicamente equivalente à proposição "Se se deixa**


**dominar pela emoção ou não tem informações precisas ao tomar decisões, então o policial toma**


**decisões ruins".**


**Comentários:**


Sejam as proposições simples:


**d: "O policial se deixa dominar pela emoção ao tomar decisões."**


**t: "O policial toma decisões ruins."**


**i: "O policial não tem informações precisas ao tomar decisões."**


**Definidas as proposições, P1 pode ser definida como d→t e P2 pode ser definida por i→t. Logo, a**


**conjunção de P1 e P2 pode ser descrita por:**


**(d→t)∧(i→t)**


**Devemos, portanto, avaliar se (d→t)∧(i→t) é equivalente a:**


**"Se [(se deixa dominar pela emoção) ou (não tem informações precisas ao tomar decisões)], então [o**


**policial toma decisões ruins]".**


**Isto é, devemos avaliar se (d→t)∧(i→t) é equivalente a (d∨i)→t. Sabemos que ambas as proposições são**


equivalentes, pois correspondem à seguinte equivalência:


**(p→r)∧(q→r) ≡ (p∨q)→r**


**Caso você não se lembre dessa equivalência na hora da prova, não se esqueça que SEMPRE podemos**


**recorrer à tabela-verdade para verificar se duas proposições são equivalentes.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


165


216



<!-- Página 166 -->

Veja que ambas as proposições apresentam a mesma tabela-verdade e, portanto, são equivalentes.


**Gabarito: CERTO.**


**(CEBRASPE/PRF/2012) Um jovem, visando ganhar um novo smartphone no dia das crianças,**


**apresentou à sua mãe a seguinte argumentação: “Mãe, se tenho 25 anos, moro com você e papai, dou**


**despesas a vocês e dependo de mesada, então eu não ajo como um homem da minha idade. Se estou há**


**7 anos na faculdade e não tenho capacidade para assumir minhas responsabilidades, então não tenho**


**um mínimo de maturidade. Se não ajo como um homem da minha idade, sou tratado como criança. Se**


**não tenho um mínimo de maturidade, sou tratado como criança. Logo, se sou tratado como criança,**


**mereço ganhar um novo smartphone no dia das crianças”.**


**Com base nessa argumentação, julgue o item a seguir.**


**A proposição “Se não ajo como um homem da minha idade, sou tratado como criança, e se não tenho**


**um mínimo de maturidade, sou tratado como criança” é equivalente a “Se não ajo como um homem da**


**minha idade ou não tenho um mínimo de maturidade, sou tratado como criança”**


**Comentários:**


Primeiro vamos definir as proposições:


**a: "Não ajo como um homem da minha idade."**


**c: "Sou tratado como criança."**


**m: "Não tenho um mínimo de maturidade."**


**Note que a questão pergunta se (a→c)∧(m→c) é equivalente a (a∨m)→c. Sabemos que ambas as**


proposições são equivalentes, pois correspondem à seguinte equivalência:


**(p→r)∧(q→r) ≡ (p∨q)→r**


**Caso você não se lembre dessa equivalência na hora da prova, não se esqueça que SEMPRE podemos**


**recorrer à tabela-verdade para verificar se duas proposições são equivalentes.**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


166


216



<!-- Página 167 -->

# QUESTÕES COMENTADAS – CEBRASPE


### Álgebra de Proposições


**(CEBRASPE/PCDF Administrativo/2025) Julgue o item a seguir, relacionado à lógica proposicional,**


**considerando os símbolos lógicos comuns e as letras maiúsculas como representativas de proposições**


**simples.**


**A proposição lógica a seguir é uma tautologia: ~(Q→P)∨[(~B)∨(~C)]~[(B∧C)∧(Q→P)].**


**Comentários:**


**Em uma bicondicional XY, sabemos que, se X e Y forem proposições equivalentes, a bicondicional será**


**uma tautologia.**


**Para identificar se a bicondicional ~(Q→P)∨[(~B)∨(~C)]~[(B∧C)∧(Q→P)] é uma tautologia, vamos**


**verificar se a segunda parcela da bicondicional, dada por ~[(B∧C)∧(Q→P)], é equivalente a primeira parcela**


**da bicondicional, dada por ~(Q→P)∨[(~B)∨(~C)].**


**Note que a segunda parcela é a negação de uma conjunção entre (B∧C) e (Q→P). Para negar uma conjunção,**


**podemos utilizar De Morgan: negam-se ambas as parcelas e troca-se o "e" pelo "ou". Ficamos com:**


**~[(B∧C)∧(Q→P)] ≡ ~(B∧C)∨~(Q→P)**


**Note que a negação ~(B∧C) também pode ser desenvolvida por De Morgan, obtendo-se [(~B)∨(~C)].**


Portanto, temos a seguinte equivalência:


**~[(B∧C)∧(Q→P)] ≡ [(~B)∨(~C)]∨~(Q→P)**


**Note que, pela propriedade comutativa, podemos trocar as parcelas [(~B)∨(~C)] e ~(Q→P) de posição na**


disjunção inclusiva que as liga. Portanto, ficamos com:


**~[(B∧C)∧(Q→P)] ≡ ~(Q→P)∨[(~B)∨(~C)]**


**Logo, observe que a segunda parcela da bicondicional, ~[(B∧C)∧(Q→P)], é equivalente à primeira parcela da**


**bicondicional, ~(Q→P)∨[(~B)∨(~C)]. Portanto, a bicondicional em questão é uma tautologia.**


**Gabarito: CERTO.**


**(CEBRASPE/TST/2024) Assinale a opção que corresponde a uma contradição lógica.**


a) [(p∨q)→r]⇔[p→(∼q∧∼r)]


b) [p∧(q→r)]→(p∨∼r)


c) (p→q)→∼(q→r)


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


167


216



<!-- Página 168 -->

d) [(p∧q)→∼r]→(p∧q∧∼r)


e) (p∧q→r)⇔(p∧q∧∼r)


**Comentários:**


Vamos avaliar cada uma das cinco alternativas e identificar a contradição.


**Observação: cumpre destacar que, frequentemente, a banca CEBRASPE utiliza o símbolo "⇔” não para**


**representar uma equivalência, mas sim para representar uma bicondicional "".**


**a) [(p∨q)→r]⇔[p→(∼q∧∼r)]. Não é contradição.**


**Em uma bicondicional XY, sabemos que, se X e Y forem um a negação do outro, a bicondicional será uma**


**contradição. Caso contrário, não será uma contradição. No caso em questão, ambas as parcelas são**


**condicionais, de modo que uma não pode ser a negação da outra, dado que a negação de uma condicional**


**é uma conjunção. Logo, não temos uma contradição.**


**b) [p∧(q→r)]→(p∨∼r). Não é contradição.**


**Para mostrar que a condicional [p∧(q→r)]→(p∨∼r) não é uma contradição, vamos tentar fazer com que ela**


**seja verdadeira.**


**Para tanto, vamos fazer com que o antecedente da condicional, dado por [p∧(q→r)], seja falso. Note que,**


**se o antecedente for falso, a condicional [p∧(q→r)]→(p∨∼r) será verdadeira, pois o conectivo condicional**


**só é falso no caso V→F.**


**Veja que, se tomarmos p falso, o antecedente já será falso, de modo que a condicional toda será falsa,**


**qualquer que sejam os valores lógicos de q e de r. Vejamos:**


**[F∧(q→r)]→(F∨∼r)**


**Note que a conjunção [F∧(q→r)] é falsa. Isso porque, para que a conjunção seja verdadeira, ambas as**


parcelas precisariam ser verdadeiras. Ficamos com:


**[F]→(F∨∼r)**


Note que obtivemos um antecedente falso. Logo, a condicional será verdadeira, pois não teremos o caso


**V→F:**


**V**


**Observe, portanto, que a condicional [p∧(q→r)]→(p∨∼r) pode ser verdadeira: basta, por exemplo, que p**


**seja falso, qualquer que sejam os valores de q e de r. Logo, não se trata de uma contradição.**


**c) (p→q)→∼(q→r). Não é contradição.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


168


216



<!-- Página 169 -->

Vamos seguir a mesma estratégia realizada na alternativa anterior.


**Para mostrar que a condicional (p→q)→∼(q→r) não é uma contradição, vamos tentar fazer com que ela seja**


**verdadeira.**


**Para tanto, vamos fazer com que o antecedente da condicional, dado por (p→q), seja falso. Note**


**novamente que, se o antecedente for falso, a condicional (p→q)→∼(q→r) será verdadeira, pois o conectivo**


**condicional só é falso no caso V→F.**


**Tomando p verdadeiro e q falso, temos:**


**(V→F)→∼(F→r)**


**(F)→∼(F→r)**


Note que obtivemos um antecedente falso. Logo, a condicional será verdadeira, pois não teremos o caso


**V→F.**


**V**


**Observe, portanto, que a condicional (p→q)→∼(q→r) pode ser verdadeira: basta, por exemplo, que p seja**


**verdadeiro e q seja falso, qualquer que seja o valor de r. Logo, não se trata de uma contradição.**


**d) [(p∧q)→∼r]→(p∧q∧∼r) . Não é contradição.**


Vamos seguir a mesma estratégia realizada nas alternativas anteriores.


**Para mostrar que a condicional [(p∧q)→∼r]→(p∧q∧∼r) não é uma contradição, vamos tentar fazer com que**


**ela seja verdadeira.**


**Para tanto, vamos fazer com que o antecedente da condicional, dado por [(p∧q)→∼r], seja falso. Note**


**novamente que, se o antecedente for falso, a condicional [(p∧q)→∼r]→(p∧q∧∼r) será verdadeira, pois o**


**conectivo condicional só é falso no caso V→F.**


**Tomando p, q e r verdadeiros, temos:**


**[(p∧q)→∼r]→(p∧q∧∼r)**


**[(V∧V)→∼V]→(V∧V∧∼V)**


**[(V)→F]→(V∧V∧F)**


**[F]→(F)**


**V**


**Observe, portanto, que a condicional [(p∧q)→∼r]→(p∧q∧∼r) pode ser verdadeira: basta, por exemplo, que**


**p, q e r sejam verdadeiros. Logo, não se trata de uma contradição.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


169


216



<!-- Página 170 -->

**e) (p∧q→r)⇔(p∧q∧∼r). Contradição. Esse é o gabarito.**


Temos a seguinte bicondicional:


**(p∧q→r)(p∧q∧∼r)**


**Em uma bicondicional XY, sabemos que, se X e Y forem um a negação do outro, a bicondicional será uma**


**contradição.**


**Nesse momento, vamos negar a primeira parcela da bicondicional, dada pela condicional (p∧q→r), e**


**verificar se chegamos na segunda parcela, dada por (p∧q∧∼r).**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


**equivalência, devemos seguir o seguinte procedimento:**


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(p∧q→r) ≡ (p∧q)∧~r**


**Note que, pela propriedade associativa, podemos executar a sequência de conjunções em qualquer ordem,**


**de modo que podemos remover os parênteses entre p e q. Ficamos com:**


**~(p∧q→r) ≡ p∧q∧∼r**


Observe, portanto, que a negação da primeira parcela da bicondicional corresponde à segunda parcela da


**bicondicional. Logo, estamos diante de uma contradição.**


**Gabarito: Letra E.**


**(CEBRASPE/TST/2024)**


**P: “É permitido entrar de shorts em um tribunal.”**


**Q: “É permitido entrar de bermuda em um tribunal.”**


**Com base nas proposições P e Q precedentes, assinale a opção que é equivalente à proposição composta**


**“Não é verdade que é permitido entrar de shorts ou bermuda em um tribunal.”.**


**a) P→Q**


**b) ~(P∧Q)**


**c) ~(~Q→P∧~Q)**


**d) ~P∨~Q**


**e) P∧Q → ~Q**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


170


216



<!-- Página 171 -->

**Comentários:**


**Temos as seguintes proposições P e Q:**


**P: “É permitido entrar de shorts em um tribunal.”**


**Q: “É permitido entrar de bermuda em um tribunal.”**


**Note que o termo “não é verdade que” nega a proposição composta como um todo, de modo que a**


**proposição composta em questão pode ser descrita por ~(P∨Q):**


**~(P∨Q): "Não é verdade que [(é permitido entrar de shorts) ou ((é permitido entrar de) bermuda em um**


**tribunal)]."**


**Logo, a proposição composta em questão é a negação de P∨Q, dada por ~(P∨Q).**


**Conhecemos apenas uma forma de negar a disjunção inclusiva "ou": trata-se da negação por De Morgan,**


dada por:


**~(P∨Q) ≡ ~P∧~Q**


**Veja que não temos nas alternativas ~P∧~Q. Destaca-se, também, que uma conjunção não pode ser**


**equivalente a uma condicional (alternativas A e E), bem como não pode ser equivalente a uma disjunção**


**inclusiva (alternativa D). Logo, podemos eliminar essas três alternativas.**


**Resta-nos as alternativas B e C. Note que, nessas alternativas, temos como possível equivalência de ~(P∨Q)**


proposições em que a negação não foi desenvolvida:


**b) ~(P∧Q)**


**c) ~(~Q→P∧~Q)**


**Observe que a alternativa B pode ser eliminada, pois ~(P∨Q) não é equivalente a ~(P∧Q), dado que aquilo**


**que está sendo negado, (P∨Q), não é equivalente a (P∧Q).**


**Por fim, resta-nos a alternativa C, que é o gabarito da questão. Para mostrar que a proposição original**


**~(P∨Q) é equivalente a ~(~Q→P∧~Q), vamos fazer o caminho inverso: desenvolver ~(~Q→P∧~Q) até**


**chegarmos em ~(P∨Q).**


Inicialmente, vamos transformar a condicional dentro da negação em uma disjunção inclusiva por meio da


**equivalência p→q ≡ ~p∨q:**


**~(~Q→P∧~Q) ≡ ~(~(~Q)∨(P∧~Q))**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


171


216



<!-- Página 172 -->

**A dupla negação de Q corresponde à proposição original Q. Ficamos com:**


**~(~Q→P∧~Q) ≡ ~(Q∨(P∧~Q))**


**Aplicando a propriedade distributiva em "Q∨", temos:**


**~(~Q→P∧~Q) ≡ ~((Q∨P)∧(Q∨~Q))**


**(Q∨~Q) é uma tautologia. Ficamos com:**


**~(~Q→P∧~Q) ≡ ~((Q∨P)∧(t))**


**Note que a conjunção entre (Q∨P) e a tautologia (t) corresponde a (Q∨P). Isso porque a conjunção (Q∨P)∧(t)**


**depende exclusivamente do valor lógico de (Q∨P): será verdadeira quando (Q∨P) for verdadeira, e será falsa**


**quando (Q∨P) for falsa (propriedade da identidade para a conjunção). Logo, ficamos com:**


**~(~Q→P∧~Q) ≡ ~(Q∨P)**


**Aplicando a propriedade comutativa para Q∨P, obtemos P∨Q:**


**~(~Q→P∧~Q) ≡ ~(P∨Q)**


**Portanto, a proposição original ~(P∨Q) é equivalente a ~(~Q→P∧~Q).**


**Gabarito: Letra C.**


**(CEBRASPE/PMSC/2023) Assinale a opção que corresponde a uma tautologia lógica.**


a) (P∧Q)  (~P∨Q)


b) (P∧Q)∧R  ((R∧Q)→P)


c) (~P∨Q)  (P∨~Q)


d) (P→Q)∨(R∧S)  ((P∨Q)∧R∧S)


e) (~P→~Q)  (Q→P)


**Comentários:**


**Em uma bicondicional XY, sabemos que, se X e Y forem proposições equivalentes, a bicondicional será**


**uma tautologia. Caso contrário, não teremos uma tautologia.**


**Com base nisso, vamos verificar as alternativas, que são todas bicondicionais, e assinalar aquela em que as**


**parcelas da bicondicional são equivalentes.**


**a) (P∧Q)  (~P∨Q). Não é tautologia.**


**Observe que a conjunção (P∧Q) não é equivalente à disjunção inclusiva (~P∨Q). Essa disjunção inclusiva, na**


**verdade, é equivalente a P→Q. Portanto, a bicondicional não é uma tautologia.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


172


216



<!-- Página 173 -->

**b) (P∧Q)∧R  ((R∧Q)→P). Não é tautologia.**


**Temos a seguinte bicondicional: (P∧Q)∧R  ((R∧Q)→P).**


**Note que a segunda parcela da bicondicional, dada por (R∧Q)→P, pode ser desenvolvida por meio da**


**transformação da condicional em disjunção inclusiva.**


**Para realizar a transformação de uma condicional em uma disjunção inclusiva, usa-se a equivalência p→q ≡**


**~p∨q. Para aplicar essa equivalência, devemos seguir o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(R∧Q)→P ≡ ~(R∧Q)∨P**


**Note que ~(R∧Q) é a negação da conjunção R∧Q. Para negar a conjunção, podemos utilizar De Morgan,**


**obtendo ~R∨~Q. Ficamos com:**


**(R∧Q)→P ≡ ~R∨~Q∨P**


**Pela propriedade comutativa, podemos trocar as parcelas do "ou" de posição. Logo, a segunda parcela da**


condicional é equivalente a:


**(R∧Q)→P ≡ P∨~Q∨~R**


**Note que a segunda parcela da bicondicional, que corresponde a P∨~Q∨~R, não é equivalente à primeira**


**parcela da condicional, dada por (P∧Q)∧R. Isso porque não existe uma equivalência entre a conjunção "e"**


**e uma disjunção inclusiva "ou". Portanto, a bicondicional não é uma tautologia.**


**c) (~P∨Q)  (P∨~Q). Não é tautologia.**


**Observe que a disjunção inclusiva (~P∨Q) não é equivalente à disjunção inclusiva (P∨~Q). Portanto, a**


**bicondicional não é uma tautologia.**


**d) (P→Q)∨(R∧S)  ((P∨Q)∧R∧S). Não é tautologia.**


Nessa alternativa, note que é mais complicado perceber que ambas as parcelas da bicondicional não são


**equivalentes. Nesse caso, para mostrar que a bicondicional não é uma tautologia, vamos tentar fazer com**


**que ela seja falsa, obtendo um dos casos em que a bicondicional é falsa: VF ou FV.**


**Note que, se tomarmos P, Q, R e S todos falsos, teremos uma bicondicional da forma VF:**


**(F→F)∨(F∧F)  ((F∨F)∧F∧F)**


**(V)∨(F)  ((F)∧F∧F)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


173


216



<!-- Página 174 -->

**(V)  (F)**


**F**


**Portanto, como a bicondicional pode ser falsa, não temos uma tautologia.**


**e) (~P→~Q)  (Q→P). Tautologia. Esse é o gabarito.**


**Temos a seguinte bicondicional: (~P→~Q)  (Q→P).**


**Note que ambas as parcelas da bicondicional são condicionais e que existe uma equivalência que transforma**


**uma condicional em outra: a equivalência contrapositiva, dada por p→q ≡ ~q→~p.**


Portanto, vamos aplicar essa equivalência na segunda parcela e verificar se chegamos na primeira parcela.


Para aplicar a equivalência contrapositiva, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(Q→P) ≡ (~P→~Q)**


**Portanto, note que a segunda parcela da bicondicional, (Q→P), é equivalente à primeira parcela, (~P→~Q).**


**Consequentemente, a bicondicional em questão é uma tautologia.**


**Gabarito: Letra E.**


**(CEBRASPE/MPE RO/2023) Assinale a opção cuja proposição lógica representa uma tautologia.**


a) (P→Q)  (~P∨Q)


b) ~(P∨Q)  ~P∨~Q


c) (P∨Q)∨(R∧S)  P∧Q∧R∧S


d) (P∧Q)∧R  (P∧Q)∨(P∧R)


e) (P∨Q)∨R  ((P∧Q)→R)


**Comentários:**


**Em uma bicondicional XY, sabemos que, se X e Y forem proposições equivalentes, a bicondicional será**


**uma tautologia. Caso contrário, não teremos uma tautologia.**


**Com base nisso, vamos verificar as alternativas, que são todas bicondicionais, e assinalar aquela em que as**


**parcelas da bicondicional são equivalentes.**


**a) (P→Q)  (~P∨Q). Tautologia. Esse é o gabarito.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


174


216



<!-- Página 175 -->

**Temos a seguinte bicondicional: (P→Q)  (~P∨Q).**


**Note que, ao transformar a condicional P→Q em disjunção inclusiva, obtemos a disjunção inclusiva**


**equivalente ~P∨Q.**


Portanto, temos que a primeira parcela da bicondicional é equivalente à segunda parcela.


**Consequentemente, a bicondicional em questão é uma tautologia.**


**b) ~(P∨Q)  ~P∨~Q. Não é tautologia.**


**Temos a seguinte bicondicional: ~(P∨Q)  ~P∨~Q.**


**Note que a primeira parcela da bicondicional é a negação da disjunção inclusiva P∨Q.**


**Para realizar a negação de uma disjunção inclusiva, usa-se a equivalência ~(p∨q) ≡ ~p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Negam-se ambas as parcelas da disjunção inclusiva;**


**• Troca-se a disjunção inclusiva (∨) pela conjunção (∧).**


**Em outras palavras, negam-se as duas proposições e troca-se o "ou" pelo "e". Para o caso em questão,**


temos:


**~(P∨Q) ≡ ~P∧~Q**


**Note que a primeira parcela da bicondicional, que corresponde a ~P∧~Q, não é equivalente à segunda**


**parcela da condicional, dada por ~P∨~Q. Portanto, a bicondicional não é uma tautologia.**


**c) (P∨Q)∨(R∧S)  P∧Q∧R∧S. Não é tautologia.**


Nessa alternativa, note que é mais complicado perceber que ambas as parcelas da bicondicional não são


**equivalentes. Nesse caso, para mostrar que a bicondicional não é uma tautologia, vamos tentar fazer com**


**que ela seja falsa, obtendo um dos casos em que a bicondicional é falsa: VF ou FV.**


**Note que, se tomarmos P falso com Q, R e S verdadeiros, temos:**


**(F∨V)∨(V∧V)  F∧V∧V∧V**


**(V)∨(V)  F**


**V  F**


**F**


**Portanto, como a bicondicional pode ser falsa, não temos uma tautologia.**


**d) (P∧Q)∧R  (P∧Q)∨(P∧R). Não é tautologia.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


175


216



<!-- Página 176 -->

**Temos a seguinte bicondicional: (P∧Q)∧R  (P∧Q)∨(P∧R)**


**Note que a segunda parcela da bicondicional, dada por (P∧Q)∨(P∧R), pode ser simplificada por meio da**


**propriedade comutativa:**


**(P∧Q)∨(P∧R) ≡ P∧(Q∨R)**


**A primeira parcela da bicondicional, dada por (P∧Q)∧R, pode ser reescrita, por meio da propriedade**


**associativa, do seguinte modo:**


**(P∧Q)∧R ≡ P∧(Q∧R)**


**Observe, portanto, que as duas parcelas da bicondicional, (P∧Q)∧R e (P∧Q)∨(P∧R), não são equivalentes.**


**Isso porque a primeira parcela corresponde a P∧(Q∧R), enquanto a segunda corresponde a P∧(Q∨R).**


**Portanto, a bicondicional não é uma tautologia.**


**e) (P∨Q)∨R  ((P∧Q)→R). Não é tautologia.**


**Temos a seguinte bicondicional: (P∨Q)∨R  ((P∧Q)→R).**


Observe que podemos transformar a segunda parcela da bicondicional, que é uma condicional, em uma


disjunção inclusiva.


**Para realizar a transformação de uma condicional em uma disjunção inclusiva, usa-se a equivalência p→q ≡**


**~p∨q. Para aplicar essa equivalência, devemos seguir o seguinte procedimento:**


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (se...então; →) pela disjunção inclusiva (ou; ∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**((P∧Q)→R) ≡ ~(P∧Q)∨R**


**Note que ~(P∧Q) é a negação da conjunção (P∧Q). Por De Morgan, temos que essa negação corresponde a**


**(~P∨~Q). Ficamos com:**


**((P∧Q)→R) ≡ (~P∨~Q)∨R**


**Note que a segunda parcela da bicondicional, que corresponde a (~P∨~Q)∨R, não é equivalente à primeira**


**parcela da condicional, dada por (P∨Q)∨R. Portanto, a bicondicional não é uma tautologia.**


**Gabarito: Letra A.**


**(CEBRASPE/CBMPA/2023) A proposição lógica (P⇒Q) ⇒ (R⇒S) é equivalente à proposição lógica**


a) (R⇒S)⇒(~(P⇒Q)).


b) (P⇒(~Q))⇒(R⇒S).


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


176


216



<!-- Página 177 -->

c) (P⇒Q) ∧ (~(R⇒S)).


d) (R⇒S) ∨ (~(P⇒Q)).


e) (~R⇒S)⇒(P⇒Q).


**Comentários:**


**Temos a condicional (P→Q)→(R→S), em que o antecedente é (P→Q) e o consequente é (R→S).**


**As alternativas apresentam tanto condicionais (se...então; →) quanto uma disjunção inclusiva (ou; ∨) como**


**equivalentes. Devemos, portanto, testar as duas equivalências fundamentais que envolvem a condicional:**


**• p→q ≡ ~q→~p (contrapositiva)**


**• p→q ≡ ~p ∨ q (transformação da condicional em disjunção inclusiva)**


Para aplicar a primeira equivalência, devemos realizar o seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(P→Q)→(R→S) ≡ ~(R→S)→~(P→Q)**


**Note que, com a equivalência obtida, já podemos eliminar as alternativas A, B e E. Destaca-se que não se**


**faz necessário desenvolver as negações ~(R→S) e ~(P→Q), pois as alternativas não apresentam uma**


condicional em que o antecedente ou o consequente são conjunções.


Vamos agora utilizar a segunda equivalência. Para aplicar essa equivalência, devemos realizar o seguinte


procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(P→Q)→(R→S) ≡ ~(P→Q)∨(R→S)**


**Observe que a alternativa D apresenta algo muito parecido com o que acabamos de obter.**


**Por meio da propriedade comutativa, podemos trocar de posição os termos da disjunção inclusiva**


**~(P→Q)∨(R→S). Ficamos com:**


**(P→Q)→(R→S) ≡ (R→S)∨~(P→Q)**


**A alternativa D apresenta essa equivalência aplicando parênteses extras em ~(P→Q):**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


177


216



<!-- Página 178 -->

**(P→Q)→(R→S) ≡ (R→S)∨(~(P→Q))**


**Gabarito: Letra D.**


**(CEBRASPE/TCDF/2023) A proposição lógica (A⇒(B⇒C))⇔((A∧B)⇒C) é uma tautologia.**


**Comentários:**


**Em uma bicondicional XY, sabemos que, se X e Y forem proposições equivalentes, a bicondicional será**


**uma tautologia. Caso contrário, não teremos uma tautologia.**


**Para identificar se a bicondicional (A→(B→C))((A∧B)→C) é uma tautologia, devemos verificar se**


**(A→(B→C)) é equivalente a ((A∧B)→C).**


**Para verificar a equivalência, a nossa estratégia será transformar as condicionais de ambas as parcelas da**


**bicondicional em disjunções inclusivas, desenvolvendo eventuais negações de proposições compostas que**


venham a aparecer.


**Primeira parcela: (A→(B→C))**


**Para transformar em disjunção inclusiva a condicional (A→(B→C)), cujo antecedente é A e cujo consequente**


**é (B→C), devemos utilizar a seguinte equivalência: p→q ≡ ~p∨q. Para aplicar essa equivalência, devemos**


realizar o seguinte procedimento:


**• Nega-se o primeiro termo;**


**• Troca-se a condicional (→) pela disjunção inclusiva (∨); e**


**• Mantém-se o segundo termo.**


Para o caso em questão, temos:


**(A→(B→C)) ≡ ~A∨(B→C)**


**Podemos aplicar a mesma equivalência p→q ≡ ~p∨q na condicional B→C. Ficamos com:**


**(A→(B→C)) ≡ ~A∨(~B∨C)**


**Por conta da propriedade associativa, podemos remover os parênteses da sequência de "ous". Ficamos com:**


**(A→(B→C)) ≡ ~A∨~B∨C**


**−**


**Segunda parcela: ((A∧B)→C)**


**Temos a condicional cujo antecedente é (A∧B) e cujo consequente é C. Aplicando a equivalência p→q ≡**


**~p∨q, ficamos com:**


**((A∧B)→C) ≡ ~(A∧B)∨C**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


178


216



<!-- Página 179 -->

**A parcela ~(A∧B) é a negação da conjunção (A∧B), que pode ser desenvolvida por De Morgan. Para negar o**


**"e", negam-se ambas as parcelas e troca-se o "e" pelo "ou". Ficamos com:**


**((A∧B)→C) ≡ (~A∨~B)∨C**


**Por conta da propriedade associativa, podemos remover os parênteses da sequência de "ous". Ficamos com:**


**((A∧B)→C) ≡ ~A∨~B∨C**


**−**


**Avaliação da bicondicional**


**Note que a bicondicional (A→(B→C))((A∧B)→C) apresenta duas parcelas que são equivalentes, pois ambas**


**as parcelas correspondem a ~A∨~B∨C. Portanto, a bicondicional é uma tautologia.**


**Gabarito: CERTO.**


**(CEBRASPE/FNDE/2023) A proposição (P∨Q)∧(R∧S) é equivalente à proposição ((P∧R)∧S)∨((Q∧R)∧S).**


**Comentários:**


**Para verificar se ambas as proposições equivalentes, vamos partir da proposição ((P∧R)∧S)∨((Q∧R)∧S) e, por**


**meio de álgebra de proposições, vamos tentar chegar em (P∨Q)∧(R∧S).**


**Note que, na proposição composta ((P∧R)∧S)∨((Q∧R)∧S), a proposição simples S pode ser colocada em**


evidência. Note que:


**• Aplicando a propriedade comutativa em ((P∧R)∧S), ficamos com (S∧(P∧R));**


**• Aplicando a propriedade comutativa em ((Q∧R)∧S), ficamos com (S∧(Q∧R)).**


Logo, a proposição composta original pode ser escrita assim:


**(S∧(P∧R))∨(S∧(Q∧R))**


**Por meio da propriedade distributiva, podemos colocar " S∧" em evidência. Ficamos com:**


**S∧((P∧R)∨(Q∧R))**


**Veja que a proposição simples R também pode ser colocada em evidência. Note que:**


**• Aplicando a propriedade comutativa em (P∧R), ficamos com (R∧P);**


**• Aplicando a propriedade comutativa em (Q∧R), ficamos com (R∧Q).**


Logo, a proposição composta original pode ser escrita assim:


**S∧((R∧P)∨(R∧Q))**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


179


216



<!-- Página 180 -->

**Por meio da propriedade distributiva, podemos colocar "R∧" em evidência. Ficamos com:**


**S∧(R∧(P∨Q))**


**Temos uma conjunção de três termos: R, S e (P∨Q). Por meio da propriedade associativa, podemos escrever:**


**S∧R∧(P∨Q)**


**Pela propriedade comutativa, podemos reordenar os termos da seguinte forma:**


**(P∨Q)∧R∧S**


**Novamente, pela propriedade associativa, podemos inserir parênteses em (R∧S):**


**(P∨Q)∧(R∧S)**


**Logo, é correto afirmar que (P∨Q)∧(R∧S) e ((P∧R)∧S)∨((Q∧R)∧S) são equivalentes.**


**Gabarito: CERTO.**


**(CEBRASPE/CGDF/2023) Assinale a opção em que a proposição apresentada é equivalente à proposição**


**lógica (¬P∨Q)→(¬S∧R).**


a) (P→Q)→(¬(R→S))


b) (P→(¬Q))→(R→S)


c) (R→S)→(P→Q)


d) (¬(R→S))→(¬(P→Q))


**Comentários:**


**Originalmente temos a condicional (~P∨Q)→(~S∧R), que apresenta o antecedente (~P∨Q) e o consequente**


**(~S∧R).**


**Note que as alternativas apresentam condicionais como possíveis equivalências. Em um primeiro**


**momento, o concurseiro poderia aplicar a equivalência contrapositiva, que transforma uma condicional em**


**outra condicional. Ocorre que essa possibilidade de resolução não nos trará uma alternativa dentre as**


**quatro presentes, conforme visto a seguir:**


**Para fins didáticos, vamos aplicar a equivalência contrapositiva na condicional original. Trata-se da seguinte**


**equivalência: p→q ≡ ~q→~p. Para aplicar essa equivalência, devemos realizar o seguinte procedimento:**


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(~P∨Q)→(~S∧R) ≡ ~(~S∧R)→~(~P∨Q)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


180


216



<!-- Página 181 -->

Note que:


**• No antecedente, temos a negação da conjunção (~S∧R), ou seja, temos ~(~S∧R). Essa negação pode ser**


**desenvolvida por De Morgan, obtendo-se S∨~R.**


**• No consequente, temos a negação da conjunção (~P∨Q), ou seja, temos ~(~P∨Q). Essa negação pode ser**


**desenvolvida por De Morgan, obtendo-se P∧~Q.**


Logo, ficamos com a seguinte equivalência:


**(~P∨Q)→(~S∧R) ≡ (S∨~R)→(P∧~Q)**


**Note que as condicionais obtidas, ~(~S∧R)→~(~P∨Q) e (S∨~R)→(P∧~Q), são equivalentes à condicional**


**original e não estão presentes nas alternativas.**


**Voltando ao problema, sabemos que originalmente temos uma condicional e a equivalência a ser obtida**


**deve ser uma condicional. Uma vez que a equivalência contrapositiva não nos deu como resposta uma**


alternativa presente na questão, devemos tentar obter uma equivalência de outro modo.


**Veja que a nossa condicional original, dada por (~P∨Q)→(~S∧R), pode ser representada reescrevendo-se o**


**antecedente (~P∨Q) e o consequente (~S∧R) mantendo-os nos lugares. Note que:**


**• O antecedente (~P∨Q) é equivalente à condicional P→Q (transformação da condicional em**


**disjunção inclusiva); e**


**• O consequente (~S∧R) é equivalente a R∧~S (propriedade comutativa) que, por sua vez, é**


**equivalente a ~(R→S) (negação da condicional).**


Logo, a condicional original também pode ser descrita assim:


**(~P∨Q)→(~S∧R) ≡ (P→Q)→(~(R→S))**


**O gabarito, portanto, é letra A.**


**Gabarito. Letra A.**


**(CEBRASPE/EMPREL/2023) Assinale a opção em que é corretamente apresentada uma negação da**


**proposição “Você me acha linda porque você gosta de mim”.**


a) Você me acha linda, mas não gosta de mim.


b) Se você me achasse linda, você gostaria de mim.


c) Você não me acha linda, apesar de gostar de mim.


d) Você não me acha linda porque você não gosta de mim.


e) Você não gosta de mim porque você não me acha linda.


**Comentários:**


Sejam as proposições simples:


**l: “Você me acha linda.”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


181


216



<!-- Página 182 -->

**g: “Você gosta de mim.”**


**A proposição composta original é uma condicional que está escrita na forma “q porque p”, em que se inverte**


**a ordem entre o antecedente e o consequente. Logo, a proposição original pode ser representada por g→l:**


**g→l: “[Você me acha linda] porque [você gosta de mim].”**


**Reescrevendo a condicional g→l com o conectivo tradicional “se...então”, temos:**


**g→l: “Se [você gosta de mim], então [você me acha linda].”**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(g→l) ≡ g∧~l**


Logo, a negação pode ser descrita por:


**g∧~l: “[Você gosta de mim] e [você não me acha linda].”**


**Veja que nas alternativas não temos exatamente essa resposta. Note, porém, que pela propriedade**


**comutativa, podemos escrever a conjunção g∧~l como ~l∧g:**


**~l∧g: “[Você não me acha linda] e [você gosta de mim].”**


**Veja que a alternativa C apresenta essa resposta substituindo o conectivo “e” por “apesar de”.**


**Conforme visto na teoria de estruturas lógicas, expressões adversativas que correspondem ao “mas”**


**substituem o conectivo “e”. Trata-se do caso da expressão “apesar de”. Logo, podemos escrever a negação**


**da condicional original da seguinte forma:**


**~l∧g: “[Você não me acha linda], apesar de [gostar de mim].”**


**Gabarito: Letra C.**


**(CEBRASPE/ISS Fortaleza/2023) P: “Se a pessoa trabalha com o que gosta e está de férias, então é feliz**


**ou está de férias.”**


**Considerando a proposição P precedente, julgue o item seguinte.**


**A proposição P é equivalente a “Se a pessoa está de férias ou é feliz, então trabalha com o que gosta e está**


**de férias.”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


182


216


==3d76e4==



<!-- Página 183 -->

**Comentários:**


Sejam as proposições simples:


**g: “A pessoa trabalha com o que gosta.”**


**e: “(A pessoa) está de férias.”**


**f: “(A pessoa) é feliz.”**


**A proposição original P pode ser descrita por (g∧e)→(f∨e):**


**(g∧e)→(f∨e): “Se [(a pessoa trabalha com o que gosta) e (está de férias)], então [(é feliz) ou (está de**


**férias)].”**


Note que a proposição sugerida como equivalente é uma condicional. Nesse caso, vamos utilizar a


**equivalência contrapositiva: p→q ≡ ~q→~p. Para aplicar essa equivalência, devemos realizar o seguinte**


procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**(g∧e)→(f∨e) ≡ ~(f∨e)→~(g∧e)**


**Note que ~(f∨e) e ~(g∧e) são negações que podem ser desenvolvidas por De Morgan, correspondendo,**


**respectivamente, a (~f∧~e) e (~g∨~e). Logo, ficamos com a seguinte equivalência:**


**(g∧e)→(f∨e) ≡ (~f∧~e)→(~g∨~e)**


Essa condicional equivalente pode ser descrita por:


**(~f∧~e)→(~g∨~e): "Se [(a pessoa não é feliz) e (não está de férias)], então [(não trabalha com o que**


**gosta) ou (não está de férias)]"**


Note que essa possível equivalência não corresponde à condicional sugerida como equivalente pelo item. Na


**verdade, o item sugere como equivalente a condicional (e∨f)→(g∧e):**


**(e∨f)→(g∧e): “Se [(a pessoa está de férias) ou (é feliz)], então [(trabalha com o que gosta) e (está de**


**férias)]”.**


**Aplicando a propriedade comutativa no antecedente dessa condicional sugerida pelo item, temos que (e∨f)**


**corresponde a (f∨e). Logo, ficamos a seguinte condicional: (f∨e)→(g∧e).**


**Observe que (f∨e)→(g∧e) claramente não é equivalente à proposição original (g∧e)→(f∨e), pois nesse caso**


**ambos os termos foram trocados de posição sem que ocorresse a negação deles. Logo, a condicional**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


183


216



<!-- Página 184 -->

**sugerida pelo item, (e∨f)→(g∧e), que corresponde a (f∨e)→(g∧e), não é equivalente à proposição original**


**(g∧e)→(f∨e).**


**Gabarito: ERRADO.**


**(CEBRASPE/CGDF/2023)**


**A sequência de valores V ou F, considerada no sentido vertical, de cima para baixo, da proposição lógica**


**R∨(Q∧P)(P∨R)∧(R∨Q), assumindo-se os valores de P, Q e R como os da tabela-verdade precedente, é**


a) V, V, V, V, V, V, V, V.


b) V, V, V, V, V, V, F, F.


c) V, V, F, F, V, V, F, F.


d) V, V, V, V, F, F, F, F.


**Comentários:**


Uma possível maneira de resolver essa questão seria construir a tabela-verdade. Observe, porém, que


**podemos resolver o problema com álgebra de proposições, fazendo uso da propriedade distributiva.**


Temos a seguinte bicondicional:


**R∨(Q∧P)(P∨R)∧(R∨Q)**


Veja que, aplicando algumas propriedades que aprendemos nessa aula no lado direito da bicondicional, será


**possível colocar "R∨" em evidência.**


**Inicialmente, pela propriedade comutativa, temos que (P∨R) corresponde a (R∨P). Ficamos com:**


**R∨(Q∧P)(R∨P)∧(R∨Q)**


**Pela propriedade distributiva, podemos colocar "R∨" em evidência. Ficamos com:**


**R∨(Q∧P)R∨(P∧Q)**


**Novamente, pela propriedade comutativa, temos que (P∧Q) corresponde a (Q∧P). Ficamos com a seguinte**


bicondicional:


**R∨(Q∧P)R∨(Q∧P)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


184


216



<!-- Página 185 -->

Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são equivalentes.


**Logo, ambas as parcelas da bicondicional sempre vão apresentar valores lógicos iguais. Consequentemente,**


**a bicondicional sempre será verdadeira. Trata-se, portanto, de uma tautologia.**


**Como temos uma tautologia, a sequência de valores será V, V, V, V, V, V, V, V. O gabarito, portanto, é letra**


**A.**


**Observação: é importante destacar que a intenção da banca era justamente que você utilizasse a**


**propriedade distributiva. Essa intenção pode ser verificada por meio da justificativa que ela deu para o**


gabarito da questão:


**Gabarito: Letra A.**


**(CEBRASPE/PCRO/2022) Considere a proposição a seguir.**


**P: Fico triste quando você pensa diferente de mim.**


**Assinale a opção que apresenta uma forma correta de se negar a proposição P.**


a) Pense igual a mim, ou fico triste.


b) Não fico triste apesar de você pensar diferente de mim.


c) Não fico triste quando você pensa diferente de mim.


d) Fico alegre quando você pensa igual a mim.


e) Fico triste quando você pensa igual a mim.


**Comentários:**


Sejam as proposições simples:


**p: "Você pensa diferente de mim."**


**f: "Fico triste."**


**Note que a proposição P corresponde à condicional p→f, pois o conectivo "quando" introduz o antecedente**


**"você pensa diferente de mim". Podemos escrever a proposição P das seguintes formas:**


**p→f: "Quando [você pensa diferente de mim], [fico triste]."**


**p→f: "Se [você pensa diferente de mim], então [fico triste]."**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


185


216



<!-- Página 186 -->

**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(p→f) ≡ p∧~f**


Logo, a negação requerida corresponde a:


**p∧~f: "[Você pensa diferente de mim] e [não fico triste]."**


**Veja que não temos exatamente essa proposição nas alternativas. Note, porém, que a alternativa A é uma**


**disjunção inclusiva (ou; ∨) e as alternativas C, D e E são condicionais, assim como a proposição original.**


**Como a negação de uma condicional é sempre uma conjunção (e; ∧), resta-nos apenas a alternativa B, que**


**é o gabarito da questão.**


**É importante lembrar que a conjunção "e" pode ser representada por meio de expressões adversativas ou**


**concessivas, como é o caso da expressão "apesar de". Veja que a alternativa B apresenta como negação a**


**proposição ~f∧p:**


**~f∧p: "[Não fico triste] apesar de [você pensar diferente de mim]."**


**Note que essa forma de se negar p→f está correta. Isso porque, por meio da propriedade comutativa, a**


**negação que obtivemos, p∧~f, é equivalente ~f∧p. Logo, o gabarito da questão é a letra B.**


**Gabarito: Letra B.**


**(CEBRASPE/POLITEC RO/2022)**


**Considere que as proposições lógicas simples sejam representadas por letras maiúsculas e os símbolos**


**lógicos usuais sejam representados de acordo com a tabela precedente.**


**Considerando a tabela anterior e as informações a ela relacionadas, é correto afirmar que a proposição**


**lógica ~(((Q∨R)∧T)⇒(P∧S)) é equivalente à proposição lógica**


a) ~((Q∨R)∧T)∨~(P∧S)).


b) ((Q∧T)∨(R∧T))∧(~P∨~S).


c) ~((Q∨R)∧T) ⇒ ~(P∧S)).


d) ~(P∧S) ⇒ ~((Q∨R)∧T).


e) ~(P∧S) ⇒ ~((Q∨T)∧(R∨T)).


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


186


216



<!-- Página 187 -->

**Comentários:**


Originalmente temos a seguinte negação de uma condicional:


**~(((Q∨R)∧T)→(P∧S))**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**• Nega-se o segundo termo.**


Para o caso em questão, temos:


**~(((Q∨R)∧T)→(P∧S)) ≡ ((Q∨R)∧T)∧~(P∧S)**


**Note que a negação da conjunção (P∧S), dada por ~(P∧S), pode ser desenvolvida por De Morgan e**


**corresponde a (~P∨~S). Ficamos com:**


**~(((Q∨R)∧T)→(P∧S)) ≡ ((Q∨R)∧T)∧(~P∨~S)**


Observando as alternativas, veja que obtivemos algo que se parece com a alternativa B. Para chegar nessa


**alternativa, precisamos desenvolver o termo ((Q∨R)∧T).**


**Aplicando a propriedade comutativa, temos:**


**((Q∨R)∧T) ≡ (T∧(Q∨R))**


**Podemos aplicar a propriedade distributiva em "T∧". Ficamos com:**


**((Q∨R)∧T) ≡ ((T∧Q)∨(T∧R))**


**Aplicando a propriedade comutativa em (T∧Q), obtemos (Q∧T). Da mesma forma, aplicando a propriedade**


**comutativa em (T∧R), obtemos (R∧T). Ficamos com:**


**((Q∨R)∧T) ≡ ((Q∧T)∨(R∧T))**


**Substituindo o termo ((Q∨R)∧T) pelo termo ((Q∧T)∨(R∧T)) na equivalência ~(((Q∨R)∧T)→(P∧S)) ≡**


**((Q∨R)∧T)∧(~P∨~S), obtemos:**


**~(((Q∨R)∧T)→(P∧S)) ≡ ((Q∧T)∨(R∧T))∧(~P∨~S)**


**Portanto, a proposição original é equivalente à apresentada na alternativa B.**


**Gabarito: Letra B.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


187


216



<!-- Página 188 -->

**(CEBRASPE/TRT8/2022) Considere que as proposições lógicas simples sejam representadas por letras**


**maiúsculas e que os símbolos lógicos usuais sejam representados de acordo com a tabela a seguir.**


**Nessa situação hipotética, a proposição lógica**


**((P∨Q)∧R)⇒(S∨T)**


**é equivalente à proposição lógica**


a) (((P∨Q)∧R)⇒S)∨(((P∨Q)∧R)⇒T).


b) ((P∧Q)∨R)⇒~(S∨T).


c) (~(P∧Q)∨~R)⇒~(S∨T).


d) ~(S∨T)⇒(~P∨~Q)∧~R).


e) (~S∧~T)⇒~(Q∧R)∧~(P∧R).


**Comentários:**


Originalmente temos a seguinte condicional:


**((P∨Q)∧R)→(S∨T)**


**Note que todas as alternativas apresentam condicionais como possíveis respostas. Uma estratégia**


**interessante para esse problema consiste em utilizar a equivalência contrapositiva, que transforma uma**


**condicional em outra condicional: p→q ≡ ~q→~p. Para aplicar essa equivalência, devemos realizar o**


seguinte procedimento:


**• Invertem-se as posições do antecedente e do consequente; e**


**• Negam-se ambos os termos da condicional.**


Para o caso em questão, temos:


**((P∨Q)∧R)→(S∨T) ≡ ~(S∨T)→~((P∨Q)∧R)**


**Veja que a alternativa D apresenta ~(S∨T) no antecedente. Além disso, a alternativa E apresenta ~(S∨T)**


**desenvolvida por De Morgan, que corresponde a (~S∧~T). Logo, temos duas alternativas que são fortes**


candidatas a serem o gabarito.


**Desenvolvendo o antecedente ~(S∨T) por De Morgan, temos:**


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→~((P∨Q)∧R)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


188


216



<!-- Página 189 -->

**Vamos tentar chegar na alternativa E desenvolvendo o consequente ~((P∨Q)∧R) de modo a se chegar em**


**~(Q∧R)∧~(P∧R).**


**Aplicando a propriedade comutativa em (P∨Q)∧R, podemos tocar (P∨Q) e R de posição. Ficamos com:**


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→~(R∧(P∨Q))**


**Aplicando a propriedade distributiva em R∧(P∨Q), temos:**


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→~((R∧P)∨(R∧Q))**


**Aplicando a propriedade comutativa em (R∧P) e em (R∧Q), obtemos (P∧R) e (Q∧R). Ficamos com:**


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→~((P∧R)∨(Q∧R))**


**Veja que ~((P∧R)∨(Q∧R))) pode ser desenvolvida por De Morgan: negam-se ambas as parcelas e troca-se o**


**"ou" pelo "e". Ficamos com:**


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→~(P∧R)∧~(Q∧R)**


**Podemos aplicar a propriedade comutativa em ~(P∧R)∧~(Q∧R), trocando ~(P∧R) e ~(Q∧R) de posição.**


Ficamos com:


**((P∨Q)∧R)→(S∨T) ≡ (~S∧~T)→ ~(Q∧R)∧~(P∧R)**


**Logo, a proposição original é equivalente a (~S∧~T)→~(Q∧R)∧~(P∧R).**


**Gabarito: Letra E.**


**(CEBRASPE/DEPEN/2021) Com relação a lógica proposicional, julgue o item a seguir.**


**Uma tautologia é uma proposição composta em que seu valor lógico será sempre verdadeiro,**


**independentemente do valor lógico das proposições que a estruturam. Nesse sentido, considerando-se p**


**e q como proposições, a proposição composta p∧q~(p→~q) é uma tautologia.**


**Comentários:**


Originalmente, temos a seguinte bicondicional:


**p∧q~(p→~q)**


**Observe que a segunda parcela, dada por ~(p→~q), é a negação de uma condicional.**


**Para realizar a negação de uma condicional, usa-se a equivalência ~(p→q) ≡ p∧~q. Para aplicar essa**


equivalência, devemos seguir o seguinte procedimento:


**• Mantém-se o primeiro termo;**


**• Troca-se a condicional (→) pela conjunção (∧); e**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


189


216



<!-- Página 190 -->

**• Nega-se o segundo termo.**


**Portanto, ~(p→~q) é equivalente a p∧~(~q), que corresponde a p∧q. Logo, ficamos com a seguinte**


bicondicional:


**p∧qp∧q**


Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são iguais. Logo,


**ambas as parcelas da bicondicional sempre vão apresentar o mesmo valor lógico. Consequentemente, a**


**bicondicional sempre será verdadeira. Trata-se, portanto, de uma tautologia**


**Gabarito: CERTO.**


**(CEBRASPE/CBMAL/2021) Considerando os conectivos lógicos usuais, assumindo que as letras**


**maiúsculas representam proposições lógicas e considerando que o símbolo ~ representa a negação, julgue**


**o item a seguir, relacionados à lógica proposicional.**


**A expressão ~(P∧(~Q))(Q∨(~P)) é uma tautologia.**


**Comentários:**


Originalmente, temos a seguinte bicondicional:


**~(P∧(~Q))(Q∨(~P))**


**Observe que a primeira parcela, dada por ~(P∧(~Q)), é a negação de uma conjunção. Para negar uma**


**conjunção, podemos utilizar De Morgan: negam-se ambas as parcelas e troca-se o "e" pelo "ou". Ficamos**


com:


**~(P∧(~Q)) ≡ ((~P)∨~(~Q))**


**A dupla negação da proposição simples Q corresponde à proposição original. Logo, temos:**


**~(P∧(~Q)) ≡ ((~P)∨Q)**


**Substituindo na bicondicional a parcela ~(P∧(~Q)) pelo equivalente ((~P)∨Q), ficamos com:**


**((~P)∨Q)(Q∨(~P))**


**Pela propriedade comutativa, note que podemos trocar de posição as parcelas da disjunção inclusiva**


**(Q∨(~P)), ficando com ((~P)∨Q). Portanto, a bicondicional original pode ser reescrita da seguinte forma:**


**((~P)∨Q)((~P)∨Q)**


Veja que a bicondicional original corresponde a uma bicondicional em que as duas parcelas são iguais. Logo,


**ambas as parcelas da bicondicional sempre vão apresentar o mesmo valor lógico. Consequentemente, a**


**bicondicional sempre será verdadeira. Trata-se, portanto, de uma tautologia**


**Gabarito: CERTO.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


190


216



<!-- Página 191 -->

# LISTA DE QUESTÕES – CEBRASPE


### Equivalências lógicas


As questões estão divididas em cinco tópicos:


**• Equivalências fundamentais**


**• Negações lógicas**


**• Questões com mais de um item**


**• Questões com mais de uma equivalência**


**• Outras equivalências e negações**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


191


216



<!-- Página 192 -->

### Equivalências fundamentais


**(CEBRASPE/SEFAZ AC/2024) Assinale a opção em que é corretamente apresentada uma proposição que**


**é logicamente equivalente à proposição “Se não há débito fiscal, então não há cobrança”.**


a) Há débito fiscal e há cobrança.


b) Não há débito fiscal ou não há cobrança.


c) Há débito fiscal ou não há cobrança.


d) Não há débito fiscal ou há cobrança.


e) Não há débito fiscal e não há cobrança.


**(CEBRASPE/SEFAZ AC/2024) Uma criança deseja ficar brincando no parquinho. A mãe diz ao filho:**


**— “Filho, não quero que se molhe. Quando começar a chover ou chegar uma criança grande, vamos**


**embora. Não pise na água ou vamos embora.”**


**Após alguns minutos, a mãe tomou a criança pela mão e eles foram embora.**


**Ainda considerando o texto, assinale a opção em que está apresentada uma exortação que, sob o ponto**


**de vista lógico, tenha o mesmo significado daquela feita pela mãe em “Não pise na água ou vamos**


**embora”.**


a) Se não pisar na água, não vamos embora.


b) Não pise na água e não vamos embora.


c) Pise na água e vamos embora.


d) Não pise na água e vamos embora.


e) Se pisar na água, vamos embora.


**(CEBRASPE/ANA/2024) P5: Se o habitador artificial se romper antes de chegar o socorro, eu implodo.**


**P5 é equivalente a “Se eu não implodi, o habitador artificial não se rompeu antes de chegar o socorro”.**


**(CEBRASPE/PC PE/2024) P: “Se não preciso tentar roubá-lo, não cometi esse crime.”**


**Assinale a opção em que está apresentada uma proposição equivalente a P.**


a) “Preciso tentar roubá-lo, mas não cometi esse crime.”


b) “Precisava tentar roubá-lo e cometi esse crime.”


c) “Se não cometi esse crime, não preciso tentar roubá-lo.”


d) “Preciso tentar roubá-lo ou não cometi esse crime.”


e) “Se preciso tentar roubá-lo, cometi esse crime.”


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


192


216



<!-- Página 193 -->

**(CEBRASPE/SERPRO/2023) P4: Se não há prova sem nome nos arquivos do professor, então o aluno**


**não se esqueceu de colocar seu nome na prova.**


**A proposição P4 é equivalente a “Se o aluno não se esqueceu de colocar seu nome na prova, então não**


**há prova sem nome nos arquivos do professor”.**


**(CEBRASPE/PC DF/2021) Com relação a estruturas lógicas, lógica de argumentação e lógica**


**proposicional, julgue o item subsequente.**


**A proposição “Se Paulo está mentindo, então Maria não está mentindo” é equivalente à proposição “Se**


**Maria está mentindo, então Paulo não está mentindo”.**


**(CEBRASPE/PM TO/2021) A proposição “Se André é culpado então Bruno não é suspeito” é equivalente**


**à**


a) “Se Bruno é suspeito então André é inocente”.


b) “Se Bruno não é suspeito então André é culpado”.


c) “Se Bruno é suspeito então André não é inocente”.


d) “Se André é inocente então Bruno é culpado”.


e) “Se André não é culpado então Bruno é suspeito”.


**(CEBRASPE/SEFAZ AL/2020) P: "Se o trabalho dos servidores públicos que atuam no setor Alfa fica**


**prejudicado, então os servidores públicos que atuam nesse setor padecem.".**


**A proposição P é equivalente à proposição “Se os servidores públicos que atuam nesse setor não**


**padecem, então o trabalho dos servidores públicos que atuam no setor Alfa não fica prejudicado.”**


**(CEBRASPE/EMAP/2018) Julgue o item seguinte, relativo à lógica proposicional e de argumentação.**


**A proposição “Se Sônia é baixa, então Sônia pratica ginástica olímpica.” é logicamente equivalente à**


**sentença “Se Sônia é alta, então Sônia não pratica ginástica olímpica.”**


**(CEBRASPE/PF/2018) P: “A nomeação do novo servidor público ocorre para reposição de vacância em**


**área essencial, ou o candidato aprovado não será nomeado”.**


**A proposição P é logicamente equivalente à proposição: “Se não for para reposição de vacância em área**


**essencial, então o candidato aprovado não será nomeado”.**


**(CEBRASPE/ANVISA/2016) Considerando os símbolos normalmente usados para representar os**


**conectivos lógicos, julgue os itens seguintes, relativos a lógica proposicional e à lógica de argumentação.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


193


216



<!-- Página 194 -->

**Nesse sentido, considere, ainda, que as proposições lógicas simples sejam representadas por letras**


**maiúsculas.**


**A sentença "Alberto é advogado, pois Bruno não é arquiteto" é logicamente equivalente à sentença**


**"Bruno é arquiteto, pois Alberto não é advogado".**


**(CEBRASPE/TRE-GO/2015) P: Se L for um triângulo retângulo em que a medida da hipotenusa seja**


**igual a c e os catetos meçam a e b, então c2 = a2 + b2.**


**Julgue o item que se segue, acerca de lógica proposicional.**


**A proposição P será equivalente à proposição (¬R) ∨ S, desde que R e S sejam proposições**


**convenientemente escolhidas.**


**(CEBRASPE/TJ-SE/2014) Considerando que P seja a proposição “Se os seres humanos soubessem se**


**comportar, haveria menos conflitos entre os povos”, julgue o item seguinte.**


**A proposição P é logicamente equivalente à proposição “Se houvesse menos conflitos entre os povos, os**


**seres humanos saberiam se comportar”.**


**(CEBRASPE/MDIC/2014) A proposição “Se o interessado der três passos, alugará a pouca distância**


**uma loja por um valor baixo” é equivalente à proposição “Se o interessado não der três passos, não**


**alugará a pouca distância uma loja por um valor baixo”.**


**(CEBRASPE/CEF/2014) Considerando a proposição “Se Paulo não foi ao banco, ele está sem dinheiro”,**


**julgue o item seguinte.**


**A proposição em apreço equivale à proposição “Paulo foi ao banco e está sem dinheiro”.**


**(CEBRASPE/CAM DEP/2014) C: O candidato X me dará um agrado antes da eleição ou serei atingido**


**por uma benfeitoria que ele fizer depois de eleito.**


**A proposição C é equivalente à seguinte proposição: “Se o candidato X não me der um agrado antes da**


**eleição, serei atingido por uma benfeitoria que ele fizer após ser eleito”.**


**(CEBRASPE/TRT17/2013) Considerando a proposição P: “Se estiver sob pressão dos corruptores ou**


**diante de uma oportunidade com baixo risco de ser punido, aquele funcionário público será leniente**


**com a fraude ou dela participará”, julgue o item seguinte relativo à lógica sentencial.**


**A proposição P é equivalente a “Se aquele funcionário público foi leniente com a fraude ou dela**


**participou, então esteve sob pressão dos corruptores ou diante de uma oportunidade com baixo risco de**


**ser punido”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


194


216



<!-- Página 195 -->

### Negações lógicas


**(CEBRASPE/ANA/2024) P4: Se o reciclador de água estragar antes de chegar o socorro, eu morro de**


**sede.**


**A negação de P4 pode ser corretamente expressa por “O reciclador de água estragou antes de chegar o**


**socorro, mas eu não morri de sede”.**


**(CEBRASPE/FINEP/2024) Assinale a opção que apresenta a negação da proposição: Paguei o café da**


**manhã com o cartão de débito e o almoço com o cartão de crédito.**


a) Paguei o café da manhã com o cartão de crédito e não paguei o almoço com o cartão de débito.


b) Paguei o almoço com o cartão de débito e o café da manhã com o cartão de crédito.


c) Não paguei o café da manhã com o cartão de débito nem o almoço com o cartão de crédito.


d) Não paguei o café da manhã com o cartão de débito e o almoço com o cartão de crédito.


e) Não paguei o café da manhã com o cartão de débito ou o almoço com o cartão de crédito.


**(CEBRASPE/POLC AL/2023) Considerando os conectivos lógicos usuais e assumindo que as letras**


**maiúsculas representam proposições lógicas, julgue o item seguinte, relativo à lógica proposicional.**


**A negação da sentença "Se eu me alimento de forma saudável, então terei uma boa qualidade de vida no**


**período da terceira idade" corresponde à sentença "Se eu não me alimento de forma saudável, então**


**não terei uma boa qualidade de vida no período da terceira idade".**


**(CEBRASPE/SERPRO/2023) P6: Se a assinatura do aluno não consta da lista de presença do dia da**


**prova, então o aluno não fez a prova.**


**A negação da proposição P6 pode ser corretamente expressa por “a assinatura do aluno não consta da**


**lista de presença do dia da prova, mas o aluno não deixou de fazer a prova”.**


**(CEBRASPE/TRT 8/2023) Considere-se a seguinte proposição P.**


**P: “O juiz atendeu ao pedido do promotor e determinou a suspensão do porte de arma do suspeito."**


**Assinale a opção que indica corretamente a negação da proposição P:**


a) O juiz não atendeu ao pedido do promotor ou não determinou a suspensão do porte de arma do


suspeito.


b) O juiz atendeu ao pedido do promotor, mas não determinou a suspensão do porte de arma do suspeito.


c) Ou o juiz não atendeu ao pedido do promotor ou não determinou a suspensão do porte de arma do


suspeito.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


195


216



<!-- Página 196 -->

d) O juiz não atendeu ao pedido do promotor, mas determinou a suspensão do porte de arma do suspeito.


e) O juiz não atendeu ao pedido do promotor e não determinou a suspensão do porte de arma do suspeito.


**(CEBRASPE/EMPREL/2023) O diálogo a seguir apresenta uma discussão sobre futebol.**


**Alvin: Seu time é muito ruim...**


**Bruno: Você está errado, pois meu time é multicampeão de inúmeros torneios.**


**Alvin: [seu time] nunca foi campeão da Champions League.**


**Bruno: [meu time] foi campeão da Champions League todas as vezes que disputou esse campeonato.**


**Assinale a opção que apresenta corretamente uma negação da proposição “Se nunca foi campeão da**


**Champions League, seu time é muito ruim”.**


a) Se sempre foi campeão da Champions League, seu time é muito bom.


b) Se nunca foi campeão da Champions League, seu time não é muito ruim.


c) Se seu time não é muito ruim, ele sempre foi campeão da Champions League.


d) Nunca foi campeão da Champions League, mas seu time não é muito ruim.


e) Mesmo seu time sendo muito bom, ele nunca será campeão da Champions League.


**(CEBRASPE/SERPRO/2023) A negação da proposição “o aluno deixou de fazer a prova, esqueceu-se de**


**colocar seu nome na prova ou o professor perdeu a prova dele” pode ser corretamente expressa por “o**


**aluno não deixou de fazer a prova, não se esqueceu de colocar seu nome na prova e o professor não**


**perdeu a prova dele”.**


**(CEBRASPE/TJ CE/2023) Supondo que P represente a afirmação "Há 250 artigos na constituição**


**brasileira" e que Q seja a afirmação "No Brasil existem mais de 34 mil leis", assinale a opção em que é**


**apresentada a simbolização correta para a afirmação "Não há 250 artigos na constituição brasileira e no**


**Brasil não existem mais de 34 mil leis".**


a) ~(P∨Q)


b) ~(P→Q)


c) ~(P∧Q)


d) ~P∧Q


e) ~P∨~Q


**(CEBRASPE/FNDE/2023) As leis de Morgan garantem que a expressão ~(P∧(~R))∨(~Q) seja**


**equivalente a ~((R∨(~P))∧Q).**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


196


216



<!-- Página 197 -->

**(CEBRASPE/PC RO/2022) Assinale a opção que apresenta a negação da proposição "o candidato**


**subestimou a inteligência dos adversários e não gostou do que viu".**


a) O candidato não subestimou a inteligência dos adversários e gostou do que viu.


b) O candidato superestimou a inteligência dos adversários ou gostou do que viu.


c) O candidato não subestimou a inteligência dos adversários e não gostou do que viu.


d) O candidato não subestimou a inteligência dos adversários ou gostou do que viu.


e) O candidato não subestimou a inteligência dos adversários ou não gostou do que viu.


**(CEBRASPE/PC RO/2022) P: Se não houver uma virada nos números, nem uma situação de empate**


**técnico, não há concessão possível.**


**Assinale a opção que apresenta uma forma correta de negar a proposição P.**


a) Se houver uma virada nos números ou uma situação de empate técnico, há concessão possível.


b) Não há uma virada nos números, nem uma situação de empate técnico, mas há concessão possível.


c) Se houver uma virada nos números e uma situação de empate técnico, há concessão possível.


d) Se não houver concessão possível, não há uma virada nos números, nem uma situação de empate


técnico.


e) Há uma virada nos números ou uma situação de empate técnico, mas não há concessão possível.


**(CEBRASPE/MP TCE-SC/2022) P2: Nunca serei bom, e isso não é mau.**


**A proposição P2 é equivalente à negação de “se nunca serei bom, isso é mau”.**


**(CEBRASPE/INSS/2022) A negação da proposição “meu filho lembrou-se de mim e quer ser lembrado**


**por mim” pode ser expressa por “meu filho não se lembrou de mim nem quer ser lembrado por mim”.**


**(CEBRASPE/PETROBRAS/2022) Acerca de lógica matemática, julgue o item a seguir.**


**A negativa da sentença composta “Se o preço está elevado, então a compra não será realizada.” é “O**


**preço está elevado e a compra será realizada.”.**


**(CEBRASPE/PC PB/2022) Assinale a opção que apresenta uma proposição que seja logicamente**


**equivalente à negação da seguinte proposição: “Se João participar do concurso e discursar, ele será**


**premiado”.**


a) “Se João não participar do concurso e não discursar, ele não será premiado”.


b) “Se João não participar do concurso e não discursar, ele será premiado”.


c) “João participará do concurso e discursará, mas ele não será premiado”.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


197


216



<!-- Página 198 -->

d) “João não será premiado, não participará do concurso ou não discursará”.


e) “João participará do concurso, discursará e será premiado”.


**(CEBRASPE/TC-DF/2021) Considerando que P e Q sejam, respectivamente, as proposições “Ausência**


**de evidência de um crime não é evidência da ausência do crime.” e “Se não há evidência, não há crime.”,**


**julgue a seguir.**


**A negação da proposição Q pode ser corretamente expressa por “Não há evidência, mas há crime.”.**


**(CEBRASPE/SEFAZ-AL/2020) A negação da proposição “Os servidores públicos que atuam nesse setor**


**padecem e os beneficiários dos serviços prestados por esse setor padecem.” é corretamente expressa**


**por “Os servidores públicos que atuam nesse setor não padecem e os beneficiários dos serviços**


**prestados por esse setor não padecem.”**


**(CEBRASPE/COGE-CE/2019) P1: Se os recursos foram aplicados em finalidade diversa da prevista ou se**


**a obra foi superfaturada, então a prestação de contas da prefeitura não foi aprovada.**


**Assinale a opção correspondente à proposição equivalente à negação da proposição P1.**


a) “Os recursos foram aplicados em finalidade diversa da prevista ou a obra foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


b) “Os recursos foram aplicados em finalidade diversa da prevista e a obra foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


c) “Os recursos não foram aplicados em finalidade diversa da prevista e a obra não foi superfaturada, mas a


prestação de contas da prefeitura foi aprovada”.


d) “Se os recursos não foram aplicados em finalidade diversa da prevista e a obra não foi superfaturada,


então a prestação de contas da prefeitura foi aprovada”.


e) “Se a prestação de contas da prefeitura foi aprovada, então os recursos não foram aplicados em


finalidade diversa da prevista e a obra não foi superfaturada”.


**(CEBRASPE/SEFAZ-RS/2018) A negação da proposição “O IPTU, eu pago parcelado; o IPVA, eu pago**


**em parcela única” pode ser escrita como**


a) “Eu pago o IPTU em parcela única ou pago o IPVA parcelado”.


b) “Eu não pago o IPTU parcelado e não pago o IPVA em parcela única”.


c) “Eu não pago o IPTU parcelado e pago o IPVA parcelado”.


d) “Eu não pago o IPTU parcelado ou não pago o IPVA em parcela única”.


e) “Eu pago o IPTU em parcela única e pago o IPVA parcelado”.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


198


216



<!-- Página 199 -->

**(CEBRASPE/PC MA/2018) A qualidade da educação dos jovens sobe ou a sensação de segurança da**


**sociedade diminui.**


**Assinale a opção que apresenta uma proposição que constitui uma negação da proposição.**


a) A qualidade da educação dos jovens não sobe e a sensação de segurança da sociedade não diminui.


b) A qualidade da educação dos jovens desce ou a sensação de segurança da sociedade aumenta.


c) A qualidade da educação dos jovens não sobe ou a sensação de segurança da sociedade não diminui.


d) A qualidade da educação dos jovens sobe e a sensação de segurança da sociedade diminui.


e) A qualidade da educação dos jovens diminui ou a sensação de segurança da sociedade sobe.


**(CEBRASPE/EBSERH/2018) A respeito de lógica proposicional, julgue o item que se segue.**


**A negação da proposição “Se o fogo for desencadeado por curto-circuito no sistema elétrico, será**


**recomendável iniciar o combate às chamas com extintor à base de espuma.” é equivalente à proposição**


**“O fogo foi desencadeado por curto-circuito no sistema elétrico e não será recomendável iniciar o**


**combate às chamas com extintor à base de espuma.”**


**(CEBRASPE/ANVISA/2016) Julgue o seguinte item, relativo a raciocínio lógico, a princípios de**


**contagem e probabilidade e a operações com conjuntos.**


**A sentença "Se João tem problemas cardíacos, então ele toma remédios que controlam a pressão." pode**


**ser corretamente negada pela sentença "João tem problemas cardíacos e ele não toma remédios que**


**controlam a pressão".**


**(CEBRASPE/MPOG/2015) Considerando a proposição P: “Se João se esforçar o bastante, então João**


**conseguirá o que desejar”, julgue o item a seguir.**


**A negação da proposição P pode ser corretamente expressa por “João não se esforçou o bastante, mas,**


**mesmo assim, conseguiu o que desejava”.**


**(CEBRASPE/MEC/2014) A negação da proposição “O candidato é pós-graduado ou sabe falar inglês”**


**pode ser corretamente expressa por “O candidato não é pós-graduado nem sabe falar inglês”.**


**(CEBRASPE/MDIC/2014) A negação da proposição “A Brasil Central é uma das ruas mais**


**movimentadas do centro da cidade e lá o preço dos aluguéis é alto” está corretamente expressa por “A**


**Brasil Central não é uma das ruas mais movimentadas do centro da cidade ou lá o preço dos aluguéis não**


**é alto”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


199


216



<!-- Página 200 -->

**(CEBRASPE/TRE MS/2013) A negação da proposição “Crescer além de certo porte é um ótimo negócio**


**para empresários, mas um mau negócio para o mundo” é equivalente a**


a) Crescer além de certo porte não é um ótimo negócio para empresários ou não é um mau negócio para o


mundo.


b) Não crescer além de certo porte é um ótimo negócio para empresários, mas um mau negócio para o


mundo.


c) Não crescer além de certo porte não é um ótimo negócio para empresários, mas um mau negócio para o


mundo.


d) Não crescer além de certo porte não é um ótimo negócio para empresários, nem um mau negócio para o


mundo.


e) Crescer além de certo porte não é um ótimo negócio para empresários, nem um mau negócio para o


mundo.


**(CEBRASPE/SERPRO/2013) A negação da proposição “O síndico troca de carro ou reforma seu**


**apartamento” pode ser corretamente expressa por “O síndico não troca de carro nem reforma seu**


**apartamento”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


200


216



<!-- Página 201 -->

### Questões com mais de um item


**Texto para as próximas questões**


Suponha que seja válida a seguinte proposição P.


P: “Se em 2024 a Lei 1 for revogada ou a Lei 2 for aprovada, então Felipe se aposentará em 2025.”


Considerando que a aprovação da Lei 2 não revogue a Lei 1 e que a revogação da Lei 1 não resulte na


aprovação da Lei 2, julgue os próximos itens, relativos à proposição P.


**(CEBRASPE/CNJ/2024) Se em 2024 a Lei 1 for revogada, mas a Lei 2 não for aprovada, então Felipe**


**não se aposentará em 2025.**


**(CEBRASPE/CNJ/2024) Se em 2025 Felipe se aposentar, então é correto afirmar que em 2024 a Lei 1**


**foi revogada ou a Lei 2, aprovada.**


**Texto para as próximas questões**


Considere as proposições P1, P2 e P3 a seguir e a conclusão C subsequente.


P1: “Se o fiador toma uma decisão que prejudica as finanças do devedor, este fica sem condições de pagar


a dívida.”


P2: “Se o devedor fica sem condições de pagar a dívida, o fiador é chamado a quitar o débito.”


P3: “Se o fiador é chamado a quitar o débito, suas finanças ficam prejudicadas.”


C: “Se o fiador toma uma decisão que prejudica as finanças do devedor, as finanças do fiador ficam


prejudicadas.”


Tendo como referência essas proposições e a referida conclusão, julgue o item a seguir, à luz da lógica


sentencial.


**(CEBRASPE/MP TCE-SC/2022) A proposição P3 é logicamente equivalente a “Se as finanças do fiador**


**não ficam prejudicadas, ele não é chamado a quitar o débito.”.**


**(CEBRASPE/MP TCE-SC/2022) “O fiador é chamado a quitar o débito, mas suas finanças não ficam**


**prejudicadas.” é uma maneira adequada de se negar a proposição P3.**


**Texto para as próximas questões**


P: “Eu aceito o risco ou perco a chance”.


Acerca da proposição P, julgue o item a seguir.


**(CEBRASPE/BNB/2022) A proposição “Se aceito o risco, perco a chance” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se perco a chance, aceito o risco” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se não aceito o risco, perco a chance” é equivalente a P.**


**(CEBRASPE/BNB/2022) A proposição “Se não perco a chance, aceito o risco” é equivalente a P.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


201


216



<!-- Página 202 -->

**(CEBRASPE/BNB/2022) A proposição “Eu não aceito o risco e não perco a chance” é equivalente a P.**


**Texto para as próximas questões**


Considere as proposições lógicas P e Q, a seguir, a respeito de um condômino chamado Marcos.


P: “Se Marcos figura no quadro de associados e está com os pagamentos em dia, então ele tem direito a


receber os benefícios providos pela associação de moradores de seu condomínio.”∙


Q: “Marcos não figura no quadro de associados, mas ele está com os pagamentos em dia.”


Tendo como referência essas proposições, julgue os itens a seguir.


**(CEBRASPE/SEFAZ AL/2021) Considerando-se verdadeira a proposição P, é correto concluir que, se**


**Marcos não tem direito a receber os benefícios providos pela associação de moradores de seu**


**condomínio, então, necessariamente, ele não figura no quadro de associados nem está com os**


**pagamentos em dia.**


**(CEBRASPE/SEFAZ AL/2021) A proposição P é equivalente à proposição “Se Marcos não figura no**


**quadro de associados ou não está com os pagamentos em dia, então ele não tem direito a receber os**


**benefícios providos pela associação de moradores de seu condomínio.”.**


**(CEBRASPE/SEFAZ AL/2021) A proposição P é equivalente à proposição “Se Marcos tem direito a**


**receber os benefícios providos pela associação de moradores de seu condomínio, então ele figura no**


**quadro de associados e está com os pagamentos em dia.”.**


**(CEBRASPE/SEFAZ AL/2021) A proposição Q é uma negação da proposição “Se Marcos está com os**


**pagamentos em dia, então ele figura no quadro de associados.”.**


**Texto para as próximas questões**


P1: Se a fiscalização foi deficiente, as falhas construtivas não foram corrigidas.


P2: Se as falhas construtivas foram corrigidas, os mutuários não tiveram prejuízos.


P3: A fiscalização foi deficiente.


C: Os mutuários tiveram prejuízos.


Considerando um argumento formado pelas proposições precedentes, em que C é a conclusão, e P1 a P3


são as premissas, julgue os itens a seguir.


**(CEBRASPE/PF/2021) A proposição P1 é equivalente a “Não é verdade que a fiscalização foi deficiente**


**e que as falhas construtivas foram corrigidas”.**


**(CEBRASPE/PF/2021) Uma negação correta da proposição P1 pode ser expressa por: “Se a fiscalização**


**não foi deficiente, as falhas construtivas foram corrigidas”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


202


216


==3d76e4==



<!-- Página 203 -->

**(CEBRASPE/PF/2021) A proposição P2 é equivalente a “Se as falhas construtivas não foram corrigidas,**


**os mutuários tiveram prejuízos”.**


**Texto para as próximas questões**


Julgue os seguintes itens, considerando a proposição P: “Se o responsável pela indicação fizer sua parte e


seus aliados trabalharem duro, vencerão.”.


**(CEBRASPE/MJSP/2021) A proposição P é equivalente a “Se não vencermos, o responsável pela**


**indicação não terá feito sua parte ou seus aliados não terão trabalhado duro.”.**


**(CEBRASPE/MJSP/2021) A negação da proposição P pode ser expressa por “Se o responsável pela**


**indicação não fizer sua parte ou seus aliados não trabalharem duro, não vencerão.”.**


**Texto para as próximas questões**


Considerando a proposição P: “Se o servidor gosta do que faz, então o cidadão-cliente fica satisfeito”,


julgue os itens a seguir.


**(CEBRASPE/SEFAZ DF/2020) A proposição P é logicamente equivalente à seguinte proposição: “Se o**


**cidadão-cliente não fica satisfeito, então o servidor não gosta do que faz”.**


**(CEBRASPE/SEFAZ DF/2020) A proposição “O servidor não gosta do que faz, ou o cidadão-cliente não**


**fica satisfeito” é uma maneira correta de negar a proposição P.**


**Texto para as próximas questões**


Julgue os itens, considerando a proposição P a seguir.


P: “O bom jornalista não faz reportagem em benefício próprio nem deixa de fazer aquela que prejudique


seus interesses”.


**(CEBRASPE/PF/2018) A proposição P é logicamente equivalente à proposição: “Não é verdade que o**


**bom jornalista faça reportagem em benefício próprio ou que deixe de fazer aquela que prejudique seus**


**interesses”.**


**(CEBRASPE/PF/2018) A negação da proposição P está corretamente expressa por: “O bom jornalista**


**faz reportagem em benefício próprio e deixa de fazer aquela que não prejudique seus interesses”.**


**(CEBRASPE/PF/2018) A negação da proposição P está corretamente expressa por: “Se o bom**


**jornalista não faz reportagem em benefício próprio, então ele deixa de fazer aquela reportagem que**


**prejudica seus interesses”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


203


216



<!-- Página 204 -->

**Texto para as próximas questões**


Considerando a proposição P: “Se João se esforçar o bastante, então João conseguirá o que desejar”, julgue


os itens a seguir.


**(CEBRASPE/MPOG/2015) A proposição “João não se esforça o bastante ou João conseguirá o que**


**desejar” é logicamente equivalente à proposição P.**


**(CEBRASPE/MPOG/2015) A proposição “Se João não conseguiu o que desejava, então João não se**


**esforçou o bastante” é logicamente equivalente à proposição P.**


**Texto para as próximas questões**


Considere a proposição P a seguir.


P: Se não condenarmos a corrupção por ser imoral ou não a condenarmos por corroer a legitimidade da


democracia, a condenaremos por motivos econômicos.


Tendo como referência a proposição apresentada, julgue os itens seguintes.


**(CEBRASPE/TC-DF/2014) A proposição P é logicamente equivalente à proposição “Se não**


**condenarmos a corrupção por motivos econômicos, a condenaremos por ser imoral e por corroer a**


**legitimidade da democracia”.**


**(CEBRASPE/TC-DF/2014) A proposição P é logicamente equivalente à proposição “Condenaremos a**


**corrupção por ser imoral ou por corroer a legitimidade da democracia ou por motivos econômicos”.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


204


216



<!-- Página 205 -->

### Questões com mais de uma equivalência


**(CEBRASPE/SEFAZ AC/2024) P6: “Se houver incerteza sobre os impactos nos planos de longo prazo da**


**empresa, o investidor ficará receoso e a ação da empresa ficará volátil.”**


**Assinale a opção que corresponde a uma proposição equivalente, sob o ponto de vista lógico, à**


**proposição P6.**


a) Se o investidor ficou receoso e a ação da empresa ficou volátil, houve incerteza sobre os impactos nos


planos de longo prazo da empresa.


b) Se o investidor não ficou receoso ou a ação da empresa não ficou volátil, não houve incerteza sobre os


impactos nos planos de longo prazo.


c) Se o investidor ficou receoso ou a ação da empresa ficou volátil, houve incerteza sobre os impactos nos


planos de longo prazo da empresa.


d) Se não houver incerteza sobre os impactos nos planos de longo prazo da empresa, o investidor não


ficará receoso e a ação da empresa não ficará volátil.


e) Houve incerteza sobre os impactos nos planos de longo prazo da empresa, o investidor ficou receoso e a


ação da empresa ficou volátil.


**(CEBRASPE/SEFAZ AC/2024) P2: “Se a demanda pelo produto vendido pela companhia sofre retração,**


**no novo equilíbrio de mercado, diminuem seu preço e sua quantidade demandada.”**


**Assinale a opção em que é apresentada uma proposição que, sob o ponto de vista lógico, expressa o**


**exato significado da proposição P2.**


a) “Se, no novo equilíbrio de mercado, diminuem o preço e a quantidade demandada do produto vendido


pela companhia, sua demanda sofre retração.”


b) “Se, no novo equilíbrio de mercado, diminui o preço ou a quantidade demandada do produto vendido


pela companhia, sua demanda sofre retração.”


c) “Se a demanda pelo produto vendido pela companhia não sofre retração, no novo equilíbrio de


mercado, não diminuem seu preço nem sua quantidade demandada.”


d) “A demanda pelo produto vendido pela companhia sofre retração e, no novo equilíbrio de mercado,


diminuem seu preço e sua quantidade demandada.”


e) “A demanda pelo produto vendido pela companhia não sofre retração ou, no novo equilíbrio de


mercado, diminuem seu preço e sua quantidade demandada.”


**(CEBRASPE/FINEP/2024) Assinale a opção que é equivalente a "Se a inflação não reflete o aumento**


**do custo de vida do cidadão e os juros básicos da economia caem, a rentabilidade da renda fixa fica**


**prejudicada."**


a) Se a rentabilidade da renda fixa fica prejudicada, a inflação não reflete o aumento do custo de vida do


cidadão e os juros básicos da economia caem.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


205


216



<!-- Página 206 -->

b) Quando a rentabilidade da renda fixa fica prejudicada, a inflação não reflete o aumento do custo de vida


do cidadão e os juros básicos da economia caem.


c) Se a inflação reflete o aumento do custo de vida do cidadão ou os juros básicos da economia não caem, a


rentabilidade da renda fixa não fica prejudicada.


d) A inflação reflete o aumento do custo de vida do cidadão, os juros básicos da economia não caem ou a


rentabilidade da renda fixa fica prejudicada.


e) A inflação não reflete o aumento do custo de vida do cidadão e os juros básicos da economia caem, mas


a rentabilidade da renda fixa não fica prejudicada.


**(CEBRASPE/Itaipu Binacional/2024) “O chefe não me falou sobre isso, mas, se eu for convidado,**


**aceitarei a tarefa.”**


**Assinale a opção que apresenta uma negação da proposição anterior.**


a) O chefe me falou sobre isso, ou serei convidado, mas não aceitarei a tarefa.


b) O chefe me falou sobre isso, mas, se eu não for convidado, não aceitarei a tarefa.


c) O chefe me falou sobre isso, mas não fui convidado ou não aceitei a tarefa.


d) O chefe me falou sobre isso, serei convidado, mas não aceitarei a tarefa.


e) O chefe me falou sobre isso ou eu não serei convidado ou não aceitarei a tarefa.


**(CEBRASPE/CGE RJ/2024) A negação do trecho ‘se você acredita, não precisa de explicação; se você**


**não acredita, não adianta explicação’ pode ser expressa corretamente por ‘você acredita, mas precisa de**


**explicação, ou você não acredita, mas adianta explicação’.**


**(CEBRASPE/TCDF/2023) São logicamente equivalentes as sentenças I e II, a seguir.**


**I. “Se o governador do DF indicou o presidente do TCDF e a Câmara Legislativa indicou o corregedor,**


**então o ouvidor é apreciador de música clássica.”**


**II. “Ou o presidente do TCDF não foi indicado pelo governador ou o corregedor não foi indicado pela**


**Câmara Legislativa ou o ouvidor é apreciador de música clássica.”**


**(CEBRASPE/PC PB/2022) Assinale a opção que apresenta uma proposição que seja logicamente**


**equivalente à seguinte proposição: “Se uma pessoa gosta de nadar e está de férias, ela vai ao clube”.**


a) “Se uma pessoa não vai ao clube, ela não gosta de nadar ou não está de férias”.


b) “Se uma pessoa não gosta de nadar e não está de férias, ela não vai ao clube”.


c) “Se uma pessoa não gosta de nadar ou não está de férias, ela não vai ao clube”.


d) “Se uma pessoa gosta de nadar, ela está de férias e vai ao clube”.


e) “Se uma pessoa vai ao clube, ela gosta de nadar e está de férias”.


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


206


216



<!-- Página 207 -->

**(CEBRASPE/PC RO/2022) P: Se não houver uma virada nos números, nem uma situação de empate**


**técnico, não há concessão possível.**


**Assinale a opção que apresenta uma proposição logicamente equivalente à proposição P.**


a) Se há concessão possível, houve uma virada nos números ou uma situação de empate técnico.


b) Se houver uma virada nos números ou uma situação de empate técnico, há concessão possível.


c) Dado que não há concessão possível, não houve uma virada nos números, nem uma situação de empate


técnico.


d) Não há uma virada nos números, nem uma situação de empate técnico, ou não há concessão possível.


e) Não há uma virada nos números, nem uma situação de empate técnico, mas há concessão possível.


**(CEBRASPE/DEPEN/2021) Com relação a lógica proposicional, julgue o item a seguir.**


**Considere as seguintes proposições**


**p: “Paola é feliz”;**


**q: “Paola pinta um quadro”.**


**Assim, a proposição “Paola é feliz apenas se ela pinta um quadro” pode ser representada por ∼(p∧∼q).**


**(CEBRASPE/PC DF/2021) A proposição “Se Marcos é culpado, então Paulo ou Carlos são inocentes.”**


**equivale à proposição “Se Paulo ou Carlos são culpados, então Marcos é inocente.”.**


**(CEBRASPE/PGE-PE/2019) Acerca da lógica sentencial, julgue o item que se segue.**


**Se P, Q, R e S forem proposições simples, então as proposições P∨R→Q∧S e (~Q)∨(~S)→(~P)∧(~R) serão**


**equivalentes**


**(CEBRASPE/SERPRO/2013) Considerando que o símbolo lógico ∧ corresponda à conjunção “e”; ∨, à**


**disjunção “ou”; →, à condicional “se..., então”; ↔, à bicondicional “se, e somente se”; ∼ corresponda**


**à negação “não”; P, Q e R sejam proposições simples; e S seja a seguinte proposição composta:**


**[P∧∼(Q∨R)]→ [R∧(P↔Q)], julgue o próximo item.**


**A negação de S – ~S – pode ser corretamente expressa por [~P∨(Q∨R)]∧[(~R)∨~(PQ)].**


**(CEBRASPE/CBM AL/2017) A respeito de proposições lógicas, julgue o item a seguir.**


**Considere que P e Q sejam as seguintes proposições:**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


207


216



<!-- Página 208 -->

**P: Se a humanidade não diminuir a produção de material plástico ou não encontrar uma solução para o**


**problema do lixo desse material, então o acúmulo de plástico no meio ambiente irá degradar a vida no**


**planeta.**


**Q: A humanidade diminui a produção de material plástico e encontra uma solução para o problema do**


**lixo desse material ou o acúmulo de plástico no meio ambiente degradará a vida no planeta.**


**Nesse caso, é correto afirmar que as proposições P e Q são equivalentes.**


**(CEBRASPE/TCE-ES/2012) Proposições são sentenças que podem ser julgadas como verdadeiras — V**


**— ou falsas — F —, de forma que um julgamento exclui o outro, e são simbolizadas por letras**


**maiúsculas, como P, Q, R e S. A partir de proposições conhecidas, novas proposições podem ser**


**construídas usando-se símbolos especiais. Alguns desses símbolos são apresentados na tabela abaixo.**


**Considerando as definições acima e a proposição {(P∨Q)→[R∧(~S)]}∨[(P∧S)↔(Q∧R)], julgue o item a**


**seguir.**


**Essa proposição é logicamente equivalente à proposição {[(~R)∨S]→[( ~P)∧(~Q)]}∨[(P∧S)↔(Q∧R)].**


**(CEBRASPE/SEFAZ-ES/2010) Considerando os símbolos lógicos ¬ (negação), ∧ (conjunção), ∨**


**(disjunção), → (condicional) e as proposições**


**S:(p∧¬q)∨(¬p∧r)→q∨r**


**e**


**T:((p∧¬q)∨(¬p∧r))∧(¬q∧¬r)**


**julgue o item que se segue.**


**As proposições compostas ¬S e T são equivalentes, ou seja, têm a mesma tabela-verdade,**


**independentemente dos valores lógicos das proposições simples p, q, e r que as constituem.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


208


216



<!-- Página 209 -->

### Outras equivalências e negações


**(CEBRASPE/PETROBRAS/2022) Acerca de lógica matemática, julgue o item a seguir.**


**Dadas três proposições p, q e r, tem-se que p∨q→r é equivalente a (p→r)∨(q→r).**


**(CEBRASPE/TCE-RS/2013) Com base na proposição P: “Quando o cliente vai ao banco solicitar um**


**empréstimo, ou ele aceita as regras ditadas pelo banco, ou ele não obtém o dinheiro”, julgue o item que**


**se segue.**


**A negação da proposição “Ou o cliente aceita as regras ditadas pelo banco, ou o cliente não obtém o**


**dinheiro” é logicamente equivalente a “O cliente aceita as regras ditadas pelo banco se, e somente se, o**


**cliente não obtém o dinheiro”**


**(CEBRASPE/PC-CE/2012) Considere as proposições:**


**P1: Se se deixa dominar pela emoção ao tomar decisões, então o policial toma decisões ruins.**


**P2: Se não tem informações precisas ao tomar decisões, então o policial toma decisões ruins.**


**A proposição formada pela conjunção de P1 e P2 é logicamente equivalente à proposição "Se se deixa**


**dominar pela emoção ou não tem informações precisas ao tomar decisões, então o policial toma**


**decisões ruins".**


**(CEBRASPE/PRF/2012) Um jovem, visando ganhar um novo smartphone no dia das crianças,**


**apresentou à sua mãe a seguinte argumentação: “Mãe, se tenho 25 anos, moro com você e papai, dou**


**despesas a vocês e dependo de mesada, então eu não ajo como um homem da minha idade. Se estou há**


**7 anos na faculdade e não tenho capacidade para assumir minhas responsabilidades, então não tenho**


**um mínimo de maturidade. Se não ajo como um homem da minha idade, sou tratado como criança. Se**


**não tenho um mínimo de maturidade, sou tratado como criança. Logo, se sou tratado como criança,**


**mereço ganhar um novo smartphone no dia das crianças”.**


**Com base nessa argumentação, julgue o item a seguir.**


**A proposição “Se não ajo como um homem da minha idade, sou tratado como criança, e se não tenho**


**um mínimo de maturidade, sou tratado como criança” é equivalente a “Se não ajo como um homem da**


**minha idade ou não tenho um mínimo de maturidade, sou tratado como criança”**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


209


216



<!-- Página 210 -->

# GABARITO – CEBRASPE


### Equivalências lógicas


**LETRA C**


**LETRA E**


**CERTO**


**LETRA D**


**ERRADO**


**CERTO**


**LETRA A**


**CERTO**


**ERRADO**


**CERTO**


**CERTO**


**CERTO**


**ERRADO**


**ERRADO**


**ERRADO**


**CERTO**


**ERRADO**


**CERTO**


**LETRA E**


**ERRADO**


**CERTO**


**LETRA A**


**LETRA D**


**CERTO**


**LETRA A**


**ERRADO**


**LETRA D**


**LETRA B**


**CERTO**


**ERRADO**


**CERTO**


**LETRA C**


**CERTO**


**ERRADO**


**LETRA A**


**LETRA D**


**LETRA A**


**CERTO**


**CERTO**


**ERRADO**


**CERTO**


**CERTO**


LETRA A


**CERTO**


**ERRADO**


**ERRADO**


**CERTO**


**CERTO**


**ERRADO**


**ERRADO**


**CERTO**


**CERTO**


**ERRADO**


**ERRADO**


**ERRADO**


**ERRADO**


**CERTO**


**CERTO**


**ERRADO**


**ERRADO**


**CERTO**


**ERRADO**


**CERTO**


**ERRADO**


**CERTO**


**ERRADO**


**CERTO**


**CERTO**


**CERTO**


**CERTO**


**ERRADO**


**LETRA B**


**LETRA E**


**LETRA D**


**LETRA A**


**CERTO**


**CERTO**


**LETRA A**


**LETRA A**


**CERTO**


**ERRADO**


**CERTO**


**ERRADO**


**CERTO**


**CERTO**


**CERTO**


**ERRADO**


**CERTO**


**CERTO**


**CERTO**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


210


216



<!-- Página 211 -->

# LISTA DE QUESTÕES – CEBRASPE


### Álgebra de Proposições


**(CEBRASPE/PCDF Administrativo/2025) Julgue o item a seguir, relacionado à lógica proposicional,**


**considerando os símbolos lógicos comuns e as letras maiúsculas como representativas de proposições**


**simples.**


**A proposição lógica a seguir é uma tautologia: ~(Q→P)∨[(~B)∨(~C)]~[(B∧C)∧(Q→P)].**


**(CEBRASPE/TST/2024) Assinale a opção que corresponde a uma contradição lógica.**


a) [(p∨q)→r]⇔[p→(∼q∧∼r)]


b) [p∧(q→r)]→(p∨∼r)


c) (p→q)→∼(q→r)


d) [(p∧q)→∼r]→(p∧q∧∼r)


e) (p∧q→r)⇔(p∧q∧∼r)


**(CEBRASPE/TST/2024)**


**P: “É permitido entrar de shorts em um tribunal.”**


**Q: “É permitido entrar de bermuda em um tribunal.”**


**Com base nas proposições P e Q precedentes, assinale a opção que é equivalente à proposição composta**


**“Não é verdade que é permitido entrar de shorts ou bermuda em um tribunal.”.**


**a) P→Q**


**b) ~(P∧Q)**


**c) ~(~Q→P∧~Q)**


**d) ~P∨~Q**


**e) P∧Q → ~Q**


**(CEBRASPE/PMSC/2023) Assinale a opção que corresponde a uma tautologia lógica.**


a) (P∧Q)  (~P∨Q)


b) (P∧Q)∧R  ((R∧Q)→P)


c) (~P∨Q)  (P∨~Q)


d) (P→Q)∨(R∧S)  ((P∨Q)∧R∧S)


e) (~P→~Q)  (Q→P)


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


211


216



<!-- Página 212 -->

**(CEBRASPE/MPE RO/2023) Assinale a opção cuja proposição lógica representa uma tautologia.**


a) (P→Q)  (~P∨Q)


b) ~(P∨Q)  ~P∨~Q


c) (P∨Q)∨(R∧S)  P∧Q∧R∧S


d) (P∧Q)∧R  (P∧Q)∨(P∧R)


e) (P∨Q)∨R  ((P∧Q)→R)


**(CEBRASPE/CBMPA/2023) A proposição lógica (P⇒Q) ⇒ (R⇒S) é equivalente à proposição lógica**


a) (R⇒S)⇒(~(P⇒Q)).


b) (P⇒(~Q))⇒(R⇒S).


c) (P⇒Q) ∧ (~(R⇒S)).


d) (R⇒S) ∨ (~(P⇒Q)).


e) (~R⇒S)⇒(P⇒Q).


**(CEBRASPE/TCDF/2023) A proposição lógica (A⇒(B⇒C))⇔((A∧B)⇒C) é uma tautologia.**


**(CEBRASPE/FNDE/2023) A proposição (P∨Q)∧(R∧S) é equivalente à proposição ((P∧R)∧S)∨((Q∧R)∧S).**


**(CEBRASPE/CGDF/2023) Assinale a opção em que a proposição apresentada é equivalente à proposição**


**lógica (¬P∨Q)→(¬S∧R).**


a) (P→Q)→(¬(R→S))


b) (P→(¬Q))→(R→S)


c) (R→S)→(P→Q)


d) (¬(R→S))→(¬(P→Q))


**(CEBRASPE/ISS Fortaleza/2023) P: “Se a pessoa trabalha com o que gosta e está de férias, então é feliz**


**ou está de férias.”**


**Considerando a proposição P precedente, julgue o item seguinte.**


**A proposição P é equivalente a “Se a pessoa está de férias ou é feliz, então trabalha com o que gosta e está**


**de férias.”.**


**(CEBRASPE/CGDF/2023)**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


212


216



<!-- Página 213 -->

**A sequência de valores V ou F, considerada no sentido vertical, de cima para baixo, da proposição lógica**


**R∨(Q∧P)(P∨R)∧(R∨Q), assumindo-se os valores de P, Q e R como os da tabela-verdade precedente, é**


a) V, V, V, V, V, V, V, V.


b) V, V, V, V, V, V, F, F.


c) V, V, F, F, V, V, F, F.


d) V, V, V, V, F, F, F, F.


**(CEBRASPE/PCRO/2022) Considere a proposição a seguir.**


**P: Fico triste quando você pensa diferente de mim.**


**Assinale a opção que apresenta uma forma correta de se negar a proposição P.**


a) Pense igual a mim, ou fico triste.


b) Não fico triste apesar de você pensar diferente de mim.


c) Não fico triste quando você pensa diferente de mim.


d) Fico alegre quando você pensa igual a mim.


e) Fico triste quando você pensa igual a mim.


**(CEBRASPE/POLITEC RO/2022)**


**Considere que as proposições lógicas simples sejam representadas por letras maiúsculas e os símbolos**


**lógicos usuais sejam representados de acordo com a tabela precedente.**


**Considerando a tabela anterior e as informações a ela relacionadas, é correto afirmar que a proposição**


**lógica ~(((Q∨R)∧T)⇒(P∧S)) é equivalente à proposição lógica**


a) ~((Q∨R)∧T)∨~(P∧S)).


b) ((Q∧T)∨(R∧T))∧(~P∨~S).


c) ~((Q∨R)∧T) ⇒ ~(P∧S)).


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


213


216


==3d76e4==



<!-- Página 214 -->

d) ~(P∧S) ⇒ ~((Q∨R)∧T).


e) ~(P∧S) ⇒ ~((Q∨T)∧(R∨T)).


**(CEBRASPE/TRT8/2022) Considere que as proposições lógicas simples sejam representadas por letras**


**maiúsculas e que os símbolos lógicos usuais sejam representados de acordo com a tabela a seguir.**


**Nessa situação hipotética, a proposição lógica**


**((P∨Q)∧R)⇒(S∨T)**


**é equivalente à proposição lógica**


a) (((P∨Q)∧R)⇒S)∨(((P∨Q)∧R)⇒T).


b) ((P∧Q)∨R)⇒~(S∨T).


c) (~(P∧Q)∨~R)⇒~(S∨T).


d) ~(S∨T)⇒(~P∨~Q)∧~R).


e) (~S∧~T)⇒~(Q∧R)∧~(P∧R).


**(CEBRASPE/DEPEN/2021) Com relação a lógica proposicional, julgue o item a seguir.**


**Uma tautologia é uma proposição composta em que seu valor lógico será sempre verdadeiro,**


**independentemente do valor lógico das proposições que a estruturam. Nesse sentido, considerando-se p**


**e q como proposições, a proposição composta p∧q~(p→~q) é uma tautologia.**


**(CEBRASPE/CBMAL/2021) Considerando os conectivos lógicos usuais, assumindo que as letras**


**maiúsculas representam proposições lógicas e considerando que o símbolo ~ representa a negação, julgue**


**o item a seguir, relacionados à lógica proposicional.**


**A expressão ~(P∧(~Q))(Q∨(~P)) é uma tautologia.**


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


214


216



<!-- Página 215 -->

# GABARITO – CEBRASPE


### Álgebra de Proposições


CERTO


LETRA E


LETRA C


LETRA E


LETRA A


LETRA D


CERTO


CERTO


LETRA C


ERRADO


LETRA A


LETRA B


LETRA B


LETRA E


CERTO


CERTO


**Equipe Exatas Estratégia Concursos**


**Aula Extra**


**INSS (Técnico do Seguro Social) Raciocínio Lógico-Matemático**


**www.estrategiaconcursos.com.br**


215


216

