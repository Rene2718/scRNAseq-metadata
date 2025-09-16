# Processed AnnData `.obs` Documentation

This repository contains processed single-cell data with curated metadata fields.

---

## Columns in `adata.obs`

### `sample` – Experimental sample identifier  
- **0–2**: Nature Comm 2023 (sample 0 may have low-level contamination)  
- **3-4**: Internal test
- **5–8**: Nature Comm 2022  
- **9–13**: Internal test (IRF4 project)  
- **14–16**: Internal test (epigenetic project)  

### `serum` – Serum treatment  
- `FBS`: fetal bovine serum  
- `HS`: human serum replacer  

### `condition` – Basic cytokines culture condition  
- `R`: CD40L, CpG, IL21 (D0–D7/9)->IL6, IL15, IFNa (D7/D9-)  
- `T`: CD40L, IL21 (D0–D7)->IL6, IL15, IFNa (D7-)  
- `K`: CD40L, CpG, IL2, IL10, IL15 (D0–D7)->IL2, IL10, IL15, IL6 (D7-D10)->IL6, IL15, IFNa (D10-D13)   

### `Time` – Culture timepoint  

### `condition_detail` – Fine-grained condition annotation  
conditon(basic cytokines culture condition)_time_serum_editing/drug
e.g. "R_10_f": R (see condition)_10(day10)_f(FBS) 
     "R_11_h_ra": R (see condition)_10(day11)_h(HS)_ra(drug)
### `sec` – Antibody secretion measurement  
- `hi`: IgG secretion high  
- `lo`: IgG secretion low  
- `X`: intermediate  

### `isotype` – Assigned isotype (threshold-based)  

### `isotype2` – Collapsed isotypes  
- IgG1–4 → IgG  
- IgA1–2 → IgA  

### `isotype_simple` – Simplified assignment via scoring  
- IgM, IgG, IgA, IgE, or `lowIg`  

### `PC_score` – Plasma cell signature score  
Based on curated marker genes (e.g., **XBP1, PRDM1, SDC1, FKBP11**).
