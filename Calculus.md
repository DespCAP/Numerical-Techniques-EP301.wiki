# Help on module calculus:

NAME
    calculus - Created on Thu Jun 27 2024, 16:30:54

DESCRIPTION
    @author: Amoy Ashesh
```
FUNCTIONS
    derv_central_diff(x, y, x0)
        This function computes the central difference (crude numerical second derivative) of a given set of data points
        (x,y) at a point x0.
        
        Parameters:
        -----------
        x : numpy array
            The data points in the x-axis.
        y : numpy array
            The data points in the y-axis.
        x0 : float
            The point at which the central difference is to be computed.
        
        Returns:
        --------
        y_prime : float
            The central difference at the point x0.
    
    derv_fwd_diff(x, y, x0)
        This function computes the forward difference(crude numerical first derivative) of a given set of data points
        (x,y) at a point x0.
        
        Parameters:
        -----------
        x : numpy array
            The data points in the x-axis.
        y : numpy array
            The data points in the y-axis.
        x0 : float
            The point at which the forward difference is to be computed.
        
        Returns:
        --------
        y_prime : float
            The forward difference at the point x0.
    
    derv_richardson_extrapolation(x0: float, fx, h=1e-05)
        This function computes the Richardson extrapolation of a given function f(x) at a point x0.
        (This is the most accurate numerical first derivative method in this module)
        
        Parameters:
        -----------
        x0 : float
            The point at which the Richardson extrapolation is to be computed.
        fx : function
            The function f(x) whose Richardson extrapolation is to be computed.
        h : float
            (Optional)
            The step size for the numerical differentiation. Default is 0.00001.
        
        Returns:
        --------
        fx_prime : float
            The Richardson extrapolation at the point x0.
    
    gauss_hermite(f, weights=[0.0199532, 0.393619, 0.945309, 0.393619, 0.0199532], nodes=[-2.02018, -0.958572, 0, 0.958572, 2.02018])
        Function to compute the integral of a given function using the Gaussian Hermite rule.
        
        Parameters:
        -----------
        f : function
            The function f(x) to be integrated.
        weights : numpy array
            (Default = [0.0199532,0.393619,0.945309,0.393619,0.0199532])
            The array of weights.
        nodes : numpy array
            (Default = [-2.02018,-0.958572,0,0.958572,2.02018])
            The array of nodes.
        
        Returns:
        --------
        I : float
            The computed integral
    
    gauss_laguarre(f, weights=[0.521756, 0.398667, 0.0759424, 0.00361176, 2.337e-05], nodes=[0.26356, 1.4134, 3.59643, 7.808581, 12.6408])
        Function to compute the integral of a given function using the Gaussian Laguarre rule.
        
        Parameters:
        -----------
        f : function
            The function f(x) to be integrated.
        weights : numpy array
            (Default = [0.521756,0.398667,0.0759424,0.00361176,0.00002337])
            The array of weights.
        nodes : numpy array
            (Default = [0.26356,1.4134,3.59643,7.808581,12.6408])
            The array of nodes.
        
        
        Returns:
        --------
        I : float
            The computed integral.
    
    gaussian_4_point(a, b, f)
        Function to compute the integral of a given function using the Gaussian 4-point rule.
        
        Parameters:
        -----------
        a : float
            The lower limit of integration.
        b : float
            The upper limit of integration.
        f : function
            The function f(x) to be integrated.
        
        Returns:
        --------
        I : float
            The computed integral.
    
    gaussian_integration(a, b, f, weights, nodes)
        Function to compute the integral of a given function using the Gaussian Integration rule.
            
        Parameters:
        -----------
        a : float
            The lower limit of integration.
        b : float
            The upper limit of integration.
        f : function
            The function f(x) to be integrated.
        weights : numpy array
            (Default = [0.236927,0.478629,0.568889,0.478629,0.236927])
            The array of weights.
        nodes : numpy array
            (Default = [-0.90618,-0.538469,0,0.538469,0.90618])
            The array of nodes.
        
        Returns:
        --------
        I : float
            The computed integral.
    
    phase_space_plot(x0, v0, fxv, dt=0.1, n=1000, plot=True)
        This function plots the phase space of a given set of data points (x,y). It also plots the X-T plot.
        It returns the lists of positions and velocities.
        
        Parameters:
        -----------
        x0 : float
            The initial position.
        v0 : float
            The initial velocity.
        fxv : function
            The function f(x,v) which defines the differential equation.
        dt : float
            (Optional)
            The step size for the numerical integration. Default is 0.1.
        n : int
            (Optional)
            The number of iterations for the numerical simulation. Default is 1000.
        plot : bool
            (Optional)
            If True, it plots the phase space and X-T plot. Default is True.
        
        Returns:
        --------
        The phase space plot and the X-T plot.
        
        x : list
            The list of positions.
        v : list
            The list of velocities.
    
    simpson(x, h, f)
        Function to compute the integral of a given function using the Simpson's rule.
        
        Parameters:
        -----------
        x : numpy array
            The array of x values.
        h : float
            The step size.
        f : numpy array
            The array of f(x) values.
        
        Returns:
        --------
        comp_smp : float
            The computed integral.
    
    simpson_3_8th(x, h, f)
        Function to compute the integral of a given function using the Simpson's 3/8th rule.
        
        Parameters:
        -----------
        x : numpy array
            The array of x values.
        h : float
            The step size.
        f : numpy array
            The array of f(x) values.
        
        Returns:
        --------
        comp_smp : float
            The computed integral.
    
    trapezoidal(x, h, f)
        Function to compute the integral of a given function using the trapezoidal rule.
        
        Parameters:
        -----------
        x : numpy array
            The array of x values.
        h : float
            The step size.
        f : numpy array
            The array of f(x) values.
        
        Returns:
        --------
        comp_trap : float
            The computed integral.

FILE
    ~\calculus.py
```