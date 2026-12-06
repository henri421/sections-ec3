# M_cr par éléments finis : validation

Module `src/instabilite/mcr-numerique.ts`, tests `tests/mcr-numerique.test.ts` et
`tests/instabilite/deversement-conditions.test.ts`.

Méthode : énergie du second ordre du déversement élastique (Timoshenko et Gere, *Theory of Elastic
Stability*, ch. 6 ; Trahair, *Flexural-Torsional Buckling of Structures*). Éléments de poutre à fonctions
cubiques d'Hermite pour v et θ, 40 éléments, intégration de Gauss à 4 points, plus petit facteur critique
positif par Cholesky puis Jacobi. Aucune table de coefficients C_1, C_2, C_3 n'est reprise.

| Cas | Référence | Écart admis |
|---|---|---|
| Moment uniforme, appuis à fourche | solution exacte de Vlasov | 0,01 % |
| Moment uniforme, rotation latérale et gauchissement bloqués aux deux bouts (k = k_w = 0,5) | solution exacte, longueur L/2 | 0,01 % |
| Charge concentrée à mi-portée, centre de cisaillement, I_w = 0 | P_cr = 16,94 √(EI_z GI_t)/L² | 0,2 % |
| Charge répartie, centre de cisaillement, I_w = 0 | (qL)_cr = 28,3 √(EI_z GI_t)/L² | 0,3 % |
| Console, charge au bout libre, centre de cisaillement, I_w = 0 | P_cr = 4,013 √(EI_z GI_t)/L² | 0,2 % |
| Charge répartie, IPE 300, 6 m, centre et semelle supérieure | expression à trois termes (C_1 = 1,132 ; C_2 = 0,459) | 1 % et 3 % |
| Charge concentrée à mi-portée, IPE 300, 6 m | C_1 = 1,365 | 3 % |
| Moments d'extrémité, ψ = 0 | C_1 entre 1,75 et 1,88 | — |
| Maillage de 20 et de 40 éléments | convergence | 0,1 % |

Cas d'application : le cas isostatique à fourches garde l'expression à trois termes (résultats antérieurs
inchangés). Tout autre cas passe par les éléments finis. Console : encastrement complet imposé à gauche,
extrémité libre à droite, charge concentrée au bout libre. Profils non doublement symétriques : seul le cas
classique est traité, sinon M_cr est à saisir.
