# Réunion 09-16-25
* Discussion sur la fitting formula pour l'éjécta dynamique de C. Kruger et F. Foucart $\rightarrow$ Reproduire la figure 3 de leur [article](https://arxiv.org/pdf/2002.07728).
<img width="864" height="528" alt="image" src="https://github.com/user-attachments/assets/6b6da37b-892d-4992-8bca-b4a07e310ef7" />

# Réunion du 09-23-25
* Discussion générale sur les kilonovas (avec Thomas) + Début du contenu de l'intro du mémoire.

# Fin septembre — octobre 
### Voir [notebooks](https://github.com/Liteul-SP/KN_GW-BNS-master/tree/main/Notebook_ejecta)
* Plot en "triangles" pour tester les formules d'éjecta.
* Prise en main de NMMA en complément des plots triangles + EOS incluse avec lal simulations.
* Exploration du dataset de Bulla, influence des paramètres du modèle sur la magnitude globale/au pic $\rightarrow$ pic mal défini pour très faible m_dyn.

# Début novembre 
* Premier test du gwem-resampling avec les postérieurs de 170817.
* Tentative analyse de la lc de 170817 $\rightarrow$ Gros problème avec la commande $\rightarrow$ résolu en downgradant Bilby.
* Observation de lc particulièrement étranges après 20+ jours en essayant de diagnostiquer l'erreur NMMA.
<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/8f6c1da1-93fb-41f4-9c7e-7d89f1ba5f8e" />

# Réunion 11-18-25
### Voir [le GitHub](https://github.com/Liteul-SP/KN_GW-BNS-master/tree/main/lightcurve%20analysis)
* Problème NMMA résolu $\rightarrow$ Début des tests d'analyses de la lc de 170817.
* Tentative d'inférer l'opacité avec lightcurve-analysis $\rightarrow$ Bu2019lm basé sur POSSIS qui "fixe" l'opacité (power-law).
* Tentative d'utiliser des versions plus récentes du modèle basé sur POSSIS $\rightarrow$ ils ont été retirés.
* Estimation de M1 M2 sur base de Mchirp et q rendu par gwem-resampling de NMMA + vérification cohérence éjecta NMMA vs fitting_formula $\rightarrow$ Grosse différence **MAIS** paramètres de l'EOS pas pris en compte dans les formules.
