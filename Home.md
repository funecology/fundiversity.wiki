Welcome to the fundiv wiki!

## Comparable functions

Level           | Index                                 | `fundiversity` function name | Equivalent functions
----------------|---------------------------------------|------------------------------|-----------------------
alpha-diversity | Functional Richness (FRic)            | `fd_fric()`                  | `BAT::alpha()` [tree], `BAT::hull.alpha()`, `FD::dbFD()`, `entropart::PDFD()` [tree]
alpha-diversity | Functional Divergence (FDiv)          | `fd_fdiv()`                  | `FD::dbFD()`
alpha-diversity | Functional Evenness (FEve)            | `fd_feve()`                  | `FD::dbFD()`
alpha-diversity | Functional Dispersion(FDis)           | `fd_fdis()`                  | `BAT::dispersion()`, `FD::dbFD()`, `FD::fdisp()`
alpha-diversity | Rao's Quadratic Entropy (RaoQ)        | `fd_raoq()`                  | `adiv::QE()`, `BAT::dispersion()` [tree], `BAT::rao()`, `FD::dbFD()`, `entropart::Rao()`
beta-diversity  | Intersection of volumes between sites | `fd_fric_intersect()`        | `betapart::functional.beta.pair` 