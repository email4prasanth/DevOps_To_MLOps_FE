- Feature Preprocessing = Improve existing features.

| Method                               | Example                                                 |
| ------------------------------------ | ------------------------------------------------------- |
| **Feature Transformation**           | Temperature 38°C → Normalized value 0.85                |
| **Feature Scaling**                  | Sales 500 → Scale between 0 and 1                       |
| **Feature Encoding**                 | Chennai → 1, Bangalore → 2                              |
| **Missing Value Handling**           | Missing temperature → Replace with average temperature  |
| **Outlier Treatment**                | Temperature 100°C → Correct/remove extreme value        |
| **Feature Discretization (Binning)** | Temperature 38°C → "Very Hot"                           |
| **Feature Selection**                | Keep Temperature and Holiday, remove irrelevant columns |

### Feature Transformation
- Example:
- Replacing variable by function like log, exp, square/cube, Reciprocal.
- Right skewed ---> log (x+c) or nth root ---> gaussian
- left skewed ---> exp or pow ---> gaussian
- multipling each sample does not effect the data

### Feature Scaling
- Two types of scaling 
    1. min-max scaling: Transforms values to a specified range, typically [0,1].

    $$
    x_{\text{scaled}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}
    $$

    2. standard scaling: Transforms data to have mean 0 and standard deviation 1.
    
    $$
    z = \frac{x - \mu}{\sigma}
    $$
