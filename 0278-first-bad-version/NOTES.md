1st Approch :
Using For loop if(isBadVersion(i)) return i;
it exceed time limit 

2nd Approch BINARY SEARCH
easy approch as n can be in billion 
and binary need sort elements and here we know if bad version is generated next will also bad . it is already sorted 
so mid=left+(right-left)/2; calculates value mid and pass through the fun if true (bad),  right = mid else false(good).
