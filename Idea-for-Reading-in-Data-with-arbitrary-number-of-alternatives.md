1. alt_names = get_altnames(theXlsxFile)
2. nalts = len(alt_names)
3. the output matrix is an nalts x nalts matrix
4. Need to know the number of rows to read through...
5. Need firstcol, and thirdcol like in get_altnames, that will tell us the row/column of the vote
6. The "secondcol" will tell us the vote value.
7. Need to take firstcol value (which will be an altName) and get it's index in alt_names this will be the row name of the vote.
8. Similarly for thircol value, its index in alt_names is the column for the vote.
9. Second col is the value of the vote (as the weird string >, >>, <<, <, E, so it needs to be turned into a number).
10. Place the value from 9. in the the output matrix (step 3) in row number found in (step 7) and column (in step 8) 