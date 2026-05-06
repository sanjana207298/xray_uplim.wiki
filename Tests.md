\textbf{Test 1: Comparison with existing tools.} For a known non-detection in the XMM archive, our upper limit will be compared against the RapidXMM result \citep{Ruiz2022} queried at the same position. Similarly, for a \textit{Swift}/XRT observation, our result will be compared against SOSTA output at the same position and confidence level. Broad agreement is expected in both cases, with systematic differences in the low-count and large off-axis regimes where our implementation is designed to improve on the existing tools.

\textbf{Test 2: Recovery of known upper limits in the zero-count limit.}
When $N_\mathrm{src} = 0$ and $B = 0$, the Kraft posterior reduces to
$p(S|0,0) \propto e^{-S}$, and the CDF is $1 - e^{-S_\mathrm{ul}}$.
The upper limit at confidence level CL must therefore satisfy
$S_\mathrm{ul} = -\ln(1-\mathrm{CL})$. For example, at
$\mathrm{CL} = 0.9973$:
\begin{equation}
  S_\mathrm{ul} = -\ln(0.0027) \approx 5.916\text{ counts}.
\end{equation}
The code will be verified to reproduce this to floating-point precision.
Simultaneously, this test exposes the failure of SOSTA (Eq.~\ref{eq:sosta}),
which returns $S_\mathrm{ul}^\mathrm{SOSTA} = 0$ under the same conditions,
demonstrating quantitatively why the Gaussian approximation is inadequate
for upper limit science.

\textbf{Test 3: EEF self-consistency with published on-axis curves.}
At zero off-axis angle ($\theta = 0'$), the EEF computed from the extension of the NuSTAR CalDB PSF must reproduce
the published on-axis curve from Figure~6 of \citet{Harrison2013} (Fig. \ref{fig:harrison} to within
the expected calibration uncertainty.