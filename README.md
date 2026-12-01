# VaR_ES_for_5_European_Banks
Investigating Coherence, Gaussian Portfolio Risk and Assymptotic Inference of Value at Risk and Expected Shortfall for five European banks stock data between 2021–2025 
We develop, within a single self-contained framework, the three mathematical pillars that underlie the comparison of Value at Risk (VaR) and Expected Shortfall (ES) under historical, Gaussian parametric and Monte Carlo estimation. We also prove the axiomatic theory of coherent risk measures, the closed-form theory of Gaussian portfolio risk, and the asymptotic distribution theory of VaR and ES estimators.

For coherence, we prove the correspondence between coherent risk measures and acceptance cones, the comonotonic additivity of VaR and ES, the failure of subadditivity of VaR and the coherence of ES through a self-contained proof of its dual representation. We then derive the Euler allocation principle and show that coherence forces every Euler contribution to be bounded by stand-alone risk.

For Gaussian portfolios, we derive VaR and ES in closed form and prove Mills-ratio bounds showing that
\[
\ES_\alpha-\VaR_\alpha \to 0 \quad \text{as } \alpha \to 1,
\]
in contrast to the constant ratio $\nu/(\nu-1)$ of power-law tails. We prove that on a Gaussian space every law-invariant, translation-equivariant and positively homogeneous risk measure is of mean--standard-deviation form, and deduce that VaR is coherent there for $\alpha\ge\tfrac12$.

For estimation, we give a complete proof of the asymptotic normality of the empirical quantile, an exact distribution-free confidence interval for VaR, an original convexity-based proof of the asymptotic normality of the empirical ES requiring no density assumption, the joint limit of the Gaussian plug-in estimators under arbitrary distributions with finite fourth moment, and a proof that the Gaussian plug-in is inconsistent for the true quantile under misspecification.

Finally, we apply the results to an equally weighted portfolio of five euro-denominated bank equities (BNP Paribas, Deutsche Bank, Santander, ING, UniCredit) using $1\,269$ daily returns from January 2021 to December 2025 obtained from Yahoo Finance.
