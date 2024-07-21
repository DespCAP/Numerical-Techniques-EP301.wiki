Help on module matrix:
```
NAME
    matrix - Created on Thu Jun 27 2024, 11:49:31

DESCRIPTION
    @author: Amoy Ashesh

FUNCTIONS
    check(x, xn, n)
        A function to check if two lists are equal.
    
    gauss_elimination(N, A, B)
        A function to solve a system of linear equations using the
        Gauss Elimination method.
        
        The equations are of the form:
        
        A.X = B
        
        Parameters
        ----------
        N : int
            The number of equations.
            
        A : 2D list
            The coefficient matrix.
        
            Example:
            [[a11, a12, a13],
                [a21, a22, a23],
                [a31, a32, a33]]
        
        B : list
            The constant matrix.
        
            Example:
            [b1, b2, b3]
        
        Returns
        -------
        d : list
            The solution to the system of linear equations.
    
    gauss_elimination_pivoting(N, A, B)
        A function to solve a system of linear equations using the
        Gauss Elimination with Pivoting method.
        
        The equations are of the form:
        
        A.X = B
        
        Parameters
        ----------
        N : int
            The number of equations.
            
        A : 2D list
            The coefficient matrix.
        
            Example:
            [[a11, a12, a13],
                [a21, a22, a23],
                [a31, a32, a33]]
        
        B : list
            The constant matrix.
        
            Example:
            [b1, b2, b3]
        
        Returns
        -------
        d : list
            The solution to the system of linear equations.
    
    gauss_jordan(N, A, B)
        A function to solve a system of linear equations using the
        Gauss Jordan Elimination method.
        
        The equations are of the form:
        
        A.X = B
        
        Parameters
        ----------
        N : int
            The number of equations.
            
        A : 2D list
            The coefficient matrix.
        
            Example:
            [[a11, a12, a13],
                [a21, a22, a23],
                [a31, a32, a33]]
        
        B : list
            The constant matrix.
        
            Example:
            [b1, b2, b3]
        
        Returns
        -------
        sol : list
            The solution to the system of linear equations.
    
    jacobi(N, A, B, print_iter=False, max_iter=2000)
        A function to solve a system of linear equations using the
        Jacobi Iterative method.
        
        The equations are of the form:
        
        A.X = B
        
        WARNING: The method may not converge for all matrices.
        ----------
        
        Parameters
        ----------
        
        N : int
            The number of equations.
            
        A : 2D list
            The coefficient matrix.
        
            Example:
            [[a11, a12, a13],
                [a21, a22, a23],
                [a31, a32, a33]]
        
        B : list
            The constant matrix.
        
            Example:
            [b1, b2, b3]
            
        print_iter : bool
            (Optional)
            Whether to print the iterations or not.
        
        max_iter : int
            (Optional)
            The maximum number of iterations.
        
        Returns
        -------
        x : list
            The solution to the system of linear equations.
    
    lu_decomp(N, A, B)
        A function to solve a system of linear equations using the
        LU-decomposition method.
        
        The equations are of the form:
        
        A.X = B
        
        Parameters
        ----------
        N : int
            The number of equations.
            
        A : 2D list
            The coefficient matrix.
        
            Example:
            [[a11, a12, a13],
                [a21, a22, a23],
                [a31, a32, a33]]
        
        B : list
            The constant matrix.
        
            Example:
            [b1, b2, b3]
        
        Returns
        -------
        x : list
            The solution to the system of linear equations.
    
    mx_elem_rw(m, k, n)
        A function to find the row with the maximum element in a given column.
    
    sw_rws(a, b)
        A function to swap two rows of a matrix.

FILE
    ~\matrix.py
```

