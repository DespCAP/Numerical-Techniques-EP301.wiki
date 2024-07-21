Help on module roots:
```
NAME
    roots - Created on Thu Jul 14 2024, 05:56:15

DESCRIPTION
    @author: Amoy Ashesh

FUNCTIONS
    bisection(r1, r2)
        This function computes the root of a given function using the bisection method.
        
        Parameters:
        -----------
        r1 : float
            The first guess of the root.
        r2 : float
            The second guess of the root.
        
        Returns:
        --------
        x : float
            The root of the function.
    
    bracketing(f, a, b, error=1e-06, print_intermediate=False)
        This function computes the bracketing points of a given function.
        
        Parameters:
        -----------
        f : function
            The function whose bracketing points are to be computed.
        a : float
            The first guess of the bracketing point.
        b : float
            The second guess of the bracketing point.
        error : float
            The error tolerance.
        print_intermediate : bool
            If True, prints the intermediate bracketing points.
        
        Returns:
        --------
        x1 : float
            The bracketing point of the function.
    
    bracketing_fp(f, a, b, error=1e-06)
        This function computes the bracketing points of a given function using the false position method.
        
        Parameters:
        -----------
        f : function
            The function whose bracketing points are to be computed.
        a : float
            The first guess of the bracketing point.
        b : float
            The second guess of the bracketing point.
        error : float
            (Optional)
            The error tolerance. Default is 1e-6.
        
        Returns:
        --------
        x1 : float
            The root of the function.
    
    deflate(a)
        This function computes the roots of a polynomial using the Newton-Raphson method. 
        
        Parameters:
        -----------
        a : list
            The coefficients of the polynomial.
        
            Example: For the equation: x^2 - 4x + 2 = 0;
        
            a = [1,-4,2]
            
        Returns:
        --------
        roots : list
            The roots of the polynomial.
    
    derv(coeff, x)
        Helper function to compute the derivative of a polynomial at a given point.
    
    dx(x, y, fn, h=1e-07)
        Helper function to compute the x-derivative of a function at a given point.
    
    dy(x, y, fn, h=1e-07)
        Helper function to compute the y-derivative of a function at a given point.
    
    fp(f, r0, r1)
        This function computes the root of a given function using the false position method.
    
    j_matrix(f, g, x, y)
        Helper function to compute the Jacobian matrix of a given system of equations.
    
    muller(x, fn, error=1e-08)
        This function computes the root of a given function using the Muller's method.
        
        Parameters:
        -----------
        x : list
            The initial guesses of the root.
            Close points to the root to be determined.
        fn : function
            The function whose root is to be computed.
        error : float
            (Optional)
            The error tolerance. Default is 0.00000001.
        
        Returns:
        --------
        x[-1] : float
            The root of the function.
    
    nl_solver(f, g, error=1e-08)
        This function computes the roots of a system of Non-Linear simultaneous equations.
        
        Parameters:
        -----------
        f : function
            The first equation of the system.
        g : function
            The second equation of the system.
        error : float
            (Optional)
            The error tolerance. Default is 1e-8.
        
        Returns:
        --------
        x : float
            The root of the first equation.
        y : float
            The root of the second equation.
    
    nwrp(f, f_prime, x0, error=1e-06)
        This function computes the root of a given function using the Newton-Raphson method.
        
        Parameters:
        -----------
        f : function
            The function whose root is to be computed.
        f_prime : function
            The derivative of the function.
        x0 : float
            The initial guess of the root.
        error : float
            (Optional)
            The error tolerance. Default is 1e-6.
        
        Returns:
        --------
        x1 : float
            The root of the function.
    
    poly(coeff, x)
        Helper function to compute the value of a polynomial at a given point.
    
    scan_br(fn, h, arr)
        This function computes the bracketing points of a given function for any given number of roots .
        
        Parameters:
        -----------
        fn : function
            The function whose bracketing points are to be computed.
        h : float
            The step size.
        arr : list
            The range of the function.
        
        Returns:
        --------
        br : list
            The bracketing points of the function.
    
    secant(f, x0, x1, error=1e-06)
        This function computes the root of a given function using the secant method.
        
        Parameters:
        -----------
        f : function
            The function whose root is to be computed.
        x0 : float
            The first guess of the root.
        x1 : float
            The second guess of the root.
        error : float
            (Optional)
            The error tolerance. Default is 1e-6.
        
        Returns:
        --------
        x2 : float
            The root of the function.
    
    solve(x, y, f, g)
        Helper function to solve a system of Non-Linear simultaneous equations.

FILE
    ~\roots.py
```

