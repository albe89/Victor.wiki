# Protein structure alignment using CE algorithm

## Specifications:

Calculate the best alignment path, defined by aligned fragment pairs, between two chains of two different proteins.

## Input:

* Two PDB files encoded the structure of two proteins.

## Output:

* A PDB files encoded the structure of the two chains selected, the second chain with the coordinates of his atoms modified according to the best path discovered.

* A PDB file encoded the structure of the modified chain ONLY.
* A score called CEScore that give the quality of the path selected.
* RMSD score.

##Description of the work:

The work can be divided in the following four steps:

* Calculate the inter-residue distaces:

For each selected chain the method calculate the distance between each C-alpha atome of each amminoacide agaist each other.

* Create the similarity matrix:

The entry of this matrix conteins the distance between each possible fragment in the first chain agaist the distance between each possible fragment in the second chain, neighbors excluded.
This scores are used to evaluate how well two fragments foriming an AFP (Alignement Fragment Pair).

* Discover the best paths:

This part is the core of the program where searching through the similarity matrix the best 20 paths are found.

During the search the algorithm try to insert gaps if the score of the path improved, the maximun length of a gap is fixed (30) and a gap can exists only in one of the the two fragments.

The search is efficient because if a starting point is leading to an alignment of length lower then the one found so far this are discarted and the are thresholds such as D0=3 Amstrong and D1= 4 Amstrong that during the search allow to stop the current interetion if the score is getting worst.

* Selection of the best path:

The superimposition is made using the Kabsch algorithm.

For choosing the best path among the 30 found in the previous step the RMSD score of each one is calculated and the path with the lower value is selected.

##How to run the application:

The application is called CEmain and require serveral parameters:

- -i: the first PDB file (mandatory)
- -j the second PDB file (mandatory)
- -m the size of the AFP (defalut: 8)
- -c the name of the chain of the first protein (default: first chain)
- -d the name of the chain of the second protein (default: first chain)
- -l the number of the model of the first protein
- -n the number of the model of the second protein
- -o the name of the file in output (default: chainID1_chainID2)
- -v verbose

Exemple: _CEmain -i input_1cpc -j input_1col.pdb -c L -d A_

##Additional information:

The Eigen library and Kabasch algorithm have been used and integreted in the Victor project in the tool section.

##future work:

The unit test of the main funtions are not finished so not inclued in the project yet.
The last optimization of the path using the z score for statistical relevance is not implemented yet.
The wiki is not exhaustive yet.

##References:

[1]Protein structure alignment by incremental combinatorial extension (CE) of the optimal path.
Ilya N.Shindyalov and Philip E.Bourne.




