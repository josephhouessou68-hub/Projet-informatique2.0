# Projet-informatique2.0
---
# Code en C
---
```c
//
// Created by user on 5/19/2026.
//

#include <stdio.h>
#include <string.h>

int main()
{
    int votes_a = 0;
    int votes_b = 0;
    int total = 0;
    char choix[8];
    char continuer[8];

    printf("SCRUTIN : Candidat A vs Candidat B \n");

    while (1)
    {
        printf("\nVotre vote (A ou B) : ");
        fgets(choix, sizeof(choix), stdin);
        choix[strcspn(choix, "\n")] = '\0';

        if (choix[0] == 'A' || choix[0] == 'a')
        {
            votes_a++;
            total++;
            printf("Vote enregistre pour le Candidat A.\n");
        }
        else if (choix[0] == 'B' || choix[0] == 'b')
        {
            votes_b++;
            total++;
            printf("Vote enregistre pour le Candidat B.\n");
        }
        else
        {
            printf("Choix invalide. Veuillez entrer A ou B.\n");
            continue;
        }

        while (1)
        {
            printf("Continuer ? (O/N) : ");
            fgets(continuer, sizeof(continuer), stdin);
            continuer[strcspn(continuer, "\n")] = '\0';

            if (continuer[0] == 'O' || continuer[0] == 'o')
                break;
            else if (continuer[0] == 'N' || continuer[0] == 'n')
                goto fin;
            else
                printf("Reponse invalide. Entrez O ou N.\n");
        }
    }

    fin:
        printf("\n RESULTATS \n");
    printf("Total votes exprimes : %d\n", total);

    if (total == 0)
    {
        printf("Aucun vote exprime.\n");
        return 0;
    }

    printf("Candidat A : %d voix (%.2f%%)\n",
           votes_a, (float)votes_a / total * 100.0f);
    printf("Candidat B : %d voix (%.2f%%)\n",
           votes_b, (float)votes_b / total * 100.0f);

    if (votes_a > votes_b)
        printf("Vainqueur : Candidat A\n");
    else if (votes_b > votes_a)
        printf("Vainqueur : Candidat B\n");
    else
        printf("Resultat : Egalite\n");

    return 0;
}
```
---
[Pour visualiser une sortie de ce programme] (https://www.programiz.com/online-compiler/9yskKyGnWdY7P)
# Réponses aux questions d'approfondissement
---
## Question 1 — Pourquoi `fgets()` plutôt que `scanf()` ?

**Raison 1 — Sécurité mémoire**
`fgets()` prend la taille du buffer en paramètre donc elle ne peut pas déborder. `scanf("%s")` ne connaît pas cette limite, c'est une faille classique.

**Raison 2 — Gestion du buffer**
`fgets()` consomme le `\n` et l'inclut dans la chaîne, on sait exactement ce qui est dedans. `scanf()` laisse le `\n` traîner dans stdin et ça corrompt la lecture suivante.

**Raison 3 — Saisie invalide**
Quand l'utilisateur tape n'importe quoi, `fgets()` lit quand même toute la ligne et on reste en contrôle. `scanf()` peut bloquer ou laisser des résidus selon ce qu'il attendait.

---

## Question 2 — Ajouter un troisième candidat C

On ajoute un compteur et une branche de plus :

```c
int votes_c = 0;

if      (choix[0] == 'A' || choix[0] == 'a') {votes_a++; total++; }
else if (choix[0] == 'B' || choix[0] == 'b') { votes_b++; total++; }
else if (choix[0] == 'C' || choix[0] == 'c') { votes_c++; total++; }
else { printf("Choix invalide. Entrez A, B ou C.\n"); continue; }

int max = votes_a;
if (votes_b > max) max = votes_b;
if (votes_c > max) max = votes_c;

int nb_ex_aequo = (votes_a == max) + (votes_b == max) + (votes_c == max);
if (nb_ex_aequo > 1)     printf("Egalite !\n");
else if (votes_a == max) printf("Vainqueur : Candidat A\n");
else if (votes_b == max) printf("Vainqueur : Candidat B\n");
else                     printf("Vainqueur : Candidat C\n");
```

---

## Question 3 — `TAILLE_BUFFER` à 128, suffisant ?

Oui largement. L'utilisateur tape `A`, `B`, `O` ou `N` — soit 1 caractère. 128 c'est volontairement grand : si quelqu'un tape une longue chaîne par accident, `fgets()` tronque proprement sans jamais déborder. Avec une constante nommée on change la taille en un seul endroit si besoin.

---

## Question 4 — L'utilisateur entre 200 caractères

Avec `char choix[8]`, `fgets()` lit 7 caractères et s'arrête. Les 193 restants dorment dans `stdin`. Au prochain appel `fgets()` les lit sans attendre — ce qui crée des votes fantômes.

La parade :

```c
if (strchr(choix, '\n') == NULL)
{
    int c;
    while ((c = getchar()) != '\n' && c != EOF)
        ;
}
```

---

## Question 5 — Ajouter le vote blanc

```c
int votes_blanc = 0;

if      (choix[0] == 'A' || choix[0] == 'a') { votes_a++;     total++; }
else if (choix[0] == 'B' || choix[0] == 'b') { votes_b++;     total++; }
else if (choix[0] == 'V' || choix[0] == 'v') { votes_blanc++; total++;
    printf("Vote blanc enregistre.\n"); }
else { printf("Choix invalide. Entrez A, B ou V.\n"); continue; }

printf("Votes blancs : %d (%.2f%%)\n",
       votes_blanc, (float)votes_blanc / total * 100.0f);

if      (votes_a > votes_b) printf("Vainqueur : Candidat A\n");
else if (votes_b > votes_a) printf("Vainqueur : Candidat B\n");
else                        printf("Egalite !\n");
```

---
Realisee par HOUESSOU JOSEPH-MARIE
