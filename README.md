# Detective-Quest

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Definição da estrutura de uma sala
typedef struct Sala {
    char nome[50];              // Nome da sala
    struct Sala *esquerda;      // Ponteiro para a sala à esquerda
    struct Sala *direita;       // Ponteiro para a sala à direita
} Sala;

// Função para criar uma sala dinamicamente
Sala* criarSala(const char* nome) {
    Sala* nova = (Sala*) malloc(sizeof(Sala));
    if (nova == NULL) {
        printf("Erro ao alocar memória para a sala.\n");
        exit(1);
    }
    strcpy(nova->nome, nome);
    nova->esquerda = NULL;
    nova->direita = NULL;
    return nova;
}

// Função que permite explorar as salas a partir de um nó da árvore
void explorarSalas(Sala* atual) {
    char opcao;

    while (atual != NULL) {
        printf("\nVocê está em: %s\n", atual->nome);

        // Verifica se é um nó-folha (não há mais caminhos)
        if (atual->esquerda == NULL && atual->direita == NULL) {
            printf("Fim da exploração! Você chegou a um cômodo sem saídas.\n");
            break;
        }

        printf("Escolha um caminho:\n");
        if (atual->esquerda != NULL)
            printf("  (e) Ir para a esquerda: %s\n", atual->esquerda->nome);
        if (atual->direita != NULL)
            printf("  (d) Ir para a direita: %s\n", atual->direita->nome);
        printf("  (s) Sair do jogo\n");
        printf("Opção: ");
        scanf(" %c", &opcao);

        if (opcao == 'e' && atual->esquerda != NULL) {
            atual = atual->esquerda;
        } else if (opcao == 'd' && atual->direita != NULL) {
            atual = atual->direita;
        } else if (opcao == 's') {
            printf("Você decidiu encerrar a exploração.\n");
            break;
        } else {
            printf("Opção inválida! Tente novamente.\n");
        }
    }
}

// Função principal
int main() {
    // Criação manual do mapa da mansão (árvore binária)
    Sala* hall = criarSala("Hall de Entrada");
    hall->esquerda = criarSala("Sala de Estar");
    hall->direita = criarSala("Cozinha");

    hall->esquerda->esquerda = criarSala("Biblioteca");
    hall->esquerda->direita = criarSala("Sala de Jantar");

    hall->direita->esquerda = criarSala("Despensa");
    hall->direita->direita = criarSala("Jardim");

    // Início da exploração
    printf("Bem-vindo ao Detective Quest!\n");
    printf("Explore a mansão e descubra seus segredos.\n");

    explorarSalas(hall);

    return 0;
}
