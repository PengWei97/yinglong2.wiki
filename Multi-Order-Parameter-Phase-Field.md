# Total Free Energy functional

- total free Energy functional:

$$
F=\int_V{\left[ f_{loc}\left( \eta _1,\cdots ,\eta _N \right) +f_{gr}\left( \eta _1,\cdots ,\eta _N \right) +E_e \right]}dV
$$

- Local Free Energy Density:

$$
f_{loc}=\mu\left( \sum_{i=1}^N{\left( \frac{\eta _{i}^{4}}{4}-\frac{\eta _{i}^{2}}{2} \right)}+\sum_{i=1}^N{\sum_{j!=i}^N\gamma_{ij} {\eta _{i}^{2}}}\eta _{j}^{2}+\frac{1}{4} \right) 
$$

- Gradient Energy Density:

$$
f_{gr}=\sum_i^N{\frac{\kappa}{2}}\left| \nabla \eta _i \right|^2
$$

## Additional Energy Term
- Elastic Energy:


- Stored Deformation Energy:


# Grain Boundary parameters

## GB energy

## GB mobility


# Four Model parameters

## Old Model in PRL2008

## New Model in MD2022

- ACGrGrPolyMOP2:  
> Grain-Boundary model poly-crystalline interface Allen-Cahn Kernel for the new MOP-PF model in Nele Moelans-MD-2022

$$
\frac{\partial \eta_i(\mathbf{r}, t)}{\partial t}= -L[m\left(\eta_i^3-\eta_i+2 \eta_i \sum_{j \neq i}^p \gamma_{ij} \eta_j^2\right)\left.-\kappa\nabla^2 \eta_i\right]
$$

