# se-regimes stress report

**Regimes:** 9  **Families:** 3  **Cases:** 39  **Passed:** 39  **Failed:** 0

## Rule matrix

_Declared responses from the regime registry (se-regimes): theory-level assertions, not empirically validated._
_Populated from registry regardless of case coverage._

| regime | BF | decomposition | nor_reorg |
| --- | --- | --- | --- |
| `OBL` | INH | INH | INH |
| `OCC` | INH | INH | INH |
| `REC` | INH | INH | INH |
| `ENR-L` | PRS | INH | INH |
| `ENR-I` | BRK | INH | INH |
| `CTX-E` | INH | PRS | INH |
| `CTX-S` | INH | BRK | INH |
| `NOR-C` | INH | INH | PRS |
| `NOR-S` | INH | INH | BRK |

Legend for rule matrix:

- PRS = Preserves identity. The transformation does not change identity under the regime.
- BRK = Breaks identity. The transformation produces a distinct identity under the regime.
- INH = No split pressure established.
  The transformation does not operate on the identity criteria tracked by the regime;
  no PRS/BRK determination is made at this layer.

## Case coverage matrix

_Which regime x family pairs have at least one stress-test case._

| regime | BF | decomposition | nor_reorg |
| --- | --- | --- | --- |
| `OBL` | ✓ | ✓ | ✓ |
| `OCC` | ✓ | ✓ | ✓ |
| `REC` | ✓ | ✓ | ✓ |
| `ENR-L` | ✓ | - | - |
| `ENR-I` | ✓ | - | - |
| `CTX-E` | - | ✓ | - |
| `CTX-S` | - | ✓ | - |
| `NOR-C` | - | - | ✓ |
| `NOR-S` | - | - | ✓ |

## All cases

| id | domain | regime | expected | source | result |
| -- | --- | --- | --- | --- | --- |
| `edu-math-g8-enr-l-001` | `education.math.g8` | `ENR-L` | `BF:PRS` | `se-mapping-education-math-g8:NAEP.Math.G8.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-enr-i-001` | `education.math.g8` | `ENR-I` | `BF:BRK` | `se-mapping-education-math-g8:NAEP.Math.G8.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-ctx-e-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.naep.math.g8` | ✓ |
| `edu-math-g8-ctx-s-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.naep.math.g8` | ✓ |
| `edu-math-g8-nor-c-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_one_var` | ✓ |
| `edu-math-g8-nor-s-001` | `education.math.g8` | `NOR-S` | `nor_reorg:BRK` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_one_var` | ✓ |
| `edu-math-g8-nor-c-002` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_two_sides` | ✓ |
| `edu-math-g8-obl-bf-001` | `education.math.g8` | `OBL` | `BF:INH` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_one_var` | ✓ |
| `edu-math-g8-obl-decomp-001` | `education.math.g8` | `OBL` | `decomposition:INH` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_one_var` | ✓ |
| `edu-math-g8-obl-nor-001` | `education.math.g8` | `OBL` | `nor_reorg:INH` | `se-mapping-education-math-g8:nor.math.g8.solve_linear_eq_one_var` | ✓ |
| `edu-math-g8-occ-bf-001` | `education.math.g8` | `OCC` | `BF:INH` | `se-mapping-education-math-g8:ctx.naep.math.g8` | ✓ |
| `edu-math-g8-occ-decomp-001` | `education.math.g8` | `OCC` | `decomposition:INH` | `se-mapping-education-math-g8:ctx.naep.math.g8` | ✓ |
| `edu-math-g8-occ-nor-001` | `education.math.g8` | `OCC` | `nor_reorg:INH` | `se-mapping-education-math-g8:ctx.naep.math.g8` | ✓ |
| `edu-math-g8-rec-bf-001` | `education.math.g8` | `REC` | `BF:INH` | `se-mapping-education-math-g8:NAEP.Math.G8.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-rec-decomp-001` | `education.math.g8` | `REC` | `decomposition:INH` | `se-mapping-education-math-g8:NAEP.Math.G8.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-rec-nor-001` | `education.math.g8` | `REC` | `nor_reorg:INH` | `se-mapping-education-math-g8:NAEP.Math.G8.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-enr-l-cross-sg-nor-001` | `education.math.g8` | `ENR-L` | `BF:PRS` | `se-mapping-education-math-g8:SG.Math.Secondary2.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-enr-i-cross-sg-nor-001` | `education.math.g8` | `ENR-I` | `BF:BRK` | `se-mapping-education-math-g8:SG.Math.Secondary2.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-enr-l-cross-fi-sg-001` | `education.math.g8` | `ENR-L` | `BF:PRS` | `se-mapping-education-math-g8:FI.Math.LowerSecondary.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-enr-i-cross-fi-sg-001` | `education.math.g8` | `ENR-I` | `BF:BRK` | `se-mapping-education-math-g8:FI.Math.LowerSecondary.Algebra.LinearEquations` | ✓ |
| `edu-math-g8-nor-c-describe-variability-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:nor.math.g8.describe_variability` | ✓ |
| `edu-math-g8-nor-s-describe-variability-001` | `education.math.g8` | `NOR-S` | `nor_reorg:BRK` | `se-mapping-education-math-g8:nor.math.g8.describe_variability` | ✓ |
| `edu-math-g8-nor-c-compute-probability-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:nor.math.g8.compute_simple_probability` | ✓ |
| `edu-math-g8-nor-s-compute-probability-001` | `education.math.g8` | `NOR-S` | `nor_reorg:BRK` | `se-mapping-education-math-g8:nor.math.g8.compute_simple_probability` | ✓ |
| `edu-math-g8-nor-c-pisa-uncertainty-interpret-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:PISA.Math.UncertaintyAndData` | ✓ |
| `edu-math-g8-nor-c-pisa-uncertainty-compare-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:PISA.Math.UncertaintyAndData` | ✓ |
| `edu-math-g8-nor-c-pisa-uncertainty-probability-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:PISA.Math.UncertaintyAndData` | ✓ |
| `edu-math-g8-nor-c-sg-compute-mean-001` | `education.math.g8` | `NOR-C` | `nor_reorg:PRS` | `se-mapping-education-math-g8:SG.Math.Secondary2.Statistics.MeanMedianMode` | ✓ |
| `edu-math-g8-nor-s-sg-compute-mean-001` | `education.math.g8` | `NOR-S` | `nor_reorg:BRK` | `se-mapping-education-math-g8:SG.Math.Secondary2.Statistics.MeanMedianMode` | ✓ |
| `edu-math-g8-ctx-e-ccss-decomp-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.ccss.math.g8` | ✓ |
| `edu-math-g8-ctx-s-ccss-decomp-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.ccss.math.g8` | ✓ |
| `edu-math-g8-ctx-e-finland-decomp-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.finland.math.lower_secondary` | ✓ |
| `edu-math-g8-ctx-s-finland-decomp-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.finland.math.lower_secondary` | ✓ |
| `edu-math-g8-ctx-e-norway-decomp-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.nor.math.lower_secondary` | ✓ |
| `edu-math-g8-ctx-s-norway-decomp-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.nor.math.lower_secondary` | ✓ |
| `edu-math-g8-ctx-e-pisa-decomp-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.pisa.math.age15` | ✓ |
| `edu-math-g8-ctx-s-pisa-decomp-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.pisa.math.age15` | ✓ |
| `edu-math-g8-ctx-e-singapore-decomp-001` | `education.math.g8` | `CTX-E` | `decomposition:PRS` | `se-mapping-education-math-g8:ctx.singapore.math.secondary2` | ✓ |
| `edu-math-g8-ctx-s-singapore-decomp-001` | `education.math.g8` | `CTX-S` | `decomposition:BRK` | `se-mapping-education-math-g8:ctx.singapore.math.secondary2` | ✓ |
