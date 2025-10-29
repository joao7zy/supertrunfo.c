#include <stdio.h>
#include <stdlib.h>

// Função auxiliar para limpar a tela (funciona no Windows e Linux)
void limparTela() {
#ifdef _WIN32
    system("cls");
#else
    system("clear");
#endif
}

// ==============================
// DESAFIO 1 – Um único atributo
// ==============================
void desafio1() {
    float ataque1, ataque2;

    limparTela();
    printf("=== SUPER TRUNFO - DESAFIO 1 ===\n");
    printf("Comparacao de cartas com base em um unico atributo.\n\n");

    printf("Digite o valor de ATAQUE da carta 1: ");
    scanf("%f", &ataque1);
    printf("Digite o valor de ATAQUE da carta 2: ");
    scanf("%f", &ataque2);

    if (ataque1 > ataque2) {
        printf("\nCarta 1 venceu! (%.1f > %.1f)\n", ataque1, ataque2);
    } else if (ataque2 > ataque1) {
        printf("\nCarta 2 venceu! (%.1f > %.1f)\n", ataque2, ataque1);
    } else {
        printf("\nEmpate! Ambas possuem o mesmo valor de ataque.\n");
    }

    printf("\nPressione ENTER para voltar ao menu...");
    getchar(); getchar();
}

// =====================================
// DESAFIO 2 – Múltiplos atributos + menu
// =====================================
void desafio2() {
    float ataque1, defesa1, velocidade1;
    float ataque2, defesa2, velocidade2;
    int opcao;

    limparTela();
    printf("=== SUPER TRUNFO - DESAFIO 2 ===\n");
    printf("Comparacao com multiplos atributos e menu interativo.\n\n");

    printf("Carta 1:\n");
    printf("Ataque: ");
    scanf("%f", &ataque1);
    printf("Defesa: ");
    scanf("%f", &defesa1);
    printf("Velocidade: ");
    scanf("%f", &velocidade1);

    printf("\nCarta 2:\n");
    printf("Ataque: ");
    scanf("%f", &ataque2);
    printf("Defesa: ");
    scanf("%f", &defesa2);
    printf("Velocidade: ");
    scanf("%f", &velocidade2);

    printf("\nEscolha o atributo para comparar:\n");
    printf("1 - Ataque\n");
    printf("2 - Defesa\n");
    printf("3 - Velocidade\n");
    printf("Opcao: ");
    scanf("%d", &opcao);

    switch (opcao) {
        case 1:
            if (ataque1 > ataque2)
                printf("\nCarta 1 venceu no ataque!\n");
            else if (ataque2 > ataque1)
                printf("\nCarta 2 venceu no ataque!\n");
            else
                printf("\nEmpate no ataque!\n");
            break;

        case 2:
            if (defesa1 > defesa2)
                printf("\nCarta 1 venceu na defesa!\n");
            else if (defesa2 > defesa1)
                printf("\nCarta 2 venceu na defesa!\n");
            else
                printf("\nEmpate na defesa!\n");
            break;

        case 3:
            if (velocidade1 > velocidade2)
                printf("\nCarta 1 venceu na velocidade!\n");
            else if (velocidade2 > velocidade1)
                printf("\nCarta 2 venceu na velocidade!\n");
            else
                printf("\nEmpate na velocidade!\n");
            break;

        default:
            printf("\nOpcao invalida!\n");
    }

    printf("\nPressione ENTER para voltar ao menu...");
    getchar(); getchar();
}

// ========================================================
// DESAFIO 3 – Dois atributos + operador ternário integrado
// ========================================================
void desafio3() {
    float ataque1, defesa1, velocidade1;
    float ataque2, defesa2, velocidade2;
    int opcao;

    limparTela();
    printf("=== SUPER TRUNFO - DESAFIO 3 ===\n");
    printf("Comparacao com dois atributos e operador ternario.\n\n");

    printf("Carta 1:\n");
    printf("Ataque: ");
    scanf("%f", &ataque1);
    printf("Defesa: ");
    scanf("%f", &defesa1);
    printf("Velocidade: ");
    scanf("%f", &velocidade1);

    printf("\nCarta 2:\n");
    printf("Ataque: ");
    scanf("%f", &ataque2);
    printf("Defesa: ");
    scanf("%f", &defesa2);
    printf("Velocidade: ");
    scanf("%f", &velocidade2);

    printf("\nEscolha o tipo de comparacao:\n");
    printf("1 - Ataque + Defesa\n");
    printf("2 - Ataque + Velocidade\n");
    printf("3 - Defesa + Velocidade\n");
    printf("Opcao: ");
    scanf("%d", &opcao);

    float soma1 = 0, soma2 = 0;

    switch (opcao) {
        case 1:
            soma1 = ataque1 + defesa1;
            soma2 = ataque2 + defesa2;
            break;
        case 2:
            soma1 = ataque1 + velocidade1;
            soma2 = ataque2 + velocidade2;
            break;
        case 3:
            soma1 = defesa1 + velocidade1;
            soma2 = defesa2 + velocidade2;
            break;
        default:
            printf("\nOpcao invalida!\n");
            printf("\nPressione ENTER para voltar ao menu...");
            getchar(); getchar();
            return;
    }

    printf("\nResultado: ");
    (soma1 > soma2) ? printf("Carta 1 venceu!\n") :
    (soma2 > soma1) ? printf("Carta 2 venceu!\n") :
                      printf("Empate!\n");

    printf("\n(Carta 1 total: %.1f | Carta 2 total: %.1f)\n", soma1, soma2);
    printf("\nPressione ENTER para voltar ao menu...");
    getchar(); getchar();
}

// ==============================
// FUNÇÃO PRINCIPAL - MENU GERAL
// ==============================
int main() {
    int opcao;

    do {
        limparTela();
        printf("=====================================\n");
        printf("       SUPER TRUNFO EM C\n");
        printf("=====================================\n");
        printf("Escolha um modo de jogo:\n");
        printf("1 - Desafio 1 (if / if-else)\n");
        printf("2 - Desafio 2 (switch / if-else if)\n");
        printf("3 - Desafio 3 (ternario + multiplos atributos)\n");
        printf("0 - Sair\n");
        printf("=====================================\n");
        printf("Opcao: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1: desafio1(); break;
            case 2: desafio2(); break;
            case 3: desafio3(); break;
            case 0: printf("\nSaindo do jogo... Ate logo!\n"); break;
            default:
                printf("\nOpcao invalida!\n");
                getchar(); getchar();
        }

    } while (opcao != 0);

    return 0;
}
