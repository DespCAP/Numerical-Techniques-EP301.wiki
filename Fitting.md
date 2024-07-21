Help on module fitting:
```
NAME
    fitting - Created on Thu Jun 27 2024, 15:07:31

DESCRIPTION
    @author: Amoy Ashesh

FUNCTIONS
    gregory_newton_interpolation(x_train, y_train, x_test)
        This function computes the Gregory-Newton interpolation polynomial for a given set
        of training data points (x_train,y_train) and returns the interpolated values
        at the test points x_test.
        
        WARNING: This function is inaccurate and may produce erroneous results.
        ----------
        
        Parameters:
        -----------
        x_train : numpy array
            The training data points in the x-axis.
        y_train : numpy array
            The training data points in the y-axis.
        x_test : numpy array
            The test data points in the x-axis.
        
        Returns:
        --------
        y_test : numpy array
            The interpolated values at the test points x_test.
    
    lagrange_interpolation(x_train, y_train, x_test, n)
        This function computes the Lagrange interpolation polynomial of degree n
        for a given set of training data points (x_train,y_train) and returns the
        interpolated values at the test points x_test.
        
        Parameters:
        -----------
        x_train : numpy array
            The training data points in the x-axis.
        y_train : numpy array
            The training data points in the y-axis.
        x_test : numpy array
            The test data points in the x-axis.
        n : int
            The degree of the Lagrange interpolation polynomial.
        
        Returns:
        --------
        y_test : numpy array
            The interpolated values at the test points x_test.
    
    neville_interpolation(x_train, y_train, x_test)
        This function computes the Neville interpolation polynomial for a given set
        of training data points (x_train,y_train) and returns the interpolated values
        at the test points x_test.
        
        Parameters:
        -----------
        x_train : numpy array
            The training data points in the x-axis.
        y_train : numpy array
            The training data points in the y-axis.
        x_test : numpy array
            The test data points in the x-axis.
        
        Returns:
        --------
        y_test : numpy array
            The interpolated values at the test points x_test.
    
    newton_interpolation(x_train, y_train, x_test, n)
        This function computes the Newton interpolation polynomial of degree n
        for a given set of training data points (x_train,y_train) and returns the
        interpolated values at the test points x_test.
        
        Parameters:
        -----------
        x_train : numpy array
            The training data points in the x-axis.
        y_train : numpy array
            The training data points in the y-axis.
        x_test : numpy array
            The test data points in the x-axis.
        n : int
            The degree of the Newton interpolation polynomial.
        
        Returns:
        --------
        y_test : numpy array
            The interpolated values at the test points x_test.
    
    rational_interpolation(x_train, y_train, x_test)
        This function computes the rational interpolation polynomial for a given set
        of training data points (x_train,y_train) and returns the interpolated values
        at the test points x_test.
        
        WARNING: This function is inaccurate and may produce erroneous results.
        ----------
        
        Parameters:
        -----------
        x_train : numpy array
            The training data points in the x-axis.
        y_train : numpy array
            The training data points in the y-axis.
        x_test : numpy array
            The test data points in the x-axis.
        
        Returns:
        --------
        y_test : numpy array
            The interpolated values at the test points x_test.

FILE
    ~\fitting.py
```

