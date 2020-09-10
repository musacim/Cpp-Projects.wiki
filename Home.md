Three basic implementations are placed inside C++ Projects folder.

**1- Gaussian Elimination with Partial Pivoting**

Project Goals:

In this project, we will be implementing the Gaussian elimination algorithm with partial pivoting together with backward substitution to solve Ax = b, where A is an n⇥n square matrix.
Our program will read A and b from two input files and output the solution x as a text file.
Programming Details:
Our program  
• have two command line arguments for the parameters.The first argument is the name of the file we read the A matrix from, and the second argument is the name of the file we read the b vector from. Each line in a file represents a row,
Example:  The file “A.txt” contains:
3.14 1.59 2.65 3.58
9.79 3.23 8.46 2.64
3.38 3.27 9.50 2.88
4.19 7.16 9.39 9.37

The file “b.txt” contains:
5.10
5.82
0.97
4.94

**2- Computing Eigenvalues and Eigenvectors using Normalized Power Iteration together with Deflation**

Project Goals:
In this project, we will be implementing the normalized power iteration algorithm together with deflation to find two eigenvalues and corresponding eigenvector for the dominant eigenvalue of a given matrix A, where A is a square matrix.
Our program will read A from an input file and output the dominant eigenvalue, its corresponding eigenvector and the next eigenvalue as a text file.
Example:
The file “A.txt” contains:
3.14 1.59 2.65 3.58
9.79 3.23 8.46 2.64
3.38 3.27 9.50 2.88
4.19 7.16 9.39 9.37
Tolerance is given as 1e-6.
Then the output file should contain:
Eigenvalue#1: 20.49
0.35
0.62
0.55
1.00
Eigenvalue#2: 3.91
Programming Details:
Our program 
• have three command line arguments for the parameters. The first argument is the name of the file we read the matrix from, the second argument is the tolerance, which will be used in the normalized power iteration algorithm, and the third argument is the name of our output file,

**3- Secant and Bisection Methods**

Project Goals:
In this project we will be implementing secant and bisection algorithms in order to solve 𝑓(𝑥)=0 for any given polynomial f.
Our program will take the coefficients of the function, initial guesses and the tolerance value as command line arguments and return the resulting values of x as well as the numbers of iterations for each method. We will implement both methods separately first. Then we will use a hybrid method where we start with bisection methods for the first two iterations and then continue with secant method for the rest of the iterations. Our program will print out the number of iterations required for each of the 3 methods (i.e., bisection, secant, and hybrid).
Project Details:
-We have n+1 command line inputs for the coefficients of 𝑓(𝑥)=𝑎𝑛𝑥𝑛+𝑎𝑛−1𝑥𝑛−1+⋯+𝑎1𝑥+𝑎0 in the order from 𝑎𝑛 to 𝑎0. Use dynamically allocated memory to store these.
-We have 3 more command line arguments for the initial guesses 𝑥0, 𝑥1 (𝑥1>𝑥0) and the tolerance value 𝑡𝑜𝑙.
Example:
The command line arguments are:
2 2 -7 1 -7 1.5 1.8 0.001
For example, our program will solve 2𝑥4+2𝑥3−7𝑥2+𝑥−7=0 and find a root close to 1.67.
