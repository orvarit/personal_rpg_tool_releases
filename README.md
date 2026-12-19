# Personal RPG Tool (PRT)

**Menos burocracia e mais jogo: fichas, dados, iniciativas, anotações e calculadora para RPG de mesa em um programa só, para mestres e jogadores, feito para ser usado com leitor de tela.**

[**Baixar a versão mais recente**](https://github.com/orvarit/personal_rpg_tool_releases/releases/latest) · [Relatar um problema](https://github.com/orvarit/personal_rpg_tool_releases/issues) · [Licença](LICENSE.txt)

Gratuito, em português, inglês e espanhol, para Windows de 64 bits. Não precisa de instalação.

## O que é

Gerenciar uma sessão de RPG tem muita burocracia, principalmente no combate: anotar dano, lembrar a vida de cada monstro, achar uma linha no meio da ficha, rolar e somar dados. O Personal RPG Tool existe para deixar tudo isso o mais fácil possível, com poucas teclas e sem tirar você do jogo.

Ele é **tanto para mestres quanto para jogadores**, com recursos para os dois. Serve para qualquer sistema de RPG, porque as fichas são textos simples: você escreve as linhas do jeito que quiser.

O programa foi pensado para o leitor de tela desde o começo. Tudo é feito pelo teclado, e cada ação é falada.

## Para mestres

- **Um monstro, várias cópias.** Vai colocar cinco guardas na luta? Abra a ficha do Guarda e aperte Alt + Seta Cima para cada cópia. O programa cria Guarda 2, Guarda 3 e assim por diante, e você controla a vida e os recursos de cada um separadamente. Quando um cair, Alt + Seta Baixo tira a cópia da mesa. A ficha original não muda.
- **Todo o combate aberto ao mesmo tempo.** Personagens, NPCs e monstros ficam em guias, e Alt + Setas Esquerda e Direita passa de um para o outro.
- **Dano e cura na hora.** Na linha da vida, aperte Menos, digite o dano e confirme. O programa faz a conta e fala o resultado.
- **Iniciativa pronta em segundos.** Na guia Iniciativas, digite o nome e a rolagem de cada um. O programa monta a ordem do maior para o menor e desempata sozinho.
- **Mais de uma campanha.** Guarde cada batalha com o seu nome, como "Cerco ao castelo", e troque entre elas com Alt + Setas.
- **Encontros prontos.** Salve todas as fichas abertas em um conjunto, com o nome do RPG, da sessão ou do encontro. Depois, abra tudo de uma vez, com as cópias e na mesma ordem.

## Para jogadores

- **Sua ficha sempre à mão.** Abra, leia e edite linha por linha. A barra de espaço busca uma palavra na ficha e leva você direto até ela, seja uma magia, uma perícia ou um item.
- **Vida, magias e recursos sem conta de cabeça.** Some, subtraia ou troque qualquer número da linha com uma tecla.
- **Vários personagens.** Se você joga com mais de um, guarde todos em um conjunto de fichas e abra juntos.
- **Textos longos sem sofrimento.** Cole descrições inteiras de magias e habilidades, e selecione, copie ou mova várias linhas de uma vez.
- **Diário da campanha.** Anote missões, nomes e pistas na guia Anotações, sem misturar com a ficha.

## Ferramentas para todos

### Dados

- Rolagem de d4, d6, d8, d10, d12, d20 e d100, com até 100 dados de uma vez e modificador. O limite pode subir até 1000 nas Configurações.
- Campo para digitar a rolagem inteira, como `14d12+24` ou `2d6+1d4+3`.
- Resultado falado com o total e o valor de cada dado. Acima de 20 dados, fala o total e quantos foram somados.
- Um som para cada dado, espalhados da esquerda para a direita.
- Histórico das últimas 50 rolagens.
- Rolagem manual, opcional: segure Enter para chacoalhar os dados e solte para rolar.
- As rolagens podem ser anunciadas por uma voz SAPI do computador, e transmitidas para outro dispositivo, como um cabo virtual de uma chamada.

### Iniciativas

- Lista do maior para o menor, montada conforme você rola, com modificadores, como `1d20+2`.
- Empate rolado de novo automaticamente.
- Mudança manual da ordem, e várias batalhas salvas com nome.

### Matemática rápida

- As teclas Mais, Menos e Igual somam, subtraem ou trocam um número direto na linha.
- Se a linha tiver mais de um número, o programa pergunta qual você quer mudar.
- Aceita expressões, como `100/2`, decimais, como `2,5`, e números grandes, como `6.320`.

### Calculadora

- Digite a conta inteira, como `(2+3)*4`, e ouça o resultado. Um sinal continua a partir dele.
- Porcentagem, potência, raiz quadrada, arredondamento para baixo e para cima, e memória.
- Histórico das últimas 50 contas.
- Modo calculadora de bolso, opcional, que faz a conta na ordem em que foi digitada.

### Anotações

- Anotações curtas ou longas, em conjuntos com o nome que você escolher, como "Quest da torre" ou "Receita do bolo de arroz".
- Cada conjunto é um arquivo de texto comum, que abre em qualquer editor.

### Edição e arquivos

- Inserir, selecionar, copiar, recortar, colar e remover linhas.
- Desfazer, com até 50 alterações por ficha e por conjunto de anotações.
- Abre arquivos `.txt` comuns, um por um ou uma pasta inteira.
- Aviso antes de fechar se houver algo não salvo.

### Programa

- Programa inteiro em português, inglês e espanhol. O idioma é escolhido na primeira abertura, e muda a qualquer momento nas Configurações. Correções nas traduções chegam sozinhas, sem precisar atualizar o programa.
- Configurações no Alt + 0: saída de som, o que transmitir para ela, voz e fala dos dados, tempo de suspense, rolagem manual, calculadora de bolso e sons de digitação.
- Sons curtos e discretos para navegar, confirmar, cancelar, salvar e avisar erros. Escrever nas fichas e nas anotações soa como uma caneta no papel, e dá para desligar.
- Ajuda completa no F1, com cada comando explicado linha por linha.
- Atualização automática: o programa avisa quando há versão nova, mostra as novidades, baixa e instala sozinho.
- Seus arquivos ficam na pasta do programa, que pode ser levada em um pendrive.

## Como baixar

1. Abra a página da [versão mais recente](https://github.com/orvarit/personal_rpg_tool_releases/releases/latest).
2. Em "Assets", baixe o arquivo `prt-` seguido do número da versão, que termina em `.zip`. Os arquivos chamados "Source code" são criados pelo próprio GitHub e não contêm o programa.
3. Extraia tudo para uma pasta sua, como Documentos, e abra o `prt.exe`. Em pastas protegidas, como Arquivos de Programas, o programa não consegue salvar nem se atualizar.

Na primeira vez, o Windows pode avisar que não conhece o programa. Para abrir, escolha "Mais informações" e depois "Executar assim mesmo".

## Primeiros passos

| Tecla | O que faz |
| :--- | :--- |
| F1 | Abre a ajuda com todos os comandos |
| Alt + 1 até Alt + 5 | Vai para Fichas, Dados, Anotações, Calculadora ou Iniciativas |
| Alt + 0 | Abre as Configurações |
| Ctrl + O | Abre uma ficha de um arquivo `.txt` |
| Alt + N | Cria uma ficha, um conjunto na guia Anotações ou uma batalha na guia Iniciativas |
| Setas Cima e Baixo | Passa pelas linhas da ficha |
| Alt + Setas Esquerda e Direita | Troca de ficha, de conjunto de anotações ou de batalha |
| Alt + Seta Cima | Cria uma cópia numerada da ficha |
| Espaço | Busca uma palavra na ficha |
| Enter | Edita a linha, rola os dados na guia Dados ou faz a conta na Calculadora |
| Mais, Menos e Igual | Soma, subtrai ou troca um número da linha |
| Ctrl + S | Salva |

## Como atualizar

Quando houver uma versão nova, o programa avisa ao abrir e pergunta se você quer baixar. Suas fichas e anotações não mudam.

Quem usa a versão 1.0 precisa baixar a versão atual por esta página uma vez. Para levar suas fichas, copie as pastas `projects`, `saves` e `encounters` da versão antiga para junto do novo `prt.exe`.

## Ajuda e sugestões

Encontrou um problema ou teve uma ideia? Conte na página de [Issues](https://github.com/orvarit/personal_rpg_tool_releases/issues).

## Licença

O programa é gratuito para uso pessoal e não comercial, mas não é de código aberto, e o código-fonte não está nesta página. Leia os termos em [LICENSE.txt](LICENSE.txt).
