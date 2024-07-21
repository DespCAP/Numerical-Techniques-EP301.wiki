Help on module diffeqns:
```
NAME
    diffeqns - Created on Thu Jul 09 2024, 14:51:15

DESCRIPTION
    @author: Amoy Ashesh

FUNCTIONS
    heat_diffusion(xn, tn, ui0, tau=0.1, h=0.1, a=0.5, n=50, plot=True)
        Function to solve the heat diffusion equation using the finite difference method.
        
        ∂u/∂t = a*∂^2u/∂x^2
        
        Parameters:
        -----------
        xn : float
            The final x value.
        tn : float
            The final t value. 
        ui0 : list
            The initial condition.
        tau : float
            (Optional)
            The time step. Default is 0.1.
        h : float
            (Optional)
            The space step. Default is 0.1. 
        a : float
            (Optional)
            The diffusion constant. Default is 0.5.
        n : int
            (Optional)
            The number of iterations. Default is 50.
            
        Returns:
        --------
        u : numpy array
            The solution.
    
    sde(f, x_val, e_range, tolerance=0.6, error=0.09, h=0.01, plot=True)
        Function to solve the Schrodinger equation using the 2 simultaneous differential equations solver method.
        
        d^2(ψ)/dx^2 = -2Eψ (ℏ/m  = 1)
        
        Parameters:
        -----------
        f : function
            The function f(x,ψ,E) which defines the differential equation.
        x_val : numpy array
            The array of x values.
        e_range : numpy array
            The array of energy values.
        tolerance : float
            (Optional)
            The tolerance for the solution. Default is 0.6.
        error : float
            (Optional)
            The error tolerance for the solution. Default is 0.09.
        h : float
            (Optional)
            The step size for the numerical integration. Default is 0.01.
        plot : bool
            (Optional)
            If True, it plots the solutions. Default is True.
        
        Returns:
        --------
        sol : list
            The list of solutions.
    
    shooting(f, x_val, b0, bl, v0, v1, tolerance=1e-05, plot=True)
        Function to solve the boundary value problem using the shooting method.
        
        dv/dx = f(x,y) and dy/dx = v
        
        Parameters:
        -----------
        f : function
            The function f(x,y) which defines the differential equation.
        x_val : numpy array
            The array of x values.
        b0 : float
            The initial boundary condition.
        bl : float
            The final boundary condition.
        v0 : float
            The initial guess for the slope.
        v1 : float
            The final guess for the slope.
        tolerance : float
            (Optional)
            The tolerance for the solution. Default is 0.00001.
        plot : bool
            (Optional)
            If True, it plots the solutions. Default is True.
        
        Returns:
        --------
        p : list
            The list of solutions.
        sol : list
            The list of solutions.
        sol_v : list
            The list of velocities.

FILE
    ~\diffeqns.py
```

