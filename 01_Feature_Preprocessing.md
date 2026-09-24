- Feature Preprocessing = Improve existing features.

| Method                       | Example                                                              |
| ---------------------------- | -------------------------------------------------------------------- |
| **Feature Transformation**   | Convert Temperature from °F to °C, apply log transformation to sales |
| **Feature Scaling**          | Normalize Temperature from 38°C → 0.85                               |
| **One-Hot Encoding**         | Season = Summer → [1,0,0,0]                                          |
| **Label Encoding**           | Chennai = 1, Mumbai = 2, Delhi = 3                                   |
| **Combine Sparse Classes**   | Rare events (Hackathon, Seminar, Workshop) → "Other Events"          |
| **Missing Value Imputation** | Fill missing Temperature with average value                          |
| **Outlier Treatment**        | Replace abnormal Temperature = 80°C with reasonable value            |
| **Binning / Discretization** | Temperature → Cool, Warm, Hot, Very Hot                              |
| **Text Cleaning**            | "Sports Day", "sports day" → "Sports Day"                            |
| **Feature Selection**        | Remove irrelevant columns such as Record ID                          |
| **Handling Skewness**        | Log-transform highly skewed Sales data                               |
| **Standardization**          | Convert features to mean = 0, std = 1                                |


### Feature Transformation
- Example:
- Replacing variable by function like log, exp, square/cube, Reciprocal.
- Right skewed ---> log (x+c) or nth root ---> gaussian
- left skewed ---> exp or pow ---> gaussian
- multipling each sample does not effect the data
- Choose any cloumn with numerical values, lets say Item_Visibility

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
- Choose any two cloumn with numerical values, lets say Item_Visibility, MRP