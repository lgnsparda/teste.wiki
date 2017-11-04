# Introdução

## Conceito de Fluido
O que é fluido?

Sob um conceito molecular, líquidos e gases são fluidos e sólidos não o são.

A matéria arranja-se de diversas formas quanto à vinculação e disponibilidade de movimentação relativa entre as moléculas. No estado sólido, o movimento relativo entre as moléculas (sempre presente) é tal que o arranjo topológico não varia. Ou seja, sua vizinhança é invariante. Certamente esse conceito não prevê fenômenos tais como fratura ou fusão do material.

Nos líquidos, as moléculas do material estão livres para se movimentar umas em relação a outras, mesmo que a relação entre vizinhanças seja alterada. Nesse tipo de material as forças de caráter eletromagnético de atração prevalecem sobre as forças relativas ao estado material de agitação térmica (browniano) das moléculas constituintes do líquido em questão. Em geral, os líquidos comportam-se mecanicamente de forma tal que seu volume, sob determinadas condições, será relativamente invariante no sentido que não ocupam completamente o volume do recipiente que contém o material, desde que este recipiente seja maior do que o volume do líquido. Em outras palavras, o volume é uma propriedade do sistema de partículas do fluido.

Para os gases ou vapores, a agitação térmica é capaz de vencer a ação coesiva das forças eletromagnéticas e as moléculas estão livres para se movimentar, descrevendo uma trajetória browniana ilimitada (caso não haja fronteiras) ou limitada apenas pelas paredes do recipiente que contém o fluido. Nesse sentido, o volume que um gás ocupa é igual ao volume do recipiente que abriga o material, seja gás ou vapor.

Do ponto de vista macroscópíco, diversas diferenças entre gases e líquidos podem ser apontadas:


  - Gases são muito mais compressíveis do que os líquidos;
  - Líquidos apresentam, em geral, massa específica muito maior (uma ordem de magnitude) do que a dos gases;
  - Líquidos podem não se misturar (líquido imiscível), gases não;
  - Como consequência do item 3, superfícies envolvendo interfaces do tipo líquido-líquido ou líquido-gás apresentam tensão superficial. Não há interface do tipo gás-gás, logo neste tipo de "mistura" não há possibilidade de haver tensão superficial.


Além do enfoque molecular (Físico ou físico-químico), outras abordagens mais gerais e abrangentes podem ser usadas para definir o que pode ser considerado um material fluido. Nessas abordagens devem ser considerados fatores como escalas de tempo envolvidas e a relação entre tamanho das partículas constituintes do sistema e as escalas de comprimento típicas do escoamento.


## A Hipótese de Meio Contínuo - Número de Knudsen
\vspace{-6mm}

O conceito de contínuo (ou *continuum*) é meramente uma idealização. Como ressaltamos anteriormente a matéria é composta por moléculas, e, portanto, é um sistema discreto em sua escala elementar. Porém, para grande parte das aplicações práticas, e sobretudo para o campo de interesse da mecânica dos fluidos, os líquidos e gases podem ser considerados como materiais contínuos, ou seja, infinitamente divisíveis, de forma que não há vazios no material. Nesse sentido, a mecânica dos fluidos interessa-se pelo comportamento médio de um conjunto muito (mas muito mesmo!) grande de partículas elementares.

**Exemplo:** Um centímetro cúbico de ar em condições atmosféricas padrão contém cerca de $3 \times 10^{16}$ partículas.

Estamos, portanto, interessados no reflexo médio, de significado estatístico bem definido, de um conjunto de partículas (no sentido duplo da palavra) do material, que permita a definição de propriedades mecânicas e termodinâmicas do fluido:

\begin{figure}[H]
    \centering
    \includegraphics[scale=0.5]{figura11.pdf}
    %\caption{Mapeamentos do Domínio}
    \label{fig11}
\end{figure}

Em geral definimos __massa específica média__ como:

$$
\overline{\rho}=\frac{m}{v}
$$

Onde $m$ é a massa total do sistema e $v$ é o volume total do sistema. Deseja-se definir a massa específica como propriedade local. Seria natural lançar mão do conceito de derivada, de forma que:

$$
\rho(\textbf{x})=\lim_{\Delta v \to 0}\frac{\Delta m}{\Delta v}
$$

Em que $\Delta v$ é um volume arbitrário que contém a coordenada $\textbf{x}$ e $\Delta m$ a massa de fluido contida nesse volume. Aqui nos deparamos com um problema: Se o volume for tão pequeno que o trânsito material de moléculas através de suas fronteiras se fizer perceptível ao processo de média estatística, então não faz mais sentido definir massa específica.

\begin{figure}[H]
    \centering
    \includegraphics[scale=0.5]{figura12.pdf}
    %\caption{Mapeamentos do Domínio}
    \label{fig12}
\end{figure}

Em nosso processo de fazer $\Delta v \to 0$, em geral, será possível detectar um tamanho de volume cúbico $\Delta v$ tal que se $\Delta v > \Delta v'$, então as variações afins ao movimento molecular não afetam o valor da razão $\Delta m/\Delta v$. Se essa escala for, por outro lado, muito menor do que a menor escala relevante do problema, i.e., $\Delta v << V$ de maneira que seja possível considerar $\Delta v'$ como "arbitrariamente pequeno", então podemos admitir que o material em estudo é um meio contínuo.

Em outras palavras se a razão entre uma escala típica de movimento microscópico (Para líquidos ou gases, o livre caminho médio) e uma escala típica do problema que desejamos abordar for muito pequeno, então uma abordagem contínua pode ser empregada. À esta razão dá-se o nome de Número de Knudsen, tal que:

$$
Kn=\frac{\lambda}{L}
$$

Se $Kn<<1$ então o meio é contínuo.

**Exemplo:** Escoamento de ar através de um rotor de ventilador doméstico:

  - $L=$ Diâmetro do rotor, cerca de 30 cm.
  - $\lambda=$ Livre caminho médio. Para um gás perfeito, temos da teoria cinética dos gases que:


$$
\lambda=\frac{K_{B} T}{\sqrt{2} \pi \sigma^{2} P}, \hspace{2mm} onde:
$$


  - $K_{B}$: Constante de Boltzmann: $1,38 \times 10^{-23} \hspace{1mm} J/K $
  - $\sigma$: Diâmetro da Partícula: ($N_{2} \sim 3,7$Â, $O_{2} \sim 3,0$Â onde $1$Â= $10^{-10}m$)
  - $P$: Pressão Absoluta;

$$
\lambda \sim \frac{1,4 \times 10^{-23} \cdot 300}{1,14 \times 3,14 \times 9 \times 10^{-20} \cdot 10^{5}} \sim 10^{-7}
$$

Suponhamos $L=30 \hspace{1mm} cm$ ($0,3 \hspace{1mm} m$):

$$
Kn=\frac{10^{-7}}{0,3} \sim 3 \times 10^{-7} \hspace{0.5mm} << 1
$$

De forma que uma abordagem contínua é perfeitamente viável.

## Fluido, Escoamento e Escalas de Tempo: O Número de Deborah


A definição de escoamento está ligada intrinsecamente às escalas de tempo envolvidas. Do ponto de vista mecânico, consideramos que um fluido newtoniano é um material que oferece resistência à __taxa de deformação__, diferentemente de um sólido, que oferece resistência à __deformação__. Em geral estamos habituados a classificar de maneira muito objetiva materiais que escoam e que não escoam (fluidos e não-fluidos). No entanto, é preciso estar atento às escalas de tempo associadas à deformação do material, e as alterações das condições dinâmicas a que se sujeita o material. Outra forma de descrever este conceito seria a seguinte: Quando se aplica uma tensão cisalhante em um sólido, este se deforma em uma quantidade fixa, e quando a aplicação da tensão é interrompida, o sólido interrompe sua deformação. Aplicando a mesma tensão em um fluido, este se deforma a uma taxa, e quando a aplicação da tensão é interrompida, o fluido continua a se deformar segundo esta taxa de deformação, caracterizando um escoamento.

Quando uma porção de água é servida em um copo, é preciso cerca de $10^{-13}$ segundos para que as moléculas do material organizem-se e se acomodem à nova vinculação geométrica. Esse tempo, associado exclusivamente às características do material, é chamado de __tempo de relaxação__ do fluido. Quando a água escoa para o copo, o tempo associado do escoamento (Na verdade estamos nos referindo a um tempo relacionado à mudança das condições de contorno que envolvem o material, ou seja, o movimento da jarra que contém a água). da água é da ordem de milissegundos ($10^{-3}$ segundos) ou mais.

A relação entre esses dois tempos característicos é tal que o "fluido", ou material, tem muito tempo para se acomodar às novas condições de contorno. Dessa forma, podemos dizer que a razão entre o tempo característico de relaxação do material $t_{relax}$ e o tempo característico de variação das condições de contorno $t_{esc}$ para a água sendo servida em um copo é muito pequena. Define-se assim o número de Deborah como:

$$
De=\frac{t_{relax}}{t_{esc}}
$$

A origem do número de Deborah, dada pelo professor Markus Reiner, remete à passagem bíblica cantada pela profetisa Débora no livro dos Juízes. Esta passagem encontra-se no capítulo 5, versículo 5:

_"Os montes escoaram diante do Senhor, e até Sinai, diante do Senhor Deus de Israel."_

Podemos fazer algumas observações sobre a relação entre o número de Deborah e o comportamento do material:


  - $De \longrightarrow 0$: O material comporta-se como um fluido e, muito provavelmente, como um fluido linear (newtoniano ou newtoniano generalizado);
  - $De << 1$: O material comporta-se como um fluido;
  - $De \sim 1$: O material escoa, mas efeitos não-lineares começam a ser importantes, ou já o são! Estes efeitos são associados principalmente a efeitos elásticos no fluido. Ou seja, o material não é puramente fluido ou sólido;
  - $De \longrightarrow \infty$: O material \underline{pode} se comportar como um fluido. De toda forma, o material fica indiferente às mudanças nas condições de contorno.
  
## Notação Indicial
