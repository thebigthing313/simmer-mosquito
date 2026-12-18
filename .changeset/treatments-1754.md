---
'@simmer-mosquito/web': minor
---

Changed: Chemical work is recorded as a Treatment. Record Treatment takes the visit once (date, applicator, place, method, vehicle and equipment), then each product that went out with its amount and batches, product by product or from a Formulation, which fills in the products and amounts from the mix you applied and is saved with the Treatment. Editing a Treatment adds, changes or removes its products in the same save. Lists, maps, mission stops, activity and counts of work show one row per Treatment and name its products, the Insecticide Usage panel and product totals still count each product, and an export still writes one row per product, now led by its Treatment ID. A habitat with a heavy reading stays untreated until a Treatment names it or a later inspection reads lower; a Source Reduction or Biocontrol Action no longer clears it.
