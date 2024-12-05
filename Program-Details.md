## Program functioning

### Numeric part

#### Functioning

The numerical part is responsible for transforming the quadric into canonical form through a translation and a rotation. Currently, the two transformations is executed in two orders:
- **In the case of centered quadrics and the parabolic cylinder**, the translation is performed first, followed by the rotation.
- **In all the other non-centered quadrics**, the order is reversed.
The order is important because it affects the visualization of the quadric transformation, so the graphical part.
The numerical part saves, in a dictionary that is returned to the graphic part, all the necessary information for the latter: a translation vector and a rotation matrix, the matrix $\overline A$ (in three versions: original, after the first transformation, and after the second), the three equations of the quadric corresponding to the three versions of $\overline A$, and the type of quadric.
The process of bringing the quadric into canonical form is described in detail, from a mathematical point of view, in the wiki "applying transformations to the quadric"

#### Modules

The numerical part is divided into the following modules:
- **transformer.py**: contains the function `canonize_quadric` which takes as input a string representing the equation of the quadric and outputs a dictionary containing various information about the quadric and its transformations. It includes various support functions that are responsible for bringing the quadric into canonical metric form and calculating the necessary transformations to do so.
- **tester.py**: contains `test_quadrics`, a function that generates quadrics for each desired type of quadric and checks that it is classified correctly. Currently, it does not check that the expression/the matrix $\overline A$ of the quadric in canonical metric form (output by `canonize_quadrics`) actually contains only the terms expected from the classification theorem. See "testing" for details.
- **checker.py**: contains functions that serve to perform various correctness checks of the algorithm.
- **parabolic_cylinder.py**: contains the function `parabolic_cylinder_canonize` which calculates the necessary transformations to bring a parabolic cylinder into canonical metric form, along with the various support functions. It is located in a separate module because it is calculated differently.
- **misc**: various support functions for other functions and for converting strings into SymPy expressions.
- **classifier.py**: contains a function `classify_quadric` which returns an integer that classifies the quadric, based on its matrices (each integer is mapped to a type of quadric according to the dictionary `ENUM_QUADRICS`). To do this starting from the string containing the equation, use `expr2classification`.

#### Testing (`tester.py`)

The testing of the numerical part was performed by randomly generating quadrics of known types and verifying:
- Whether the quadric is correctly classified, which can be fully automated in `tester.py`.
- Whether the canonical metric form "reflects" the expected canonical form (for example, an ellipsoid should not contain a rectangular or linear term in canonical metric form) – this aspect (let's call it "term checking") has not yet been automated in `tester.py` but has been done manually.

Testing was performed for each type of quadric, although not in the most general way, by inserting coefficients that introduce random rotations/translations starting from the implicit canonical metric forms.

No errors have been encountered so far, except in one case: the parabolic cylinder. In fact, it sometimes fails to be brought into canonical metric form correctly, probably due to repeated rounding errors caused by SymPy (which generally struggles to perform the required calculations accurately).

It could be tested completely randomly (i.e., starting from a generic second-degree polynomial with random coefficients) once the aforementioned "term checking" has been automated.

### Graphical part

The graphic part renders the transformation of the quadric from its original form to canonical form in Manim. Currently, it doesn't support "complex" quadrics: complex ellipsoid, complex cone, complex elliptic cylinder, complex intersecting planes, complex parallel planes.

#### Functioning

After obtaining everything necessary (the previously mentioned dictionary) from the numerical part, the graphic part works as follows:

1. Manim requires functions in parametric form to operate and does not accept implicit equations. Therefore, starting from the implicit canonical metric equation, we easily obtain the parametric form (see wiki "parametric form" and apply the transformations in reverse to obtain the original quadric. In fact, this allows us to obtain the parametric form of the original quadric without having to apply general parametrization methods, which would be more difficult to implement. This part is not rendered. In certain cases (e.g., a two-sheeted hyperboloid), only one sheet is parametrically generated, and the other is obtained by reflecting the first sheet with respect to the center.

2. The quadric is brought into canonical form by correctly applying the transformations, and the transformation is rendered (see the order of transformations in the numerical part).

#### Modules

- `scene_render.py`: coordinates the various transformations of the quadric, i.e., the scene phases. Sets the axes and the camera position.
- `create_text_overlay.py`: creates the text objects displayed over the quadric transformation and passes them to `scene_render.py`.
- `create_quadric_surface.py`: creates the initial quadric object in canonical form (initially not rendered, see functionality).

#### Testing

Yet to be done.

## Mathematical details

### Transforming the Quadric

Note: Currently, we do not always verify that the isometry $S$ has determinant $1$, but one can easily reduce one with $\det S = -1$ to one with $\det S = 1$ by permuting the columns of $S$ (plus a similar permutation on $D$) thanks to the properties of the determinant and the fact that the canonical form is unique up to permutation of variables.  
Let’s now see the procedure used to bring quadrics to canonical form and obtain the transformations.

- **Centered Quadric Case** (hyperboloids, ellipsoids, cones): regardless of the quadric, the procedure is

    1. Find the center $A\underline{c} - \underline{b} = 0 \iff \underline{c} = A^{-1} \underline{b}$
    
    2. Translate the quadric so that the center is at the origin, i.e., perform the transformation $$\underline{x} = \underline{x}' + \underline{c}$$ which eliminates the linear term $\underline{b} = \underline{0}$ and transforms the constant term to $\delta = \underline{c}^t A \underline{c} + 2 \underline{c}^t \underline{b} + \delta$
    
    3. Diagonalize $A$, i.e., $D = S^t A S$ with $S$ being a change-of-basis matrix with column vectors = eigenvectors (remembering that the transpose equals the inverse for orthogonal matrices) to "straighten" it, i.e., perform the transformation $$\underline{x} = P \underline{x}'$$ leading to the canonical form $$\alpha x^2 + \beta y^2 + \gamma z^2 + 1 = 0$$

- **Non-Centered Quadric Case**:
    - **Paraboloids**, assuming the eigenvalue $\gamma$ associated with $z$ is zero
        1. Diagonalize the quadratic form (therefore diagonalize $A$), i.e., $A = S^t D S$ with $S$ being a change-of-basis matrix, i.e., perform the transformation $\underline{x} = S \underline{x}'$ leading to the form $$\underline{x}^t D \underline{x} + 2 \underline{b}^t S^t \underline{x} + \delta = 0 \iff \alpha x^2 + \beta y^2 + 2 \epsilon x + 2 \xi y + 2 \eta z + \delta = 0$$
        
        2. Complete the squares by adding and subtracting the constant term of each square:  
        $$\begin{aligned}
        &\alpha x^2 + 2 \epsilon x + \beta y^2 + 2 \xi y + 2 \eta z + \delta = 0 \\
        \iff & \alpha x^2 + 2 \epsilon x + \epsilon^2  - \epsilon^2 + \beta y^2 + 2 \xi y + \xi^2 - \xi^2 + 2 \eta z + \delta = 0 \\
        \iff & (\alpha x + \epsilon)^2  + (\beta y + \xi)^2  + 2 \eta z  + \delta - \epsilon^2 - \xi^2 = 0 \\
        \iff & \alpha \left( x + \frac{\epsilon}{\alpha} \right)^2  + \beta \left(y + \frac{\xi}{\beta}\right)^2 + 2 \eta z  + \delta - \epsilon^2 - \xi^2 = 0
        \end{aligned}$$  
        (no transformation is being applied)
        
        3. Translate by  
        $$\begin{cases} 
        x' = x + \frac{\epsilon}{\alpha} \\
        y' = y + \frac{\xi}{\beta} \\
        z' = z 
        \end{cases}$$  
        thus obtaining $$\alpha x^2 + \beta y^2 + 2 \eta z + \delta - \epsilon^2 - \xi^2 = 0$$
    
        4. Eliminate the constant term with an additional translation  
        $$\begin{cases} 
        x' = x \\
        y' = y \\
        z' = z + \frac{\delta - \epsilon^2 - \xi^2}{2 \eta} 
        \end{cases}$$  
        which leads to $$\alpha x^2 + \beta y^2 + 2 \eta z = 0$$
    
    - **Elliptic Cylinder, Hyperbolic Cylinder, and Planes**, assuming the eigenvalue associated with $z$ is zero and $\eta = 0$
        1. Diagonalize the quadratic form $A$, which becomes $D$ through the matrix $S$, leading to the form $$\underline{x}^t D \underline{x} + 2 \underline{b}^t S \underline{x} + \delta = 0 \iff \alpha x^2 + \beta y^2 + \gamma z^2 + 2 \epsilon x + 2 \xi y + \delta = 0$$  
        The applied transformation is thus $$\underline{x} = S \underline{x}'$$
        
        2. Complete the squares by adding and subtracting the constant term of each square:  
        $$\begin{aligned}
        &\alpha x^2 + 2 \epsilon x + \beta y^2 + 2 \xi y + \delta = 0 \\
        \iff & \alpha x^2 + 2 \epsilon x + \epsilon^2  - \epsilon^2 + \beta y^2 + 2 \xi y + \xi^2 - \xi^2 + \delta = 0 \\
        \iff & (\alpha x + \epsilon)^2  + (\beta y + \xi)^2   + \delta - \epsilon^2 - \xi^2 = 0 \\
        \iff & \alpha \left( x + \frac{\epsilon}{\alpha} \right)^2  + \beta \left(y + \frac{\xi}{\beta}\right)^2   + \delta - \epsilon^2 - \xi^2 = 0
        \end{aligned}$$  
        (no transformation is being applied)
        
        3. Translate by  
        $$\begin{cases} 
        x' = x + \frac{\epsilon}{\alpha} \\
        y' = y + \frac{\xi}{\beta} \\
        z' = z 
        \end{cases}$$  
        thus obtaining $$\alpha x^2 + \beta y^2  + \delta - \epsilon^2 - \xi^2 = 0$$
    
        4. Now there are 2 cases, let $\theta = \delta - \epsilon^2 - \xi^2$:
            - **Case $\theta = 0$**: I have planes (distinct intersecting, distinct parallel, double) and I am done, i.e., in canonical form $$\alpha x^2 + \beta y^2 = 0$$
            - **Case $\theta \neq 0$**: I have cylinders and I am done, i.e., in canonical form $$\alpha x^2 + \beta y^2 + \theta = 0$$
    
- **Parabolic Cylinder** (see [Bibliography](#bibliography) for the source)
    1. First determine the main symmetry plane $H$, which is the set of solutions to the least squares system $A\underline{x} + \underline{b} = 0$. The vertex line is $r = Q \cap H$ and thus it suffices to choose a point $\underline{p} \in r$.
    2. For the rotation $S$, note that in the canonical basis of $\mathbb{R}^3$, $e_1$ is the eigenvector corresponding to the only non-zero eigenvalue, so it has the direction of $\text{Row}(A)$, $e_2$ is the normal vector to the tangent plane pointing inward the cylinder, and $e_3$ has the direction of the vertex line. The direction of $e_2$ is determined; therefore, just take $P = (q_1, q_2, q_3) \in \text{SO}(3)$ with $q_1 \in \text{Row}(A)$, $q_2$ normal to $K$ pointing inward $Q$, and $q_3 \in r$.

### Parametric Canonical Forms Used

We do not include those for "imaginary" quadrics, for which the graphics part is not yet supported.
- **Centered Quadrics** $\det(A) \neq 0$: ellipsoids, hyperboloids, cones.
  - **Non-specialized or general** ($\delta \neq 0$ or $rk(\overline{A}) = 4$ or $\det (\overline{A}) \neq 0$, i.e., I have a canonical constant term 1): 
    - **Real Ellipsoid**:  
      $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} + \frac{z^2}{\gamma^2} = 1 \iff \left\{
      \begin{array}{c}
      x = \alpha \cos \theta \cos v \\
      y = \beta \cos \theta \sin v \\
      z = \gamma \cos \theta
      \end{array} 
      \right.$$
      
    - **Imaginary Ellipsoid**:  
      $$-\frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} - \frac{z^2}{\gamma^2} = 1$$
      
    - **One-Sheeted Hyperboloid (Hyperbolic)**  
      $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} - \frac{z^2}{\gamma^2} = 1 \iff \left\{ 
      \begin{array}{c} 
      x= \alpha \cosh v \cos\theta \\ 
      y= \beta \cosh v \sin\theta \\ 
      z= \gamma \sinh v 
      \end{array} 
      \right.$$
      
    - **Two-Sheeted Hyperboloid (Elliptic)**  
      $$\frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} - \frac{z^2}{\gamma^2} = 1 \iff \left\{ 
      \begin{array}{c} 
      x= \alpha \sinh v \cos\theta \\ 
      y= \beta \sinh v \sin\theta \\ 
      z= \gamma \cosh v 
      \end{array} 
      \right.$$
  
  - **Specialized** ($\delta = 0$ or $rk(\overline{A}) = 3$ and $\det (\overline{A}) = 0$, i.e., no constant term): cones
    - **Real Cone**:  
      $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} - \frac{z^2}{\gamma^2} = 0 \iff \left\{ 
      \begin{array}{c} 
      x = \alpha u \cos(v), \\ 
      y = \beta u \sin(v), \\ 
      z = \gamma u. 
      \end{array}
      \right.$$
    - **Imaginary Cone**:  
      $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} + \frac{z^2}{\gamma^2} = 0$$
      
- **Non-Centered Quadrics** $\det(A) = 0$: paraboloids, cylinders, planes
  - **$rk(A)=2$ or Degenerate**
    - **Specialized Once**: paraboloids (hyperbolic, elliptic).
      - **Hyperbolic**:  
        $$2z = \frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} \iff \begin{cases} 
        x = \alpha u \\ 
        y = \beta v \\ 
        z = \frac{u^2}{2} - \frac{v^2}{2} 
        \end{cases}$$
      - **Elliptic**:  
        $$2z = \frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} \iff \begin{cases} 
        x = \alpha u \\ 
        y = \beta v \\ 
        z = \frac{u^2}{2} + \frac{v^2}{2} 
        \end{cases}$$
    - **Non-Specialized**: cylinders (real and imaginary elliptic, hyperbolic – not parabolic)
      - **Real Elliptic Cylinder**:  
        $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} = 1 \iff \begin{cases} 
        x = \alpha \cos \theta \\ 
        y = \beta \sin \theta \\ 
        z = u 
        \end{cases}$$
      - **Imaginary Elliptic Cylinder**:  
        $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} = -1$$
      - **Hyperbolic Cylinder**:  
        $$\frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} = 1 \iff \begin{cases}
        x = \alpha \cosh\theta \\
        y = \beta \sinh\theta \\
        z = u
        \end{cases}$$
    - **Non-Specialized**: intersecting planes (real and distinct, imaginary conjugate)
      - **Distinct Real Intersecting Planes**:  
        $$\frac{x^2}{\alpha^2} - \frac{y^2}{\beta^2} = 0 \iff \left( \frac{x}{\alpha} - \frac{y}{\beta} = 0 \lor \frac{x}{\alpha} + \frac{y}{\beta} = 0 \right) \iff \begin{cases} 
        x = \pm \frac{\alpha}{\beta} u \\ 
        y = u \\ 
        z = v 
        \end{cases}$$
      - **Imaginary Conjugate Intersecting Planes**:  
        $$\frac{x^2}{\alpha^2} + \frac{y^2}{\beta^2} = 0$$
        
  - **$rk(A)=1$ or Doubly Degenerate**
    - **Specialized Once**: parabolic cylinder  
      $$\alpha x^2 = 2z \iff \begin{cases} 
      x = u \\ 
      y = v \\ 
      z = \frac{\alpha}{2} u^2
      \end{cases}$$
    - **Parallel Planes** (coincident, distinct real, imaginary conjugate)
      - **Coincident Parallel Planes (Double Plane)**:  
        $$x^2 = 0 \iff \begin{cases} 
        x = 0 \\ 
        y = u \\ 
        z = v 
        \end{cases}$$
      - **Imaginary Conjugate Parallel Planes**:  
        $$\frac{x^2}{\alpha^2} + 1 = 0$$
      - **Distinct Real Parallel Planes**:  
        $$\frac{x^2}{\alpha^2} - 1 = 0 \iff \begin{cases} 
        x = \pm \alpha \\ 
        y = u \\ 
        z = v 
        \end{cases}$$

