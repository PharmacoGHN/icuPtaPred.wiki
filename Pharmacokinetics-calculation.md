La formule de la clairance (CL) est extraite des modèles publiés et sélectionnés. Dans la version 1.0.0 seul les modèles avec des covariables simples (Fonction rénale et poids) sont prises en compte. 
	
### Calcul des indices pharmacocinétiques 

Le calcul des différents indices intervient en plusieurs étapes expliquées ci-dessous :  
  1. La clairance typique (TVCL) est calculée à partir des covariables du patient  
    - $$TVCL_i=CL_{pop} \times \theta_i$$	 		    (Eq. 1)  
    - Avec $$\theta_i=\alpha + \Omega \beta_i$$ 			(Eq. 2)  
    - Ou $\alpha$ et $\beta$ correspondent aux effets fixes et $\Omega$ est la matrix de covariables.

  2. La variabilité interindividuelle est extraite ou calculé à partir du CV avec :  
    - $$\eta_i ~ N(0,\omega)$$ 		      	      (Eq. 3)  
    - $$\omega = \sqrt{ln⁡(CV^2+1)}$$		(Eq. 4)  

  3. L'algorithme génère 10 000 valeurs de $\omega$  et la clairance totale est calculée comme suit :  
    - $$CL = TVCL_i \times e^{η_i}$$  		     (Eq. 5)  
    - 10 000 valeurs de Css sont calculées à partir des valeurs de clairances générées  

  4. La concentration à l’équilibre (Css) est extrapolée par la formule suivante (uniquement valable dans le cadre d’une perfusion continue à l’équilibre)  
    - $$C_{ss}=R_0 \times CL = \frac{Dose}{T_{inf}} \times CL$$           (Eq. 6)  
    - Par défaut la médiane et les percentiles 2.5 et 97.5 sont extraits de la distribution
