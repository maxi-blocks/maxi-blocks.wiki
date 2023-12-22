1. Avoid direct use of stores if you use the same one several times, especially in loops. Better to assign a variable to a store, and use it. Same if you use the same selectors from this store.
2. Try to avoid loops, especially loops inside loops. Sometimes ```for ... in``` or ```for ... of``` is faster than ```forEach```. Test each case. 
3. .replace is often slow. Try a regex instead, and move it outside any loop if possible.
4. Avoid defining complex functions inside loops, better move it outside the loop and pass whatever you need as a parameter. 
5. Passing complex objects as parameters may slow down the function, try to pass only what you need for that function.
6. Use early function returns for conditions, especially if you need to return null in some cases. 
7. Define complex conditions as a variable and use it if you need it several times in the same function. 
8. Try to simplify complex conditions. If you use 3 ```else if``` and more, most likely you can simplify it.
9. Better define repeated code as a function, if possible, and use it.
10. Ask AI to optimize your code, but be careful, always test it, test it, test it.