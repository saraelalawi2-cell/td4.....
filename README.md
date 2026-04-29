int EstCeQueABR(SEARCH_TREE A)
{
    LISTE *L = NULL;

    /* Transformer l'arbre en liste triée (parcours infixe) */
    ConstListeTriee(A, &L);

    /* Si l'arbre est vide, on retourne 0 */
    if (A == NULL)
        return 0;

    /* Si un seul noeud, c'est un ABR */
    else if ((A->left == NULL) && (A->right == NULL))
        return 1;

    else {

        /* Vérifier si la liste est triée correctement */
        while (L->suivant != NULL)
        {
            /* Si un élément est plus grand que le suivant,
               alors ce n'est pas un ABR */
            if (L->val > L->suivant->val)
                return 0;

            L = L->suivant;
        }
    }

    /* Si tout est correct, c'est un ABR */
    return 1;
}

/* Trouver la plus petite valeur de l'arbre */
element_type LePlusPetit(SEARCH_TREE A)
{
    /* Aller toujours à gauche */
    while (A->left != NULL)
        A = A->left;

    /* Retourner la valeur la plus à gauche */
    return A->element;
}
