# Electrostatic Fields: Coulomb's Law and Electric Fields

## 1. Coulomb's Law

Coulomb's Law describes the electrostatic interaction between electrically charged particles. It states that the force between two point charges is directly proportional to the product of the magnitudes of the charges and inversely proportional to the square of the distance between them. The force acts along the line joining the two charges.

Mathematically, Coulomb's Law is expressed as:

$$F = k \frac{|q_1 q_2|}{r^2}$$

Where:
*   $F$ is the magnitude of the electrostatic force between the charges.
*   $q_1$ and $q_2$ are the magnitudes of the two point charges.
*   $r$ is the distance between the two charges.
*   $k$ is Coulomb's constant, approximately $8.9875 \times 10^9 \text{ N} \cdot \text{m}^2/\text{C}^2$.

The direction of the force is attractive if the charges are of opposite signs and repulsive if they are of the same sign.

### Example: Force between two point charges

Consider two point charges, $q_1 = +2 \text{ \mu C}$ and $q_2 = -3 \text{ \mu C}$, separated by a distance of $0.5 \text{ m}$.

$$F = (8.9875 \times 10^9 \text{ N} \cdot \text{m}^2/\text{C}^2) \frac{|(2 \times 10^{-6} \text{ C})(-3 \times 10^{-6} \text{ C})|}{(0.5 \text{ m})^2}$$
$$F = (8.9875 \times 10^9) \frac{6 \times 10^{-12}}{0.25}$$
$$F = 0.2157 \text{ N}$$

Since the charges have opposite signs, the force is attractive.

## 2. Electric Fields

An electric field is a region around a charged particle or object within which a force would be exerted on other charged particles or objects. The electric field is a vector quantity and is defined as the electrostatic force per unit positive test charge.

The electric field $\vec{E}$ produced by a point charge $q$ at a distance $r$ is given by:

$$\vec{E} = k \frac{q}{r^2} \hat{r}$$

Where:
*   $\vec{E}$ is the electric field vector.
*   $k$ is Coulomb's constant.
*   $q$ is the source charge.
*   $r$ is the distance from the source charge to the point where the electric field is being measured.
*   $\hat{r}$ is a unit vector pointing from the source charge to the point of interest.

The direction of the electric field is radially outward from a positive point charge and radially inward towards a negative point charge.

### Diagram: Electric Field Lines

```mermaid
graph TD
    A[+ Charge] --> B(Electric Field Lines)
    B --> C(Radially Outward)
    D[- Charge] --> E(Electric Field Lines)
    E --> F(Radially Inward)
```

### Example: Electric field due to a point charge

Calculate the electric field at a distance of $0.1 \text{ m}$ from a point charge of $q = +1 \text{ nC}$.

$$E = (8.9875 \times 10^9 \text{ N} \cdot \text{m}^2/\text{C}^2) \frac{1 \times 10^{-9} \text{ C}}{(0.1 \text{ m})^2}$$
$$E = (8.9875 \times 10^9) \frac{1 \times 10^{-9}}{0.01}$$
$$E = 898.75 \text{ N/C}$$

The direction of the electric field is radially outward from the positive charge.
