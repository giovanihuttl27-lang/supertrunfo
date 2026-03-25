# supertrunfo
Jogo SuperTrunfo

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define TAMANHO 5  // Tamanho do tabuleiro (5x5 para facilitar)
#define NAVIOS 3   // Quantidade de navios

// Função para inicializar o tabuleiro com água
void inicializarTabuleiro(char tabuleiro[TAMANHO][TAMANHO]) {
    for (int i = 0; i < TAMANHO; i++) {
        for (int j = 0; j < TAMANHO; j++) {
            tabuleiro[i][j] = '~'; // ~ representa água
        }
    }
}

// Função para exibir o tabuleiro (escondendo ou mostrando navios)
void exibirTabuleiro(char tabuleiro[TAMANHO][TAMANHO], int mostrarNavios) {
    printf("   ");
    for (int i = 0; i < TAMANHO; i++) printf("%d ", i);
    printf("\n");

    for (int i = 0; i < TAMANHO; i++) {
        printf("%d |", i);
        for (int j = 0; j < TAMANHO; j++) {
            if (mostrarNavios || tabuleiro[i][j] != 'N') {
                printf("%c ", tabuleiro[i][j]);
            } else {
                printf("~ "); // Esconde o navio
            }
        }
        printf("\n");
    }
}

// Função para posicionar os navios aleatoriamente
void posicionarNavios(char tabuleiro[TAMANHO][TAMANHO]) {
    int naviosPosicionados = 0;
    while (naviosPosicionados < NAVIOS) {
        int x = rand() % TAMANHO;
        int y = rand() % TAMANHO;

        if (tabuleiro[x][y] == '~') {
            tabuleiro[x][y] = 'N'; // N representa Navio
            naviosPosicionados++;
        }
    }
}

int main() {
    char tabuleiro[TAMANHO][TAMANHO];
    char visualizacao[TAMANHO][TAMANHO]; // O que o jogador vê
    int tiros = 0, acertos = 0;
    int linha, coluna;

    srand(time(NULL));

    inicializarTabuleiro(tabuleiro);
    inicializarTabuleiro(visualizacao);
    posicionarNavios(tabuleiro);

    printf("--- BEM-VINDO A BATALHA NAVAL ---\n");
    printf("Tente afundar os %d navios!\n", NAVIOS);

    while (acertos < NAVIOS) {
        printf("\n");
        exibirTabuleiro(visualizacao, 0); // Mostra o tabuleiro sem navios
        printf("Digite linha e coluna (0-%d): ", TAMANHO - 1);
        scanf("%d %d", &linha, &coluna);

        if (linha < 0 || linha >= TAMANHO || coluna < 0 || coluna >= TAMANHO) {
            printf("Posicao invalida! Tente novamente.\n");
            continue;
        }

        if (visualizacao[linha][coluna] != '~') {
            printf("Voce ja atirou aqui!\n");
            continue;
        }

        tiros++;
        if (tabuleiro[linha][coluna] == 'N') {
            printf("ACERTOU! 💥\n");
            visualizacao[linha][coluna] = 'X'; // X representa acerto
            tabuleiro[linha][coluna] = 'A';    // Marcar como afundado
            acertos++;
        } else {
            printf("AGUA! 🌊\n");
            visualizacao[linha][coluna] = 'O'; // O representa erro
        }
    }

    printf("\nParabens! Voce afundou todos os navios em %d tiros!\n", tiros);
    exibirTabuleiro(visualizacao, 0);

    return 0;
}
