Index file must follow this format : 
```
docNames \n
<docName1.txt> <docName2.txt> ... \n
numOfDocs \n
<>
vocabSize \n
<>
vocabulary \n
<>
matrixScores \n
nRows : <> \n
nCols : <> \n
Indices
0 : 0, 6, 7, 9, 13
1 : 0, 1, 2, 8, 11, 12
2 : 3, 4, 5, 7, 10
Data
```

### Example of index file content : 

```
docNames
file1.txt file2.txt file3.txt
numOfDocs
3
vocabSize
14
vocabulary
like best plai can fly beauti cat bird friend eat anim dog human felin
matrixScores
nRows : 3
nCols : 14
Indices
0 : 0, 6, 7, 9, 13
1 : 0, 1, 2, 8, 11, 12
2 : 3, 4, 5, 7, 10
Data
0 : 0.22927006304670033, 0.47845329415206167, 0.22927006304670033, 0.47845329415206167, 0.47845329415206167
1 : 0.18800145169829427, 0.3923317012046905, 0.3923317012046905, 0.3923317012046905, 0.3923317012046905, 0.3923317012046905
2 : 0.47845329415206167, 0.47845329415206167, 0.47845329415206167, 0.22927006304670033, 0.47845329415206167
```