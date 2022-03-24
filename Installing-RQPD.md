`RQPD` cannot be installed from CRAN and needs to be installed manually.

### Step 1: Clone the RQPD Subversion repository

The RQPD source code is available [on R-Forge](https://rqpd.r-forge.r-project.org/) in a Subversion repository that we can clone:

```bash
svn checkout svn://scm.r-forge.r-project.org/svnroot/rqpd/
```

### Step 2: Install

From here, we can install RQPD. We also need to install all dependencies manually since we are not using CRAN:

```r
# Be sure to run the following as root

# Install missing dependencies, if any
lapply(
	c("stats", "quantreg", "Formula", "Matrix", "MatrixModels", "SparseM"),
	function(package) {
		if (!require(package)) {
			install.packages(
				package,
				lib = "/usr/lib/R/library",
				repos = "https://cran.r-project.org"
			)
		}
	}
)

# Install RQPD from cloned source
install.packages(
	"./rqpd/pkg/",
	lib = "/usr/lib/R/library",
	repos = NULL,
	type = "source"
)
```

Verify that it works:

```r
> library(rqpd)
Loading required package: quantreg
Loading required package: SparseM

Attaching package: ‘SparseM’

The following object is masked from ‘package:base’:

    backsolve

Loading required package: Matrix
Loading required package: MatrixModels
Loading required package: Formula
```